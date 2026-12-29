---
id: "585c3d17-f252-5c59-9857-a82e71899546"
slug: aqm-ecn-and-bufferbloat
title: AQM, ECN, and bufferbloat
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/queuing-qos-sdn-and-data-centers/aqm-ecn-and-bufferbloat
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-3168
    publisher: IETF
    title: 'RFC 3168: The Addition of Explicit Congestion Notification (ECN) to IP'
    url: https://www.rfc-editor.org/rfc/rfc3168.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-8289
    publisher: IETF
    title: 'RFC 8289: Controlled Delay Active Queue Management (CoDel)'
    url: https://www.rfc-editor.org/rfc/rfc8289.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-aqm
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 6.4 Congestion-Avoidance Mechanisms (RED & ECN)'
    url: https://book.systemsapproach.org/congestion/avoidance.html
    accessed: "2026-12-09"
    license: CC BY 4.0
---

# AQM, ECN, and bufferbloat

## In plain words

When network devices ship with giant **drop-tail** buffers, loss-based TCP senders keep growing `cwnd` until those buffers fill completely, adding hundreds of milliseconds of standing queuing delay known as **bufferbloat**. **Active Queue Management (AQM)** algorithms such as **RED** and **CoDel**, paired with **Explicit Congestion Notification (ECN)**, drop packets or set the IP ECN `CE` codepoint when queue occupancy or packet sojourn time crosses a threshold before the buffer overflows. [src:peterson-davie-aqm] [src:rfc-3168] [src:rfc-8289]

Because cheap RAM made multi-megabyte queues common in cable modems, Wi-Fi routers, and NICs, a single large upload over a 10 Mbps uplink can fill a 500 KB drop-tail buffer, trapping every packet behind `400 ms` of standing queuing wait. Under drop-tail, interactive video calls and SSH keystrokes face long round-trip times even when link throughput is saturated, and simultaneous tail drops synchronize multiple TCP flows into global oscillations. [src:rfc-8289]

**RED (Random Early Detection)** tracks an exponentially weighted average queue length between `min_th` and `max_th`, probabilistically dropping or ECN-marking individual arriving packets before the buffer reaches capacity. **CoDel (Controlled Delay)** measures actual packet **sojourn time** (how long packets sit in the queue rather than raw byte depth): if minimum sojourn time stays above a target (typically `5 ms`) for an entire interval (`100 ms`) while remaining backlog still exceeds a packet-size threshold (one MTU), CoDel drops a packet (or marks `CE` when ECN is enabled on the router and the packet is ECN-capable), measuring queue delay directly in milliseconds rather than a byte threshold tied to one link speed. Pairing AQM with **ECN (RFC 3168)** uses a 2-bit IP header field (`00` for `Not-ECT`, `10` for `ECT(0)`, `01` for `ECT(1)`, `11` for `CE`) and two TCP flags (`ECE` and `CWR`): an ECN-capable router flips `ECT(0)` or `ECT(1)` to `CE` (Congestion Experienced) instead of dropping that packet; the receiver echoes **`ECE`** in the TCP ACK, and the sender halves `cwnd` and replies with **`CWR`** (Congestion Window Reduced). [src:rfc-3168] [src:rfc-8289] [src:peterson-davie-aqm]

## Picture

```quarry-visual
caption: Illustrative standing queue delay values under bulk upload load comparing an oversized drop-tail buffer with RED, CoDel, and CoDel with ECN. [src:rfc-8289] [src:rfc-3168]
alt: 'Illustrative bar chart comparing standing queue delay under bulk upload load: DropTail 380 ms, RED 45 ms, CoDel 12 ms, and CoDelECN 8 ms. [src:rfc-8289] [src:rfc-3168]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Queue delay under load (ms)
      data:
        values:
        - mode: DropTail
          ms: 380
        - mode: RED
          ms: 45
        - mode: CoDel
          ms: 12
        - mode: CoDelECN
          ms: 8
      mark: bar
      encoding:
        x:
          field: mode
          type: nominal
          sort: null
          title: Queue policy
        "y":
          field: ms
          type: quantitative
          title: Delay (ms)
  alt: 'Illustrative bar chart comparing standing queue delay under bulk upload load: DropTail 380 ms, RED 45 ms, CoDel 12 ms, and CoDelECN 8 ms. [src:rfc-8289] [src:rfc-3168]'
```

