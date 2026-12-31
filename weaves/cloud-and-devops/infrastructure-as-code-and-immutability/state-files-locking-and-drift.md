---
id: "8a82505a-85ba-5d30-8221-912fc279afe0"
slug: state-files-locking-and-drift
title: State files, locking and drift
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: terraform-state
    publisher: HashiCorp
    title: 'Terraform Documentation: State, Backends, Locking, and Drift'
    url: https://developer.hashicorp.com/terraform/language/state
    accessed: "2026-12-09"
  - id: terraform-locking
    publisher: HashiCorp
    title: 'Terraform Documentation: State Locking'
    url: https://developer.hashicorp.com/terraform/language/state/locking
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-s3-backend
    publisher: HashiCorp
    title: 'Terraform Documentation: S3 backend'
    url: https://developer.hashicorp.com/terraform/language/backend/s3
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-sensitive-data
    publisher: HashiCorp
    title: 'Terraform Documentation: Manage sensitive data in your configuration'
    url: https://developer.hashicorp.com/terraform/language/manage-sensitive-data
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-plan
    publisher: HashiCorp
    title: 'Terraform Documentation: terraform plan command'
    url: https://developer.hashicorp.com/terraform/cli/commands/plan
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-drift-tutorial
    publisher: HashiCorp
    title: 'Terraform Tutorials: Manage resource drift'
    url: https://developer.hashicorp.com/terraform/tutorials/state/resource-drift
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-style
    publisher: HashiCorp
    title: 'Terraform Documentation: Style Guide'
    url: https://developer.hashicorp.com/terraform/language/style
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-terraform-backend
    publisher: Amazon Web Services
    title: 'AWS Prescriptive Guidance, Best practices for using the Terraform AWS Provider: Backend best practices'
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/backend.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-terraform-security
    publisher: Amazon Web Services
    title: 'AWS Prescriptive Guidance, Best practices for using the Terraform AWS Provider: Security best practices'
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/security.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL08-BP04 Deploy using immutable infrastructure'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel08-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-cloudtrail
    publisher: Amazon Web Services
    title: 'AWS CloudTrail User Guide: What Is AWS CloudTrail?'
    url: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: google-terraform-operations
    publisher: Google Cloud
    title: Best practices for Terraform operations
    url: https://docs.cloud.google.com/docs/terraform/best-practices/operations
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-terraform-security
    publisher: Google Cloud
    title: Best practices for security (Terraform on Google Cloud)
    url: https://docs.cloud.google.com/docs/terraform/best-practices/security
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# State files, locking and drift

## In plain words

Declarative IaC tools such as Terraform rely on a state file to map logical code blocks to real cloud resource IDs; [src:terraform-state] keeping that state in an encrypted, versioned remote backend with locking serializes concurrent state writes, [src:aws-terraform-backend] while scheduled refresh-only checks flag live changes made outside IaC. [src:terraform-drift-tutorial] [src:aws-terraform-security]

Because declarative plan-apply compares your HCL files against recorded cloud resource IDs, losing or corrupting the state file breaks Terraform's mapping to existing resources. [src:terraform-state] [src:google-terraform-operations] Never commit terraform.tfstate to Git: Terraform state JSON can store sensitive values (such as initial database passwords or TLS private keys) in plaintext whenever Terraform writes them to state, [src:terraform-state] [src:terraform-sensitive-data] [src:google-terraform-security] and Git cannot enforce real-time exclusive locking across concurrent applies. [src:terraform-style]

A shared remote backend (such as encrypted, versioned object storage paired with lock files or, in older setups, a lock table) acquires an exclusive lock before modifying state and releases it on completion. [src:terraform-s3-backend] [src:aws-terraform-backend] [src:terraform-locking] Separating state files and IAM roles per environment (dev, staging, prod) keeps each environment's state and locks separate, [src:aws-terraform-backend] [src:aws-terraform-security] and a scheduled CI job (terraform plan -refresh-only -detailed-exitcode) returns exit code 2 and lists the differences when a refresh would change the recorded state, usually because someone changed a live setting outside Terraform. [src:aws-terraform-security] [src:terraform-plan] [src:terraform-drift-tutorial]

