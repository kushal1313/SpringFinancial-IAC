# Security Model

## Authentication

### GitHub Actions → AWS (OIDC)

No static AWS credentials are stored anywhere. All GitHub Actions runners authenticate to AWS via OIDC federation.

Each AWS account has an OIDC identity provider:

```
Provider URL:  https://token.actions.githubusercontent.com
Audience:      sts.amazonaws.com
```

The `TerraformDeployRole` trust policy in each account is scoped to a specific GitHub repository and Environment:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:springfinancial/platform-iac:environment:bu-a-prod"
        }
      }
    }
  ]
}
```

The `sub` condition binds the role to a specific GitHub Environment. A workflow running in a different environment, even in the same repository, cannot assume this role. This means:

- A dev pipeline cannot assume a prod role — even if someone edits the workflow
- A runner from a different BU's environment cannot assume another BU's role
- Any role assumption not matching the exact `sub` condition is rejected by IAM

### IAM Roles Per Account

| Role | Used By | Permissions |
|---|---|---|
| `TerraformDeployRole` | Apply workflows | PowerUser + IAM limited (cannot create admin roles) |
| `TerraformReadRole` | Plan workflows, drift scans | ReadOnly |
| `BreakGlassRole-<ticket>` | Emergency access, time-limited | PowerUser, 4h session max |
| `PlatformAuditRole` | Centralized audit tooling in security account | ReadOnly cross-account |

**Why not AdministratorAccess for TerraformDeployRole?** Terraform needs broad permissions to manage infrastructure but should not be able to create IAM roles with `*` permissions. A policy boundary denies creation of IAM entities that exceed PowerUser. This limits the blast radius of a compromised deploy role.

### Developer Access to AWS

Engineers do not have long-lived AWS access keys. All human access is via AWS SSO (IAM Identity Center):

- Dev/Staging: developers can assume a `DeveloperAccess` SSO permission set with read and limited write permissions
- Prod: read-only access by default; production console access requires SSO with MFA and is session-limited to 1 hour
- Break-glass: see Emergency Changes in [operational-model.md](operational-model.md)

## Authorization

### Service Control Policies (SCPs)

Applied at the AWS Organizations level via Control Tower. Key SCPs:

**Deny Root Usage**
```json
{ "Effect": "Deny", "Action": "*", "Resource": "*",
  "Condition": { "StringLike": { "aws:PrincipalArn": "arn:aws:iam::*:root" } } }
```

**Deny Disabling CloudTrail**
```json
{ "Effect": "Deny",
  "Action": ["cloudtrail:DeleteTrail","cloudtrail:StopLogging","cloudtrail:UpdateTrail"],
  "Resource": "*" }
```

**Deny Leaving Organization**
```json
{ "Effect": "Deny", "Action": "organizations:LeaveOrganization", "Resource": "*" }
```

**Deny Unapproved Regions** (all accounts restricted to us-east-1 and us-west-2 unless explicitly allowlisted)
```json
{ "Effect": "Deny", "Action": "*", "Resource": "*",
  "Condition": {
    "StringNotEquals": { "aws:RequestedRegion": ["us-east-1","us-west-2"] },
    "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::*:role/TerraformDeployRole" }
  }
}
```

**Deny Disabling Security Hub / GuardDuty**
```json
{ "Effect": "Deny",
  "Action": ["guardduty:DeleteDetector","securityhub:DisableSecurityHub"],
  "Resource": "*" }
```

### IAM Permission Boundaries

All IAM roles created by Terraform have a mandatory permission boundary attached:

```hcl
resource "aws_iam_role" "app_role" {
  name                 = var.role_name
  permissions_boundary = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:policy/SpringFinancialBoundary"
  assume_role_policy   = data.aws_iam_policy_document.trust.json
}
```

The `SpringFinancialBoundary` policy prevents any application role from:
- Creating new IAM users with console access
- Attaching `AdministratorAccess` or `*` policies
- Modifying organization-level resources
- Disabling security controls

This boundary is created during account bootstrapping and is protected by an SCP that prevents its deletion.

## Secret Management

### Where Secrets Live

```
┌─────────────────────────────────────────────┐
│  GitHub Organization Secrets                │
│  (non-sensitive config injected as env vars)│
│  - Account IDs                              │
│  - Role ARNs                                │
│  - Region names                             │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  AWS Secrets Manager (per account)          │
│  (runtime application secrets)              │
│  - Database passwords                       │
│  - Third-party API keys                     │
│  - TLS private keys                         │
│  - OAuth client secrets                     │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  AWS SSM Parameter Store (per account)      │
│  (non-secret, environment-specific config)  │
│  - Feature flags                            │
│  - Service endpoints                        │
│  - Non-sensitive configuration              │
└─────────────────────────────────────────────┘
```

### Secret Injection Pattern

Terraform creates the Secrets Manager secret *resource* and the access policy, but does not set the secret *value*:

```hcl
# In the rds module
resource "aws_secretsmanager_secret" "db_password" {
  name                    = "/${var.environment}/${var.app_name}/db-password"
  recovery_window_in_days = 30
  kms_key_id              = var.kms_key_arn
}

