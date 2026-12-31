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
    title: 'AWS Well-Architected Framework: Shared responsibility'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/shared-responsibility.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: google-sre
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 23: Managing Critical State: Distributed Consensus for Reliability'
    url: https://sre.google/sre-book/managing-critical-state/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Location of Replicas
  - id: azure-cloud-services
    publisher: Microsoft Azure
    title: What Is Cloud Computing?
    url: https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-cloud-computing
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Types of cloud services: IaaS, PaaS, serverless, and SaaS'
  - id: azure-shared-responsibility
    publisher: Microsoft
    title: 'Azure security fundamentals: Shared responsibility in the cloud'
    url: https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-reliability-responsibility
    publisher: Microsoft
    title: 'Azure reliability: Shared responsibility for reliability'
    url: https://learn.microsoft.com/en-us/azure/reliability/concept-shared-responsibility
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-functions-hosting
    publisher: Microsoft
    title: 'Azure Functions: scale and hosting'
    url: https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-service-models
    publisher: Google Cloud
    title: 'PaaS vs IaaS vs SaaS: What''s the difference?'
    url: https://cloud.google.com/learn/paas-vs-iaas-vs-saas
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-fargate-or-lambda
    publisher: Amazon Web Services
    title: 'AWS Decision Guides: AWS Fargate or AWS Lambda?'
    url: https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-fault-isolation-zones
    publisher: Amazon Web Services
    title: 'AWS Fault Isolation Boundaries: Availability Zones'
    url: https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-rel10-bp01
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL10-BP01 Deploy the workload to multiple locations'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel10-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-rel04-bp04
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL04-BP04 Make mutating operations idempotent'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel04-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-sec01-bp04
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: SEC01-BP04 Reduce security management scope'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec01-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-perf04-bp06
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: PERF04-BP06 Choose your workload''s location based on network requirements'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/perf04-bp06.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: postgresql-standby
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Log-Shipping Standby Servers'
    url: https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: Synchronous Replication
  - id: aws-beanstalk-concepts
    publisher: Amazon Web Services
    title: 'AWS Elastic Beanstalk Developer Guide: Understanding concepts in Elastic Beanstalk'
    url: https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Cloud models, regions and zones

## In plain words

Cloud platforms offer four main abstraction levels (IaaS, PaaS, serverless, and SaaS) that divide operational work between your team and the provider, while regions and availability zones separate physical hardware faults so workloads can run across independent facilities rather than sharing one data center. [src:azure-cloud-services] [src:azure-shared-responsibility] [src:aws-rel10-bp01]

Under the shared responsibility model, IaaS virtual machines let you control the operating system and runtime while your team patches kernels and manages scaling. [src:aws-well-architected] [src:google-service-models] PaaS manages the host operating system and the runtime it supplies while you deploy application code, serverless functions on an on-demand plan bill based on request count and execution resources, scale to zero during idle periods, and fit short-lived event handlers that do not require custom host OS settings, and SaaS delivers hosted software where you configure accounts and data access. [src:azure-shared-responsibility] [src:google-service-models] [src:aws-fargate-or-lambda] Moving higher up the stack shifts host and runtime maintenance to the provider while reducing direct control over the underlying host. [src:google-service-models] A runtime inside a container image that you build is yours to patch.

Cloud infrastructure is grouped into geographic regions. Many regions contain multiple physically independent availability zones (AZs) with separate power and cooling linked by regional fiber. [src:aws-rel10-bp01] [src:aws-fault-isolation-zones] Placing stateless application servers and synchronous database replicas across at least two AZs places compute instances and database copies in separate facilities within one region; each synchronous commit waits for acknowledgment from the standby zone over that inter-zone link rather than over an intercontinental link. [src:aws-rel10-bp01] [src:postgresql-standby] [src:google-sre] Because a reply across zones can be lost before the caller's timer expires, retrying requests without duplicating side effects depends on idempotent operations, which have the same effect on the system when they are repeated, for example because the service recognizes the key of a request already handled. [src:aws-rel04-bp04]

## Picture

