---
id: "424cb1ea-0aa3-574d-8a3f-06a0b44c9539"
slug: vpc-subnets-cidr-and-routing
title: VPC subnets, CIDR and routing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: aws-vpc
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Subnets, Route Tables, NAT Gateways, and Security Groups'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
    accessed: "2026-12-09"
  - id: rfc-4632
    publisher: IETF
    title: 'RFC 4632: Classless Inter-Domain Routing (CIDR)'
    url: https://datatracker.ietf.org/doc/html/rfc4632
    accessed: "2026-12-09"
---

# VPC subnets, CIDR and routing

## In plain words

A Virtual Private Cloud (VPC) carves an isolated private IP address space using CIDR notation into public and private subnets governed by route tables, gateways, and firewall rules. Placing load balancers in public subnets while keeping application servers and databases in private subnets removes direct internet gateway routes and public IP addresses from the backend tiers. [src:aws-vpc] [src:rfc-4632]

CIDR notation writes an IPv4 range as base-address/prefix, where the prefix counts fixed network bits and the remaining 32 minus prefix bits address hosts. For example, 10.0.0.0/16 holds 65,536 addresses (2 to the 16), and slicing it into /24 subnets yields 256 addresses each; standard AWS VPC subnets reserve the first four and last IPv4 addresses for network, router, DNS, future use, and broadcast, leaving 251 assignable addresses in a /24. Each VPC spans a single cloud region, and every subnet maps to one availability zone so network tiers inherit zone-level fault isolation. [src:rfc-4632] [src:aws-vpc]

A subnet is public when its route table has a direct route (0.0.0.0/0) to an internet gateway; instances in that subnet also need public IP addresses to communicate directly over the internet. A private subnet lacks a route to an internet gateway and can optionally route outbound IPv4 internet traffic through a NAT gateway sitting in a public subnet, which does not accept unsolicited inbound connections. Stateful security groups filter traffic per instance or service interface, while stateless network ACLs filter packets at subnet boundaries. [src:aws-vpc]

## Picture

```quarry-visual
caption: Internet traffic reaches the public load balancer, which forwards requests to the private app, and the app connects to the private database. [src:aws-vpc]
alt: Left-to-right flowchart from Internet through IGW to a Public /24 subnet holding Load Balancer and NAT Gateway, forwarding on Port 8080 to a Private /24 subnet for App, which connects on Port 5432 to a separate Private /24 subnet for Database. [src:aws-vpc]
text: A public subnet has a direct route to an internet gateway. A private subnet lacks that route and can optionally use a NAT gateway for outbound IPv4 internet access. [src:aws-vpc]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Net[Internet] --> IGW[IGW]
        IGW --> Pub[Public /24: LB+NAT]
        Pub -->|Port 8080| App[Private /24: App]
        App -->|Port 5432| DB[(Private /24: DB)]
    title: VPC public and private subnet tiers
  alt: Flowchart from Internet to IGW to an illustrative Public /24 LB+NAT subnet, forwarding example Port 8080 to a Private /24 App subnet, which connects on example Port 5432 to a separate Private /24 DB subnet. [src:aws-vpc] [src:rfc-4632]
```

![Flowchart from Internet to IGW to an illustrative Public /24 LB+NAT subnet, forwarding example Port 8080 to a Private /24 App subnet, which connects on example Port 5432 to a separate Private /24 DB subnet.](./assets/diagrams/vpc-subnets-cidr-and-routing-picture-1.svg)

## Why it works

Assigning public IP addresses directly to databases or internal microservices makes administrative ports reachable from the public internet. VPC peering and VPN routing require unique destination CIDR ranges per connected network, because overlapping ranges cannot be routed unambiguously between two VPCs. [src:aws-vpc] [src:rfc-4632]

## The rule

Use non-overlapping RFC 1918 CIDR blocks, place only edge load balancers and NAT gateways in public subnets, keep application and database tiers in private subnets, and restrict security groups to the minimum required source and port. [src:aws-vpc] [src:rfc-4632]

## How to do it

1. Choose a private RFC 1918 CIDR block such as 10.20.0.0/16 that does not overlap other environments you may peer later. [src:rfc-4632]
2. Split the VPC into paired public and private /24 subnets across at least two availability zones. [src:aws-vpc]
3. Attach a route table with 0.0.0.0/0 pointing to an internet gateway for public subnets, and a separate route table with no internet gateway route (optionally pointing 0.0.0.0/0 to a NAT gateway for outbound IPv4 internet access) for private subnets. [src:aws-vpc]
4. Chain stateful security groups so the app security group accepts port 8080 only from the load balancer security group, and the database accepts port 5432 only from the app security group. [src:aws-vpc]

