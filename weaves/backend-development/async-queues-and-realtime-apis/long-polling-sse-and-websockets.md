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
  - id: rfc-6202-http-push
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6202: Known Issues and Best Practices for the Use of Long Polling and Streaming in Bidirectional HTTP'
    url: https://www.rfc-editor.org/rfc/rfc6202.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: web-dev-sse
    publisher: Google
    title: 'web.dev: Stream updates with server-sent events'
    url: https://web.dev/articles/eventsource-basics
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: mdn-sse
    publisher: Mozilla
    title: 'MDN Web Docs: Using Server-Sent Events (EventSource)'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
    accessed: "2026-12-09"
  - id: fastapi-sse
    publisher: FastAPI
    title: 'FastAPI documentation: Server-Sent Events (SSE)'
    url: https://fastapi.tiangolo.com/tutorial/server-sent-events/
    accessed: "2026-12-24"
    license: MIT License
  - id: rfc-6455-ws
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6455: The WebSocket Protocol'
    url: https://www.rfc-editor.org/rfc/rfc6455.html
    accessed: "2026-12-09"
  - id: rfc-8441-ws-h2
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 8441: Bootstrapping WebSockets with HTTP/2'
    url: https://www.rfc-editor.org/rfc/rfc8441.html
    accessed: "2026-12-10"
  - id: rfc-9113-http2
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9113: HTTP/2'
    url: https://www.rfc-editor.org/rfc/rfc9113.html#section-8.5
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "8.5. The CONNECT Method"
  - id: websockets-keepalive
    publisher: Aymeric Augustin and contributors
    title: 'websockets documentation: Keepalive and latency'
    url: https://websockets.readthedocs.io/en/stable/topics/keepalive.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: websockets-broadcast
    publisher: Aymeric Augustin and contributors
    title: 'websockets documentation: Broadcasting'
    url: https://websockets.readthedocs.io/en/stable/topics/broadcast.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: websockets-memory
    publisher: Aymeric Augustin and contributors
    title: 'websockets documentation: Memory and buffers'
    url: https://websockets.readthedocs.io/en/stable/topics/memory.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: socketio-performance
    publisher: Socket.IO
    title: 'Socket.IO documentation: Performance tuning'
    url: https://socket.io/docs/v4/performance-tuning/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mdn-buffered-amount
    publisher: Mozilla
    title: 'MDN Web Docs: WebSocket: bufferedAmount property'
    url: https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/bufferedAmount
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: owasp-websocket
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: WebSocket Security Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aspnet-websockets
    publisher: Microsoft
    title: 'ASP.NET Core documentation: WebSockets support in ASP.NET Core'
    url: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/websockets?view=aspnetcore-11.0
    accessed: "2026-12-24"
    license: All rights reserved
  - id: socketio-adapter
    publisher: Socket.IO
    title: 'Socket.IO documentation: Adapter'
    url: https://socket.io/docs/v4/adapter/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: socketio-redis-adapter
    publisher: Socket.IO
    title: 'Socket.IO documentation: Redis adapter'
    url: https://socket.io/docs/v4/redis-adapter/
    accessed: "2026-12-24"
    license: All rights reserved
---

# Long polling, SSE, and WebSockets

## In plain words

Standard HTTP request-response requires the client to ask for updates. [src:rfc-6202-http-push] When applications need live feeds (chat, build logs, stock tickers, or LLM token streams), backends choose among three push mechanisms: **long polling** (hold a normal HTTP request open until new data or timeout, then reconnect), [src:rfc-6202-http-push] [src:fastapi-sse] [src:web-dev-sse] **Server-Sent Events (SSE)** (`Content-Type: text/event-stream`, unidirectional server-to-client streaming over standard HTTP where browsers reconnect by themselves and send the last event ID they hold, if any, as `Last-Event-ID`), [src:web-dev-sse] [src:mdn-sse] and **WebSockets** (full-duplex bidirectional framing over one persistent connection). [src:rfc-6455-ws] [src:web-dev-sse]

Over HTTP/1.1, WebSocket connections begin as a standard HTTP `GET` request with `Upgrade: websocket` headers and transition via `101 Switching Protocols` into a full-duplex channel that carries WebSocket frames over TCP [src:rfc-6455-ws] (over HTTP/2, extended `CONNECT` establishes a WebSocket stream with a `2xx` response). [src:rfc-8441-ws-h2] [src:rfc-9113-http2] Because intermediate proxies can silently drop idle TCP connections, WebSocket servers send a `Ping` at intervals and close a connection whose `Pong` does not arrive in time. [src:websockets-keepalive] Real-time clients manage reconnect timers with bounded exponential backoff and random jitter to spread reconnect bursts after a server restart rather than reconnecting simultaneously. [src:rfc-6455-ws]

**Backpressure** limits how much unsent data the server holds for one slow client: when the buffer that the server keeps for that client is full, it drops updates or closes the connection. [src:websockets-broadcast] Pick SSE when updates flow from server to client (live logs, notifications, AI streaming), even if the client now and then sends a normal HTTP `POST`, because it works over HTTP/2 multiplexing and proxies configured for streaming without buffering; [src:web-dev-sse] [src:mdn-sse] [src:fastapi-sse] reserve WebSockets for low-latency bidirectional interaction such as multiplayer games or collaborative editing. [src:rfc-6455-ws] [src:web-dev-sse]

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

Every open WebSocket takes memory for its buffers, and over HTTP/1.1 each one also holds its own TCP connection, which counts against the server's limit on open files. [src:socketio-performance] [src:websockets-memory] Without heartbeats and backpressure caps, dead connections linger, and data for slow clients can pile up until the server process runs out of memory and is killed. [src:websockets-broadcast] [src:owasp-websocket]

## The rule

