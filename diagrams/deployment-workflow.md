# Deployment Workflow Diagram

## End-to-End PR to Apply Flow

```mermaid
flowchart TD
    A[Engineer opens PR in platform-iac] --> B[changed-path detection]
    B --> C{Which dirs changed?}

    C -->|"live/bu-a/prod/rds/"| D[terraform-plan.yml<br/>TerraformReadRole via OIDC]
    C -->|"live/bu-a/dev/vpc/"| E[terraform-plan.yml<br/>TerraformReadRole via OIDC]

    D --> F[terragrunt plan]
    E --> G[terragrunt plan]

    F --> H[Post plan diff to PR comment<br/>+ Infracost delta]
    G --> H

    H --> I{Any DESTROY?}
    I -->|Yes| J[Add DESTROY label<br/>Request extra reviewer]
    I -->|No| K[Normal review process]

    J --> L[Review plan + code]
    K --> L

    L --> M{Environment?}

    M -->|dev| N[Auto-merge eligible<br/>1 reviewer from any team]
    M -->|staging| O[1 reviewer:<br/>BU lead OR Platform Eng]
    M -->|prod| P[2 reviewers:<br/>BU lead AND Platform Eng<br/>+ change ticket required]

    N --> Q[Merge to main]
    O --> Q
    P --> Q

    Q --> R[terraform-apply.yml triggered]

    R --> S{Environment?}
    S -->|dev| T[Apply immediately]
    S -->|staging| U[Apply immediately]
    S -->|prod| V[GitHub Environment gate<br/>Required reviewer approves]

    T --> W[terragrunt apply<br/>-auto-approve<br/>saved plan binary]
    U --> W
    V --> W

    W --> X[Apply output captured]
    X --> Y[Log to S3 audit bucket]
    X --> Z[Post to #infra-changes Slack]
    X --> AA[Smoke tests run]

    AA --> BB{Tests pass?}
    BB -->|Yes| CC[Done ✅<br/>PR comment: applied]
    BB -->|No| DD[PagerDuty alert<br/>Rollback runbook triggered]
```

---

## GitHub Environments and OIDC Scoping

```mermaid
graph TB
    subgraph "GitHub Environments"
        ENV_DEV[Environment: bu-a-dev<br/>No protection rules<br/>Auto-deploy]
        ENV_STG[Environment: bu-a-staging<br/>1 required reviewer<br/>Wait timer: 0]
        ENV_PROD[Environment: bu-a-prod<br/>2 required reviewers<br/>Deployment branch: main only]
    end

    subgraph "AWS IAM Roles"
        ROLE_DEV[TerraformDeployRole<br/>Account: 111111111111<br/>Trust: sub=bu-a-dev]
        ROLE_STG[TerraformDeployRole<br/>Account: 222222222222<br/>Trust: sub=bu-a-staging]
        ROLE_PROD[TerraformDeployRole<br/>Account: 333333333333<br/>Trust: sub=bu-a-prod]
    end

    ENV_DEV -->|"OIDC token sub=bu-a-dev"| ROLE_DEV
    ENV_STG -->|"OIDC token sub=bu-a-staging"| ROLE_STG
    ENV_PROD -->|"OIDC token sub=bu-a-prod<br/>(only issued after 2 approvals)"| ROLE_PROD

    note["Each role's trust policy checks the sub claim<br/>A dev runner cannot assume a prod role<br/>even if the workflow YAML is modified"]
```

---

## Nightly Drift Scan

```mermaid
flowchart TD
    CRON[Cron: 02:00 UTC daily] --> DISCOVER[Discover all live/ directories]
    DISCOVER --> MATRIX[Build matrix: 150 components]
    MATRIX --> PARALLEL[Fan out — 20 parallel runners]

    PARALLEL --> PLAN[terragrunt plan --detailed-exitcode<br/>TerraformReadRole — read only]

    PLAN --> EXIT{Exit code?}
    EXIT -->|0 — no changes| OK[Mark clean]
    EXIT -->|2 — changes detected| DRIFT[Mark drifted<br/>Save plan output]
    EXIT -->|other| ERR[Mark plan error]

    OK --> REPORT[Generate drift report]
    DRIFT --> REPORT
    ERR --> REPORT

    REPORT --> S3[Write report JSON to S3]
    REPORT --> SLACK[Post summary to #infra-drift]
    REPORT --> GH[Update GitHub issue per drifted BU]

    DRIFT --> SEV{Severity?}
    SEV -->|Security control or prod networking| PD[PagerDuty alert<br/>4h SLA]
    SEV -->|Prod compute/data| HIGH[Slack @here<br/>8h SLA]
    SEV -->|Dev or staging| MED[GitHub issue<br/>Next business day]

    PD --> REM[Remediation workflow]
    HIGH --> REM
    MED --> REM

    REM --> AUTO{Env = dev?}
    AUTO -->|Yes| AUTOAPPLY[terragrunt apply auto-remediation<br/>TerraformDeployRole]
    AUTO -->|No| MANUAL[Human reviews drift<br/>Raises PR or accepts drift]
```

---

## Emergency Change Process

```mermaid
sequenceDiagram
    participant Eng as On-Call Engineer
    participant PE as Platform Engineer (on-call)
    participant Lambda as Break-Glass Lambda
    participant DDB as DynamoDB Audit
    participant AWS as AWS Account (prod)
    participant CT as CloudTrail

    Note over Eng: Production outage — infra change needed
    Eng->>PE: Open JIRA INC-4521, post in #infra-incidents
    Eng->>PE: Request break-glass access

    PE->>Lambda: /breakglass grant --account 333333333333 --ticket INC-4521
    Lambda->>AWS: Create BreakGlassRole-INC-4521<br/>(4h session, scoped permissions)
    Lambda->>DDB: Record: ticket, approver, expiry, account
    Lambda-->>PE: Role ARN + assume-role command

    PE->>Eng: Share role ARN (via Slack or JIRA)
    Eng->>AWS: assume-role BreakGlassRole-INC-4521
    AWS-->>Eng: Temporary credentials
    Eng->>AWS: Make manual change
    AWS->>CT: All API calls logged under BreakGlassRole-INC-4521

    Note over AWS: 4 hours later (or on manual revoke)
    Lambda->>AWS: Delete BreakGlassRole-INC-4521
    Lambda->>DDB: Mark session expired

    Note over Eng: Within 24h of incident resolution
    Eng->>Eng: terraform import or add resource to IaC
    Eng->>PE: Raise PR in platform-iac for reconciliation
    PE->>PE: Review PR, verify terragrunt plan shows zero drift
    PE->>PE: Merge — JIRA sub-task closed
```
