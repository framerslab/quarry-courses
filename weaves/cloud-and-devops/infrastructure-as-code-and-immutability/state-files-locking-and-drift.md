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
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Operations as Code and Drift Detection'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
---

# State files, locking and drift

## In plain words

Declarative IaC tools rely on a state file to map logical code blocks to real cloud resource IDs; keeping that state in an encrypted, versioned remote backend with locking serializes concurrent state writes, while scheduled refresh-only checks flag live changes made outside IaC. [src:terraform-state] [src:aws-well-architected]

Because declarative plan-apply compares your HCL files against recorded cloud resource IDs, losing or corrupting the state file breaks Terraform's mapping to existing resources. Never commit terraform.tfstate to Git: Terraform state JSON can store sensitive values (such as initial database passwords or TLS private keys) in plaintext whenever Terraform writes them to state, and Git is a distributed version-control system that cannot enforce real-time exclusive locking across concurrent applies. [src:terraform-state]

A shared remote backend (such as encrypted, versioned object storage paired with lock files or a lock table) acquires an exclusive lease before modifying state and releases it on completion. Separating state files and IAM roles per environment (dev, staging, prod) keeps each environment's state and locks separate, and scheduled CI refresh-only plans (terraform plan -refresh-only -detailed-exitcode) return exit code 2 when live cloud attributes differ from recorded state. [src:terraform-state] [src:aws-well-architected]

## Picture

```quarry-visual
caption: Remote state locking prevents overlapping operations that require a lock on the same state, while refresh reads live resource attributes to detect drift. [src:terraform-state]
alt: 'Top-down flowchart showing a CI run acquiring a remote state lock, reading remote state, refreshing live cloud attributes, and branching at Run mode?: the Apply path updates resources via the Cloud API, writes a new state version, and releases the lock, while the Refresh-only path reports any drift without writing a new state version and releases the lock. [src:terraform-state]'
text: If another operation requiring a lock on the same state starts while the lock is held, the backend refuses the second lock acquisition until the first run releases it; a refresh-only drift check releases the lock whether or not drift is found, leaving remediation to a separate reviewed workflow. [src:terraform-state]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Lock[Acquire lock] --> Read[Read state]
        Read --> Ref[Refresh attrs]
        Ref --> Mode{Run mode?}
        Mode -->|Apply| App[Apply API]
        App --> Write[Write state]
        Write --> Rel[Release lock]
        Mode -->|Refresh-only| Rep[Report drift]
        Rep --> Rel
    title: Remote state lock and drift cycle
  alt: 'Top-down flowchart showing a CI run acquiring a remote state lock, reading remote state, refreshing live cloud attributes, and branching at Run mode?: the Apply path updates resources via the Cloud API, writes a new state version, and releases the lock, while the Refresh-only path reports any drift without writing a new state version and releases the lock. [src:terraform-state]'
```

![Top-down flowchart showing a CI run acquiring a remote state lock, reading remote state, refreshing live cloud attributes, and branching at Run mode?: the Apply path updates resources via the Cloud API, writes a new state version, and releases the lock, while the Refresh-only path reports any drift without writing a new state version and releases the lock.](./assets/diagrams/state-files-locking-and-drift-picture-1.svg)

## Why it works

Local state files stored on one engineer's laptop complicate team coordination and risk orphaned resource mappings if that laptop is lost. Undetected manual console edits (drift) can also be overwritten later when a subsequent IaC apply reconciles live resources back to Git configuration. [src:terraform-state] [src:aws-well-architected]

## The rule

Store IaC state in an encrypted, versioned remote backend with exclusive locking, isolate state files per environment, keep state files out of Git, and run scheduled refresh-only drift checks to flag manual edits so the team can codify or revert them in a separate reviewed step. [src:terraform-state]

## How to do it

