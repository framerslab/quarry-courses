---
id: "95be9f4c-4efc-5afb-979e-07f487245dea"
slug: ethernet-crc-arp-switches-and-vlans
title: Ethernet, CRC, ARP, switches, VLANs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/link-layer-security-and-diagnostics/ethernet-crc-arp-switches-and-vlans
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-eth
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.2 Switched Ethernet'
    url: https://book.systemsapproach.org/internetworking/ethernet.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: peterson-davie-crc
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.4 Error Detection'
    url: https://book.systemsapproach.org/direct/error.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "2.4.2 Cyclic Redundancy Check"
  - id: peterson-davie-frame
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.6 Multi-Access Networks'
    url: https://book.systemsapproach.org/direct/ethernet.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "2.6.2 Access Protocol"
  - id: peterson-davie-ip
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.3 Internet (IP)'
    url: https://book.systemsapproach.org/internetworking/basic-ip.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "3.3.4 Datagram Forwarding in IP; 3.3.6 Address Translation (ARP)"
  - id: rfc-826
    publisher: IETF
    title: 'RFC 826: An Ethernet Address Resolution Protocol (ARP)'
    url: https://www.rfc-editor.org/rfc/rfc826.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: dordal-ethernet
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 2 Ethernet Basics'
    url: https://intronetworks.cs.luc.edu/current2/html/ethernet1.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "2.4.1 Ethernet Learning Algorithm"
  - id: dordal-vlan
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 3 Advanced Ethernet'
    url: https://intronetworks.cs.luc.edu/current2/html/ethernet2.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "3.1 Spanning Tree Algorithm and Redundancy; 3.2 Virtual LAN (VLAN)"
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
    section: Frame Check Sequence (FCS) field
  - id: rfc-7348
    publisher: RFC Editor (Independent Submission)
    title: 'RFC 7348: Virtual eXtensible Local Area Network (VXLAN): A Framework for Overlaying Virtualized Layer 2 Networks over Layer 3 Networks'
    url: https://www.rfc-editor.org/rfc/rfc7348.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1. Introduction; 3.1. Limitations Imposed by Spanning Tree and VLAN Ranges"
  - id: rfc-1812
    publisher: IETF
    title: 'RFC 1812: Requirements for IP Version 4 Routers'
    url: https://www.rfc-editor.org/rfc/rfc1812.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "5.2.1 Forwarding Algorithm"
  - id: ip-neighbour-man
    publisher: iproute2 project (man7.org)
    title: 'ip-neighbour(8): neighbour/arp tables management'
    url: https://man7.org/linux/man-pages/man8/ip-neighbour.8.html
    accessed: "2026-12-24"
    license: All rights reserved
---

# Ethernet, CRC, ARP, switches, VLANs

## In plain words

The **link layer** moves frames across a single local network using **Ethernet** framing, **CRC-32** polynomial error detection, and 48-bit **MAC addresses**. [src:peterson-davie-frame] [src:peterson-davie-crc] **ARP** maps on-link IPv4 addresses to MAC addresses, **self-learning switches** build tables that give the port for each MAC address, **Spanning Tree Protocol (STP)** breaks Layer 2 broadcast loops, and **802.1Q VLANs** carve one switch into isolated broadcast domains. [src:rfc-826] [src:peterson-davie-eth]

An untagged Ethernet frame starts with a 14-byte header (6-byte destination MAC, 6-byte source MAC, 2-byte EtherType) and ends with a 4-byte **CRC-32 Frame Check Sequence (FCS)**. The EtherType names the payload between them: `0x0800` for an IPv4 packet, `0x0806` for an ARP message. [src:peterson-davie-frame] [src:dordal-ethernet] [src:wireshark-ethernet] Unlike simple addition checksums, CRC treats bit strings as polynomials over GF(2) (XOR without carry) and appends a check value based on the remainder after dividing by a generator polynomial `G`, which catches every single-bit error and most bursts of wrong bits. [src:peterson-davie-crc]

Before sending an IP packet to an on-link host or an on-link router next hop (such as the default gateway or a non-default local router selected by routing), a host checks its **ARP cache**; on a miss, it broadcasts an **ARP Request** (`dest MAC = ff:ff:ff:ff:ff:ff`) asking for that on-link next-hop IP's MAC, and the target replies unicast with its MAC. [src:peterson-davie-ip] [src:rfc-826] An **Ethernet switch** learns every eligible sender's `(source MAC, ingress port)` automatically within the relevant VLAN on arrival: if the destination MAC is known on another port, it **forwards** out that port; if on the same ingress port, it **filters** (drops) the frame; if unknown or broadcast, it **floods** all other forwarding ports in that VLAN. [src:dordal-ethernet] [src:peterson-davie-eth] Because Ethernet frames carry no TTL or hop-limit field, redundant links between switches let flooded frames circulate repeatedly around Layer 2 cycles; **STP** elects one root bridge and blocks redundant forwarding paths to break the loop [src:dordal-ipv4] [src:peterson-davie-eth], while **802.1Q VLANs** add a 4-byte tag (12-bit VLAN ID, up to 4094 VLANs) to keep separate groups' broadcasts isolated on shared trunk cabling. [src:rfc-7348] [src:dordal-vlan]

