---
id: "8988fcb9-0199-5566-9fe4-ffea81945266"
slug: ports-multiplexing-and-udp
title: Ports, multiplexing, and UDP
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-768
    publisher: IETF
    title: 'RFC 768: User Datagram Protocol'
    url: https://www.rfc-editor.org/rfc/rfc768.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: peterson-davie-udp
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 5.1 Simple Demultiplexer (UDP)'
    url: https://book.systemsapproach.org/e2e/udp.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch3
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Chapter 3: Transport Layer'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# Ports, multiplexing, and UDP

## In plain words

Transport protocols extend host-to-host IP delivery into **process-to-process** delivery using 16-bit **port numbers** (0 to 65535) for multiplexing and demultiplexing. **UDP (User Datagram Protocol)** provides the thinnest transport layer above IP: an 8-byte header carrying source port, destination port, length, and a one's-complement checksum, trading reliability for zero handshake latency and full application control. [src:rfc-768] [src:peterson-davie-udp]

Operating systems distinguish sockets differently for UDP and TCP. An unconnected **UDP socket** is identified by a **2-tuple**, `(destination IP, destination port)`, so datagrams from different remote clients targeting port 53 all land on the same listening socket (a connected UDP socket can also filter by source IP and source port). A connected **TCP socket** is identified by a **4-tuple**, `(source IP, source port, destination IP, destination port)`, so a web server handles thousands of simultaneous connections on port 443 without mixing bytes. Well-known ports span 0 to 1023 (DNS 53, HTTP 80, HTTPS 443), while clients pick temporary ephemeral ports. [src:kurose-ross-ch3]

UDP performs no handshake, maintains no connection state, and enforces no built-in congestion control. To detect bit flips, UDP sums all 16-bit words across the header, payload, and an IP pseudo-header using one's-complement addition (wrapping carry-out bits back into the least significant bit) and takes the bitwise inverse as the **checksum**. DNS, live voice/video, online games, and QUIC/HTTP-3 choose UDP because waiting for TCP retransmissions harms real-time interactivity or duplicates custom framing. [src:rfc-768] [src:peterson-davie-udp]

## Picture

```quarry-visual
caption: UDP keeps an 8-byte header and 2-tuple demultiplexing for unconnected sockets; TCP uses a 20+ byte header (20-byte base plus optional fields) and adds state, 4-tuple connected sockets, and cwnd. [src:rfc-768] [src:kurose-ross-ch3]
alt: 'Comparison table with columns Property, UDP, and TCP across four rows: Header size (8 bytes vs 20+ bytes), Demux tuple (2-tuple vs 4-tuple, highlighted), Reliability (Best effort vs Retransmits), and Congestion (App managed vs Built-in cwnd). [src:rfc-768] [src:kurose-ross-ch3]'
drawing:
  kind: value_rows
  params:
    headings:
    - Property
    - UDP
    - TCP
    rows:
    - - Header size
      - "8 bytes"
      - "20+ bytes"
    - - Demux tuple
      - "2-tuple"
      - "4-tuple"
    - - Reliability
      - Best effort
      - Retransmits
    - - Congestion
      - App managed
      - Built-in cwnd
    focus:
    - 2
  alt: 'Comparison table with columns Property, UDP, and TCP across four rows: Header size (8 bytes vs 20+ bytes), Demux tuple (2-tuple vs 4-tuple, highlighted), Reliability (Best effort vs Retransmits), and Congestion (App managed vs Built-in cwnd). [src:rfc-768] [src:kurose-ross-ch3]'
```

![Comparison table with columns Property, UDP, and TCP across four rows: Header size (8 bytes vs 20+ bytes), Demux tuple (2-tuple vs 4-tuple, highlighted), Reliability (Best effort vs Retransmits), and Congestion (App managed vs Built-in cwnd).](./assets/diagrams/ports-multiplexing-and-udp-picture-1.svg)

## Why it works

Every application designer must pick a transport foundation: choosing TCP for interactive voice stalls playback behind stale packets, while choosing raw UDP for bulk file transfer forces you to build reliability and congestion control yourself. [src:peterson-davie-udp] Knowing 2-tuple vs 4-tuple demultiplexing also explains why one server port can serve thousands of concurrent clients. [src:kurose-ross-ch3]

## The rule

Use port numbers to demultiplex packets to processes (an unconnected UDP socket matches the 2-tuple destination IP and port, while a connected UDP socket can also match source IP and port, and a connected TCP socket matches the 4-tuple), compute UDP's 16-bit one's-complement checksum with wraparound carry to detect bit errors, and choose UDP when low latency or custom transport framing outweighs built-in retransmission. [src:rfc-768] [src:kurose-ross-ch3]

## How to do it

