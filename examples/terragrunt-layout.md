# Terragrunt Layout Reference

This document shows the full Terragrunt folder structure and key file contents for the `platform-iac` repository.

## Directory Tree

```
platform-iac/
├── live/
│   ├── terragrunt.hcl                    ← org root: backend, provider, common tags
│   ├── _baseline/                        ← shared baseline (included by all BUs)
│   │   ├── vpc/
│   │   │   └── terragrunt.hcl
│   │   ├── cloudwatch/
│   │   │   └── terragrunt.hcl
│   │   ├── guardduty/
│   │   │   └── terragrunt.hcl
│   │   ├── security-hub/
│   │   │   └── terragrunt.hcl
│   │   └── iam-baseline/
│   │       └── terragrunt.hcl
│   │
│   ├── bu-a/
│   │   ├── terragrunt.hcl                ← BU-A overrides (account IDs, BU tags)
│   │   ├── dev/
│   │   │   ├── env.hcl                   ← dev account ID, region, env name
│   │   │   ├── vpc/
│   │   │   │   └── terragrunt.hcl
│   │   │   ├── iam-baseline/
│   │   │   │   └── terragrunt.hcl
│   │   │   ├── cloudwatch/
│   │   │   │   └── terragrunt.hcl
│   │   │   └── ecs-cluster/
│   │   │       └── terragrunt.hcl
│   │   ├── staging/
│   │   │   ├── env.hcl
│   │   │   ├── vpc/
│   │   │   │   └── terragrunt.hcl
│   │   │   ├── rds/
│   │   │   │   └── terragrunt.hcl
│   │   │   └── ecs-cluster/
│   │   │       └── terragrunt.hcl
│   │   └── prod/
│   │       ├── env.hcl
│   │       ├── vpc/
│   │       │   └── terragrunt.hcl
│   │       ├── rds/
│   │       │   └── terragrunt.hcl
│   │       ├── ecs-cluster/
│   │       │   └── terragrunt.hcl
│   │       └── ecs-service-payments-api/
│   │           └── terragrunt.hcl
│   │
│   ├── bu-b/
│   │   ├── terragrunt.hcl
│   │   ├── dev/  ...
│   │   ├── staging/  ...
│   │   └── prod/  ...
│   │
│   └── bu-c/  ...
│
├── scripts/
│   ├── generate-drift-report.py
│   ├── scaffold-bu.sh                    ← creates new BU directory structure
│   └── version-lag-report.sh
│
├── .github/
│   ├── CODEOWNERS
│   └── workflows/
│       ├── plan.yml
│       └── apply.yml
│
└── .tool-versions                        ← pinned terraform + terragrunt versions
```

---

## Key File Contents

### `live/terragrunt.hcl` — Org Root

```hcl
locals {
  # Read account and environment identity from the nearest env.hcl
  env_vars    = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  bu_vars     = read_terragrunt_config(find_in_parent_folders("bu.hcl"))

  account_id  = local.env_vars.locals.account_id
  environment = local.env_vars.locals.environment
  region      = local.env_vars.locals.region
  bu          = local.bu_vars.locals.bu
  cost_center = local.bu_vars.locals.cost_center
}

# Backend generated for every component automatically
remote_state {
  backend = "s3"
  config = {
    bucket         = "springfinancial-tfstate-${local.account_id}"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = local.region
    encrypt        = true
    dynamodb_table = "terraform-locks"
    kms_key_id     = "alias/terraform-state"
  }
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
}

# Provider generated for every component automatically
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = "${local.region}"

  assume_role {
    role_arn     = "arn:aws:iam::${local.account_id}:role/TerraformDeployRole"
    session_name = "terragrunt-${local.bu}-${local.environment}"
  }

  default_tags {
    tags = {
      managed-by  = "terraform"
      bu          = "${local.bu}"
      environment = "${local.environment}"
      cost-center = "${local.cost_center}"
      repo        = "springfinancial/platform-iac"
    }
  }
}
EOF
}
```

---

### `live/bu-a/terragrunt.hcl` — BU Level

```hcl
# bu.hcl is read by the root terragrunt.hcl via find_in_parent_folders("bu.hcl")
# This file just sets BU-level locals consumed by child modules

locals {
  bu          = "bu-a"
  cost_center = "CC-1001"
  team_email  = "team-a@springfinancial.com"

  # Account IDs per environment — looked up by env.hcl
  account_ids = {
    dev     = "111111111111"
    staging = "222222222222"
    prod    = "333333333333"
  }
}
```

---

### `live/bu-a/prod/env.hcl` — Environment Level

```hcl
locals {
  environment = "prod"
  region      = "us-east-1"
  account_id  = "333333333333"
  aws_role_arn = "arn:aws:iam::333333333333:role/TerraformDeployRole"
}
```

---

### `live/_baseline/vpc/terragrunt.hcl` — Baseline VPC

```hcl
# This is the baseline definition. BU-level files include this
# and override only what differs (CIDR, AZs).

terraform {
  source = "git::https://github.com/springfinancial/terraform-modules.git//modules/networking/vpc?ref=vpc/v2.3.1"
}

inputs = {
  # Defaults — overridden by consuming BU
  enable_nat_gateway   = true
  single_nat_gateway   = false    # HA by default
  enable_vpn_gateway   = false
  enable_flow_logs     = true     # always on — security requirement
  flow_log_destination = "cloud-watch-logs"

  # Tags are merged from provider default_tags — no need to repeat here
}
```

