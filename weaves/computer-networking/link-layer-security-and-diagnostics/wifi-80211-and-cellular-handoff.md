---
id: fab256de-73f4-5017-bb5c-e63d69927747
slug: wifi-80211-and-cellular-handoff
title: Wi-Fi 802.11 and cellular handoff
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: peterson-davie-wifi
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.7 Wireless (802.11 Wi-Fi and Cellular)'
    url: https://book.systemsapproach.org/direct/wireless.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch7
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Chapter 7: Wireless and Mobile Networks'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
  - id: dordal-wifi
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: Wi-Fi and Wireless LANs'
    url: https://intronetworks.cs.luc.edu/
    accessed: "2026-12-09"
    license: CC BY-NC-ND 3.0
---

# Wi-Fi 802.11 and cellular handoff

## In plain words

Wireless links face rapid **path loss**, multipath fading, and the **hidden terminal problem**, making wired collision detection impractical. **IEEE 802.11 (Wi-Fi)** uses **CSMA/CA** (listening before speaking, backing off randomly, confirming unicast frames with link-layer ACKs, and optionally reserving airtime via **RTS/CTS**), while **cellular networks** keep moving devices connected through coordinated base-station **handoffs** and mobility anchors. [src:peterson-davie-wifi] [src:kurose-ross-ch7]

Radio signals attenuate sharply with distance and walls, lowering the **signal-to-noise ratio (SNR)** and raising bit error rates (BER). Because a Wi-Fi radio's own outgoing transmission overwhelms its receiver antenna, it cannot reliably detect a collision at the far receiver while transmitting (unlike legacy wired Ethernet's CSMA/CD). Worse, two clients `A` and `C` on opposite sides of Access Point `B` may not hear each other, so both sense an idle channel and collide at `B` (**hidden terminals**). [src:peterson-davie-wifi]

Under **802.11 CSMA/CA**, a station senses the channel idle for a **DIFS** interval, counts down a random binary-exponential **backoff** timer (pausing whenever another frame occupies the air), transmits the frame, and expects an **ACK** after a shorter **SIFS** gap; missing an ACK grows the contention window by doubling `CW + 1` up to `CWmax` (`15 -> 31 -> 63`). To mitigate hidden terminals on long frames, `A` can send a short **RTS (Request to Send)** and AP `B` replies with a **CTS (Clear to Send)** addressed to `A` carrying a Duration field; hidden node `C` overhears the CTS and sets its virtual carrier-sense timer (**NAV**) to defer until `A`'s `DATA` and `ACK` finish. In wide-area **4G LTE / 5G cellular** networks, phones report neighbor tower signal strengths so the serving base station (eNodeB/gNodeB) coordinates a **handoff** to a stronger cell while the core network's anchor gateway (**PGW/UPF**) maintains the device's IP session across towers and roaming partners. [src:kurose-ross-ch7] [src:dordal-wifi]

## Picture

```quarry-visual
caption: In 802.11 RTS/CTS, AP B sends a CTS addressed to Host A, and Hidden Node C overhears it and uses its Duration field to set its NAV and defer while Host A transmits DATA and AP B returns SIFS + ACK. [src:peterson-davie-wifi] [src:kurose-ross-ch7]
alt: 'Sequence diagram across Host A, Access Point B, and Hidden Node C: Host A sends RTS to AP B; AP B sends CTS addressed to Host A, which Hidden Node C overhears to set its NAV and defer; Host A transmits DATA to AP B; AP B returns SIFS + ACK to Host A. [src:peterson-davie-wifi] [src:kurose-ross-ch7]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant A as Host A
        participant B as AP B
        participant C as Hidden C
        A->>B: RTS (duration)
        B-->>A: CTS (to A)
        B-->>C: CTS overheard (set NAV)
        A->>B: DATA frame
        B-->>A: SIFS + ACK
    title: Wi-Fi CSMA/CA RTS/CTS exchange
  alt: 'Sequence diagram across Host A, Access Point B, and Hidden Node C: Host A sends RTS to AP B; AP B sends CTS addressed to Host A, which Hidden Node C overhears to set its NAV and defer; Host A transmits DATA to AP B; AP B returns SIFS + ACK to Host A. [src:peterson-davie-wifi] [src:kurose-ross-ch7]'
```

![Sequence diagram across Host A, Access Point B, and Hidden Node C: Host A sends RTS to AP B; AP B sends CTS addressed to Host A, which Hidden Node C overhears to set its NAV and defer; Host A transmits DATA to AP B; AP B returns SIFS + ACK to Host A.](./assets/diagrams/wifi-80211-and-cellular-handoff-picture-1.svg)

## Why it works

Many real-world network slowdowns happen on the first wireless hop rather than the core fiber. [src:peterson-davie-wifi] Understanding SNR, CSMA/CA backoff, hidden terminals, and why link-layer ACKs exist explains why crowded Wi-Fi channels lose throughput and why a low-SNR client uses more airtime on an AP. [src:kurose-ross-ch7]

## The rule

Because radios suffer hidden terminals and cannot run CSMA/CD, Wi-Fi uses CSMA/CA (DIFS + random backoff + SIFS link-layer ACK + optional RTS/CTS NAV reservations), while cellular networks preserve active IP flows during movement via coordinated base-station handoffs and core mobility anchors. [src:peterson-davie-wifi] [src:kurose-ross-ch7]

## How to do it

