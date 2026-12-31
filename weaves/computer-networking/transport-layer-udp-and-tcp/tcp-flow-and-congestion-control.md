---
id: b92b5f40-9600-5a02-8a29-52f335e33974
slug: tcp-flow-and-congestion-control
title: TCP flow and congestion control
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-5681
    publisher: IETF
    title: 'RFC 5681: TCP Congestion Control'
    url: https://www.rfc-editor.org/rfc/rfc5681.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-9293
    publisher: IETF
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-9438
    publisher: IETF
    title: 'RFC 9438: CUBIC for Fast and Long-Distance Networks'
    url: https://www.rfc-editor.org/rfc/rfc9438.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-cc
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 6.3 TCP Congestion Control'
    url: https://book.systemsapproach.org/congestion/tcpcc.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: peterson-davie-tcp
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 5.2 Reliable Byte Stream (TCP)'
    url: https://book.systemsapproach.org/e2e/tcp.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "5.2.4 Sliding Window Revisited"
  - id: dordal-reno
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 19 TCP Reno and Congestion Management'
    url: https://intronetworks.cs.luc.edu/current2/html/reno.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
  - id: dordal-dynamics
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 20 Dynamics of TCP'
    url: https://intronetworks.cs.luc.edu/current2/html/dynamicsA.html
    accessed: "2026-12-25"
    license: CC BY-NC-ND 3.0
    section: "20.3 TCP Reno Fairness with Synchronized Losses"
  - id: rfc-2914
    publisher: IETF
    title: 'RFC 2914: Congestion Control Principles'
    url: https://www.rfc-editor.org/rfc/rfc2914.html
    accessed: "2026-12-25"
    license: IETF Trust Legal Provisions
    section: "3.1. Preventing congestion collapse; 5. A description of congestion collapse"
  - id: rfc-6298
    publisher: IETF
    title: 'RFC 6298: Computing TCP''s Retransmission Timer'
    url: https://www.rfc-editor.org/rfc/rfc6298.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2. The Basic Algorithm"
  - id: rfc-8985
    publisher: IETF
    title: 'RFC 8985: The RACK-TLP Loss Detection Algorithm for TCP'
    url: https://www.rfc-editor.org/rfc/rfc8985.html
    accessed: "2026-12-25"
    license: IETF Trust Legal Provisions
    section: "1.1. Background; 1.2. Motivation"
  - id: bbr-draft
    publisher: IETF
    title: BBR Congestion Control (Internet-Draft draft-ietf-ccwg-bbr-07)
    url: https://www.ietf.org/archive/id/draft-ietf-ccwg-bbr-07.html
    accessed: "2026-12-25"
    license: IETF Trust Legal Provisions
    section: "1. Introduction; 3.1. High-Level Design Goals"
---

# TCP flow and congestion control

## In plain words

TCP limits unacknowledged data in two ways at once. **Flow control** keeps the sender within the window that the receiver advertises (`rwnd`), and **congestion control** keeps it within the sender's own **congestion window (`cwnd`)**, which reacts to overload in the network. New data may go out only as long as the bytes in flight do not exceed `min(cwnd, rwnd)`. [src:rfc-5681] [src:rfc-9293] [src:peterson-davie-tcp] Classic TCP Reno moves `cwnd` with **Slow Start** and **AIMD** congestion avoidance. [src:peterson-davie-cc]

A new connection does not know what the path can carry, so it probes with **Slow Start**: each ACK of new data raises `cwnd` by up to 1 MSS, which about doubles it every RTT when each segment gets its own ACK (1, 2, 4, 8, ... MSS; many stacks now start with a larger window, up to about 10 MSS). [src:rfc-5681] [src:peterson-davie-cc] [src:dordal-reno] Once `cwnd` passes the slow-start threshold (`ssthresh`), Reno switches to **Congestion Avoidance (AIMD)** and adds at most about **+1 MSS per RTT** to probe gently for spare bandwidth. [src:rfc-5681] [src:peterson-davie-cc]

