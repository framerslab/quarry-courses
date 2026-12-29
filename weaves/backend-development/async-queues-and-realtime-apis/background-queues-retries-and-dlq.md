---
id: "1bd279b8-ddbe-5e72-ba50-c643d240233f"
slug: background-queues-retries-and-dlq
title: Queues, retries, and dead letters
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: kleppmann-ddia
    publisher: O'Reilly Media
    title: 'Martin Kleppmann: Designing Data-Intensive Applications (Messaging & Reliability)'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
  - id: geewax-api
    publisher: Manning Publications
    title: 'JJ Geewax: API Design Patterns (Long-Running Operations & Retries)'
    url: https://www.manning.com/books/api-design-patterns
    accessed: "2026-12-09"
---

# Queues, retries, and dead letters

## In plain words

While the JavaScript event loop keeps single-process I/O non-blocking, long-running tasks like video encoding, PDF exports, or bulk email should be offloaded to **background worker queues** so the HTTP endpoint returns `202 Accepted` with a status polling URL promptly, following HTTP semantics for asynchronous work while keeping API threads free for interactive users. [src:kleppmann-ddia] [src:geewax-api]

Production brokers (SQS, RabbitMQ, Redis Streams, or PostgreSQL-backed queues) provide **at-least-once delivery**: a worker leases a message for a **visibility timeout**, processes it, and sends an acknowledgment (`ACK`) only after work completes. If the worker crashes or runs past the visibility timeout before acknowledging, the broker makes the message visible again for another worker. Writing the business row (such as the paid order) and the queued outbox record together in one local database transaction (the **transactional outbox** pattern) commits both records atomically so a separate relay can poll and publish committed events even when the broker was temporarily disconnected. [src:kleppmann-ddia]

Transient downstream failures should retry with **exponential backoff plus random jitter** (`min(cap, base * 2^(attempt - 1)) * rand` for 1-indexed `attempt`) so thousands of failed jobs do not retry in lockstep and hammer a recovering dependency. Route permanent errors (corrupt payloads or schema validation failures) directly to a **dead-letter queue (DLQ)**, and route transient failures to the DLQ when their final permitted attempt fails at `max_attempts`, paired with alerts and inspection tooling so healthy jobs keep moving. [src:kleppmann-ddia] [src:geewax-api]

## Picture

```quarry-visual
caption: The API handler enqueues work before returning 202 Accepted; workers acknowledge completed jobs, back off on transient errors, and move exhausted or permanent-error jobs to a DLQ. [src:kleppmann-ddia]
alt: 'Horizontal flowchart: API Handler enqueues a job into Job Queue and returns 202 once the job is saved; Worker branches to ACK Done on OK, Backoff back to Job Queue on Retry, or Dead Letter on Max tries or Permanent error. [src:kleppmann-ddia]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[API Handler] -->|Enqueue| Q[Job Queue]
        Q -->|Saved| R202[Return 202]
        Q --> W[Worker]
        W -->|OK| D((ACK Done))
        W -->|Retry| R[Backoff]
        R --> Q
        W -->|Max tries| L[Dead Letter]
        W -->|Permanent error| L
    title: Queue retry and DLQ flow
  alt: Flowchart showing API Handler enqueuing into Job Queue and returning 202 once saved, while Worker either acknowledges Done, retries via Backoff back to Job Queue, or routes to Dead Letter on Max tries or Permanent error. [src:kleppmann-ddia]
```

![Flowchart showing API Handler enqueuing into Job Queue and returning 202 once saved, while Worker either acknowledges Done, retries via Backoff back to Job Queue, or routes to Dead Letter on Max tries or Permanent error.](./assets/diagrams/background-queues-retries-and-dlq-picture-1.svg)

## Why it works

Synchronous execution of slow tasks (for example, 15-second jobs) inside HTTP handlers ties up reverse-proxy timeouts, drops user work on transient errors, and amplifies traffic spikes straight into external APIs. Queues buffer bursts in durable storage and feed work to background workers at bounded concurrency. [src:kleppmann-ddia]

## The rule

Offload slow work behind `202 Accepted`, publish DB-backed jobs through a transactional outbox, size broker visibility timeouts above worker execution time with post-completion `ACK`s, retry transient errors with capped exponential backoff and jitter, and isolate unrecoverable or exhausted jobs in a monitored DLQ for audited idempotent replay. [src:kleppmann-ddia] [src:geewax-api]

## How to do it

1. Separate permanent errors (bad input or schema failure -> route straight to DLQ) from transient errors (such as HTTP `503` or network timeout -> retry with backoff up to `max_attempts`). [src:geewax-api]
2. Persist an outbox row inside the same SQL transaction as your domain write so the business change and outbox event commit atomically even during a broker outage. [src:kleppmann-ddia]
3. Set the queue visibility timeout longer than your worker's job execution timeout so slow jobs are not redelivered while running. [src:kleppmann-ddia]
4. Apply full jitter (`Math.random() * Math.min(capMs, baseMs * 2 ** (attempt - 1))` for 1-indexed `attempt`) to every retry delay. [src:kleppmann-ddia]
5. Alert on non-zero DLQ depth and provide an audited replay command that inspects failed payloads, verifies the underlying fix, and replays idempotently. [src:geewax-api]

## Worked example

