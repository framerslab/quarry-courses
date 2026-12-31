---
id: "5016186d-32db-5897-bd40-562c547749bd"
slug: immutable-servers-and-env-parity
title: Immutable servers and parity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: humble-farley
    publisher: Pearson / InformIT
    title: 'Jez Humble and David Farley: Continuous Delivery, chapter 5: Deployment Pipeline Practices'
    url: https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3
    accessed: "2026-12-24"
    license: All rights reserved
  - id: twelve-factor
    publisher: "12factor.net"
    title: 'The Twelve-Factor App: X. Dev/prod parity'
    url: https://12factor.net/dev-prod-parity
    accessed: "2026-12-24"
    license: All rights reserved
  - id: twelve-factor-config
    publisher: "12factor.net"
    title: 'The Twelve-Factor App: III. Config'
    url: https://12factor.net/config
    accessed: "2026-12-24"
    license: All rights reserved
  - id: terraform-style
    publisher: HashiCorp
    title: 'Terraform Documentation: Style Guide'
    url: https://developer.hashicorp.com/terraform/language/style
    accessed: "2026-12-24"
    license: All rights reserved
  - id: hashicorp-immutable
    publisher: HashiCorp
    title: 'HashiCorp Well-Architected Framework: Create immutable infrastructure'
    url: https://developer.hashicorp.com/well-architected-framework/define-and-automate-processes/define/immutable-infrastructure
    accessed: "2026-12-24"
    license: All rights reserved
  - id: hashicorp-immutable-containers
    publisher: HashiCorp
    title: 'HashiCorp Well-Architected Framework: Create immutable containers'
    url: https://developer.hashicorp.com/well-architected-framework/define-and-automate-processes/define/immutable-infrastructure/containers
    accessed: "2026-12-24"
    license: All rights reserved
  - id: hashicorp-cicd
    publisher: HashiCorp
    title: 'HashiCorp Well-Architected Framework: Implement CI/CD'
    url: https://developer.hashicorp.com/well-architected-framework/define-and-automate-processes/automate/cicd
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL08-BP04 Deploy using immutable infrastructure'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel08-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-sec06-bp03
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: SEC06-BP03 Reduce manual management and interactive access'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec06-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-cloudwatch-agent
    publisher: Amazon Web Services
    title: 'Amazon CloudWatch User Guide: Collect metrics, logs, and traces using the CloudWatch agent'
    url: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-asg-instance-refresh
    publisher: Amazon Web Services
    title: 'Amazon EC2 Auto Scaling User Guide: How an instance refresh works in an Auto Scaling group'
    url: https://docs.aws.amazon.com/autoscaling/ec2/userguide/instance-refresh-overview.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-asg-health-checks
    publisher: Amazon Web Services
    title: 'Amazon EC2 Auto Scaling User Guide: Health checks for instances in an Auto Scaling group'
    url: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: fowler-snowflake-server
    publisher: Martin Fowler
    title: Snowflake Server
    url: https://martinfowler.com/bliki/SnowflakeServer.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-waf-iac
    publisher: Microsoft Learn
    title: 'Azure Well-Architected Framework: Architecture strategies for using infrastructure as code'
    url: https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/infrastructure-as-code-design
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-waf-environment-costs
    publisher: Microsoft Learn
    title: 'Azure Well-Architected Framework: Architecture strategies for optimizing environment costs'
    url: https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/optimize-environment-costs
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgresql-explain
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Using EXPLAIN'
    url: https://www.postgresql.org/docs/current/using-explain.html
    accessed: "2026-12-23"
    license: PostgreSQL License
---

# Immutable servers and parity

## In plain words

Immutable infrastructure replaces servers and container images with fresh, versioned builds rather than patching running hosts over SSH, while reusable IaC modules let dev, staging, and production share the same topology and backing-service engines. [src:hashicorp-immutable] [src:terraform-style] [src:twelve-factor]

