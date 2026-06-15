# Platform Architecture

## 1. Repository Strategy

### Options Considered

**Option A — Single Monorepo**

All Terraform modules, Terragrunt wiring, and CI/CD workflows live in one repository.

Pros:
- Atomic cross-cutting changes (update a module and its consumers in one PR)
- Single place to search, single CI pipeline to reason about
- Easy to enforce consistent toolchain versions via one `.tool-versions` / `mise.toml`

Cons:
- Blast radius: a broken CI pipeline blocks every team
- CODEOWNERS becomes a sprawling file; ownership boundaries blur over time
- Git history is noisy — module changes and environment wiring land in the same log
- Merge queue pressure increases as BU count grows past ~20
- Module versioning is implicit (no git tag per module); consumers cannot pin

**Option B — Multiple Dedicated Repositories**

Separate repos: one per module, one per BU environment, one for shared workflows.

Pros:
- Clean ownership — each team owns their repo completely
- Modules are versioned independently via semver git tags

Cons:
- Cross-cutting changes require coordinated PRs across many repos (painful and error-prone)
- Onboarding a new BU means creating 3–5 new repos with identical boilerplate
- Duplication of pipeline configuration across repos
- Harder to enforce org-wide toolchain and policy changes

**Option C — Hybrid Approach (Recommended)**

Four purpose-scoped repositories:

| Repository | Owned By | Contents |
|---|---|---|
| `platform-iac` | Platform Engineering | Terragrunt root — BU/account/env wiring |
| `terraform-modules` | Platform Engineering | Versioned, reusable Terraform modules |
| `github-workflows` | Platform Engineering | Reusable GitHub Actions workflow library |
| `service-catalog` | Platform Engineering + App Teams | Self-service templates and golden paths |

**Why this is the right call:**

- Module versioning is clean: `terraform-modules` uses semver git tags; BU configs in `platform-iac` pin `?ref=v1.4.2` — no surprise upgrades
- `platform-iac` is the single operational surface for all BU/env wiring; CODEOWNERS maps BU directories to BU-specific teams with a Platform Engineering backstop
- Reusable workflows in `github-workflows` are sourced by `platform-iac` and `service-catalog` via `uses: springfinancial/github-workflows/.github/workflows/terraform-plan.yml@v2` — pipeline changes ship once, all consumers pick them up on the next reference update
- `service-catalog` is independently deployable; app teams open PRs there without touching the core platform

**Scalability:** At 50+ BUs, `platform-iac` grows in directory count but the CI fan-out is controlled (changed-path filtering means only affected BUs run). Module and workflow repos stay small and stable.

**Team Ownership Model:**

- Platform Engineering owns merge rights to all four repos
- Each BU team owns their subdirectory in `platform-iac` via CODEOWNERS; they can raise PRs and approve their own environment changes, but Platform Engineering retains production approval
- App teams interact only with `service-catalog`

**Release Management:**

- `terraform-modules` and `github-workflows` follow semver with GitHub Releases and a CHANGELOG
- `platform-iac` has no releases — trunk is always the source of truth for deployed infrastructure
- `service-catalog` is versioned loosely; templates are tagged for reference but trunk is what teams use

---

## 2. Repository Structure

See [examples/repository-layout.md](../examples/repository-layout.md) for the full annotated layout.

Key points:

- `platform-iac/` is organized as `live/<bu>/<account-alias>/<component>/` — mirrors the AWS account hierarchy
- `terraform-modules/` uses a flat module registry pattern: `modules/<category>/<name>/`
- CODEOWNERS in `platform-iac` maps `live/bu-a/**` to `@springfinancial/bu-a-infra` + `@springfinancial/platform-eng`

**Promotion Process:**

Infrastructure changes are not copied between environments. Each environment directory in `platform-iac` independently sources the same module version. Promotion means updating the `inputs` block (e.g., instance size, replica count) or bumping the `?ref=` tag in the staging and then prod directories, through separate PRs reviewed by the appropriate owners.

---

## 3. Terraform vs Terragrunt

### Why Terragrunt

Raw Terraform across 50+ BUs × 3 environments × N components would require copy-pasting `backend`, `provider`, and `module` blocks thousands of times. A change to the backend bucket naming convention would require touching every file.

Terragrunt solves this with:

**`terragrunt.hcl` inheritance chain**

