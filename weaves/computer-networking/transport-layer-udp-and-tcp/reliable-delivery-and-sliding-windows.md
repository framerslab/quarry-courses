---
id: "18b12ace-e148-5215-af14-538b90730daf"
slug: reliable-delivery-and-sliding-windows
title: Reliable delivery and sliding windows
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-sw
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.5 Reliable Transmission (Sliding Window)'
    url: https://book.systemsapproach.org/direct/reliable.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: bonaventure-arq
    publisher: Olivier Bonaventure, Université catholique de Louvain
    title: 'Computer Networking: Principles, Protocols and Practice: Connecting two hosts'
    url: https://beta.computer-networking.info/syllabus/default/principles/reliability.html
    accessed: "2026-12-24"
    license: CC BY-SA 3.0
    section: Reliable data transfer on top of an imperfect link; Go-back-n and selective repeat
  - id: umich-arq
    publisher: University of Michigan, EECS 489
    title: 'Computer Networks, Lecture 26: Flow Control and ARQ'
    url: https://web.eecs.umich.edu/~sugih/courses/eecs489/lectures/26-FlowControl+ARQ.pdf
    accessed: "2026-12-25"
    license: All rights reserved
  - id: mit-arq
    publisher: MIT OpenCourseWare
    title: "6.263J Data Communication Networks, Lectures 3 and 4: The Data Link Layer: ARQ Protocols"
    url: https://ocw.mit.edu/courses/6-263j-data-communication-networks-fall-2002/87b3195aca18f2e29b0bb819566f9558_Lectures3_4.pdf
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: mit-reliable-transport
    publisher: MIT OpenCourseWare
    title: "6.02 Introduction to EECS II, Chapter 19: Reliable Data Transport Protocols"
    url: https://ocw.mit.edu/courses/6-02-introduction-to-eecs-ii-digital-communication-systems-fall-2012/2d3a62fd8f18f6bf69c70bc73f7d6ca9_MIT6_02F12_chap19.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: peterson-davie-tcp
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 5.2 Reliable Byte Stream (TCP)'
    url: https://book.systemsapproach.org/e2e/tcp.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "5.2.2 Segment Format; 5.2.4 Sliding Window Revisited; 5.2.6 Adaptive Retransmission; 5.2.8 TCP Extensions"
  - id: rfc-9000
    publisher: IETF
    title: 'RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport'
    url: https://www.rfc-editor.org/rfc/rfc9000.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1. Overview"
  - id: rfc-9002
    publisher: IETF
    title: 'RFC 9002: QUIC Loss Detection and Congestion Control'
    url: https://www.rfc-editor.org/rfc/rfc9002.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "4.5. More ACK Ranges; 6.2. Probe Timeout; 7. Congestion Control"
---

# Reliable delivery and sliding windows

## In plain words

**Reliable data transfer** turns an unreliable channel that corrupts, reorders, or drops packets into an ordered lossless stream using checksums, sequence numbers, acknowledgments, and retransmission timers. [src:bonaventure-arq] [src:mit-reliable-transport] Because **Stop-and-Wait** leaves high-speed links mostly idle, **sliding-window** protocols (**Go-Back-N** and **Selective Repeat**) pipeline multiple unacknowledged packets in flight to fill the bandwidth-delay product. [src:peterson-davie-sw] [src:bonaventure-arq]

In **Stop-and-Wait**, a sender transmits one packet of transmission time `L/R` and waits an entire `RTT` for `ACK` before sending the next, yielding utilization `U = (L/R) / (RTT + L/R)` when nothing is lost and the ACK takes no time to send. On a 1 Gbps link with 30 ms RTT and 1000-byte packets (`L/R = 0.008 ms`), Stop-and-Wait uses barely `0.027%` of the wire. Raising the window to `W` packets in flight boosts utilization by a factor of `W` until the pipe fills. [src:umich-arq] [src:mit-arq]

**Go-Back-N (GBN)** keeps receiver logic minimal: the receiver accepts only the next in-order sequence number, discards out-of-order arrivals, and sends **cumulative ACKs** (`ACK n` means every packet through `n` arrived). If packet `k` times out, the sender retransmits `k` and every packet it has sent after `k`. [src:bonaventure-arq] [src:umich-arq] **Selective Repeat (SR)** adds receiver buffering of out-of-order data packets and individual per-packet ACKs/timers, so the sender retransmits only the packets whose own ACK does not arrive in time, but with equal sender and receiver windows it requires `W <= 2^(k-1)` (half the `2^k` sequence space) so old duplicates cannot masquerade as new packets, as long as none is delayed until its number is in use again. [src:umich-arq] [src:bonaventure-arq] [src:peterson-davie-sw]

