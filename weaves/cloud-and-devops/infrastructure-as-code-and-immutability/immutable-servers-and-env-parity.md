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
    publisher: Pearson / Addison-Wesley
    title: 'Jez Humble and David Farley: Continuous Delivery - Immutable Environments'
    url: https://www.pearson.com/en-us/subject-catalog/p/continuous-delivery-reliable-software-releases-through-build-test-and-deployment-automation/P200000009113/9780321601919
    accessed: "2026-12-09"
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: Dev/Prod Parity'
    url: https://12factor.net/
    accessed: "2026-12-09"
  - id: terraform-lang
    publisher: HashiCorp
    title: 'Terraform Documentation: Modules'
    url: https://developer.hashicorp.com/terraform/language
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Immutable Infrastructure'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
---

# Immutable servers and parity

## In plain words

Immutable infrastructure replaces servers and container images with fresh, versioned builds rather than patching running hosts over SSH, while reusable IaC modules let dev, staging, and production share the same topology and backing-service engines. [src:humble-farley] [src:twelve-factor]

Mutable servers patched in place over months become unique snowflakes whose undocumented package versions, temp files, and manual tweaks are hard to reproduce when a disk fails. Immutable deployments treat servers and container images like read-only artifacts rebuilt from source rather than hosts edited by hand. To apply a security update, you bake a new image (container image or VM AMI), test it in staging, roll out new instances, and terminate the old ones. [src:humble-farley] [src:aws-well-architected]

Environment parity means dev, staging, and production share pinned IaC modules, backing-service engines, and security architecture while keeping environment-specific parameters (such as environment name, network settings, credentials, endpoints, replica count, and instance size) explicit. Substituting a different database engine or disabling TLS and IAM checks in staging can leave query, permission, and network bugs untested until production release. Replacing instances from versioned images and using isolated per-environment state files keeps compute hosts replaced on rollout rather than patched in place across staging and production. [src:twelve-factor] [src:terraform-lang]

## Picture

```quarry-visual
caption: Compare mutable in-place server administration against immutable image replacement across four operational practices. [src:humble-farley]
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
      - Grows over time
      - Fresh rollout
    - - Env parity
      - Diverges fast
      - Shared modules
    focus: []
  alt: Table comparing Mutable host and Immutable image across Patching, Rollback, In-place drift, and Env parity (using Shared modules).
```

![Table comparing Mutable host and Immutable image across Patching, Rollback, In-place drift, and Env parity (using Shared modules).](./assets/diagrams/immutable-servers-and-env-parity-picture-1.svg)

## Why it works

Using SQLite in dev, an unclustered database in staging, and a clustered Postgres in production leaves dialect, permission, and network differences untested in staging. Relying on SSH-maintained hosts also accumulates undocumented packages and local tweaks that are hard to recreate after a hardware failure. [src:twelve-factor] [src:humble-farley]

## The rule

Avoid patching production servers in place over SSH; bake versioned immutable images from code, instantiate dev, staging, and production from the same pinned IaC modules, and keep environment-specific differences (such as scale, network settings, credentials, and endpoints) explicit. [src:humble-farley] [src:twelve-factor]

## How to do it

1. Disable routine SSH access on production compute instances and emit logs and metrics externally so operators debug without logging into hosts. [src:aws-well-architected]
2. Package OS patches and app binaries into versioned container images or golden VM images built automatically by CI. [src:humble-farley]
3. Extract shared cloud patterns (VPC, container service, managed Postgres) into versioned IaC modules shared by staging and production. [src:terraform-lang]
4. Keep pinned module versions and database engines consistent between staging and prod while passing environment-specific variables (such as environment name, replicas, instance class, credentials, and endpoints) explicitly. [src:twelve-factor]

## Worked example

