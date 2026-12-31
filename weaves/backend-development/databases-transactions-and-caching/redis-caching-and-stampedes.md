---
id: "7f2a6ba7-1af4-5b03-9922-94ac94e952e2"
slug: redis-caching-and-stampedes
title: Redis cache-aside and stampedes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: redis-docs
    publisher: Redis Ltd.
    title: 'Redis Documentation: Redis cache-aside with node-redis'
    url: https://redis.io/docs/latest/develop/use-cases/cache-aside/nodejs/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-caching-overview
    publisher: Amazon Web Services
    title: 'Amazon Web Services: What is Caching and How it Works'
    url: https://aws.amazon.com/caching/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rfc-9111-cache
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9111: HTTP Caching'
    url: https://www.rfc-editor.org/rfc/rfc9111.html#section-2
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: Overview of Cache Operation
  - id: azure-caching-guidance
    publisher: Microsoft
    title: 'Azure Architecture Center: Caching guidance'
    url: https://learn.microsoft.com/en-us/azure/architecture/best-practices/caching
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgres-explain
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Using EXPLAIN'
    url: https://www.postgresql.org/docs/current/using-explain.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: postgres-index-types
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Index Types'
    url: https://www.postgresql.org/docs/current/indexes-types.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: redis-query-caching
    publisher: Redis Ltd.
    title: 'Redis Tutorials: How to use Redis for Query Caching'
    url: https://redis.io/tutorials/howtos/solutions/microservices/caching/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: redis-set
    publisher: Redis Ltd.
    title: 'Redis Documentation: SET'
    url: https://redis.io/docs/latest/commands/set/#optional-arguments
    accessed: "2026-12-24"
    license: All rights reserved
    section: Optional arguments
  - id: redis-setex
    publisher: Redis Ltd.
    title: 'Redis Documentation: SETEX'
    url: https://redis.io/docs/latest/commands/setex/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: facebook-memcache
    publisher: USENIX
    title: 'Rajesh Nishtala et al.: Scaling Memcache at Facebook'
    url: https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ignite-write-behind
    publisher: Apache Software Foundation
    title: 'Apache Ignite documentation: External Storage'
    url: https://ignite.apache.org/docs/ignite2/latest/persistence/external-storage#write-behind-caching
    accessed: "2026-12-24"
    license: All rights reserved
    section: Write-Behind Caching
  - id: ms-hybrid-cache
    publisher: Microsoft
    title: 'ASP.NET Core documentation: HybridCache library'
    url: https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid?view=aspnetcore-11.0
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-caching-best-practices
    publisher: Amazon Web Services
    title: 'Amazon Web Services: Caching Best Practices'
    url: https://aws.amazon.com/caching/best-practices/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: redis-eviction
    publisher: Redis Ltd.
    title: 'Redis Documentation: Key eviction'
    url: https://redis.io/docs/latest/develop/reference/eviction/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: django-cache-versioning
    publisher: Django Software Foundation
    title: 'Django documentation: Django''s cache framework'
    url: https://docs.djangoproject.com/en/6.0/topics/cache/#cache-versioning
    accessed: "2026-12-24"
    license: All rights reserved
    section: Cache versioning
  - id: owasp-input-validation
    publisher: OWASP Foundation
    title: OWASP Input Validation Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: redis-scan
    publisher: Redis Ltd.
    title: 'Redis Documentation: SCAN'
    url: https://redis.io/docs/latest/commands/scan/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: redis-latency
    publisher: Redis Ltd.
    title: 'Redis Documentation: Diagnosing latency issues'
    url: https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Single threaded nature of Redis
---

# Redis cache-aside and stampedes

## In plain words

Whereas HTTP caching operates on `GET` responses at browsers and CDN edges, server-side **Redis caches** store fine-grained authenticated objects, rate-limit counters, and computed aggregates in memory alongside application services. [src:azure-caching-guidance] [src:aws-caching-overview] [src:rfc-9111-cache] Before placing a slow query behind Redis, inspect `EXPLAIN` plans and add the right B-tree index so that a cache miss for a few rows can use an index instead of a full-table scan on the primary database. [src:postgres-explain] [src:postgres-index-types]

In the **cache-aside (lazy loading)** pattern, the application reads Redis first; on a miss it queries the database, writes the result into Redis with an explicit TTL (`SETEX`), and returns it. [src:redis-query-caching] [src:redis-setex] On a write, the application updates the database first and then deletes (`DEL`) the stale cache key. [src:redis-docs] Deleting rather than calling `SET` avoids a race where two concurrent writers overwrite Redis out of database commit order. [src:facebook-memcache] [src:redis-docs] Alternative strategies include **write-through** (every DB write synchronously updates the cache) [src:azure-caching-guidance] and **write-behind** (writes buffer in cache and flush asynchronously, trading durability for write latency). [src:ignite-write-behind]

