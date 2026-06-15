# Operational Model

## Module Lifecycle

### Module Development

New modules go through a defined lifecycle before reaching production consumers:

```
draft → review → alpha → beta → stable → deprecated → archived
```

**Draft:** Initial implementation in a feature branch of `terraform-modules`. Not consumable by BUs yet.

**Review:** PR opened in `terraform-modules`. Checklist enforced via PR template:
- [ ] Variables have descriptions and type constraints
- [ ] Outputs documented
- [ ] `versions.tf` pins minimum Terraform and provider versions
- [ ] `examples/` directory has at least one working example
- [ ] `README.md` generated via `terraform-docs`
- [ ] tfsec and Checkov pass with no suppressions (or suppressions documented)
- [ ] Unit tests pass (using Terratest or similar)

**Alpha/Beta:** Merged to main but tagged `v0.x.x` — not recommended for prod yet. Platform Engineering uses it in dev environments to validate real-world behavior.

**Stable:** Tagged `v1.0.0` or higher. Available for all BUs to consume in all environments.

**Deprecated:** A newer major version exists. A deprecation notice is in the module `README.md` with migration instructions. Deprecated versions continue to receive critical security patches for 90 days.

**Archived:** Module removed from active maintenance. Existing consumers must migrate before the archive date (30-day notice via GitHub issue per BU).

### Module Update Process

1. Changes to an existing module require a PR with:
   - Version bump in `versions.tf` or the module `CHANGELOG.md`
   - Backwards compatibility assessment (does this break existing consumers?)
   - Updated `terraform-docs` output in `README.md`

2. On merge to main, the `module-release.yml` workflow:
   - Validates the version tag doesn't already exist
   - Runs the example configurations against a test account
   - Creates the GitHub Release with the tag `<module-name>/vX.Y.Z`
   - Posts release notes to the `#module-releases` Slack channel

3. Platform Engineering's weekly sweep workflow scans `platform-iac` for outdated `?ref=` pins and opens a PR per BU with the updated version.

### Version Management Summary

| Semver Level | Change Type | Consumer Action | Auto-PR? |
|---|---|---|---|
| Patch (`.z`) | Bug fix, no API change | Safe to upgrade | Yes, auto-merged for dev |
| Minor (`.y.`) | New optional var, new output | Should upgrade | Yes, requires BU review |
| Major (`X.`) | Breaking API change | Must upgrade with migration | No, manual coordination |

---

## Emergency Changes

### When Emergency Access Is Warranted

Emergency manual AWS changes are permitted for:
- Active production outage directly caused by infrastructure state
- Security incident requiring immediate resource isolation
- Data corruption requiring manual state intervention

Emergency access is **not** warranted for:
- Feature requests or capacity changes that can wait for the normal pipeline
- Non-production environments (use the normal PR process with expedited review)
- Changes a developer wants to avoid the approval process for

### Emergency Access Process

**Step 1 — Declare the emergency**

Engineer opens a JIRA incident ticket (template: `[BREAK-GLASS] <description>`) and posts in `#infra-incidents` with:
- JIRA ticket number
- AWS Account ID
- Nature of the planned manual change
- Expected duration

**Step 2 — Grant time-limited access**

The on-call Platform Engineer (not the requestor) runs the break-glass Slack command:

```
/breakglass grant --account 123456789012 --ticket INC-4521 --duration 4h --engineer @john.smith
```

This triggers a Lambda that:
1. Creates a session-scoped IAM policy with the required permissions (minimum viable — not AdministratorAccess)
2. Creates a temporary `BreakGlassRole-INC-4521` IAM role with this policy and a `MaxSessionDuration` of 4 hours
3. Records the role creation in a DynamoDB audit table with the JIRA ticket, approver, and expiry timestamp
4. Responds in Slack with the assume-role command the engineer should use

**Step 3 — Make the change**

The engineer assumes the break-glass role via their SSO session (not a shared credential). All API calls are made under `BreakGlassRole-INC-4521` and captured in CloudTrail with the role name, making them easily attributable.

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/BreakGlassRole-INC-4521 \
  --role-session-name john-smith-INC-4521
```

**Step 4 — Automatic cleanup**

At session expiry (4 hours max), a scheduled Lambda removes `BreakGlassRole-INC-4521` from the account. The CloudTrail events remain.

The on-call Platform Engineer can also revoke early:

```
/breakglass revoke --ticket INC-4521
```

**Step 5 — Terraform reconciliation**

Within 24 hours of incident resolution, the engineer is required to reconcile Terraform state with the manual change. The JIRA ticket has a required sub-task: "Reconcile Terraform after manual change."

Options:

a) **Permanent change** — add it to Terraform properly, use `terraform import` if the resource was created manually:
   ```bash
   terragrunt import --terragrunt-working-dir live/bu-a/prod/ecs-service/ \
     aws_ecs_service.main bu-a-payments-api
   ```

b) **Temporary change that has been reverted** — run `terragrunt plan` and confirm zero drift, then close the JIRA sub-task.

c) **Temporary change still in place** — add a `lifecycle { ignore_changes = [...] }` block as a short-term measure with a comment referencing the JIRA ticket, and plan to remove it in the next sprint.

The JIRA incident cannot be closed until the reconciliation sub-task is complete. A weekly audit Lambda checks for open break-glass sessions in the DynamoDB table older than 48 hours and escalates in `#infra-incidents`.

---

## Drift Detection

