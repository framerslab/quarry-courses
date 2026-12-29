---
id: b5149c35-bfea-5732-a63a-a71381a78418
slug: long-polling-sse-and-websockets
title: Long polling, SSE, and WebSockets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-6455-ws
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6455: The WebSocket Protocol'
    url: https://www.rfc-editor.org/rfc/rfc6455.html
    accessed: "2026-12-09"
  - id: mdn-sse
    publisher: Mozilla
    title: 'MDN Web Docs: Using Server-Sent Events (EventSource)'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
    accessed: "2026-12-09"
  - id: kleppmann-ddia
    publisher: O'Reilly Media
    title: 'Martin Kleppmann: Designing Data-Intensive Applications'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
  - id: rfc-8441-ws-h2
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 8441: Bootstrapping WebSockets with HTTP/2'
    url: https://www.rfc-editor.org/rfc/rfc8441.html
    accessed: "2026-12-10"
---

# Long polling, SSE, and WebSockets

## In plain words

Standard HTTP request-response requires the client to ask for updates. When applications need live feeds (chat, build logs, stock tickers, or LLM token streams), backends choose among three push mechanisms: **long polling** (hold a normal HTTP request open until new data or timeout, then reconnect), **Server-Sent Events (SSE)** (`Content-Type: text/event-stream`, unidirectional server-to-client streaming over standard HTTP where browsers automatically reconnect and send `Last-Event-ID`), and **WebSockets** (full-duplex bidirectional framing over one persistent TCP connection). [src:rfc-6455-ws] [src:mdn-sse]

Over HTTP/1.1, WebSocket connections begin as a standard HTTP `GET` request with `Upgrade: websocket` headers and transition via `101 Switching Protocols` into a full-duplex TCP frame channel (over HTTP/2, extended `CONNECT` establishes a WebSocket stream with a `2xx` response). Because intermediate proxies silently drop idle TCP connections, WebSocket servers send periodic `Ping`/`Pong` heartbeats and close dead peers promptly. Real-time clients manage reconnect timers with bounded exponential backoff and random jitter to spread reconnect bursts after a server restart rather than reconnecting simultaneously. [src:rfc-6455-ws] [src:rfc-8441-ws-h2]

Bounded per-client send buffers and **backpressure** drop or disconnect slow consumers before queued frames exhaust server memory, similar to how bounded worker queues protect background processors. Pick SSE whenever updates flow strictly server-to-client (dashboards, notifications, AI streaming) because it works over HTTP/2 multiplexing and proxies configured for streaming without buffering; reserve WebSockets for low-latency bidirectional interaction such as multiplayer games or collaborative editing. [src:mdn-sse] [src:kleppmann-ddia]

## Picture

```quarry-visual
caption: An HTTP/1.1 upgrade request receives 101 Switching Protocols before full-duplex WebSocket frames and periodic Ping/Pong heartbeats begin. [src:rfc-6455-ws]
alt: 'Sequence diagram showing Client sending HTTP/1.1 GET Upgrade: websocket, Server replying 101 Switching Protocols, bidirectional message frames exchanging, and a periodic Ping/Pong heartbeat confirming liveness. [src:rfc-6455-ws]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant S as RealtimeAPI
        C->>S: GET /ws (Upgrade)
        S-->>C: 101 Switching
        C->>S: Frame: join room
        S-->>C: Frame: event #1
        S->>C: Ping (heartbeat)
        C-->>S: Pong (alive)
    title: WebSocket upgrade & heartbeat
  alt: Sequence diagram of Client sending GET /ws Upgrade to RealtimeAPI, receiving 101 Switching Protocols, exchanging bidirectional frames, and completing a Ping/Pong liveness heartbeat. [src:rfc-6455-ws]
```

![Sequence diagram of Client sending GET /ws Upgrade to RealtimeAPI, receiving 101 Switching Protocols, exchanging bidirectional frames, and completing a Ping/Pong liveness heartbeat.](./assets/diagrams/long-polling-sse-and-websockets-picture-1.svg)

## Why it works

Every open SSE or WebSocket connection holds a file descriptor and socket buffer in server memory. Without heartbeats, horizontal fan-out (via Redis Pub/Sub), and slow-consumer backpressure caps, a modest surge of mobile users on flaky cellular links can OOM-kill backend pods. [src:kleppmann-ddia]

## The rule

Use SSE (`text/event-stream` with `id:` and `Last-Event-ID`) for one-way server push and WebSockets (`101 Switching Protocols` on HTTP/1.1, or extended `CONNECT` with `2xx` on HTTP/2) for bidirectional messaging; authenticate before upgrade, enforce heartbeats, cap per-connection send queues for backpressure, and jitter client reconnects. [src:rfc-6455-ws] [src:rfc-8441-ws-h2] [src:mdn-sse]

## How to do it

1. Choose SSE over WebSockets whenever clients only need server push plus occasional normal HTTP `POST` writes. [src:mdn-sse]
2. Include an explicit `id:` field on every SSE event and honor the browser's `Last-Event-ID` header on reconnect so the server replays missed events. [src:mdn-sse]
3. Authenticate the caller during the initial HTTP upgrade handshake, and validate the `Origin` header on cookie-authenticated WebSockets to mitigate cross-site WebSocket hijacking. [src:rfc-6455-ws]
4. Check whether `bufferedAmount + pendingBytes` would exceed a strict per-socket byte threshold before writing; drop non-critical updates or close the stalled socket (and cap total concurrent connections). [src:kleppmann-ddia]
5. Fan out messages across multiple stateless backend replicas through a shared pub/sub bus (such as Redis Pub/Sub or NATS). [src:kleppmann-ddia]