When a hot key expires under heavy concurrency, simultaneous misses trigger a **cache stampede**, sending identical recomputation queries to the database at once. [src:redis-docs] Backends bound concurrent misses on a single hot key by coalescing in-process misses onto one shared Promise (**single-flight coalescing**) [src:ms-hybrid-cache] [src:redis-docs] or acquiring a short Redis lease (`SET lock:k 1 NX PX 3000`, where `PX` sets a 3,000-millisecond expiration) so the lease holder recomputes the value while other callers wait briefly and read the key again [src:redis-docs] [src:facebook-memcache] [src:redis-set]; separately, adding random jitter to TTLs (`ttl + rand(0..30s)`) makes a cache avalanche, where many keys warmed together expire at the same instant, less likely. [src:aws-caching-best-practices]

## Picture

```quarry-visual
caption: In-process single-flight coalescing collapses concurrent cache misses inside a worker into one database query. [src:ms-hybrid-cache] [src:redis-docs]
alt: Sequence diagram grouping requests A and B into one participant (Req A+B) that misses in Redis, passes through SingleFlight to make one Postgres SQL query, writes Redis with TTL plus jitter, and returns the result to both callers.
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant A as Req A+B
        participant R as Redis
        participant L as SingleFlight
        participant DB as Postgres
        A->>R: GET product:9
        R-->>A: nil (miss)
        A->>L: coalesce key
        L->>DB: 1 SQL query
        DB-->>L: row
        L->>R: SETEX ttl+jitter
        L-->>A: return to A & B
    title: Cache-aside & stampede guard
  alt: Mermaid sequence diagram with Req A+B, Redis, SingleFlight, and Postgres participants illustrating single-flight cache-miss coalescing.
```

![Mermaid sequence diagram with Req A+B, Redis, SingleFlight, and Postgres participants illustrating single-flight cache-miss coalescing.](./assets/diagrams/redis-caching-and-stampedes-picture-1.svg)

## Why it works

A Redis cache that lacks TTLs can fill its memory limit, after which Redis evicts keys or refuses new cache writes [src:redis-eviction], and an unguarded hot key expiry can flood a database with concurrent recomputation queries. [src:redis-docs] [src:aws-caching-best-practices]

## The rule

Treat Redis as a disposable cache layer (never the sole source of truth for durable records) [src:azure-caching-guidance], set bounded TTLs with random jitter [src:aws-caching-best-practices], delete keys after database writes, coalesce concurrent misses to mitigate stampedes, and cache short-lived negative sentinels for missing IDs. [src:redis-docs]

## How to do it

1. Namespace keys with schema versions (`v2:user:42`) so readers switch to the new prefix on deploy without bulk key scans while older keys expire by TTL. Deploy writers that delete both keys first, and readers of the new prefix after that. A write that deletes only one key leaves old data under the other until its TTL ends. [src:django-cache-versioning] [src:redis-docs]
2. If the `DEL` fails after the database commit, retry it, for example from a queue. Until it succeeds or the TTL ends, readers get the old value.
3. Add random jitter (for example 10 to 20 percent) to cache TTLs so batches of keys populated together spread their expirations across a wider window. [src:aws-caching-best-practices]
4. Use single-flight Promises inside each process. For a lease across pods (`SET lock:k 1 NX PX <ms>`), choose a time longer than the recomputation usually takes: if the lease runs out early, a second caller starts the same query. [src:ms-hybrid-cache] [src:redis-docs] [src:redis-set]
5. Store a short-TTL sentinel (for example `"__NULL__"` for 15 s) for repeated lookups of missing IDs so subsequent lookups for that cached ID return from Redis instead of hitting SQL. [src:redis-docs]

## Worked example

```quarry-example
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/single-flight-cache-aside
  title: Coalesce concurrent async cache misses with an in-flight Promise map
  code: |
    const localCache = new Map();
    const inFlight = new Map();
    let dbHits = 0;

    async function fetchWithCoalesce(key) {
      if (localCache.has(key)) return { source: "cache", value: localCache.get(key) };
      if (inFlight.has(key)) {
        return { source: "coalesced", value: await inFlight.get(key) };
      }
      const work = Promise.resolve().then(() => {
        dbHits += 1;
        const row = `row:${key}:v1`;
        localCache.set(key, row);
        return row;
      }).finally(() => inFlight.delete(key));
      inFlight.set(key, work);
      return { source: "db", value: await work };
    }

    (async () => {
      const [r1, r2] = await Promise.all([fetchWithCoalesce("item:9"), fetchWithCoalesce("item:9")]);
      const r3 = await fetchWithCoalesce("item:9");
      console.log(r1.source, r2.source, r3.source, "sameValue=", r1.value === r2.value && r2.value === r3.value, "dbHits=", dbHits);
    })();
  stdin: ""
  output: |
    db coalesced cache sameValue= true dbHits= 1
  text: 'This in-memory simulation models cache-aside plus single-flight with a local `Map`: Request 1 starts an async fetch, Request 2 awaits the same in-flight `Promise` and receives the same row string, and Request 3 hits `localCache`. The three requests cost one database hit.'
```