```
live/
  terragrunt.hcl              ← org-level: backend config, provider defaults, common tags
  bu-a/
    terragrunt.hcl            ← BU-level: account IDs, BU-specific tags
    dev/
      terragrunt.hcl          ← env-level: AWS account ID, region, env name
      vpc/
        terragrunt.hcl        ← component: inputs specific to this component
      ecs-cluster/
        terragrunt.hcl
```

Each `terragrunt.hcl` uses `include` to pull in its parent:

```hcl
include "root" {
  path   = find_in_parent_folders()
  expose = true
}
```

The root `terragrunt.hcl` generates the S3 backend block dynamically:

```hcl
remote_state {
  backend = "s3"
  config = {
    bucket         = "springfinancial-tfstate-${local.account_id}"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
}
```

**DRY Principles**

- Backend configuration written once in the root `terragrunt.hcl`
- Provider configuration generated from account/region values read from the env-level `terragrunt.hcl`
- Common tags (BU, environment, cost-center, managed-by) merged at each level using `merge()`
- Module source and version pinned once per component file; changing the version in one place affects all BUs on the next apply

**Account-Specific Configuration**

Each `live/<bu>/<env>/terragrunt.hcl` sets locals:

```hcl
locals {
  account_id     = "123456789012"
  account_alias  = "springfinancial-bu-a-dev"
  environment    = "dev"
  bu             = "bu-a"
  region         = "us-east-1"
  aws_role_arn   = "arn:aws:iam::123456789012:role/TerraformDeployRole"
}
```

**Environment-Specific Variables**

Component-level `terragrunt.hcl` files merge env-level locals into inputs:

```hcl
inputs = merge(
  local.common_inputs,
  {
    instance_type    = local.environment == "prod" ? "r6g.xlarge" : "t4g.medium"
    multi_az         = local.environment == "prod" ? true : false
    deletion_protect = local.environment == "prod" ? true : false
  }
)
```

See [examples/terragrunt-layout.md](../examples/terragrunt-layout.md) for the complete folder structure.

---

## 4. Reusable Module Strategy

### Module Categories

**Foundation Modules** (managed by Platform Engineering, rarely change)

| Module | Source Strategy |
|---|---|
| `vpc` | Wrapper around `terraform-aws-modules/vpc/aws` |
| `transit-gateway` | Custom — not well covered by community modules |
| `route53-zones` | Custom — opinionated zone delegation pattern |
| `cloudwatch-baseline` | Custom — org-wide log retention and alarms |
| `guardduty` | Custom — delegated admin via Organizations |
| `security-hub` | Custom — delegated admin, standards enrollment |
| `iam-baseline` | Custom — account-level guardrails, break-glass role |

**Application Modules** (consumed directly by app teams via service catalog)

| Module | Source Strategy |
|---|---|
| `ecs-service` | Wrapper around `terraform-aws-modules/ecs` |
| `lambda-function` | Wrapper around `terraform-aws-modules/lambda` |
| `api-gateway` | Custom — opinionated WAF + ACM + Route53 wiring |
| `rds-cluster` | Wrapper around `terraform-aws-modules/rds` |
| `sqs-queue` | Custom — thin, dead-letter queue always included |
| `sns-topic` | Custom — encryption by default |
| `s3-bucket` | Custom — encryption, versioning, access logging enforced |
| `dynamodb-table` | Custom — PITR and encryption enforced |

### Sourcing Approach

**Wrapper modules on top of community modules where community modules exist and are well-maintained.**

The community `terraform-aws-modules` collection is battle-tested, actively maintained, and broadly used. Re-writing VPC or ECS from scratch creates long-term maintenance burden with no added value. Instead, wrapper modules:

1. Pin the upstream version (`source = "terraform-aws-modules/vpc/aws" / "version = "5.8.1"`)
2. Hard-code SpringFinancial opinions (e.g., always enable flow logs, always tag with `managed-by = terraform`)
3. Expose a simplified variable surface — app teams set `cidr`, `azs`, and `private_subnets`; everything else has safe defaults
4. Add outputs needed by other modules in the platform

**Custom modules for everything else** — either because no quality community module exists or because the platform has strong opinions that diverge from the generic implementation.

We do not fork community modules. Forks rot; we'd own the maintenance forever. We pin upstream and upgrade deliberately.

---

