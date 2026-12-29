---
id: "89078485-b4f9-580d-8c50-609edbd5d018"
slug: scaling-replication-and-resilience
title: Scaling, replication, resilience
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience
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
    title: 'Martin Kleppmann: Designing Data-Intensive Applications (Replication, Partitioning, Faults)'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
  - id: mit-6824
    publisher: Massachusetts Institute of Technology
    title: 'MIT 6.5840 (6.824): Distributed Systems Engineering'
    url: https://pdos.csail.mit.edu/6.824/
    accessed: "2026-12-09"
---

# Scaling, replication, resilience

## In plain words

When one server approaches CPU or memory saturation, **horizontal scaling** adds identical stateless instances behind a load balancer rather than buying ever-larger single machines forever. Layer-7 load balancers route incoming traffic across stateless API replicas using DNS, health checks, and least-connections balancing. Stateless processes with graceful shutdown probes scale horizontally behind load balancers while **circuit breakers** and strict **timeouts** bound calls to unhealthy dependencies. [src:kleppmann-ddia] [src:mit-6824]

Databases scale reads and writes differently. **Leader-follower replication** sends all writes to one leader and spreads read-only queries across followers. Because leader-follower replication is usually asynchronous, reading from a lagging follower immediately after a write can expose stale data (**replication lag**), so applications must handle **read-your-writes consistency** explicitly. When write throughput or dataset size outgrows one leader, **sharding (partitioning)** splits rows across independent leaders by a **shard key** and partitioning strategy (such as hash partitioning on `tenant_id`), trading cross-shard joins and distributed transactions for partitioned write capacity while requiring key and strategy selection that matches actual traffic patterns to avoid hot shards. [src:kleppmann-ddia]

Every network call can hang indefinitely if a peer silently drops packets. Wrap outbound HTTP, Redis, and SQL calls with explicit connect and read **timeouts** and bounded retries with jitter (only on idempotent operations); for flaky or failure-prone external dependencies, add **bulkheads** (separate concurrency limits per dependency) and a **circuit breaker** (`Closed` -> `Open` after threshold failures -> `Half-Open` probe after cooldown) so an open breaker fails new calls quickly instead of piling up blocked requests. [src:kleppmann-ddia] [src:mit-6824]

## Picture

```quarry-visual
caption: Load balancers spread traffic over identical stateless nodes backed by leader writes, asynchronously replicated read followers, and circuit breakers. [src:kleppmann-ddia] [src:mit-6824]
alt: 'Top-down architecture flowchart: Load Balancer distributes traffic to identical stateless replicas API Node 1 and API Node 2; both nodes send writes to Leader DB (which replicates asynchronously to Follower DB), send eligible reads to Follower DB, and guard external Partner API calls with Timeout+CB. [src:kleppmann-ddia] [src:mit-6824]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        LB[Load Balancer] --> N1[API Node 1]
        LB --> N2[API Node 2]
        N1 -->|Writes| L[(Leader DB)]
        N2 -->|Writes| L
        N1 -->|Eligible reads| F[(Follower DB)]
        N2 -->|Eligible reads| F
        L -.->|Async repl| F
        N1 -->|Timeout+CB| EXT[Partner API]
        N2 -->|Timeout+CB| EXT
    title: Scaled API & replication topology
  alt: Flowchart showing Load Balancer routing to identical API Node 1 and API Node 2; both nodes route writes to Leader DB, eligible reads to asynchronously replicated Follower DB, and external Partner API calls through Timeout and Circuit Breaker. [src:kleppmann-ddia] [src:mit-6824]
```

![Flowchart showing Load Balancer routing to identical API Node 1 and API Node 2; both nodes route writes to Leader DB, eligible reads to asynchronously replicated Follower DB, and external Partner API calls through Timeout and Circuit Breaker.](./assets/diagrams/scaling-replication-and-resilience-picture-1.svg)

## Why it works

A single slow third-party API without a timeout or circuit breaker can consume threads and connections across every horizontally scaled pod in seconds, showing that horizontal scaling alone does not isolate a backend from cascading failures. [src:kleppmann-ddia]

## The rule

Match scaling steps to the measured bottleneck (often exhausting query fixes, caching, and read replicas before sharding); preserve read-your-writes consistency over async replicas; choose a shard key and partitioning strategy that distribute data and actual read and write traffic evenly (high cardinality alone cannot prevent hot spots); and enforce bounded timeouts on outbound calls plus bulkheads and circuit breakers where dependency failures can cascade. [src:kleppmann-ddia] [src:mit-6824]

## How to do it

1. Match scaling levers to the actual bottleneck, typically trying simpler steps before sharding: fix N+1 queries and add indexes, add HTTP or Redis caching, add read replicas, and shard when a single leader saturates writes or storage. [src:kleppmann-ddia]
2. Track each write's replication position (such as a PostgreSQL WAL LSN token) so a follower serves the writer's subsequent read only after applying that position, or route the writer's own modified resources to the leader while keeping other users' reads on followers. [src:kleppmann-ddia]
3. Choose a shard key and partitioning strategy (such as hash partitioning on `tenant_id` or `user_id`) that distribute data and actual read/write traffic evenly; high cardinality alone does not prevent hot spots when access skews toward one tenant or timestamp range. [src:kleppmann-ddia]
4. Set explicit timeouts on every outbound call and compute total retry budgets so retries stay within the caller's deadline. [src:kleppmann-ddia]
5. Where an external dependency can stall or cascade failures, trip a circuit breaker to `Open` after repeated failures, return a fast fallback or `503`, and send limited trial traffic in `Half-Open` after a cooldown. [src:kleppmann-ddia] [src:mit-6824]

## Worked example

