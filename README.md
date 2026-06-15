# SpringFinancial IAC — AWS Infrastructure Provisioning Platform

This repository contains the design and reference implementation for the enterprise-scale Infrastructure as Code (IaC) platform used to provision and manage AWS infrastructure across all Business Units at SpringFinancial.

## What This Platform Does

- Provisions AWS infrastructure consistently across 50+ Business Units, each with Dev / Staging / Prod accounts
- Enforces security baselines, networking standards, and compliance controls organization-wide
- Gives application teams a self-service path to provision common resources without writing Terraform
- Provides CI/CD guardrails — plan review, approval gates, and automated drift detection

## Repository Layout

```
SpringFinancial-IAC/          ← this repo (platform-iac)
├── README.md
├── docs/
│   ├── architecture.md
│   ├── deployment-workflow.md
│   ├── security-model.md
│   └── operational-model.md
├── diagrams/
│   ├── platform-architecture.md   (Mermaid source)
│   ├── repository-structure.md    (Mermaid source)
│   └── deployment-workflow.md     (Mermaid source)
└── examples/
    ├── terragrunt-layout.md
    └── repository-layout.md
```

In the full multi-repo design there are four GitHub repositories:

| Repository | Purpose |
|---|---|
| `springfinancial/platform-iac` | Terragrunt root — account/env wiring (this repo) |
| `springfinancial/terraform-modules` | Versioned, reusable Terraform modules |
| `springfinancial/github-workflows` | Reusable GitHub Actions workflow library |
| `springfinancial/service-catalog` | Self-service templates consumed by app teams |

## Quick Navigation

| Topic | Document |
|---|---|
| High-level design & repo strategy | [docs/architecture.md](docs/architecture.md) |
| End-to-end deployment flow | [docs/deployment-workflow.md](docs/deployment-workflow.md) |
| Auth, secrets, and governance | [docs/security-model.md](docs/security-model.md) |
| Module lifecycle, drift, emergency changes | [docs/operational-model.md](docs/operational-model.md) |
| Terragrunt folder layout | [examples/terragrunt-layout.md](examples/terragrunt-layout.md) |
| Full repo layout reference | [examples/repository-layout.md](examples/repository-layout.md) |
| Architecture diagram (Mermaid) | [diagrams/platform-architecture.md](diagrams/platform-architecture.md) |

## 30-Minute Walkthrough Order

1. [Architecture diagram](diagrams/platform-architecture.md) — orient on the big picture
2. [Repository strategy](docs/architecture.md#1-repository-strategy) — why hybrid, how teams own repos
3. [Terragrunt layout](examples/terragrunt-layout.md) — DRY across BUs and environments
4. [Module strategy](docs/architecture.md#4-reusable-module-strategy) — wrapper modules on top of community modules
5. [Deployment workflow](docs/deployment-workflow.md) — PR → plan → approve → apply
6. [Security model](docs/security-model.md) — OIDC, scoped roles, secrets rotation
7. [Self-service model](docs/architecture.md#16-developer-self-service) — how app teams consume the platform
8. [Operational model](docs/operational-model.md) — drift, emergency changes, day-2 ops
