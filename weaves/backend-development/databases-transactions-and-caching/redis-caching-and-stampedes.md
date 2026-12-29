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
    title: 'Redis Documentation: Client-Side & Server-Side Caching, TTLs, and Eviction Policies'
    url: https://redis.io/docs/latest/develop/use/patterns/
    accessed: "2026-12-09"
  - id: kleppmann-ddia
    publisher: O'Reilly Media
    title: 'Martin Kleppmann: Designing Data-Intensive Applications'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
---

# Redis cache-aside and stampedes

## In plain words

Whereas HTTP caching operates on `GET` responses at browsers and CDN edges, server-side **Redis caches** store fine-grained authenticated objects, rate-limit counters, and computed aggregates in memory alongside application services. Before placing a slow query behind Redis, inspect `EXPLAIN` plans and add the right B-tree index so cache misses execute indexed lookups instead of full-table scans on the primary database. [src:redis-docs] [src:kleppmann-ddia]

In the **cache-aside (lazy loading)** pattern, the application reads Redis first; on a miss it queries the database, writes the result into Redis with an explicit TTL (`SETEX`), and returns it. On a write, the application updates the database first and then deletes (`DEL`) the stale cache key. Deleting rather than calling `SET` avoids a race where two concurrent writers overwrite Redis out of database commit order. Alternative strategies include **write-through** (every DB write synchronously updates the cache) and **write-behind** (writes buffer in cache and flush asynchronously, trading durability for write latency). [src:redis-docs]

When a hot key expires under heavy concurrency, simultaneous misses trigger a **cache stampede**, sending identical recomputation queries to the database at once. Backends bound concurrent misses on a single hot key by coalescing in-process misses onto one shared Promise (**single-flight coalescing**) or acquiring a short Redis lease (`SET lock:k 1 NX PX 3000`, where `PX` sets a 3,000-millisecond expiration) so the lease holder recomputes the value while other callers wait briefly or serve stale data until the lease expires; separately, adding random jitter to TTLs (`ttl + rand(0..30s)`) prevents a cache avalanche where many keys warmed together expire at the same instant. [src:redis-docs] [src:kleppmann-ddia]

## Picture

```quarry-visual
caption: In-process single-flight coalescing collapses concurrent cache misses inside a worker into one database query. [src:redis-docs]
alt: Sequence diagram grouping requests A and B into one participant (Req A+B) that misses in Redis, passes through SingleFlight to make one Postgres SQL query, writes Redis with TTL plus jitter, and returns the result to both callers. [src:redis-docs]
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
  alt: Mermaid sequence diagram with Req A+B, Redis, SingleFlight, and Postgres participants illustrating single-flight cache-miss coalescing. [src:redis-docs]
```

![Mermaid sequence diagram with Req A+B, Redis, SingleFlight, and Postgres participants illustrating single-flight cache-miss coalescing.](./assets/diagrams/redis-caching-and-stampedes-picture-1.svg)

## Why it works

A Redis cache that lacks TTLs fills memory until evictions become unpredictable, and an unguarded hot key expiry can flood a database with concurrent recomputation queries and trigger an availability outage. [src:redis-docs]

## The rule

Treat Redis as a disposable cache layer (never the sole source of truth for durable records), set bounded TTLs with random jitter, delete keys after database writes, coalesce concurrent misses to mitigate stampedes, and cache short-lived negative sentinels for missing IDs. [src:redis-docs]

## How to do it

1. Namespace keys with schema versions (`v2:user:42`) so readers switch to the new prefix on deploy without bulk key scans while older keys expire by TTL. [src:redis-docs]
2. On write, commit the database transaction first and `DEL` the affected Redis key afterward rather than calling `SET` with potentially racing data. [src:redis-docs]
3. Add random jitter (for example 10 to 20 percent) to cache TTLs so batches of keys populated together spread their expirations across a wider window. [src:redis-docs]
4. Use in-process single-flight Promises (and optional Redis `SET lock:k 1 NX PX <ms>` leases across pods) so concurrent callers sharing an in-flight operation or valid lease trigger one database query rather than one per caller. [src:redis-docs]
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
  text: 'This in-memory simulation models cache-aside plus single-flight with a local `Map`: Request 1 starts an async fetch (`dbHits = 1`), Request 2 awaits the same in-flight `Promise` and receives the same row string, and Request 3 hits `localCache`. [src:redis-docs]'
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
  - Single-flight coalescing + lease lock or early refresh.
  text: Limits recomputation to one database query for callers sharing an in-flight operation or active lease. [src:redis-docs]
