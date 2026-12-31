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
  - id: dordal-wifi
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 4 Wireless LANs'
    url: https://intronetworks.cs.luc.edu/current2/html/wireless.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "4.2.1 Wi-Fi and Collisions"
  - id: rfc-8325
    publisher: IETF
    title: 'RFC 8325: Mapping Diffserv to IEEE 802.11'
    url: https://www.rfc-editor.org/rfc/rfc8325.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "6.1. Distributed Coordination Function (DCF)"
  - id: bellardo-savage-80211
    publisher: USENIX Association
    title: "802.11 Denial-of-Service Attacks: Real Vulnerabilities and Practical Solutions (Bellardo and Savage, 12th USENIX Security Symposium)"
    url: https://static.usenix.org/events/sec03/tech/full_papers/bellardo/bellardo_html/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Media Access Vulnerabilities
  - id: wifi-airtime-fairness
    publisher: arXiv
    title: 'Ending the Anomaly: Achieving Low Latency and Airtime Fairness in WiFi (Høiland-Jørgensen and others, 2017)'
    url: https://arxiv.org/html/1703.00064
    accessed: "2026-12-24"
    license: arXiv.org perpetual non-exclusive license
  - id: rfc-3819
    publisher: IETF
    title: 'RFC 3819: Advice for Internet Subnetwork Designers'
    url: https://www.rfc-editor.org/rfc/rfc3819.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "8. Reliability and Error Control"
  - id: peterson-davie-cellular
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.8 Access Networks'
    url: https://book.systemsapproach.org/direct/access.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "2.8.2 Cellular Network"
  - id: etsi-38300
    publisher: ETSI
    title: 'ETSI TS 138 300 V18.4.0: 5G; NR; NR and NG-RAN Overall description; Stage-2 (3GPP TS 38.300)'
    url: https://www.etsi.org/deliver/etsi_ts/138300_138399/138300/18.04.00_60/ts_138300v180400p.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "9.2.3.2 Handover; 9.2.4 Measurements"
  - id: etsi-23501
    publisher: ETSI
    title: 'ETSI TS 123 501 V18.7.0: 5G; System architecture for the 5G System (3GPP TS 23.501)'
    url: https://www.etsi.org/deliver/etsi_ts/123500_123599/123501/18.07.00_60/ts_123501v180700p.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "5.6.9 Session and Service Continuity"
  - id: rfc-6459
    publisher: IETF
    title: 'RFC 6459: IPv6 in 3rd Generation Partnership Project (3GPP) Evolved Packet System (EPS)'
    url: https://www.rfc-editor.org/rfc/rfc6459.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2.1. Terminology"
---

# Wi-Fi 802.11 and cellular handoff

## In plain words

Wireless links face rapid **path loss**, multipath fading, and the **hidden terminal problem**, which makes the collision detection of early wired Ethernet impractical. [src:dordal-wifi] [src:peterson-davie-wifi] **IEEE 802.11 (Wi-Fi)** uses **CSMA/CA** (listening before speaking, backing off randomly, confirming unicast frames with link-layer ACKs, and optionally reserving airtime via **RTS/CTS**), while **cellular networks** keep moving devices connected through coordinated base-station **handoffs** and mobility anchors. [src:dordal-wifi] [src:peterson-davie-cellular] [src:etsi-23501]

Radio signals attenuate sharply with distance and walls, lowering the **signal-to-noise ratio (SNR)** and raising bit error rates (BER). [src:peterson-davie-wifi] [src:dordal-wifi] Because a Wi-Fi radio's own outgoing transmission overwhelms its receiver antenna, it cannot reliably detect a collision at the far receiver while transmitting (unlike legacy wired Ethernet's CSMA/CD). Worse, two clients `A` and `C` on opposite sides of Access Point `B` may not hear each other, so both sense an idle channel and collide at `B` (**hidden terminals**). [src:peterson-davie-wifi]