```quarry-example
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/backoff-and-dlq-worker
  title: Compute jittered exponential backoff and route permanent or exhausted jobs to a DLQ
  code: |
    function jitteredDelayMs(attempt, baseMs, capMs, randFactor) {
      const ceiling = Math.min(capMs, baseMs * (2 ** (attempt - 1)));
      return Math.round(ceiling * randFactor);
    }

    function processJob(job, maxAttempts, jitterFactors) {
      const dlq = [];
      const log = [];
      for (let attempt = 1; attempt <= maxAttempts; attempt += 1) {
        if (job.permanentError) {
          dlq.push(job.id);
          log.push(`job=${job.id} attempt=${attempt} permanent->DLQ`);
          break;
        }
        if (attempt >= job.succeedsOn) {
          log.push(`job=${job.id} attempt=${attempt} ACK`);
          break;
        }
        if (attempt === maxAttempts) {
          dlq.push(job.id);
          log.push(`job=${job.id} attempt=${attempt} maxAttempts->DLQ`);
        } else {
          const delay = jitteredDelayMs(attempt, 100, 1000, jitterFactors[attempt - 1]);
          log.push(`job=${job.id} attempt=${attempt} retryIn=${delay}ms`);
        }
      }
      return { log, dlq };
    }

    console.log(processJob({ id: "j1", succeedsOn: 3, permanentError: false }, 4, [0.65, 0.4]).log.join(" | "));
    console.log(processJob({ id: "j2", succeedsOn: 9, permanentError: true }, 3, [0.5, 0.5]).log.join(" | "));
    console.log(processJob({ id: "j3", succeedsOn: 9, permanentError: false }, 3, [0.5, 0.75]).log.join(" | "));
  stdin: ""
  output: |
    job=j1 attempt=1 retryIn=65ms | job=j1 attempt=2 retryIn=80ms | job=j1 attempt=3 ACK
    job=j2 attempt=1 permanent->DLQ
    job=j3 attempt=1 retryIn=50ms | job=j3 attempt=2 retryIn=150ms | job=j3 attempt=3 maxAttempts->DLQ
  text: Using fixed sample jitter factors for reproducibility, transient job `j1` backs off with full jitter (`65ms`, then `80ms`) and acknowledges on attempt 3, permanent-error job `j2` goes straight to the DLQ on attempt 1, and exhausted transient job `j3` moves to the DLQ when its final permitted attempt (`maxAttempts = 3`) fails. [src:kleppmann-ddia] [src:geewax-api]
```

## Trace

```quarry-trace
caption: Compare delivery guarantees, retry policies, and publishing patterns
columns:
- Pattern / mode
- Duplicate risk
- Loss / failure risk
- Backend requirement
rows:
- cells:
  - At-most-once delivery
  - None
  - Possible on crash
  - Suits workloads that tolerate occasional message loss (such as disposable telemetry).
  text: Acknowledging before work completes can drop the message if the worker crashes midway. [src:kleppmann-ddia]
- cells:
  - At-least-once delivery
  - Possible on retry
  - Persisted jobs are eligible for redelivery under the system's durability and retention guarantees.
  - When duplicate effects are unacceptable, make side effects idempotent or commit the deduplication record atomically with the side effect.
  text: Standard choice for billing, email, and sync workflows where dropped work is unacceptable. [src:kleppmann-ddia]
- cells:
  - Infinite retry policy (no DLQ)
  - Possible on retry (depends on failure mode and idempotency)
  - Queue starvation
  - Commonly pair retries with a `max_attempts` cap and DLQ depending on workload.
  text: Without a retry cap, repeating malformed payloads can continuously occupy worker concurrency and starve healthy jobs; duplicates can occur when retries repeat side effects depending on the failure mode and whether processing is idempotent, so retry caps and DLQs are common safeguards chosen by workload. [src:geewax-api]
- cells:
  - Transactional outbox (publishing)
  - Relay can publish an event more than once; idempotent consumers prevent duplicate effects
  - Broker outage can delay publication; event can be lost if its outbox record is removed before successful publication
  - Relay reads committed outbox records (via polling or change data capture) and publishes them to the broker.
  text: Prevents dual-write divergence where a database commit succeeds while a separate broker publish fails during a temporary broker disconnect. [src:kleppmann-ddia]
```

## The trap

Publishing to a message broker right after committing SQL (`await db.commit(); await queue.publish(...)`) has a dual-write hole: if the server crashes or the broker times out between those two lines, the database says the order exists yet no fulfillment job ever runs. Equally dangerous is setting a visibility timeout shorter than job runtime (for example, a 30-second timeout on a 60-second job), causing the broker to hand the same running job to a second worker halfway through. [src:kleppmann-ddia]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/qc-why-jitter
  q: Why should exponential backoff add random jitter to retry delays instead of using exact powers of two?
  a: To spread retried requests across time so thousands of jobs that failed together do not wake up simultaneously and re-overload a recovering service.
  why: If 5,000 jobs fail within the same 1-second outage window, fixed exponential delays (`1 s`, `2 s`, `4 s` after each failure) keep all 5,000 bunched inside tight 1-second waves on every retry round; multiplying the capped delay by a random factor spreads those attempts across the full backoff interval instead of clustering them into waves.
  cite: kleppmann-ddia
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/qc-dlq-role
  q: What problem does a dead-letter queue (DLQ) solve in an at-least-once worker system?
  a: It isolates permanent errors directly and moves exhausted transient failures out of the main queue when their final permitted attempt fails at `max_attempts`, preserving them for inspection and replay.
  why: A retry cap (`max_attempts`) stops unprocessable messages from occupying workers indefinitely, while the DLQ preserves those removed jobs for inspection and replay rather than discarding them.
  cite: geewax-api
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/qc-outbox
  q: How does the transactional outbox pattern fix the dual-write gap between PostgreSQL and a message queue?
  a: The handler writes both the business change and an outbox event row in one ACID database transaction, and a relay publishes committed outbox rows to the broker.
  why: Either both the state change and event record commit together or neither does.
  cite: kleppmann-ddia
```
