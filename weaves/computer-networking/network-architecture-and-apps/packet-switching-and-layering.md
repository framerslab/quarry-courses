---
id: f5dbdeea-7601-531b-ba29-7829f2dde756
slug: packet-switching-and-layering
title: Packet switching and protocol layers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/network-architecture-and-apps/packet-switching-and-layering
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-ch1
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 1.3 Architecture'
    url: https://book.systemsapproach.org/foundation/architecture.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "1.3.1 Layering and Protocols; 1.3.2 Encapsulation; 1.3.4 OSI Model; 1.3.5 Internet Architecture"
  - id: peterson-davie-reqs
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 1.2 Requirements'
    url: https://book.systemsapproach.org/foundation/requirements.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "1.2.2 Scalable Connectivity; 1.2.3 Cost-Effective Resource Sharing"
  - id: dordal-ch1
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 1 An Overview of Networks'
    url: https://intronetworks.cs.luc.edu/current2/html/intro.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "1.1 Layers; 1.3 Packets; 1.4 Datagram Forwarding; 1.10 IP - Internet Protocol; 1.12 Transport; 1.15 IETF and OSI"
  - id: dordal-links
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 6 Links'
    url: https://intronetworks.cs.luc.edu/current2/html/links.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "6.2 Time-Division Multiplexing"
  - id: dordal-ipv4
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 9 IP version 4'
    url: https://intronetworks.cs.luc.edu/current2/html/ipv4.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "9.1 The IPv4 Header"
  - id: wireshark-ethernet
    publisher: Wireshark Foundation
    title: 'Wireshark Wiki: Ethernet (IEEE 802.3)'
    url: https://wiki.wireshark.org/Ethernet
    accessed: "2026-12-24"
    license: All rights reserved
    section: Packet format; Allowed Packet Lengths
  - id: rfc-1122
    publisher: IETF
    title: 'RFC 1122: Requirements for Internet Hosts: Communication Layers'
    url: https://www.rfc-editor.org/rfc/rfc1122.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1.1.3 Internet Protocol Suite; 1.3.3 Terminology"
  - id: rfc-1812
    publisher: IETF
    title: 'RFC 1812: Requirements for IP Version 4 Routers'
    url: https://www.rfc-editor.org/rfc/rfc1812.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1.1.1 What is a Router; 5.2.1 Forwarding Algorithm"
  - id: rfc-9293
    publisher: IETF
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "3.7.1. Maximum Segment Size Option"
---

# Packet switching and protocol layers

## In plain words

A **packet-switched network** splits each message into small packets that share links dynamically through statistical multiplexing, rather than reserving capacity for each conversation as circuit switching does. [src:peterson-davie-reqs] [src:dordal-ch1] Protocol stacks divide networking into layers (application, transport, network, link, and physical) so upper protocol layers wrap data from above with framing as required (headers, and for link protocols such as Ethernet, a frame check sequence trailer) in a process called **encapsulation**, while the physical layer encodes bits onto the wire. [src:dordal-ch1] [src:peterson-davie-ch1] [src:wireshark-ethernet]

In a **circuit-switched** telephone call, the network reserves a dedicated frequency band or time slot end to end for the entire conversation even during silence. [src:dordal-links] [src:peterson-davie-reqs] On the internet, traffic is bursty: a browser fetches a page, and then the link sits idle while you read it. Splitting messages into discrete packets lets routers interleave bursts from many users across one shared link using store-and-forward queues. [src:peterson-davie-reqs] [src:dordal-links]

The **TCP/IP five-layer model** maps onto real software and hardware: applications generate messages (HTTP, DNS), the transport layer wraps them into segments (TCP) or datagrams (UDP), the network layer adds IP headers to form packets, the link layer wraps frames (Ethernet, Wi-Fi), and the physical layer encodes bits as electrical, optical, or radio signals. [src:dordal-ch1] [src:rfc-1122] [src:peterson-davie-ch1] The **OSI seven-layer model** adds session and presentation layers above transport, though modern internet protocols fold both into applications and TLS. [src:dordal-ch1]

## Picture