## Picture

```quarry-visual
caption: Selective Repeat buffers out-of-order pkt 3 and retransmits only lost pkt 2 after timeout. [src:bonaventure-arq]
alt: 'Sequence diagram between Sender and Receiver: Sender sends pkt 1 and Receiver delivers pkt 1 upon arrival with ACK 1; Sender sends pkt 2 (lost) and pkt 3, and Receiver buffers pkt 3 with ACK 3; pkt 2 times out at Sender and Sender resends pkt 2 only; Receiver sends ACK 2 and delivers pkts 2 and 3 in order.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant S as Sender
        participant R as Receiver
        S->>R: pkt 1
        R-->>S: ACK 1
        S-xR: pkt 2 (lost)
        S->>R: pkt 3
        R-->>S: ACK 3 (buffered)
        Note over S: pkt 2 timeout
        S->>R: resend pkt 2
        R-->>S: ACK 2 (deliver 2-3)
    title: Selective Repeat recovery
  alt: 'Sequence diagram between Sender and Receiver: Sender sends pkt 1 and Receiver delivers pkt 1 upon arrival with ACK 1; Sender sends pkt 2 (lost) and pkt 3, and Receiver buffers pkt 3 with ACK 3; pkt 2 times out at Sender and Sender resends pkt 2 only; Receiver sends ACK 2 and delivers pkts 2 and 3 in order.'
```

![Sequence diagram between Sender and Receiver: Sender sends pkt 1 and Receiver delivers pkt 1 upon arrival with ACK 1; Sender sends pkt 2 (lost) and pkt 3, and Receiver buffers pkt 3 with ACK 3; pkt 2 times out at Sender and Sender resends pkt 2 only; Receiver sends ACK 2 and delivers pkts 2 and 3 in order.](./assets/diagrams/reliable-delivery-and-sliding-windows-picture-1.svg)

## Why it works

Real transport protocols combine these building blocks. TCP has checksums to catch corruption, timeouts to recover lost segments, and a sliding window to keep high-BDP pipes full, and its SACK option reports segments that arrive out of order. [src:peterson-davie-tcp] QUIC acknowledges ranges of packets, sends a probe when a timeout passes, bounds the bytes in flight by a window, and authenticates its data packets, so one that fails the check is discarded. [src:rfc-9000] [src:rfc-9002] Knowing the difference between cumulative ACKs and receiver buffering with individual ACKs explains why out-of-order arrival triggers different retransmissions in GBN versus SR. [src:umich-arq]

## The rule

Pipeline packets with a sliding window that covers `RTT + L/R` to overcome Stop-and-Wait's `(L/R) / (RTT + L/R)` bottleneck [src:umich-arq] [src:peterson-davie-sw]; Go-Back-N uses cumulative ACKs (`W <= 2^k - 1`), whereas Selective Repeat buffers out-of-order data packets and acknowledges packets individually (`W <= 2^(k-1)` with equal windows at both ends). [src:bonaventure-arq] [src:umich-arq]

## How to do it

1. Calculate Stop-and-Wait utilization `U = (L/R) / (RTT + L/R)` and minimum window `W = ceil((RTT + L/R) / (L/R))` needed for 100% link utilization, counting no losses and no time to send ACKs. [src:umich-arq] [src:mit-arq]
2. Check the window against the sequence-number space: a 4-bit field has 16 numbers, so the window may be at most `2^4 - 1 = 15` for Go-Back-N and `2^3 = 8` for Selective Repeat with equal windows at both ends. [src:bonaventure-arq]
3. Trace Go-Back-N with two columns: the receiver's last in-order packet, which each arrival moves on by one or acknowledges again, and the sender's oldest unacknowledged packet, from which a timeout resends each packet sent so far. [src:bonaventure-arq]
4. Trace Selective Repeat with a column for the buffer: each arrival gets an ACK of its own, and the packet that fills the gap delivers the whole run waiting behind it. [src:umich-arq] [src:bonaventure-arq]

## Worked example

