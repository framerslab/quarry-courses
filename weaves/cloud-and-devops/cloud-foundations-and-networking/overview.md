---
id: "65c28973-1199-5f4c-be63-2b725728aa3e"
slug: overview
title: Cloud foundations and networking
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/cloud-foundations-and-networking
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - cloud-service-models-and-regions
  - vpc-subnets-cidr-and-routing
  - dns-load-balancers-and-tls
---

# Cloud foundations and networking

## The story

Learn how cloud providers divide responsibility across service models and physical fault domains, then design isolated virtual networks with CIDR subnets, routing tables, DNS, load balancers, and TLS termination.

## Vocabulary

```quarry-vocab
- id: cloud-and-devops/cloud-foundations-and-networking/term/shared-responsibility
  term: Shared responsibility model
  plain: The security and operations boundary dividing what the cloud provider manages (physical hardware, hypervisors, or managed runtimes) from what the customer secures (guest OS, code, IAM, and data).
- id: cloud-and-devops/cloud-foundations-and-networking/term/availability-zone
  term: Availability zone
  plain: One or more physically separate data centers within a cloud region with independent power, cooling, and networking linked by low-latency fiber.
- id: cloud-and-devops/cloud-foundations-and-networking/term/vpc
  term: Virtual private cloud
  plain: An isolated, software-defined virtual network in a cloud account where you control IP address ranges, subnets, route tables, and firewall rules.
- id: cloud-and-devops/cloud-foundations-and-networking/term/cidr
  term: CIDR block
  plain: Classless Inter-Domain Routing notation such as 10.0.0.0/16 specifying a base IP address and prefix length that fixes how many host addresses belong to a network.
- id: cloud-and-devops/cloud-foundations-and-networking/term/load-balancer
  term: Load balancer
  plain: A reverse proxy or network distributor that spreads incoming client connections across backend instances. It normally stops sending new traffic to an instance that its health checks have marked unhealthy.
- id: cloud-and-devops/cloud-foundations-and-networking/term/tls-termination
  term: TLS termination
  plain: Decrypting incoming HTTPS traffic at an edge proxy or load balancer so certificates are managed centrally before forwarding requests to backend services.
```