- cells:
  - Cache avalanche
  - Thousands of keys share identical TTL and expire together
  - Add random TTL jitter (`base + rand`) on every `SETEX`.
  text: For example, if a nightly warm-up writes 10,000 keys close together with an identical 300-second TTL, each key expires 300 seconds after it is written, so they can expire in a burst and subsequent cache misses can send a burst of queries to PostgreSQL; random TTL jitter (such as 0 to 30 seconds) spreads out the expirations. [src:redis-docs]
- cells:
  - Cache penetration
  - Traffic requests random non-existent IDs that always miss
  - Validate ID format + cache short-TTL null sentinels.
  text: Rejecting malformed IDs early and caching short-TTL sentinels keeps repeated lookups for those missing IDs from hitting the primary database. [src:redis-docs]
- cells:
  - Stale write race
  - Two updates overwrite cache out of DB commit order
  - Commit DB first, then `DEL` key (never blind `SET`).
  text: Deletion invalidates the cached value; a reader arriving between commit and deletion can hit the old entry, and an in-flight reader can repopulate it with stale data after deletion, so bounded TTLs remain necessary. [src:redis-docs]
```

## The trap

Calling `KEYS *` in production Redis to invalidate keys by pattern blocks Redis's single-threaded command loop for seconds and freezes every connected API pod. Always track explicit keys, bump a version prefix (`v3:catalog:...`), or use incremental `SCAN` off the hot path. [src:redis-docs]

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/qc-delete-not-set
  q: Under cache-aside, Request A commits `price = 10` to PostgreSQL and pauses; Request B commits `price = 12` and runs `SET item:4 12` in Redis; Request A then resumes and runs `SET item:4 10`. What state results, and how does `DEL` on write alter this race?
  a: Redis ends up storing stale `10` even though PostgreSQL committed `12` last. Calling `DEL item:4` after each DB commit avoids that write-write overwrite race, leaving the key empty until a read reloads from SQL (bounded TTLs remain necessary in case an in-flight read repopulates stale data).
  why: Deleting a key is commutative across concurrent writers, whereas `SET` reflects whichever worker reaches Redis last rather than which SQL transaction committed last.
  cite: redis-docs
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/qc-ttl-jitter
  q: At midnight, a hot homepage key `featured:home` expires under heavy concurrency while bots flood `/users/:id` with malformed IDs (`user:not-a-uuid`) and repeated lookups for the same valid-format nonexistent UUID (`user:550e8400-e29b-41d4-a716-446655440000`). Which Redis mitigation addresses the hot key versus the bot lookups?
  a: Guard `featured:home` against a cache stampede with in-process single-flight coalescing (plus an optional short Redis `NX PX` lease across pods). For the bot traffic, reject malformed IDs via format validation before querying Redis or SQL, and cache short-TTL null sentinels such as `"__NULL__"` so repeated lookups for those nonexistent IDs stop hitting PostgreSQL.
  why: Coalescing collapses concurrent misses for one valid key into a single database fetch, whereas early format validation drops malformed IDs and short-TTL sentinels absorb repeated misses for nonexistent IDs.
  cite: redis-docs
- id: backend-development/databases-transactions-and-caching/redis-caching-and-stampedes/qc-keys-star
  q: A backend deploy changes the JSON shape cached under `v1:user:<id>` across a large Redis keyspace. How can the new release transition callers off the old entries without issuing a blocking pattern scan on the hot path?
  a: Switch readers and writers to a new namespace prefix such as `v2:user:<id>` so new code populates fresh entries immediately while old `v1:` keys expire via their TTLs (using incremental `SCAN` off the hot path only if early cleanup is needed).
  why: Bumping a version prefix avoids blocking Redis's single-threaded command loop with a synchronous `KEYS` scan and lets old and new releases coexist during rollout.
  cite: redis-docs
```