```quarry-example
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/utilization-and-window-size
  title: Compute Stop-and-Wait utilization vs sliding-window size
  code: |-
    python3 - <<'EOF'
    import math

    r_bps = 10_000_000
    l_bits = 1250 * 8
    rtt_ms = 19
    t_trans_ms = (l_bits / r_bps) * 1000
    cycle_ms = t_trans_ms + rtt_ms
    u_sw_pct = (t_trans_ms / cycle_ms) * 100
    window = math.ceil(cycle_ms / t_trans_ms)
    k_bits = math.ceil(math.log2(2 * window))

    print(f"Stop-and-Wait utilization: {u_sw_pct:.0f}%")
    print(f"Window for 100% utilization: {window} packets")
    print(f"Selective Repeat sequence bits needed: {k_bits} bits ({2**k_bits} numbers >= 2 * {window})")
    EOF
  stdin: ""
  output: |
    Stop-and-Wait utilization: 5%
    Window for 100% utilization: 20 packets
    Selective Repeat sequence bits needed: 6 bits (64 numbers >= 2 * 20)
  text: Stop-and-Wait wastes 95% of the 10 Mbps link waiting for each ACK. Opening a 20-packet sliding window fills the pipe to 100% as long as nothing is lost and ACKs take no time to send, and Selective Repeat requires at least `2 * W = 40` sequence numbers (`k = 6` bits) to avoid wraparound ambiguity. [src:mit-arq]
```

## Trace

```quarry-trace
caption: Trace receiver state in Go-Back-N vs Selective Repeat (W = 4) when packet 1 is lost
columns:
- Event
- Go-Back-N receiver
- Selective Repeat receiver
rows:
- cells:
  - pkt 0 arrives
  - Delivers 0; sends `ACK 0`
  - Delivers 0; sends `ACK 0`
  text: Both protocols advance their receive base to expect packet 1. [src:umich-arq]
- cells:
  - pkt 1 lost; pkt 2 arrives
  - Discards pkt 2; resends `ACK 0`
  - Buffers pkt 2; sends `ACK 2`
  text: GBN throws out-of-order arrivals away; SR stores pkt 2 in its receive buffer. [src:bonaventure-arq]
- cells:
  - pkt 3 arrives
  - Discards pkt 3; resends `ACK 0`
  - Buffers pkt 3; sends `ACK 3`
  text: SR now holds pkt 2 and pkt 3 buffered while waiting solely for pkt 1. [src:mit-arq]
- cells:
  - pkt 1 times out; GBN resends 1, 2, 3 while SR resends only 1
  - Accepts and delivers retransmitted pkts 1, 2, and 3 in order; sends cumulative ACKs through `ACK 3`
  - Accepts pkt 1, sends `ACK 1`, and delivers pkts 1, 2, and 3 in order
  text: GBN processes all three retransmitted packets sequentially, whereas SR combines retransmitted pkt 1 with buffered pkts 2 and 3 to deliver 1 through 3 in order. [src:bonaventure-arq]
```

## The trap

Never let equal sender and receiver windows in Selective Repeat exceed half the sequence-number space (`W > 2^(k-1)`): with 2-bit sequence numbers (0, 1, 2, 3) and `W = 3`, if all three ACKs (`0, 1, 2`) are lost, the receiver advances its window to `[3, 0, 1]`, so a retransmitted old `pkt 0` falls inside the receiver's new window and is silently accepted as brand-new data. [src:bonaventure-arq] [src:peterson-davie-sw]

## Quick checks

```quarry-quick
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/sr-window-bound
  q: A Selective Repeat protocol uses 3-bit sequence numbers (values 0 through 7). What is the largest equal sender and receiver window size `W` that avoids mistaking an old packet for a new one, when no packet is delayed until its number is in use again?
  a: "4 packets (`2^(3-1) = 4`)."
  why: Selective Repeat requires `W_send + W_recv <= 2^k`, so equal windows must satisfy `W <= 2^(k-1) = 4` so old retransmissions cannot wrap into the new receive window.
  cite: peterson-davie-sw
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/gbn-cumulative-ack
  q: In Go-Back-N, where `ACK n` means that every packet through `n` arrived, packets 0, 1, 2, and 3 are sent, packet 1 is lost, and packets 0, 2, and 3 arrive intact. What ACK number does the receiver send after receiving packet 3?
  a: '`ACK 0` (the highest contiguous in-order packet received).'
  why: Go-Back-N uses cumulative ACKs and discards out-of-order packets 2 and 3, so it keeps acknowledging packet 0 until packet 1 arrives.
  cite: bonaventure-arq
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/stop-and-wait-formula
  q: A link has transmission delay `L/R = 2 ms` and `RTT = 48 ms`. What is the utilization of Stop-and-Wait?
  a: "4% (`2 / (48 + 2) = 2 / 50 = 0.04`)."
  why: Stop-and-Wait spends 2 ms transmitting out of every 50 ms cycle, leaving the link idle 96% of the time.
  cite: umich-arq
```