```quarry-visual
caption: Upper protocol layers add framing during encapsulation (a 20-byte TCP base header, a 20-byte IPv4 base header, and an Ethernet 14-byte header plus 4-byte FCS trailer in this 1000-byte example) before bits enter the wire. [src:dordal-ch1] [src:wireshark-ethernet]
alt: 'Four connected stage tiles moving down the protocol stack: Application holds 1000 B GET; Transport adds 20 B TCP header for 1020 B; Network adds 20 B IPv4 header for 1040 B; Link adds 18 B Ethernet framing for 1058 B.'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - App (HTTP)
      - "1000 B payload"
    - - "+20 B TCP"
      - "1020 B segment"
    - - "+20 B IPv4"
      - "1040 B packet"
    - - "+18 B Eth"
      - "1058 B frame"
  alt: 'Four connected stage tiles moving down the protocol stack: Application holds 1000 B GET; Transport adds 20 B TCP header for 1020 B; Network adds 20 B IPv4 header for 1040 B; Link adds 18 B Ethernet framing for 1058 B.'
```

![Four connected stage tiles moving down the protocol stack: Application holds 1000 B GET; Transport adds 20 B TCP header for 1020 B; Network adds 20 B IPv4 header for 1040 B; Link adds 18 B Ethernet framing for 1058 B.](./assets/diagrams/packet-switching-and-layering-picture-1.svg)

## Why it works

Layering creates an hourglass architecture centered on IP: you can swap copper Ethernet for fiber or Wi-Fi at the bottom, or swap HTTP for SSH at the top, without rewriting every layer in between. [src:peterson-davie-ch1] Knowing exact header sizes also tells you protocol overhead and maximum payload size (MSS) when Ethernet carries at most 1500 bytes of data in a frame. [src:dordal-ch1] [src:rfc-9293]

## The rule

Packet switching shares bursty links by forwarding self-contained packets; [src:peterson-davie-reqs] [src:dordal-ch1] as data descends the stack, protocol layers add framing as required (TCP and IPv4 prepend headers, and Ethernet prepends a 14-byte header and appends a 4-byte frame check sequence), and the receiver removes matching framing as data ascends. [src:dordal-ch1] [src:wireshark-ethernet] [src:peterson-davie-ch1]

## How to do it

1. Identify whether a link reserves fixed capacity per user (circuit switching) or interleaves bursts through shared queues (packet switching). [src:peterson-davie-reqs]
2. Sort the parts of one real packet into layers. In a DNS lookup sent over Wi-Fi, for example, the DNS query is application, UDP is transport, IP is network, and the Wi-Fi frame is link. [src:peterson-davie-ch1] [src:rfc-1122]
3. Add header and trailer lengths moving down the sender stack (for example 20 B TCP + 20 B IPv4 + 14 B Ethernet header + 4 B Ethernet FCS = 58 B overhead). [src:dordal-ch1] [src:wireshark-ethernet]
4. Track how far up the stack each device reads during ordinary forwarding: a Layer 2 switch reads the link header, [src:dordal-ch1] an IP router reads the IP header too, [src:rfc-1812] and only the two hosts process TCP and the application data. [src:rfc-1122] [src:peterson-davie-ch1]

## Worked example

```quarry-example
- id: computer-networking/network-architecture-and-apps/packet-switching-and-layering/statistical-multiplexing-and-overhead
  title: Compare circuit reservation vs statistical sharing and frame overhead
  code: |-
    python3 - <<'EOF'
    import math

    capacity_mbps, per_user_mbps = 10, 1
    circuit_users = capacity_mbps // per_user_mbps
    n, p = 35, 0.1
    p_overload = sum(math.comb(n, k) * (p ** k) * ((1 - p) ** (n - k)) for k in range(11, n + 1))

    payload, tcp_hdr, ipv4_hdr, eth_hdr, eth_fcs = 1460, 20, 20, 14, 4
    overhead = tcp_hdr + ipv4_hdr + eth_hdr + eth_fcs
    frame = payload + overhead
    efficiency = payload / frame * 100

    print(f"Circuit limit: {circuit_users} users (fixed slots)")
    print(f"Packet sharing: {n} users, P(>10 active) = {p_overload * 100:.4f}%")
    print(f"Wire frame: {frame} bytes ({payload} B payload + {overhead} B headers/FCS, {efficiency:.1f}% payload efficiency)")
    EOF
  stdin: ""
  output: |
    Circuit limit: 10 users (fixed slots)
    Packet sharing: 35 users, P(>10 active) = 0.0424%
    Wire frame: 1518 bytes (1460 B payload + 58 B headers/FCS, 96.2% payload efficiency)
  text: Circuit switching caps a 10 Mbps link at 10 users regardless of idle time. [src:peterson-davie-reqs] Under independent 10% activity, 35 packet-switched users exceed 10 active bursts with probability 0.0424%, while TCP, IPv4, and Ethernet framing add 58 bytes (20 B TCP, 20 B IPv4, 14 B Ethernet header, and 4 B FCS trailer) around a 1460-byte payload. [src:dordal-ch1] [src:wireshark-ethernet]
```

