---
id: "02e20d5c-1688-5c38-b52a-95263dc0da89"
slug: cloud-service-models-and-regions
title: Cloud models, regions and zones
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Reliability and Security Pillars'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
  - id: google-sre
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Managing Risk and Availability'
    url: https://sre.google/sre-book/table-of-contents/
    accessed: "2026-12-09"
  - id: cmu-cloud
    publisher: Carnegie Mellon University
    title: "15-319 / 15-619 Cloud Computing Syllabus"
    url: https://www.cs.cmu.edu/~msakr/15619-f24/
    accessed: "2026-12-09"
---

# Cloud models, regions and zones

## In plain words

Cloud platforms offer four main abstraction levels (IaaS, PaaS, serverless, and SaaS) that divide operational work between your team and the provider, while regions and availability zones separate physical hardware faults so workloads can run across independent facilities rather than sharing one data center. [src:aws-well-architected] [src:cmu-cloud]

Under the shared responsibility model, IaaS virtual machines let you control the operating system and runtime while your team patches kernels and manages scaling. PaaS manages the host operating system and runtime while you deploy application code, serverless functions bill based on request count and execution resources, scale to zero during idle periods, and fit short-lived event handlers that do not require custom host OS settings, and SaaS delivers hosted software where you configure accounts and data access. Moving higher up the stack shifts host and runtime maintenance to the provider while reducing direct control over the underlying host. [src:aws-well-architected] [src:cmu-cloud]

Cloud infrastructure is grouped into geographic regions, each containing multiple physically independent availability zones (AZs) with separate power and cooling linked by regional fiber. Placing stateless application servers and synchronous database replicas across at least two AZs places compute instances and database copies in separate facilities within one region; each synchronous write waits for acknowledgment from the standby zone over that inter-zone link rather than over an inter-continental link. Because a reply across zones can be lost before the caller's timer expires, retrying requests without duplicating side effects depends on idempotent operations that recognize duplicates. [src:aws-well-architected] [src:google-sre]

## Picture

```quarry-visual
caption: Placing stateless app nodes and a standby database across two availability zones separates compute and data across physical fault domains. [src:aws-well-architected]
alt: Top-down flowchart starting at Regional LB, branching left to AZ-a App A and right to AZ-b App B, with both apps connecting to AZ-a Primary DB and Primary DB replicating synchronously to AZ-b Standby DB. [src:aws-well-architected]
text: The regional load balancer sends traffic to both zones while the primary database replicates changes synchronously to the standby database in the second zone. [src:aws-well-architected]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        LB[Regional LB] --> AppA[AZ-a: App A]
        LB --> AppB[AZ-b: App B]
        AppA --> DB1[(AZ-a: Primary DB)]
        AppB --> DB1
        DB1 -.->|Sync| DB2[(AZ-b: Standby DB)]
    title: Multi-AZ region topology
  alt: Flowchart showing Regional LB routing to AZ-a App A and AZ-b App B, both talking to AZ-a Primary DB which syncs via dashed arrow to AZ-b Standby DB.
```

![Flowchart showing Regional LB routing to AZ-a App A and AZ-b App B, both talking to AZ-a Primary DB which syncs via dashed arrow to AZ-b Standby DB.](./assets/diagrams/cloud-service-models-and-regions-picture-1.svg)

## Why it works

Choosing the wrong service model saddles a small team with operating-system patching they do not need, or locks a latency-sensitive workload into runtime limits it cannot tune. When all instances sit in a single availability zone, a power or fiber outage affecting that zone can take the entire service offline. [src:aws-well-architected] [src:google-sre]

## The rule

Pick the highest managed cloud model that meets your control and latency constraints, document which security duties stay with your team, and spread production tiers across at least two availability zones. [src:aws-well-architected]

## How to do it

1. Map each workload requirement (custom kernel modules, steady load versus bursty traffic, and compliance needs) to IaaS, PaaS, serverless, or SaaS. [src:aws-well-architected]
2. List the security and patching tasks your team retains under the chosen model, including IAM permissions, dependency updates, and data encryption. [src:aws-well-architected]
3. Select a cloud region close to your primary users that meets data-residency rules and offers at least three availability zones. [src:aws-well-architected]
4. Deploy at least two stateless compute replicas and a multi-AZ managed database with synchronous replication configured across zones. [src:google-sre]