Use SSE (`text/event-stream` with `id:` and `Last-Event-ID`) for one-way server push [src:web-dev-sse] [src:mdn-sse] and WebSockets (`101 Switching Protocols` on HTTP/1.1, or extended `CONNECT` with `2xx` on HTTP/2) for bidirectional messaging; [src:rfc-6455-ws] [src:rfc-8441-ws-h2] [src:rfc-9113-http2] authenticate before upgrade, enforce heartbeats, cap per-connection send queues for backpressure, [src:rfc-6455-ws] [src:owasp-websocket] [src:websockets-broadcast] and jitter client reconnects. [src:rfc-6455-ws]

## How to do it

1. For an SSE route, turn off response buffering in the proxy in front of it, for example with an `X-Accel-Buffering: no` response header for Nginx. A proxy that buffers holds the events back. [src:fastapi-sse]
2. Include an explicit `id:` field on every SSE event and honor the browser's `Last-Event-ID` header on reconnect so the server replays missed events. Keep recent events in a store that every replica can read, because the reconnect may reach another replica. When the last ID is older than the stored history, tell the client to load the full state again. [src:web-dev-sse] [src:fastapi-sse]
3. Authenticate the caller during the initial HTTP upgrade handshake, and validate the `Origin` header on cookie-authenticated WebSockets to mitigate cross-site WebSocket hijacking. [src:rfc-6455-ws] [src:owasp-websocket]
4. Check whether `bufferedAmount + pendingBytes` would exceed a strict per-socket byte threshold before writing; [src:mdn-buffered-amount] [src:websockets-broadcast] drop non-critical updates or close the stalled socket (and cap total concurrent connections). [src:websockets-broadcast] [src:owasp-websocket]
5. Fan out messages across multiple backend replicas through a shared pub/sub bus (such as Redis Pub/Sub or NATS). [src:socketio-adapter] [src:socketio-redis-adapter]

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
  text: '`sseReplay(1)` returns missed events `2` and `3` in `text/event-stream` wire format (preserving each event''s trailing blank-line delimiter via `process.stdout.write`), while `sendWithBackpressure` marks the stalled connection closed because `900 + 200` exceeds its `1024`-byte per-connection cap (bounding total server RAM also requires limiting total concurrent connections).'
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
  - Standard HTTP environments or infrequent status updates.
  text: Runs over standard HTTP requests without special upgrade framing; each cycle incurs another HTTP request and response with headers, [src:rfc-6202-http-push] which weigh most when messages are small. [src:rfc-6202-http-push]
- cells:
  - SSE (`text/event-stream`)
  - Server -> Client
  - Built-in + `Last-Event-ID`
  - Live dashboards, build logs, LLM streaming.
  text: Over HTTP/1.1, browsers such as Chrome and Firefox allow only a few open connections to one domain across all tabs (commonly six), so serve SSE over HTTP/2 when users open many tabs. [src:mdn-sse]
- cells:
  - WebSockets (HTTP/1.1 `101` [src:rfc-6455-ws] / HTTP/2 extended `CONNECT` [src:rfc-8441-ws-h2])
  - Full-duplex both ways
  - Manual + jitter
  - Chat, collaborative docs, real-time games.
  text: After the opening handshake, a message in either direction carries a short frame header instead of a full set of HTTP headers. [src:rfc-6455-ws]
- cells:
  - Short polling
  - Client pulls on timer
  - N/A
  - Low-frequency periodic background checks.
  text: The client asks on a timer, so it sends extra requests when nothing has changed. [src:rfc-6202-http-push]
```

## The trap

Browsers open cross-site WebSockets without a CORS preflight and can attach the user's login cookie when the browser's cookie rules, such as `SameSite`, allow it. If your server then skips checking the `Origin` header on upgrade, a malicious website can open an authenticated WebSocket to your API (**Cross-Site WebSocket Hijacking**). [src:owasp-websocket] [src:aspnet-websockets] Also avoid sending room messages only to the sockets of one process once you run 2+ server replicas: without a shared pub/sub bus, users on Pod A do not receive messages published on Pod B. [src:socketio-adapter]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/qc-sse-vs-ws
  q: You are building a live deployment log viewer where the browser only receives log lines from the server. Why is SSE usually a better fit than WebSockets?
  a: SSE sends one way over ordinary HTTP, so it needs no upgrade handling, and the browser reconnects by itself, sending the last event ID it holds, if any, as `Last-Event-ID`.
  why: WebSockets need their own setup (an HTTP/1.1 upgrade with `101`, or an extended `CONNECT` stream over HTTP/2), periodic `Ping`/`Pong` heartbeat management, and manual jittered client reconnection that add operational complexity when no client-to-server frames are needed.
  cite: web-dev-sse
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/qc-backpressure
  q: What happens to a real-time server if one slow consumer stops reading frames while the server keeps buffering unsent frames without checking buffer bounds?
  a: If the implementation keeps buffering unsent frames, memory use can grow until the process runs out of memory (OOM) and healthy clients lose their connections (unless the socket layer rejects sends or closes the slow connection first).
  why: A limit on the buffer that the server keeps for each connection means one stalled client can take only that much memory.
  cite: websockets-broadcast
- id: backend-development/async-queues-and-realtime-apis/long-polling-sse-and-websockets/qc-cswsh
  q: Why must a cookie-authenticated WebSocket server explicitly validate the HTTP `Origin` header during the upgrade handshake?
  a: Browsers open cross-site WebSockets without a CORS preflight. When the browser's cookie rules, such as `SameSite`, let the login cookie be sent cross-site, skipping `Origin` validation allows Cross-Site WebSocket Hijacking.
  why: Allowlisting `Origin` rejects browser-initiated cross-site WebSocket upgrades from untrusted web origins.
  cite: owasp-websocket
```
