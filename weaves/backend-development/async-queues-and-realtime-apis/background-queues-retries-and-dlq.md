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
  - id: node-event-loop
    publisher: OpenJS Foundation
    title: 'Node.js Learn: Don''t Block the Event Loop (or the Worker Pool)'
    url: https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop
    accessed: "2026-12-24"
    license: All rights reserved
  - id: heroku-request-timeout
    publisher: Heroku
    title: 'Heroku Dev Center: Request Timeout'
    url: https://devcenter.heroku.com/articles/request-timeout
    accessed: "2026-12-24"
    license: All rights reserved
  - id: heroku-background-jobs
    publisher: Heroku
    title: 'Heroku Dev Center: Worker Dynos, Background Jobs and Queueing'
    url: https://devcenter.heroku.com/articles/background-jobs-queueing
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-async-request-reply
    publisher: Microsoft
    title: 'Azure Architecture Center: Asynchronous Request-Reply pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rfc-9110-http
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "15.3.3. 202 Accepted"
  - id: sqs-visibility-timeout
    publisher: Amazon Web Services
    title: 'Amazon Simple Queue Service Developer Guide: Amazon SQS visibility timeout'
    url: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: rabbitmq-reliability
    publisher: Broadcom
    title: 'RabbitMQ documentation: Reliability Guide'
    url: https://www.rabbitmq.com/docs/reliability
    accessed: "2026-12-24"
    license: All rights reserved
  - id: redis-streaming
    publisher: Redis
    title: 'Redis documentation: Redis streaming'
    url: https://redis.io/docs/latest/develop/use-cases/streaming/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: river-reliable-workers
    publisher: River
    title: 'River documentation: Writing reliable workers'
    url: https://riverqueue.com/docs/reliable-workers
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-transactional-outbox
    publisher: Microsoft
    title: 'Azure Architecture Center: Implement the Transactional Outbox pattern by using Azure Cosmos DB'
    url: https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-sdk-retry
    publisher: Amazon Web Services
    title: 'AWS SDKs and Tools Reference Guide: Retry behavior'
    url: https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: service-bus-locks
    publisher: Microsoft
    title: 'Azure Service Bus documentation: Message transfers, locks, and settlement'
    url: https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-load-leveling
    publisher: Microsoft
    title: 'Azure Architecture Center: Queue-Based Load Leveling pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sqs-dlq-alarm
    publisher: Amazon Web Services
    title: 'Amazon Simple Queue Service Developer Guide: Creating alarms for dead-letter queues using Amazon CloudWatch'
    url: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: kafka-design
    publisher: Apache Software Foundation
    title: 'Apache Kafka documentation: Design'
    url: https://kafka.apache.org/41/design/design/
    accessed: "2026-12-24"
    license: Apache License 2.0
    section: Message Delivery Semantics
  - id: redis-job-queue
    publisher: Redis
    title: 'Redis documentation: Redis job queue'
    url: https://redis.io/docs/latest/develop/use-cases/job-queue/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: rabbitmq-confirms
    publisher: Broadcom
    title: 'RabbitMQ documentation: Consumer Acknowledgements and Publisher Confirms'
    url: https://www.rabbitmq.com/docs/confirms#automatic-requeueing
    accessed: "2026-12-28"
    license: All rights reserved
    section: 'When Consumers Fail or Lose Connection: Automatic Requeueing'
---

# Queues, retries, and dead letters

## In plain words

While the JavaScript event loop keeps single-process I/O non-blocking, long-running tasks like video encoding, PDF exports, or bulk email should be offloaded to **background worker queues** [src:node-event-loop] [src:heroku-request-timeout] [src:heroku-background-jobs] so the HTTP endpoint returns `202 Accepted` with a status polling URL promptly, following HTTP semantics for asynchronous work while keeping API threads free for interactive users. [src:azure-async-request-reply] [src:rfc-9110-http] [src:heroku-background-jobs]

