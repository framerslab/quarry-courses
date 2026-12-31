---
id: "83f683c6-f23f-50b4-ae9f-0b03e3219929"
slug: http-versions-and-web-caching
title: HTTP/1.1, HTTP/2, HTTP/3, and CDNs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-networking/network-architecture-and-apps/http-versions-and-web-caching
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-9110
    publisher: IETF
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-9111
    publisher: IETF
    title: 'RFC 9111: HTTP Caching'
    url: https://www.rfc-editor.org/rfc/rfc9111.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "4. Constructing Responses from Caches; 5.1. Age; 5.2. Cache-Control"
  - id: rfc-9113
    publisher: IETF
    title: 'RFC 9113: HTTP/2'
    url: https://www.rfc-editor.org/rfc/rfc9113.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-9114
    publisher: IETF
    title: 'RFC 9114: HTTP/3'
    url: https://www.rfc-editor.org/rfc/rfc9114.html
    accessed: "2026-12-09"
    license: IETF Trust Legal Provisions
  - id: rfc-9000
    publisher: IETF
    title: 'RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport'
    url: https://www.rfc-editor.org/rfc/rfc9000.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2. Streams; 13. Packetization and Reliability"
  - id: rfc-9002
    publisher: IETF
    title: 'RFC 9002: QUIC Loss Detection and Congestion Control'
    url: https://www.rfc-editor.org/rfc/rfc9002.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "7.3.2. Recovery"
  - id: rfc-6265
    publisher: IETF
    title: 'RFC 6265: HTTP State Management Mechanism'
    url: https://www.rfc-editor.org/rfc/rfc6265.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "3.1. Examples"
  - id: rfc-6750
    publisher: IETF
    title: 'RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage'
    url: https://www.rfc-editor.org/rfc/rfc6750.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "2.1. Authorization Request Header Field"
  - id: hpbn-http1
    publisher: O'Reilly Media
    title: 'High Performance Browser Networking: HTTP/1.X'
    url: https://hpbn.co/http1x/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Benefits of Keepalive Connections; HTTP Pipelining; Using Multiple TCP Connections
  - id: hpbn-http2
    publisher: O'Reilly Media
    title: 'High Performance Browser Networking: HTTP/2'
    url: https://hpbn.co/http2/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Binary Framing Layer; Request and Response Multiplexing; Header Compression; Packet Loss, High-RTT Links, and HTTP/2 Performance
  - id: hpbn-webperf
    publisher: O'Reilly Media
    title: 'High Performance Browser Networking: Primer on Web Performance'
    url: https://hpbn.co/primer-on-web-performance/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: More Bandwidth Doesn’t Matter (Much); Latency as a Performance Bottleneck
  - id: mdn-caching
    publisher: Mozilla (MDN)
    title: HTTP caching
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
    section: Managed caches; Validation; ETag/If-None-Match
  - id: peterson-davie-cdn
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 9.4 Overlay Networks'
    url: https://book.systemsapproach.org/applications/overlays.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "9.4.3 Content Distribution Networks"
  - id: peterson-davie-mail
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 9.1 Traditional Applications'
    url: https://book.systemsapproach.org/applications/traditional.html
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "9.1.1 Electronic Mail (SMTP, MIME, IMAP)"
  - id: curl-man
    publisher: curl project
    title: curl man page
    url: https://curl.se/docs/manpage.html
    accessed: "2026-12-23"
    license: MIT / curl
    section: --head; --http2; --show-headers
---

# HTTP/1.1, HTTP/2, HTTP/3, and CDNs

## In plain words

**HTTP** is a stateless request-response application protocol carrying methods (`GET`, `POST`, `HEAD`), headers, and status codes (`200`, `304`, `404`, `503`) between browsers and servers. [src:rfc-9110] Because each HTTP request stands on its own, web applications track signed-in sessions by carrying a session token in a header such as `Cookie` or `Authorization` on every request. [src:rfc-9110] [src:rfc-6265] [src:rfc-6750] While HTTP/1.1 reuses persistent TCP connections sequentially, [src:hpbn-http1] **HTTP/2** multiplexes binary streams over one TCP connection, [src:rfc-9113] and **HTTP/3** moves onto UDP-based **QUIC**, [src:rfc-9114] [src:rfc-9000] while **CDNs** cache responses near users. [src:peterson-davie-cdn]

In **HTTP/1.1**, persistent connections (`keep-alive`) avoid paying a new TCP handshake per image, yet responses on one socket must return in order, leading browsers to open several parallel TCP connections per origin (often up to six, depending on the browser). [src:hpbn-http1] **HTTP/2** breaks messages into tagged binary frames across independent streams on one connection and compresses headers with HPACK, reducing handshake and header overhead. [src:rfc-9113] [src:hpbn-http2]

