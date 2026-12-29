---
id: "41268901-8ffa-53d4-b577-750397f0502d"
slug: declarative-iac-and-plan-apply
title: Declarative IaC and plan-apply
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: terraform-lang
    publisher: HashiCorp
    title: 'Terraform Documentation: Configuration Language and Plan/Apply Workflow'
    url: https://developer.hashicorp.com/terraform/language
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Infrastructure as Code'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
  - id: humble-farley
    publisher: Pearson / Addison-Wesley
    title: 'Jez Humble and David Farley: Continuous Delivery - Managing Infrastructure and Environments'
    url: https://www.pearson.com/en-us/subject-catalog/p/continuous-delivery-reliable-software-releases-through-build-test-and-deployment-automation/P200000009113/9780321601919
    accessed: "2026-12-09"
---

# Declarative IaC and plan-apply

## In plain words

Declarative Infrastructure as Code (IaC) expresses the desired end state of cloud resources in version-controlled files so tools like Terraform build a dependency graph, generate a change plan before invoking cloud mutation APIs, and reconcile live resources toward that configuration. [src:terraform-lang] [src:aws-well-architected]

Imperative scripts spell out step-by-step commands (create VPC, then create subnet, then create route) and require explicit guard logic to handle repeated runs cleanly. Declarative IaC describes your VPC, subnets, route tables, and security groups in versioned code so the tool builds a dependency graph and plans how to reach the desired state. When managed infrastructure still matches configuration and state, re-running a plan reports no changes, though out-of-band drift or provider behavior can still trigger diffs. [src:terraform-lang] [src:humble-farley]

Every change flows through a two-phase plan-and-apply cycle. Running `terraform plan` inside CI outputs the planned resource creates, updates, and destroys prior to merge. Applying a saved plan file executes the recorded set of planned actions instead of generating a fresh plan; Terraform rejects a saved plan if its recorded state has become stale since planning, though out-of-band cloud changes can still affect execution. Pay close attention to resources marked replace (`-/+`), because changing an immutable cloud attribute such as a subnet CIDR causes the tool to destroy and recreate that resource. [src:terraform-lang] [src:aws-well-architected]

## Picture

```quarry-visual
caption: Declarative IaC diffs desired code against current state in a reviewable plan before applying cloud API changes. [src:terraform-lang]
alt: Left-to-right flowchart from HCL Code to Plan Diff to the Review OK? diamond, where Yes goes to Apply and then Cloud API, while Fix loops back to HCL Code. [src:terraform-lang]
text: The generated plan enumerates every planned resource create, update, and destroy-and-recreate replacement before cloud mutation APIs are invoked. [src:terraform-lang]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        HCL[HCL Code] --> Plan[Plan Diff]
        Plan --> Rev{Review OK?}
        Rev -->|Yes| App[Apply]
        App --> API[Cloud API]
        Rev -.->|Fix| HCL
    title: Declarative IaC plan-apply loop
  alt: 'Flowchart from HCL Code to Plan Diff to Review OK? diamond: Yes goes to Apply then Cloud API; dashed Fix returns to HCL Code. [src:terraform-lang]'
```

![Flowchart from HCL Code to Plan Diff to Review OK? diamond: Yes goes to Apply then Cloud API; dashed Fix returns to HCL Code.](./assets/diagrams/declarative-iac-and-plan-apply-picture-1.svg)

## Why it works

Manual console edits store no configuration history in git alongside application code. Storing desired cloud state in declarative IaC files records infrastructure definitions in the repository and emits explicit plan diffs before apply runs. [src:aws-well-architected] [src:humble-farley]

## The rule

Manage cloud infrastructure declaratively in Git, inspect every plan output (especially any destroy or replace line) in peer review, and apply only the reviewed plan artifact. [src:terraform-lang] [src:aws-well-architected]

## How to do it

1. Define cloud providers with pinned version constraints and declare resources using references (such as aws_vpc.main.id) so the engine infers creation order. [src:terraform-lang]
2. Run terraform fmt, terraform init, terraform validate, and terraform plan -out=tfplan in CI on every pull request. [src:terraform-lang]
3. Review the plan summary for unexpected destroy (-) or replace (-/+) actions, especially on stateful databases and VPCs. [src:terraform-lang]
4. Run terraform apply tfplan on the saved plan file after approval so Terraform applies the reviewed actions and rejects the plan if recorded state became stale. [src:aws-well-architected]