### Detection Strategy

A `drift-scan.yml` GitHub Actions workflow runs on a cron schedule: **daily at 02:00 UTC**.

The workflow uses `TerraformReadRole` (read-only) in each account — it can run `terraform plan` but cannot apply anything. This is important: the drift scan has no risk of making changes.

```yaml
on:
  schedule:
    - cron: '0 2 * * *'
  workflow_dispatch:   # also runnable on-demand

jobs:
  discover-targets:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.discover.outputs.matrix }}
    steps:
      - uses: actions/checkout@v4
      - id: discover
        run: |
          # Build matrix of all live/* directories
          dirs=$(find live -name "terragrunt.hcl" -not -path "live/terragrunt.hcl" \
                 -not -path "live/_baseline/*" \
                 | xargs -I{} dirname {} | jq -R . | jq -sc .)
          echo "matrix={\"directory\":$dirs}" >> $GITHUB_OUTPUT

  drift-scan:
    needs: discover-targets
    runs-on: ubuntu-latest
    strategy:
      matrix: ${{ fromJson(needs.discover-targets.outputs.matrix) }}
      fail-fast: false
      max-parallel: 20
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS credentials (read-only)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ env.READ_ROLE_ARN }}  # derived from directory path
          aws-region: us-east-1
      - name: Run plan (drift detection)
        id: plan
        run: |
          set +e
          terragrunt plan \
            --terragrunt-working-dir ${{ matrix.directory }} \
            -detailed-exitcode > plan.txt 2>&1
          echo "exit_code=$?" >> $GITHUB_OUTPUT
      - name: Upload drift result
        uses: actions/upload-artifact@v4
        with:
          name: drift-${{ hashFiles(matrix.directory) }}
          path: plan.txt

  report:
    needs: drift-scan
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Download all drift artifacts
        uses: actions/download-artifact@v4
      - name: Generate and publish drift report
        run: python3 scripts/generate-drift-report.py
```

### Drift Report

The drift report is:

1. **Written to S3**: `s3://springfinancial-drift-reports/YYYY-MM-DD/report.json`
2. **Posted to Slack** (`#infra-drift`) as a summary table:
   ```
   Drift Scan Results — 2026-06-15

   ✅ No drift: 142/150 components
   ⚠️  Drift detected: 8 components
   ❌ Plan errors: 0 components

   Drifted components:
   - live/bu-a/prod/ecs-service   [2 changes]
   - live/bu-c/staging/rds        [1 change]
   ...
   ```
3. **GitHub Issues**: one issue per drifted BU, updated daily (not a new issue every day). The issue includes the full plan diff.

### Severity Classification

| Component Type | Drift Severity | Response SLA |
|---|---|---|
| Security controls (GuardDuty, Security Hub, SCPs) | Critical | 4 hours |
| IAM baseline, permission boundaries | Critical | 4 hours |
| Prod networking (VPC, subnets, route tables) | High | 8 hours |
| Prod compute / database | High | 8 hours |
| Staging / Dev any component | Medium | Next business day |

Critical drift in prod triggers a PagerDuty alert, not just a Slack message.

### Remediation Workflow

**For drift in dev environments:**

Automated remediation is enabled. A follow-up step in the drift scan workflow runs `terragrunt apply -auto-approve` for dev environments with exit code 2 (drift). This runs under `TerraformDeployRole` (not the read-only role). The apply is logged as a drift remediation event.

**For drift in staging and prod:**

Human review is required. The GitHub issue created by the drift scan has two action buttons (implemented as comment-triggered webhooks):

- `apply-remediation`: kicks off an apply workflow run — goes through normal approval gates
- `accept-drift`: marks the drift as intentional and suppresses the alert for 7 days (requires a comment explaining why)

The engineer investigating drift should determine:
1. Was this an authorized emergency change? → reconcile following the emergency change process
2. Was this an unauthorized manual change? → security incident, escalate to security team + remediate
3. Was this a provider bug or transient drift? → suppress for 7 days, investigate provider version

---

## Day-2 Operations

### Toolchain Version Management

Terraform and Terragrunt versions are pinned in `.tool-versions` at the root of `platform-iac`:

```
terraform   1.9.5
terragrunt  0.67.0
```

All GitHub Actions runners use `hashicorp/setup-terraform` and a custom action to install Terragrunt at exactly these versions. Version bumps are a PR to `platform-iac` that updates `.tool-versions` and the corresponding workflow inputs.

Terraform provider versions are pinned in a root `providers.tf` generated by Terragrunt:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.60"
    }
  }
}
```

Provider upgrades are tested in dev first (update the version constraint, run `terragrunt plan` across all dev environments, review for deprecation warnings) before promoting to staging and prod.

### On-Call Responsibilities

The Platform Engineering on-call rotation handles:

- Reviewing `#infra-drift` daily
- Responding to PagerDuty alerts for critical drift or failed apply workflows
- Approving emergency break-glass requests
- Reviewing the weekly module version lag report and opening upgrade PRs

### Capacity Planning

Quarterly reviews of:
- AWS account-level costs vs. budgets by BU
- Baseline component sizing (VPC CIDR exhaustion check, ECS cluster capacity)
- Module version lag (how many BUs are 2+ major versions behind)

### Incident Review

Every production outage with infrastructure involvement triggers a blameless post-mortem. The `platform-iac` GitHub repository is used to track action items as issues with the `post-mortem` label.