## Picture

```quarry-visual
caption: ARP broadcasts to find a local MAC while the switch learns each host's port from source MACs. [src:rfc-826] [src:peterson-davie-eth]
alt: 'Sequence diagram across Host A, Switch, and Host B: Host A broadcasts an ARP request for Host B''s IPv4 address to Switch, which learns A on port 1 on ingress and then floods; Host B returns a unicast ARP reply with MAC B to Switch, which learns B on port 2 on ingress and then forwards unicast; Host A sends an IP frame forwarded directly to port 2.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant A as Host A (p1)
        participant SW as Switch
        participant B as Host B (p2)
        A->>SW: ARP Req (bcast)
        Note over SW: Learn A on p1 (ingress)
        SW->>B: Flood ARP Req
        B-->>SW: ARP Reply (MAC B)
        Note over SW: Learn B on p2 (ingress)
        SW-->>A: Unicast ARP Reply
        A->>SW: IP frame to MAC B
        SW->>B: Direct forward p2
    title: ARP and self-learning switch
  alt: 'Sequence diagram across Host A, Switch, and Host B: Host A broadcasts an ARP request for Host B''s IPv4 address to Switch, which learns A on port 1 on ingress and then floods; Host B returns a unicast ARP reply with MAC B to Switch, which learns B on port 2 on ingress and then forwards unicast; Host A sends an IP frame forwarded directly to port 2.'
```