1. Read the 16-bit source and destination ports in bytes 0 to 3 of the transport header to identify the sending and receiving processes. [src:rfc-768]
2. Match incoming datagrams for an unconnected UDP socket by `(dest IP, dest port)` (or also source IP and port for a connected UDP socket) and incoming TCP segments by `(src IP, src port, dest IP, dest port)`. [src:kurose-ross-ch3]
3. Compute a 16-bit Internet checksum by adding 16-bit words in binary, folding any 17th-bit carry back into bit 0, and inverting every bit. [src:rfc-768] [src:peterson-davie-udp]
4. Verify a received datagram by summing all 16-bit words together with the checksum field; an uncorrupted segment yields all 1s (`0xFFFF`). [src:rfc-768]

## Worked example

```quarry-example
- id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp/udp-checksum-walkthrough
  title: Compute and verify a 16-bit UDP one's-complement checksum
  code: |-
    python3 - <<'EOF'
    words = [0x6660, 0x5555, 0x8F0C]
    total = 0
    for w in words:
        total += w
        total = (total & 0xFFFF) + (total >> 16)
    checksum = (~total) & 0xFFFF
    verify = total + checksum
    verify = (verify & 0xFFFF) + (verify >> 16)
    print(f"Wrapped sum: 0x{total:04X}")
    print(f"Checksum:    0x{checksum:04X}")
    print(f"Receiver sum with checksum: 0x{verify:04X} (no error detected)")
    EOF
  stdin: ""
  output: |
    Wrapped sum: 0x4AC2
    Checksum:    0xB53D
    Receiver sum with checksum: 0xFFFF (no error detected)
  text: When adding `0xBBB5` and `0x8F0C`, the 17th-bit overflow wraps around and adds `1` to the lowest bit (`0x4AC2`). Inverting every bit yields checksum `0xB53D`; at the receiver, adding the data sum and checksum yields `0xFFFF`. [src:rfc-768] [src:kurose-ross-ch3]
```

## Trace

```quarry-trace
caption: Trace two clients reaching the same web server and unconnected DNS server on one host [src:kurose-ross-ch3]
columns:
- Arriving packet
- Protocol
- Demux key & target socket
rows:
- cells:
  - '`198.51.100.4:51200 -> 203.0.113.10:53`'
  - UDP
  - Key `(203.0.113.10, 53)` -> shared DNS socket
  text: An unconnected UDP socket matches destination IP and port; the source port stays in the header for the reply. [src:kurose-ross-ch3]
- cells:
  - '`198.51.100.9:60011 -> 203.0.113.10:53`'
  - UDP
  - Key `(203.0.113.10, 53)` -> same shared DNS socket
  text: Both clients' DNS queries arrive at the same unconnected UDP socket. [src:kurose-ross-ch3]
- cells:
  - '`198.51.100.4:51201 -> 203.0.113.10:443`'
  - TCP
  - "4-tuple -> Client A connected socket"
  text: TCP matches all four fields so Client A's byte stream stays isolated. [src:kurose-ross-ch3]
- cells:
  - '`198.51.100.9:51201 -> 203.0.113.10:443`'
  - TCP
  - "4-tuple -> Client B connected socket"
  text: Even identical client port `51201` maps to a separate socket because the source IPs differ. [src:kurose-ross-ch3]
```

## The trap

Do not treat the 16-bit UDP checksum as cryptographically strong or able to catch every error: two complementary bit flips in the same bit column of different 16-bit words cancel out and still sum to `0xFFFF`. Also note that in IPv4 a UDP checksum of `0x0000` means checksum disabled, whereas in IPv6 the UDP checksum is mandatory. [src:rfc-768] [src:peterson-davie-udp]

## Quick checks

```quarry-quick
- id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp/udp-header-overhead
  q: How many bytes is a UDP header, and which four fields does it contain?
  a: "8 bytes: source port, destination port, length, and checksum (2 bytes each)."
  why: UDP omits sequence numbers, acknowledgment numbers, flags, and flow windows, leaving only four 16-bit fields.
  cite: rfc-768
- id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp/udp-vs-tcp-demux
  q: Two clients with different source IP addresses both send packets from source port `50000` to the same destination IP and port `443` on one server. How does TCP keep their streams separate?
  a: TCP demultiplexes by the full 4-tuple `(src IP, src port, dst IP, dst port)`, and the clients have distinct source IPs.
  why: Each accepted TCP connection binds to a unique 4-tuple, so matching source ports from different hosts never collide.
  cite: kurose-ross-ch3
- id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp/checksum-carry-wrap
  q: When computing a 16-bit one's-complement checksum, what happens if adding two 16-bit words produces a carry out of the most significant bit?
  a: The carry bit wraps around and is added to the least significant bit before taking the bitwise one's complement.
  why: End-around carry makes one's-complement addition associative and independent of byte order.
  cite: peterson-davie-udp
```
