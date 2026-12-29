---
id: fe934409-c873-5476-ad5f-1ac54f95f8a5
slug: overview
title: IP addressing and internet routing
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/ip-addressing-and-routing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - ipv4-cidr-and-subnet-math
  - ipv6-dhcp-nat-and-icmp
  - link-state-and-distance-vector
  - inter-as-routing-with-bgp
---

# IP addressing and internet routing

## The story

Partition IPv4 blocks with CIDR binary masks and longest-prefix match, deploy IPv6, DHCP, NAT, and ICMP, compute shortest paths via link-state and distance-vector routing, and trace inter-AS BGP policies.

## Vocabulary

```quarry-vocab
- id: cidr
  term: CIDR (Classless Inter-Domain Routing)
  plain: Representing an IP network prefix as address/prefix-length (such as 192.168.10.64/27) to allocate arbitrary power-of-two blocks and aggregate routes.
- id: longest-prefix-match
  term: longest-prefix match (LPM)
  plain: The router forwarding rule that picks the matching routing-table entry with the largest prefix length (most specific network bits).
- id: dhcp
  term: DHCP (Dynamic Host Configuration Protocol)
  plain: A four-message protocol (Discover, Offer, Request, Ack) that automatically leases an IP address, subnet mask, default gateway, and DNS server to a host.
- id: nat
  term: NAT / NAPT
  plain: Network Address (and Port) Translation, rewriting private RFC 1918 addresses and ports to a shared public IP address at an edge router.
- id: link-state
  term: link-state routing (OSPF)
  plain: Intra-domain routing where every router floods its neighbor link costs across the network and runs Dijkstra's algorithm on the full map.
- id: distance-vector
  term: distance-vector routing
  plain: Distributed Bellman-Ford routing where routers share only their current distance estimates with direct neighbors and relax costs iteratively.
- id: bgp
  term: BGP (Border Gateway Protocol)
  plain: The internet's inter-domain path-vector protocol exchanging reachable IP prefixes and AS paths across Autonomous Systems under business policies.
```