![Sequence diagram across Host A, Switch, and Host B: Host A broadcasts an ARP request for Host B's IPv4 address to Switch, which learns A on port 1 on ingress and then floods; Host B returns a unicast ARP reply with MAC B to Switch, which learns B on port 2 on ingress and then forwards unicast; Host A sends an IP frame forwarded directly to port 2.](./assets/diagrams/ethernet-crc-arp-switches-and-vlans-picture-1.svg)

## Why it works

An IPv4 packet crosses an Ethernet LAN only inside a frame, so its sender needs ARP to learn the next hop's MAC address, and switches use their MAC tables to keep it off ports that do not need it. A cabling loop with STP disabled can trigger a broadcast storm that overwhelms affected LAN links. [src:peterson-davie-ip] [src:dordal-vlan]

## The rule

Use ARP to resolve the on-link IPv4 next hop into a MAC address, check Ethernet frames for transmission errors using CRC modulo-2 division, learn switch tables from source MACs within each VLAN, block redundant Layer 2 loops with STP, and isolate broadcast domains with 802.1Q VLANs. [src:peterson-davie-ip] [src:peterson-davie-crc] [src:peterson-davie-eth]

## How to do it

1. Decide which address to ask for. A host at `10.0.1.10/24` sends an ARP request for `10.0.1.42` itself when the packet goes there, but for its router `10.0.1.1` when the packet goes to `10.0.2.20`. [src:peterson-davie-ip]
2. Compute a CRC remainder for `d`-bit data and `(r+1)`-bit generator `G`: append `r` zero bits to data and perform binary XOR division (no borrows) by `G`; the `r`-bit remainder is the check value. Ethernet's 32-bit FCS builds on this division but adds steps of its own, so this plain form shows the idea and does not reproduce a real FCS. [src:peterson-davie-crc] [src:wireshark-ethernet]
3. Keep a switch's MAC table by hand for one VLAN: write down the source MAC and its port first, then look up the destination and choose forward, filter, or flood. Cross out an entry that no frame has refreshed for a while. [src:dordal-ethernet] [src:peterson-davie-eth]
4. Tag frames on switch-to-switch trunks with IEEE 802.1Q VLAN IDs, so that each VLAN's floods stay in that VLAN. Traffic from one VLAN to another then needs a Layer 3 router. [src:dordal-vlan] [src:peterson-davie-eth]

## Worked example

```quarry-example
- id: computer-networking/link-layer-security-and-diagnostics/ethernet-crc-arp-switches-and-vlans/crc-and-arp-worked
  title: Compute a 3-bit CRC remainder and print a sample ARP table
  code: |-
    python3 - <<'EOF'
    def crc_rem(bits: str, gen: str) -> str:
        buf = list(bits)
        for i in range(len(bits) - len(gen) + 1):
            if buf[i] == "1":
                for j in range(len(gen)):
                    buf[i + j] = "0" if buf[i + j] == gen[j] else "1"
        return "".join(buf[-(len(gen) - 1):])

    data, gen = "101101", "1011"
    rem = crc_rem(data + "0" * (len(gen) - 1), gen)
    tx = data + rem
    check = crc_rem(tx, gen)
    print(f"CRC transmitted bits: {tx} (remainder R = {rem}; receiver check = {check})")

    arp_cache = {
        "192.168.1.1": ("eth0", "00:1a:2b:3c:4d:5e", "REACHABLE"),
        "192.168.1.42": ("eth0", "52:54:00:12:34:56", "STALE"),
    }
    for ip, (dev, mac, state) in arp_cache.items():
        print(f"{ip} dev {dev} lladdr {mac} {state}")
    EOF
  stdin: ""
  output: |
    CRC transmitted bits: 101101011 (remainder R = 011; receiver check = 000)
    192.168.1.1 dev eth0 lladdr 00:1a:2b:3c:4d:5e REACHABLE
    192.168.1.42 dev eth0 lladdr 52:54:00:12:34:56 STALE
  text: Modulo-2 XOR division of `101101000` by `1011` leaves remainder `011`; appending `011` produces `101101011`, which divides by `1011` at the receiver with remainder `000`. [src:peterson-davie-crc] The ARP table maps on-link IPv4 next hops (both local hosts and local routers; on Linux, `ip neigh show` inspects the live neighbor table). [src:peterson-davie-ip] [src:ip-neighbour-man]
```

## Trace

```quarry-trace
caption: Trace frame addresses across two Ethernet LANs separated by Router R1
columns:
- Segment
- Ethernet Src -> Dst MAC
- IP Src -> Dst IP
rows:
- cells:
  - Host A -> Router R1 (LAN 1)
  - '`MAC_A -> MAC_R1_left`'
  - '`10.0.1.10 -> 10.0.2.20`'
  text: Host A ARPs for its on-link next-hop router `R1`, NOT for remote Host B; IP destination stays `10.0.2.20`. [src:peterson-davie-ip]
- cells:
  - Inside Switch S1 on LAN 1
  - Unchanged (`MAC_A -> MAC_R1_left`)
  - Unchanged (`10.0.1.10 -> 10.0.2.20`)
  text: Switches operate transparently at Layer 2 without rewriting MAC or IP addresses. [src:peterson-davie-eth] [src:dordal-ipv4]
- cells:
  - Router R1 -> Host B (LAN 2)
  - '`MAC_R1_right -> MAC_B`'
  - '`10.0.1.10 -> 10.0.2.20`'
  text: Router R1 strips LAN 1's Ethernet framing, preserves the source and destination IP addresses, decrements the IPv4 TTL, recomputes the IPv4 header checksum, ARPs for `10.0.2.20` on LAN 2, and builds a fresh Ethernet frame. [src:rfc-1812] [src:dordal-ipv4]
```

## The trap

Never expect ARP to resolve a remote host's MAC address across a router. ARP broadcasts stop at Layer 3 router boundaries: to reach `93.184.215.14`, your laptop puts `93.184.215.14` in the IP destination field and its selected **on-link router's MAC** (such as the default gateway) in the Ethernet destination field. [src:rfc-1812] [src:peterson-davie-ip] Also remember switches split collision domains per port, but all ports in one VLAN still share a single **broadcast domain**. [src:dordal-ethernet] [src:dordal-vlan]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/ethernet-crc-arp-switches-and-vlans/remote-dest-mac
  q: Host `192.168.1.10/24` sends a packet to `8.8.8.8` through gateway `192.168.1.1`. Whose MAC address goes into the Ethernet destination field?
  a: The gateway `192.168.1.1`'s MAC address.
  why: Because `8.8.8.8` is outside `192.168.1.0/24`, the host resolves the MAC of the selected on-link next-hop router (`192.168.1.1`) while keeping `8.8.8.8` as the IP destination.
  cite: rfc-826
- id: computer-networking/link-layer-security-and-diagnostics/ethernet-crc-arp-switches-and-vlans/switch-mac-learning
  q: How does a self-learning Ethernet switch populate its forwarding table and decide when to flood?
  a: Whenever an eligible frame arrives on port `p`, the switch records `(source MAC -> port p)` within the relevant VLAN, forwards when the destination MAC is known on another port, filters when it is on port `p`, and floods broadcasts and unknown-destination frames.
  why: Each frame names its sender, so the table fills without any setup. Until a host has sent something, flooding is the way to reach it.
  cite: peterson-davie-eth
- id: computer-networking/link-layer-security-and-diagnostics/ethernet-crc-arp-switches-and-vlans/why-stp-needed
  q: Why can redundant links that form a loop between Ethernet switches cause a broadcast storm unless Spanning Tree Protocol (STP) runs?
  a: Ethernet frames carry no TTL or hop-limit field, so flooded broadcasts and unknown unicasts circulate repeatedly around Layer 2 loops and can overwhelm affected links and switch CPUs.
  why: STP blocks redundant forwarding paths logically to break Layer 2 cycles while keeping backup paths available for failover.
  cite: dordal-vlan
```
