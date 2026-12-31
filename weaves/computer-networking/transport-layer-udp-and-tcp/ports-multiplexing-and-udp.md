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
  - id: peterson-davie-tcp
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 5.2 Reliable Byte Stream (TCP)'
    url: https://book.systemsapproach.org/e2e/tcp.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "5.2.2 Segment Format"
  - id: peterson-davie-error
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.4 Error Detection'
    url: https://book.systemsapproach.org/direct/error.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "2.4.1 Internet Checksum Algorithm"
  - id: dordal-udp
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 16 UDP Transport'
    url: https://intronetworks.cs.luc.edu/current2/html/udp.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "16.1 User Datagram Protocol - UDP"
  - id: dordal-tcp
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 17 TCP Transport Basics'
    url: https://intronetworks.cs.luc.edu/current2/html/tcpA.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
  - id: rfc-1071
    publisher: IETF
    title: 'RFC 1071: Computing the Internet Checksum'
    url: https://www.rfc-editor.org/rfc/rfc1071.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1. Introduction; 2. Calculating the Checksum"
  - id: rfc-6056
    publisher: IETF
    title: 'RFC 6056: Recommendations for Transport-Protocol Port Randomization'
    url: https://www.rfc-editor.org/rfc/rfc6056.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2. Ephemeral Ports"
  - id: rfc-8085
    publisher: IETF
    title: 'RFC 8085: UDP Usage Guidelines'
    url: https://www.rfc-editor.org/rfc/rfc8085.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1. Introduction; 3.1. Congestion Control Guidelines; 3.4. Checksum Guidelines"
  - id: rfc-9110
    publisher: IETF
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "4.2. HTTP-Related URI Schemes"
  - id: rfc-9114
    publisher: IETF
    title: 'RFC 9114: HTTP/3'
    url: https://www.rfc-editor.org/rfc/rfc9114.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "1.2. Delegation to QUIC"
  - id: rfc-9293
    publisher: IETF
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "3.7.1. Maximum Segment Size Option"
  - id: rfc-5681
    publisher: IETF
    title: 'RFC 5681: TCP Congestion Control'
    url: https://www.rfc-editor.org/rfc/rfc5681.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "3.1. Slow Start and Congestion Avoidance"
  - id: aosa-nginx
    publisher: The Architecture of Open Source Applications
    title: 'The Architecture of Open Source Applications (Volume 2): nginx'
    url: https://aosabook.org/en/v2/nginx.html
    accessed: "2026-12-25"
    license: CC BY 3.0
    section: "14.1. Why Is High Concurrency Important?"
---

# Ports, multiplexing, and UDP

## In plain words

Transport protocols extend host-to-host IP delivery into **process-to-process** delivery using 16-bit **port numbers** (0 to 65535) for multiplexing and demultiplexing. [src:peterson-davie-udp] [src:rfc-6056] **UDP (User Datagram Protocol)** provides the thinnest transport layer above IP: an 8-byte header carrying source port, destination port, length, and a one's-complement checksum, trading reliability for zero handshake latency and full application control. [src:rfc-768] [src:peterson-davie-udp] [src:dordal-udp]

Operating systems distinguish sockets differently for UDP and TCP. An unconnected **UDP socket** is identified by a **2-tuple**, `(destination IP, destination port)`, so datagrams from different remote clients to port 53 at the same server address all land on the same socket (a connected UDP socket can also filter by source IP and source port). [src:peterson-davie-udp] [src:dordal-udp] A connected **TCP socket** is identified by a **4-tuple**, `(source IP, source port, destination IP, destination port)`, so a web server handles thousands of simultaneous connections on port 443 without mixing bytes. [src:peterson-davie-tcp] [src:aosa-nginx] [src:rfc-9110] Well-known ports span 0 to 1023 (DNS 53, HTTP 80, HTTPS 443), while clients pick temporary ephemeral ports. [src:rfc-6056] [src:peterson-davie-udp] [src:rfc-9110]

UDP performs no handshake, maintains no connection state, and enforces no built-in congestion control. [src:rfc-8085] [src:dordal-udp] To detect bit flips, UDP sums all 16-bit words across the header (with its checksum field counted as zero), the payload, and an IP pseudo-header using one's-complement addition (wrapping carry-out bits back into the least significant bit) and takes the bitwise inverse as the **checksum**. [src:peterson-davie-udp] [src:rfc-1071] DNS uses UDP mostly to spare itself the cost of setting up a connection. Live voice, video, and online games choose it because waiting for TCP retransmissions harms real-time interactivity. QUIC, which carries HTTP/3, runs over UDP and gains from the same freedom: lost data on one stream does not hold up the data of the others. [src:dordal-udp] [src:rfc-9114]

## Picture

```quarry-visual
caption: UDP keeps an 8-byte header and 2-tuple demultiplexing for unconnected sockets [src:rfc-768] [src:peterson-davie-udp]; TCP uses a 20+ byte header (20-byte base plus optional fields) and adds state, 4-tuple connected sockets, and cwnd. [src:rfc-9293] [src:peterson-davie-tcp] [src:rfc-5681]
alt: 'Comparison table with columns Property, UDP, and TCP across four rows: Header size (8 bytes vs 20+ bytes), Demux tuple (2-tuple vs 4-tuple, highlighted), Reliability (Best effort vs Retransmits), and Congestion (App managed vs Built-in cwnd).'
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
  alt: 'Comparison table with columns Property, UDP, and TCP across four rows: Header size (8 bytes vs 20+ bytes), Demux tuple (2-tuple vs 4-tuple, highlighted), Reliability (Best effort vs Retransmits), and Congestion (App managed vs Built-in cwnd).'
```