1. Configure an encrypted, versioned remote state backend with native or lock-table locking (enabling bucket versioning on the storage bucket itself) and add *.tfstate* to .gitignore. [src:terraform-state]
2. Split state into separate files by environment (staging vs prod) and layer (network vs app) so each scope manages its own resources and IAM permissions. [src:aws-well-architected]
3. Restrict cloud console write permissions in production so routine changes flow through reviewed IaC pull requests. [src:aws-well-architected]
4. Schedule a daily CI drift job running terraform plan -refresh-only -detailed-exitcode (where exit code 2 signals refresh-only changes) to alert the team when live cloud settings diverge from recorded state. [src:terraform-state]

## Worked example

```quarry-example
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/remote-backend-and-drift
  title: Encrypted remote state backend with locking and scheduled drift check
  code: |-
    # backend.tf (enable versioning separately on the S3 bucket; keep *.tfstate* in .gitignore)
    terraform {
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
  text: These declarative HCL blocks emit no runtime output on their own. The backend block stores production network state outside Git in an encrypted S3 bucket with native lockfile locking (with bucket versioning enabled separately on the bucket) under an environment-specific key. Once aws_security_group.sg_app is applied and tracked in that state, a separate scheduled CI step running terraform plan -refresh-only -detailed-exitcode exits with 0 when live attributes match state, 1 on error, and 2 when out-of-band console edits cause live attributes to differ from state, flagging drift for a separate reviewed PR while cloud audit logs show who made the edit. [src:terraform-state] [src:aws-well-architected]
```

## Trace

```quarry-trace
caption: Trace four state-management failure modes and the control associated with each one. [src:terraform-state]
columns:
- Incident
- Root cause
- Operational control
rows:
- cells:
  - Secrets leaked in Git
  - Committed local tfstate file
  - Remote encrypted backend + .gitignore
  text: Terraform state JSON can contain sensitive values in plaintext when Terraform stores those values in state; marking a value sensitive redacts it from normal CLI output but leaves it eligible for storage in state. [src:terraform-state]
- cells:
  - Duplicate cloud resources
  - Two engineers ran apply at once
  - Exclusive remote state locking
  text: Locking rejects the second writer until the first finishes. [src:terraform-state]
- cells:
  - Emergency hotfix wiped
  - Console edit never ported to HCL
  - Scheduled drift check + PR codify
  text: Either codify the emergency fix in HCL or intentionally revert it. [src:aws-well-architected]
- cells:
  - Dev mistake broke prod
  - Shared monolithic state file
  - Separate state per environment
  text: Separate state files and IAM roles mean dev applies target only dev state rather than sharing production state and locks. [src:aws-well-architected]
```

## The trap

Clicking into the production cloud console to apply a quick fix during an incident without updating the IaC repository risks having a later pull request overwrite that fix when Terraform reconciles live resources back to Git. After any break-glass console change, run a refresh-only plan and codify the change in Git. [src:terraform-state] [src:aws-well-architected]

## Quick checks

```quarry-quick
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/qc-no-git-state
  q: Give two reasons why terraform.tfstate must never be committed to a Git repository.
  a: State files can store sensitive attributes (such as database passwords) in plaintext JSON, and Git cannot enforce real-time exclusive locking across concurrent applies.
  why: Encrypted remote backends store state outside Git with encryption at rest and acquire exclusive locks during state writes.
  cite: terraform-state
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/qc-drift-detect
  q: Someone opens port 22 on a production security group in the web console without touching Git. How does an IaC team detect this automatically?
  a: By running a scheduled read-only drift detection check (terraform plan -refresh-only -detailed-exitcode) in CI that alerts when exit code 2 signals refresh-only changes.
  why: A refresh-only plan compares recorded state against live cloud API attributes and exits with code 2 when differences are present.
  cite: terraform-state
- id: cloud-and-devops/infrastructure-as-code-and-immutability/state-files-locking-and-drift/qc-separate-state
  q: Why should dev, staging, and production each have their own isolated IaC state file?
  a: Separate state files mean a dev apply reads and writes only dev state, with its own locks and resource mappings separate from production.
  why: State isolation lets each environment use separate state locks and least-privilege IAM roles.
  cite: aws-well-architected
```