Reno reacts to two signs of loss and sizes its cut from `FlightSize`, the unacknowledged bytes in flight. **3 duplicate ACKs** show that later segments still arrive, so Reno resends the missing segment at once (**Fast Retransmit**) and enters **Fast Recovery**: it sets `ssthresh = max(FlightSize / 2, 2 MSS)` and `cwnd = ssthresh + 3 MSS`, and it lowers `cwnd` to `ssthresh` when recovery completes. Repeated over time, this draws the **TCP sawtooth**. [src:rfc-5681] [src:dordal-reno] At a **retransmission timeout (RTO)** a timer has run out before the ACK came. Reno sets `ssthresh` the same way, resets `cwnd = 1 MSS`, and starts again in Slow Start; if the same segment times out once more, `ssthresh` stays as it is. [src:rfc-5681] **CUBIC**, the default in Linux, grows `cwnd` along a cubic curve in the time since the last cut. Like Reno, it raises `cwnd` until a sign of congestion comes, often a packet dropped from a full router buffer, so it can build long queues and raise latency (**bufferbloat**). [src:rfc-9438] [src:bbr-draft] **BBR** instead estimates bottleneck bandwidth and minimum RTT, and paces its packets to run near the path's bandwidth-delay product with a minimal standing queue. [src:bbr-draft]

## Picture

```quarry-visual
caption: 'Illustrative Reno trajectory across RTT rounds 1 to 14: Slow Start doubles cwnd from 1 to ssthresh (8 MSS) at round 4, AIMD grows +1 MSS/RTT to 12 MSS at round 8, and after 3 duplicate ACKs with 12 MSS in flight Reno deflates cwnd to ssthresh (6 MSS) at round 9 upon leaving Fast Recovery before climbing linearly to 11 MSS by round 14. [src:rfc-5681] [src:peterson-davie-cc]'
alt: 'Line chart of TCP congestion window (cwnd in MSS) across RTT rounds 1 to 14: exponential Slow Start from 1 to 8 at round 4, linear AIMD from 8 to 12 at round 8, post-recovery drop to ssthresh of 6 at round 9 after 3 duplicate ACKs with 12 MSS in flight, then linear AIMD climbing from 6 to 11 by round 14.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: TCP cwnd sawtooth (MSS vs RTT)
      data:
        values:
        - rtt: 1
          cwnd: 1
        - rtt: 2
          cwnd: 2
        - rtt: 3
          cwnd: 4
        - rtt: 4
          cwnd: 8
        - rtt: 5
          cwnd: 9
        - rtt: 6
          cwnd: 10
        - rtt: 7
          cwnd: 11
        - rtt: 8
          cwnd: 12
        - rtt: 9
          cwnd: 6
        - rtt: 10
          cwnd: 7
        - rtt: 11
          cwnd: 8
        - rtt: 12
          cwnd: 9
        - rtt: 13
          cwnd: 10
        - rtt: 14
          cwnd: 11
      mark: line
      encoding:
        x:
          field: rtt
          type: quantitative
          title: Round (RTT)
        "y":
          field: cwnd
          type: quantitative
          title: cwnd (MSS)
  alt: 'Line chart of TCP congestion window (cwnd in MSS) across RTT rounds 1 to 14: exponential Slow Start from 1 to 8 at round 4, linear AIMD from 8 to 12 at round 8, post-recovery drop to ssthresh of 6 at round 9 after 3 duplicate ACKs with 12 MSS in flight, then linear AIMD climbing from 6 to 11 by round 14.'
```

![Line chart of TCP congestion window (cwnd in MSS) across RTT rounds 1 to 14: exponential Slow Start from 1 to 8 at round 4, linear AIMD from 8 to 12 at round 8, post-recovery drop to ssthresh of 6 at round 9 after 3 duplicate ACKs with 12 MSS in flight, then linear AIMD climbing from 6 to 11 by round 14.](./assets/diagrams/tcp-flow-and-congestion-control-picture-1.svg)

## Why it works

Without congestion control, senders that keep retransmitting into an overloaded network can cause congestion collapse, where throughput falls to a small fraction of normal. [src:rfc-2914] AIMD also tends to even out the shares of similar flows that meet at one bottleneck link. [src:dordal-dynamics]

