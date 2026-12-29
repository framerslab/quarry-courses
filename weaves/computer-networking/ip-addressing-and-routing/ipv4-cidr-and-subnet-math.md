---
id: "7c41f001-e8e7-5ab2-a493-18087543c99b"
slug: ipv4-cidr-and-subnet-math
title: IPv4, CIDR, and subnet mask math
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/ip-addressing-and-routing/ipv4-cidr-and-subnet-math
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-4632
    publisher: IETF
    title: 'RFC 4632: Classless Inter-Domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan'
    url: https://www.rfc-editor.org/rfc/rfc4632.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-ip
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.2 Internet (IP)'
    url: https://book.systemsapproach.org/internetworking/basic-ip.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch4
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Chapter 4: The Network Layer: Data Plane'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# IPv4, CIDR, and subnet mask math

## In plain words

An **IPv4 address** is a 32-bit number written as four decimal octets, split by a **CIDR prefix** (`/n`) into `n` network bits and `32 - n` host bits. Routers aggregate contiguous blocks to shrink routing tables and forward each arriving IP datagram by **longest-prefix match (LPM)**, selecting whichever matching route shares the most leading bits with the destination IP. [src:rfc-4632] [src:peterson-davie-ip]

Each IPv4 datagram carries a 20-byte base header containing source and destination IP addresses, **TTL (Time To Live)** decremented by 1 at every router to limit packet lifetime in forwarding loops, a **Protocol** field (`6` for TCP, `17` for UDP, `1` for ICMP), and fragmentation fields when a packet exceeds a link's MTU. Under CIDR, a `/n` subnet contains `2^(32-n)` total addresses: for `/0` through `/30`, the all-zeros host pattern is the **network address** (whereas `/31` point-to-point links under RFC 3021 use both addresses as usable endpoints and `/32` identifies one host route), the all-ones host pattern is the **broadcast address** for `/0` through `/30` (neither `/31` nor `/32` has a subnet broadcast address), and the remaining `2^(32-n) - 2` addresses assign to hosts. [src:rfc-4632]

Binary place values show exact subnet boundaries directly. Take `192.168.10.77/27`: the first 24 bits lock `192.168.10`, leaving 3 network bits and `32 - 27 = 5` host bits in the final octet. Block size is `2^5 = 32`, so subnets start at `.0`, `.32`, `.64`, `.96`, and so on. Because `.77` in binary is `010 01101`, the top 3 bits (`010` -> `64`) name network `192.168.10.64/27`, the lower 5 host bits (`01101` -> `8 + 4 + 1 = 13`) give host offset 13, broadcast is `64 + 31 = 192.168.10.95`, and usable hosts span `.65` to `.94` (30 hosts). [src:rfc-4632] [src:kurose-ross-ch4]

## Picture

```quarry-visual
caption: The 5 host bits of 192.168.10.77/27 read 01101 = 8 + 4 + 1 = 13 above subnet base .64. [src:rfc-4632]
alt: Binary place-value lamps for the 5 host bits 01101 under place values 16, 8, 4, 2, and 1, with 8, 4, and 1 lit to sum 8 + 4 + 1 = 13. [src:rfc-4632]
drawing:
  kind: bit_place_values
  params:
    bits: "01101"
  alt: Binary place-value lamps for the 5 host bits 01101 under place values 16, 8, 4, 2, and 1, with 8, 4, and 1 lit to sum 8 + 4 + 1 = 13. [src:rfc-4632]
```

![Binary place-value lamps for the 5 host bits 01101 under place values 16, 8, 4, 2, and 1, with 8, 4, and 1 lit to sum 8 + 4 + 1 = 13.](./assets/diagrams/ipv4-cidr-and-subnet-math-picture-1.svg)

## Why it works

Every firewall rule, cloud VPC, Kubernetes pod range, and BGP route table runs on CIDR prefixes and longest-prefix match. [src:rfc-4632] Subnet allocations, overlap checks, and routing-table lookups are defined by network boundaries, usable host counts, and prefix aggregation rules. [src:peterson-davie-ip]

## The rule

For `/n`, compute host bits `h = 32 - n`, block size `2^h`, network ID by clearing the lowest `h` bits (`IP & mask`), broadcast by setting them to 1, and usable hosts `2^h - 2` for `/0` through `/30` (a `/31` point-to-point link has 2 usable endpoints and a `/32` identifies 1 address, with neither having a subnet broadcast address); forward packets via the matching route with the largest `/n`. [src:rfc-4632]

## How to do it

1. Find the number of host bits `h = 32 - n` and the subnet mask (`n` leading 1s followed by `h` trailing 0s). [src:rfc-4632]
2. Locate the prefix boundary: if `n` is a multiple of 8 (`/0`, `/8`, `/16`, `/24`, `/32`), the first `n / 8` octets are fixed network octets and any remaining octets are full host octets; otherwise, the boundary octet is octet `floor(n / 8) + 1` (1-indexed) with block step `2^(8 - (n mod 8))`. [src:rfc-4632]
3. To find the block's first address, keep fixed network octets, round any partial boundary octet down to a multiple of the step, and set trailing host octets to `0`; to find its last address, add `step - 1` to any partial boundary octet and set trailing host octets to `255`. For `/0` through `/30`, these are the **network address** and **broadcast address** (`/31` point-to-point links and `/32` host routes have no subnet broadcast address). [src:rfc-4632]
4. When multiple forwarding entries match a destination IP (for example `10.4.0.0/16` and `10.4.12.0/24`), always choose the entry with the **longest prefix** (`/24`). [src:kurose-ross-ch4]

