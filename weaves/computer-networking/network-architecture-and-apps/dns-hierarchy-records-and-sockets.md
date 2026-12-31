---
id: "5b381776-29e2-5505-b8b0-a2d0f25bf2a6"
slug: dns-hierarchy-records-and-sockets
title: DNS hierarchy, records, and sockets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-1035
    publisher: IETF
    title: 'RFC 1035: Domain Names: Implementation and Specification'
    url: https://www.rfc-editor.org/rfc/rfc1035.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-1034
    publisher: IETF
    title: 'RFC 1034: Domain Names: Concepts and Facilities'
    url: https://www.rfc-editor.org/rfc/rfc1034.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "3.6.2. Aliases and canonical names; 4.2.1. Technical considerations; 4.3.1. Queries and responses"
  - id: rfc-3596
    publisher: IETF
    title: 'RFC 3596: DNS Extensions to Support IP Version 6'
    url: https://www.rfc-editor.org/rfc/rfc3596.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2.1 AAAA record type; 2.2 AAAA data format"
  - id: rfc-1912
    publisher: IETF
    title: 'RFC 1912: Common DNS Operational and Configuration Errors'
    url: https://www.rfc-editor.org/rfc/rfc1912.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2.2 SOA records; 2.4 CNAME records"
  - id: dordal-dns
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 10 IPv4 Companion Protocols'
    url: https://intronetworks.cs.luc.edu/current2/html/ipv4companions.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "10.1 DNS; 10.1.1 DNS Resolvers; 10.1.2 nslookup and dig"
  - id: dordal-tcp
    publisher: Loyola University Chicago
    title: 'An Introduction to Computer Networks: 17 TCP Transport Basics'
    url: https://intronetworks.cs.luc.edu/current2/html/tcpA.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
    section: "17.3 TCP Connection Establishment; 17.7 TCP and bind()"
  - id: peterson-davie-apps
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 9.3 Infrastructure Applications'
    url: https://book.systemsapproach.org/applications/infrastructure.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "9.3.1 Name Service (DNS)"
  - id: peterson-davie-sockets
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 1.4 Software'
    url: https://book.systemsapproach.org/foundation/software.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "1.4.1 Socket API"
  - id: socket-man
    publisher: Linux man-pages project (man7.org)
    title: 'socket(2): create an endpoint for communication'
    url: https://man7.org/linux/man-pages/man2/socket.2.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: python-socket
    publisher: Python Software Foundation
    title: 'socket: Low-level networking interface'
    url: https://docs.python.org/3/library/socket.html
    accessed: "2026-12-24"
    license: PSF License Version 2
    section: Socket Objects; Example
  - id: bind-dig
    publisher: Internet Systems Consortium
    title: 'BIND 9 Administrator Reference Manual: Manual Pages: dig'
    url: https://bind9.readthedocs.io/en/latest/manpages.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: dig - DNS lookup utility
  - id: bind-cache
    publisher: Internet Systems Consortium
    title: 'BIND 9 Administrator Reference Manual: Configuration Reference'
    url: https://bind9.readthedocs.io/en/latest/reference.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: max-cache-size
  - id: digicert-outage
    publisher: DigiCert
    title: 'DNS Outage: What Is It and Why You Want to Avoid It'
    url: https://www.digicert.com/blog/dns-outage
    accessed: "2026-12-24"
    license: All rights reserved
    section: What Are DNS Outages?; Misconfigurations
---

# DNS hierarchy, records, and sockets

## In plain words

The **Domain Name System (DNS)** is a hierarchical distributed database translating human-readable domain names into IP addresses and mail targets using cached resource records (`A`, `AAAA`, `CNAME`, `NS`, `MX`). [src:dordal-dns] [src:peterson-davie-apps] Once a client resolves an IP address, application code opens a **socket** through the operating system (for TCP, `connect` on clients; `bind`, `listen`, and `accept` on servers) to exchange data across the network. [src:peterson-davie-sockets]

No single server stores every domain on earth. Instead, DNS delegates authority down a tree: **root servers** point to **top-level domain (TLD)** servers (`.com`, `.org`, `.edu`), which point to each domain's **authoritative nameservers**. [src:dordal-dns] [src:peterson-davie-apps] A host sends one **recursive** query to its local resolver (such as an ISP or `1.1.1.1`), and a resolver with an empty cache walks root, TLD, and authoritative servers **iteratively** (a referral it has cached lets it skip the steps above), caching each answer for up to its **Time To Live (TTL)** seconds (and may evict entries sooner). [src:dordal-dns] [src:peterson-davie-apps] [src:bind-cache]

