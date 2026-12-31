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
    title: 'Amazon VPC User Guide: Infrastructure security in Amazon VPC'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: rfc-4632
    publisher: IETF
    title: 'RFC 4632: Classless Inter-Domain Routing (CIDR)'
    url: https://datatracker.ietf.org/doc/html/rfc4632
    accessed: "2026-12-09"
  - id: aws-vpc-cidr-blocks
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: VPC CIDR blocks'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-basics
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: VPC basics'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-subnet-basics.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-subnets
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Subnets for your VPC'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-subnet-sizing
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Subnet CIDR blocks'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-internet-gateway
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Enable internet access for a VPC using an internet gateway'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-nat-gateway
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: NAT gateways'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-private-servers
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Example: VPC with servers in private subnets and NAT'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-web-db-servers
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Example: VPC for web and database servers'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-web-database-servers.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-security-groups
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Control traffic to your AWS resources using security groups'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-network-acls
    publisher: Amazon Web Services
    title: 'Amazon VPC User Guide: Control subnet traffic with network access control lists'
    url: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-vpc-peering
    publisher: Amazon Web Services
    title: 'Amazon VPC Peering Guide: How VPC peering connections work'
    url: https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-transit-gateway-vpc
    publisher: Amazon Web Services
    title: 'AWS Transit Gateway Guide: Amazon VPC attachments in AWS Transit Gateway'
    url: https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-fnd07-bp01
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: FND07-BP01 Define your network and connectivity strategy and centralized resources'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/fnd07-bp01.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-elb-how-it-works
    publisher: Amazon Web Services
    title: 'Elastic Load Balancing User Guide: How Elastic Load Balancing works'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# VPC subnets, CIDR and routing

## In plain words

A Virtual Private Cloud (VPC) carves an isolated private IP address space using CIDR notation into public and private subnets governed by route tables, gateways, and firewall rules. [src:aws-vpc] [src:aws-vpc-cidr-blocks] [src:aws-vpc-subnets] Placing load balancers in public subnets while keeping application servers and databases in private subnets, without public IP addresses, leaves the backend tiers no direct route to an internet gateway. [src:aws-vpc-private-servers] [src:aws-vpc-subnets] [src:aws-elb-how-it-works]

CIDR notation writes an IPv4 range as base-address/prefix, where the prefix counts fixed network bits and the remaining 32 minus prefix bits address hosts. [src:rfc-4632] For example, 10.0.0.0/16 holds 65,536 addresses (2 to the 16), and slicing it into /24 subnets yields 256 addresses each; standard AWS VPC subnets reserve the first four and last IPv4 addresses for network, router, DNS, future use, and broadcast, leaving 251 assignable addresses in a /24. [src:rfc-4632] [src:aws-vpc-subnet-sizing] On AWS, each VPC spans a single region, and every subnet maps to one availability zone so network tiers inherit zone-level fault isolation. [src:aws-vpc-basics] [src:aws-vpc-subnets]

A subnet is public when its route table has a direct route, such as 0.0.0.0/0, to an internet gateway; instances in that subnet also need public IP addresses to communicate directly over the internet. [src:aws-vpc-internet-gateway] A private subnet lacks a route to an internet gateway and can optionally route outbound IPv4 internet traffic through a NAT gateway sitting in a public subnet, which does not accept unsolicited inbound connections. [src:aws-vpc-internet-gateway] [src:aws-vpc-nat-gateway] Stateful security groups filter traffic per instance or service interface, while stateless network ACLs filter packets at subnet boundaries. [src:aws-vpc] [src:aws-vpc-security-groups]

## Picture

```quarry-visual
caption: Internet traffic reaches the public load balancer, which forwards requests to the private app, and the app connects to the private database. [src:aws-vpc-private-servers] [src:aws-vpc-web-db-servers]
alt: Left-to-right flowchart from Internet through IGW to a Public /24 subnet holding Load Balancer and NAT Gateway, forwarding on Port 8080 to a Private /24 subnet for App, which connects on Port 5432 to a separate Private /24 subnet for Database.
text: The public subnet is the only way in from the internet. Each later arrow is a connection that the next tier's security group has to allow. [src:aws-vpc-web-db-servers] [src:aws-vpc-security-groups]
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
  alt: Flowchart from Internet to IGW to an illustrative Public /24 LB+NAT subnet, forwarding example Port 8080 to a Private /24 App subnet, which connects on example Port 5432 to a separate Private /24 DB subnet.
```

![Flowchart from Internet to IGW to an illustrative Public /24 LB+NAT subnet, forwarding example Port 8080 to a Private /24 App subnet, which connects on example Port 5432 to a separate Private /24 DB subnet.](./assets/diagrams/vpc-subnets-cidr-and-routing-picture-1.svg)

## Why it works

Assigning public IP addresses directly to databases or internal microservices in a subnet that routes to an internet gateway puts them within reach of the public internet, and a security group rule open to every address then lets anyone connect to their administrative ports. [src:aws-vpc-internet-gateway] [src:aws-vpc-security-groups] VPC peering and VPN routing require unique destination CIDR ranges per connected network, because overlapping ranges cannot be routed unambiguously between two VPCs. [src:aws-vpc-peering] [src:aws-fnd07-bp01]

