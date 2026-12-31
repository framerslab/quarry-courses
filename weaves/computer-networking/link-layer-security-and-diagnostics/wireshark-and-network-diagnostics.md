---
id: "3184f5f0-8345-5054-8460-b13ee3cea8f7"
slug: wireshark-and-network-diagnostics
title: Wireshark and network diagnostics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-page-load
    publisher: Mozilla
    title: 'MDN Web Docs: Populating the page: how browsers work'
    url: https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
    section: Navigation
  - id: dordal-companions
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 10 IPv4 Companion Protocols'
    url: https://intronetworks.cs.luc.edu/current2/html/ipv4companions.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
  - id: dordal-utilities
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 1 An Overview of Networks'
    url: https://intronetworks.cs.luc.edu/current2/html/intro.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "1.3 Packets; 1.10 IP - Internet Protocol; 1.14 Some Useful Utilities; 1.15 IETF and OSI"
  - id: rfc-1122
    publisher: IETF
    title: 'RFC 1122: Requirements for Internet Hosts -- Communication Layers'
    url: https://www.rfc-editor.org/rfc/rfc1122.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1.1.3 Internet Protocol Suite"
  - id: peterson-davie-ip
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 3.3 Internet (IP)'
    url: https://book.systemsapproach.org/internetworking/basic-ip.html
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: "3.3.6 Address Translation (ARP)"
  - id: peterson-davie-tcpcc
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 6.3 TCP Congestion Control'
    url: https://book.systemsapproach.org/congestion/tcpcc.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "6.3.3 Fast Retransmit and Fast Recovery"
  - id: rfc-2131
    publisher: IETF
    title: 'RFC 2131: Dynamic Host Configuration Protocol'
    url: https://www.rfc-editor.org/rfc/rfc2131.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "3.2 Client-server interaction - reusing a previously allocated network address"
  - id: rfc-9293
    publisher: IETF
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
  - id: rfc-7323
    publisher: IETF
    title: 'RFC 7323: TCP Extensions for High Performance'
    url: https://www.rfc-editor.org/rfc/rfc7323.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1.3. Using TCP options"
  - id: rfc-8446
    publisher: IETF
    title: 'RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3'
    url: https://www.rfc-editor.org/rfc/rfc8446.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "5.2. Record Payload Protection"
  - id: rfc-9114
    publisher: IETF
    title: 'RFC 9114: HTTP/3'
    url: https://www.rfc-editor.org/rfc/rfc9114.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
  - id: wireshark-ug
    publisher: Wireshark Foundation
    title: 'Wireshark User''s Guide: 6.3. Filtering Packets While Viewing'
    url: https://www.wireshark.org/docs/wsug_html_chunked/ChWorkDisplayFilterSection.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: wireshark-packet-details
    publisher: Wireshark Foundation
    title: 'Wireshark User''s Guide: 3.19. The "Packet Details" Pane'
    url: https://www.wireshark.org/docs/wsug_html_chunked/ChUsePacketDetailsPaneSection.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: wireshark-capture-filters
    publisher: Wireshark Foundation
    title: 'Wireshark Wiki: CaptureFilters'
    url: https://wiki.wireshark.org/CaptureFilters
    accessed: "2026-12-24"
    license: All rights reserved
  - id: wireshark-capture-options
    publisher: Wireshark Foundation
    title: 'Wireshark User''s Guide: 4.5. The "Capture Options" Dialog Box'
    url: https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureOptions.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: wireshark-tcp-fields
    publisher: Wireshark Foundation
    title: 'Display Filter Reference: Transmission Control Protocol'
    url: https://www.wireshark.org/docs/dfref/t/tcp.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: wireshark-tls-fields
    publisher: Wireshark Foundation
    title: 'Display Filter Reference: Transport Layer Security'
    url: https://www.wireshark.org/docs/dfref/t/tls.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: tcpdump-man
    publisher: The Tcpdump Group
    title: tcpdump(1) man page
    url: https://www.tcpdump.org/manpages/tcpdump.1.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: ping-man
    publisher: iputils project (man7.org)
    title: 'ping(8): send ICMP ECHO_REQUEST to network hosts'
    url: https://man7.org/linux/man-pages/man8/ping.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: traceroute-man
    publisher: Traceroute for Linux (man7.org)
    title: 'traceroute(8): print the route packets trace to network host'
    url: https://man7.org/linux/man-pages/man8/traceroute.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: steenbergen-traceroute
    publisher: NANOG
    title: A Practical Guide to (Correctly) Troubleshooting with Traceroute
    url: https://storage.googleapis.com/site-media-prod/meetings/NANOG80/2259/20201020_Steenbergen_Troubleshooting_With_Traceroute_v1.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Prioritization and Rate Limiting
  - id: nmap-syn-scan
    publisher: Nmap Software LLC
    title: 'Nmap Network Scanning: TCP SYN (Stealth) Scan (-sS)'
    url: https://nmap.org/book/synscan.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: iptables-extensions-man
    publisher: Netfilter project (man7.org)
    title: 'iptables-extensions(8): list of extensions in the standard iptables distribution'
    url: https://man7.org/linux/man-pages/man8/iptables-extensions.8.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: REJECT (IPv4-specific)