## Picture

```quarry-visual
caption: Remote state locking prevents overlapping operations that require a lock on the same state, while a run that makes its own plan reads live resource attributes to detect drift. [src:terraform-locking] [src:terraform-drift-tutorial]
alt: 'Top-down flowchart showing a CI run that makes its own plan. It acquires a remote state lock, reads remote state, refreshes live cloud attributes, and branches at Run mode?: the Plan + apply path updates resources via the Cloud API, writes a new state version, and releases the lock, while the Refresh-only path reports any drift without writing a new state version and releases the lock.'
text: If another operation requiring a lock on the same state starts while the lock is held, the backend refuses the second lock acquisition until the first run releases it; [src:aws-terraform-backend] a refresh-only drift check releases the lock whether or not drift is found, leaving remediation to a separate reviewed workflow. [src:aws-terraform-backend] [src:aws-terraform-security] [src:terraform-drift-tutorial]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Lock[Acquire lock] --> Read[Read state]
        Read --> Ref[Refresh attrs]
        Ref --> Mode{Run mode?}
        Mode -->|Plan + apply| App[Apply API]
        App --> Write[Write state]
        Write --> Rel[Release lock]
        Mode -->|Refresh-only| Rep[Report drift]
        Rep --> Rel
    title: Remote state lock and drift cycle
  alt: 'Top-down flowchart showing a CI run that makes its own plan. It acquires a remote state lock, reads remote state, refreshes live cloud attributes, and branches at Run mode?: the Plan + apply path updates resources via the Cloud API, writes a new state version, and releases the lock, while the Refresh-only path reports any drift without writing a new state version and releases the lock.'
```

![Top-down flowchart showing a CI run that makes its own plan. It acquires a remote state lock, reads remote state, refreshes live cloud attributes, and branches at Run mode?: the Plan + apply path updates resources via the Cloud API, writes a new state version, and releases the lock, while the Refresh-only path reports any drift without writing a new state version and releases the lock.](./assets/diagrams/state-files-locking-and-drift-picture-1.svg)

## Why it works

Local state files stored on one engineer's laptop complicate team coordination and risk orphaned resource mappings if that laptop is lost. [src:terraform-state] Undetected manual console edits (drift) can also be overwritten later when a subsequent IaC apply reconciles live resources back to Git configuration. [src:terraform-drift-tutorial]

## The rule

Store IaC state in an encrypted, versioned remote backend with exclusive locking, isolate state files per environment, [src:aws-terraform-backend] keep state files out of Git, [src:terraform-style] and run scheduled refresh-only drift checks to flag manual edits so the team can codify or revert them in a separate reviewed step. [src:terraform-drift-tutorial] [src:aws-terraform-security]

## How to do it

1. Configure an encrypted, versioned remote state backend with native lock-file locking (DynamoDB lock tables are deprecated), enable bucket versioning on the storage bucket itself, [src:terraform-s3-backend] and add *.tfstate* to .gitignore. [src:terraform-style]
2. Split state into separate files by environment (staging vs prod) and layer (network vs app) so each scope manages its own resources and IAM permissions. [src:terraform-style] [src:aws-terraform-security]
3. Restrict cloud console write permissions in production so routine changes flow through reviewed IaC pull requests. [src:aws-well-architected] [src:aws-terraform-security]
4. Schedule a daily CI drift job running terraform plan -refresh-only -detailed-exitcode, and alert the team on exit code 2, which means that a refresh would change the recorded state. The plan shows which values. [src:aws-terraform-security] [src:terraform-drift-tutorial] [src:terraform-plan]

## Worked example

