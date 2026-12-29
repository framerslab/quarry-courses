---
id: cd9d013c-055f-5011-8d27-5fc7cde52586
slug: rest-resources-pagination-openapi
title: REST resources, cursors, OpenAPI
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: openapi-spec
    publisher: OpenAPI Initiative / Linux Foundation
    title: OpenAPI Specification (REST Contract & Schema Standard)
    url: https://spec.openapis.org/oas/latest.html
    accessed: "2026-12-09"
  - id: geewax-api
    publisher: Manning Publications
    title: 'JJ Geewax: API Design Patterns (Pagination, Resources, Versioning)'
    url: https://www.manning.com/books/api-design-patterns
    accessed: "2026-12-09"
  - id: rfc-9110-http
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    accessed: "2026-12-09"
  - id: rfc-9745-deprecation
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9745: The Deprecation HTTP Response Header Field'
    url: https://www.rfc-editor.org/rfc/rfc9745.html
    accessed: "2026-12-10"
  - id: rfc-8594-sunset
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 8594: The Sunset HTTP Header Field'
    url: https://www.rfc-editor.org/rfc/rfc8594.html
    accessed: "2026-12-10"
---

# REST resources, cursors, OpenAPI

## In plain words

REST APIs build on HTTP methods and status codes by naming collections as plural nouns rather than verbs (`/v1/orders`, `/v1/orders/{orderId}/items`) and letting the HTTP method express the operation. Keep nesting shallow (at most one parent-child hop) so URLs stay stable when ownership rules evolve, and express optional views through query parameters (`?status=open&sort=-created_at`). [src:geewax-api] [src:openapi-spec]

Large collections must never return unbounded arrays. **Offset pagination** (`?limit=20&offset=10000`) forces the database to scan and discard 10,000 rows on every request and shifts page windows (duplicating or skipping rows) whenever new records are inserted between pages. **Keyset pagination** orders rows deterministically with `ORDER BY created_at DESC, id DESC LIMIT N` and passes the last seen tuple as a cursor predicate (`WHERE (created_at, id) < ($1, $2)`). With a matching B-tree index, fetching `k` rows typically costs `O(log N + k)` (where `N` is the number of indexed rows) instead of scanning discarded offset rows, and anchoring on the last seen sort tuple avoids page-shift duplicates when new records arrive at the top of the feed. [src:geewax-api]