---

# Wireshark and network diagnostics

## In plain words

Loading one cold HTTPS web page over IPv4 and TCP stitches every layer together in sequence: **DHCP** configures the host, **ARP** finds the gateway's MAC, **DNS** resolves the server's IP, **TCP** opens a 3-way handshake, **TLS 1.3** agrees on encryption keys, and **HTTP** fetches the page (IPv6 uses Neighbor Discovery instead of ARP, and HTTP/3 uses QUIC over UDP with integrated TLS 1.3). [src:dordal-companions] [src:mdn-page-load] [src:rfc-9114] Isolating failures across those layers relies on terminal tools (`ping`, `traceroute`, `dig`, and `tcpdump`) and layered packet captures in **Wireshark**. [src:dordal-utilities]

Structured troubleshooting narrows a broad 'the site is down' symptom by testing one layer at a time. Check Layer 3 reachability and RTT jitter with `ping`, inspect responding intermediate router hops with `traceroute` (or `mtr`) [src:ping-man] [src:dordal-utilities], test DNS (an application-layer protocol) [src:rfc-1122] separately from IP routing with `dig host` (which queries your system's configured resolver) versus `dig @1.1.1.1 host` (where `@1.1.1.1` sends the query to an alternate resolver), and inspect packet headers directly with `tcpdump` or Wireshark. [src:dordal-companions] [src:dordal-utilities]

In **Wireshark**, capture filters (BPF syntax such as `port 53 or (host 93.184.215.14 and tcp port 443)`, shared with `tcpdump`) restrict which packets are recorded to disk [src:wireshark-capture-filters] [src:wireshark-capture-options], while **display filters** (`dns`, `tcp.flags.syn == 1`, `tcp.analysis.retransmission`, `tls.handshake`) slice an existing `.pcap` capture interactively. [src:wireshark-ug] [src:wireshark-tcp-fields] [src:wireshark-tls-fields] A captured packet expands layer by layer: an HTTPS packet from an Ethernet interface shows its Ethernet header, then IP, TCP, and TLS [src:wireshark-packet-details] [src:dordal-utilities], providing packet-level evidence: repeated unanswered `SYN` retries show the client received no reply (which can occur when packets are dropped, a silent firewall filters them, or the destination is offline), an immediate `RST, ACK` shows the connection was actively refused (by a closed port on the destination or a firewall sending RST), and bursts of `Dup ACK` + `Retransmission` usually point to packet loss, often from congestion, although strong reordering can look the same. [src:nmap-syn-scan] [src:iptables-extensions-man] [src:peterson-davie-tcpcc]

## Picture

```quarry-visual
caption: One possible cold HTTPS load over IPv4 and TCP progressing through ARP/DNS, TCP, TLS 1.3, and HTTP (IPv6 uses Neighbor Discovery instead of ARP, and HTTP/3 uses QUIC over UDP with integrated TLS 1.3). [src:dordal-companions] [src:mdn-page-load] [src:rfc-9114]
alt: 'Four connected stage tiles for an HTTPS web request: 1. ARP & DNS finds gateway MAC and server IP; 2. TCP 3-Way completes SYN, SYN-ACK, ACK; 3. TLS 1.3 negotiates keys and validates the certificate; 4. HTTP GET receives the 200 OK payload.'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. ARP & DNS"
      - Find GW + IP
    - - "2. TCP 3-Way"
      - SYN/SYN-ACK/ACK
    - - "3. TLS 1.3"
      - Keys + Cert OK
    - - "4. HTTP GET"
      - "200 OK payload"
  alt: 'Four connected stage tiles for an HTTPS web request: 1. ARP & DNS finds gateway MAC and server IP; 2. TCP 3-Way completes SYN, SYN-ACK, ACK; 3. TLS 1.3 negotiates keys and validates the certificate; 4. HTTP GET receives the 200 OK payload.'
```

![Four connected stage tiles for an HTTPS web request: 1. ARP & DNS finds gateway MAC and server IP; 2. TCP 3-Way completes SYN, SYN-ACK, ACK; 3. TLS 1.3 negotiates keys and validates the certificate; 4. HTTP GET receives the 200 OK payload.](./assets/diagrams/wireshark-and-network-diagnostics-picture-1.svg)

## Why it works

Packet captures record raw frames on a local interface, exposing unencrypted Ethernet, ARP, IP, DNS, TCP, and unencrypted TLS handshake headers for inspection. [src:tcpdump-man] [src:wireshark-packet-details] [src:rfc-8446] Diagnostic tools inspect distinct protocol layers separately: `ping` sends ICMP echo probes, `traceroute` sends incremental-TTL probes, `dig` sends DNS queries, and `tcpdump` records interface packets. [src:dordal-companions] [src:ping-man] [src:tcpdump-man]

## The rule

Diagnose network failures layer by layer: check link/gateway (`ip neigh`, `ping`), inspect responding L3 hops (`traceroute`), test DNS (`dig`), and examine wire headers (`tcpdump` / Wireshark display filters) [src:dordal-utilities] [src:dordal-companions] to distinguish silent timeouts, active port refusals, TLS errors, and retransmissions. [src:nmap-syn-scan] [src:wireshark-tls-fields] [src:wireshark-tcp-fields]

## How to do it

1. Check local link and gateway state with `ip neigh`, test Layer 3 IP reachability and RTT with `ping -c 4 93.184.215.14`, and inspect responding intermediate hops with `traceroute -n 93.184.215.14` (put the address of your own server in place of this sample one). [src:dordal-companions] [src:ping-man] [src:traceroute-man]
2. Compare the full answers of `dig example.org` and `dig @1.1.1.1 example.org`. A `status` of `NOERROR` or `NXDOMAIN` is a reply, a timeout is none. If only your own resolver stays silent, look at its settings; if both do, check whether DNS traffic gets through at all. [src:dordal-companions]
3. Capturing usually needs root rights. Record DNS and HTTPS traffic with `sudo tcpdump -Z "$USER" -nni eth0 'port 53 or (host 93.184.215.14 and tcp port 443)' -w capture.pcap`. Put your own interface in place of `eth0` and an address that `dig example.org A` returns in place of `93.184.215.14`; `-Z "$USER"` writes the file under your own account. [src:tcpdump-man]
4. In a second terminal, make some traffic with `dig @1.1.1.1 +short example.org` and `curl -sI --resolve example.org:443:93.184.215.14 https://example.org`, with the address of your filter in place of `93.184.215.14` here too, so that `curl` connects to that same address. Then stop `tcpdump` with `Ctrl+C`. [src:tcpdump-man]
5. Open `capture.pcap` in Wireshark and apply one display filter at a time: `dns` shows the lookups, `tcp.flags.syn == 1` the openings, `tcp.flags.reset == 1` the resets, and `tcp.analysis.retransmission` the segments that Wireshark takes for retransmissions. [src:wireshark-ug] [src:wireshark-tcp-fields]

## Worked example

```quarry-example
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/tcpdump-and-triage-walkthrough
  title: Parse a captured tcpdump TCP handshake and payload summary
  code: |-
    python3 - <<'EOF'
    import re

    trace = """
    12:00:01.001 IP 192.168.1.10.52104 > 93.184.215.14.443: Flags [S], seq 1000, win 65535, length 0
    12:00:01.021 IP 93.184.215.14.443 > 192.168.1.10.52104: Flags [S.], seq 5000, ack 1001, win 65160, length 0
    12:00:01.021 IP 192.168.1.10.52104 > 93.184.215.14.443: Flags [.], ack 1, win 65535, length 0
    12:00:01.022 IP 192.168.1.10.52104 > 93.184.215.14.443: Flags [P.], seq 1:518, ack 1, win 65535, length 517
    """.strip().splitlines()

    def ts_ms(line):
        h, m, sec = line.split()[0].split(":")
        return round((int(h) * 3600 + int(m) * 60 + float(sec)) * 1000)

    syn_synack_ms = ts_ms(trace[1]) - ts_ms(trace[0])
    p4_len = int(re.search(r"length (\d+)", trace[3]).group(1))
    print(f"SYN to SYN-ACK interval: {syn_synack_ms} ms")
    print(f"Packet 4 TCP payload length: {p4_len} bytes")
    EOF
  stdin: ""
  output: |
    SYN to SYN-ACK interval: 20 ms
    Packet 4 TCP payload length: 517 bytes
  text: The captured timestamps give a `20 ms` interval between `[S]` (`SYN`, `.001`) and `[S.]` (`SYN-ACK`, `.021`), and the fourth packet (`[P.]`) carries `517` bytes of TCP payload. Note that default `tcpdump` output prints absolute numbers for the `SYN` and `SYN-ACK` and relative ones after them (`seq 1:518, ack 1`), and TCP flags plus payload length alone cannot identify a TLS 1.3 `ClientHello` without inspecting payload bytes; passing `-nn` avoids reverse DNS and port-name lookups during capture. [src:tcpdump-man]
```

## Trace

```quarry-trace
caption: Example trace of six protocols in five numbered stages (with TLS 1.3 and HTTP/2 grouped in stage 5) for a cold HTTPS request over IPv4 and TCP; a fresh request can reuse an existing DHCP lease, neighbor entry, or DNS result [src:rfc-2131] [src:peterson-davie-ip] [src:mdn-page-load]
columns:
- Stage
- Protocol
- Observed packet in Wireshark
rows:
- cells:
  - "1. Host setup"
  - DHCP (UDP 68/67)
  - DORA assigns `192.168.1.10/24`, gateway `.1`, DNS `.1`
  text: Skipped when a valid lease is already active on the interface. [src:rfc-2131]
- cells:
  - "2. Local gateway MAC"
  - ARP (EtherType `0x0806`)
  - Broadcast asks for `192.168.1.1`; gateway replies with its MAC
  text: Skipped if the gateway MAC is already cached in the host's neighbor table. [src:peterson-davie-ip]
- cells:
  - "3. Name lookup"
  - DNS (UDP 53)
  - Query `A example.org` -> returns `93.184.215.14`
  text: Resolver answers from cache or walks Root -> `.org` -> Authoritative. [src:dordal-companions]
- cells:
  - "4. Transport setup"
  - TCP (port 443)
  - '`SYN` -> `SYN-ACK` -> `ACK` (1 RTT)'
  text: Establishes reliable full-duplex byte stream while each side announces the largest segment it accepts (MSS) and its window scale. [src:rfc-9293] [src:rfc-7323]
- cells:
  - "5. Security & HTTP"
  - TLS 1.3 + HTTP/2
  - '`ClientHello` -> `ServerHello` -> encrypted server handshake (`EncryptedExtensions`, `Certificate`, `CertificateVerify`, `Finished`) -> the client''s encrypted `Finished` -> encrypted HTTP/2 request and response frames'
  text: Without session keys, Wireshark typically labels encrypted TLS 1.3 records `Application Data` once encryption starts after `ServerHello`, including records carrying encrypted handshake messages (`Certificate`, `Finished`) and HTTP/2 frames. [src:rfc-8446] [src:wireshark-tls-fields]
```

## The trap

Do not mistake a `traceroute` row of `* * *` in the middle of a working path for a broken network. It means only that no reply from that hop came back in time. Many core routers rate-limit or suppress ICMP Time Exceeded replies while still forwarding transit traffic, so when later hops and the destination respond, the path itself is passing traffic. [src:dordal-companions] [src:steenbergen-traceroute] Also never confuse Wireshark **capture filters** (BPF: `tcp port 443`) with **display filters** (`tcp.port == 443`), which use completely different syntax. [src:wireshark-capture-filters] [src:wireshark-ug] [src:wireshark-capture-options]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/syn-retries-vs-rst
  q: In a `tcpdump` capture, your client sends `SYN` to port 443 and immediately receives a `RST, ACK` back. What does that indicate compared with silent `SYN` retransmissions?
  a: An immediate `RST, ACK` shows the connection was actively refused (by a closed port on the destination host or a firewall sending RST); silent `SYN` retries show the client received no reply (which can result from a packet drop, a silent firewall, or an offline/unresponsive destination).
  why: Either the target TCP stack (when no process listens on that port) or an inline firewall configured to reject can emit `RST, ACK`, whereas complete silence alone cannot distinguish an intermediate drop from an offline or unresponsive host.
  cite: nmap-syn-scan
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/isolate-dns-vs-ip
  q: '`ping 93.184.215.14` succeeds with 18 ms RTT, yet `curl https://example.org` fails immediately with ''Could not resolve host''. Which layer and tool should you check next?'
  a: 'Name resolution: run `dig example.org` and `dig @1.1.1.1 example.org` to test your configured DNS resolver versus an alternate one.'
  why: A reply from the raw IP shows that packets reach that address; failing only on the domain name points to name resolution.
  cite: dordal-companions
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/capture-vs-display-filter
  q: In Wireshark, what is the difference between `tcp port 443` and `tcp.port == 443`?
  a: '`tcp port 443` is a BPF **capture filter** restricting what gets recorded from the NIC, while `tcp.port == 443` is a **display filter** selecting packets to view inside an already captured trace.'
  why: Capture filters run in libpcap/BPF before saving bytes to disk, whereas display filters use Wireshark's full protocol dissector syntax.
  cite: wireshark-ug
```