## Worked example

```quarry-example
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/multi-az-service-spec
  title: Workload placement comparing single-AZ and multi-AZ service models
  code: |-
    region: us-east-1
    service: checkout-api
    tier_choices:
      compute:
        model: PaaS-containers
        constraints: steady-traffic-no-custom-kernel-low-tail-latency
        replicas: 4
        zones: [us-east-1a, us-east-1b]
        customer_owns: [app-code, container-image, iam-role]
        provider_owns: [host-os, hypervisor, physical-power]
      database:
        model: managed-postgres
        constraints: relational-acid-no-os-patching
        multi_az: true
        primary_zone: us-east-1a
        standby_zone: us-east-1b
      webhook_worker:
        model: serverless-function
        constraints: bursty-short-lived-events-cold-start-tolerant
        zones: [us-east-1a, us-east-1b]
        scale_to_zero: true
        idempotency_key: event_id
  stdin: ""
  output: ""
  text: 'This valid YAML emits no runtime output. It records the control and latency constraints behind each model choice: PaaS containers for steady, latency-sensitive checkout traffic that does not need custom host kernels (four replicas across us-east-1a and us-east-1b, with customer-owned and provider-owned security duties listed), managed multi-AZ Postgres for relational storage without host OS patching (primary and standby in separate zones), and a serverless webhook worker for bursty, short-lived, cold-start-tolerant events configured across us-east-1a and us-east-1b with event_id as its idempotency key; actual replica placement, failover behavior, and duplicate handling depend on the platform scheduler and application implementation. [src:aws-well-architected] [src:google-sre]'
```

## Trace

```quarry-trace
caption: Compare what you manage versus what the cloud provider manages across four service models. [src:aws-well-architected]
columns:
- Service model
- Provider manages
- Your team manages
rows:
- cells:
  - IaaS (VMs)
  - Hardware, network, hypervisor
  - Guest OS, patches, runtime, app, data
  text: Maximum OS control paired with the highest host maintenance burden. [src:aws-well-architected]
- cells:
  - PaaS (managed app)
  - Hardware, host OS, runtime
  - App code, config, IAM, data
  text: The provider manages host OS patching while your team deploys standard HTTP or worker applications. [src:aws-well-architected]
- cells:
  - Serverless (FaaS)
  - Scaling, host, runtime, idle pool
  - Function code, triggers, permissions
  text: Charges typically depend on request count and execution resources, with pricing varying by provider and configuration, subject to cold starts. [src:cmu-cloud]
- cells:
  - SaaS (hosted app)
  - Entire app and infrastructure
  - User access, roles, customer data
  text: You still own account access control and data governance even on SaaS. [src:aws-well-architected]
```

## The trap

Assuming the provider handles backups or application-layer security under PaaS or SaaS leaves customer-side backups and access controls unconfigured, exposing data to loss or unauthorized access. Under every service model, the customer remains responsible for IAM access policies, encryption settings, and application-level data integrity. [src:aws-well-architected]

## Quick checks

```quarry-quick
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/qc-shared-resp
  q: A team moves its web API from IaaS virtual machines to a PaaS managed container runtime. Which operational duty still belongs to the team?
  a: Securing application code, dependency updates, IAM permissions, and customer data.
  why: PaaS shifts host OS patching and hypervisor management to the provider, but the customer always owns application logic, identity permissions, and data.
  cite: aws-well-architected
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/qc-az-vs-region
  q: How does deploying a relational primary-standby database across two availability zones in one region differ from deploying across two continents?
  a: Two availability zones in one region place the primary and standby in physically separate facilities connected over regional fiber, whereas a cross-continent deployment places them in separate geographic regions; in both layouts, synchronous replication waits for the standby to acknowledge each write over the link between them.
  why: Availability zones separate power and cooling inside one geographic region, while cross-continent deployments separate entire regions across long-haul network links.
  cite: google-sre
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/qc-serverless-fit
  q: Which workload traits match a serverless function's execution and billing model?
  a: Spiky or infrequent short-lived event handlers with idle periods that do not require custom host OS settings.
  why: Serverless runtimes scale to zero during idle periods and bill based on request count and execution resources rather than running a customer-managed host OS.
  cite: cmu-cloud
```
