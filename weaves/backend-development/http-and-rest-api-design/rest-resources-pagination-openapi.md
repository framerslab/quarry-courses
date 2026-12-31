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
  - id: zalando-api-guidelines
    publisher: Zalando
    title: Zalando RESTful API and Event Guidelines
    url: https://opensource.zalando.com/restful-api-guidelines/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: azure-api-design
    publisher: Microsoft
    title: 'Azure Architecture Center: Web API design best practices'
    url: https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design
    accessed: "2026-12-24"
    license: All rights reserved
  - id: winand-paging
    publisher: Markus Winand
    title: 'Use The Index, Luke: Paging Through Results'
    url: https://use-the-index-luke.com/sql/partial-results/fetch-next-page
    accessed: "2026-12-24"
    license: All rights reserved
  - id: winand-btree
    publisher: Markus Winand
    title: 'Use The Index, Luke: The Search Tree (B-Tree) Makes the Index Fast'
    url: https://use-the-index-luke.com/sql/anatomy/the-tree
    accessed: "2026-12-24"
    license: All rights reserved
  - id: winand-top-n
    publisher: Markus Winand
    title: 'Use The Index, Luke: Querying Top-N Rows'
    url: https://use-the-index-luke.com/sql/partial-results/top-n-queries
    accessed: "2026-12-24"
    license: All rights reserved
  - id: laravel-pagination
    publisher: Laravel
    title: 'Laravel for Rust documentation: Database: Pagination'
    url: https://laravel.com/rust/docs/main/pagination#cursor-pagination
    accessed: "2026-12-24"
    license: All rights reserved
    section: Cursor pagination
  - id: google-aip-158
    publisher: Google
    title: 'API Improvement Proposals: AIP-158, Pagination'
    url: https://google.aip.dev/158
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: owasp-sql-injection
    publisher: OWASP Foundation
    title: OWASP SQL Injection Prevention Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: mdn-json-stringify
    publisher: Mozilla
    title: 'MDN Web Docs: JSON.stringify()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
  - id: owasp-api-bopla
    publisher: OWASP Foundation
    title: 'OWASP API Security Top 10 (2023): API3 Broken Object Property Level Authorization'
    url: https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: oasdiff
    publisher: oasdiff
    title: 'OpenAPI Breaking Changes: The Complete List of Rules'
    url: https://www.oasdiff.com/docs/breaking-changes
    accessed: "2026-12-24"
    license: All rights reserved
  - id: github-rest-errors
    publisher: GitHub
    title: 'GitHub Docs: Troubleshooting the REST API'
    url: https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# REST resources, cursors, OpenAPI

## In plain words

REST APIs build on HTTP methods and status codes by naming collections as plural nouns rather than verbs (`/v1/orders`, `/v1/orders/{orderId}/items`) and letting the HTTP method express the operation. Keep nesting shallow (at most one parent-child hop) so URLs stay stable when ownership rules evolve, and express optional views through query parameters (`?status=open&sort=-created_at`). [src:azure-api-design] [src:zalando-api-guidelines]

Large collections must never return unbounded arrays. **Offset pagination** (`?limit=20&offset=10000`) makes the database read and discard up to 10,000 rows before the page starts, and shifts the page window when a record ahead of the next page is inserted or deleted between two requests, which repeats or skips a row. [src:zalando-api-guidelines] [src:winand-paging] [src:laravel-pagination] **Keyset pagination** orders rows deterministically with `ORDER BY created_at DESC, id DESC LIMIT k` and passes the last seen tuple as a cursor predicate (`WHERE (created_at, id) < ($1, $2)`); make both columns `NOT NULL`, because a comparison that reaches a `NULL` is neither true nor false, and the row is then left out. With a matching B-tree index, fetching `k` rows typically costs `O(log N + k)` (where `N` is the number of indexed rows) instead of scanning discarded offset rows, and anchoring on the last seen sort tuple avoids page-shift duplicates when new records arrive at the top of the feed. [src:winand-paging] [src:winand-btree] [src:winand-top-n]

