# Platform Architecture Diagram

## High-Level Platform Architecture

```mermaid
graph TB
    subgraph "Developer Surface"
        DEV[Developer / App Team]
        PE[Platform Engineer]
    end

    subgraph "GitHub — springfinancial org"
        SC[service-catalog<br/>Self-service templates]
        IAC[platform-iac<br/>Terragrunt wiring]
        MODS[terraform-modules<br/>Versioned modules]
        WF[github-workflows<br/>Reusable CI/CD]
    end

    subgraph "GitHub Actions"
        PLAN[Plan Workflow<br/>TerraformReadRole via OIDC]
        APPLY[Apply Workflow<br/>TerraformDeployRole via OIDC]
        DRIFT[Drift Scan<br/>Nightly cron]
    end

    subgraph "AWS Organization"
        subgraph "Management Account"
            CT[Control Tower<br/>AFT]
            ORG[AWS Organizations<br/>SCPs]
        end

        subgraph "Security Account"
            GD[GuardDuty Admin]
            SH[Security Hub Admin]
            LOGS[CloudTrail Logs<br/>S3 archive]
            AUDIT[Apply Audit Logs]
        end

        subgraph "BU-A"
            DEV_ACC[Dev Account<br/>111111111111]
            STG_ACC[Staging Account<br/>222222222222]
            PROD_ACC[Prod Account<br/>333333333333]
        end

        subgraph "BU-B"
            DEV_B[Dev Account]
            STG_B[Staging Account]
            PROD_B[Prod Account]
        end
    end

    DEV -->|"raises PR in"| SC
    SC -->|"renders template → opens PR"| IAC
    PE -->|"raises PR directly in"| IAC
    IAC -->|"sources modules at ?ref="| MODS
    IAC -->|"calls reusable workflows"| WF
    WF --> PLAN
    WF --> APPLY
    WF --> DRIFT

    PLAN -->|"OIDC assume TerraformReadRole"| DEV_ACC
    PLAN -->|"OIDC assume TerraformReadRole"| PROD_ACC
    APPLY -->|"OIDC assume TerraformDeployRole"| DEV_ACC
    APPLY -->|"OIDC assume TerraformDeployRole<br/>(after GitHub Env approval)"| PROD_ACC
    DRIFT -->|"OIDC assume TerraformReadRole<br/>all accounts nightly"| PROD_ACC

    CT -->|"provisions accounts"| DEV_ACC
    CT -->|"provisions accounts"| PROD_ACC
    ORG -->|"enforces SCPs"| PROD_ACC
    GD -->|"delegated admin"| PROD_ACC
    LOGS -->|"centralised trail"| DEV_ACC
    AUDIT -->|"apply logs"| APPLY
```

---

## Multi-Account State Architecture

```mermaid
graph LR
    subgraph "platform-iac CI runner"
        TG[Terragrunt]
    end

    subgraph "BU-A Dev Account — 111111111111"
        S3_D[S3: springfinancial-tfstate-111111111111]
        DDB_D[DynamoDB: terraform-locks]
        ROLE_D[TerraformDeployRole]
        RRES_D[Workload Resources<br/>VPC, ECS, RDS...]
    end

    subgraph "BU-A Prod Account — 333333333333"
        S3_P[S3: springfinancial-tfstate-333333333333]
        DDB_P[DynamoDB: terraform-locks]
        ROLE_P[TerraformDeployRole]
        RRES_P[Workload Resources<br/>VPC, ECS, RDS...]
    end

    TG -->|"assume via OIDC"| ROLE_D
    ROLE_D -->|"read/write state"| S3_D
    ROLE_D -->|"lock"| DDB_D
    ROLE_D -->|"manage"| RRES_D

    TG -->|"assume via OIDC<br/>(after approval)"| ROLE_P
    ROLE_P -->|"read/write state"| S3_P
    ROLE_P -->|"lock"| DDB_P
    ROLE_P -->|"manage"| RRES_P
```

---

## Deployment Flow (Pull Request Lifecycle)