```quarry-visual
caption: Placing stateless app nodes and a standby database across two availability zones separates compute and data across physical fault domains. [src:aws-rel10-bp01]
alt: Top-down flowchart starting at Regional LB, branching left to AZ-a App A and right to AZ-b App B, with both apps connecting to AZ-a Primary DB and Primary DB replicating synchronously to AZ-b Standby DB.
text: The regional load balancer sends traffic to both zones while the primary database replicates changes synchronously to the standby database in the second zone. [src:aws-rel10-bp01]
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

Choosing the wrong service model saddles a small team with operating-system patching they do not need, or locks a latency-sensitive workload into runtime limits it cannot tune. [src:aws-sec01-bp04] [src:aws-fargate-or-lambda] When all instances sit in a single availability zone, a power or fiber outage affecting that zone can take the entire service offline. [src:aws-rel10-bp01] [src:aws-fault-isolation-zones]

## The rule

Pick the highest managed cloud model that meets your control and latency constraints, document which security duties stay with your team, and spread production tiers across at least two availability zones. [src:aws-sec01-bp04] [src:aws-rel10-bp01]

## How to do it

1. Map each workload requirement (custom kernel modules, steady load versus bursty traffic, and compliance needs) to IaaS, PaaS, serverless, or SaaS.
2. List the security and patching tasks your team retains under the chosen model, including IAM permissions, dependency updates, and data encryption. [src:aws-well-architected] [src:aws-sec01-bp04]
3. Select a cloud region close to your primary users that meets data-residency rules and offers at least three availability zones, since not every region has them. [src:aws-perf04-bp06] [src:aws-rel10-bp01]
4. Deploy at least two stateless compute replicas in two different zones, and a managed database whose synchronous standby runs in another zone than its primary. [src:aws-rel10-bp01]

## Worked example

```quarry-example
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/multi-az-service-spec
  title: Workload placement across two zones with a service model for each tier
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
  text: 'This valid YAML emits no runtime output. It records the control and latency constraints behind each model choice: PaaS containers for steady, latency-sensitive checkout traffic that does not need custom host kernels (four replicas across us-east-1a and us-east-1b, with customer-owned and provider-owned security duties listed), managed multi-AZ Postgres for relational storage without host OS patching (primary and standby in separate zones), and a serverless webhook worker for bursty, short-lived, cold-start-tolerant events configured across us-east-1a and us-east-1b with event_id as its idempotency key; actual replica placement, failover behavior, and duplicate handling depend on the platform scheduler and application implementation.'
```

## Trace

```quarry-trace
caption: Compare what you manage versus what the cloud provider manages across four service models.
columns:
- Service model
- Provider manages
- Your team manages
rows:
- cells:
  - IaaS (VMs)
  - Hardware, network, hypervisor
  - Guest OS, patches, runtime, app, data
  text: Maximum OS control paired with the highest host maintenance burden. [src:google-service-models] [src:aws-sec01-bp04]
- cells:
  - PaaS (managed app)
  - Hardware, host OS, the runtime it supplies
  - App code, config, IAM, data
  text: The provider patches the host operating system, but a flaw in a library or runtime that your own container image bundles is yours to patch. [src:azure-shared-responsibility] [src:aws-sec01-bp04] [src:aws-beanstalk-concepts]
- cells:
  - Serverless (FaaS)
  - Scaling, host, runtime, idle pool
  - Function code, triggers, permissions
  text: Charges typically depend on request count and execution resources, with pricing varying by hosting plan and memory configuration, subject to cold starts. [src:aws-fargate-or-lambda] [src:azure-functions-hosting]
- cells:
  - SaaS (hosted app)
  - Entire app and infrastructure
  - User access, roles, customer data
  text: You still own account access control and data governance even on SaaS. [src:azure-shared-responsibility]
```

## The trap

Assuming the provider handles backups or application-layer security under PaaS or SaaS leaves customer-side backups and access controls unconfigured, exposing data to loss or unauthorized access. [src:aws-sec01-bp04] [src:azure-reliability-responsibility] [src:azure-shared-responsibility] Under every service model, the customer remains responsible for its accounts, for who may access them, and for its own data. [src:azure-shared-responsibility]

## Quick checks

```quarry-quick
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/qc-shared-resp
  q: A team moves its web API from IaaS virtual machines to a PaaS managed container runtime. Which operational duty still belongs to the team?
  a: Securing application code, dependency updates, IAM permissions, and customer data.
  why: On PaaS the provider also patches the host operating system and the runtime it supplies, while application logic, identity permissions, and data stay with the customer.
  cite: aws-well-architected
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/qc-az-vs-region
  q: How does deploying a relational primary-standby database across two availability zones in one region differ from deploying across two continents?
  a: Two availability zones in one region place the primary and standby in physically separate facilities connected over regional fiber, whereas a cross-continent deployment places them in separate geographic regions; in both layouts, synchronous replication waits for the standby to acknowledge each commit over the link between them.
  why: A commit that waits for another continent waits for a longer round trip than one between nearby zones, so each write takes longer.
  cite: google-sre
- id: cloud-and-devops/cloud-foundations-and-networking/cloud-service-models-and-regions/qc-serverless-fit
  q: Which workload traits match a serverless function's execution and billing model?
  a: Spiky or infrequent short-lived event handlers with idle periods that do not require custom host OS settings.
  why: On an on-demand plan, a serverless function scales to zero during idle periods and bills based on request count and execution resources rather than for a host that keeps running.
  cite: aws-fargate-or-lambda
```