## Trace

```quarry-trace
caption: Compare four Redis failure modes and how backend engineers mitigate each
columns:
- Failure mode
- Cause
- Mitigation
rows:
- cells:
  - Cache stampede
  - Hot key expires; many concurrent workers query DB at once
  - Single-flight coalescing in each process, plus a lease across pods.
  text: 'Coalescing covers one process only: ten pods that miss together can still send ten queries when they share no lease. [src:ms-hybrid-cache] [src:redis-docs]'
- cells:
  - Cache avalanche
  - Thousands of keys share identical TTL and expire together
  - Add random TTL jitter (`base + rand`) on every `SETEX`.
  text: For example, if a nightly warm-up writes 10,000 keys close together with an identical 300-second TTL, each key expires 300 seconds after it is written, so they can expire in a burst and subsequent cache misses can send a burst of queries to PostgreSQL; random TTL jitter (such as 0 to 30 seconds) spreads out the expirations. [src:aws-caching-best-practices]
- cells:
  - Cache penetration
  - Traffic keeps asking for IDs that do not exist, so every lookup misses
  - Validate ID format + cache short-TTL null sentinels.
  text: Rejecting malformed IDs early [src:owasp-input-validation] and caching short-TTL sentinels keeps repeated lookups for those missing IDs from hitting the primary database. [src:redis-docs]
- cells:
  - Stale write race
  - Two updates overwrite cache out of DB commit order
  - Commit DB first, then `DEL` key (never blind `SET`).
  text: Deletion invalidates the cached value; a reader arriving between commit and deletion can hit the old entry, and an in-flight reader can repopulate it with stale data after deletion, so bounded TTLs remain necessary. [src:azure-caching-guidance] [src:facebook-memcache] [src:redis-docs]
```

## The trap

Calling `KEYS *` in production Redis to invalidate keys by pattern blocks Redis's single-threaded command loop until the whole keyspace is scanned, so on a large keyspace every request that needs that Redis instance waits. [src:redis-scan] [src:redis-latency] Always track explicit keys, bump a version prefix (`v3:catalog:...`), or use incremental `SCAN` off the hot path. [src:redis-scan] [src:django-cache-versioning]

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/qc-delete-not-set
  q: Under cache-aside, Request A commits `price = 10` to PostgreSQL and pauses; Request B commits `price = 12` and runs `SET item:4 12` in Redis; Request A then resumes and runs `SET item:4 10`. What state results, and how does `DEL` on write alter this race?
  a: Redis ends up storing stale `10` even though PostgreSQL committed `12` last. Calling `DEL item:4` after each DB commit avoids that write-write overwrite race, leaving the key empty until a read reloads from SQL (bounded TTLs remain necessary in case an in-flight read repopulates stale data).
  why: Two deletes leave the same empty key in either order, while the last `SET` to reach Redis wins, whichever transaction committed last.
  cite: facebook-memcache
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/qc-ttl-jitter
  q: At midnight, a hot homepage key `featured:home` expires under heavy concurrency while bots flood `/users/:id` with malformed IDs (`user:not-a-uuid`) and repeated lookups for the same valid-format nonexistent UUID (`user:550e8400-e29b-41d4-a716-446655440000`). Which Redis mitigation addresses the hot key versus the bot lookups?
  a: Guard `featured:home` against a cache stampede with in-process single-flight coalescing (plus an optional short Redis `NX PX` lease across pods). For the bot traffic, reject malformed IDs via format validation before querying Redis or SQL, and cache short-TTL null sentinels such as `"__NULL__"` so repeated lookups for those nonexistent IDs stop hitting PostgreSQL.
  why: Coalescing collapses concurrent misses for one valid key into one database fetch for each process (or one in all when a lease covers the pods), whereas early format validation drops malformed IDs and short-TTL sentinels absorb repeated misses for nonexistent IDs.
  cite: redis-docs
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/qc-keys-star
  q: A backend deploy changes the JSON shape cached under `v1:user:<id>` across a large Redis keyspace. How can the new release transition callers off the old entries without issuing a blocking pattern scan on the hot path?
  a: 'First deploy writers that delete both the `v1:user:<id>` key and a new `v2:user:<id>` key on every write. Then switch readers to the `v2:` prefix: new code fills fresh entries, and the old keys expire by their TTLs (use incremental `SCAN` off the hot path only if you need to clean up early).'
  why: Bumping a version prefix avoids blocking Redis's single-threaded command loop with a synchronous `KEYS` scan and lets old and new releases coexist during rollout.
  cite: django-cache-versioning
```
