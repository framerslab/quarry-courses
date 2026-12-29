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
    title: 'Computer Networks: A Systems Approach: Chapter 6: Congestion Control'
    url: https://book.systemsapproach.org/congestion.html
    accessed: "2026-12-09"
    license: CC BY 4.0
---

# TCP flow and congestion control

## In plain words

TCP enforces two distinct rate limits at once: **flow control** caps new data transmissions against the receiver's advertised buffer space (`rwnd`), while **congestion control** caps them against the sender's **congestion window (`cwnd`)** to react to shared-router overload. The sender's allowance for sending new data is bounded by `min(cwnd, rwnd)` (bytes already in flight can temporarily exceed that limit if either window shrinks), governed by **Slow Start** and **AIMD** congestion avoidance. [src:rfc-5681] [src:peterson-davie-cc]

At connection startup, the sender probes unknown path capacity with **Slow Start**: `cwnd` increases by up to 1 MSS for each ACK acknowledging new data, growing approximately twofold per RTT under full utilization with one ACK per segment (1, 2, 4, 8, ... MSS; modern stacks start at `IW = 10` MSS). Once `cwnd` reaches the slow-start threshold (`ssthresh`), TCP switches to **Congestion Avoidance (AIMD)**, adding roughly **+1 MSS per RTT** (linear additive increase) to probe gently for spare bandwidth. [src:rfc-5681]

TCP distinguishes mild congestion from severe congestion using `FlightSize` (the unacknowledged bytes currently in flight). On a loss event, RFC 5681 specifies `max(FlightSize / 2, 2 MSS)` as an upper bound for `ssthresh` (`ssthresh <= max(FlightSize / 2, 2 MSS)`), and classic TCP Reno chooses that upper bound. Receiving **3 duplicate ACKs** indicates later segments are still arriving, so TCP Reno triggers **Fast Retransmit and Fast Recovery**: it sets `ssthresh = max(FlightSize / 2, 2 MSS)`, sets `cwnd = ssthresh + 3 MSS` upon entering Fast Recovery, retransmits the missing segment immediately, and deflates `cwnd` to `ssthresh` when recovery completes, creating the classic **TCP sawtooth**. A full **retransmission timeout (RTO)** is treated as severe congestion, though it can result from heavy burst loss, a stalled path, or even a single lost segment when too few duplicate ACKs arrive for Fast Retransmit: on the first timeout for a segment, TCP sets `ssthresh` to no more than `max(FlightSize / 2, 2 MSS)` (classic Reno chooses `max(FlightSize / 2, 2 MSS)`) and resets `cwnd = 1 MSS` back into Slow Start; if the timed-out segment has already been retransmitted by the timer, `ssthresh` stays unchanged while `cwnd` resets to `1 MSS`. Loss-based controllers such as Reno and **CUBIC** (Linux default, which grows `cwnd` via a cubic function of time since last loss) keep probing until router buffers fill and packets drop, which can build standing queues and raise latency (**bufferbloat**). **BBR** instead estimates bottleneck bandwidth and minimum RTT directly to pace transmissions and target operating near the path's bandwidth-delay product with a minimal standing queue. [src:rfc-5681] [src:peterson-davie-cc] [src:rfc-9438]

## Picture

```quarry-visual
caption: 'Illustrative Reno trajectory across RTT rounds 1 to 14: Slow Start doubles cwnd from 1 to ssthresh (8 MSS) at round 4, AIMD grows +1 MSS/RTT to 12 MSS at round 8, and after 3 duplicate ACKs with 12 MSS in flight Reno deflates cwnd to ssthresh (6 MSS) at round 9 upon leaving Fast Recovery before climbing linearly to 11 MSS by round 14. [src:rfc-5681]'
alt: 'Line chart of TCP congestion window (cwnd in MSS) across RTT rounds 1 to 14: exponential Slow Start from 1 to 8 at round 4, linear AIMD from 8 to 12 at round 8, post-recovery drop to ssthresh of 6 at round 9 after 3 duplicate ACKs with 12 MSS in flight, then linear AIMD climbing from 6 to 11 by round 14. [src:rfc-5681]'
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
  alt: 'Line chart of TCP congestion window (cwnd in MSS) across RTT rounds 1 to 14: exponential Slow Start from 1 to 8 at round 4, linear AIMD from 8 to 12 at round 8, post-recovery drop to ssthresh of 6 at round 9 after 3 duplicate ACKs with 12 MSS in flight, then linear AIMD climbing from 6 to 11 by round 14. [src:rfc-5681]'
```