## The rule

Send new data only within `min(cwnd, rwnd)`. [src:rfc-5681] [src:rfc-9293] In Reno, Slow Start roughly doubles `cwnd` per RTT up to `ssthresh`, and congestion avoidance then adds at most about 1 MSS per RTT. [src:rfc-5681] [src:peterson-davie-cc] After 3 duplicate ACKs, set `ssthresh = max(FlightSize / 2, 2 MSS)` and leave recovery at `cwnd = ssthresh`; after a timeout, restart from `cwnd = 1 MSS`. [src:rfc-5681]

## How to do it

1. Work out how much new data may go: `max(0, min(cwnd, rwnd) - in_flight)`. With `cwnd = 20 KB`, `rwnd = 16 KB`, and 12 KB in flight, the sender may add 4 KB. [src:rfc-5681] [src:rfc-9293]
2. In Slow Start (`cwnd < ssthresh`), count the ACKs of new data: from `cwnd = 2 MSS`, two of them raise it to `4 MSS`, so one ACK per segment doubles it each RTT, while delayed ACKs slow the growth. [src:rfc-5681] [src:peterson-davie-cc]
3. In Reno's Congestion Avoidance (`cwnd > ssthresh`, and by choice when they are equal), add `MSS * MSS / cwnd` per ACK of new data. With a full window and one ACK per segment this comes to about `+1 MSS` per RTT; a receiver that delays its ACKs makes it less. [src:rfc-5681]
4. On a loss, start from the data in flight. With `FlightSize = 16 MSS`, 3 duplicate ACKs make Reno set `ssthresh = 8 MSS`, resend the missing segment, enter Fast Recovery at `cwnd = 11 MSS`, and leave it at `8 MSS`. A first timeout also gives `ssthresh = 8 MSS`, but `cwnd = 1 MSS`. [src:rfc-5681]

## Worked example

```quarry-example
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/trace-reno-cwnd-rounds
  title: Compute TCP Reno cwnd and ssthresh across loss events
  code: |-
    python3 - <<'EOF'
    mss = 1460
    # Event A: 3 duplicate ACKs with FlightSize = 12 MSS
    flight_a = 12 * mss
    ssthresh_a = max(flight_a // 2, 2 * mss)
    cwnd_entry = ssthresh_a + 3 * mss
    cwnd_exit = ssthresh_a
    print(f"3 dup ACKs (FlightSize=12 MSS): ssthresh={ssthresh_a // mss} MSS, entry cwnd={cwnd_entry // mss} MSS, exit cwnd={cwnd_exit // mss} MSS")

    # Event B: RTO timeout with FlightSize = 9 MSS (computed in bytes per RFC 5681)
    flight_b = 9 * mss
    ssthresh_b = max(flight_b // 2, 2 * mss)
    cwnd_rto = 1 * mss
    print(f"RTO timeout (FlightSize=9 MSS): ssthresh={ssthresh_b} bytes ({ssthresh_b / mss:.1f} MSS), cwnd={cwnd_rto // mss} MSS")
    EOF
  stdin: ""
  output: "3 dup ACKs (FlightSize=12 MSS): ssthresh=6 MSS, entry cwnd=9 MSS, exit cwnd=6 MSS\nRTO timeout (FlightSize=9 MSS): ssthresh=6570 bytes (4.5 MSS), cwnd=1 MSS\n"
  text: After 3 duplicate ACKs with `FlightSize = 12 MSS`, Reno sets `ssthresh = 6 MSS`, enters Fast Recovery at `9 MSS`, and leaves it at `6 MSS`. After a first timeout with `9 MSS` in flight (`13140` bytes), `ssthresh` is half of that, `6570` bytes. It is counted in bytes, so it need not be a whole number of segments. `cwnd` drops to `1 MSS`. [src:rfc-5681]
```

## Trace

