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
  - id: twelve-factor-concurrency
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: VIII. Concurrency'
    url: https://12factor.net/concurrency
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nginx-load-balancing
    publisher: F5
    title: 'NGINX documentation: HTTP Load Balancing'
    url: https://docs.f5.com/nginx/admin-guide/load-balancer/http-load-balancer/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-scale-out
    publisher: Microsoft
    title: 'Azure Architecture Center: Design to scale out'
    url: https://learn.microsoft.com/en-us/azure/architecture/guide/design-principles/scale-out
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-client-timeouts
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL05-BP05 Set client timeouts'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp05.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: mysql-scale-out
    publisher: Oracle
    title: 'MySQL 8.4 Reference Manual: Using Replication for Scale-Out'
    url: https://dev.mysql.com/doc/refman/8.4/en/replication-solutions-scaleout.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgres-standby
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Log-Shipping Standby Servers'
    url: https://www.postgresql.org/docs/current/warm-standby.html#READ-YOUR-WRITES-CONSISTENCY
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: Read-Your-Writes Consistency
  - id: gitlab-load-balancing
    publisher: GitLab
    title: 'GitLab Docs: Database load balancing'
    url: https://docs.gitlab.com/administration/postgresql/database_load_balancing/#primary-sticking
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Primary sticking
  - id: cloud-sql-replication-lag
    publisher: Google Cloud
    title: 'Cloud SQL for PostgreSQL: Replication lag'
    url: https://docs.cloud.google.com/sql/docs/postgres/replication/replication-lag
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: azure-sharding
    publisher: Microsoft
    title: 'Azure Architecture Center: Sharding pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding
    accessed: "2026-12-24"
    license: All rights reserved
  - id: planetscale-sharding
    publisher: PlanetScale
    title: 'PlanetScale documentation: Horizontal sharding for Postgres'
    url: https://planetscale.com/docs/postgres/sharding
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mongodb-shard-key
    publisher: MongoDB
    title: 'MongoDB Database Manual: Choose a Shard Key'
    url: https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 3.0 US
  - id: aws-retries
    publisher: Amazon Web Services
    title: 'Amazon Builders'' Library: Timeouts, retries, and backoff with jitter'
    url: https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-transient-faults
    publisher: Microsoft
    title: 'Azure Architecture Center: Transient fault handling'
    url: https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-bulkhead
    publisher: Microsoft
    title: 'Azure Architecture Center: Bulkhead pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-circuit-breaker
    publisher: Microsoft
    title: 'Azure Architecture Center: Circuit Breaker pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker
    accessed: "2026-12-24"
    license: All rights reserved
  - id: traefik-circuit-breaker
    publisher: Traefik Labs
    title: Traefik CircuitBreaker Documentation
    url: https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/circuitbreaker/
    accessed: "2026-12-25"
    license: All rights reserved
---

# Scaling, replication, resilience

## In plain words

When one server approaches CPU or memory saturation, **horizontal scaling** adds identical stateless instances behind a load balancer rather than buying ever-larger single machines forever. [src:twelve-factor-concurrency] [src:azure-scale-out] [src:nginx-load-balancing] A layer-7 load balancer sends each HTTP request to one of the available replicas, chosen by a method such as round robin or least connections. [src:nginx-load-balancing]

Databases scale reads and writes differently. **Leader-follower replication** sends all writes to one leader and spreads read-only queries across followers. [src:mysql-scale-out] Because leader-follower replication is usually asynchronous, reading from a lagging follower immediately after a write can expose stale data (**replication lag**), so applications must handle **read-your-writes consistency** explicitly. [src:postgres-standby] When write throughput or dataset size outgrows one leader, **sharding (partitioning)** splits rows across independent leaders by a **shard key** and partitioning strategy (such as hash partitioning on `tenant_id`), trading cross-shard joins and distributed transactions for partitioned write capacity while requiring key and strategy selection that matches actual traffic patterns to avoid hot shards. [src:azure-sharding] [src:planetscale-sharding]

