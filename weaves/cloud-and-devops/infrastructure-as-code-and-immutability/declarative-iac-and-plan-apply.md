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
  - id: terraform-intro
    publisher: HashiCorp
    title: 'Terraform Documentation: What is Terraform?'
    url: https://developer.hashicorp.com/terraform/intro
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-plan
    publisher: HashiCorp
    title: 'Terraform Documentation: terraform plan command'
    url: https://developer.hashicorp.com/terraform/cli/commands/plan
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-automation
    publisher: HashiCorp
    title: 'Terraform Tutorials: Running Terraform in automation'
    url: https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-apply-tutorial
    publisher: HashiCorp
    title: 'Terraform Tutorials: Apply Terraform configuration'
    url: https://developer.hashicorp.com/terraform/tutorials/cli/apply
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-lifecycle
    publisher: HashiCorp
    title: 'Terraform Documentation: lifecycle meta-argument reference'
    url: https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-style
    publisher: HashiCorp
    title: 'Terraform Documentation: Style Guide'
    url: https://developer.hashicorp.com/terraform/language/style
    accessed: "2026-12-24"
    license: All rights reserved
  - id: hashicorp-iac
    publisher: HashiCorp
    title: 'HashiCorp Well-Architected Framework: Use infrastructure as code'
    url: https://developer.hashicorp.com/well-architected-framework/define-and-automate-processes/define/as-code/infrastructure
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ms-learn-imperative
    publisher: Microsoft Learn
    title: Understand imperative versus declarative configuration
    url: https://learn.microsoft.com/en-us/training/modules/explore-infrastructure-code-configuration-management/4-understand-imperative-versus-declarative-configuration
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ms-learn-idempotent
    publisher: Microsoft Learn
    title: Understand idempotent configuration
    url: https://learn.microsoft.com/en-us/training/modules/explore-infrastructure-code-configuration-management/5-understand-idempotent-configuration
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-terraform-structure
    publisher: Amazon Web Services
    title: 'AWS Prescriptive Guidance, Best practices for using the Terraform AWS Provider: Best practices for code base structure and organization'
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/structure.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-template
    publisher: Amazon Web Services
    title: 'AWS CodeBuild User Guide: CloudFormation VPC template'
    url: https://docs.aws.amazon.com/codebuild/latest/userguide/cloudformation-vpc-template.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-create-subnet
    publisher: Amazon Web Services
    title: 'Amazon EC2 API Reference: CreateSubnet'
    url: https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateSubnet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-rds-settings
    publisher: Amazon Web Services
    title: 'Amazon RDS User Guide: Settings for DB instances'
    url: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ModifyInstance.Settings.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: google-provider-diffs
    publisher: Google
    title: 'Magic Modules: Fix diffs'
    url: https://googlecloudplatform.github.io/magic-modules/develop/diffs/
    accessed: "2026-12-24"
    license: All rights reserved
---

# Declarative IaC and plan-apply

## In plain words

Declarative Infrastructure as Code (IaC) expresses the desired end state of cloud resources in version-controlled files so tools like Terraform build a dependency graph, generate a change plan before invoking cloud mutation APIs, and reconcile live resources toward that configuration. [src:terraform-intro]

Imperative scripts spell out step-by-step commands (create VPC, then create subnet, then create route) and often need explicit guard logic to handle repeated runs cleanly. [src:ms-learn-imperative] [src:ms-learn-idempotent] Declarative IaC describes your VPC, subnets, route tables, and security groups in versioned code so the tool builds a dependency graph and plans how to reach the desired state. [src:terraform-intro] [src:aws-vpc-template] When managed infrastructure still matches configuration and state, re-running a plan reports no changes, though out-of-band drift or provider behavior can still trigger diffs. [src:terraform-plan] [src:terraform-lifecycle] [src:google-provider-diffs]

Every change flows through a two-phase plan-and-apply cycle. [src:terraform-automation] Running `terraform plan` inside CI outputs the planned resource creates, updates, and destroys prior to merge. [src:terraform-plan] [src:terraform-automation] Applying a saved plan file executes the recorded set of planned actions instead of generating a fresh plan; Terraform rejects a saved plan if its recorded state has become stale since planning, though out-of-band cloud changes can still affect execution. [src:terraform-automation] [src:terraform-apply-tutorial] Pay close attention to resources marked replace (`-/+`), because changing an immutable cloud attribute such as a subnet CIDR causes the tool to destroy and recreate that resource. [src:terraform-plan] [src:terraform-lifecycle] [src:aws-create-subnet]

## Picture

```quarry-visual
caption: Declarative IaC diffs desired code against current state in a reviewable plan before applying cloud API changes. [src:terraform-plan]
alt: Left-to-right flowchart from HCL Code to Plan Diff to the Review OK? diamond, where Yes goes to Apply and then Cloud API, while Fix loops back to HCL Code.
text: The generated plan enumerates every planned resource create, update, and destroy-and-recreate replacement before cloud mutation APIs are invoked. [src:terraform-plan]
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
  alt: 'Flowchart from HCL Code to Plan Diff to Review OK? diamond: Yes goes to Apply then Cloud API; dashed Fix returns to HCL Code.'
```

![Flowchart from HCL Code to Plan Diff to Review OK? diamond: Yes goes to Apply then Cloud API; dashed Fix returns to HCL Code.](./assets/diagrams/declarative-iac-and-plan-apply-picture-1.svg)

## Why it works