```quarry-example
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/circuit-breaker-machine
  title: Step a circuit breaker through Closed, Open, Half-Open, and Closed
  code: |
    function makeBreaker(threshold, cooldownMs) {
      let state = "CLOSED", failures = 0, openedAt = 0;
      return (nowMs, upstreamOk) => {
        if (state === "OPEN") {
          if (nowMs - openedAt < cooldownMs) return { state, decision: "fail-fast" };
          state = "HALF_OPEN";
        }
        if (upstreamOk) {
          state = "CLOSED"; failures = 0;
          return { state, decision: "200-ok" };
        }
        failures += 1;
        if (state === "HALF_OPEN" || failures >= threshold) { state = "OPEN"; openedAt = nowMs; }
        return { state, decision: "503-upstream-err" };
      };
    }

    const call = makeBreaker(2, 5000);
    console.log("t=0 fail:", JSON.stringify(call(0, false)));
    console.log("t=100 fail:", JSON.stringify(call(100, false)));
    console.log("t=2000 blocked:", JSON.stringify(call(2000, true)));
    console.log("t=6000 probe ok:", JSON.stringify(call(6000, true)));
  stdin: ""
  output: |
    t=0 fail: {"state":"CLOSED","decision":"503-upstream-err"}
    t=100 fail: {"state":"OPEN","decision":"503-upstream-err"}
    t=2000 blocked: {"state":"OPEN","decision":"fail-fast"}
    t=6000 probe ok: {"state":"CLOSED","decision":"200-ok"}
  text: Two consecutive failures at `t=0` and `t=100` trip the breaker to `OPEN`, starting a 5,000 ms cooldown that expires at `t=5100`; the call at `t=2000` fails fast without contacting the upstream; and the first call shown after expiry (`t=6000`) passes through `HALF_OPEN` and closes the breaker again. [src:kleppmann-ddia]
```

## Trace

```quarry-trace
caption: Evaluate scaling and resilience tradeoffs before adding distributed complexity
columns:
- Technique
- Target problem
- New tradeoff introduced
rows:
- cells:
  - Read replicas
  - Read-heavy SQL CPU saturation
  - Async replication lag breaks naive read-your-writes.
  text: Read replicas offload read-heavy SQL CPU, yet write bursts or network delays can widen replication lag and expose stale views unless post-write reads are position-tracked or leader-routed. [src:kleppmann-ddia]
- cells:
  - Sharding (partitioning)
  - Write/storage ceiling of one leader
  - Cross-shard joins, distributed transactions, hot shards.
  text: Rebalancing shards later is operationally expensive; consider sharding when a measured write or storage limit, or another concrete requirement such as data locality, justifies the added complexity. [src:kleppmann-ddia]
- cells:
  - Circuit breaker
  - Cascading timeouts on dead upstream
  - Must tune thresholds so brief blips do not false-trip.
  text: An open breaker fails new calls quickly rather than waiting on a dead upstream; in-flight calls require bounded timeouts, and concurrency limits cap resource allocation. [src:kleppmann-ddia] [src:mit-6824]
- cells:
  - Bulkhead isolation
  - One slow partner starving all routes
  - Idle capacity sits reserved in dedicated pools.
  text: Caps concurrency per downstream (such as billing) so it cannot consume the pool slots allocated to other routes (such as login). [src:kleppmann-ddia]
```

## The trap

Range-sharding by a monotonically increasing timestamp (`created_at` or `auto_increment` ID) directs new inserts to the newest single shard, negating horizontal write scaling (**write hot-spotting**). Similarly, configuring unbounded automatic retries across every microservice layer multiplies traffic exponentially during a brownout (**retry storm**) and keeps the system down long after the root cause clears. [src:kleppmann-ddia]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/qc-read-your-writes
  q: A team tries to fix stale profile reads on async replicas by routing a user's reads to the leader for a fixed 2-second window after every write. Under what condition does this workaround serve stale data anyway, and what guarantees read-your-writes instead?
  a: Whenever replication lag exceeds 2 seconds and a subsequent read reaches a follower before that follower applies the write, the fixed window expires early and the user sees stale data. Instead, wait for the follower serving the read to reach the write's replication position (LSN) or route the user's reads to the leader until the follower serving that read has applied the write.
  why: Fixed time windows assume bounded lag, whereas tracking the actual replication position adapts when replication slows down.
  cite: kleppmann-ddia
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/qc-hot-shard
  q: An API hash-shards its orders table across 8 shards by `tenant_id` (which has 50,000 distinct tenants), yet one shard saturates at high CPU while the others stay lightly loaded. Why did hashing a high-cardinality key fail to prevent a hot shard?
  a: 'Hash partitioning distributes keys evenly, not skewed traffic: if one large tenant generates a disproportionate share of reads and writes, all of that tenant''s requests land on its single shard. Avoiding hot spots requires choosing a shard key and partitioning strategy aligned with actual traffic distribution.'
  why: A hash function maps every request for the same `tenant_id` deterministically to the same bucket, so even across 50,000 evenly hashed tenants, one dominant tenant's workload cannot spread across shards unless the shard key or partitioning strategy splits that tenant's traffic too.
  cite: kleppmann-ddia
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/qc-half-open
  q: A billing partner API slows from 100 ms to 30 seconds, and your `/login` endpoint starts timing out even though login never calls billing. Which resilience controls isolate `/login` from the degraded billing dependency?
  a: Enforce strict per-call connect and read timeouts on billing requests, place billing behind a bulkhead (its own bounded concurrency pool so it cannot starve shared workers used by `/login`), and trip a circuit breaker to `Open` after repeated failures so new billing calls fail fast.
  why: Without a bulkhead, even timed-out billing calls under load can still saturate shared workers needed by `/login`; without a circuit breaker, every new billing request keeps waiting out the full timeout against an already-failing partner.
  cite: mit-6824
```
