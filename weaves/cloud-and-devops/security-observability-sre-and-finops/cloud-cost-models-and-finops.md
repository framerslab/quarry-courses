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
    title: 'FinOps Framework: Rate Optimization capability'
    url: https://www.finops.org/framework/capabilities/rate-optimization/
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: finops-principles
    publisher: FinOps Foundation / Linux Foundation
    title: 'FinOps Framework: FinOps Principles'
    url: https://www.finops.org/framework/principles/
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: finops-usage-optimization
    publisher: FinOps Foundation / Linux Foundation
    title: 'FinOps Framework: Usage Optimization capability'
    url: https://www.finops.org/framework/capabilities/usage-optimization/
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: COST04-BP03 Optimize services to reduce data transfer costs'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost04-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-data-transfer-costs
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: COST04-BP01 Define network and data transfer infrastructure costs'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost04-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-pricing-models
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: COST07-BP01 Perform pricing model analysis'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost07-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-dynamic-capacity
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: COST08-BP03 Deploy resources dynamically'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost08-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-cost-tagging
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: COST02-BP01 Implement granular resource tagging for workload cost allocation'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost02-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-cost-monitoring
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: COST02-BP03 Monitor cost proactively'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/cost02-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-budgets
    publisher: Amazon Web Services
    title: 'AWS Cost Management User Guide: Managing your costs with AWS Budgets'
    url: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: alibaba-budget-alerts
    publisher: Alibaba Cloud
    title: 'Alibaba Cloud Documentation Center, Expenses and Costs: Cost and benefit usage budget tracking and alerts'
    url: https://www.alibabacloud.com/help/en/user-center/how-to-manage-a-budget
    accessed: "2026-12-25"
    license: All rights reserved
    section: 'Step 5: Configure alerts and feedback'
  - id: aws-spot-best-practices
    publisher: Amazon Web Services
    title: 'Amazon EC2 User Guide: Best practices for Amazon EC2 Spot'
    url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: aws-fargate-spot
    publisher: Amazon Web Services
    title: 'Amazon Elastic Container Service Developer Guide: Amazon ECS clusters for Fargate'
    url: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: gcp-spot-vms
    publisher: Google Cloud
    title: 'Compute Engine documentation: Spot VMs'
    url: https://docs.cloud.google.com/compute/docs/instances/spot
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: eks-compute-cost
    publisher: Amazon Web Services
    title: 'Amazon EKS Best Practices Guide: Compute and autoscaling (cost optimization)'
    url: https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt-compute.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: k8s-traffic-distribution
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Virtual IPs and Service Proxies'
    url: https://kubernetes.io/docs/reference/networking/virtual-ips/#traffic-distribution
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Traffic distribution control
  - id: aws-s3-lifecycle
    publisher: Amazon Web Services
    title: 'Amazon S3 User Guide: Managing the lifecycle of objects'
    url: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: aws-s3-gateway-endpoint
    publisher: Amazon Web Services
    title: 'Amazon VPC, AWS PrivateLink: Gateway endpoints for Amazon S3'
    url: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: aws-nat-pricing
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Pricing for NAT gateways'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: aws-ebs-termination
    publisher: Amazon Web Services
    title: 'Amazon EC2 User Guide: Preserve data when an instance is terminated'
    url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: aws-spot-notices
    publisher: Amazon Web Services
    title: 'Amazon EC2 User Guide: Spot Instance interruption notices'
    url: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html
    accessed: "2026-12-28"
    license: CC BY-SA 4.0
---

# Cloud cost models and FinOps

## In plain words

Cloud FinOps treats infrastructure spend as an engineering metric alongside latency and reliability, [src:finops-principles] [src:aws-well-architected] using resource tagging for ownership, [src:aws-cost-tagging] right-sizing of compute and storage, [src:finops-usage-optimization] mixed on-demand, commitment, and spot capacity, [src:aws-pricing-models] egress architecture choices, and budget alerts to track and manage cloud spend. [src:aws-well-architected] [src:aws-cost-monitoring]