Manual console edits store no configuration history in git alongside application code. Storing desired cloud state in declarative IaC files records infrastructure definitions in the repository and emits explicit plan diffs before apply runs. [src:hashicorp-iac] [src:terraform-intro]

## The rule

Manage cloud infrastructure declaratively in Git, inspect every plan output (especially any destroy or replace line) in peer review, and apply only the reviewed plan artifact. [src:hashicorp-iac] [src:terraform-automation]

## How to do it

1. Define cloud providers with pinned version constraints and declare resources using references (such as aws_vpc.main.id) so the engine infers creation order. [src:terraform-lang] [src:terraform-style]
2. Run terraform fmt -check, terraform init, terraform validate, and terraform plan in CI on every pull request, and save a plan with -out=tfplan only in the run that will apply it. [src:terraform-automation] [src:terraform-style] [src:aws-terraform-structure]
3. Review every planned action, not only the summary counts, for an unexpected destroy (-) or replace (-/+), especially on stateful databases and VPCs. [src:terraform-plan] [src:terraform-lifecycle] [src:terraform-intro]
4. Run terraform apply tfplan on the saved plan file after approval so Terraform applies the reviewed actions and rejects the plan if recorded state became stale. [src:terraform-automation]

## Worked example

```quarry-example
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/terraform-vpc-plan
  title: Declarative HCL VPC + subnet definition and plan diff output
  code: |-
    provider "aws" {
      region = "us-east-1"
    }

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
    Illustrative schematic plan output for an initialized AWS configuration with empty state:
    $ terraform plan -out=tfplan
      + aws_vpc.main     (cidr_block = "10.30.0.0/16")
      + aws_subnet.app_a (depends on aws_vpc.main.id)
    Plan: 2 to add, 0 to change, 0 to destroy.

    $ terraform plan  # fresh plan after a successful apply while live state still matches config
    No changes. Your infrastructure matches the configuration.
  text: In an initialized AWS configuration with empty state, referencing aws_vpc.main.id tells Terraform to plan two additions and create the VPC before the subnet; [src:terraform-lang] after a successful apply, a fresh plan reports no changes while managed infrastructure still matches configuration, [src:terraform-plan] though one no-change plan does not prove full idempotency under every edge case.
```

## Trace

```quarry-trace
caption: Read Terraform plan symbols to distinguish additive or in-place updates from destructive replacements. [src:terraform-plan]
columns:
- Plan symbol
- Planned action
- Operational check
rows:
- cells:
  - + (create)
  - Creates new cloud resource
  - Verify naming, region, cost, and permissions
  text: Matching CIDR and tag policies verifies those policies only; check naming, region, cost, and permissions separately.
- cells:
  - ~ (update)
  - Modifies attribute in place
  - Confirm whether service restarts
  text: The provider decides how the update happens, so a changed database setting can restart the service. [src:terraform-plan] [src:terraform-apply-tutorial] [src:aws-rds-settings]
- cells:
  - -/+ (replace)
  - Destroys then recreates
  - 'HIGH RISK on DBs: data loss, downtime'
  text: Often triggered by a changed field that cannot be updated in place, like a subnet CIDR or an EC2 instance's AMI. [src:aws-create-subnet] [src:terraform-plan] [src:terraform-lifecycle]
- cells:
  - '- (destroy)'
  - Deletes live cloud resource
  - Verify removal is intentional
  text: Setting lifecycle prevent_destroy = true causes Terraform to reject plans that attempt to destroy the resource while its block stays in the configuration; deleting the block takes the protection away with it. [src:terraform-lifecycle]
```

## The trap

Running terraform apply -auto-approve blindly in automation without reviewing or pinning the saved plan file can trigger an unintended -/+ replace on a production database when a parameter forces replacement. [src:terraform-automation] [src:terraform-lifecycle] Add lifecycle { prevent_destroy = true } on stateful resources so Terraform rejects plans that attempt to destroy them while their blocks stay in the configuration, and require explicit human review on destructive plans. [src:terraform-lifecycle] [src:terraform-automation]

## Quick checks

```quarry-quick
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/qc-declarative-vs-imperative
  q: How does declarative IaC differ from an imperative shell script calling cloud CLI commands?
  a: Declarative IaC describes the desired end state and lets the tool build a dependency graph and plan how to reach it, whereas an imperative script specifies literal commands and often needs extra logic to handle repeated runs cleanly.
  why: The declarative engine compares desired configuration with recorded state to plan changes, though declarative IaC does not guarantee a minimal diff or idempotent behavior in every case.
  cite: terraform-lang
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/qc-replace-symbol
  q: In a Terraform plan output, a production RDS database is marked -/+ (must be replaced). What will happen if you apply this plan?
  a: Terraform will destroy the existing database instance and create a new one, risking downtime and the loss of any data that is not restored from a backup.
  why: The -/+ marker means destroy and then create. A changed attribute that cannot be updated in place is a common cause, and a requested replacement shows the same marker.
  cite: terraform-plan
- id: cloud-and-devops/infrastructure-as-code-and-immutability/declarative-iac-and-plan-apply/qc-saved-plan
  q: Why should CI run terraform apply tfplan against the saved plan file rather than running a fresh terraform apply after approval?
  a: Applying the saved plan uses the reviewed set of planned actions rather than generating a fresh plan that can differ from review; Terraform rejects a saved plan if its recorded state is stale, though out-of-band cloud changes can still affect the outcome.
  why: Someone can edit a live resource between the review and the apply, and a fresh plan would then hold actions that nobody reviewed.
  cite: terraform-automation
```