In the basic form of **802.11 CSMA/CA** (DCF), a station waits until the channel has been idle for a **DIFS** interval, counts down a random **backoff** timer (pausing whenever another frame occupies the air), and then transmits. Only a station that has been quiet and finds the channel idle may skip the countdown. The sender expects an **ACK** after a shorter **SIFS** gap; missing an ACK grows the contention window by doubling `CW + 1` up to `CWmax` (`15 -> 31 -> 63`). [src:rfc-8325] [src:dordal-wifi] To mitigate hidden terminals on long frames, `A` can send a short **RTS (Request to Send)** and AP `B` replies with a **CTS (Clear to Send)** addressed to `A` carrying a Duration field; hidden node `C` overhears the CTS and sets its virtual carrier-sense timer (**NAV**) to defer until `A`'s `DATA` and `ACK` finish. [src:bellardo-savage-80211] [src:dordal-wifi] In wide-area **4G LTE / 5G cellular** networks, phones report neighbor tower signal strengths so the serving base station (eNodeB/gNodeB) coordinates a **handoff** to a stronger cell [src:etsi-38300] [src:peterson-davie-cellular] while the core network's anchor gateway (**PGW/UPF**) maintains the device's IP session across towers. [src:etsi-23501] [src:rfc-6459]

## Picture

```quarry-visual
caption: In 802.11 RTS/CTS, AP B sends a CTS addressed to Host A, and Hidden Node C overhears it and uses its Duration field to set its NAV and defer while Host A transmits DATA and AP B returns SIFS + ACK. [src:bellardo-savage-80211] [src:dordal-wifi]
alt: 'Sequence diagram across Host A, Access Point B, and Hidden Node C: Host A sends RTS to AP B; AP B sends CTS addressed to Host A, which Hidden Node C overhears to set its NAV and defer; Host A transmits DATA to AP B; AP B returns SIFS + ACK to Host A.'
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
  alt: 'Sequence diagram across Host A, Access Point B, and Hidden Node C: Host A sends RTS to AP B; AP B sends CTS addressed to Host A, which Hidden Node C overhears to set its NAV and defer; Host A transmits DATA to AP B; AP B returns SIFS + ACK to Host A.'
```

![Sequence diagram across Host A, Access Point B, and Hidden Node C: Host A sends RTS to AP B; AP B sends CTS addressed to Host A, which Hidden Node C overhears to set its NAV and defer; Host A transmits DATA to AP B; AP B returns SIFS + ACK to Host A.](./assets/diagrams/wifi-80211-and-cellular-handoff-picture-1.svg)

## Why it works

The first wireless hop is more and more often the slowest part of an internet connection, as the links behind it get faster and more devices share the air. [src:wifi-airtime-fairness] Understanding SNR, CSMA/CA backoff, hidden terminals, and why link-layer ACKs exist explains why crowded Wi-Fi channels lose throughput and why a low-SNR client uses more airtime on an AP. [src:dordal-wifi] [src:wifi-airtime-fairness]

## The rule

Because radios suffer hidden terminals and cannot run CSMA/CD, Wi-Fi uses CSMA/CA (DIFS, random backoff, a link-layer ACK after SIFS, and optional RTS/CTS NAV reservations), while cellular networks preserve active IP flows during movement via coordinated base-station handoffs and core mobility anchors. [src:bellardo-savage-80211] [src:peterson-davie-cellular] [src:etsi-23501]

## How to do it

1. Ask of any two stations whether each can hear the other. If not, listening first cannot keep their frames apart at a receiver that hears both. [src:peterson-davie-wifi]
2. Put numbers on the waits: with the 802.11b values of 10 microseconds for `SIFS` and 50 for `DIFS`, an `ACK` is on the air 40 microseconds before a station that heard the data could have waited out its `DIFS`. A station in range of the receiver hears the `ACK` and goes on waiting. [src:dordal-wifi]
3. Use `RTS/CTS` for large frames where hidden terminals collide, because it costs two extra control frames each time. A station that overhears the `CTS` stays silent until the reserved exchange (`SIFS`, `DATA`, `SIFS`, `ACK`) is over. [src:dordal-wifi] [src:bellardo-savage-80211]
4. Trace cellular handoff: device sends measurement reports -> source base station asks a target base station -> target admits the device and prepares the handover -> source tells the device to move -> device connects to the target cell -> core network switches the user-plane tunnel to the target, while the device keeps its IP address. [src:etsi-38300] [src:etsi-23501]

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
  text: Although `A` and `C` are out of range of each other, both hear AP `B`. When AP `B` sends a `CTS` addressed to `A`, a successfully received `CTS` makes hidden station `C` set its `NAV` and defer for the reserved exchange (though `RTS` frames themselves can still collide). [src:bellardo-savage-80211] [src:peterson-davie-wifi]
