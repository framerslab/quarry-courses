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
  - id: kurose-ross-ch3
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Principles of Reliable Data Transfer'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
  - id: dordal-sw
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: Sliding Windows'
    url: https://intronetworks.cs.luc.edu/
    accessed: "2026-12-09"
    license: CC BY-NC-ND 3.0
---

# Reliable delivery and sliding windows

## In plain words

**Reliable data transfer** turns an unreliable channel that corrupts, reorders, or drops packets into an ordered lossless stream using checksums, sequence numbers, acknowledgments, and retransmission timers. Because **Stop-and-Wait** leaves high-speed links mostly idle, **sliding-window** protocols (**Go-Back-N** and **Selective Repeat**) pipeline multiple unacknowledged packets in flight to fill the bandwidth-delay product. [src:peterson-davie-sw] [src:kurose-ross-ch3]

In **Stop-and-Wait**, a sender transmits one packet of transmission time `L/R` and waits an entire `RTT` for `ACK` before sending the next, yielding utilization `U = (L/R) / (RTT + L/R)`. On a 1 Gbps link with 30 ms RTT and 1000-byte packets (`L/R = 0.008 ms`), Stop-and-Wait uses barely `0.027%` of the wire. Raising the window to `W` packets in flight boosts utilization by a factor of `W` until the pipe fills. [src:kurose-ross-ch3]

**Go-Back-N (GBN)** keeps receiver logic minimal: the receiver accepts only the next in-order sequence number, discards out-of-order arrivals, and sends **cumulative ACKs** (`ACK n` means every packet through `n` arrived). If packet `k` times out, the sender retransmits `k` and every subsequent packet in the window. **Selective Repeat (SR)** adds receiver buffering of out-of-order data packets and individual per-packet ACKs/timers so only the single lost packet is retransmitted, but requires window size `W <= 2^(k-1)` (half the `2^k` sequence space) so old duplicates cannot masquerade as new packets. [src:peterson-davie-sw] [src:dordal-sw]

## Picture

```quarry-visual
caption: Selective Repeat buffers out-of-order pkt 3 and retransmits only lost pkt 2 after timeout. [src:peterson-davie-sw]
alt: 'Sequence diagram between Sender and Receiver: Sender sends pkt 1 and Receiver delivers pkt 1 upon arrival with ACK 1; Sender sends pkt 2 (lost) and pkt 3, and Receiver buffers pkt 3 with ACK 3; pkt 2 times out at Sender and Sender resends pkt 2 only; Receiver sends ACK 2 and delivers pkts 2 and 3 in order. [src:peterson-davie-sw]'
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
  alt: 'Sequence diagram between Sender and Receiver: Sender sends pkt 1 and Receiver delivers pkt 1 upon arrival with ACK 1; Sender sends pkt 2 (lost) and pkt 3, and Receiver buffers pkt 3 with ACK 3; pkt 2 times out at Sender and Sender resends pkt 2 only; Receiver sends ACK 2 and delivers pkts 2 and 3 in order. [src:peterson-davie-sw]'
```

![Sequence diagram between Sender and Receiver: Sender sends pkt 1 and Receiver delivers pkt 1 upon arrival with ACK 1; Sender sends pkt 2 (lost) and pkt 3, and Receiver buffers pkt 3 with ACK 3; pkt 2 times out at Sender and Sender resends pkt 2 only; Receiver sends ACK 2 and delivers pkts 2 and 3 in order.](./assets/diagrams/reliable-delivery-and-sliding-windows-picture-1.svg)

## Why it works

Real transport protocols such as TCP with SACK and QUIC combine these exact building blocks: checksums catch corruption, timeouts recover lost packets, and sliding windows keep high-BDP pipes full. [src:peterson-davie-sw] Knowing the difference between cumulative ACKs and receiver buffering with individual ACKs explains why out-of-order arrival triggers different retransmissions in GBN versus SR. [src:dordal-sw]

## The rule

Pipeline packets with a sliding window sized to the BDP to overcome Stop-and-Wait's `(L/R) / (RTT + L/R)` bottleneck; Go-Back-N uses cumulative ACKs (`W <= 2^k - 1`), whereas Selective Repeat buffers out-of-order data packets and acknowledges packets individually (`W <= 2^(k-1)`). [src:peterson-davie-sw] [src:kurose-ross-ch3]

## How to do it