## 5. Module Versioning Strategy

All modules live in `springfinancial/terraform-modules` and are versioned with git tags following semver.

**Tagging convention:** `<module-name>/v<major>.<minor>.<patch>`
Example: `vpc/v2.1.0`, `ecs-service/v1.3.2`

This allows a consumer to pin:

```hcl
terraform {
  source = "git::https://github.com/springfinancial/terraform-modules.git//modules/networking/vpc?ref=vpc/v2.1.0"
}
```

**Backward Compatibility**

- Patch (`v2.1.x`): bug fixes, no variable or output changes — safe to auto-upgrade
- Minor (`v2.x.0`): new optional variables with defaults, new outputs — backward compatible, BUs should upgrade within one sprint
- Major (`vX.0.0`): breaking — removed variables, changed behavior. Requires BU migration

**Breaking Change Management**

1. Major version PRs include a `MIGRATION.md` in the module directory
2. The old major version branch is maintained for 60 days
3. Platform Engineering runs `terragrunt plan` across all BU environments against the new version before GA
4. A GitHub issue is opened per BU tracking the upgrade

**How BUs Consume New Versions**

BUs update the `?ref=` in their component `terragrunt.hcl`. Platform Engineering provides a scheduled PR per BU for minor and patch upgrades. Major upgrades are coordinated manually with BU leads.

Automated version scan: a weekly GitHub Actions workflow reads all `?ref=` values across `platform-iac` and posts a summary of modules that are behind current latest.

---

## 6. DRY Across Business Units

Every BU needs the same baseline: networking, logging, monitoring, security, IAM. The solution is a combination of Terragrunt inheritance and module pinning.

**Shared baseline components** live in a `_baseline/` directory that is symlinked (or referenced via Terragrunt `read_terragrunt_config`) into each BU:

```
live/
  _baseline/
    vpc/terragrunt.hcl
    cloudwatch/terragrunt.hcl
    guardduty/terragrunt.hcl
    security-hub/terragrunt.hcl
    iam-baseline/terragrunt.hcl
  bu-a/
    dev/
      vpc/terragrunt.hcl        ← includes _baseline/vpc, overrides inputs
```

The baseline `terragrunt.hcl` for vpc defines the module source, version, and default inputs. The BU-level file includes it and provides only the BU-specific overrides:

```hcl
# live/bu-a/dev/vpc/terragrunt.hcl
include "root"     { path = find_in_parent_folders() }
include "baseline" { path = "${get_repo_root()}/live/_baseline/vpc/terragrunt.hcl" }

inputs = {
  cidr = "10.10.0.0/16"   # BU-A dev CIDR — only thing that changes
}
```

For security and logging components that require no BU customization at all, `terragrunt run-all` runs them as-is from the baseline directory during account bootstrapping.

---

## 7. DRY Across Environments

Within a BU, Dev/Staging/Prod are structurally identical but differ in size, replica count, protection settings, and occasionally which components exist.

**Strategy:** one component file per environment, inheriting from the BU-level and org-level `terragrunt.hcl`. Environment differences are expressed as conditional `inputs` based on the `local.environment` value, not as separate files.

```hcl
# live/bu-a/prod/rds/terragrunt.hcl
include "root" { path = find_in_parent_folders() }

locals {
  env_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  env      = local.env_vars.locals.environment
}

inputs = {
  instance_class      = local.env == "prod" ? "db.r6g.xlarge"  : "db.t4g.medium"
  multi_az            = local.env == "prod" ? true              : false
  backup_retention    = local.env == "prod" ? 30               : 7
  deletion_protection = local.env == "prod" ? true              : false
  skip_final_snapshot = local.env == "prod" ? false             : true
}
```

A shared `env.hcl` at each env level holds: account ID, region, environment name, and any env-specific variable overrides. This is the single source of truth for environment identity.

---

## 8. State Management

**Backend:** S3 + DynamoDB per AWS account.

Each AWS account gets its own state bucket during account bootstrapping:

- Bucket name: `springfinancial-tfstate-<account-id>`
- Region: same as workload region (us-east-1 by default)
- Encryption: SSE-KMS with a per-account CMK
- Versioning: enabled — allows state rollback
- Access logging: enabled to a central log archive account
- Block public access: enforced
- Object Lock: enabled in COMPLIANCE mode (prevents deletion for 90 days)