![Illustrative bar chart comparing standing queue delay under bulk upload load: DropTail 380 ms, RED 45 ms, CoDel 12 ms, and CoDelECN 8 ms.](./assets/diagrams/aqm-ecn-and-bufferbloat-picture-1.svg)

## Why it works

Adding bigger drop-tail buffers lets loss-based TCP fill more queue depth, pushing a 20 ms fiber link to 420 ms RTT during a bulk upload. [src:rfc-8289] Fair queuing (`FQ-CoDel` / `CAKE`) separates flows into per-flow queues while AQM and ECN trigger congestion signals from queue sojourn time rather than buffer overflow. [src:rfc-3168]

## The rule

Address bufferbloat by signaling congestion based on queue occupancy or sojourn time with AQM (RED, CoDel, FQ-CoDel) rather than enlarging drop-tail buffers, and use ECN (`ECT(0)=10` / `ECT(1)=01` -> `CE=11` -> TCP `ECE` -> TCP `CWR`) so routers can mark ECN-capable packets instead of dropping them. [src:rfc-3168] [src:rfc-8289]

## How to do it

1. Measure bufferbloat by running `ping` during an idle link versus during a saturated upload/download; a large RTT spike indicates a standing queue. [src:rfc-8289]
2. Compute full drop-tail buffer delay as `buffer_bits / link_rate` (multiply bytes by 8 to convert to bits before dividing by bits per second). [src:rfc-8289]
3. Distinguish RED (probabilistic action based on average queue length between `min_th` and `max_th`) from CoDel (tracks minimum packet sojourn time against a 5 ms target across a 100 ms interval). [src:peterson-davie-aqm] [src:rfc-8289]
4. Trace the four-step ECN signaling loop across the 2-bit IP ECN field and two TCP flags: sender sets IP `ECT(0)` (`10`) or `ECT(1)` (`01`) -> congested router marks IP `CE` (`11`) -> receiver sets TCP `ECE` -> sender reduces `cwnd` and sets TCP `CWR`. [src:rfc-3168]

## Worked example

```quarry-example
- id: computer-networking/queuing-qos-sdn-and-data-centers/aqm-ecn-and-bufferbloat/bufferbloat-and-ecn-walkthrough
  title: Calculate bufferbloat standing delay and trace an ECN congestion signal
  code: |-
    python3 - <<'EOF'
    buffer_bits = 1_000_000 * 8
    uplink_bps = 20_000_000
    base_rtt_ms = 20
    queue_ms = int((buffer_bits / uplink_bps) * 1000)
    total_rtt_ms = base_rtt_ms + queue_ms
    print(f"Full 1 MB buffer at 20 Mbps adds +{queue_ms} ms standing latency (RTT = {total_rtt_ms} ms)")

    # CoDel marks CE when minimum sojourn stays above 5 ms for 100 ms, backlog exceeds one MTU, and ECN is enabled on an ECT packet
    min_sojourn_over_interval_ms = 7
    target_ms = 5
    backlog_exceeds_mtu = True
    ecn_enabled = True
    ip_ecn = "10"  # ECT(0)
    if min_sojourn_over_interval_ms > target_ms and backlog_exceeds_mtu and ecn_enabled and ip_ecn in ("10", "01"):
        ip_ecn = "11"  # Router marks CE instead of dropping this packet
    tcp_ece = 1 if ip_ecn == "11" else 0
    tcp_cwr = 1 if tcp_ece else 0
    print(f"ECN loop: IP ECT(0) (10) -> Router CE ({ip_ecn}) -> TCP ECE={tcp_ece} -> Sender reduces cwnd + CWR={tcp_cwr}")
    EOF
  stdin: ""
  output: |
    Full 1 MB buffer at 20 Mbps adds +400 ms standing latency (RTT = 420 ms)
    ECN loop: IP ECT(0) (10) -> Router CE (11) -> TCP ECE=1 -> Sender reduces cwnd + CWR=1
  text: A full 1 MB buffer on a 20 Mbps uplink adds 400 ms, raising a 20 ms base RTT to 420 ms. When minimum sojourn time stays above CoDel's 5 ms target across a full 100 ms interval while remaining queue backlog still exceeds one MTU, a router with ECN enabled marks an ECN-capable `ECT(0)` (`10`) packet as `CE` (`11`) instead of dropping that packet, and the receiver echoes `ECE` so the sender reduces `cwnd` (at most once per RTT) and replies with `CWR`. [src:rfc-3168] [src:rfc-8289]
```