## Worked example

```quarry-example
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/vpc-subnet-plan
  title: Two-AZ VPC CIDR plan, route tables, and chained security groups
  code: |-
    vpc_cidr: 10.20.0.0/16
    subnets:
      public_a:  { cidr: 10.20.1.0/24,  az: us-east-1a, default_route: igw-main }
      public_b:  { cidr: 10.20.2.0/24,  az: us-east-1b, default_route: igw-main }
      private_a: { cidr: 10.20.11.0/24, az: us-east-1a, default_route: nat-a }
      private_b: { cidr: 10.20.12.0/24, az: us-east-1b, default_route: nat-b }
    placement:
      load_balancer: { subnets: [public_a, public_b],   security_group: sg_lb }
      nat_gateways:  { subnets: [public_a, public_b] }
      app:           { subnets: [private_a, private_b], security_group: sg_app }
      database:      { subnets: [private_a, private_b], security_group: sg_db }
    security_groups:
      sg_lb:  { ingress: ["0.0.0.0/0:443"] }
      sg_app: { ingress: ["sg_lb:8080"] }
      sg_db:  { ingress: ["sg_app:5432"] }
  stdin: ""
  output: ""
  text: This valid YAML emits no runtime output. The /16 VPC contains 65,536 IPv4 addresses, and the four disjoint /24 subnets contain 1,024 addresses total (256 per subnet, with 251 assignable under standard AWS reservations). The placement section puts only the load balancer and NAT gateways in the public subnets and keeps the app and database in the private subnets, binding each tier to its security group so the declared ingress chain allows public traffic on 443, load balancer traffic to the app on 8080, and app traffic to the database on 5432 (outbound rules are omitted). [src:aws-vpc] [src:rfc-4632]
```

## Trace

```quarry-trace
caption: Trace CIDR prefix math and firewall behavior across common VPC choices. [src:rfc-4632] [src:aws-vpc]
columns:
- Network element
- Rule or size
- Operational effect
rows:
- cells:
  - "10.20.0.0/16"
  - "2^16 = 65,536 IPs"
  - Holds up to 256 /24 subnets
  text: "16 host bits provide 65,536 addresses, enough to carve up to 256 /24 subnets across multi-zone tiers and cluster workloads. [src:rfc-4632]"
- cells:
  - "10.20.11.0/24"
  - "2^8 = 256 IPs"
  - "251 usable IPs in AWS VPC"
  text: Standard AWS VPC subnets reserve the first four and last IPv4 addresses, leaving 251 assignable addresses in a /24. [src:aws-vpc]
- cells:
  - Security group
  - Stateful, allow-only
  - Return response packets pass automatically
  text: Allowing inbound 443 automatically permits outbound replies on that TCP flow. [src:aws-vpc]
- cells:
  - Network ACL
  - Stateless, allow/deny
  - Must allow ephemeral return ports too
  text: Evaluated in rule-number order at subnet borders for both directions. [src:aws-vpc]
```

## The trap

Giving every environment (dev, staging, and production) the exact same 10.0.0.0/16 CIDR block seems convenient on day one, then makes VPC peering or transit routing impossible later because overlapping addresses cannot be routed unambiguously. Allocate distinct non-overlapping CIDR blocks per environment from the start. [src:rfc-4632] [src:aws-vpc]

## Quick checks

```quarry-quick
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/qc-cidr-count
  q: How many total IPv4 addresses are in a /26 subnet?
  a: "64 total addresses (2^(32 - 26) = 2^6 = 64)."
  why: An IPv4 address has 32 bits; fixing 26 prefix bits leaves 6 host bits, giving 2^6 = 64 addresses before cloud reservations.
  cite: rfc-4632
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/qc-private-outbound
  q: An application server in a private subnet needs to download security updates from the internet without accepting any inbound internet connections. What gateway should its route table target?
  a: A NAT gateway deployed in a public subnet.
  why: A NAT gateway translates outbound private traffic to a public IP and passes replies back, while dropping unsolicited inbound connections.
  cite: aws-vpc
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/qc-sg-vs-nacl
  q: Why do security groups not need an explicit outbound rule for the client's ephemeral response port when you allow inbound TCP port 443?
  a: Security groups are stateful and automatically permit return traffic for any allowed incoming connection.
  why: Stateful firewalls track active connections, unlike stateless network ACLs which inspect inbound and outbound packets independently.
  cite: aws-vpc
```
