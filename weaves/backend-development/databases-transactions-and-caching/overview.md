---
id: "25e3c0f4-3db4-5923-8c44-76de0e718339"
slug: overview
title: Databases, transactions, and caching
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/databases-transactions-and-caching
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - parameterized-sql-and-pooling
  - transactions-isolation-migrations
  - http-caching-etags-and-cdns
  - redis-caching-and-stampedes
---

# Databases, transactions, and caching

## The story

Connect services to databases with parameterized queries, bounded connection pools, N+1 batching, transactional locking, expand-contract schema migrations, HTTP/CDN ETags, and Redis cache-aside stampede guards.

## Vocabulary

```quarry-vocab
- id: connection-pool
  term: Connection pool
  plain: A bounded set of already-open database connections reused across requests instead of opening a new TCP and TLS connection per request, while capping open connections.
- id: n-plus-one-query
  term: N+1 query problem
  plain: Running one query to fetch N parent rows followed by N separate child queries in a loop, multiplying network round trips linearly with page size.
- id: expand-contract
  term: Expand-and-contract migration
  plain: A multi-step schema change that adds backward-compatible columns, dual-writes and backfills data, switches readers, and drops legacy columns only after older app versions stop referencing them.
- id: etag
  term: ETag
  plain: An HTTP response validator representing a resource version; clients send it in If-None-Match so the origin can answer 304 Not Modified with an empty body when the version matches.
- id: cache-stampede
  term: Cache stampede
  plain: A thundering herd of concurrent cache misses on an expired hot key that simultaneously flood the underlying database with identical queries.
```