SQS, RabbitMQ, Redis Streams, and PostgreSQL-backed queues can all provide **at-least-once delivery**: the worker sends an acknowledgment (`ACK`) only after the work completes, and work that was never acknowledged can be delivered again. [src:sqs-visibility-timeout] [src:rabbitmq-reliability] [src:redis-streaming] [src:river-reliable-workers] Each system notices a lost worker in its own way. SQS hides a message for a **visibility timeout** and shows it again when that time runs out. [src:sqs-visibility-timeout] RabbitMQ requeues an unacknowledged message when the worker's channel or connection closes. [src:rabbitmq-confirms] In Redis Streams, another consumer claims entries that stayed pending too long (`XAUTOCLAIM`). [src:redis-streaming] Writing the business row (such as the paid order) and the queued outbox record together in one local database transaction (the **transactional outbox** pattern) commits both records atomically, so a separate relay can publish the event later when the broker is down. [src:azure-transactional-outbox]

Transient downstream failures should retry with **exponential backoff plus random jitter** (`min(cap, base * 2^(attempt - 1)) * rand` for 1-indexed `attempt`, with `rand` drawn evenly from 0 up to 1) so thousands of failed jobs do not retry in lockstep and hammer a recovering dependency. [src:aws-sdk-retry] Route permanent errors (corrupt payloads or schema validation failures) directly to a **dead-letter queue (DLQ)**, and route transient failures to the DLQ when their final permitted attempt fails at `max_attempts`, [src:service-bus-locks] [src:azure-load-leveling] paired with alerts and inspection tooling so healthy jobs keep moving. [src:azure-load-leveling] [src:sqs-dlq-alarm]

## Picture

```quarry-visual
caption: The API handler enqueues work before returning 202 Accepted; workers acknowledge completed jobs, back off on transient errors, and move exhausted or permanent-error jobs to a DLQ.
alt: 'Horizontal flowchart: API Handler enqueues a job into Job Queue and returns 202 once the job is saved; Worker branches to ACK Done on OK, Backoff back to Job Queue on Retry, or Dead Letter on Max tries or Permanent error.'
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
  alt: Flowchart showing API Handler enqueuing into Job Queue and returning 202 once saved, while Worker either acknowledges Done, retries via Backoff back to Job Queue, or routes to Dead Letter on Max tries or Permanent error.
```

![Flowchart showing API Handler enqueuing into Job Queue and returning 202 once saved, while Worker either acknowledges Done, retries via Backoff back to Job Queue, or routes to Dead Letter on Max tries or Permanent error.](./assets/diagrams/background-queues-retries-and-dlq-picture-1.svg)

## Why it works

Synchronous execution of slow tasks (for example, 15-second jobs) inside HTTP handlers keeps web processes busy and eats into the router's timeout (30 seconds on Heroku), [src:heroku-request-timeout] and lets a traffic spike flood the services behind the API. [src:azure-load-leveling] A queue holds the burst, and background workers take jobs from it at a rate they can handle. [src:azure-load-leveling]

## The rule

Answer slow work with `202 Accepted`. [src:azure-async-request-reply] Publish database-backed jobs through a transactional outbox. [src:azure-transactional-outbox] Send the `ACK` only after the work completes, and set any visibility timeout longer than the job. [src:sqs-visibility-timeout] [src:service-bus-locks] Retry transient errors with capped exponential backoff and jitter. [src:aws-sdk-retry] Move unrecoverable or exhausted jobs to a monitored DLQ, and replay them idempotently. [src:service-bus-locks] [src:azure-load-leveling]

## How to do it

