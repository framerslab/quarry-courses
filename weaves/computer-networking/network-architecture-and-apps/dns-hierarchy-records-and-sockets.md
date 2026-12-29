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
  - id: peterson-davie-apps
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: Chapter 9: Applications'
    url: https://book.systemsapproach.org/applications.html
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: kurose-ross-ch2
    publisher: Pearson
    title: 'Computer Networking: A Top-Down Approach (8th Edition): Chapter 2: Application Layer'
    url: https://www.pearson.com/en-us/subject-catalog/p/computer-networking/P200000003334/9780136681557
    accessed: "2026-12-09"
    license: All rights reserved
---

# DNS hierarchy, records, and sockets

## In plain words

The **Domain Name System (DNS)** is a hierarchical distributed database translating human-readable domain names into IP addresses and mail targets using cached resource records (`A`, `AAAA`, `CNAME`, `NS`, `MX`). Once a client resolves an IP address, application code opens a **socket** through the operating system (`connect` on clients; `bind`, `listen`, and `accept` on servers) to exchange bytes across the network. [src:rfc-1035] [src:peterson-davie-apps]

No single server stores every domain on earth. Instead, DNS delegates authority down a tree: **root servers** point to **top-level domain (TLD)** servers (`.com`, `.org`, `.edu`), which point to each domain's **authoritative nameservers**. A host sends one **recursive** query to its local resolver (such as an ISP or `1.1.1.1`), and the resolver walks root, TLD, and authoritative servers **iteratively**, caching each answer for up to its **Time To Live (TTL)** seconds (and may evict entries sooner). [src:rfc-1035]

Common DNS record types serve distinct jobs: `A` maps a name to a 32-bit IPv4 address, `AAAA` maps to a 128-bit IPv6 address, `CNAME` aliases one hostname to another canonical name, `NS` names a zone's authoritative nameserver, and `MX` names its mail exchange server. After DNS supplies the IP address, the OS **BSD socket API** creates a file descriptor bound to a transport protocol (`SOCK_STREAM` for TCP or `SOCK_DGRAM` for UDP), letting programs read and write network streams like files. [src:rfc-1035] [src:kurose-ross-ch2]

## Picture

```quarry-visual
caption: A local recursive resolver walks Root, TLD, and Authoritative servers iteratively on a cache miss, receiving each referral back before querying the authoritative server for the A record and returning the cached answer to the client. [src:rfc-1035]
alt: 'Sequence diagram with Client, Resolver, Root DNS, TLD .org, and Auth DNS: Client sends a recursive query to Resolver; Resolver queries Root DNS and receives a referral to TLD .org; Resolver queries TLD .org and receives a referral to Auth DNS; Resolver queries Auth DNS, receives the A record, and returns the cached A record to Client. [src:rfc-1035]'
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
  alt: 'Sequence diagram with Client, Resolver, Root DNS, TLD .org, and Auth DNS: Client sends a recursive query to Resolver; Resolver queries Root DNS and receives a referral to TLD .org; Resolver queries TLD .org and receives a referral to Auth DNS; Resolver queries Auth DNS, receives the A record, and returns the cached A record to Client. [src:rfc-1035]'
```

![Sequence diagram with Client, Resolver, Root DNS, TLD .org, and Auth DNS: Client sends a recursive query to Resolver; Resolver queries Root DNS and receives a referral to TLD .org; Resolver queries TLD .org and receives a referral to Auth DNS; Resolver queries Auth DNS, receives the A record, and returns the cached A record to Client.](./assets/diagrams/dns-hierarchy-records-and-sockets-picture-1.svg)

## Why it works

Every web page load, API call, and email delivery begins with DNS: a misconfigured `CNAME` or stale high-TTL record causes outages that look like server crashes. [src:rfc-1035] Pairing DNS resolution with the socket API connects abstract protocol layers to real client-server programs. [src:peterson-davie-apps]

## The rule

DNS delegates authority over zones from root to TLD to authoritative servers, and a recursive resolver follows referrals by querying those servers iteratively and can reuse cached records for up to their TTL (and may evict them sooner); clients then pass the resolved IP and port to `connect()` while TCP servers call `socket()`, `bind()`, `listen()`, and `accept()`. [src:rfc-1035] [src:kurose-ross-ch2]