# Access policy grants only the app's task role
resource "aws_secretsmanager_secret_policy" "db_password" {
  secret_arn = aws_secretsmanager_secret.db_password.arn
  policy     = data.aws_iam_policy_document.secret_access.json
}
```

The actual password is set separately — either by:
- Secrets Manager automatic rotation (for RDS passwords, enabled at Terraform apply time)
- A one-time manual `aws secretsmanager put-secret-value` during initial setup, documented in the runbook
- A Secrets Manager cross-account replication from a source secret during DR

Applications retrieve secrets at runtime using the SDK:

```python
client = boto3.client('secretsmanager')
secret = client.get_secret_value(SecretId='/prod/payments-api/db-password')
```

No secrets pass through the CI/CD pipeline or Terraform state.

### Secret Rotation

| Secret Type | Rotation Method | Frequency |
|---|---|---|
| RDS master password | Secrets Manager native rotation (Lambda) | 30 days |
| RDS app user password | Custom Lambda rotation function | 30 days |
| API keys (third-party) | Manual rotation with runbook | 90 days |
| TLS certificates | ACM automatic renewal | 60 days before expiry |
| SSH keys (if any) | Automated rotation Lambda | 180 days |

A `rotation-due` tag on each secret stores the next rotation date. A weekly Lambda in the security account scans all secrets across all accounts (via cross-account assume role) and posts to `#security-alerts` for any secrets past their rotation date.

### What Never Goes in Git

- Plaintext secrets of any kind
- AWS access keys or secret keys
- `.tfvars` files containing passwords or tokens (`.gitignore` enforces this)
- `terraform.tfstate` files (state is in S3, never in the repo)

A pre-commit hook runs `git-secrets` and `detect-secrets` on every commit. The CI pipeline repeats this check as a required status check.

## Governance and Compliance

### Audit Trail

Every infrastructure change is traceable:

1. **Git commit**: who changed what in `platform-iac`, with PR link
2. **GitHub Actions log**: exact plan and apply output, timestamped, immutable (retained 90 days)
3. **CloudTrail**: every AWS API call made by `TerraformDeployRole`, stored in the log archive account (S3, 7-year retention, Object Lock)
4. **Apply log**: stored to `s3://springfinancial-apply-logs/` in the security account
5. **Slack audit channel**: `#infra-changes` receives a message for every production apply

### Config Drift Controls

- AWS Config is enabled in all accounts (Control Tower enforcement)
- AWS Config Rules evaluate resources against SpringFinancial policies (encryption at rest, no public S3 buckets, MFA on IAM users)
- Non-compliant resources trigger a Config remediation that posts a GitHub issue to `platform-iac` and alerts in `#security-alerts`

### Cost Governance

- AWS Budgets are created per account during bootstrapping with alerts at 80% and 100% of threshold
- Infracost runs in every PR and posts a cost delta — changes increasing monthly cost by >$1,000 require Platform Engineering approval
- Cost allocation tags (`bu`, `environment`, `cost-center`, `service`) are enforced via AWS Tag Policies at the org level; non-compliant resources are flagged daily

### Policy as Code

In addition to Terraform's plan output, the pipeline runs:

- **tfsec**: static analysis of Terraform code for security misconfigurations
- **Checkov**: infrastructure compliance scanning against CIS and PCI-DSS benchmarks
- **OPA/Conftest**: custom policies (e.g., "all S3 buckets must have versioning enabled", "ECS tasks must not run as root")

Policy failures block the PR. Results are posted as PR check annotations so engineers see exactly which line failed and why.

### Third-Party Access

No third-party tooling has long-lived AWS credentials. Where integrations exist (e.g., Datadog, Snyk):

- They use cross-account IAM roles with external IDs
- The external ID is stored in Secrets Manager
- The IAM role has the minimum permissions documented by the vendor
- Trust policy scopes to the vendor's AWS account ID explicitly
