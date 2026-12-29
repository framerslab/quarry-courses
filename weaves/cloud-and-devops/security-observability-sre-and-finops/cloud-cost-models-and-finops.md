---
id: "23215706-5fad-5371-90c2-b9bec220a3d6"
slug: cloud-cost-models-and-finops
title: Cloud cost models and FinOps
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: finops-framework
    publisher: FinOps Foundation / Linux Foundation
    title: 'FinOps Framework: Principles, Domains, and Capabilities'
    url: https://www.finops.org/framework/
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Cost Optimization Pillar'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
  - id: cmu-cloud
    publisher: Carnegie Mellon University
    title: "15-319 / 15-619 Cloud Computing Syllabus: Cloud Economics"
    url: https://www.cs.cmu.edu/~msakr/15619-f24/
    accessed: "2026-12-09"
---

# Cloud cost models and FinOps

## In plain words

Cloud FinOps treats infrastructure spend as an engineering metric alongside latency and reliability, using resource tagging for ownership, right-sizing of compute and storage, mixed on-demand, commitment, and spot capacity, egress architecture choices, and budget alerts to track and manage cloud spend. [src:finops-framework] [src:aws-well-architected]

Cloud billing reflects your architecture choices across compute tiers, storage classes, and cross-AZ or internet data egress. Compute offers four main pricing models: on-demand bills at standard hourly or per-second rates with no term commitment; 1-year or 3-year savings plans and reserved instances offer discounted rates in exchange for usage commitments (with actual discount levels varying by provider, term, and instance family); and preemptible spot instances price spare capacity below on-demand rates in exchange for provider reclamation on short notice (such as a 2-minute notice on AWS EC2 Spot, varying by provider). [src:aws-well-architected] [src:cmu-cloud]

Pairing right-sized container CPU and memory requests with autoscaling adjusts provisioned capacity as load changes rather than holding fixed peak capacity around the clock. Storage lifecycle policies transition cold logs and old backups from hot SSD tiers to infrequent-access or archive classes, while CDN caching serves repeat reads from edge locations and VPC gateway endpoints route same-region object-storage traffic internally rather than through per-gigabyte NAT gateways. Mandatory cost-allocation tags (service, env, owner) associate tagged resources with owning teams, and automated anomaly and budget alerts notify teams according to billing-feed reporting intervals rather than waiting until month-end invoicing. [src:finops-framework] [src:aws-well-architected]

## Picture

```quarry-visual
caption: 'Illustrative hourly compute cost indexes (On-Demand normalized to 100) comparing sample pricing inputs: On-Demand 100, 1y-Sav 68, 3y-Res 45, and Spot 28 (actual provider rates vary by instance family and region). [src:aws-well-architected]'
alt: 'Bar chart of illustrative sample compute hourly cost indexes (On-Demand set to 100): On-Dem at 100, 1y-Sav at 68, 3y-Res at 45, and Spot at 28. [src:aws-well-architected]'
text: Teams commonly place steady 24/7 baseline capacity on 1-year savings plans, handle spikes on-demand, and run interruption-tolerant batch jobs on spot. [src:finops-framework]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Relative compute cost (On-Dem=100)
      data:
        values:
        - plan: On-Dem
          idx: 100
        - plan: "1y-Sav"
          idx: 68
        - plan: "3y-Res"
          idx: 45
        - plan: Spot
          idx: 28
      mark: bar
      encoding:
        x:
          field: plan
          type: nominal
          sort: null
          title: Pricing model
        "y":
          field: idx
          type: quantitative
          title: Cost index
  alt: 'Bar chart of illustrative sample relative hourly compute cost indexes: On-Dem 100, 1y-Sav 68, 3y-Res 45, Spot 28. [src:aws-well-architected]'
```

![Bar chart of illustrative sample relative hourly compute cost indexes: On-Dem 100, 1y-Sav 68, 3y-Res 45, Spot 28.](./assets/diagrams/cloud-cost-models-and-finops-picture-1.svg)

## Why it works

Cloud elasticity works in both directions: a runaway autoscaler, an untagged NAT gateway streaming terabytes to S3 without a VPC endpoint, or forgetting to shut down idle dev clusters can burn thousands of dollars in a single weekend before any monthly invoice arrives. [src:finops-framework] [src:aws-well-architected]

## The rule

Enforce mandatory ownership tags via IaC, right-size compute and storage before buying commitments, place only interruption-tolerant workloads on spot capacity, set storage lifecycle and egress controls, and configure budget and anomaly alerts with timing appropriate to the billing data's reporting delay. [src:finops-framework] [src:aws-well-architected]

## How to do it

1. Require cost-allocation tags (service, env, owner) in every IaC module to attribute tagged resource spend to owning teams (tracking shared untagged infrastructure separately). [src:finops-framework]
2. Right-size idle or oversized instances and delete orphaned disks and snapshots before purchasing 1-year savings commitments for steady baseline load. [src:aws-well-architected]
3. Run interruptible batch jobs and stateless queue consumers on spot capacity with graceful SIGTERM checkpointing, never primary databases. [src:cmu-cloud]
4. Add S3/object storage lifecycle expiry rules, VPC gateway endpoints to bypass per-GB NAT fees, and budget alerts at 50, 80, and 100 percent of the monthly budget cap. [src:finops-framework]