![Line chart of TCP congestion window (cwnd in MSS) across RTT rounds 1 to 14: exponential Slow Start from 1 to 8 at round 4, linear AIMD from 8 to 12 at round 8, post-recovery drop to ssthresh of 6 at round 9 after 3 duplicate ACKs with 12 MSS in flight, then linear AIMD climbing from 6 to 11 by round 14.](./assets/diagrams/tcp-flow-and-congestion-control-picture-1.svg)

## Why it works

Without congestion control, competing senders retransmitting aggressively trigger congestion collapse where goodput drops near zero. [src:peterson-davie-cc] AIMD mathematically converges competing TCP flows sharing a bottleneck link toward equal bandwidth shares while keeping the link busy. [src:rfc-5681]

## The rule

Apply `min(cwnd, rwnd)` to the sender's allowance for new data (bytes already in flight can exceed that limit after either window shrinks): in Slow Start increase `cwnd` per new ACK (roughly doubling per RTT under full utilization with one ACK per segment) until `ssthresh`; in AIMD grow about `+1 MSS/RTT`; on 3 duplicate ACKs set `ssthresh` to no more than `max(FlightSize / 2, 2 MSS)` (classic Reno chooses `max(FlightSize / 2, 2 MSS)`), enter Fast Recovery at `cwnd = ssthresh + 3 MSS`, and deflate `cwnd = ssthresh` when recovery completes; on every RTO timeout reset `cwnd = 1 MSS`, and recalculate `ssthresh` to no more than `max(FlightSize / 2, 2 MSS)` only on the first timeout for that segment (leaving `ssthresh` unchanged if that segment has already been retransmitted by the timer). [src:rfc-5681]

## How to do it

1. Compare `cwnd` against `rwnd` (scaled by the TCP Window Scale option) to cap total data in flight at `min(cwnd, rwnd)`, so the amount of new data the sender can transmit is `max(0, min(cwnd, rwnd) - in_flight)` (bytes already in flight can temporarily exceed `min(cwnd, rwnd)` if either window shrinks). [src:rfc-5681]
2. In Slow Start (`cwnd < ssthresh`), add up to `+1 MSS` per ACK acknowledging new data (growing roughly twofold per RTT under full utilization with one ACK per segment). [src:rfc-5681]
3. In Congestion Avoidance (`cwnd >= ssthresh`), add roughly `+1 MSS` per full RTT (`MSS * MSS / cwnd` per ACK). [src:rfc-5681]
4. On 3 duplicate ACKs, set `ssthresh` to no more than `max(FlightSize / 2, 2 MSS)` (classic Reno chooses the upper bound), set `cwnd = ssthresh + 3 MSS` on entry to Fast Recovery, retransmit the missing segment immediately, and deflate `cwnd` to `ssthresh` when recovery completes; on every RTO timeout, reset `cwnd = 1 MSS`, and recalculate `ssthresh` to no more than `max(FlightSize / 2, 2 MSS)` only on the first timeout for that segment (leaving `ssthresh` unchanged if that segment has already been retransmitted by the timer). [src:rfc-5681]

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
  text: On 3 duplicate ACKs with `FlightSize = 12 MSS`, classic TCP Reno chooses the RFC 5681 upper bound `ssthresh = 6 MSS`, enters Fast Recovery with `cwnd = ssthresh + 3 MSS = 9 MSS`, and deflates `cwnd` to `6 MSS` when recovery completes. On a first timeout for a segment with `9 MSS` in flight (`13140` bytes), choosing the RFC 5681 upper bound gives `ssthresh = FlightSize / 2 = 6570` bytes (`4.5 MSS`) with no required rounding to whole MSS and resets `cwnd` to `1 MSS` (later timeouts for the same segment leave `ssthresh` unchanged). [src:rfc-5681]