1. Separate permanent errors (bad input or schema failure -> route straight to DLQ) [src:azure-load-leveling] [src:service-bus-locks] from transient errors (such as HTTP `503` or network timeout -> retry with backoff up to `max_attempts`). [src:aws-sdk-retry] [src:service-bus-locks]
2. Let the outbox relay mark a row as processed only after it has published the event, so a broker outage delays the event instead of losing it. [src:azure-transactional-outbox]
3. On a queue with a visibility timeout, such as SQS, set it longer than your worker's job execution timeout, so a slow job is unlikely to be redelivered while it runs. Keep the job idempotent as well, because SQS does not guarantee that a message arrives only once within that time. [src:service-bus-locks] [src:sqs-visibility-timeout]
4. Draw a new random factor for every retry of every job. One factor shared by all jobs would keep them in step. [src:aws-sdk-retry]
5. Alert on non-zero DLQ depth [src:sqs-dlq-alarm] and provide an audited replay command that inspects failed payloads, verifies the underlying fix, and replays idempotently.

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
  text: This simulation uses fixed sample jitter factors, and it logs each delay without waiting. Transient job `j1` gets delays with full jitter (`65ms`, then `80ms`) and acknowledges on attempt 3, permanent-error job `j2` goes straight to the DLQ on attempt 1, and exhausted transient job `j3` moves to the DLQ when its final permitted attempt (`maxAttempts = 3`) fails.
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
  text: Acknowledging before work completes can drop the message if the worker crashes midway. [src:kafka-design]
- cells:
  - At-least-once delivery
  - Possible on retry
  - Persisted jobs are eligible for redelivery under the system's durability and retention guarantees.
  - When duplicate effects are unacceptable, make side effects idempotent or commit the deduplication record atomically with the side effect.
  text: Standard choice for billing and email jobs, where dropped work is unacceptable. [src:redis-job-queue]
- cells:
  - Infinite retry policy (no DLQ)
  - Possible on retry (depends on failure mode and idempotency)
  - Queue starvation
  - Commonly pair retries with a `max_attempts` cap and DLQ depending on workload.
  text: Malformed payloads that fail on every attempt keep coming back and occupy workers that healthy jobs need. [src:azure-load-leveling]
- cells:
  - Transactional outbox (publishing)
  - Relay can publish an event more than once; idempotent consumers prevent duplicate effects
  - Broker outage can delay publication; event can be lost if its outbox record is removed before successful publication
  - Relay reads committed outbox records (via polling or change data capture) and publishes them to the broker.
  text: Without the outbox row, a database commit can succeed while the separate publish fails, and nothing records that the event is missing. [src:azure-transactional-outbox]
```

## The trap

Publishing to a message broker right after committing SQL (`await db.commit(); await queue.publish(...)`) has a dual-write hole: if the server crashes between those two lines, the database says the order exists yet no fulfillment job was queued. If the publish call times out, the code cannot tell whether the broker stored the job. [src:azure-transactional-outbox] Equally dangerous on a queue such as SQS is a visibility timeout shorter than the job (for example, 30 seconds for a 60-second job): the queue can hand the running job to a second worker halfway through. [src:sqs-visibility-timeout]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/qc-why-jitter
  q: Why should exponential backoff add random jitter to retry delays instead of using exact powers of two?
  a: To spread retried requests across time so thousands of jobs that failed together do not wake up simultaneously and re-overload a recovering service.
  why: If 5,000 jobs fail within the same 1-second outage window, fixed exponential delays (`1 s`, `2 s`, `4 s` after each failure) keep all 5,000 bunched inside tight 1-second waves on every retry round; multiplying the capped delay by a random factor spreads those attempts across the full backoff interval instead of clustering them into waves.
  cite: aws-sdk-retry
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/qc-dlq-role
  q: What problem does a dead-letter queue (DLQ) solve in an at-least-once worker system?
  a: It isolates permanent errors directly and moves exhausted transient failures out of the main queue when their final permitted attempt fails at `max_attempts`, preserving them for inspection and replay.
  why: A retry cap (`max_attempts`) stops unprocessable messages from occupying workers indefinitely, while the DLQ preserves those removed jobs for inspection and replay rather than discarding them.
  cite: azure-load-leveling
- id: backend-development/async-queues-and-realtime-apis/background-queues-retries-and-dlq/qc-outbox
  q: How does the transactional outbox pattern fix the dual-write gap between PostgreSQL and a message queue?
  a: The handler writes both the business change and an outbox event row in one ACID database transaction, and a relay publishes committed outbox rows to the broker.
  why: No commit can leave an order without its event row. The relay can publish one event twice, so the consumers must be idempotent.
  cite: azure-transactional-outbox
```