Servers patched by hand over time can become unique snowflakes whose undocumented package versions and manual tweaks are hard to reproduce when the hardware fails. [src:fowler-snowflake-server] [src:aws-well-architected] To apply a security update, you build a new version of the image that holds the affected package (a VM image for the host's own system, a container image for libraries packed into it), test it in staging, roll out new instances, and terminate the old ones. [src:hashicorp-immutable] [src:hashicorp-cicd] [src:aws-asg-instance-refresh]

Environment parity means dev, staging, and production share pinned IaC modules, backing-service engines, and security architecture [src:terraform-style] [src:twelve-factor] [src:humble-farley] while keeping environment-specific parameters (such as environment name, network settings, credentials, endpoints, replica count, and instance size) explicit. [src:azure-waf-iac] [src:humble-farley] [src:twelve-factor-config] Substituting a different database engine or disabling TLS and IAM checks in staging can leave query, permission, and network bugs untested until production release. [src:twelve-factor] [src:azure-waf-environment-costs] [src:humble-farley] A separate state file and a separate cloud role for each environment keep a staging run away from production. [src:terraform-style]

## Picture

```quarry-visual
caption: Compare mutable in-place server administration against immutable image replacement across four operational practices.
alt: Table comparing Mutable host and Immutable image across Patching, Rollback, In-place drift, and Env parity (using Shared modules).
drawing:
  kind: value_rows
  params:
    headings:
    - Practice
    - Mutable host
    - Immutable image
    rows:
    - - Patching
      - SSH in-place
      - Rebuild image
    - - Rollback
      - Undo scripts
      - Redeploy digest
    - - In-place drift
      - Can build up
      - Fresh rollout
    - - Env parity
      - Can diverge
      - Shared modules
    focus: []
  alt: Table comparing Mutable host and Immutable image across Patching, Rollback, In-place drift, and Env parity (using Shared modules).
```

![Table comparing Mutable host and Immutable image across Patching, Rollback, In-place drift, and Env parity (using Shared modules).](./assets/diagrams/immutable-servers-and-env-parity-picture-1.svg)

## Why it works

Using SQLite in dev and staging while production runs a clustered Postgres leaves dialect, permission, and network differences untested until the release. [src:twelve-factor] [src:azure-waf-environment-costs] [src:humble-farley]

## The rule

Avoid patching production servers in place over SSH; bake versioned immutable images from code, [src:aws-well-architected] [src:hashicorp-immutable-containers] instantiate dev, staging, and production from the same pinned IaC modules, [src:terraform-style] [src:azure-waf-iac] and keep environment-specific differences (such as scale, network settings, credentials, and endpoints) explicit. [src:azure-waf-iac] [src:humble-farley] [src:twelve-factor-config]

## How to do it

1. Disable routine SSH access on production compute instances and emit logs and metrics externally so operators debug without logging into hosts. [src:aws-sec06-bp03] [src:aws-cloudwatch-agent]
2. Let CI build versioned images: a VM image with the patches of the host's operating system, and container images with the application and its libraries. Rebuilding a container image does not patch the host's kernel. [src:hashicorp-immutable] [src:hashicorp-immutable-containers] [src:hashicorp-cicd]
3. Extract shared cloud patterns (VPC, container service, managed Postgres) into versioned IaC modules shared by staging and production. [src:terraform-style]
4. Keep pinned module versions and database engines consistent between staging and prod [src:terraform-style] [src:twelve-factor] while passing environment-specific variables (such as environment name, replicas, instance class, credentials, and endpoints) explicitly. [src:azure-waf-iac] [src:twelve-factor-config]

## Worked example

```quarry-example
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/shared-iac-module
  title: Shared IaC service module keeping staging and production in parity
  code: |-
    # envs/staging/main.tf
    variable "promoted_digest" {
      type = string
    }

    module "orders_service" {
      source         = "../../modules/web-service"
      env            = "staging"
      image_digest   = var.promoted_digest
      db_engine_ver  = "16.4"
      replicas       = 2
      instance_class = "db.t4g.small"
    }

    # envs/prod/main.tf
    variable "promoted_digest" {
      type = string
    }

    module "orders_service" {
      source         = "../../modules/web-service"
      env            = "prod"
      image_digest   = var.promoted_digest
      db_engine_ver  = "16.4"
      replicas       = 6
      instance_class = "db.r6g.large"
    }
  stdin: ""
  output: |-
    Hand-written parameter comparison (this declarative HCL emits no output):
    - Shared values: local module path (../../modules/web-service) and db_engine_ver (16.4)
    - Environment-supplied input: each environment passes its own value for var.promoted_digest
    - Explicit differing inputs: env (staging vs prod), replicas (2 vs 6), instance_class (db.t4g.small vs db.r6g.large)
  text: CI passes the digest to staging first, and the same one to production once the checks pass. A local module takes no version argument, so sharing the path gives revision parity only when both deployments run from the same pinned source revision; [src:terraform-style] matching engine versions aligns SQL dialect support, [src:twelve-factor] though query plans can still vary with data volume. [src:postgresql-explain]
```

## Trace

```quarry-trace
caption: Trace how immutability and environment parity respond to four common operational events.
columns:
- Operational event
- Mutable snowflake fleet
- Immutable + parity fleet
rows:
- cells:
  - Critical OpenSSL CVE
  - SSH patch fleet; some hosts can fail
  - Rebuild base image; roll new nodes
  text: Every running node has the patch after all old nodes have been replaced and the rollout has been verified against the patched image; a partial or failed rollout can leave vulnerable nodes running. [src:aws-asg-instance-refresh]
- cells:
  - Host hardware dies
  - Manual rebuild from stale wiki
  - Autoscaler boots identical image
  text: Recovery uses the same automated path as routine deploys. [src:aws-asg-health-checks] [src:aws-asg-instance-refresh]
- cells:
  - SQL works in dev only
  - Dev used SQLite, prod Postgres
  - Same Postgres 16 engine in all envs
  text: A query that only SQLite accepts then fails on a developer's machine instead of in production. [src:twelve-factor]
- cells:
  - Bad upgrade rollback
  - Fragile downgrade script
  - Point ASG at previous image and replace instances, or roll back the Deployment
  text: 'Keep the last few images in the registry: a rollback then deploys one of them again, unchanged. [src:hashicorp-immutable-containers] [src:aws-well-architected] In an Auto Scaling group, an instance refresh replaces the running instances. [src:aws-asg-instance-refresh]'
```

## The trap

Trying to trim staging costs by swapping the database engine (such as running SQLite locally and PostgreSQL in production) or turning off TLS and IAM checks in staging defeats the purpose of staging. [src:twelve-factor] [src:azure-waf-environment-costs] [src:humble-farley] Reduce staging footprint by shrinking replica counts and instance sizes while preserving the same engines, network tiers, and security rules. [src:azure-waf-environment-costs] [src:humble-farley] [src:twelve-factor]

## Quick checks

```quarry-quick
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/qc-immutable-patch
  q: Under an immutable infrastructure model, how do you apply an urgent operating-system library security patch?
  a: Build a new version of the image that holds the library (the host's VM image or a container image), verify it in staging, roll out fresh instances, and terminate the old ones.
  why: Each new instance starts from the image that was tested, so nobody has to repeat the patch by hand on every one.
  cite: aws-well-architected
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/qc-parity-cost
  q: How can a team keep staging smaller than production without violating Twelve-Factor dev/prod parity?
  a: Use the same pinned IaC modules, database engine version, and network/security rules as production, while explicitly reducing replica count and instance sizing.
  why: Tests in staging then meet the same SQL dialect, permission checks, and network rules as in production. Capacity limits need a separate load test.
  cite: twelve-factor
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/qc-snowflake-risk
  q: What is a snowflake server and why is it risky in production?
  a: A long-lived server modified manually over time whose undocumented package versions and manual tweaks are hard to reproduce after a hardware failure.
  why: When no file can rebuild a server, its repair depends on what people remember about it.
  cite: fowler-snowflake-server
```