DynamoDB lock table: `terraform-locks` in each account, on-demand billing.

**State Isolation:** one state file per component (vpc, rds, ecs-cluster each have their own state key). This limits blast radius — a plan error in one component cannot corrupt state for another.

The key structure from Terragrunt `path_relative_to_include()`:

```
bu-a/dev/vpc/terraform.tfstate
bu-a/dev/rds/terraform.tfstate
bu-a/staging/vpc/terraform.tfstate
bu-a/prod/vpc/terraform.tfstate
```

**State Promotion:** state is never promoted between environments. Terraform applies are run independently in each environment. The "promotion" is the code change (updated inputs or module version) propagated through the environment directories via PRs.

**State Access:** the `TerraformDeployRole` in each account has read/write access to the state bucket and DynamoDB. No cross-account state access is permitted.

---

## 9. Secret Management

**Where secrets live:**

| Secret Type | Store | Rationale |
|---|---|---|
| GitHub Actions runner → AWS auth | OIDC (no secret) | No long-lived credentials at all |
| Cross-account role ARNs, account IDs | GitHub Secrets (org-level) | Not sensitive, but environment-specific; injected as env vars |
| Application runtime secrets (DB passwords, API keys) | AWS Secrets Manager | Per-account, accessed at runtime by the application |
| Non-secret configuration (feature flags, endpoints) | AWS SSM Parameter Store | Cheaper, appropriate for non-sensitive config |
| Terraform provider tokens (e.g., Datadog) | AWS Secrets Manager → fetched in pipeline | Never stored in Git |

**Secret Injection in Pipelines:**

Terraform does not receive application secrets directly. The Terraform module creates the Secrets Manager secret resource and grants the ECS task role / Lambda execution role access to it. The application retrieves the secret at runtime via the SDK. The actual secret value is either:

- Set via `aws secretsmanager put-secret-value` in a separate automation step (not in Terraform plan)
- Rotated by a Lambda rotation function configured on the secret

**Rotation:**

- RDS credentials: automatic rotation every 30 days via Secrets Manager native RDS rotation
- API keys: manual rotation process with a runbook; rotation date tracked via a secret tag (`rotation-due`)
- A weekly Lambda scans all secrets for `rotation-due` tags past their date and posts to the security Slack channel

---

## 10. GitHub Actions Design

See [docs/deployment-workflow.md](deployment-workflow.md) for the end-to-end flow.

**Reusable Workflow Library** in `springfinancial/github-workflows`:

```
.github/
  workflows/
    terraform-plan.yml       ← runs terragrunt plan, posts output to PR
    terraform-apply.yml      ← runs terragrunt apply after approval
    module-release.yml       ← tags and releases terraform-modules
    drift-scan.yml           ← scheduled, runs plan and reports drift
    account-bootstrap.yml    ← one-time new account setup
```

**How many workflows:** 5 reusable workflows cover all use cases. Consumers reference them by version:

```yaml
jobs:
  plan:
    uses: springfinancial/github-workflows/.github/workflows/terraform-plan.yml@v2
    with:
      working-directory: live/bu-a/prod/vpc
      aws-role-arn: ${{ vars.BU_A_PROD_ROLE_ARN }}
```

**Approval Model:**

- Dev: auto-apply after plan succeeds (no manual approval)
- Staging: plan runs on PR; apply requires one Platform Engineering or BU lead approval
- Prod: plan on PR; apply requires two approvals (one BU lead + one Platform Engineering); protected by GitHub Environment `production` with required reviewers

**Promotion Model:**

Dev → Staging → Prod are separate PRs. There is no automated promotion. Each environment PR is reviewed independently, giving teams a chance to catch issues before they reach production.

---

## 11. AWS Authentication

**OIDC Federation — no static credentials anywhere.**

Each AWS account has a GitHub Actions OIDC provider configured during bootstrapping:

```hcl
resource "aws_iam_openid_connect_provider" "github_actions" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["1c58a3a8518e8759bf075b76b750d4f2df264fcd"]
}
```

A `TerraformDeployRole` in each account has a trust policy scoped tightly:

```json
{
  "Effect": "Allow",
  "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
    },
    "StringLike": {
      "token.actions.githubusercontent.com:sub": "repo:springfinancial/platform-iac:environment:bu-a-prod"
    }
  }
}
```