![Comparison table with columns Property, UDP, and TCP across four rows: Header size (8 bytes vs 20+ bytes), Demux tuple (2-tuple vs 4-tuple, highlighted), Reliability (Best effort vs Retransmits), and Congestion (App managed vs Built-in cwnd).](./assets/diagrams/ports-multiplexing-and-udp-picture-1.svg)

## Why it works

Every application designer must pick a transport foundation: choosing TCP for interactive voice stalls playback behind stale packets, while choosing raw UDP for bulk file transfer forces you to build reliability and congestion control yourself. [src:dordal-udp] [src:rfc-8085] Knowing 2-tuple vs 4-tuple demultiplexing also explains why one server port can serve thousands of concurrent clients. [src:peterson-davie-udp] [src:peterson-davie-tcp] [src:aosa-nginx]

## The rule

Use port numbers to demultiplex packets to processes (an unconnected UDP socket matches the 2-tuple destination IP and port, while a connected UDP socket can also match source IP and port, and a connected TCP socket matches the 4-tuple) [src:peterson-davie-udp] [src:dordal-udp] [src:peterson-davie-tcp], compute UDP's 16-bit one's-complement checksum with wraparound carry to detect bit errors [src:rfc-1071] [src:peterson-davie-udp], and choose UDP when low latency or custom transport framing outweighs built-in retransmission. [src:dordal-udp]

## How to do it

1. Read the 16-bit source and destination ports in bytes 0 to 3 of the transport header and combine them with the IP addresses and the protocol to find the sending and receiving sockets. [src:rfc-768] [src:peterson-davie-udp]
2. When two packets carry the same destination address and port, compare the rest: at an unconnected UDP socket they arrive together, while for TCP a different source IP or source port means a different connection. [src:peterson-davie-udp] [src:dordal-udp] [src:peterson-davie-tcp]
3. Compute a 16-bit Internet checksum by adding 16-bit words in binary (the checksum field counts as zero, and an odd-length payload is padded with a zero byte for the sum), folding any 17th-bit carry back into bit 0, and inverting every bit. UDP sends a result of `0x0000` as `0xFFFF`. [src:rfc-1071] [src:rfc-768]
4. Verify a received datagram that carries a checksum (the field is not `0x0000`) by summing all 16-bit words together with the checksum field; an uncorrupted segment yields all 1s (`0xFFFF`). [src:rfc-1071]

## Worked example

```quarry-example
- id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp/udp-checksum-walkthrough
  title: Compute and verify a 16-bit one's-complement checksum over three sample words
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
  text: When adding `0xBBB5` and `0x8F0C`, the 17th-bit overflow wraps around and adds `1` to the lowest bit (`0x4AC2`). Inverting every bit yields checksum `0xB53D`; at the receiver, adding the data sum and checksum yields `0xFFFF`. The three words show only the arithmetic; a real UDP checksum also covers the pseudo-header, the UDP header, and the payload. [src:rfc-1071]
```

## Trace

```quarry-trace
caption: Trace two clients reaching the same web server and unconnected DNS server on one host
columns:
- Arriving packet
- Protocol
- Demux key & target socket
rows:
- cells:
  - '`198.51.100.4:51200 -> 203.0.113.10:53`'
  - UDP
  - Key `(203.0.113.10, 53)` -> shared DNS socket
  text: An unconnected UDP socket matches destination IP and port; the source port stays in the header for the reply. [src:peterson-davie-udp]
- cells:
  - '`198.51.100.9:60011 -> 203.0.113.10:53`'
  - UDP
  - Key `(203.0.113.10, 53)` -> same shared DNS socket
  text: Both clients' DNS queries arrive at the same unconnected UDP socket. [src:peterson-davie-udp] [src:dordal-udp]
- cells:
  - '`198.51.100.4:51201 -> 203.0.113.10:443`'
  - TCP
  - "4-tuple -> Client A connected socket"
  text: TCP matches all four fields so Client A's byte stream stays isolated. [src:peterson-davie-tcp] [src:dordal-tcp]
- cells:
  - '`198.51.100.9:51201 -> 203.0.113.10:443`'
  - TCP
  - "4-tuple -> Client B connected socket"
  text: Even identical client port `51201` maps to a separate socket because the source IPs differ. [src:peterson-davie-tcp] [src:dordal-tcp]
```

## The trap

Do not treat the 16-bit UDP checksum as cryptographically strong or able to catch every error: two complementary bit flips in the same bit column of different 16-bit words cancel out and still sum to `0xFFFF`. [src:rfc-8085] [src:peterson-davie-error] Also note that in IPv4 a UDP checksum of `0x0000` means checksum disabled, whereas in IPv6 the UDP checksum is mandatory (tunnel protocols may be allowed an exception). [src:rfc-8085]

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
  why: The source address stands in the IP header of each packet, so the server can sort the packets without asking the clients for an identifier.
  cite: peterson-davie-tcp
- id: computer-networking/transport-layer-udp-and-tcp/ports-multiplexing-and-udp/checksum-carry-wrap
  q: When computing a 16-bit one's-complement checksum, what happens if adding two 16-bit words produces a carry out of the most significant bit?
  a: The carry bit wraps around and is added to the least significant bit before taking the bitwise one's complement.
  why: With end-around carry the words can be added in any order, and machines of either byte order get a sum that is right for them.
  cite: rfc-1071
```
