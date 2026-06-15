# Deployment Workflow

## End-to-End Flow

```
Developer             GitHub              GitHub Actions           AWS
    │                    │                      │                    │
    │── git push ───────►│                      │                    │
    │                    │── trigger ──────────►│                    │
    │                    │                      │── tf plan ────────►│
    │                    │                      │◄── plan output ────│
    │                    │◄── post PR comment ──│                    │
    │                    │                      │                    │
    │◄── review plan ────│                      │                    │
    │                    │                      │                    │
    │── PR approved ────►│                      │                    │
    │── merge to main ──►│                      │                    │
    │                    │── trigger ──────────►│                    │
    │                    │                      │── (env approval) ──│ (prod only)
    │                    │                      │── tf apply ───────►│
    │                    │                      │◄── apply output ───│
    │                    │◄── notify Slack ─────│                    │
    │◄── PR comment ─────│                      │                    │
```

## Pull Request Lifecycle

### 1. Developer Opens PR

The engineer makes changes in `platform-iac` — this could be:
- Updating module version (`?ref=vpc/v2.1.0` → `?ref=vpc/v2.2.0`)
- Changing an input value (scaling up RDS instance class)
- Adding a new component directory (new ECS service)
- Updating a baseline configuration

### 2. Changed Path Detection

The `terraform-plan.yml` workflow uses `dorny/paths-filter` to determine which Terragrunt directories were modified. Only changed directories trigger a plan — this is critical at scale so a single PR touching one BU's VPC doesn't run plans for all 50 BUs.

```yaml
- uses: dorny/paths-filter@v3
  id: changes
  with:
    filters: |
      bu_a_dev_vpc:
        - 'live/bu-a/dev/vpc/**'
      bu_a_prod_rds:
        - 'live/bu-a/prod/rds/**'
```

For PRs that update a shared baseline (e.g., `live/_baseline/vpc/`), the workflow fans out plans across all BUs that use that baseline — with a concurrency limit of 10 parallel plans to avoid rate-limiting.

### 3. Terraform Plan

For each changed directory:

```yaml
- name: Terragrunt Plan
  run: |
    terragrunt plan \
      --terragrunt-working-dir ${{ matrix.directory }} \
      -out=tfplan.binary \
      -detailed-exitcode 2>&1 | tee plan.txt
  env:
    AWS_ROLE_ARN: ${{ vars.ROLE_ARN }}
```

The `TerraformReadRole` is assumed via OIDC for plan jobs (read-only, no apply permissions). This means plans can run without any approval gate.

### 4. Plan Comment on PR

The plan output is formatted and posted as a PR comment using `github-script`:

```
## Terraform Plan: live/bu-a/prod/rds

<details>
<summary>Show Plan (+2 to add, ~1 to change, 0 to destroy)</summary>

  + aws_db_instance.replica
  + aws_db_subnet_group.replica
  ~ aws_db_instance.primary
      instance_class: "db.t4g.medium" → "db.r6g.xlarge"

Plan: 2 to add, 1 to change, 0 to destroy.
</details>

💰 Estimated monthly cost change: +$312/month (Infracost)
```

If any resource is planned for **destruction**, a `[DESTROY]` label is added to the PR and an additional required reviewer is automatically requested.

### 5. Code and Plan Review

Reviewers assess both the code change (what was changed in `terragrunt.hcl`) and the plan output (what will actually change in AWS). This dual review catches cases where a small code change has large infrastructure impact.

Reviewer assignment via CODEOWNERS:

```
# .github/CODEOWNERS
live/bu-a/             @springfinancial/bu-a-infra @springfinancial/platform-eng
live/bu-b/             @springfinancial/bu-b-infra @springfinancial/platform-eng
live/_baseline/        @springfinancial/platform-eng
```

### 6. Approval Gates by Environment

| Environment | Auto-Apply | Required Approvals | GitHub Environment |
|---|---|---|---|
| dev | Yes (on merge) | None | `dev` |
| staging | No | 1 (BU lead or Platform Eng) | `staging` |
| prod | No | 2 (1 BU lead + 1 Platform Eng) | `production` |

GitHub Environments enforce the approval gate before the apply workflow receives the OIDC token for the prod account. Without the token, the runner cannot assume the `TerraformDeployRole` — there is no way to bypass approval.

### 7. Merge and Apply

On merge to `main`:

