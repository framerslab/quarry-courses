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
  - id: kurose-ross-dayinlife
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): 6.7 Retrospective: A Day in the Life of a Web Page Request'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
  - id: wireshark-ug
    publisher: Wireshark Foundation
    title: 'Wireshark User''s Guide: Capturing Live Network Data and Display Filters'
    url: https://www.wireshark.org/docs/wsug_html_chunked/
    accessed: "2026-12-09"
    license: GPL-2.0
  - id: comptia-netplus
    publisher: CompTIA
    title: 'CompTIA Network+ (N10-009): Network Troubleshooting Methodology'
    url: https://www.comptia.org/en-us/certifications/network/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Wireshark and network diagnostics

## In plain words

Loading one cold HTTPS web page over IPv4 and TCP stitches every layer together in sequence: **DHCP** configures the host, **ARP** finds the gateway's MAC, **DNS** resolves the server's IP, **TCP** opens a 3-way handshake, **TLS 1.3** negotiates encrypted keys, and **HTTP** fetches the page (IPv6 uses Neighbor Discovery instead of ARP, and HTTP/3 uses QUIC over UDP with integrated TLS 1.3). Isolating failures across those layers relies on terminal tools (`ping`, `traceroute`, `dig`, and `tcpdump`) and layered packet captures in **Wireshark**. [src:kurose-ross-dayinlife] [src:wireshark-ug]