Cloud billing reflects your architecture choices across compute tiers, storage classes, and cross-AZ or internet data egress. [src:aws-pricing-models] [src:aws-data-transfer-costs] Compute offers four main pricing models: on-demand bills at standard hourly or per-second rates with no term commitment; 1-year or 3-year savings plans and reserved instances offer discounted rates in exchange for usage commitments (with actual discount levels varying by provider, term, and instance family); [src:aws-pricing-models] [src:finops-framework] and preemptible spot instances price spare capacity below on-demand rates in exchange for provider reclamation on short notice (such as a 2-minute notice on AWS EC2 Spot, varying by provider). [src:aws-pricing-models] [src:aws-spot-best-practices] [src:gcp-spot-vms] That notice is sent on a best-effort basis, so an instance can stop without it. [src:aws-spot-notices]

Pairing right-sized container CPU and memory requests with autoscaling adjusts provisioned capacity as load changes rather than holding fixed peak capacity around the clock. [src:aws-dynamic-capacity] [src:eks-compute-cost] Storage lifecycle policies transition cold logs and old backups from the standard class to infrequent-access or archive classes, [src:aws-s3-lifecycle] while CDN caching serves repeat reads from edge locations [src:aws-well-architected] and VPC gateway endpoints route same-region object-storage traffic internally rather than through per-gigabyte NAT gateways. [src:aws-s3-gateway-endpoint] [src:aws-nat-pricing] Mandatory cost-allocation tags (service, env, owner), once activated in the billing console, associate tagged spend with owning teams, [src:aws-cost-tagging] and automated anomaly and budget alerts notify teams according to billing-feed reporting intervals rather than waiting until month-end invoicing. [src:aws-cost-monitoring] [src:aws-budgets]

## Picture

```quarry-visual
caption: 'Illustrative hourly compute cost indexes (On-Demand normalized to 100) comparing sample pricing inputs: On-Demand 100, 1y-Sav 68, 3y-Res 45, and Spot 28 (actual provider rates vary by instance family and region). [src:aws-pricing-models] [src:finops-framework]'
alt: 'Bar chart of illustrative sample compute hourly cost indexes (On-Demand set to 100): On-Dem at 100, 1y-Sav at 68, 3y-Res at 45, and Spot at 28.'
text: Teams commonly place steady 24/7 baseline capacity on 1-year savings plans, handle spikes on-demand, and run interruption-tolerant batch jobs on spot. [src:aws-pricing-models]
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
  alt: 'Bar chart of illustrative sample relative hourly compute cost indexes: On-Dem 100, 1y-Sav 68, 3y-Res 45, Spot 28.'
```

![Bar chart of illustrative sample relative hourly compute cost indexes: On-Dem 100, 1y-Sav 68, 3y-Res 45, Spot 28.](./assets/diagrams/cloud-cost-models-and-finops-picture-1.svg)

## Why it works

Cloud elasticity works in both directions: a runaway autoscaler, an untagged NAT gateway streaming terabytes to S3 without a VPC endpoint, or forgetting to shut down idle dev clusters can run up charges for weeks before anyone sees them on a monthly invoice. [src:aws-cost-monitoring] [src:aws-nat-pricing] [src:aws-dynamic-capacity]

## The rule

Enforce mandatory ownership tags via IaC, [src:aws-cost-tagging] right-size compute and storage before buying commitments, [src:finops-framework] [src:finops-usage-optimization] place only interruption-tolerant workloads on spot capacity, [src:aws-spot-best-practices] set storage lifecycle and egress controls, [src:aws-s3-lifecycle] [src:aws-well-architected] and configure budget and anomaly alerts with timing appropriate to the billing data's reporting delay. [src:aws-cost-monitoring] [src:aws-budgets]

## How to do it

