---
id: fba95d49-8ee7-5896-827c-86fe068be497
slug: overview
title: Network architecture and applications
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/network-architecture-and-apps
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - packet-switching-and-layering
  - delay-loss-throughput-and-bdp
  - http-versions-and-web-caching
  - dns-hierarchy-records-and-sockets
---

# Network architecture and applications

## The story

Trace how packet switching shares links through layered encapsulation, compute end-to-end delay and bandwidth-delay product, and follow HTTP requests, DNS lookups, and sockets between hosts.

## Vocabulary

```quarry-vocab
- id: packet-switching
  term: packet switching
  plain: Splitting messages into discrete chunks that share network links on demand instead of reserving a fixed circuit.
- id: encapsulation
  term: encapsulation
  plain: Wrapping an upper-layer message inside a lower-layer header (and optional trailer) as data moves down the protocol stack.
- id: transmission-delay
  term: transmission delay
  plain: The time a sender needs to push all L bits of a packet onto a link of rate R, equal to L divided by R.
- id: propagation-delay
  term: propagation delay
  plain: The time a signal takes to travel physical distance d across a medium at propagation speed s, equal to d divided by s.
- id: bandwidth-delay-product
  term: bandwidth-delay product
  plain: The product of link rate and round-trip time (R times RTT), measuring how many bits can be in flight simultaneously.
- id: dns-resolver
  term: recursive resolver
  plain: A DNS server that queries root, top-level domain, and authoritative servers on a client's behalf and caches the answer.
- id: socket
  term: socket
  plain: An operating-system endpoint pairing an IP address, protocol, and port number so application code can send and receive data.
```