## Worked example

```quarry-example
- id: computer-networking/ip-addressing-and-routing/ipv4-cidr-and-subnet-math/cidr-subnet-and-lpm-worked
  title: Compute subnet bounds for 192.168.10.77/27 and apply longest-prefix match
  code: |-
    python3 - <<'EOF'
    import ipaddress

    iface = ipaddress.IPv4Interface("192.168.10.77/27")
    net = iface.network
    hosts = list(net.hosts())
    print(f"Subnet: {net} | Broadcast: .{int(net.broadcast_address) & 255} | Usable: .{int(hosts[0]) & 255}-.{int(hosts[-1]) & 255} ({len(hosts)} hosts)")

    routes = [
        ("Route A", ipaddress.IPv4Network("0.0.0.0/0"), "eth0"),
        ("Route B", ipaddress.IPv4Network("192.168.10.0/24"), "eth1"),
        ("Route C", ipaddress.IPv4Network("192.168.10.64/27"), "eth2"),
    ]
    dest = iface.ip
    winner = max((r for r in routes if dest in r[1]), key=lambda r: r[1].prefixlen)
    print(f"LPM winner for {dest}: {winner[0]} ({winner[1]} -> {winner[2]})")
    EOF
  stdin: ""
  output: |
    Subnet: 192.168.10.64/27 | Broadcast: .95 | Usable: .65-.94 (30 hosts)
    LPM winner for 192.168.10.77: Route C (192.168.10.64/27 -> eth2)
  text: Clearing the lowest 5 bits of `.77` (`01001101 & 11100000 = 01000000`) gives network `.64`, and setting them to 1 gives broadcast `.95`. In the forwarding table, all three routes match `.77`, and LPM selects `/27` on `eth2` because 27 bits is the longest match. [src:rfc-4632] [src:kurose-ross-ch4]
```

## Trace

```quarry-trace
caption: Trace CIDR prefix lengths, masks, block sizes, and usable hosts across common IPv4 subnets [src:rfc-4632]
columns:
- Prefix
- Subnet mask
- Total IPs
- Usable hosts
rows:
- cells:
  - '`/24`'
  - '`255.255.255.0`'
  - "256"
  - "254"
  text: "8 host bits (`2^8 - 2 = 254` usable hosts). [src:rfc-4632]"
- cells:
  - '`/25`'
  - '`255.255.255.128`'
  - "128"
  - "126"
  text: Splits a `/24` cleanly into `.0` to `.127` and `.128` to `.255`. [src:rfc-4632]
- cells:
  - '`/26`'
  - '`255.255.255.192`'
  - "64"
  - "62"
  text: "6 host bits; four subnets starting at `.0`, `.64`, `.128`, `.192`. [src:rfc-4632]"
- cells:
  - '`/27`'
  - '`255.255.255.224`'
  - "32"
  - "30"
  text: "5 host bits; eight blocks of 32 addresses per `/24`. [src:rfc-4632]"
- cells:
  - '`/30`'
  - '`255.255.255.252`'
  - "4"
  - "2"
  text: Classic 2-host point-to-point router link subnet (network + 2 hosts + broadcast). [src:rfc-4632]
```

## The trap

Never aggregate two blocks unless they are equal-sized power-of-two neighbors aligned on the parent boundary: `192.168.2.0/24` and `192.168.3.0/24` aggregate cleanly into `192.168.2.0/23` (`...00000010` and `...00000011`), whereas `192.168.1.0/24` and `192.168.2.0/24` do NOT form a single `/23` because their bit-23 values differ (`00000001` vs `00000010`). [src:rfc-4632]

## Quick checks

```quarry-quick
- id: computer-networking/ip-addressing-and-routing/ipv4-cidr-and-subnet-math/cidr-26-usable-hosts
  q: What are the network address, broadcast address, and number of usable host addresses for `10.20.5.140/26`?
  a: Network `10.20.5.128`, broadcast `10.20.5.191`, and `62` usable hosts (`.129` to `.190`).
  why: A `/26` has 6 host bits (`2^6 = 64` block size); `140` lies in the `.128` to `.191` block, leaving `64 - 2 = 62` usable host addresses.
  cite: rfc-4632
- id: computer-networking/ip-addressing-and-routing/ipv4-cidr-and-subnet-math/lpm-selection
  q: A router table has `172.16.0.0/16 -> A`, `172.16.8.0/22 -> B`, and `172.16.9.128/25 -> C`. Which next hop forwards a packet to `172.16.9.200`?
  a: Next hop `C` (`172.16.9.128/25`).
  why: All three prefixes match `172.16.9.200`, and longest-prefix match chooses `/25` because 25 matching bits exceeds 22 and 16.
  cite: kurose-ross-ch4
- id: computer-networking/ip-addressing-and-routing/ipv4-cidr-and-subnet-math/aggregate-two-24s
  q: Can `198.51.100.0/25` and `198.51.100.128/25` be aggregated into a single CIDR prefix? If so, what is it?
  a: 'Yes: `198.51.100.0/24`.'
  why: The two `/25` blocks differ only in bit 25 (`0` vs `1`) and cover the entire aligned `0..255` range of `198.51.100.0/24`.
  cite: rfc-4632
```