```mermaid
sequenceDiagram
    participant Eng as Engineer
    participant GH as GitHub
    participant CI as GitHub Actions
    participant AWS_R as AWS (ReadRole)
    participant AWS_D as AWS (DeployRole)
    participant Slack

    Eng->>GH: Open PR (change live/bu-a/prod/rds)
    GH->>CI: Trigger terraform-plan.yml
    CI->>AWS_R: Assume TerraformReadRole via OIDC
    AWS_R-->>CI: Credentials (15min)
    CI->>AWS_R: terragrunt plan
    AWS_R-->>CI: Plan output
    CI->>GH: Post plan diff as PR comment
    GH->>Eng: Plan posted — review required

    Eng->>GH: Request review
    Note over GH: BU lead + Platform Eng review plan output
    GH->>GH: Approvals received
    Eng->>GH: Merge PR

    GH->>CI: Trigger terraform-apply.yml
    Note over CI: GitHub Environment "production" pauses workflow
    CI->>GH: Waiting for environment approval
    GH->>Eng: Approval gate — reviewers notified
    Eng->>GH: Approve deployment

    CI->>AWS_D: Assume TerraformDeployRole via OIDC
    AWS_D-->>CI: Credentials (1h session)
    CI->>AWS_D: terragrunt apply (saved plan binary)
    AWS_D-->>CI: Apply output
    CI->>Slack: Post to #infra-changes
    CI->>GH: Post apply result as commit comment
```

---

## OIDC Authentication Flow

```mermaid
sequenceDiagram
    participant GH as GitHub Actions Runner
    participant GHOIDC as GitHub OIDC Provider
    participant STS as AWS STS
    participant IAM as AWS IAM (target account)

    GH->>GHOIDC: Request OIDC token<br/>(sub: repo:springfinancial/platform-iac:environment:bu-a-prod)
    GHOIDC-->>GH: Signed JWT

    GH->>STS: AssumeRoleWithWebIdentity<br/>role: TerraformDeployRole<br/>token: JWT

    STS->>IAM: Validate trust policy conditions<br/>sub == "...environment:bu-a-prod" ?
    IAM-->>STS: Conditions match — allowed

    STS-->>GH: Temporary credentials (1h)
    GH->>IAM: API calls under TerraformDeployRole
```

---

## Self-Service Request Flow

```mermaid
sequenceDiagram
    participant AppEng as App Engineer
    participant SC as service-catalog repo
    participant CI_SC as service-catalog CI
    participant IAC as platform-iac repo
    participant CI_IAC as platform-iac CI
    participant PE as Platform Engineer
    participant AWS as AWS Account

    AppEng->>SC: PR: requests/bu-a/prod/payments-api.yaml
    SC->>CI_SC: Validate YAML against template schema
    CI_SC-->>SC: Validation passed

    AppEng->>SC: Merge PR (approved by BU lead)
    SC->>CI_SC: render-and-pr.yml triggered
    CI_SC->>IAC: Open PR: live/bu-a/prod/ecs-service-payments-api/

    IAC->>CI_IAC: terraform-plan.yml triggered
    CI_IAC-->>IAC: Plan posted to PR

    PE->>IAC: Reviews generated terragrunt.hcl + plan
    PE->>IAC: Approves PR
    AppEng->>IAC: Merge (or PE merges)

    IAC->>CI_IAC: terraform-apply.yml triggered
    CI_IAC->>AWS: ECS service provisioned
    CI_IAC-->>AppEng: PR comment: infrastructure ready
```

---

## Module Versioning and Consumption

```mermaid
graph TB
    subgraph "terraform-modules repo"
        M1[vpc/v2.3.1]
        M2[ecs-service/v3.1.2]
        M3[rds-cluster/v1.5.0]
    end

    subgraph "platform-iac live/"
        BUA_VPC["bu-a/prod/vpc<br/>?ref=vpc/v2.3.1"]
        BUB_VPC["bu-b/prod/vpc<br/>?ref=vpc/v2.3.1"]
        BUA_ECS["bu-a/prod/ecs-service-payments-api<br/>?ref=ecs-service/v3.1.2"]
        BUA_RDS["bu-a/prod/rds<br/>?ref=rds-cluster/v1.5.0"]
    end

    M1 -->|pinned ref| BUA_VPC
    M1 -->|pinned ref| BUB_VPC
    M2 -->|pinned ref| BUA_ECS
    M3 -->|pinned ref| BUA_RDS

    subgraph "Upgrade Process"
        SCAN[Weekly version-lag scan]
        PR[Auto-PR: bump ?ref= in platform-iac]
        REVIEW[BU lead reviews plan diff]
        MERGE[Merge → apply]
    end

    SCAN --> PR --> REVIEW --> MERGE
```