## The rule

Use non-overlapping RFC 1918 CIDR blocks, place only edge load balancers and NAT gateways in public subnets, keep application and database tiers in private subnets, and restrict security groups to the minimum required source and port. [src:aws-vpc-cidr-blocks] [src:aws-vpc-private-servers] [src:aws-vpc-web-db-servers]

## How to do it

1. Choose a private RFC 1918 CIDR block such as 10.20.0.0/16 that does not overlap other environments you may peer later. [src:aws-vpc-cidr-blocks] [src:aws-fnd07-bp01]
2. Split the VPC into paired public and private /24 subnets across at least two availability zones. [src:aws-vpc-private-servers] [src:aws-vpc-subnet-sizing]
3. Attach an internet gateway to the VPC, and point 0.0.0.0/0 in the public subnets' route table to it. For outbound IPv4 access from private subnets, create a public NAT gateway with an Elastic IP address in each zone's public subnet, and give the private subnets of each zone a route table whose 0.0.0.0/0 points to the NAT gateway of that zone. [src:aws-vpc-private-servers] [src:aws-vpc-internet-gateway] [src:aws-vpc-nat-gateway]
4. Chain stateful security groups so the app security group accepts port 8080 only from the load balancer security group, and the database accepts port 5432 only from the app security group. [src:aws-vpc-web-db-servers] [src:aws-vpc-security-groups]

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
  text: This valid YAML emits no runtime output. The /16 VPC contains 65,536 IPv4 addresses, and the four disjoint /24 subnets contain 1,024 addresses total (256 per subnet, with 251 assignable under standard AWS reservations). [src:rfc-4632] [src:aws-vpc-subnet-sizing] The placement section puts only the load balancer and NAT gateways in the public subnets and keeps the app and database in the private subnets, binding each tier to its security group so the declared ingress chain allows public traffic on 443, load balancer traffic to the app on 8080, and app traffic to the database on 5432 (outbound rules are omitted).
```

## Trace

```quarry-trace
caption: Trace CIDR prefix math and firewall behavior across common VPC choices.
columns:
- Network element
- Rule or size
- Operational effect
rows:
- cells:
  - "10.20.0.0/16"
  - "2^16 = 65,536 IPs"
  - Room for 256 /24 subnets
  text: "16 host bits provide 65,536 addresses, the size of 256 /24 subnets. A provider's quota can allow fewer subnets per network. [src:rfc-4632]"
- cells:
  - "10.20.11.0/24"
  - "2^8 = 256 IPs"
  - "251 usable IPs in AWS VPC [src:aws-vpc-subnet-sizing]"
  text: 'Plan by the assignable number: a group of 252 machines does not fit in this subnet. [src:aws-vpc-subnet-sizing]'
- cells:
  - Security group
  - Stateful, allow-only
  - Return response packets pass automatically
  text: Its rules can only allow. A network ACL can also deny, for example one address inside an allowed range. [src:aws-vpc-security-groups] [src:aws-vpc-network-acls]
- cells:
  - Network ACL
  - Stateless, allow/deny
  - Must allow ephemeral return ports too
  text: Rules are read in number order and the first match decides, so a deny with a low number wins over a later allow. [src:aws-vpc-network-acls]
```

## The trap

Giving every environment (dev, staging, and production) the exact same 10.0.0.0/16 CIDR block seems convenient on day one, then makes VPC peering or transit routing impossible later because overlapping addresses cannot be routed unambiguously. Allocate distinct non-overlapping CIDR blocks per environment from the start. [src:aws-vpc-peering] [src:aws-transit-gateway-vpc] [src:aws-fnd07-bp01]

## Quick checks

```quarry-quick
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/qc-cidr-count
  q: How many total IPv4 addresses are in a /26 subnet?
  a: "64 total addresses (2^(32 - 26) = 2^6 = 64)."
  why: The provider's reserved addresses come out of this total, so fewer than 64 can be given to machines.
  cite: rfc-4632
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/qc-private-outbound
  q: An application server in a private subnet needs to download security updates from the internet without accepting any inbound internet connections. What gateway should its route table target?
  a: A NAT gateway deployed in a public subnet.
  why: A public NAT gateway sends the server's outbound traffic to the internet under the gateway's own public address and passes replies back. It accepts no unsolicited inbound connections.
  cite: aws-vpc-nat-gateway
- id: cloud-and-devops/cloud-foundations-and-networking/vpc-subnets-cidr-and-routing/qc-sg-vs-nacl
  q: Why do security groups not need an explicit outbound rule for the client's ephemeral response port when you allow inbound TCP port 443?
  a: Security groups are stateful and automatically permit return traffic for any allowed incoming connection.
  why: Stateful firewalls track active connections, unlike stateless network ACLs which inspect inbound and outbound packets independently.
  cite: aws-vpc
```