Because HTTP/2 rides atop a single TCP byte stream, a gap in TCP delivery blocks later bytes on the connection and can delay any multiplexed stream waiting for those bytes until TCP retransmits it. [src:rfc-9114] [src:hpbn-http1] **HTTP/3** replaces TCP with **QUIC** over UDP, integrating TLS 1.3 and ordering data per stream so missing data on one stream avoids blocking unaffected streams at the transport layer (a single lost UDP packet can still delay multiple streams if it carries frames for each of them). [src:rfc-9114] [src:rfc-9000] **Content Delivery Networks (CDNs)** place reverse-proxy caches in edge regions worldwide, using `Cache-Control` and `ETag` conditional requests (`If-None-Match` on a conditional `GET` -> `304 Not Modified`) to revalidate cached objects without retransferring unchanged bodies. [src:peterson-davie-cdn] [src:mdn-caching] [src:rfc-9110] Electronic mail follows a separate push-and-pull design: **SMTP** pushes mail between servers while IMAP retrieves it to clients. [src:peterson-davie-mail]

## Picture

```quarry-visual
caption: A CDN can serve a reusable cached response directly; this diagram shows the CDN edge contacting the origin with If-None-Match to revalidate a cached response. [src:rfc-9111] [src:mdn-caching]
alt: 'Sequence diagram with Browser, CDN Edge, and Origin: Browser sends GET /app.js to CDN Edge; CDN Edge sends a conditional GET /app.js carrying If-None-Match with the cached ETag to Origin; Origin replies 304 Not Modified; CDN Edge returns 200 OK (cached) to Browser.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant B as Browser
        participant C as CDN Edge
        participant O as Origin
        B->>C: GET /app.js
        C->>O: Conditional GET /app.js (If-None-Match with cached ETag)
        O-->>C: 304 Not Modified
        C-->>B: 200 OK (cached)
    title: CDN conditional revalidation
  alt: 'Sequence diagram with Browser, CDN Edge, and Origin: Browser sends GET /app.js to CDN Edge; CDN Edge sends a conditional GET /app.js carrying If-None-Match with the cached ETag to Origin; Origin replies 304 Not Modified; CDN Edge returns 200 OK (cached) to Browser.'
```

![Sequence diagram with Browser, CDN Edge, and Origin: Browser sends GET /app.js to CDN Edge; CDN Edge sends a conditional GET /app.js carrying If-None-Match with the cached ETag to Origin; Origin replies 304 Not Modified; CDN Edge returns 200 OK (cached) to Browser.](./assets/diagrams/http-versions-and-web-caching-picture-1.svg)

## Why it works

On mobile and intercontinental links, a page pays the RTT again at each step that must wait for the one before it, such as a script that is found only once the HTML has arrived. [src:hpbn-webperf] Understanding why HTTP/2 stalls under packet loss and how CDN edge caches with `ETag` and `Cache-Control` avoid origin body transfers on revalidation directly explains modern web latency debugging. [src:rfc-9114] [src:mdn-caching] [src:rfc-9110]

## The rule

Use HTTP/2 or HTTP/3 to multiplex requests over one connection, [src:rfc-9113] [src:rfc-9114] use QUIC (HTTP/3) to avoid cross-stream blocking from missing stream data (a lost packet can carry data for multiple streams and delay each of those streams, while unaffected streams continue), [src:rfc-9000] and control CDN caching with `Cache-Control` and `ETag`. [src:mdn-caching]

## How to do it

1. Inspect HTTP response status classes: `2xx` success, `3xx` redirect or cache revalidation (`304`), `4xx` client error, and `5xx` server error. [src:rfc-9110]
2. Distinguish HTTP/1.1 (text messages, whole responses in request order on each connection) from HTTP/2 (binary framed streams over one TCP connection) and HTTP/3 (independent streams over QUIC/UDP). [src:hpbn-http2] [src:rfc-9113] [src:rfc-9000]
3. Inspect `Cache-Control`, `ETag`, and `Age` response headers (using `curl -i https://example.org` for a full `GET` or `curl -I https://example.org` for headers only); `Age` estimates seconds since generation or last successful validation at the origin. [src:curl-man] [src:rfc-9111]
4. Send a conditional `GET` request with `If-None-Match` to revalidate a cached asset and avoid redownloading an unchanged body. [src:rfc-9110]

## Worked example