Without a timeout, a network call can hang indefinitely while the service it called is in trouble. [src:aws-client-timeouts] Give every outbound HTTP, Redis, and SQL call a connect **timeout** and a deadline for the whole call, because a read timeout alone can start again whenever a little data arrives. Add bounded retries with jitter only on idempotent operations [src:aws-client-timeouts] [src:aws-retries]; for flaky or failure-prone external dependencies, add **bulkheads** (separate concurrency limits per dependency) and a **circuit breaker** (`Closed` -> `Open` after threshold failures -> `Half-Open` probe after cooldown) so an open breaker fails new calls quickly instead of piling up blocked requests. [src:azure-bulkhead] [src:azure-circuit-breaker]

## Picture

```quarry-visual
caption: Load balancers spread traffic over identical stateless nodes backed by leader writes, asynchronously replicated read followers, and circuit breakers.
alt: 'Top-down architecture flowchart: Load Balancer distributes traffic to identical stateless replicas API Node 1 and API Node 2; both nodes send writes to Leader DB (which replicates asynchronously to Follower DB), send eligible reads to Follower DB, and guard external Partner API calls with Timeout+CB.'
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
  alt: Flowchart showing Load Balancer routing to identical API Node 1 and API Node 2; both nodes route writes to Leader DB, eligible reads to asynchronously replicated Follower DB, and external Partner API calls through Timeout and Circuit Breaker.
```

![Flowchart showing Load Balancer routing to identical API Node 1 and API Node 2; both nodes route writes to Leader DB, eligible reads to asynchronously replicated Follower DB, and external Partner API calls through Timeout and Circuit Breaker.](./assets/diagrams/scaling-replication-and-resilience-picture-1.svg)

## Why it works

A single slow third-party API without a timeout or circuit breaker can consume threads and connections across every horizontally scaled pod, showing that horizontal scaling alone does not isolate a backend from cascading failures. [src:azure-circuit-breaker]

## The rule

Match scaling steps to the measured bottleneck (often exhausting query fixes, caching, and read replicas before sharding) [src:planetscale-sharding] [src:azure-sharding]; preserve read-your-writes consistency over async replicas [src:postgres-standby]; choose a shard key and partitioning strategy that distribute data and actual read and write traffic evenly (high cardinality alone cannot prevent hot spots) [src:azure-sharding] [src:mongodb-shard-key]; and enforce bounded timeouts on outbound calls plus bulkheads and circuit breakers where dependency failures can cascade. [src:aws-client-timeouts] [src:azure-bulkhead] [src:azure-circuit-breaker]

## How to do it

1. Match scaling levers to the actual bottleneck, typically trying simpler steps before sharding: fix N+1 queries and add indexes, add HTTP or Redis caching, add read replicas, and shard when a single leader saturates writes or storage. [src:planetscale-sharding] [src:azure-sharding]
2. After each write commits, read the replication position from the leader (such as a PostgreSQL WAL LSN) so a follower serves the writer's subsequent read only after applying that position, or route the writer's own modified resources to the leader while keeping other users' reads on followers. [src:postgres-standby] [src:gitlab-load-balancing]
3. Choose a shard key and partitioning strategy (such as hash partitioning on `tenant_id` or `user_id`) that distribute data and actual read/write traffic evenly; high cardinality alone does not prevent hot spots when access skews toward one tenant or timestamp range. [src:azure-sharding] [src:mongodb-shard-key]
4. Set explicit timeouts on every outbound call and compute total retry budgets so retries stay within the caller's deadline. [src:aws-client-timeouts] [src:azure-transient-faults]
5. Where an external dependency can stall or cascade failures, trip a circuit breaker to `Open` after repeated failures, return a fast fallback or `503`, and send limited trial traffic in `Half-Open` after a cooldown. [src:azure-circuit-breaker] [src:traefik-circuit-breaker]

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
  text: Two consecutive failures at `t=0` and `t=100` trip the breaker to `OPEN`, starting a 5,000 ms cooldown that expires at `t=5100`; the call at `t=2000` fails fast without contacting the upstream; and the first call shown after expiry (`t=6000`) passes through `HALF_OPEN` and closes the breaker again.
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
  text: Write bursts or network delays can widen the lag, so a read that follows the user's own write needs a position check or the leader. [src:cloud-sql-replication-lag] [src:postgres-standby] [src:gitlab-load-balancing]