```quarry-example
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/shared-iac-module
  title: Shared IaC service module keeping staging and production in parity
  code: |-
    # envs/staging/main.tf
    module "orders_service" {
      source         = "../../modules/web-service"
      env            = "staging"
      image_digest   = var.promoted_digest
      db_engine_ver  = "16.4"
      replicas       = 2
      instance_class = "db.t4g.small"
    }

    # envs/prod/main.tf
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
    Hand-written parameter comparison (this declarative HCL emits no output): [src:twelve-factor] [src:terraform-lang]
    - Shared values: local module path (../../modules/web-service) and db_engine_ver (16.4); sharing a local path provides module revision parity only when both deployments use the same pinned source revision
    - Environment-supplied input: each environment passes its own value for var.promoted_digest
    - Explicit differing inputs: env (staging vs prod), replicas (2 vs 6), instance_class (db.t4g.small vs db.r6g.large)
  text: Both environments reference the same local module path and Postgres 16.4 engine version while passing explicit inputs for env, replicas, instance_class, and var.promoted_digest. The HCL emits no output, and sharing a local path establishes revision parity only when both deployments run from the same pinned source revision; matching engine versions aligns SQL dialect support, though query plans can still vary with data volume and instance sizing. [src:twelve-factor] [src:terraform-lang]
```

## Trace

```quarry-trace
caption: Trace how immutability and environment parity respond to four common operational events. [src:humble-farley] [src:twelve-factor]
columns:
- Operational event
- Mutable snowflake fleet
- Immutable + parity fleet
rows:
- cells:
  - Critical OpenSSL CVE
  - SSH patch fleet; some hosts fail
  - Rebuild base image; roll new nodes
  text: Every running node has the patch after all old nodes have been replaced and the rollout has been verified against the patched image; a partial or failed rollout can leave vulnerable nodes running. [src:humble-farley]
- cells:
  - Host hardware dies
  - Manual rebuild from stale wiki
  - Autoscaler boots identical image
  text: Recovery uses the same automated path as routine deploys. [src:aws-well-architected]
- cells:
  - SQL works in dev only
  - Dev used SQLite, prod Postgres
  - Same Postgres 16 engine in all envs
  text: Running the same backing-service engine across environments exercises the same SQL dialect during development and staging. [src:twelve-factor]
- cells:
  - Bad upgrade rollback
  - Fragile downgrade script
  - Point ASG/K8s at previous image
  text: Previous immutable image remains intact in the registry. [src:humble-farley]
```

## The trap

Trying to trim staging costs by swapping the database engine (such as running SQLite locally and PostgreSQL in production) or turning off TLS and IAM checks in staging defeats the purpose of staging. Reduce staging footprint by shrinking replica counts and instance sizes while preserving the same engines, network tiers, and security rules. [src:twelve-factor]

## Quick checks

```quarry-quick
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/qc-immutable-patch
  q: Under an immutable infrastructure model, how do you apply an urgent operating-system library security patch?
  a: Build a new versioned image with the patched library, verify it in staging, roll out fresh instances, and terminate the old ones.
  why: Immutable hosts are not mutated in place over SSH; rolling out a new image replaces hosts rather than patching them ad hoc.
  cite: humble-farley
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/qc-parity-cost
  q: How can a team keep staging smaller than production without violating Twelve-Factor dev/prod parity?
  a: Use the same pinned IaC modules, database engine version, and network/security rules as production, while explicitly reducing replica count and instance sizing.
  why: Reducing replica counts and instance sizing trims staging compute footprint while retaining the same architecture, engine, and security configuration.
  cite: twelve-factor
- id: cloud-and-devops/infrastructure-as-code-and-immutability/immutable-servers-and-env-parity/qc-snowflake-risk
  q: What is a snowflake server and why is it risky in production?
  a: A long-lived server modified manually over time whose undocumented package versions and manual tweaks are hard to reproduce after a hardware failure.
  why: Unreproducible hosts complicate recovery after hardware failures and can diverge in behavior across replicas.
  cite: humble-farley
```