## How to do it

1. Trace a full uncached lookup from root servers to TLD to authoritative server using `dig +trace example.org`. [src:rfc-1035]
2. Match record types to tasks: `A` for IPv4, `AAAA` for IPv6, `CNAME` for hostname aliases, `NS` for zone delegation, and `MX` for mail routing. [src:rfc-1035]
3. Check the remaining cache lifetime by reading the TTL column (in seconds) returned by `dig`. [src:rfc-1035]
4. Follow the TCP server socket lifecycle in exact order: `socket()` -> `bind()` -> `listen()` -> `accept()`, returning a new per-client connection socket while the listening socket stays open. [src:kurose-ross-ch2]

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
  text: Each answer line shows the queried name, remaining TTL in seconds, class (`IN`), record type (`A`, `AAAA`, `NS`, or `CNAME`), and record value. When the second lookup hits the same cached `A` record 10 seconds later, the remaining TTL drops from `300` to `290`. [src:rfc-1035]
```

## Trace

```quarry-trace
caption: Trace a client opening a TCP socket after a cold DNS lookup [src:rfc-1035] [src:kurose-ross-ch2]
columns:
- Step
- Actor
- Operation / Result
rows:
- cells:
  - "1"
  - Client stub
  - Sends recursive UDP/53 query for `api.example.org` to local resolver
  text: Client waits for one final answer rather than chasing referrals itself. [src:rfc-1035]
- cells:
  - "2"
  - Local resolver
  - Queries Root -> `.org` TLD -> `ns1.example.org` iteratively
  text: Each tier returns an `NS` referral to the resolver until the authoritative server answers with the `A` record. [src:rfc-1035]
- cells:
  - "3"
  - Local resolver
  - Caches `A 93.184.215.14` for `TTL = 300 s` and replies to client
  text: Subsequent matching queries to the same resolver can be served from cache while the record remains cached and valid; response times vary. [src:rfc-1035]
- cells:
  - "4"
  - Client app
  - Calls `s = socket.socket(AF_INET, SOCK_STREAM)` then `s.connect(("93.184.215.14", 443))`
  text: In Python's socket API, the OS picks an ephemeral source port and starts the TCP handshake against the server's listening socket (using example IP and TTL values). [src:kurose-ross-ch2]
```

## The trap

Never place a `CNAME` record at a zone apex (like `example.org` itself): RFC 1034/1035 forbids a `CNAME` from coexisting with other records at the same name, and every zone apex must hold `SOA` and `NS` records. Also remember that lowering a DNS record's TTL takes effect only after the old TTL expires from existing caches, so lower TTL well before a migration. [src:rfc-1035]

## Quick checks

```quarry-quick
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/dns-record-types
  q: Which DNS record type maps a hostname to an IPv6 address, and which aliases one domain name to another canonical name?
  a: '`AAAA` maps to an IPv6 address, and `CNAME` aliases one domain name to another.'
  why: IPv4 uses 32-bit `A` records, IPv6 uses 128-bit `AAAA` records, and `CNAME` points the resolver to look up the canonical target name.
  cite: rfc-1035
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/recursive-vs-iterative
  q: How does a recursive DNS query differ from an iterative DNS query?
  a: A recursive query asks the resolver to return the final answer; an iterative query returns either the answer or a referral to the next authoritative server.
  why: End hosts send recursive queries to a local resolver, which then performs iterative queries against root, TLD, and authoritative servers.
  cite: rfc-1035
- id: computer-networking/network-architecture-and-apps/dns-hierarchy-records-and-sockets/tcp-accept-socket
  q: When a TCP server calls `accept()` on its listening socket, does it reuse that socket to talk to the client?
  a: No; `accept()` returns a brand-new connected socket for that specific client while the original socket keeps listening for new arrivals.
  why: Separating the welcoming socket from per-client connected sockets lets one server handle thousands of concurrent TCP sessions on port 443.
  cite: kurose-ross-ch2
```