```quarry-example
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/remote-backend-and-drift
  title: Encrypted remote state backend with locking and scheduled drift check
  code: |-
    # backend.tf (enable versioning separately on the S3 bucket; keep *.tfstate* in .gitignore)
    terraform {
      required_version = ">= 1.11"
      backend "s3" {
        bucket       = "acme-iac-state-prod"
        key          = "network/prod/terraform.tfstate"
        region       = "us-east-1"
        encrypt      = true
        use_lockfile = true
      }
    }

    # security.tf (tracked resource managed in this isolated prod state)
    variable "vpc_id" {
      type = string
    }

    variable "lb_sg_id" {
      type = string
    }

    resource "aws_security_group" "sg_app" {
      name   = "prod-app-sg"
      vpc_id = var.vpc_id
      ingress {
        from_port       = 8080
        to_port         = 8080
        protocol        = "tcp"
        security_groups = [var.lb_sg_id]
      }
    }
  stdin: ""
  output: ""
  text: These declarative HCL blocks emit no runtime output on their own. The backend block stores production network state outside Git in an encrypted S3 bucket with native lockfile locking (with bucket versioning enabled separately on the bucket) under an environment-specific key. [src:terraform-s3-backend] Once aws_security_group.sg_app is applied and tracked in that state, a separate scheduled CI step running terraform plan -refresh-only -detailed-exitcode exits with 0 when a refresh would leave the recorded state unchanged, 1 on error, and 2 when it would change it, as after a console edit to this group's ingress rules, [src:terraform-plan] flagging it for a separate reviewed PR [src:aws-terraform-security] while cloud audit logs show which user or role session made the edit. [src:aws-cloudtrail] CI has to pass vpc_id and lb_sg_id to this step, as it does to apply.
```

## Trace

```quarry-trace
caption: Trace four state-management failure modes and the control associated with each one.
columns:
- Incident
- Root cause
- Operational control
rows:
- cells:
  - Secrets leaked in Git
  - Committed local tfstate file
  - Remote encrypted backend + .gitignore
  text: Terraform state JSON can contain sensitive values in plaintext when Terraform stores those values in state; marking a value sensitive redacts it from normal CLI output but leaves it eligible for storage in state. [src:terraform-state] [src:terraform-sensitive-data]
- cells:
  - Duplicate cloud resources
  - Two engineers ran apply at once
  - Exclusive remote state locking
  text: Without the lock, both runs can plan from the same old state, and each can then create the same resource. [src:aws-terraform-backend]
- cells:
  - Emergency hotfix wiped
  - Console edit never ported to HCL
  - Scheduled drift check + PR codify
  text: Either codify the emergency fix in HCL or intentionally revert it. [src:terraform-drift-tutorial] [src:aws-terraform-security]
- cells:
  - Dev mistake broke prod
  - Shared monolithic state file
  - Separate state and a separate cloud role per environment
  text: 'The role does the guarding: with rights on dev resources only, a dev run that tries to change a production resource is refused. [src:aws-terraform-backend] [src:aws-terraform-security]'
```

## The trap

Clicking into the production cloud console to apply a quick fix during an incident without updating the IaC repository risks having a later pull request overwrite that fix when Terraform reconciles live resources back to Git. [src:terraform-drift-tutorial] After any break-glass console change, run a refresh-only plan and codify the change in Git. [src:terraform-plan] [src:terraform-drift-tutorial]

## Quick checks

```quarry-quick
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/qc-no-git-state
  q: Give two reasons why terraform.tfstate must never be committed to a Git repository.
  a: State files can store sensitive attributes (such as database passwords) in plaintext JSON, and Git cannot enforce real-time exclusive locking across concurrent applies.
  why: A remote backend keeps state outside Git, can encrypt it at rest, and, with locking enabled, lets one writer at a time change it.
  cite: terraform-state
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/qc-drift-detect
  q: Terraform declares the ingress rules of a production security group. Someone opens port 22 on it in the web console without touching Git. How does an IaC team detect this automatically?
  a: By running a scheduled read-only drift check (terraform plan -refresh-only -detailed-exitcode) in CI that alerts on exit code 2, which means that a refresh would change the recorded state.
  why: The check reads the live rules through the cloud API and compares them with recorded state, where the port 22 rule is absent.
  cite: aws-terraform-security
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/qc-separate-state
  q: Why should dev, staging, and production each have their own isolated IaC state file?
  a: When each environment's run selects its own state file, a dev apply works on dev state, with its own locks and resource mappings, and leaves production state alone.
  why: Give each environment its own cloud role as well. The role is what keeps a dev run from changing production resources.
  cite: aws-terraform-backend
```