Common DNS record types serve distinct jobs: `A` maps a name to a 32-bit IPv4 address, `AAAA` maps to a 128-bit IPv6 address, `CNAME` aliases one hostname to another canonical name, `NS` names a zone's authoritative nameserver, and `MX` names its mail exchange server. [src:rfc-1035] [src:rfc-3596] After DNS supplies the IP address, the OS **BSD socket API** creates a file descriptor bound to a transport protocol (`SOCK_STREAM` for TCP or `SOCK_DGRAM` for UDP). Programs then read from it and write to it: a TCP socket carries one stream of bytes, and a UDP socket carries separate datagrams. [src:peterson-davie-sockets] [src:socket-man]

## Picture

```quarry-visual
caption: A local recursive resolver with an empty cache walks Root, TLD, and Authoritative servers iteratively, receiving each referral back before querying the authoritative server for the A record and returning the cached answer to the client. [src:dordal-dns] [src:peterson-davie-apps]
alt: 'Sequence diagram with Client, Resolver, Root DNS, TLD .org, and Auth DNS: Client sends a recursive query to Resolver; Resolver queries Root DNS and receives a referral to TLD .org; Resolver queries TLD .org and receives a referral to Auth DNS; Resolver queries Auth DNS, receives the A record, and returns the cached A record to Client.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant R as Resolver
        participant RT as Root DNS
        participant T as TLD .org
        participant A as Auth DNS
        C->>R: recursive query
        R->>RT: 1. iterative query
        RT-->>R: referral to .org TLD
        R->>T: 2. iterative query
        T-->>R: referral to Auth DNS
        R->>A: 3. iterative query
        A-->>R: A record answer
        R-->>C: cached A record
    title: DNS hierarchy resolution
  alt: 'Sequence diagram with Client, Resolver, Root DNS, TLD .org, and Auth DNS: Client sends a recursive query to Resolver; Resolver queries Root DNS and receives a referral to TLD .org; Resolver queries TLD .org and receives a referral to Auth DNS; Resolver queries Auth DNS, receives the A record, and returns the cached A record to Client.'
```

![Sequence diagram with Client, Resolver, Root DNS, TLD .org, and Auth DNS: Client sends a recursive query to Resolver; Resolver queries Root DNS and receives a referral to TLD .org; Resolver queries TLD .org and receives a referral to Auth DNS; Resolver queries Auth DNS, receives the A record, and returns the cached A record to Client.](./assets/diagrams/dns-hierarchy-records-and-sockets-picture-1.svg)

## Why it works

Reaching a server by its name depends on DNS: a misconfigured `CNAME` or a stale high-TTL record can cause an outage that looks like a server crash. [src:peterson-davie-apps] [src:digicert-outage] Pairing DNS resolution with the socket API connects abstract protocol layers to real client-server programs. [src:peterson-davie-apps] [src:peterson-davie-sockets]

## The rule

DNS delegates authority over zones from root to TLD to authoritative servers, and a recursive resolver follows referrals by querying those servers iteratively and can reuse cached records for up to their TTL (and may evict them sooner); [src:dordal-dns] [src:peterson-davie-apps] [src:bind-cache] TCP clients then pass the resolved IP and port to `connect()`, while TCP servers call `socket()`, `bind()`, `listen()`, and `accept()`. [src:python-socket]

## How to do it

1. Trace a full uncached lookup from root servers to TLD to authoritative server using `dig +trace example.org`. [src:bind-dig] [src:dordal-dns]
2. Ask for one record type at a time, such as `dig example.org MX` or `dig www.example.org A`. When the second answer starts with a `CNAME` line, the `A` line below it belongs to the canonical name. [src:bind-dig] [src:rfc-1034]
3. See the remaining cache lifetime by running `dig example.org` (without `+trace`) and running it again some seconds later against the same caching resolver: a repeated answer from its cache shows a smaller TTL, in seconds. [src:bind-dig] [src:dordal-dns]
4. Follow the TCP server socket lifecycle in exact order: `socket()` -> `bind()` -> `listen()` -> `accept()`. Each `accept()` gives the server a new socket for one client, while the listening socket stays open. [src:python-socket] [src:peterson-davie-sockets]

## Worked example

