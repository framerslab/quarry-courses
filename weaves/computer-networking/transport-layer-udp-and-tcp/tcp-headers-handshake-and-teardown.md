---
id: aa124147-3332-5ae2-a212-999cc7116b30
slug: tcp-headers-handshake-and-teardown
title: TCP headers, handshake, and teardown
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/transport-layer-udp-and-tcp/tcp-headers-handshake-and-teardown
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-9293
    publisher: IETF
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-tcp
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 5.2 Reliable Byte Stream (TCP)'
    url: https://book.systemsapproach.org/e2e/tcp.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: dordal-tcp
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 17 TCP Transport Basics'
    url: https://intronetworks.cs.luc.edu/current2/html/tcpA.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "17.3 TCP Connection Establishment; 17.8.1 Closing a connection"
  - id: rfc-4987
    publisher: IETF
    title: 'RFC 4987: TCP SYN Flooding Attacks and Common Mitigations'
    url: https://www.rfc-editor.org/rfc/rfc4987.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2.2. Theory of Operation"
  - id: python-socket
    publisher: Python Software Foundation
    title: 'Python documentation: socket: Low-level networking interface'
    url: https://docs.python.org/3/library/socket.html#example
    accessed: "2026-12-24"
    license: PSF License Version 2
    section: Example
---

# TCP headers, handshake, and teardown

## In plain words

**TCP (Transmission Control Protocol)** delivers a reliable, full-duplex, ordered **byte stream** between two sockets using a 20-byte base header carrying ports, 32-bit byte-level **sequence** and **acknowledgment** numbers, control flags (`SYN`, `ACK`, `FIN`, `RST`), a 16-bit receive window, and a 16-bit TCP checksum covering the IP pseudo-header, TCP header, and TCP payload. [src:rfc-9293] [src:peterson-davie-tcp] A connection normally opens with a **three-way handshake** (`SYN`, `SYN-ACK`, `ACK`) and closes with a `FIN`/`ACK` teardown; a side that aborts sends `RST` instead. [src:rfc-9293]

Unlike packet-numbered classroom protocols, TCP numbers every individual byte in the stream. If a sender picks initial sequence number `ISN = 1000` and sends 500 payload bytes after the handshake, its segment carries `seq = 1001` (since `SYN` consumes 1 sequence number), and the receiver acknowledges every byte through `1500` by returning cumulative **`ack = 1501`**, the exact sequence number of the **next byte expected**. [src:rfc-9293]

A **three-way handshake** is essential because the server cannot tell by itself whether a `SYN` is new or a delayed duplicate. It has to ask the client, and the third `ACK` is the answer: it confirms the connection and the server's own fresh sequence number. [src:rfc-9293] [src:dordal-tcp] Each direction closes on its own: each side sends `FIN` (consuming 1 sequence number) and awaits `ACK`, either as four separate segments (`FIN`, `ACK`, `FIN`, `ACK`) or as three segments when the passive closer combines its `FIN` and `ACK` into one segment because it has no remaining data to send. [src:dordal-tcp] [src:peterson-davie-tcp] The active closer waits in **`TIME_WAIT`** for `2 x MSL` (Maximum Segment Lifetime) so the final `ACK` can be resent if lost and straggling old packets expire before the same 4-tuple is reused. [src:rfc-9293]

## Picture

```quarry-visual
caption: The 20-byte TCP base header pairs 16-bit source and destination ports, 32-bit sequence and acknowledgment numbers (sequence-space values modulo 2^32, where each direction starts at its own initial sequence number and an acknowledgment gives the next expected value in the peer's sequence space), flags, flow window, and a TCP checksum covering the IP pseudo-header, TCP header, and TCP payload. [src:rfc-9293]
alt: 'Labeled TCP packet header schematic with six callouts: 16-bit Ports on Src/Dst Port, 32-bit Sequence Number on Sequence Number, Next Expected on Ack Number, SYN/ACK/FIN on Flags, rwnd Flow on Window, and TCP checksum on the Checksum field. [src:rfc-9293]'
drawing:
  kind: labeled_schematic
  params:
    template: tcp_packet
    callouts:
    - x: 112
      "y": 40
      label: "16-bit Ports"
    - x: 108
      "y": 64
      label: "32-bit Sequence Number"
    - x: 112
      "y": 112
      label: SYN/ACK/FIN
    - x: 192
      "y": 88
      label: Next Expected
    - x: 186
      "y": 112
      label: rwnd Flow
    - x: 112
      "y": 136
      label: TCP checksum
  alt: 'Labeled TCP packet header schematic with six callouts: 16-bit Ports on Src/Dst Port, 32-bit Sequence Number on Sequence Number, Next Expected on Ack Number, SYN/ACK/FIN on Flags, rwnd Flow on Window, and TCP checksum on the Checksum field. [src:rfc-9293]'
```