Because JSON serialization drops `undefined` values and turns dates into ISO strings, every API contract should validate serialized payloads explicitly against an **OpenAPI** schema. Publish versioned paths (`/v1/...`) for breaking changes, evolve contracts additively with new optional fields, document field retirements in the OpenAPI contract, and use `Deprecation` and `Sunset` response headers (which apply to the response's resource by default unless a broader header scope is explicitly defined) when retiring resources. [src:openapi-spec] [src:rfc-9745-deprecation] [src:rfc-8594-sunset]

## Picture

```quarry-visual
caption: Fetching k rows with a matching B-tree index via keyset cursor typically costs O(log N + k) (where N is the number of indexed rows), anchoring pages to the last seen sort tuple; an opaque token's deep-page cost and live-insert behavior depend on the underlying pagination strategy. [src:geewax-api]
alt: Three-column comparison table contrasting Offset SQL, Keyset cursor, and Opaque token across Deep page cost and Live inserts, highlighting the Keyset cursor and Opaque token rows. [src:geewax-api]
drawing:
  kind: value_rows
  params:
    headings:
    - Strategy
    - Deep page cost
    - Live inserts
    rows:
    - - Offset SQL
      - Scan offset+k
      - Shifts pages
    - - Keyset cursor
      - Seek O(logN+k)
      - Tuple anchored
    - - Opaque token
      - By strategy
      - By strategy
    focus:
    - 2
    - 3
  alt: Three-column table showing Offset SQL scans offset + k rows and shifts pages under inserts, Keyset cursor performs a B-tree seek anchored to the sort tuple, and Opaque token depends on the underlying pagination strategy for both deep page cost and live inserts. [src:geewax-api]
```

![Three-column table showing Offset SQL scans offset + k rows and shifts pages under inserts, Keyset cursor performs a B-tree seek anchored to the sort tuple, and Opaque token depends on the underlying pagination strategy for both deep page cost and live inserts.](./assets/diagrams/rest-resources-pagination-openapi-picture-1.svg)

## Why it works

Consistent noun hierarchies, opaque cursors, and a machine-readable OpenAPI contract make API changes explicit and verifiable for downstream SDKs, mobile apps, and partner integrations as datasets grow from hundreds to millions of rows. [src:openapi-spec] [src:geewax-api]

## The rule

Model resources as plural nouns, cap page sizes with an API-defined maximum, use keyset/cursor pagination with a unique tie-breaker column on live feeds, and treat your OpenAPI document as the single source of truth for request, response, and error shapes. [src:openapi-spec] [src:geewax-api]

## How to do it

1. Name collections with plural lowercase nouns (`/v1/projects`, `/v1/projects/{id}/tasks`) and avoid verb paths like `/getProjectById`. [src:geewax-api]
2. Allowlist filterable and sortable fields explicitly (`status`, `created_at`), mapping allowed filter keys to indexed `WHERE` predicates and allowed sort keys to indexed `ORDER BY` expressions rather than interpolating client input into SQL. [src:geewax-api]
3. Fetch `limit + 1` rows in keyset queries, set `has_more` when the extra row exists, discard that extra row before returning the first `limit` rows, and build `next_cursor` from the last returned row (not the discarded extra row) to avoid running a separate `COUNT(*)` query on every page. [src:geewax-api]
4. Encode the cursor tuple (`created_at` and unique `id`) as an opaque base64url token and document it as opaque so callers pass it back verbatim instead of parsing internal column names. [src:geewax-api]
5. Run automated OpenAPI schema diff and validation checks in CI so unintended removals, renames, or type narrowing on existing `/v1` operations fail before deploy, and mark retiring fields `deprecated: true` in the OpenAPI document so callers can migrate before `/v2`. [src:openapi-spec]

## Worked example

```quarry-example
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/offset-vs-keyset-drift
  title: Observe offset duplication versus stable keyset cursor pagination
  code: |
    const feed = [
      { id: 105, title: "e" },
      { id: 104, title: "d" },
      { id: 103, title: "c" },
      { id: 102, title: "b" }
    ];

    const page1 = feed.slice(0, 2);
    const cursor = page1[page1.length - 1].id;

    // A new post arrives at the top of the feed before page 2 is fetched.
    feed.unshift({ id: 106, title: "f" });

    const offsetPage2 = feed.slice(2, 4).map((r) => r.id);
    const keysetPage2 = feed.filter((r) => r.id < cursor).slice(0, 2).map((r) => r.id);

    console.log("Page 1 IDs:", page1.map((r) => r.id).join(","));
    console.log("Offset page 2:", offsetPage2.join(","));
    console.log("Keyset page 2:", keysetPage2.join(","));
  stdin: ""
  output: |
    Page 1 IDs: 105,104
    Offset page 2: 104,103
    Keyset page 2: 103,102
  text: Inserting record `106` shifts every index right by one, so `OFFSET 2` serves record `104` a second time. Filtering strictly by `id < 104` (the cursor from page 1) returns `103, 102` without duplicating `104`. [src:geewax-api]
```

## Trace

```quarry-trace
caption: Map common REST contract operations to OpenAPI paths, verbs, and rules
columns:
- Operation
- HTTP request
- Response
- Contract rule
rows:
- cells:
  - List orders
  - '`GET /v1/orders?limit=20&cursor=...`'
  - '`200` + `{data, next_cursor}`'
  - 'Enforce an API-chosen maximum `limit` (sample cap: 100) and deterministic `ORDER BY`. [src:geewax-api]'
  text: Returning a top-level object (`{data, next_cursor}`) lets you add pagination metadata compatibly when existing clients tolerate unknown response fields; clients that reject unknown fields can break when metadata is added. [src:geewax-api]
- cells:
  - Create order
  - '`POST /v1/orders`'
  - '`201` + `Location`'
  - Validate required body fields against OpenAPI request schema. [src:openapi-spec]
  text: RFC 9110 defines `422 Unprocessable Content`; returning `422` for schema-invalid JSON (including invalid types and unknown fields disallowed by the schema) is a common API contract choice before persisting. [src:rfc-9110-http] [src:openapi-spec]
- cells:
  - Update status
  - '`PATCH /v1/orders/42`'
  - '`200` + updated resource'
  - Allow only mutable fields; ignore or reject read-only fields like `id`.
  text: Explicit field allowlists keep partial updates aligned with the OpenAPI contract. [src:openapi-spec]
- cells:
  - Retire resource
  - '`GET /v1/legacy-reports/42` (retiring endpoint)'
  - '`Deprecation` + `Sunset` headers'
  - Publish the retirement timeline via `Deprecation` (RFC 9745) and `Sunset` (RFC 8594), documenting explicitly in OpenAPI if the scope extends beyond that resource. [src:rfc-9745-deprecation] [src:rfc-8594-sunset]
  text: Use resource-level `Deprecation` and `Sunset` headers when retiring an endpoint like `/v1/legacy-reports/{id}`; if only one property inside `/v1/orders` is retiring while the route stays active, mark that field deprecated in OpenAPI instead and schedule removal for `/v2`. [src:openapi-spec] [src:rfc-9745-deprecation] [src:rfc-8594-sunset]
```

## The trap

Using a non-unique column like `created_at` alone as a cursor drops rows that share the exact same timestamp. Always pair the sort column with a unique primary key (`WHERE (created_at, id) < ($1, $2)`), and avoid returning bare JSON arrays at the top level because you cannot add pagination cursors later without breaking callers. [src:geewax-api]

## Quick checks

```quarry-quick
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/qc-tiebreaker
  q: 'A feed ordered by `created_at DESC, id DESC` with `limit=2` has three rows: `(10:00, id=50)`, `(10:00, id=49)`, and `(10:00, id=48)`. Page 1 returns `id=50` and `id=49`. What happens to `id=48` if page 2 queries `WHERE created_at < ''10:00''`, and what tuple predicate returns `id=48` cleanly?'
  a: '`WHERE created_at < ''10:00''` skips `id=48` completely because its timestamp equals `''10:00''`. Use the composite tuple predicate `WHERE (created_at, id) < (''10:00'', 49)` so page 2 starts at `(10:00, id=48)`.'
  why: Comparing the `(created_at, id)` pair breaks timestamp ties deterministically in SQL, keeping every remaining row with the boundary timestamp and a smaller `id` on page 2.
  cite: geewax-api
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/qc-breaking-change
  q: 'For existing `/v1` clients that ignore unknown response fields, which JSON change preserves compatibility: adding a new optional `currency` field, or renaming `amount` to `total_cents`?'
  a: Adding the optional `currency` field preserves compatibility for clients that tolerate unknown fields; renaming `amount` breaks existing callers (and even additive fields can break strict clients that reject unknown properties).
  why: Callers reading `amount` break immediately when that key disappears, whereas clients tolerant of unknown properties continue parsing responses carrying additive optional fields.
  cite: openapi-spec
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/qc-limit-plus-one
  q: A client requests `GET /v1/orders?limit=2`. Your `limit + 1` keyset query returns rows with IDs `[105, 104, 103]`. Which IDs should the API return, what is `has_more`, and which ID encodes `next_cursor`?
  a: 'Return `[105, 104]`, set `has_more: true` (because 3 rows came back for `limit = 2`), discard row `103`, and encode `104` (the last returned row) into `next_cursor`.'
  why: Encoding the discarded third row (`103`) as the cursor would skip `103` on the next page when filtering strictly past the cursor.
  cite: geewax-api
```