Structured troubleshooting narrows a broad 'the site is down' symptom by testing one layer at a time. Check Layer 3 reachability and RTT jitter with `ping`, inspect responding intermediate router hops with `traceroute` (or `mtr`), test DNS (an application-layer protocol) separately from IP routing with `dig host` (which queries your system's configured resolver) versus `dig @1.1.1.1 host` (where `@1.1.1.1` sends the query to an alternate resolver), and inspect packet headers directly with `tcpdump` or Wireshark. Piping text summaries from `tcpdump` or `dig` through standard Unix text filters like `grep`, `sort`, and `uniq -c` turns raw diagnostic output into structured incident summaries. [src:wireshark-ug] [src:comptia-netplus]

In **Wireshark**, capture filters (BPF syntax such as `port 53 or (host 93.184.215.14 and tcp port 443)`, shared with `tcpdump`) restrict which packets are recorded to disk, while **display filters** (`dns`, `tcp.flags.syn == 1`, `tcp.analysis.retransmission`, `tls.handshake`) slice an existing `.pcap` capture interactively. Each frame expands from outer Layer 2 Ethernet header down to IP, TCP, and TLS/HTTP, providing packet-level evidence: repeated unanswered `SYN` retries show the client received no reply (which can occur when packets are dropped, a silent firewall filters them, or the destination is offline), an immediate `RST, ACK` shows the connection was actively refused (by a closed port on the destination or a firewall sending RST), and bursts of `Dup ACK` + `Retransmission` indicate packet loss or congestion along the path. [src:wireshark-ug]

## Picture

```quarry-visual
caption: One possible cold HTTPS load over IPv4 and TCP progressing through ARP/DNS, TCP, TLS 1.3, and HTTP (IPv6 uses Neighbor Discovery instead of ARP, and HTTP/3 uses QUIC over UDP with integrated TLS 1.3). [src:kurose-ross-dayinlife]
alt: 'Four connected stage tiles for an HTTPS web request: 1. ARP & DNS finds gateway MAC and server IP; 2. TCP 3-Way completes SYN, SYN-ACK, ACK; 3. TLS 1.3 negotiates keys and validates the certificate; 4. HTTP GET receives the 200 OK payload. [src:kurose-ross-dayinlife]'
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
  alt: 'Four connected stage tiles for an HTTPS web request: 1. ARP & DNS finds gateway MAC and server IP; 2. TCP 3-Way completes SYN, SYN-ACK, ACK; 3. TLS 1.3 negotiates keys and validates the certificate; 4. HTTP GET receives the 200 OK payload. [src:kurose-ross-dayinlife]'
```

![Four connected stage tiles for an HTTPS web request: 1. ARP & DNS finds gateway MAC and server IP; 2. TCP 3-Way completes SYN, SYN-ACK, ACK; 3. TLS 1.3 negotiates keys and validates the certificate; 4. HTTP GET receives the 200 OK payload.](./assets/diagrams/wireshark-and-network-diagnostics-picture-1.svg)

## Why it works

Packet captures record raw frames on a local interface, exposing unencrypted Ethernet, ARP, IP, DNS, TCP, and unencrypted TLS handshake headers for inspection. [src:wireshark-ug] Diagnostic tools inspect distinct protocol layers separately: `ping` sends ICMP echo probes, `traceroute` sends incremental-TTL probes, `dig` sends DNS queries, and `tcpdump` records interface packets. [src:comptia-netplus]

## The rule

Diagnose network failures layer by layer: check link/gateway (`ip neigh`, `ping`), inspect responding L3 hops (`traceroute`), test DNS (`dig`), and examine wire headers (`tcpdump` / Wireshark display filters) to distinguish silent timeouts, active port refusals, TLS errors, and retransmissions. [src:wireshark-ug] [src:comptia-netplus]

## How to do it

1. Check local link and gateway state with `ip neigh`, test Layer 3 IP reachability and RTT with `ping -c 4 93.184.215.14`, and inspect responding intermediate hops with `traceroute -n 93.184.215.14`. [src:comptia-netplus]
2. Test DNS separately from IP routing by running `dig +short example.org` (which queries your configured resolver) and `dig @1.1.1.1 +short example.org` (where `@1.1.1.1` sends the query to an alternate resolver to compare results). [src:comptia-netplus]
3. Start capturing DNS and HTTPS traffic to disk with `tcpdump -nni any 'port 53 or (host 93.184.215.14 and tcp port 443)' -w capture.pcap` (replacing `93.184.215.14` with the IP returned by `dig` if different), then in a second terminal trigger traffic by repeating `dig +short example.org` and running `curl -sI https://example.org` before stopping `tcpdump` with Ctrl+C; omit `-w capture.pcap` and add `-l` (`tcpdump -nni any -l 'port 53 or (host 93.184.215.14 and tcp port 443)'`) when piping live text summaries through `grep` or `sort | uniq -c`. [src:wireshark-ug]
4. Open `capture.pcap` in Wireshark and apply display filters (`dns`, `tcp.flags.syn == 1`, `tcp.flags.reset == 1`, or `tcp.analysis.retransmission`) to inspect each protocol layer separately. [src:wireshark-ug]

## Worked example

```quarry-example
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/tcpdump-and-triage-walkthrough
  title: Parse a captured tcpdump TCP handshake and payload summary
  code: |-
    python3 - <<'EOF'
    import re

    trace = """
    12:00:01.001 IP 192.168.1.10.52104 > 93.184.215.14.443: Flags [S], seq 1000, win 65535, length 0
    12:00:01.021 IP 93.184.215.14.443 > 192.168.1.10.52104: Flags [S.], seq 5000, ack 1, win 65160, length 0
    12:00:01.021 IP 192.168.1.10.52104 > 93.184.215.14.443: Flags [.], ack 1, win 65535, length 0
    12:00:01.022 IP 192.168.1.10.52104 > 93.184.215.14.443: Flags [P.], seq 1:518, ack 1, length 517
    """.strip().splitlines()

    def ts_ms(line):
        _, _, sec = line.split()[0].split(":")
        return round(float(sec) * 1000)

    syn_synack_ms = ts_ms(trace[1]) - ts_ms(trace[0])
    p4_len = int(re.search(r"length (\d+)", trace[3]).group(1))
    print(f"SYN to SYN-ACK interval: {syn_synack_ms} ms")
    print(f"Packet 4 TCP payload length: {p4_len} bytes")
    EOF
  stdin: ""
  output: |
    SYN to SYN-ACK interval: 20 ms
    Packet 4 TCP payload length: 517 bytes
  text: The captured timestamps give a `20 ms` interval between `[S]` (`SYN`, `.001`) and `[S.]` (`SYN-ACK`, `.021`), and the fourth packet (`[P.]`) carries `517` bytes of TCP payload. Note that default `tcpdump` output prints relative sequence and acknowledgment numbers after the handshake begins (`seq 1:518, ack 1`), and TCP flags plus payload length alone cannot identify a TLS 1.3 `ClientHello` without inspecting payload bytes; passing `-nn` avoids reverse DNS and port-name lookups during capture. [src:wireshark-ug]
```

## Trace

```quarry-trace
caption: Example trace of six protocols in five numbered stages (with TLS 1.3 and HTTP/2 grouped in stage 5) for a cold HTTPS request over IPv4 and TCP; a fresh request can reuse an existing DHCP lease, neighbor entry, or DNS result [src:kurose-ross-dayinlife]
columns:
- Stage
- Protocol
- Observed packet in Wireshark
rows:
- cells:
  - "1. Host setup"
  - DHCP (UDP 68/67)
  - DORA assigns `192.168.1.10/24`, gateway `.1`, DNS `.1`
  text: Skipped when a valid lease is already active on the interface. [src:kurose-ross-dayinlife]
- cells:
  - "2. Local gateway MAC"
  - ARP (EtherType `0x0806`)
  - Broadcast asks for `192.168.1.1`; gateway replies with its MAC
  text: Skipped if the gateway MAC is already cached in the host's neighbor table. [src:kurose-ross-dayinlife]
- cells:
  - "3. Name lookup"
  - DNS (UDP 53)
  - Query `A example.org` -> returns `93.184.215.14`
  text: Resolver answers from cache or walks Root -> `.org` -> Authoritative. [src:kurose-ross-dayinlife]
- cells:
  - "4. Transport setup"
  - TCP (port 443)
  - '`SYN` -> `SYN-ACK` -> `ACK` (1 RTT)'
  text: Establishes reliable full-duplex byte stream and negotiates MSS and window scale. [src:kurose-ross-dayinlife]
- cells:
  - "5. Security & HTTP"
  - TLS 1.3 + HTTP/2
  - '`ClientHello` -> `ServerHello` -> encrypted handshake (`Certificate`, `Finished`) -> encrypted HTTP/2 request and response frames'
  text: Without session keys, Wireshark typically labels encrypted TLS 1.3 records `Application Data` once encryption starts after `ServerHello`, including records carrying encrypted handshake messages (`Certificate`, `Finished`) and HTTP/2 frames. [src:wireshark-ug]
```

## The trap

Do not mistake a `traceroute` row of `* * *` in the middle of a working path for a broken network. Many core routers rate-limit or suppress ICMP Time Exceeded replies while still forwarding normal transit traffic fine; if later hops and the final destination respond cleanly, the `* * *` hop is ignoring ICMP probes. Also never confuse Wireshark **capture filters** (BPF: `tcp port 443`) with **display filters** (`tcp.port == 443`), which use completely different syntax. [src:wireshark-ug] [src:comptia-netplus]

## Quick checks

```quarry-quick
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/syn-retries-vs-rst
  q: In a `tcpdump` capture, your client sends `SYN` to port 443 and immediately receives a `RST, ACK` back. What does that indicate compared with silent `SYN` retransmissions?
  a: An immediate `RST, ACK` shows the connection was actively refused (by a closed port on the destination host or a firewall sending RST); silent `SYN` retries show the client received no reply (which can result from a packet drop, a silent firewall, or an offline/unresponsive destination).
  why: Either the target TCP stack (when no process listens on that port) or an inline firewall configured to reject can emit `RST, ACK`, whereas complete silence alone cannot distinguish an intermediate drop from an offline or unresponsive host.
  cite: wireshark-ug
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/isolate-dns-vs-ip
  q: '`ping 93.184.215.14` succeeds with 18 ms RTT, yet `curl https://example.org` fails immediately with ''Could not resolve host''. Which layer and tool should you check next?'
  a: 'DNS at the application layer: run `dig example.org` and `dig @1.1.1.1 example.org` to test your configured resolver versus an alternate resolver.'
  why: Succeeding on the raw IP shows Layers 1 to 3 routing and ARP are working; failing only on the domain name isolates the fault to DNS.
  cite: comptia-netplus
- id: computer-networking/link-layer-security-and-diagnostics/wireshark-and-network-diagnostics/capture-vs-display-filter
  q: In Wireshark, what is the difference between `tcp port 443` and `tcp.port == 443`?
  a: '`tcp port 443` is a BPF **capture filter** restricting what gets recorded from the NIC, while `tcp.port == 443` is a **display filter** selecting packets to view inside an already captured trace.'
  why: Capture filters run in libpcap/BPF before saving bytes to disk, whereas display filters use Wireshark's full protocol dissector syntax.
  cite: wireshark-ug
```
