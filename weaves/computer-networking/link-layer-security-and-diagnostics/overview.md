---
id: "135161b7-4488-5a85-abcd-e13ead25fefc"
slug: overview
title: Link layer, security, and diagnostics
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/link-layer-security-and-diagnostics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - ethernet-crc-arp-switches-and-vlans
  - wifi-80211-and-cellular-handoff
  - tls-13-pki-firewalls-and-vpns
  - wireshark-and-network-diagnostics
---

# Link layer, security, and diagnostics

## The story

Frame bits with Ethernet CRC, ARP, self-learning switches, STP, and VLANs, coordinate shared radio channels in Wi-Fi and cellular networks, protect traffic with TLS 1.3, PKI, firewalls, and VPNs, and debug live flows with Wireshark and shell tools.

## Vocabulary

```quarry-vocab
- id: mac-address
  term: MAC address
  plain: A 48-bit (6-byte) hardware link-layer address written in hexadecimal (such as 00:1a:2b:3c:4d:5e) identifying a network interface on a local LAN.
- id: arp
  term: ARP (Address Resolution Protocol)
  plain: A local LAN protocol that broadcasts an IPv4 query ('Who has IP X?') to discover the matching 48-bit MAC address and caches the mapping.
- id: crc
  term: CRC (Cyclic Redundancy Check)
  plain: A check value, based on the remainder of a polynomial division, that is appended to a link-layer frame (such as Ethernet's 32-bit FCS) so that the receiver can detect transmission errors.
- id: vlan
  term: VLAN (IEEE 802.1Q)
  plain: A logical Layer 2 broadcast domain on shared switches; on trunk links, a 4-byte 802.1Q tag with a 12-bit VLAN ID marks which VLAN a frame belongs to.
- id: csma-ca
  term: CSMA/CA (Collision Avoidance)
  plain: Wi-Fi 802.11 medium access combining carrier sensing, random backoff, link-layer ACKs, and optional RTS/CTS reservations because radios cannot detect collisions while transmitting.
- id: tls-13
  term: TLS 1.3
  plain: Transport Layer Security version 1.3 (RFC 8446), establishing authenticated, forward-secret encrypted channels (HTTPS) normally in 1 round trip, using ephemeral ECDHE and AEAD ciphers.
- id: packet-capture
  term: packet capture (pcap)
  plain: A timestamped recording of raw frames seen by a network interface, captured via tcpdump or Wireshark for layered protocol inspection.
```