---

### `live/bu-a/prod/vpc/terragrunt.hcl` — BU-A Prod VPC

```hcl
include "root" {
  path   = find_in_parent_folders()
  expose = true
}

# Pull in the baseline vpc definition
locals {
  baseline = read_terragrunt_config("${get_repo_root()}/live/_baseline/vpc/terragrunt.hcl")
}

terraform {
  source = local.baseline.terraform.source
}

inputs = merge(
  local.baseline.inputs,
  {
    # BU-A specific — the only things that change
    name               = "bu-a-prod"
    cidr               = "10.10.0.0/16"
    azs                = ["us-east-1a", "us-east-1b", "us-east-1c"]
    private_subnets    = ["10.10.0.0/20", "10.10.16.0/20", "10.10.32.0/20"]
    public_subnets     = ["10.10.48.0/24", "10.10.49.0/24", "10.10.50.0/24"]
    database_subnets   = ["10.10.51.0/24", "10.10.52.0/24", "10.10.53.0/24"]
    single_nat_gateway = false  # HA in prod
  }
)
```

---

### `live/bu-a/prod/rds/terragrunt.hcl` — BU-A Prod RDS

```hcl
include "root" {
  path   = find_in_parent_folders()
  expose = true
}

# Dependency on VPC — automatically pulls subnet IDs and security groups
dependency "vpc" {
  config_path = "../vpc"
  mock_outputs = {
    database_subnet_ids     = ["subnet-mock1", "subnet-mock2"]
    database_security_group = "sg-mock"
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
}

locals {
  env_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  env      = local.env_vars.locals.environment
}

terraform {
  source = "git::https://github.com/springfinancial/terraform-modules.git//modules/data/rds-cluster?ref=rds-cluster/v1.5.0"
}

inputs = {
  identifier          = "bu-a-payments"
  engine              = "aurora-postgresql"
  engine_version      = "15.4"

  # Env-conditional sizing
  instance_class      = local.env == "prod" ? "db.r6g.xlarge"  : "db.t4g.medium"
  instances           = local.env == "prod" ? { 1 = {}, 2 = {} } : { 1 = {} }
  multi_az            = local.env == "prod"
  backup_retention    = local.env == "prod" ? 30 : 7
  deletion_protection = local.env == "prod"
  skip_final_snapshot = local.env != "prod"

  # From VPC dependency
  subnet_ids         = dependency.vpc.outputs.database_subnet_ids
  security_group_ids = [dependency.vpc.outputs.database_security_group]

  # Secrets Manager secret is created by the module; value set separately
  manage_master_user_password = true
}
```

---

### `live/bu-a/prod/ecs-service-payments-api/terragrunt.hcl` — App Service (from Service Catalog)

```hcl
# This file was generated from the service-catalog template by:
#   template:    ecs-service
#   request:     requests/bu-a/prod/payments-api.yaml
#   rendered by: springfinancial/service-catalog render-and-pr.yml workflow
# Do not edit manually — update via service-catalog instead.

include "root" {
  path   = find_in_parent_folders()
  expose = true
}

dependency "vpc" {
  config_path = "../vpc"
  mock_outputs = {
    private_subnet_ids = ["subnet-mock1", "subnet-mock2"]
    app_security_group = "sg-mock"
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
}

dependency "ecs_cluster" {
  config_path = "../ecs-cluster"
  mock_outputs = {
    cluster_arn  = "arn:aws:ecs:us-east-1:000000000000:cluster/mock"
    cluster_name = "mock-cluster"
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
}

terraform {
  source = "git::https://github.com/springfinancial/terraform-modules.git//modules/compute/ecs-service?ref=ecs-service/v3.1.2"
}

inputs = {
  name          = "payments-api"
  cluster_arn   = dependency.ecs_cluster.outputs.cluster_arn
  cluster_name  = dependency.ecs_cluster.outputs.cluster_name

  cpu           = 512
  memory        = 1024
  desired_count = 3

  container_definitions = {
    payments-api = {
      image     = "333333333333.dkr.ecr.us-east-1.amazonaws.com/payments-api:latest"
      port      = 8080
      essential = true
      environment = {
        ENVIRONMENT = "prod"
        LOG_LEVEL   = "info"
      }
      secrets = {
        DB_PASSWORD = "arn:aws:secretsmanager:us-east-1:333333333333:secret:/prod/payments-api/db-password"
      }
    }
  }

  health_check_path  = "/health"
  subnet_ids         = dependency.vpc.outputs.private_subnet_ids
  security_group_ids = [dependency.vpc.outputs.app_security_group]

  # Load balancer is managed by a separate alb module — target group ARN passed in
  target_group_arn = dependency.alb.outputs.target_group_arn
}
```

---

## Running Terragrunt

### Plan a single component

```bash
cd live/bu-a/prod/vpc
terragrunt plan
```

### Plan all components in a BU environment

```bash
cd live/bu-a/prod
terragrunt run-all plan
```

### Apply all components in dependency order

```bash
cd live/bu-a/prod
terragrunt run-all apply --terragrunt-parallelism 5
```

### Validate all components in the entire live/ tree

```bash
cd live
terragrunt run-all validate --terragrunt-ignore-dependency-errors
```

### Apply only changed components (used in CI via changed-path detection)

```bash
# Example: only vpc changed
terragrunt apply --terragrunt-working-dir live/bu-a/prod/vpc -auto-approve
```