Because `JSON.stringify` leaves out object properties whose value is `undefined`, turns `undefined` array items into `null`, and turns valid dates into ISO strings, check the serialized payload, rather than the object in memory, against an **OpenAPI** schema. [src:mdn-json-stringify] [src:owasp-api-bopla] [src:openapi-spec] Publish versioned paths (`/v1/...`) for breaking changes, evolve contracts additively with new optional fields, document field retirements in the OpenAPI contract, [src:azure-api-design] [src:zalando-api-guidelines] and use `Deprecation` and `Sunset` response headers (which apply to the response's resource by default unless a broader header scope is explicitly defined) when retiring resources. [src:rfc-9745-deprecation] [src:rfc-8594-sunset]

## Picture

```quarry-visual
caption: Fetching k rows with a matching B-tree index via keyset cursor typically costs O(log N + k) (where N is the number of indexed rows), anchoring pages to the last seen sort tuple; [src:winand-btree] [src:winand-top-n] [src:winand-paging] an opaque token's deep-page cost and live-insert behavior depend on the underlying pagination strategy.
alt: Three-column comparison table contrasting Offset SQL, Keyset cursor, and Opaque token across Deep page cost and Live inserts, highlighting the Keyset cursor and Opaque token rows.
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
  alt: Three-column table showing Offset SQL scans offset + k rows and shifts pages under inserts, Keyset cursor performs a B-tree seek anchored to the sort tuple, and Opaque token depends on the underlying pagination strategy for both deep page cost and live inserts.
```

![Three-column table showing Offset SQL scans offset + k rows and shifts pages under inserts, Keyset cursor performs a B-tree seek anchored to the sort tuple, and Opaque token depends on the underlying pagination strategy for both deep page cost and live inserts.](./assets/diagrams/rest-resources-pagination-openapi-picture-1.svg)

## Why it works

A machine-readable OpenAPI contract lets tools generate client SDKs and test the API against one description, and an opaque cursor leaves you free to change how the server pages without breaking SDKs, mobile apps, or partner integrations. [src:openapi-spec] [src:google-aip-158]

## The rule

Model resources as plural nouns, cap page sizes with an API-defined maximum, [src:azure-api-design] use keyset/cursor pagination with a unique tie-breaker column on live feeds, [src:zalando-api-guidelines] and treat your OpenAPI document as the single source of truth for request, response, and error shapes. [src:zalando-api-guidelines] [src:openapi-spec]

## How to do it

1. Name collections with plural lowercase nouns (`/v1/projects`, `/v1/projects/{id}/tasks`) and avoid verb paths like `/getProjectById`. [src:azure-api-design] [src:zalando-api-guidelines]
2. Allowlist filterable and sortable fields explicitly (`status`, `created_at`), mapping allowed filter keys to indexed `WHERE` predicates and allowed sort keys to indexed `ORDER BY` expressions rather than interpolating client input into SQL. [src:owasp-sql-injection] [src:laravel-pagination] [src:winand-paging]
3. Fetch `limit + 1` rows in keyset queries, set `has_more` when the extra row exists, discard that extra row before returning the first `limit` rows, and build `next_cursor` from the last returned row (not the discarded extra row) to avoid running a separate `COUNT(*)` query on every page. [src:laravel-pagination] [src:winand-paging]
4. Encode the cursor tuple (`created_at` and unique `id`) as a URL-safe token, such as base64url, and document it as opaque so callers pass it back verbatim instead of parsing internal column names; base64url does not hide the contents, so encrypt a token whose contents must stay private. [src:zalando-api-guidelines] [src:google-aip-158]
5. Run automated OpenAPI schema diff and validation checks in CI so unintended removals, renames, or type narrowing on existing `/v1` operations fail before deploy, [src:oasdiff] [src:zalando-api-guidelines] [src:azure-api-design] and mark retiring fields `deprecated: true` in the OpenAPI document so callers can migrate before `/v2`. [src:zalando-api-guidelines]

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
  text: Inserting record `106` shifts every index right by one, so `OFFSET 2` serves record `104` a second time. Filtering strictly by `id < 104` (the cursor from page 1) returns `103, 102` without duplicating `104`.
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
  - 'Enforce an API-chosen maximum `limit` (sample cap: 100) and deterministic `ORDER BY`. [src:azure-api-design] [src:winand-paging]'
  text: Returning a top-level object (`{data, next_cursor}`) lets you add pagination metadata compatibly when existing clients tolerate unknown response fields; clients that reject unknown fields can break when metadata is added. [src:zalando-api-guidelines] [src:azure-api-design]
- cells:
  - Create order
  - '`POST /v1/orders`'
  - '`201` + `Location`'
  - Validate required body fields against OpenAPI request schema. [src:openapi-spec]
  text: RFC 9110 defines `422 Unprocessable Content`; [src:rfc-9110-http] returning `422` before persisting, for JSON that leaves out a required field or gives a value of the wrong type, is an API contract choice that GitHub's REST API makes, for example. [src:github-rest-errors]
- cells:
  - Update status
  - '`PATCH /v1/orders/42`'
  - '`200` + updated resource'
  - Allow only mutable fields; ignore or reject read-only fields like `id`.
  text: Explicit field allowlists keep a partial update to the properties that the client may change. [src:owasp-api-bopla]
- cells:
  - Retire resource
  - '`GET /v1/legacy-reports/42` (retiring endpoint)'
  - '`Deprecation` + `Sunset` headers'
  - Publish the retirement timeline via `Deprecation` (RFC 9745) and `Sunset` (RFC 8594), documenting explicitly in OpenAPI if the scope extends beyond that resource. [src:rfc-9745-deprecation] [src:rfc-8594-sunset]
  text: If only one property inside `/v1/orders` is retiring while the route stays active, mark that field deprecated in OpenAPI instead and schedule its removal for `/v2`. [src:zalando-api-guidelines]
```

## The trap

A non-unique column like `created_at` alone as a cursor can skip rows that share the timestamp of the last returned row. Always pair the sort column with a unique primary key (`WHERE (created_at, id) < ($1, $2)`), [src:winand-paging] and avoid returning bare JSON arrays at the top level because you cannot add a field such as `next_cursor` to an array body later without breaking callers. [src:zalando-api-guidelines]

## Quick checks

```quarry-quick
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/qc-tiebreaker
  q: 'A feed ordered by `created_at DESC, id DESC` with `limit=2` has three rows (all of one day, so the date is left out here): `(10:00, id=50)`, `(10:00, id=49)`, and `(10:00, id=48)`. Page 1 returns `id=50` and `id=49`. What happens to `id=48` if page 2 queries `WHERE created_at < ''10:00''`, and what tuple predicate returns `id=48` cleanly?'
  a: '`WHERE created_at < ''10:00''` skips `id=48` completely because its timestamp equals `''10:00''`. Use the composite tuple predicate `WHERE (created_at, id) < (''10:00'', 49)` so page 2 starts at `(10:00, id=48)`.'
  why: Comparing the `(created_at, id)` pair breaks timestamp ties deterministically in SQL, keeping every remaining row with the boundary timestamp and a smaller `id` on page 2.
  cite: winand-paging
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/qc-breaking-change
  q: 'For existing `/v1` clients that ignore unknown response fields, which JSON change preserves compatibility: adding a new optional `currency` field, or renaming `amount` to `total_cents`?'
  a: Adding the optional `currency` field preserves compatibility for clients that tolerate unknown fields; renaming `amount` breaks existing callers (and even additive fields can break strict clients that reject unknown properties).
  why: 'A client looks fields up by name: it skips a key it never asks for, but finds no value under a name that is gone.'
  cite: zalando-api-guidelines
- id: backend-development/http-and-rest-api-design/rest-resources-pagination-openapi/qc-limit-plus-one
  q: A client requests `GET /v1/orders?limit=2`. Your `limit + 1` keyset query returns rows with IDs `[105, 104, 103]`. Which IDs should the API return, what is `has_more`, and which ID encodes `next_cursor`?
  a: 'Return `[105, 104]`, set `has_more: true` (because 3 rows came back for `limit = 2`), discard row `103`, and encode `104` (the last returned row) into `next_cursor`.'
  why: Encoding the discarded third row (`103`) as the cursor would skip `103` on the next page when filtering strictly past the cursor.
  cite: laravel-pagination
```
