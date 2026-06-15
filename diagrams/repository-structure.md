# Repository Structure Diagram

## Four-Repository Hybrid Strategy

```mermaid
graph TB
    subgraph "springfinancial GitHub Organization"
        subgraph "platform-iac"
            IAC_LIVE[live/<br/>└── bu-a/, bu-b/, bu-c/...<br/>    └── dev/, staging/, prod/<br/>        └── vpc/, rds/, ecs...]
            IAC_BASE[live/_baseline/<br/>Shared component definitions]
            IAC_REQ[account-requests/<br/>New BU YAML manifests]
        end

        subgraph "terraform-modules"
            TF_NET[modules/networking/<br/>vpc, transit-gateway, route53]
            TF_SEC[modules/security/<br/>iam-baseline, guardduty, security-hub]
            TF_COM[modules/compute/<br/>ecs-cluster, ecs-service, lambda]
            TF_DAT[modules/data/<br/>rds-cluster, dynamodb, s3-bucket]
            TF_MSG[modules/messaging/<br/>sqs-queue, sns-topic]
        end

        subgraph "github-workflows"
            WF_PLAN[terraform-plan.yml]
            WF_APPLY[terraform-apply.yml]
            WF_DRIFT[drift-scan.yml]
            WF_REL[module-release.yml]
            WF_BOOT[account-bootstrap.yml]
        end

        subgraph "service-catalog"
            SC_TPL[templates/<br/>ecs-service, lambda, rds<br/>s3-bucket, sqs-queue]
            SC_REQ[requests/<br/>bu-a/, bu-b/...<br/>  dev/, staging/, prod/<br/>    *.yaml]
        end
    end

    IAC_LIVE -->|"?ref=vpc/v2.3.1"| TF_NET
    IAC_LIVE -->|"?ref=ecs-service/v3.1.2"| TF_COM
    IAC_LIVE -->|"?ref=rds-cluster/v1.5.0"| TF_DAT
    IAC_BASE -->|"?ref= pinned versions"| TF_SEC

    IAC_LIVE -->|"uses: @v2"| WF_PLAN
    IAC_LIVE -->|"uses: @v2"| WF_APPLY
    IAC_LIVE -->|"uses: @v2"| WF_DRIFT

    SC_REQ -->|"render + open PR"| IAC_LIVE
```

---

## Team Ownership Model

```mermaid
graph LR
    subgraph "Teams"
        PE[Platform Engineering]
        BUA[BU-A Team]
        BUB[BU-B Team]
        APP[App Engineers]
    end

    subgraph "Repositories"
        IAC[platform-iac]
        MODS[terraform-modules]
        WF[github-workflows]
        SC[service-catalog]
    end

    PE -->|"owns / merge rights"| MODS
    PE -->|"owns / merge rights"| WF
    PE -->|"owns _baseline/, account-requests/"| IAC
    PE -->|"backstop reviewer on all envs"| IAC
    PE -->|"owns templates/"| SC

    BUA -->|"owns live/bu-a/ via CODEOWNERS<br/>can merge dev without PE for non-prod"| IAC
    BUB -->|"owns live/bu-b/ via CODEOWNERS"| IAC

    APP -->|"raises PRs in requests/"| SC
    APP -->|"cannot push to platform-iac directly"| IAC
```

---

## Environment Promotion Flow

```mermaid
graph LR
    DEV["Dev PR<br/>live/bu-a/dev/rds/<br/>?ref=rds-cluster/v1.5.0"]
    STG["Staging PR<br/>live/bu-a/staging/rds/<br/>?ref=rds-cluster/v1.5.0"]
    PROD["Prod PR<br/>live/bu-a/prod/rds/<br/>?ref=rds-cluster/v1.5.0"]

    DEV -->|"Separate PR<br/>BU validates in dev"| STG
    STG -->|"Separate PR<br/>BU lead + PE approval"| PROD

    note1["No state promotion<br/>Each env has its own state<br/>Promotion = code change PR"]
```

---

## Account Onboarding Flow

```mermaid
flowchart TD
    A[PE raises PR:<br/>account-requests/bu-d.yaml] --> B[PR merged to main]
    B --> C[account-bootstrap.yml triggered]
    C --> D[AFT creates AWS accounts<br/>Dev + Staging + Prod]
    D --> E[Control Tower enrolls accounts:<br/>CloudTrail, Config, GuardDuty, SCPs]
    E --> F[Post-creation customization:<br/>OIDC provider, TerraformDeployRole,<br/>TerraformReadRole, state S3 bucket]
    F --> G[scaffold-bu.sh runs:<br/>creates live/bu-d/ directory structure<br/>from Cookiecutter template]
    G --> H[Automated PR opened in platform-iac:<br/>live/bu-d/ baseline components]
    H --> I[PE reviews + merges PR]
    I --> J[run-all apply: baseline components<br/>deployed to dev → staging → prod]
    J --> K[BU-D team added to CODEOWNERS<br/>Platform slack notification sent]
```