![Labeled TCP packet header schematic with six callouts: 16-bit Ports on Src/Dst Port, 32-bit Sequence Number on Sequence Number, Next Expected on Ack Number, SYN/ACK/FIN on Flags, rwnd Flow on Window, and TCP checksum on the Checksum field.](./assets/diagrams/tcp-headers-handshake-and-teardown-picture-1.svg)

## Why it works

Reading real `tcpdump` and Wireshark captures hinges on tracking how `SYN`, data bytes, and `FIN` advance `seq` and `ack` numbers. [src:rfc-9293] Understanding why `TIME_WAIT` exists also explains why a server that closed its connections first may be unable to rebind its port right after a restart unless it sets `SO_REUSEADDR`. [src:python-socket] A server normally keeps state for each `SYN` it receives, which explains how a `SYN` flood can exhaust it, and why SYN cookies, which put that state off until the final `ACK`, help. [src:rfc-4987]

## The rule

Track TCP sequence numbers by byte count (with `SYN` and `FIN` each consuming 1 sequence number in addition to any payload bytes in the segment), read the acknowledgment number as the next expected sequence number when the `ACK` flag is set, open with `SYN -> SYN-ACK -> ACK`, and let the active closer hold `TIME_WAIT` for `2 MSL`. [src:rfc-9293]

## How to do it

1. Write down an initial sequence number for each side, `x` for the client and `y` for the server. Each host takes its own from a clock-driven generator, mixed with a secret so that outsiders cannot guess it. [src:rfc-9293]
2. Advance the sequence number by `+1` for `SYN`, by `+len(payload)` for each segment of new data (a retransmission reuses its old numbers), and by `+1` for `FIN` (pure `ACK` segments consume 0 sequence numbers). [src:rfc-9293]
3. Read any incoming `ACK = n` as confirming every sequence number up to `n - 1` (covering payload bytes as well as `SYN` and `FIN`, which each consume one sequence number) and giving `n` as the next expected sequence number. [src:rfc-9293]
4. Trace teardown as two closes. The side that sends the first `FIN` ends in `TIME_WAIT`, and the other side goes through `CLOSE_WAIT` and `LAST_ACK` to `CLOSED`. A passive closer with nothing more to send can put its `ACK` and `FIN` in one segment, and then the active closer skips `FIN_WAIT_2`. [src:rfc-9293] [src:peterson-davie-tcp]

## Worked example

```quarry-example
- id: computer-networking/transport-layer-udp-and-tcp/tcp-headers-handshake-and-teardown/tcp-seq-ack-trace
  title: Follow TCP sequence and ACK numbers across handshake, data, and FIN
  code: |-
    python3 - <<'EOF'
    c_seq, s_seq = 1000, 5000
    # 3-way handshake: SYN and SYN-ACK each consume 1 sequence number
    c_seq += 1
    s_seq += 1
    print(f"After SYN handshake: C next seq={c_seq}, S next seq={s_seq}")

    # Data exchange: 200 B HTTP GET from client, 800 B HTTP 200 from server
    c_seq += 200
    s_seq += 800
    print(f"After 200 B request & 800 B reply: C next seq={c_seq}, S next seq={s_seq}")

    # Teardown: client FIN (+1), server combined FIN,ACK (+1), client final ACK (+0)
    c_seq += 1
    s_seq += 1
    print(f"After FIN teardown: final ACK carries seq={c_seq}, ack={s_seq}")
    EOF
  stdin: ""
  output: |
    After SYN handshake: C next seq=1001, S next seq=5001
    After 200 B request & 800 B reply: C next seq=1201, S next seq=5801
    After FIN teardown: final ACK carries seq=1202, ack=5802
  text: The 200-byte request advances client sequence from `1001` to `1201`, the 800-byte reply advances server sequence from `5001` to `5801`, and the server combines `FIN` and `ACK` before the client's final `ACK` (`seq=1202, ack=5802`). [src:rfc-9293]
```