## Worked example

```quarry-example
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/terraform-vpc-plan
  title: Declarative HCL VPC + subnet definition and plan diff output
  code: |-
    resource "aws_vpc" "main" {
      cidr_block           = "10.30.0.0/16"
      enable_dns_hostnames = true
      tags                 = { Env = "staging" }
    }

    resource "aws_subnet" "app_a" {
      vpc_id            = aws_vpc.main.id
      cidr_block        = "10.30.10.0/24"
      availability_zone = "us-east-1a"
    }
  stdin: ""
  output: |-
    Illustrative schematic plan output for an initialized AWS configuration with empty state: [src:terraform-lang]
    $ terraform plan -out=tfplan
      + aws_vpc.main     (cidr_block = "10.30.0.0/16")
      + aws_subnet.app_a (depends on aws_vpc.main.id)
    Plan: 2 to add, 0 to change, 0 to destroy.

    $ terraform plan  # fresh plan after a successful apply while live state still matches config
    No changes. Your infrastructure matches the configuration.
  text: In an initialized AWS configuration with empty state, referencing aws_vpc.main.id tells Terraform to plan two additions and create the VPC before the subnet; after a successful apply, a fresh plan reports no changes while managed infrastructure still matches configuration, though one no-change plan does not prove full idempotency under every edge case. [src:terraform-lang]
```

## Trace

```quarry-trace
caption: Read Terraform plan symbols to distinguish additive or in-place updates from destructive replacements. [src:terraform-lang]
columns:
- Plan symbol
- Planned action
- Operational check
rows:
- cells:
  - + (create)
  - Creates new cloud resource
  - Verify naming, region, cost, and permissions
  text: Matching CIDR and tag policies verifies those policies only; check naming, region, cost, and permissions separately. [src:terraform-lang]
- cells:
  - ~ (update)
  - Modifies attribute in place
  - Confirm whether service restarts
  text: Terraform updates the resource in place without replacing it; the provider determines how the update happens, and the service may restart. [src:terraform-lang]
- cells:
  - -/+ (replace)
  - Destroys then recreates
  - HIGH RISK on DBs; check downtime
  text: Triggered by immutable fields like subnet CIDR or DB engine. [src:terraform-lang]
- cells:
  - '- (destroy)'
  - Deletes live cloud resource
  - Verify removal is intentional
  text: Setting lifecycle prevent_destroy = true causes Terraform to reject plans that attempt to destroy the resource. [src:terraform-lang]
```

## The trap

Running terraform apply -auto-approve blindly in automation without reviewing or pinning the saved plan file can trigger an unintended -/+ replace on a production database when a parameter forces replacement. Add lifecycle { prevent_destroy = true } on stateful resources so Terraform rejects plans that attempt to destroy them, and require explicit human review on destructive plans. [src:terraform-lang]

## Quick checks

```quarry-quick
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/qc-declarative-vs-imperative
  q: How does declarative IaC differ from an imperative shell script calling cloud CLI commands?
  a: Declarative IaC describes the desired end state and lets the tool build a dependency graph and plan how to reach it, whereas an imperative script specifies literal commands and requires extra logic to handle repeated runs cleanly.
  why: The declarative engine compares desired configuration with recorded state to plan changes, though declarative IaC does not guarantee a minimal diff or idempotent behavior in every case.
  cite: terraform-lang
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/qc-replace-symbol
  q: In a Terraform plan output, a production RDS database is marked -/+ (must be replaced). What will happen if you apply this plan?
  a: Terraform will destroy the existing database instance and create a new one, risking downtime.
  why: The -/+ marker signals that a changed attribute cannot be updated in place and forces destruction plus recreation.
  cite: terraform-lang
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/qc-saved-plan
  q: Why should CI run terraform apply tfplan against the saved plan file rather than running a fresh terraform apply after approval?
  a: Applying the saved plan uses the reviewed set of planned actions rather than generating a fresh plan that can differ from review; Terraform rejects a saved plan if its recorded state is stale, though out-of-band cloud changes can still affect the outcome.
  why: A fresh terraform apply without the saved file re-computes the diff and could introduce unreviewed changes.
  cite: aws-well-architected
```