The `sub` condition pins the role to a specific GitHub Environment (`bu-a-prod`). A runner for a different BU or environment cannot assume this role even if the workflow is modified.

**Permission Scoping:**

- `TerraformDeployRole` in dev/staging: broad permissions scoped to the account (equivalent to PowerUser)
- `TerraformDeployRole` in prod: same permissions but the GitHub Environment has required reviewers, so the token is only issued after human approval
- `TerraformReadRole`: read-only, used by plan-only jobs and drift scans — cannot modify any resource

**No cross-account role chaining.** Each account has its own `TerraformDeployRole`. There is no hub account that assumes into spokes.

---

## 12. AWS Account Provisioning

**Account Factory via AWS Control Tower + Account Vending Machine (AVM).**

AWS Control Tower is used as the account factory. It enforces mandatory guardrails (SCPs) on all accounts and enrolls them in CloudTrail, Config, and Security Hub automatically.

New account onboarding flow:

1. Platform Engineer raises a PR to a `account-requests/` directory in `platform-iac` with a YAML manifest:
   ```yaml
   bu: bu-d
   environment: dev
   cost_center: "CC-1234"
   owner_email: team-d@springfinancial.com
   cidr: "10.40.0.0/16"
   ```
2. A GitHub Actions workflow triggers the Account Factory for Terraform (AFT) pipeline which creates the account, sets alias, applies mandatory tags, and enrolls in Control Tower
3. Post-creation customizations (OIDC provider, TerraformDeployRole, baseline components) run automatically via an AFT customization pipeline
4. The new BU directory structure is scaffolded in `platform-iac` via a Cookiecutter template and a PR is opened automatically
5. Platform Engineering merges the PR; baseline `terragrunt apply` runs for dev, then staging, then prod

**What Control Tower handles automatically:**
- CloudTrail enabled in all accounts, logs to central S3 in log archive account
- Config recorder enabled
- Mandatory SCPs applied (deny root usage, deny disabling CloudTrail, deny leaving org)
- Account enrolled in GuardDuty and Security Hub via delegated admin in the security account

**Scaling:** At 50 BUs × 3 accounts = 150 accounts, AFT handles this well. The YAML manifest approach means onboarding a new BU is a PR, not a ticket to the cloud team.

---

## 13. Deployment Strategy

Full details in [docs/deployment-workflow.md](deployment-workflow.md).

**Pull Request Flow:**

1. Engineer raises PR against `main` in `platform-iac`
2. Changed-path detection determines which BU/env/component directories changed
3. `terraform-plan.yml` runs for each changed directory in parallel
4. Terragrunt plan output is posted as a PR comment (collapsible, one section per changed component)
5. Reviewers assess the plan diff — not just the code diff
6. Approval based on environment (see §10)
7. On merge, `terraform-apply.yml` runs for changed components in order (networking before compute, etc.)

**How Plans Are Reviewed:**

The plan comment includes:
- Resource additions (green), changes (yellow), destructions (red)
- A `[DESTROY]` label on the PR if any resource deletions are planned — triggers mandatory second review
- Cost estimation delta (via Infracost in the pipeline)

**Production Controls:**

- Prod apply runs only from `main` branch (branch protection enforced)
- GitHub Environment `production` has required reviewers configured
- A JIRA change ticket number is required in the PR description (enforced by a PR check)
- Apply is time-windowed: a step in the workflow checks the current time against a change freeze calendar stored in GitHub Variables; the job fails outside allowed windows
- All applies are logged to an S3 audit bucket and to the `#infra-changes` Slack channel

---

## 14. Emergency Changes