1. `terraform-apply.yml` triggers for each changed directory
2. For prod: GitHub Environment protection pauses the workflow pending reviewer approval
3. Once approved, the runner assumes `TerraformDeployRole` via OIDC
4. `terragrunt apply -auto-approve` runs using the saved plan binary from the plan step
   - Using the saved plan ensures apply matches exactly what was reviewed; no second plan that could differ
5. Apply output is captured and posted as a commit comment
6. A Slack notification is sent to `#infra-changes` with the BU, environment, component, and a link to the workflow run

### 8. Post-Apply Validation

After apply:

- A `terraform show` is run and the output is stored to S3 for audit (`s3://springfinancial-apply-logs/<date>/<run-id>.txt`)
- For production applies, a smoke test step runs basic assertions (e.g., health check endpoint responds, RDS is reachable from the VPC) — this is defined per component type

## Workflow File Structure

All workflows are in `springfinancial/github-workflows`:

```
.github/workflows/
  terraform-plan.yml
  terraform-apply.yml
  module-release.yml
  drift-scan.yml
  account-bootstrap.yml
```

Consumers in `platform-iac` reference them:

```yaml
# .github/workflows/plan.yml (in platform-iac)
name: Plan
on:
  pull_request:
    branches: [main]

jobs:
  plan:
    uses: springfinancial/github-workflows/.github/workflows/terraform-plan.yml@v2
    with:
      directories: ${{ steps.changes.outputs.changed_dirs }}
    secrets: inherit
```

The `@v2` pin means consuming repos are not affected by in-progress changes to the workflow library. Platform Engineering increments the major version for breaking workflow changes and communicates the upgrade path.

## Reusable Workflow: terraform-plan.yml

```yaml
name: Terraform Plan (reusable)
on:
  workflow_call:
    inputs:
      working-directory:
        type: string
        required: true
      aws-role-arn:
        type: string
        required: true
      terraform-version:
        type: string
        default: "1.9.5"
      terragrunt-version:
        type: string
        default: "0.67.0"

jobs:
  plan:
    runs-on: ubuntu-latest
    permissions:
      id-token: write      # required for OIDC
      contents: read
      pull-requests: write # post plan comment

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ inputs.terraform-version }}

      - name: Setup Terragrunt
        run: |
          curl -Lo /usr/local/bin/terragrunt \
            https://github.com/gruntwork-io/terragrunt/releases/download/v${{ inputs.terragrunt-version }}/terragrunt_linux_amd64
          chmod +x /usr/local/bin/terragrunt

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ inputs.aws-role-arn }}
          aws-region: us-east-1
          role-session-name: TerraformPlan-${{ github.run_id }}

      - name: Terragrunt Init
        run: terragrunt init --terragrunt-working-dir ${{ inputs.working-directory }}

      - name: Terragrunt Plan
        id: plan
        run: |
          set +e
          terragrunt plan \
            --terragrunt-working-dir ${{ inputs.working-directory }} \
            -out=tfplan.binary \
            -detailed-exitcode 2>&1 | tee plan.txt
          echo "exit_code=$?" >> $GITHUB_OUTPUT
          set -e

      - name: Post Plan to PR
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const plan = fs.readFileSync('plan.txt', 'utf8');
            const exitCode = '${{ steps.plan.outputs.exit_code }}';
            const status = exitCode === '0' ? '✅ No changes' : exitCode === '2' ? '⚠️ Changes planned' : '❌ Plan failed';
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## ${status}: \`${{ inputs.working-directory }}\`\n\n<details><summary>Plan output</summary>\n\n\`\`\`\n${plan}\n\`\`\`\n</details>`
            });

      - name: Fail on plan error
        if: steps.plan.outputs.exit_code == '1'
        run: exit 1
```

## Environment-Specific Pipeline Differences

### Dev Pipeline

- Triggered by: push to any branch (not just main)
- Plan runs; auto-applies on merge to main
- No approval gate
- Slack notification: optional (controlled by BU setting)
- Drift scan: runs nightly but auto-remediation is enabled

### Staging Pipeline

- Triggered by: PR to main
- Plan on PR, apply on merge
- One reviewer required
- Infracost delta posted to PR
- No auto-remediation of drift

### Prod Pipeline

- Triggered by: PR to main with label `target:prod`
- Plan on PR, apply gated by GitHub Environment with required reviewers
- Two reviewers required (enforced at GitHub Environment level, not just CODEOWNERS)
- Change ticket number validated in PR description by a status check
- Apply time-window enforced (Mon–Fri 09:00–17:00 ET; override requires explicit emergency label)
- Post-apply smoke tests run automatically
- Apply log stored to S3 audit bucket
- PagerDuty notify on apply failure