```quarry-example
- id: computer-networking/network-architecture-and-apps/http-versions-and-web-caching/curl-http-headers-and-revalidation
  title: Compare a full HTTP GET response with a conditional 304 revalidation
  code: |-
    python3 - <<'EOF'
    cache = {"etag": '"v4-89a1"', "body": b"body{margin:0}" * 300, "age": 412}

    def handle_get(if_none_match=None):
        if if_none_match == cache["etag"]:
            return (304, {"etag": cache["etag"], "cache-control": "public, max-age=3600", "age": str(cache["age"])}, b"")
        return (200, {
            "content-type": "text/css",
            "cache-control": "public, max-age=3600",
            "etag": cache["etag"],
            "age": str(cache["age"]),
        }, cache["body"])

    for label, inm in [("GET", None), ("Conditional GET", '"v4-89a1"')]:
        status, hdrs, body = handle_get(inm)
        print(f"{label} -> HTTP/2 {status} (body_bytes={len(body)})")
        for k, v in hdrs.items():
            print(f"  {k}: {v}")
    EOF
  stdin: ""
  output: |
    GET -> HTTP/2 200 (body_bytes=4200)
      content-type: text/css
      cache-control: public, max-age=3600
      etag: "v4-89a1"
      age: 412
    Conditional GET -> HTTP/2 304 (body_bytes=0)
      etag: "v4-89a1"
      cache-control: public, max-age=3600
      age: 412
  text: '`handle_get` stands for a CDN cache that holds the file. The initial `GET` returns `200` with all 4200 bytes of CSS and an `age: 412` header estimating 412 seconds since generation or last successful validation at the origin. [src:rfc-9111] Sending a conditional `GET` with the matching `ETag` in `If-None-Match` returns `304 Not Modified` with `0` body bytes transferred. [src:rfc-9110]'
```

## Trace

```quarry-trace
caption: Compare how HTTP/1.1, HTTP/2, and HTTP/3 handle two assets when one packet drops
columns:
- Version
- Transport
- Effect of 1 lost packet
rows:
- cells:
  - HTTP/1.1
  - Multiple TCP sockets
  - Stalls only the socket carrying the lost packet; high socket overhead
  text: The other connections keep running, but each of them had to make its own TCP handshake first. [src:hpbn-http1]
- cells:
  - HTTP/2
  - Single TCP socket
  - A TCP gap blocks delivery of later bytes on the connection and can delay any stream waiting for those bytes
  text: TCP enforces one ordered byte stream, creating transport-level head-of-line blocking for later bytes on the connection. [src:hpbn-http1]
- cells:
  - HTTP/3
  - QUIC over UDP
  - Holds up the streams whose data was in the lost packet, while QUIC goes on delivering the others; the whole connection may send more slowly for a while
  text: QUIC orders data per stream inside encrypted UDP packets; one lost packet can delay multiple streams if it carries data for each of them, and packet loss can reduce the sending rate across the whole connection. [src:rfc-9000] [src:rfc-9002]
```

## The trap

Do not assume HTTP/2 removes all head-of-line blocking: it removes only the application-layer blocking of HTTP/1.1, so on a link that loses packets, opening more streams on the same TCP connection does not avoid the stall. [src:hpbn-http2] [src:rfc-9114]

## Quick checks

```quarry-quick
- id: computer-networking/network-architecture-and-apps/http-versions-and-web-caching/http2-vs-http3-hol
  q: Why can a single lost packet stall all active HTTP/2 downloads on a connection, whereas HTTP/3 keeps unaffected streams moving?
  a: HTTP/2 multiplexes all streams onto one ordered TCP byte stream, while HTTP/3 runs over QUIC/UDP where streams are delivered independently.
  why: TCP refuses to pass bytes beyond a missing sequence number to the application; QUIC keeps a separate byte order for each stream, so bytes that arrived in order on other streams still reach the application.
  cite: rfc-9114
- id: computer-networking/network-architecture-and-apps/http-versions-and-web-caching/conditional-get-304
  q: What status code does a server return when a client sends a conditional `GET` request with `If-None-Match` matching the current `ETag` of a file?
  a: '`304 Not Modified` with an empty message body.'
  why: The `304` says that the cached copy still matches the current version of the file, so the server does not send the body again.
  cite: rfc-9110
- id: computer-networking/network-architecture-and-apps/http-versions-and-web-caching/stateless-http
  q: HTTP is stateless by design. How do web applications track a signed-in session across separate HTTP requests?
  a: By carrying a session token in an HTTP header such as `Cookie` or `Authorization` on every request.
  why: The server looks up the token, or checks its signature, to find out which session the request belongs to.
  cite: rfc-6265
```