```quarry-trace
caption: Compare how TCP reacts to four distinct network signals
columns:
- Signal
- Cause
- TCP Reno response
rows:
- cells:
  - '`rwnd = 0`'
  - Receiver application reads slowly
  - Sender pauses data and sends periodic zero-window probes
  text: Flow control limits the sender to the receiver's socket buffer independently of network routers. [src:rfc-9293] [src:peterson-davie-tcp]
- cells:
  - Clean ACKs (`cwnd < ssthresh`)
  - Startup probing
  - Slow Start raises `cwnd` with each ACK of new data (roughly doubling per RTT with one ACK per segment)
  text: The path's capacity is unknown at the start, so the sender keeps asking for more until `cwnd` reaches `ssthresh` or a loss shows. [src:rfc-5681] [src:peterson-davie-cc]
- cells:
  - "3 duplicate ACKs"
  - A segment is missing while later ones arrive, because it was lost or came out of order
  - Resends the segment, sets `ssthresh = max(FlightSize / 2, 2 MSS)`, enters Fast Recovery at `cwnd = ssthresh + 3 MSS`, and leaves it at `cwnd = ssthresh`
  text: Reno repairs one loss this way without waiting for the slower RTO timer. [src:rfc-5681]
- cells:
  - RTO timeout
  - Several segments lost, a stalled path, or one lost segment with too few duplicate ACKs
  - Resets `cwnd = 1 MSS` and starts again in Slow Start; a first timeout also sets `ssthresh = max(FlightSize / 2, 2 MSS)`
  text: The timer ran out before the segment was acknowledged, so TCP can no longer count on a steady return of ACKs to pace its sending, and it restarts cautiously from `1 MSS`. [src:rfc-8985] [src:peterson-davie-cc]
```

## The trap

Do not confuse **flow control** (`rwnd`) with **congestion control** (`cwnd`): `rwnd` tracks a single slow receiving host's memory buffer and is carried in the TCP header, whereas `cwnd` tracks shared path congestion and exists only as a local sender variable never sent on the wire. [src:rfc-9293] [src:rfc-5681] [src:peterson-davie-cc] Also note that the `RTO` is no fixed constant: RFC 6298 computes `SRTT + max(G, 4 x RTTVAR)`, where `SRTT` is the smoothed RTT, `RTTVAR` a smoothed measure of how far RTT samples stray from it, and `G` the clock granularity, and advises a minimum of 1 second. [src:rfc-6298]

## Quick checks

```quarry-quick
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/effective-window-min
  q: A TCP sender has `cwnd = 24 KB` and the receiver advertises `rwnd = 16 KB`. What is the effective send window governing the sender's allowance for sending new data?
  a: "16 KB (`min(24 KB, 16 KB)`)."
  why: The sender obeys both the congestion window (`cwnd`) and the receiver buffer limit (`rwnd`) when allowing new sends, so the smaller bound wins.
  cite: rfc-5681
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/dup-ack-vs-timeout
  q: In classic TCP Reno with `FlightSize = 20 MSS` in flight, what are the new `ssthresh` and `cwnd` after (a) 3 duplicate ACKs (on entry to Fast Recovery and upon recovery completion) versus (b) a first retransmission timeout for that segment?
  a: (a) `ssthresh = 10 MSS`, `cwnd = 13 MSS` on Fast Recovery entry (deflating to `10 MSS` when recovery ends); (b) `ssthresh = 10 MSS`, `cwnd = 1 MSS`.
  why: Duplicate ACKs show that later segments still reach the receiver, so Reno resends the missing one and goes on from half the flight size. A timeout gives no such sign, so Reno starts again from `1 MSS` in Slow Start.
  cite: rfc-5681
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/cubic-and-bbr-motivation
  q: Why does BBR estimate bottleneck bandwidth and minimum RTT as it sends, instead of waiting for a sign of congestion such as a dropped packet, as classic Reno and CUBIC do?
  a: By the time such a sign arrives, a router queue has often grown long, which raises latency (bufferbloat), whereas BBR paces traffic to target operating near the path's bandwidth-delay product with a minimal standing queue.
  why: A long queue makes each packet behind it wait, also those of other connections, while a path kept full without a queue delivers as much data.
  cite: bbr-draft
```