1. Check why CSMA/CD fails over radio: transmit power dwarfs received signals and hidden terminals cannot hear each other's transmissions. [src:peterson-davie-wifi]
2. Follow 802.11 CSMA/CA timing: wait `DIFS`, count down random backoff slots while idle, transmit `DATA`, wait `SIFS`, and receive link-layer `ACK`. [src:kurose-ross-ch7]
3. Use `RTS/CTS` when hidden terminals collide on large frames: stations that overhear AP `B`'s `CTS` read its Duration field, set their virtual carrier-sense timer (`NAV`), and defer for the reserved `DATA + ACK` duration. [src:peterson-davie-wifi]
4. Trace cellular handoff: device sends measurement reports -> source base station notifies target base station -> target allocates radio bearer -> core gateway switches user-plane tunnel to target cell without breaking TCP sockets. [src:kurose-ross-ch7]

## Worked example

```quarry-example
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/wifi-overhead-and-hidden-terminal
  title: Compare 802.11 channel contention and link-layer ACK behavior
  code: |-
    python3 - <<'EOF'
    # Positions (m): A at 0, AP B at 20, C at 40; radio range = 25 m
    range_m = 25
    a_hears_c = abs(40 - 0) <= range_m
    c_hears_b = abs(40 - 20) <= range_m

    # Contention window growth: CW_next = min(2 * (CW + 1) - 1, CWmax)
    cw_seq = [15]
    for _ in range(2):
        cw_seq.append(min(2 * (cw_seq[-1] + 1) - 1, 1023))

    print(f"A hears C: {a_hears_c}; C hears AP B: {c_hears_b}; CW growth on missed ACK: {' -> '.join(map(str, cw_seq))}")
    print("With RTS/CTS: C overhears AP B's CTS Duration and sets NAV to defer during A's reserved exchange")
    EOF
  stdin: ""
  output: |
    A hears C: False; C hears AP B: True; CW growth on missed ACK: 15 -> 31 -> 63
    With RTS/CTS: C overhears AP B's CTS Duration and sets NAV to defer during A's reserved exchange
  text: Although `A` and `C` are out of range of each other, both hear AP `B`. On a missed ACK, the contention window grows by doubling `CW + 1` up to `CWmax` (`15 -> 31 -> 63`). When AP `B` sends a `CTS` addressed to `A`, a successfully received `CTS` makes hidden station `C` set its `NAV` and defer for the reserved exchange (though `RTS` frames themselves can still collide). [src:peterson-davie-wifi] [src:kurose-ross-ch7]
```

## Trace

```quarry-trace
caption: Trace 802.11 frame timing and why SIFS is shorter than DIFS [src:kurose-ross-ch7]
columns:
- Interval / Frame
- Sender
- Purpose
rows:
- cells:
  - '`DIFS` + backoff'
  - Host A
  - Senses channel idle and counts down random backoff slots before starting a new exchange
  text: Random backoff reduces the chance of simultaneous transmissions, though two stations can still choose the same backoff slot. [src:kurose-ross-ch7]
- cells:
  - '`RTS` / `CTS` (optional)'
  - Host A -> AP B (RTS); AP B -> Host A (CTS, overheard by C)
  - AP B sends CTS carrying a Duration field so hidden terminals set their NAV and defer
  text: Adds control-frame overhead, typically used for longer payloads in hidden-terminal environments. [src:peterson-davie-wifi]
- cells:
  - '`DATA` frame'
  - Host A -> AP B
  - Carries payload plus up to 4 MAC address fields (for AP/distribution bridging)
  text: AP checks CRC-32 before accepting the frame. [src:peterson-davie-wifi]
- cells:
  - '`SIFS` + `ACK`'
  - AP B -> Host A
  - Confirms receipt of a frame that passed the receiver's CRC-32 frame check before stations waiting DIFS resume contention
  text: Because `SIFS < DIFS`, the ACK gets priority over stations that sensed the data frame and wait DIFS (the ACK confirms the frame passed the receiver's frame check, though CRC-32 can miss some errors). [src:kurose-ross-ch7]
```

## The trap

Do not confuse **hidden terminals** (A and C cannot hear each other and collide at B) with **exposed terminals** (B transmits to A while C wants to transmit to D; C hears B and needlessly defers even though A and D would not interfere). Also note that Wi-Fi adds link-layer ACKs ON TOP OF TCP ACKs because wireless bit error rates are far higher than wired fiber, so local retries can recover a noisy frame before TCP detects a loss. [src:peterson-davie-wifi] [src:kurose-ross-ch7]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/why-sifs-shorter-than-difs
  q: In IEEE 802.11 CSMA/CA, why is the `SIFS` wait before an `ACK` strictly shorter than the `DIFS` wait before new data?
  a: A shorter SIFS lets the receiver start transmitting its ACK before stations that sensed the data frame finish waiting DIFS and resume contention.
  why: Giving `ACK` (and `CTS`) a shorter interframe space gives the reply priority over stations that heard the data frame, though a hidden station can still interfere.
  cite: kurose-ross-ch7
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/why-wifi-link-acks
  q: Why does 802.11 require link-layer acknowledgments even when carrying TCP traffic that already has end-to-end ACKs?
  a: Wi-Fi ACKs confirm delivery on the wireless hop and let the sender retry locally (using contention and backoff) when an ACK is missing, which can recover a wireless loss before TCP detects it.
  why: Wireless channels have higher error and collision rates than wired links; local retries can recover a lost frame without waiting an end-to-end RTT or triggering a TCP loss response (which depends on TCP's congestion-control algorithm and loss-detection method).
  cite: peterson-davie-wifi
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/cellular-handoff-ip-preservation
  q: How does a 4G/5G cellular network keep an active video call or TCP connection alive as your phone moves from one tower to the next?
  a: The towers coordinate a radio handoff while the core network's anchor gateway reroutes the user-plane tunnel to the new base station, keeping the phone's IP address unchanged.
  why: Preserving the device's IP address at the core anchor gateway keeps upper-layer 4-tuple TCP sockets intact across cell boundaries.
  cite: kurose-ross-ch7
```