## Trace

```quarry-trace
caption: Trace TCP connection states for client (active) and server (passive) [src:rfc-9293]
columns:
- Segment
- Client state
- Server state
rows:
- cells:
  - Client sends `SYN (seq=x)`; server receives it
  - '`SYN_SENT`'
  - '`LISTEN` -> `SYN_RCVD`'
  text: The server normally allocates half-open state upon receiving `SYN`. [src:rfc-4987]
- cells:
  - Server sends `SYN-ACK (seq=y, ack=x+1)`
  - '`SYN_SENT`'
  - '`SYN_RCVD`'
  text: The number `x+1` tells the client that the server saw its `SYN`, and `y` opens the server's own numbering. [src:rfc-9293]
- cells:
  - Client receives `SYN-ACK` and sends `ACK (ack=y+1)`; server receives it
  - '`SYN_SENT` -> `ESTABLISHED`'
  - '`SYN_RCVD` -> `ESTABLISHED`'
  text: The client checks `ack = x+1` first, so a reply to some older `SYN` does not open the connection. [src:rfc-9293]
- cells:
  - Client sends `FIN`; server sends separate `ACK`, then `FIN`
  - '`FIN_WAIT_1` -> `FIN_WAIT_2`'
  - '`CLOSE_WAIT` -> `LAST_ACK`'
  text: A server that has nothing left to send can put its `ACK` and `FIN` in one segment, and the client then goes from `FIN_WAIT_1` straight to `TIME_WAIT`. [src:rfc-9293]
- cells:
  - Client receives server's `FIN` and sends final `ACK`
  - '`FIN_WAIT_2` -> `TIME_WAIT`'
  - '`LAST_ACK`'
  text: Receiving the server's `FIN` moves the client into `TIME_WAIT` for `2 MSL` as it sends the final `ACK` so it can re-ACK a resent `FIN` if lost. [src:rfc-9293]
- cells:
  - Server receives client's final `ACK`
  - '`TIME_WAIT`'
  - '`LAST_ACK` -> `CLOSED`'
  text: The server is done with this connection at once; only the side that closed first has to wait out `2 MSL`. [src:rfc-9293]
```

## The trap

Do not think a pure `ACK` segment increments the sender's sequence number, and do not forget that `SYN` and `FIN` DO increment it by 1. Also remember that TCP is a byte stream, not a message protocol: two `send()` calls of 100 bytes each may arrive as one 200-byte `recv()` chunk or four 50-byte chunks, so the application must mark where each message ends (for example with a length prefix) and put the messages back together. [src:rfc-9293] [src:peterson-davie-tcp]

## Quick checks

```quarry-quick
- id: computer-networking/transport-layer-udp-and-tcp/tcp-headers-handshake-and-teardown/why-3-way-not-2-way
  q: Why does TCP require a 3-way handshake instead of a 2-way handshake?
  a: So that each side learns that the other received its initial sequence number, which also shows that segments get through in both directions.
  why: The `SYN-ACK` confirms the client's number, and the client enters `ESTABLISHED`. The server's own number is confirmed only when the client's final `ACK` arrives, and then the server enters `ESTABLISHED`.
  cite: rfc-9293
- id: computer-networking/transport-layer-udp-and-tcp/tcp-headers-handshake-and-teardown/next-ack-number
  q: A host receives an established-connection TCP data segment with `seq = 4200`, `400` bytes of payload, and neither `SYN` nor `FIN` set (no gaps earlier and no later bytes waiting in its buffer). What `ack` number does it send back?
  a: '`ack = 4600`.'
  why: The segment carries bytes 4200 through 4599 with no `SYN` or `FIN` flag consuming an extra sequence number, so the next expected sequence number is `4200 + 400 = 4600`.
  cite: rfc-9293
- id: computer-networking/transport-layer-udp-and-tcp/tcp-headers-handshake-and-teardown/purpose-of-time-wait
  q: Why does the host that sends the final `ACK` during TCP teardown stay in `TIME_WAIT` for `2 MSL` instead of closing immediately?
  a: So it can retransmit the final `ACK` if the peer resends `FIN`, and so old in-flight segments expire before the 4-tuple is reused.
  why: Closing immediately would answer a retransmitted `FIN` with `RST` and risk old packets corrupting a new connection on the same ports.
  cite: rfc-9293
```
