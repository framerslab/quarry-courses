---
id: ff06f4cb-85c6-564f-bc19-0ab36923d4c1
slug: ipv6-dhcp-nat-and-icmp
title: IPv6, DHCP, NAT, and ICMP
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/ip-addressing-and-routing/ipv6-dhcp-nat-and-icmp
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-8200
    publisher: IETF
    title: 'RFC 8200: Internet Protocol, Version 6 (IPv6) Specification'
    url: https://www.rfc-editor.org/rfc/rfc8200.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-2131
    publisher: IETF
    title: 'RFC 2131: Dynamic Host Configuration Protocol'
    url: https://www.rfc-editor.org/rfc/rfc2131.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-792
    publisher: IETF
    title: 'RFC 792: Internet Control Message Protocol'
    url: https://www.rfc-editor.org/rfc/rfc792.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-ip
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.2 Internet (IP), DHCP, NAT, and IPv6'
    url: https://book.systemsapproach.org/internetworking/basic-ip.html
    accessed: "2026-12-09"
    license: CC BY 4.0
---

# IPv6, DHCP, NAT, and ICMP

## In plain words

Modern networks rely on four companion network-layer protocols: **IPv6** expands addresses to 128 hexadecimal bits with a streamlined 40-byte header; **DHCP** leases host IP configurations via four DORA messages; **NAT** shares one public IPv4 address across private LANs using port translation tables; and **ICMP** reports control errors like TTL expiration and destination unreachability. [src:rfc-8200] [src:rfc-2131] [src:rfc-792]

Writing 128-bit **IPv6** addresses in binary would be unreadable, so each group of four bits becomes one hexadecimal digit arranged in eight 16-bit colon-separated groups (for example `2001:0db8:0000:0000:0000:0000:0000:0042`). Two shorthand rules compress it: strip leading zeros inside each group, and replace ONE contiguous run of all-zero groups with `::`, giving `2001:db8::42`. IPv6 drops router fragmentation and header checksums (relying on link CRC and transport checksums) for faster hardware forwarding. [src:rfc-8200]