## Worked example

```quarry-example
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/finops-cost-plan
  title: Illustrative mixed-capacity compute and storage lifecycle policy
  code: |-
    finops_policy:
      required_tags: [service, env, owner]
      budget_alerts:
        monthly_cap_usd: 4000
        notify_at_pct: [50, 80, 100]
        anomaly_delta_usd_per_day: 150
      compute_mix:
        baseline_api_nodes: { model: 1y-compute-savings, count: 4, monthly_usd: 544 }
        burst_api_nodes:    { model: on-demand-hpa,      max: 6,   monthly_usd: 120 }
        nightly_etl_batch:  { model: spot-interruptible, count: 4, monthly_usd: 112 }
      storage_and_network:
        logs_lifecycle: "Standard 14d -> Infrequent 30d -> Delete 90d"
        s3_vpc_gateway_endpoint: true # sample NAT processing rate assumption: $0.045/GB
  stdin: ""
  output: |-
    Manual calculations from these sample inputs (this valid declarative YAML emits no output; enforcing tags and configuring alerts require separate implementation): [src:finops-framework] [src:aws-well-architected]
    - Sample compute totals: $776/month overall (baseline $544 + on-demand burst $120 + spot batch $112) and $656/month for baseline plus spot; the $776/month total is 41.2% below an illustrative $1,320/month all-on-demand baseline
    - Sample NAT processing savings: 10,000 GB of same-region S3 traffic x illustrative $0.045/GB NAT processing rate = $450/month when routed via a VPC gateway endpoint
    - Alert timing: budget and daily-delta alerts depend on the cloud provider's billing data reporting delay
  text: This valid YAML emits no output on its own. Manual calculations from the sample inputs total $776/month overall ($656/month for baseline plus spot), 41.2 percent below a $1,320/month sample all-on-demand baseline, with $450/month in sample NAT processing savings; an implementation must separately enforce required tags, configure budget and anomaly alerts, and account for billing feed reporting delays. [src:finops-framework] [src:aws-well-architected]
```

## Trace

```quarry-trace
caption: Match four common cloud bill surprises to their potential driver and FinOps action. [src:finops-framework] [src:aws-well-architected]
columns:
- Bill surprise
- Potential cost driver
- FinOps engineering action
rows:
- cells:
  - High NAT Gateway bill
  - Private subnets fetching S3 via NAT
  - Add VPC gateway endpoint to avoid NAT per-GB processing charges
  text: Routes same-region object-store traffic internally without per-GB NAT processing charges. [src:aws-well-architected]
- cells:
  - Growing storage bill
  - Unexpired logs and orphan disks
  - Lifecycle expiry + orphan cleanup
  text: Deleted VMs often leave unattached block volumes billing monthly. [src:finops-framework]
- cells:
  - High cross-AZ transfer
  - Chatty services calling remote AZs
  - Topology-aware local-AZ routing
  text: Prefer same-AZ healthy Pods while keeping multi-AZ failover. [src:aws-well-architected]
- cells:
  - 'Illustrative reading: 8% average CPU'
  - Possible overprovisioning
  - Verify peak CPU, memory, and workload needs first
  text: Possible overprovisioning. Check peak CPU, memory, and workload requirements before right-sizing or purchasing reservations. [src:finops-framework]
```

## The trap

Purchasing 3-year reserved instances before right-sizing your fleet locks you into paying for oversized or obsolete instance families for years. Always right-size CPU, memory, and idle non-production schedules first, then cover only the steady 24/7 floor with 1-year flexible savings plans. [src:finops-framework]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/qc-spot-fit
  q: 'Which workload fits capacity that can be interrupted on short notice: a primary relational database or a stateless image-thumbnail worker reading from a retryable queue?'
  a: The stateless image-thumbnail worker, because spot instances can be reclaimed on short notice and idempotent queue jobs can be retried on another worker if an instance stops.
  why: Primary databases require continuous availability and cannot tolerate abrupt capacity reclamation.
  cite: cmu-cloud
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/qc-rightsize-order
  q: Why should teams right-size instances and shut down idle staging environments before buying 1-year or 3-year savings commitments?
  a: Buying commitments on oversized or idle resources locks in wasted spend for the entire commitment term.
  why: Optimize waste first so commitments cover only genuine steady baseline demand.
  cite: finops-framework
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/qc-egress-nat
  q: A private-subnet analytics cluster downloads 20 TB per month from object storage in the same region through a NAT gateway. How can you bypass that NAT gateway per-GB processing fee cleanly?
  a: Attach a VPC gateway endpoint for the object storage service so traffic stays on the internal cloud backbone and bypasses NAT per-GB processing fees.
  why: Cloud NAT gateways charge per gigabyte processed even for same-region cloud storage API calls.
  cite: aws-well-architected
```