## Trace

```quarry-trace
caption: Trace the ECN codepoints and TCP flags across sender, congested router, and receiver [src:rfc-3168]
columns:
- Hop
- IP ECN field
- TCP flags / Action
rows:
- cells:
  - Sender transmits
  - '`ECT(0)` (`10`)'
  - Signals that both endpoints negotiated ECN during handshake
  text: Non-ECN packets carry `Not-ECT` (`00`) so routers know they must drop rather than mark; `ECT(1)` is binary `01`. [src:rfc-3168]
- cells:
  - Congested AQM router
  - '`CE` (`11`)'
  - Marks packet instead of dropping; forwards packet onward
  text: Rewrites the 2-bit IP ECN field from `10` to `11` to signal congestion without dropping that marked packet. [src:rfc-3168]
- cells:
  - Receiver receives `CE`
  - Reads `CE` (`11`)
  - Keeps setting `ECE = 1` on outgoing TCP ACKs until it receives `CWR`; if the `CWR` segment itself carries `CE`, it continues setting `ECE = 1`
  text: Conveys the IP-layer congestion mark back to the transport sender in the TCP header. [src:rfc-3168]
- cells:
  - Sender receives `ECE` and sends `CWR`
  - '`Not-ECT` (`00`) on incoming pure ACK; `ECT(0)` (`10`) on first segment carrying new data'
  - Reduces `cwnd` at most once per RTT, then sets `CWR = 1` on the first segment carrying new data (not on retransmissions)
  text: Classic TCP pure ACKs carry `Not-ECT` (`00`); upon receiving `ECE`, the sender reduces `cwnd` at most once per RTT and sets `CWR = 1` on the first segment carrying new data (under classic ECN, retransmitted segments do not carry `CWR`), prompting the receiver to clear `ECE`. [src:rfc-3168]
```

## The trap

Do not think making buffers bigger always reduces packet loss and improves user experience: loss-based TCP (Reno/CUBIC) treats a full buffer as its stopping signal, so doubling a drop-tail buffer doubles the standing queuing delay without increasing steady-state throughput. [src:rfc-8289]

## Quick checks

```quarry-quick
- id: computer-networking/queuing-qos-sdn-and-data-centers/aqm-ecn-and-bufferbloat/bufferbloat-delay-calc
  q: A 10 Mbps uplink has a 250 KB drop-tail buffer that stays completely full during a large upload. How much queuing delay does that full buffer add?
  a: '`200 ms` (0.2 seconds).'
  why: "250 KB equals 2,000,000 bits; dividing 2,000,000 bits by 10,000,000 bits/s yields 0.2 s = 200 ms."
  cite: rfc-8289
- id: computer-networking/queuing-qos-sdn-and-data-centers/aqm-ecn-and-bufferbloat/codel-vs-red-metric
  q: What queue metric does CoDel measure instead of RED's byte or packet queue length, and how does that metric relate to link speed?
  a: CoDel measures packet sojourn time (time spent waiting in the queue), expressing delay directly in milliseconds rather than a byte depth whose delay changes with link speed.
  why: A 100 KB queue corresponds to 80 ms on a 10 Mbps link but only 0.8 ms on a 1 Gbps link, whereas sojourn time measures wait time directly in milliseconds at any link rate.
  cite: rfc-8289
- id: computer-networking/queuing-qos-sdn-and-data-centers/aqm-ecn-and-bufferbloat/ecn-four-signals
  q: When an ECN-capable router experiences congestion on an `ECT` packet, what IP marking does it set, and what TCP flag does the receiver send back to the sender?
  a: The router sets IP `CE` (Congestion Experienced, binary `11`), and the receiver returns TCP `ECE` (ECN-Echo).
  why: Upon receiving `ECE`, the sender reduces `cwnd` at most once per RTT and sets TCP `CWR` (Congestion Window Reduced) to acknowledge the signal.
  cite: rfc-3168
```