1. Require cost-allocation tags (service, env, owner) in every IaC module and activate those tag keys for cost allocation in the billing console, so reports attribute tagged spend to owning teams (tracking shared untagged infrastructure separately). [src:aws-cost-tagging]
2. Right-size idle or oversized instances and delete orphaned disks and snapshots before purchasing 1-year savings commitments for steady baseline load. [src:finops-usage-optimization] [src:finops-framework] [src:aws-pricing-models]
3. Run interruptible batch jobs and stateless queue consumers on spot capacity, never primary databases. Save progress regularly, act on the interruption notice when one arrives, and make each job idempotent, so that a retry after a stop without warning loses little work and repeats no effect. [src:aws-spot-best-practices] [src:aws-fargate-spot]
4. Add S3/object storage lifecycle expiry rules, [src:aws-s3-lifecycle] VPC gateway endpoints associated with the private subnets' route tables to bypass per-GB NAT fees, [src:aws-s3-gateway-endpoint] [src:aws-nat-pricing] and budget alerts at 50, 80, and 100 percent of the monthly budget cap. [src:alibaba-budget-alerts]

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
        burst_api_nodes:    { model: on-demand-autoscaled, max: 6,   monthly_usd: 120 }
        nightly_etl_batch:  { model: spot-interruptible, count: 4, monthly_usd: 112 }
      storage_and_network:
        logs_lifecycle: "Standard to day 30 -> Infrequent to day 90 -> Delete"
        s3_vpc_gateway_endpoint: true # sample NAT processing rate assumption: $0.045/GB
  stdin: ""
  output: |-
    Manual calculations from these sample inputs (this valid declarative YAML emits no output; enforcing tags and configuring alerts require separate implementation):
    - Sample compute totals: $776/month overall (baseline $544 + on-demand burst $120 + spot batch $112) and $656/month for baseline plus spot; the $776/month total is 41.2% below an illustrative $1,320/month all-on-demand baseline
    - Sample NAT processing savings: 10,000 GB of same-region S3 traffic x illustrative $0.045/GB NAT processing rate = $450/month when routed via a VPC gateway endpoint
    - Alert timing: budget and daily-delta alerts depend on the cloud provider's billing data reporting delay
  text: The baseline nodes carry the commitment because they run all month. Burst nodes stay on demand because their hours vary with traffic, and the batch nodes use spot because a nightly job can restart after an interruption.
```

## Trace

```quarry-trace
caption: Match four common cloud bill surprises to their potential driver and FinOps action.
columns:
- Bill surprise
- Potential cost driver
- FinOps engineering action
rows:
- cells:
  - High NAT Gateway bill
  - Private subnets fetching S3 via NAT
  - Add VPC gateway endpoint to those subnets' route tables to avoid NAT per-GB processing charges
  text: AWS charges nothing extra for the gateway endpoint itself, so the saving starts with the first gigabyte. [src:aws-s3-gateway-endpoint] [src:aws-nat-pricing]
- cells:
  - Growing storage bill
  - Unexpired logs and orphan disks
  - Lifecycle expiry + orphan cleanup
  text: Deleted VMs can leave unattached block volumes that keep billing until someone deletes them. [src:aws-ebs-termination]
- cells:
  - High cross-AZ transfer
  - Chatty services calling remote AZs
  - Topology-aware local-AZ routing
  text: Prefer same-AZ healthy Pods while keeping multi-AZ failover. [src:k8s-traffic-distribution]
- cells:
  - 'Illustrative reading: 8% average CPU'
  - Possible overprovisioning
  - Verify peak CPU, memory, and workload needs first
  text: A memory-bound service or a nightly batch can need the larger size although its average CPU is low. [src:finops-usage-optimization] [src:eks-compute-cost]
```

## The trap

Purchasing 3-year reserved instances before right-sizing your fleet can lock you into paying for oversized or obsolete instance families for years. [src:finops-framework] Fix clear waste in CPU, memory, and idle non-production schedules first, then cover only the steady 24/7 floor with 1-year flexible savings plans. [src:finops-framework] [src:aws-pricing-models]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/qc-spot-fit
  q: 'Which workload fits capacity that can be interrupted on short notice: a primary relational database or a stateless image-thumbnail worker reading from a retryable queue?'
  a: The stateless image-thumbnail worker, because spot instances can be reclaimed on short notice and idempotent queue jobs can be retried on another worker if an instance stops.
  why: When the instance under a primary database is reclaimed, the database stops accepting writes until another instance takes over.
  cite: aws-spot-best-practices
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/qc-rightsize-order
  q: Why should teams right-size instances and shut down idle staging environments before buying 1-year or 3-year savings commitments?
  a: A commitment bought to cover oversized or idle resources is billed for its whole term, and whatever the later, smaller usage does not absorb is wasted.
  why: The steady load that remains after right-sizing tells the team how much to commit.
  cite: finops-framework
- id: cloud-and-devops/security-observability-sre-and-finops/cloud-cost-models-and-finops/qc-egress-nat
  q: A private-subnet analytics cluster downloads 20 TB per month from object storage in the same region through a NAT gateway. How can you bypass that NAT gateway per-GB processing fee cleanly?
  a: Create a VPC gateway endpoint for the object storage service and associate it with the private subnets' route tables, so traffic stays on the internal cloud backbone and bypasses NAT per-GB processing fees.
  why: Cloud NAT gateways charge per gigabyte processed even for same-region cloud storage API calls.
  cite: aws-well-architected
```