When a laptop joins a network, **DHCP** runs **DORA**: the client broadcasts `DHCP Discover` (from `0.0.0.0:68` to `255.255.255.255:67`), servers reply with `DHCP Offer`, the client broadcasts `DHCP Request` selecting one lease (broadcasting so any other DHCP servers that sent offers learn their offers were declined and can reclaim those addresses), and the chosen server confirms with `DHCP Ack` carrying the IP address and configuration options such as subnet mask, default gateway, and DNS server. Because IPv4 ran short, edge routers run **NAPT (Port-Restricted NAT)** translating private RFC 1918 addresses (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and ephemeral source ports into one public WAN IP plus unique external ports. **ICMP** rides inside IP packets to power `ping` (Type 8 Echo Request / Type 0 Echo Reply) and `traceroute`, which sends probes with successive `TTL` values `1, 2, 3, ...` so each responding router decrements `TTL` to 0 and replies with an ICMP Type 11 Time Exceeded message whose source IP identifies that hop (though routers that suppress or rate-limit ICMP replies can be missed). [src:rfc-2131] [src:rfc-792] [src:peterson-davie-ip]

## Picture

```quarry-visual
caption: DHCP leases an IP address and can supply configuration options; this diagram shows the Ack carrying the IP address, subnet mask, and gateway. [src:rfc-2131]
alt: 'Sequence diagram between Client and DHCP Server showing the four DORA messages: Discover broadcast, Offer with lease IP 10.0.0.25, Request accepting lease 10.0.0.25, and Ack confirming IP, mask, and gateway. [src:rfc-2131]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant S as DHCP Server
        C->>S: 1. Discover (bcast)
        S-->>C: 2. Offer (10.0.0.25)
        C->>S: 3. Request (10.0.0.25)
        S-->>C: 4. Ack (IP/mask/GW)
    title: DHCP four-step DORA lease
  alt: 'Sequence diagram between Client and DHCP Server showing the four DORA messages: Discover broadcast, Offer with lease IP 10.0.0.25, Request accepting lease 10.0.0.25, and Ack confirming IP, mask, and gateway. [src:rfc-2131]'
```

![Sequence diagram between Client and DHCP Server showing the four DORA messages: Discover broadcast, Offer with lease IP 10.0.0.25, Request accepting lease 10.0.0.25, and Ack confirming IP, mask, and gateway.](./assets/diagrams/ipv6-dhcp-nat-and-icmp-picture-1.svg)

## Why it works

Every device on home Wi-Fi or corporate Ethernet uses DHCP to obtain an address, NAT to reach IPv4 websites behind a single ISP address, and ICMP to diagnose unreachable hops. [src:rfc-2131] [src:rfc-792] Reading and writing compressed IPv6 addresses is routine in dual-stack clouds and mobile networks where IPv6 carries a large share of traffic. [src:rfc-8200]

## The rule

Compress IPv6 addresses by stripping per-group leading zeros and using `::` at most once; assign host configs with DHCP DORA; track private-to-public `(IP, port)` mappings in a NAT table; and diagnose reachability via ICMP Echo and Time Exceeded messages. [src:rfc-8200] [src:rfc-2131] [src:rfc-792]

## How to do it

1. Compress an IPv6 address by dropping leading zeros in every 4-hex-digit block and replacing the longest run of `0` blocks with `::` once only. [src:rfc-8200]
2. Follow DHCP DORA (`Discover -> Offer -> Request -> Ack`) over UDP ports `68` (client) and `67` (server). [src:rfc-2131]
3. Trace outbound NAT: rewrite `(private IP, private port)` to `(public WAN IP, unique NAT port)` and store the pair in the NAT translation table so returning replies rewrite back to the internal host. [src:peterson-davie-ip]
4. Interpret ICMP types: Type 8/0 for `ping` echo, Type 11 for `TTL` expired (`traceroute`), and Type 3 for destination/port unreachable. [src:rfc-792]

## Worked example

```quarry-example
- id: computer-networking/ip-addressing-and-routing/ipv6-dhcp-nat-and-icmp/nat-translation-and-ipv6-compression
  title: Trace NAPT port rewriting and IPv6 shorthand compression
  code: |-
    python3 - <<'EOF'
    import ipaddress

    full_v6 = "2001:0db8:0000:0000:000a:0000:0000:0001"
    short_v6 = ipaddress.IPv6Address(full_v6).compressed

    # NAPT table maps external ports on WAN 203.0.113.5 to distinct LAN (IP, port) pairs
    flows = [("192.168.1.10", 50120), ("192.168.1.11", 50120)]
    nat_table = {40001 + i: flow for i, flow in enumerate(flows)}

    print(f"IPv6 compressed: {short_v6}")
    entries = ", ".join(f"({ext} <-> {ip}:{port})" for ext, (ip, port) in nat_table.items())
    print(f"NAT entries: {entries}")
    EOF
  stdin: ""
  output: |
    IPv6 compressed: 2001:db8::a:0:0:1
    NAT entries: (40001 <-> 192.168.1.10:50120), (40002 <-> 192.168.1.11:50120)
  text: Even when two LAN hosts pick identical ephemeral source port `50120`, the NAT router assigns distinct external ports (`40001` and `40002`) so returning server packets demultiplex to the right private host. [src:rfc-8200] [src:peterson-davie-ip]
```

## Trace

```quarry-trace
caption: Trace one outbound and inbound packet through a NAPT router [src:peterson-davie-ip]
columns:
- Location
- Source IP:Port
- Dest IP:Port
rows:
- cells:
  - Leaves LAN host
  - '`192.168.1.10:50120`'
  - '`93.184.215.14:443`'
  text: Private RFC 1918 source IP cannot be routed across the public internet. [src:peterson-davie-ip]
- cells:
  - After NAT outbound
  - '`203.0.113.5:40001`'
  - '`93.184.215.14:443`'
  text: Router records `40001 <-> 192.168.1.10:50120` and recomputes IP and TCP checksums. [src:peterson-davie-ip]
- cells:
  - Server reply arrives at WAN
  - '`93.184.215.14:443`'
  - '`203.0.113.5:40001`'
  text: Router looks up destination port `40001` in its active NAT translation table. [src:peterson-davie-ip]
- cells:
  - Delivered on LAN
  - '`93.184.215.14:443`'
  - '`192.168.1.10:50120`'
  text: Host receives the reply without knowing NAT rewrote its address. [src:peterson-davie-ip]
```

## The trap

Never use `::` twice in an IPv6 address (like `2001:db8::a::1`): two double colons are ambiguous because you cannot tell how many zero groups belong to each gap. [src:rfc-8200] Also remember that NAPT breaks pure Layer 3/4 separation because the router must inspect and rewrite transport ports and recompute IP and TCP checksums, relying on an active translation-table entry to forward returning replies to the private LAN host. [src:peterson-davie-ip]

## Quick checks

```quarry-quick
- id: computer-networking/ip-addressing-and-routing/ipv6-dhcp-nat-and-icmp/ipv6-double-colon-rule
  q: Expand the compressed IPv6 address `fe80::1a:2` into all eight 4-hex-digit groups.
  a: '`fe80:0000:0000:0000:0000:0000:001a:0002`.'
  why: Three groups are explicitly shown (`fe80`, `1a`, `2`), so `::` expands to `8 - 3 = 5` zero groups, and each group pads to 4 hex digits.
  cite: rfc-8200
- id: computer-networking/ip-addressing-and-routing/ipv6-dhcp-nat-and-icmp/dhcp-request-broadcast
  q: Why does a DHCP client broadcast `DHCP Request` instead of unicasting it to the server whose `DHCP Offer` it accepted?
  a: So any other DHCP servers that sent offers learn their offer was declined and can return those offered IP addresses to their pools.
  why: Broadcasting the chosen server identifier lets competing DHCP servers immediately reclaim unused candidate leases.
  cite: rfc-2131
- id: computer-networking/ip-addressing-and-routing/ipv6-dhcp-nat-and-icmp/icmp-traceroute-mechanism
  q: How does `traceroute` discover the IP addresses of responding intermediate routers along a path?
  a: It sends probe packets with `TTL = 1, 2, 3, ...` so each responding router decrements TTL to 0 and replies with an ICMP Time Exceeded message whose source IP identifies that hop (some routers suppress or rate-limit these replies and may be missed).
  why: The source IP of each returning ICMP Type 11 message identifies the responding router at that hop distance, though filtered or rate-limited hops will not reply.
  cite: rfc-792
```