```

## Trace

```quarry-trace
caption: Compare how TCP reacts to four distinct network signals [src:rfc-5681] [src:rfc-9438]
columns:
- Signal
- Cause
- TCP Reno response
rows:
- cells:
  - '`rwnd = 0`'
  - Receiver application reads slowly
  - Sender pauses data and sends periodic zero-window probes
  text: Flow control limits the sender to the receiver's socket buffer independently of network routers. [src:rfc-9293]
- cells:
  - Clean ACKs (`cwnd < ssthresh`)
  - Startup probing
  - Slow Start increases `cwnd` as ACKs acknowledge new data (roughly doubling per RTT with one ACK per segment)
  text: Probes available path capacity exponentially under full utilization with one ACK per segment. [src:rfc-5681]
- cells:
  - "3 duplicate ACKs"
  - Single dropped segment; later segments still arriving
  - Fast Retransmit + `ssthresh <= max(FlightSize/2, 2 MSS)` (Reno chooses the upper bound); Fast Recovery enters at `cwnd = ssthresh + 3 MSS` and sets `cwnd = ssthresh` on exit
  text: Recovers one drop without waiting for the coarse RTO timer. [src:rfc-5681]
- cells:
  - RTO timeout
  - Heavy burst loss, a stalled path, or a single lost segment with too few duplicate ACKs for Fast Retransmit
  - Every timeout resets `cwnd = 1 MSS` (re-enter Slow Start); only the first timeout for that segment sets `ssthresh <= max(FlightSize/2, 2 MSS)` (leaving `ssthresh` unchanged if already retransmitted by the timer)
  text: Resetting `cwnd` to `1 MSS` restricts further sending while outstanding data drains (a single lost segment can also trigger an RTO if too few duplicate ACKs arrive for Fast Retransmit). [src:rfc-5681] [src:peterson-davie-cc]
```

## The trap

Do not confuse **flow control** (`rwnd`) with **congestion control** (`cwnd`): `rwnd` tracks a single slow receiving host's memory buffer and is carried in the TCP header, whereas `cwnd` tracks shared path congestion and exists only as a local sender variable never sent on the wire. Also note that TCP estimates `RTO` dynamically from smoothed RTT (`SRTT`) plus four times RTT variance (`4 x RTTVAR`), not a fixed millisecond constant. [src:rfc-5681] [src:rfc-9293]

## Quick checks

```quarry-quick
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/effective-window-min
  q: A TCP sender has `cwnd = 24 KB` and the receiver advertises `rwnd = 16 KB`. What is the effective send window governing the sender's allowance for sending new data?
  a: "16 KB (`min(24 KB, 16 KB)`)."
  why: The sender obeys both the congestion window (`cwnd`) and the receiver buffer limit (`rwnd`) when allowing new sends, so the smaller bound wins.
  cite: rfc-5681
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/dup-ack-vs-timeout
  q: In classic TCP Reno (using the RFC 5681 upper bound for `ssthresh`) with `FlightSize = 20 MSS` in flight, what are the new `ssthresh` and `cwnd` after (a) 3 duplicate ACKs (on entry to Fast Recovery and upon recovery completion) versus (b) a first retransmission timeout for that segment?
  a: (a) `ssthresh = 10 MSS`, `cwnd = 13 MSS` on Fast Recovery entry (deflating to `10 MSS` when recovery ends); (b) `ssthresh = 10 MSS`, `cwnd = 1 MSS`.
  why: Using the classic Reno choice equal to the RFC 5681 upper bound `max(FlightSize / 2, 2 MSS) = 10 MSS` from the 20 MSS flight size, 3 duplicate ACKs enter Fast Recovery at `cwnd = ssthresh + 3 MSS = 13 MSS` and deflate to `10 MSS` when recovery completes, whereas a first timeout resets `cwnd` to `1 MSS` in Slow Start.
  cite: rfc-5681
- id: computer-networking/transport-layer-udp-and-tcp/tcp-flow-and-congestion-control/cubic-and-bbr-motivation
  q: Why does BBR measure bottleneck bandwidth and minimum RTT directly instead of relying strictly on packet loss like classic Reno and CUBIC?
  a: Loss-based controllers probe until router queues fill and packets drop, raising latency (bufferbloat), whereas BBR paces traffic to target operating near the path's bandwidth-delay product with a minimal standing queue.
  why: Controlling pacing rate from measured delivery rate and minimum RTT avoids driving deep router buffers full before backing off.
  cite: peterson-davie-cc
```