- cells:
  - Sharding (partitioning)
  - Write/storage ceiling of one leader
  - Cross-shard joins, distributed transactions, hot shards.
  text: Rebalancing shards later is operationally expensive; consider sharding when a measured write or storage limit, or another concrete requirement such as data locality, justifies the added complexity. [src:azure-sharding]
- cells:
  - Circuit breaker
  - Cascading timeouts on dead upstream
  - Must tune thresholds so brief blips do not false-trip.
  text: Calls that were already waiting when it opened are not cut short, so they need a deadline of their own, and a concurrency limit caps how many there are. [src:azure-circuit-breaker] [src:azure-bulkhead]
- cells:
  - Bulkhead isolation
  - One slow partner starving all routes
  - The cap can turn billing calls away while workers are free.
  text: Caps concurrency per downstream (such as billing). Set the cap below the number of shared workers, so that some stay free for other routes (such as login), and reject calls over the cap, because a call that waits in a queue can still hold a worker. [src:azure-bulkhead]
```

## The trap

Range-sharding by a value that keeps increasing (a `created_at` timestamp or an `auto_increment` ID) sends new inserts to the one newest shard, so the other shards take none of the insert load (**write hot-spotting**). [src:mongodb-shard-key] [src:azure-sharding] Similarly, configuring unbounded automatic retries across every microservice layer can multiply traffic at each layer while a dependency keeps failing (**retry storm**), and can keep the system down after the root cause clears. [src:aws-retries] [src:azure-transient-faults]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/qc-read-your-writes
  q: A team tries to fix stale profile reads on async replicas by routing a user's reads to the leader for a fixed 2-second window after every write. Under what condition does this workaround serve stale data anyway, and what guarantees read-your-writes instead?
  a: Whenever replication lag exceeds 2 seconds and a subsequent read reaches a follower before that follower applies the write, the fixed window expires early and the user sees stale data. Instead, take the leader's replication position (LSN) after the write commits and wait for the follower serving the read to reach it, or route the user's reads to the leader until the follower serving that read has applied the write.
  why: Fixed time windows assume bounded lag, whereas tracking the actual replication position adapts when replication slows down.
  cite: postgres-standby
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/qc-hot-shard
  q: An API hash-shards its orders table across 8 shards by `tenant_id` (which has 50,000 distinct tenants), yet one shard saturates at high CPU while the others stay lightly loaded. Why did hashing a high-cardinality key fail to prevent a hot shard?
  a: 'Hash partitioning spreads keys roughly evenly, but it does not spread skewed traffic: if one large tenant generates a disproportionate share of reads and writes, all of that tenant''s requests land on its single shard. Avoiding hot spots requires choosing a shard key and partitioning strategy aligned with actual traffic distribution.'
  why: A hash function maps every request for the same `tenant_id` deterministically to the same bucket, so even across 50,000 evenly hashed tenants, one dominant tenant's workload cannot spread across shards unless the shard key or partitioning strategy splits that tenant's traffic too.
  cite: mongodb-shard-key
- id: backend-development/security-observability-and-scaling/scaling-replication-and-resilience/qc-half-open
  q: A billing partner API slows from 100 ms to 30 seconds, and your `/login` endpoint starts timing out even though login never calls billing. Which resilience controls isolate `/login` from the degraded billing dependency?
  a: Give each billing request a short deadline for the whole call, place billing behind a bulkhead (a limit on concurrent billing calls, set below the number of shared workers and rejecting calls over it, so that workers stay free for `/login`), and trip a circuit breaker to `Open` after repeated failures so new billing calls fail fast.
  why: Without a bulkhead, billing calls that wait for their timeout can fill the shared workers. Without a circuit breaker, the service keeps sending calls to a partner that is already failing.
  cite: azure-bulkhead
```
