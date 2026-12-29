---
id: b199bc97-0d92-5bb6-b2ad-4a98d63e3a81
slug: overview
title: 'Transport layer: UDP and TCP'
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/transport-layer-udp-and-tcp
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - ports-multiplexing-and-udp
  - reliable-delivery-and-sliding-windows
  - tcp-headers-handshake-and-teardown
  - tcp-flow-and-congestion-control
---

# Transport layer: UDP and TCP

## The story

Multiplex application processes using ports, weigh UDP's minimal framing against reliable sliding-window ARQ protocols, and trace TCP's three-way handshake, flow window, and congestion control sawtooth.

## Vocabulary

```quarry-vocab
- id: multiplexing
  term: multiplexing and demultiplexing
  plain: Combining data from multiple application sockets into transport segments on the sender and delivering each arriving segment to the matching socket on the receiver.
- id: udp
  term: UDP (User Datagram Protocol)
  plain: A connectionless transport protocol adding only ports, length, and a checksum (8-byte header) with no handshake, ordering, or retransmission.
- id: sliding-window
  term: sliding window
  plain: A bounded range of unacknowledged sequence numbers a sender may keep in flight simultaneously to pipeline packets across the network.
- id: three-way-handshake
  term: three-way handshake
  plain: TCP's SYN, SYN-ACK, ACK exchange that synchronizes initial sequence numbers and verifies bidirectional reachability before data flows.
- id: rwnd
  term: receive window (rwnd)
  plain: The free receive-buffer space a TCP receiver advertises in every header so the sender does not overflow the receiver's memory.
- id: cwnd
  term: congestion window (cwnd)
  plain: The sender-side limit on unacknowledged bytes in flight, adjusted dynamically in response to ACKs and loss to respond to shared-link congestion.
- id: aimd
  term: AIMD
  plain: 'Additive Increase, Multiplicative Decrease: growing cwnd linearly by about 1 MSS per RTT during congestion avoidance and halving it on congestion.'
```