See [docs/operational-model.md](operational-model.md#emergency-changes) for the full runbook.

**Can engineers change AWS manually during an outage?**

Yes, with controls. Manual changes are the emergency path; the process below ensures they are tracked and reconciled.

**Emergency Access Process:**

1. Engineer opens a `[BREAK-GLASS]` incident ticket in JIRA
2. They post in `#infra-incidents` Slack channel with the ticket number, affected account, and nature of change
3. A break-glass Lambda is invoked (via Slack slash command `/breakglass <account-id> <duration>`) that:
   - Creates a temporary `BreakGlassSession-<ticket>` IAM role in the affected account with a 4-hour session duration
   - Assumes it via the engineer's SSO identity (no shared credentials)
   - Records the session start in DynamoDB with the ticket reference
4. The engineer makes the manual change in the console or CLI under this role
5. CloudTrail captures every API call made under this role
6. On session expiry, the role is automatically removed

**Reconciliation:**

Within 24 hours of the incident resolution, the engineer raises a PR to `platform-iac` that brings the Terraform state in line with the manual change. Options:
- If the manual change should be permanent: add it to Terraform, run `terraform import` if needed, apply
- If the manual change was temporary: verify it has been reverted, run `terraform plan` to confirm no drift

A `terraform plan` is required to show zero drift before the incident ticket can be closed.

---

## 15. Drift Detection

See [docs/operational-model.md](operational-model.md#drift-detection) for the full workflow.

**Detection:** A scheduled GitHub Actions workflow (`drift-scan.yml`) runs every night at 02:00 UTC. It runs `terragrunt plan` (read-only, using `TerraformReadRole`) across all components in all BU environments and collects exit codes.

- Exit code `0`: no changes — no drift
- Exit code `2`: changes detected — drift
- Any other exit code: plan error — also alerted

**Reporting:**

- A drift report is written to S3 and linked in a GitHub issue that is opened (or updated if already open) per affected BU
- A summary is posted to `#infra-drift` Slack channel nightly
- Critical components (prod VPC, IAM baseline, security controls) are flagged at a higher severity

**Remediation Workflow:**

1. Platform or BU engineer reviews the drift report
2. If the drift is intentional and should be kept: update Terraform to match, close the issue
3. If the drift is unintentional: raise a PR to remediate, or for prod, use the emergency change process in reverse (import the drifted resource or plan a corrective apply)
4. Automated remediation (auto-apply to fix drift) is available for dev environments only; staging and prod require human review

---

## 16. Developer Self-Service

**The problem:** Application teams need ECS services, Lambda functions, S3 buckets, and databases. They should not need to understand Terragrunt, state backends, or OIDC trust policies.

**The solution:** A Service Catalog backed by `springfinancial/service-catalog`.

**Service Catalog Repository Structure:**

```
service-catalog/
  templates/
    ecs-service/
      template.yaml         ← parameter schema (JSON Schema)
      terragrunt.hcl.tmpl   ← rendered into platform-iac
      README.md
    lambda-function/
      template.yaml
      terragrunt.hcl.tmpl
    rds-cluster/
      template.yaml
      terragrunt.hcl.tmpl
    s3-bucket/
      template.yaml
      terragrunt.hcl.tmpl
    sqs-queue/
      template.yaml
      terragrunt.hcl.tmpl
  .github/
    workflows/
      render-and-pr.yml     ← renders template → opens PR in platform-iac
```

**How a Developer Requests Infrastructure (ECS Service Example):**

1. Developer opens a PR in `service-catalog` adding a file:

   ```yaml
   # requests/bu-a/prod/payments-api.yaml
   template: ecs-service
   bu: bu-a
   environment: prod
   name: payments-api
   parameters:
     cpu: 512
     memory: 1024
     image_tag: latest
     port: 8080
     desired_count: 3
     health_check_path: /health
   ```

2. A GitHub Actions workflow validates the YAML against the `template.yaml` JSON Schema

3. On PR merge, the workflow renders the `terragrunt.hcl.tmpl` with the parameters and opens a PR in `platform-iac` under `live/bu-a/prod/ecs-service-payments-api/`

4. Platform Engineering reviews the generated Terragrunt config and approves

5. The standard `terraform-plan.yml` and `terraform-apply.yml` workflows run

6. Developer is notified via PR comment when the infrastructure is live

**What Complexity Is Hidden:**

- S3 state backend configuration
- OIDC role ARN selection
- VPC subnet selection (automatically pulls from VPC module outputs via Terragrunt `dependency` blocks)
- KMS key assignment
- Tagging compliance
- Security group baseline rules
- IAM task role creation with least-privilege defaults

**Templates / Golden Paths:**

Templates are opinionated. They do not expose every variable the underlying module supports — only the ones that differ between use cases. Everything else is a locked-in platform default. If a team needs something outside the template, they raise a request to Platform Engineering to either extend the template or create a new one.

The catalog approach means Platform Engineering controls the surface area of what can be provisioned, ensuring all infrastructure meets security and cost baselines before it's created.