```quarry-example
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/dig-records-and-socket-flow
  title: Query A, AAAA, NS, and CNAME records and observe cached TTL countdown
  code: |-
    python3 - <<'EOF'
    zone = {
        ("example.org.", "A"): (300, "93.184.215.14"),
        ("example.org.", "AAAA"): (300, "2606:2800:21f:cb07:6820:80da:af6b:8b2c"),
        ("example.org.", "NS"): (300, "ns1.example.org."),
        ("www.example.org.", "CNAME"): (300, "example.org."),
    }
    cache = {}

    def query(name, rtype, now):
        key = (name, rtype)
        if key not in cache or now >= cache[key][0]:
            ttl, value = zone[key]
            cache[key] = (now + ttl, value)
        rem = cache[key][0] - now
        print(f"{name:<18} {rem:>3} IN {rtype:<5} {cache[key][1]}")

    for name, rtype in [("example.org.", "A"), ("example.org.", "AAAA"), ("example.org.", "NS"), ("www.example.org.", "CNAME")]:
        query(name, rtype, now=0)
    query("example.org.", "A", now=10)
    EOF
  stdin: ""
  output: |
    example.org.       300 IN A     93.184.215.14
    example.org.       300 IN AAAA  2606:2800:21f:cb07:6820:80da:af6b:8b2c
    example.org.       300 IN NS    ns1.example.org.
    www.example.org.   300 IN CNAME example.org.
    example.org.       290 IN A     93.184.215.14
  text: Each answer line shows the queried name, remaining TTL in seconds, class (`IN`), record type (`A`, `AAAA`, `NS`, or `CNAME`), and record value. [src:peterson-davie-apps] [src:rfc-1035] When the second lookup hits the same cached `A` record 10 seconds later, the remaining TTL drops from `300` to `290`. [src:dordal-dns]
```

## Trace

```quarry-trace
caption: Trace a client opening a TCP socket after a cold DNS lookup
columns:
- Step
- Actor
- Operation / Result
rows:
- cells:
  - "1"
  - Client stub
  - Sends recursive UDP/53 query for `api.example.org` to local resolver
  text: Client waits for one final answer rather than chasing referrals itself. [src:dordal-dns]
- cells:
  - "2"
  - Local resolver
  - Queries Root -> `.org` TLD -> `ns1.example.org` iteratively
  text: Each tier returns an `NS` referral to the resolver until the authoritative server answers with the `A` record. [src:dordal-dns] [src:peterson-davie-apps]
- cells:
  - "3"
  - Local resolver
  - Caches `A 93.184.215.14` for `TTL = 300 s` and replies to client
  text: Subsequent matching queries to the same resolver can be served from cache while the record remains cached and valid. [src:peterson-davie-apps]
- cells:
  - "4"
  - Client app
  - Calls `s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)` then `s.connect(("93.184.215.14", 443))`
  text: In Python's socket API, the OS picks an ephemeral source port and starts the TCP handshake against the server's listening socket (using example IP and TTL values). [src:python-socket] [src:dordal-tcp]
```

## The trap

Do not place a `CNAME` record at a zone apex (like `example.org` itself). The apex has to hold `SOA` and `NS` records, and RFC 1034 says that a name with a `CNAME` should hold no other data. [src:rfc-1034] [src:dordal-dns] Also remember that a cache may keep an answer until the TTL it arrived with runs out, so lower a record's TTL at least that long before a migration. [src:rfc-1912] [src:rfc-1034]

## Quick checks

```quarry-quick
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/dns-record-types
  q: Which DNS record type maps a hostname to an IPv6 address, and which aliases one domain name to another canonical name?
  a: '`AAAA` maps to an IPv6 address, and `CNAME` aliases one domain name to another.'
  why: IPv4 uses 32-bit `A` records, IPv6 uses 128-bit `AAAA` records, and `CNAME` points the resolver to look up the canonical target name.
  cite: dordal-dns
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/recursive-vs-iterative
  q: How does a recursive DNS query differ from an iterative DNS query?
  a: A recursive query asks the resolver to return the final answer; an iterative query returns either the answer or a referral to the next authoritative server.
  why: End hosts send recursive queries to a local resolver, which performs iterative queries against the root, TLD, and authoritative servers it needs to ask.
  cite: rfc-1034
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/tcp-accept-socket
  q: When a TCP server calls `accept()` on its listening socket, does it reuse that socket to talk to the client?
  a: No; `accept()` gives it a new connected socket for that client, while the original socket keeps listening for new arrivals.
  why: Separating the welcoming socket from per-client connected sockets lets one server handle thousands of concurrent TCP sessions on port 443.
  cite: peterson-davie-sockets
```