1. Calculate Stop-and-Wait utilization `U = (L/R) / (RTT + L/R)` and minimum window `W = ceil((RTT + L/R) / (L/R))` needed for 100% link utilization. [src:kurose-ross-ch3]
2. Verify the sequence-number wraparound bound for a `k`-bit sequence field: `W <= 2^k - 1` for Go-Back-N and `W <= 2^(k-1)` for Selective Repeat. [src:peterson-davie-sw]
3. Trace Go-Back-N by discarding any out-of-order packet at the receiver, re-sending the last cumulative ACK, and retransmitting the entire unacked window on timeout. [src:kurose-ross-ch3]
4. Trace Selective Repeat by buffering out-of-order data packets within the receive window, acknowledging each arrived packet individually, and delivering contiguous buffered runs once the missing packet arrives. [src:peterson-davie-sw]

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
  text: Stop-and-Wait wastes 95% of the 10 Mbps link waiting for each ACK. Opening a 20-packet sliding window fills the pipe to 100%, and Selective Repeat requires at least `2 * W = 40` sequence numbers (`k = 6` bits) to avoid wraparound ambiguity. [src:peterson-davie-sw] [src:kurose-ross-ch3]
```

## Trace

```quarry-trace
caption: Trace receiver state in Go-Back-N vs Selective Repeat (W = 4) when packet 1 is lost [src:kurose-ross-ch3]
columns:
- Event
- Go-Back-N receiver
- Selective Repeat receiver
rows:
- cells:
  - pkt 0 arrives
  - Delivers 0; sends `ACK 0`
  - Delivers 0; sends `ACK 0`
  text: Both protocols advance their receive base to expect packet 1. [src:kurose-ross-ch3]
- cells:
  - pkt 1 lost; pkt 2 arrives
  - Discards pkt 2; resends `ACK 0`
  - Buffers pkt 2; sends `ACK 2`
  text: GBN throws out-of-order arrivals away; SR stores pkt 2 in its receive buffer. [src:peterson-davie-sw]
- cells:
  - pkt 3 arrives
  - Discards pkt 3; resends `ACK 0`
  - Buffers pkt 3; sends `ACK 3`
  text: SR now holds pkt 2 and pkt 3 buffered while waiting solely for pkt 1. [src:peterson-davie-sw]
- cells:
  - pkt 1 times out; GBN resends 1, 2, 3 while SR resends only 1
  - Accepts and delivers retransmitted pkts 1, 2, and 3 in order; sends cumulative ACKs through `ACK 3`
  - Accepts pkt 1, sends `ACK 1`, and delivers pkts 1, 2, and 3 in order
  text: GBN processes all three retransmitted packets sequentially, whereas SR combines retransmitted pkt 1 with buffered pkts 2 and 3 to deliver 1 through 3 in order. [src:kurose-ross-ch3]
```

## The trap

Never pick a Selective Repeat window larger than half the sequence-number space (`W > 2^(k-1)`): with 2-bit sequence numbers (0, 1, 2, 3) and `W = 3`, if all three ACKs (`0, 1, 2`) are lost, the receiver advances its window to `[3, 0, 1]`, so a retransmitted old `pkt 0` falls inside the receiver's new window and is silently accepted as brand-new data. [src:kurose-ross-ch3] [src:dordal-sw]

## Quick checks

```quarry-quick
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/sr-window-bound
  q: A Selective Repeat protocol uses 3-bit sequence numbers (values 0 through 7). What is the largest equal sender and receiver window size `W` that avoids mistaking an old packet for a new one?
  a: "4 packets (`2^(3-1) = 4`)."
  why: Selective Repeat requires `W_send + W_recv <= 2^k`, so equal windows must satisfy `W <= 2^(k-1) = 4` so old retransmissions cannot wrap into the new receive window.
  cite: peterson-davie-sw
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/gbn-cumulative-ack
  q: In Go-Back-N, packets 0, 1, 2, and 3 are sent, packet 1 is lost, and packets 0, 2, and 3 arrive intact. What ACK number does the receiver send after receiving packet 3?
  a: '`ACK 0` (the highest contiguous in-order packet received).'
  why: Go-Back-N uses cumulative ACKs and discards out-of-order packets 2 and 3, so it keeps acknowledging packet 0 until packet 1 arrives.
  cite: kurose-ross-ch3
- id: computer-networking/transport-layer-udp-and-tcp/reliable-delivery-and-sliding-windows/stop-and-wait-formula
  q: A link has transmission delay `L/R = 2 ms` and `RTT = 48 ms`. What is the utilization of Stop-and-Wait?
  a: "4% (`2 / (48 + 2) = 2 / 50 = 0.04`)."
  why: Stop-and-Wait spends 2 ms transmitting out of every 50 ms cycle, leaving the link idle 96% of the time.
  cite: kurose-ross-ch3
```