## Trace

```quarry-trace
caption: Trace one HTTP message descending a sender, crossing a router, and ascending a receiver
columns:
- Hop / Layer
- Unit name
- Action
rows:
- cells:
  - Sender App
  - Message
  - Builds a 1000 B request that opens with the line `GET /index.html HTTP/1.1`
  text: Application hands raw bytes to the OS transport socket. [src:dordal-ch1]
- cells:
  - Sender Transport
  - Segment
  - Prepends 20 B TCP header with source/dest ports
  text: Segment size becomes 1020 B. [src:rfc-1122] [src:dordal-ch1]
- cells:
  - Sender Network & Link
  - Packet -> Frame
  - IPv4 prepends 20 B header; Ethernet prepends 14 B header and appends 4 B FCS
  text: Complete 1058 B frame (1000 + 20 + 20 + 14 + 4) is transmitted onto the LAN. [src:dordal-ch1] [src:wireshark-ethernet]
- cells:
  - Intermediate Router
  - Layer 3 forward
  - Strips incoming Ethernet header and FCS, checks destination IP, decrements IPv4 TTL and updates header checksum, adds next-hop link framing
  text: Ordinary IP forwarding uses the destination IP address, decrements the IPv4 TTL, and updates the header checksum while leaving TCP and HTTP untouched, though routers can also inspect higher-layer fields. [src:dordal-ipv4] [src:rfc-1812] [src:peterson-davie-ch1]
- cells:
  - Receiver Stack
  - Decapsulation
  - Strips link framing, IP header, and TCP header in reverse order
  text: Delivers the original 1000 B HTTP message to the web server process. [src:peterson-davie-ch1]
```

## The trap

Do not confuse a router's behavior with an end host's: an intermediate IP router strips and replaces the Layer 2 link header at every hop (changing source and destination MAC addresses), while leaving the IP destination address and transport payload intact. [src:rfc-1812] [src:dordal-ch1] [src:dordal-ipv4] Also remember Ethernet's 1500-byte MTU limits the IP packet (IP + TCP + payload), excluding the 14-byte Ethernet header and 4-byte FCS trailer. [src:rfc-1812] [src:dordal-ch1] [src:wireshark-ethernet]

## Quick checks

```quarry-quick
- id: computer-networking/network-architecture-and-apps/packet-switching-and-layering/max-tcp-payload-in-mtu
  q: An Ethernet link has an MTU of 1500 bytes. With standard 20-byte IPv4 and 20-byte TCP headers, what is the maximum application payload (MSS) per packet?
  a: "1460 bytes."
  why: MTU covers the IP packet, so 1500 - 20 (IPv4) - 20 (TCP) = 1460 bytes of application data.
  cite: rfc-9293
- id: computer-networking/network-architecture-and-apps/packet-switching-and-layering/router-layers
  q: Which layers of the TCP/IP stack does a standard IP router implement when forwarding ordinary traffic?
  a: Physical, link, and network layers (Layers 1 through 3).
  why: A router receives and transmits physical-layer signals, decapsulates the incoming link frame, reads the IP header to pick the next hop, and re-encapsulates the packet in the outgoing link frame without running transport or application protocols.
  cite: peterson-davie-ch1
- id: computer-networking/network-architecture-and-apps/packet-switching-and-layering/why-packet-switching
  q: Why can a packet-switched network support far more bursty web users on a shared link than a circuit-switched network of equal capacity?
  a: Statistical multiplexing lets active users consume idle bandwidth whenever other users are silent, rather than reserving unused slots.
  why: A person who is reading a page sends nothing, so it is rare that many users send at once, and a queue can absorb a short overlap.
  cite: peterson-davie-reqs
```