```

## Trace

```quarry-trace
caption: Trace 802.11 frame timing and why SIFS is shorter than DIFS [src:dordal-wifi]
columns:
- Interval / Frame
- Sender
- Purpose
rows:
- cells:
  - '`DIFS` + backoff'
  - Host A
  - Waits for an idle channel and normally counts down random backoff slots before starting a new exchange
  text: Random backoff reduces the chance of simultaneous transmissions, though two stations can still choose the same backoff slot. [src:rfc-8325]
- cells:
  - '`RTS` / `CTS` (optional)'
  - Host A -> AP B (RTS); AP B -> Host A (CTS, overheard by C)
  - AP B sends CTS carrying a Duration field so hidden terminals set their NAV and defer
  text: Adds control-frame overhead, typically used for longer payloads in hidden-terminal environments. [src:dordal-wifi]
- cells:
  - '`DATA` frame'
  - Host A -> AP B
  - Carries the payload behind three MAC address fields (a frame bridged between two APs uses a fourth) [src:dordal-wifi]
  text: AP checks CRC-32 before accepting the frame. [src:peterson-davie-wifi]
- cells:
  - '`SIFS` + `ACK`'
  - AP B -> Host A
  - Confirms receipt of a frame that passed the receiver's CRC-32 frame check before stations waiting DIFS resume contention
  text: Because `SIFS < DIFS`, the ACK gets priority over stations that sensed the data frame and wait DIFS (the ACK confirms the frame passed the receiver's frame check, though CRC-32 can miss some errors). [src:dordal-wifi] [src:peterson-davie-wifi] [src:rfc-3819]
```

## The trap

Do not confuse **hidden terminals** (A and C cannot hear each other and collide at B) with **exposed terminals** (B transmits to A while C wants to transmit to D; C hears B and needlessly defers, although C's signal would not disturb A and B's would not disturb D). [src:peterson-davie-wifi] Also note that Wi-Fi adds link-layer ACKs ON TOP OF TCP ACKs because a sender cannot detect a collision directly and wireless links are noisier than wired ones, so local retries can recover a lost frame sooner than TCP could. [src:dordal-wifi] [src:peterson-davie-wifi] [src:rfc-3819]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/why-sifs-shorter-than-difs
  q: In IEEE 802.11 CSMA/CA, why is the `SIFS` wait before an `ACK` strictly shorter than the `DIFS` wait before new data?
  a: A shorter SIFS lets the receiver start transmitting its ACK before stations that sensed the data frame finish waiting DIFS and resume contention.
  why: Giving `ACK` (and `CTS`) a shorter interframe space gives the reply priority over stations that heard the data frame, though a hidden station can still interfere.
  cite: dordal-wifi
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/why-wifi-link-acks
  q: Why does 802.11 require link-layer acknowledgments even when carrying TCP traffic that already has end-to-end ACKs?
  a: Wi-Fi ACKs confirm delivery on the wireless hop and let the sender retry locally (using contention and backoff) when an ACK is missing, which can recover a wireless loss before TCP detects it.
  why: Wireless channels have higher error and collision rates than wired links; local retries can recover a lost frame without waiting an end-to-end RTT or triggering a TCP loss response (which depends on TCP's congestion-control algorithm and loss-detection method).
  cite: peterson-davie-wifi
- id: computer-networking/link-layer-security-and-diagnostics/wifi-80211-and-cellular-handoff/cellular-handoff-ip-preservation
  q: How does a 4G/5G cellular network keep an active video call or TCP connection alive as your phone moves from one tower to the next?
  a: The towers coordinate a radio handoff, the core network switches the user-plane tunnel to the new base station, and an anchor gateway keeps the phone's IP address unchanged.
  why: Preserving the device's IP address at the core anchor gateway keeps upper-layer 4-tuple TCP sockets intact across cell boundaries.
  cite: etsi-23501
```
