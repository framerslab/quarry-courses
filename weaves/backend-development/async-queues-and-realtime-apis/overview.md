---
id: f458b0a5-f43e-5423-8e0f-9f616a4ab5ba
slug: overview
title: Async queues and real-time APIs
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/async-queues-and-realtime-apis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - background-queues-retries-and-dlq
  - idempotency-keys-and-webhooks
  - long-polling-sse-and-websockets
  - rest-graphql-and-grpc-tradeoffs
---

# Async queues and real-time APIs

## The story

Decouple slow work with at-least-once job queues, exponential backoff, and dead-letter queues; deduplicate POST retries with idempotency keys and verify incoming webhooks with HMAC signatures; and compare long polling, SSE, WebSockets, GraphQL, and gRPC.

## Vocabulary

```quarry-vocab
- id: at-least-once
  term: At-least-once delivery
  plain: A messaging guarantee that every job is delivered one or more times, requiring workers to leave the intended effect unchanged when processing duplicate deliveries.
- id: dead-letter-queue
  term: Dead-letter queue (DLQ)
  plain: A separate queue where jobs are moved after exhausting retry limits so poison messages do not block healthy workers.
- id: idempotency-key
  term: Idempotency key
  plain: A client-generated unique identifier sent on a mutating request so the server stores and replays the original result on retries instead of repeating the side effect.
- id: sse
  term: Server-Sent Events (SSE)
  plain: A unidirectional HTTP streaming format (text/event-stream) where servers push text events to browsers with built-in Last-Event-ID reconnection.
- id: backpressure
  term: Backpressure
  plain: Flow control that slows, buffers with bounds, or disconnects fast producers when downstream consumers cannot keep up.
```