## Worked example

```quarry-example
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/backpressure-and-sse-replay
  title: Enforce per-connection outbound backpressure and replay SSE events from Last-Event-ID
  code: |
    const history = [
      { id: 1, msg: "started" },
      { id: 2, msg: "compiled" },
      { id: 3, msg: "deployed" }
    ];

    function sseReplay(lastEventId) {
      return history
        .filter((e) => e.id > lastEventId)
        .map((e) => `id: ${e.id}\ndata: ${e.msg}\n\n`)
        .join("");
    }

    function sendWithBackpressure(socket, bytes, maxBuffer) {
      if (socket.buffered + bytes > maxBuffer) {
        socket.closed = true;
        return "disconnect-slow-consumer";
      }
      socket.buffered += bytes;
      return "queued";
    }

    process.stdout.write(sseReplay(1));
    const slow = { buffered: 900, closed: false };
    console.log("Send 200B:", sendWithBackpressure(slow, 200, 1024), "closed=", slow.closed);
  stdin: ""
  output: |
    id: 2
    data: compiled

    id: 3
    data: deployed

    Send 200B: disconnect-slow-consumer closed= true
  text: '`sseReplay(1)` returns missed events `2` and `3` in `text/event-stream` wire format (preserving each event''s trailing blank-line delimiter via `process.stdout.write`), while `sendWithBackpressure` marks the stalled connection closed because `900 + 200` exceeds its `1024`-byte per-connection cap (bounding total server RAM also requires limiting total concurrent connections). [src:mdn-sse] [src:kleppmann-ddia]'
```

## Trace

```quarry-trace
caption: Compare real-time transport options across direction, reconnection, and infrastructure fit
columns:
- Transport
- Direction
- Auto-reconnect
- Best suited for
rows:
- cells:
  - Long polling
  - Server -> Client
  - Manual loop
  - Standard HTTP environments or infrequent status updates. [src:mdn-sse]
  text: Runs over standard HTTP requests without special upgrade framing; each cycle incurs another HTTP request and response with headers, while header compression and workload determine relative overhead. [src:mdn-sse]
- cells:
  - SSE (`text/event-stream`)
  - Server -> Client
  - Built-in + `Last-Event-ID`
  - Live dashboards, build logs, LLM streaming.
  text: SSE works over HTTP/2 and through proxies and CDNs that support streaming and are configured to avoid delaying events through buffering. [src:mdn-sse]
- cells:
  - WebSockets (HTTP/1.1 `101` [src:rfc-6455-ws] / HTTP/2 extended `CONNECT` [src:rfc-8441-ws-h2])
  - Full-duplex both ways
  - Manual + jitter
  - Chat, collaborative docs, real-time games.
  text: 'Upgrades over HTTP/1.1 via `101 Switching Protocols` (RFC 6455) or establishes a WebSocket on an HTTP/2 stream via extended `CONNECT` using the `:protocol: websocket` pseudo-header (RFC 8441), giving low per-frame overhead for high-frequency bidirectional traffic. [src:rfc-6455-ws] [src:rfc-8441-ws-h2]'
- cells:
  - Short polling
  - Client pulls on timer
  - N/A
  - Low-frequency periodic background checks.
  text: Simple and stateless, though it sends extra requests when nothing has changed. [src:mdn-sse]
```

## The trap

Browser `WebSocket` upgrades automatically send ambient cookies without running a CORS preflight. If your server skips checking the `Origin` header on upgrade, a malicious website can open an authenticated WebSocket to your API (**Cross-Site WebSocket Hijacking**). Also avoid storing room subscriptions only in one process's RAM once you run 2+ server replicas, because users on Pod A will never receive messages published on Pod B. [src:rfc-6455-ws]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/qc-sse-vs-ws
  q: You are building a live deployment log viewer where the browser only receives log lines from the server. Why is SSE usually a better fit than WebSockets?
  a: SSE is unidirectional over standard HTTP/2, provides built-in browser reconnection with `Last-Event-ID`, and traverses proxies without custom upgrade handling.
  why: WebSockets introduce persistent connection upgrades (HTTP/1.1 `101` or HTTP/2 extended `CONNECT`), periodic `Ping`/`Pong` heartbeat management, and manual jittered client reconnection that add operational complexity when no client-to-server frames are needed.
  cite: mdn-sse
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/qc-backpressure
  q: What happens to a real-time server if one slow consumer stops reading frames while the server keeps buffering unsent frames without checking buffer bounds?
  a: If the implementation keeps buffering unsent frames, memory use can grow until the process runs out of memory (OOM) and healthy clients lose their connections (unless the socket layer rejects sends or closes the slow connection first).
  why: Per-connection backpressure bounds keep a single stalled client from accumulating unbounded memory.
  cite: kleppmann-ddia
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/qc-cswsh
  q: Why must a cookie-authenticated WebSocket server explicitly validate the HTTP `Origin` header during the upgrade handshake?
  a: Browsers send cookies on cross-origin WebSocket upgrades without a CORS preflight, so skipping `Origin` validation allows Cross-Site WebSocket Hijacking.
  why: Allowlisting `Origin` rejects browser-initiated cross-site WebSocket upgrades from untrusted web origins.
  cite: rfc-6455-ws
```
