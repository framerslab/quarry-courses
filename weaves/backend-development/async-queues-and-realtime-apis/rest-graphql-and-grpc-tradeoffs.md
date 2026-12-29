---
id: "4a19b986-65b4-5c49-a150-ab521d15f14e"
slug: rest-graphql-and-grpc-tradeoffs
title: REST, GraphQL, and gRPC tradeoffs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: graphql-spec
    publisher: GraphQL Foundation
    title: GraphQL Specification & Best Practices (Batching, Security, Errors)
    url: https://spec.graphql.org/
    accessed: "2026-12-09"
  - id: grpc-docs
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'gRPC Documentation: Core Concepts, HTTP/2, Protobuf, and Deadlines'
    url: https://grpc.io/docs/what-is-grpc/core-concepts/
    accessed: "2026-12-09"
  - id: helsinki-fso
    publisher: University of Helsinki
    title: 'Full Stack Open: Backend APIs and GraphQL'
    url: https://fullstackopen.com/en/
    accessed: "2026-12-09"
  - id: kleppmann-ddia
    publisher: O'Reilly Media
    title: 'Martin Kleppmann: Designing Data-Intensive Applications'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
  - id: rfc-9457
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9457: Problem Details for HTTP APIs'
    url: https://www.rfc-editor.org/rfc/rfc9457.html
    accessed: "2026-12-09"
---

# REST, GraphQL, and gRPC tradeoffs

## In plain words

No single API style wins every workload. **REST** excels for public APIs that benefit from standard HTTP caching, clear noun resources, and OpenAPI tooling. Standard HTTP clients (browsers, `curl`, CDNs, and partner webhooks) understand REST out of the box without special runtime libraries. [src:helsinki-fso] [src:kleppmann-ddia]

**GraphQL** exposes a single typed schema endpoint (commonly `POST /graphql` carrying a JSON request body, or `GET /graphql` carrying query parameters in the URL, with both typically returning JSON responses) where clients select the exact nested fields they need in one request, reducing over-fetching and multiple round trips on complex UI views. Careless resolvers can reintroduce **N+1 SQL loops** unless batched with **DataLoader**; `POST` requests bypass default HTTP GET/CDN caching unless read queries use cacheable `GET` (often paired with persisted queries); and servers must enforce query depth and complexity limits to bound deeply nested queries. [src:graphql-spec] [src:helsinki-fso]

**gRPC** pairs **HTTP/2 multiplexing** with compact **Protocol Buffers** contracts (`.proto`) for low-latency internal service-to-service calls and bidirectional streaming. Code generation produces strongly typed clients and servers across Go, Rust, Python, Java, and TypeScript, while gRPC deadlines pass remaining timeout budgets across downstream calls (depending on language library and configuration) so cooperative handlers can cancel work once a caller's budget expires. [src:grpc-docs] [src:kleppmann-ddia]

## Picture

```quarry-visual
caption: Compare REST for public cacheable APIs, GraphQL for flexible UI graphs, and gRPC for internal RPCs. [src:helsinki-fso] [src:graphql-spec] [src:grpc-docs]
alt: Three-column table comparing REST / OpenAPI (HTTP + JSON, Public and CDN), GraphQL (POST typically carries a JSON body, GET carries query parameters in the URL, and both typically receive JSON responses; Complex UI read), and gRPC (HTTP/2 + Proto, Internal RPC). [src:helsinki-fso] [src:graphql-spec] [src:grpc-docs]
drawing:
  kind: value_rows
  params:
    headings:
    - API style
    - Wire format
    - Primary fit
    rows:
    - - REST / OpenAPI
      - HTTP + JSON
      - Public & CDN
    - - GraphQL
      - POST/GET->JSON
      - Complex UI read
    - - gRPC
      - HTTP/2 + Proto
      - Internal RPC
    focus:
    - 1
    - 3
  alt: 'Table contrasting REST / OpenAPI (HTTP + JSON, Public and CDN), GraphQL (POST/GET->JSON: POST typically carries a JSON body, GET carries query parameters in the URL, and both typically receive JSON responses; Complex UI read), and gRPC (HTTP/2 + Proto, Internal RPC). [src:helsinki-fso] [src:graphql-spec] [src:grpc-docs]'
```

![Table contrasting REST / OpenAPI (HTTP + JSON, Public and CDN), GraphQL (POST/GET->JSON: POST typically carries a JSON body, GET carries query parameters in the URL, and both typically receive JSON responses; Complex UI read), and gRPC (HTTP/2 + Proto, Internal RPC).](./assets/diagrams/rest-graphql-and-grpc-tradeoffs-picture-1.svg)

## Why it works

Adopting GraphQL over `POST` for a simple CRUD public API gives up default HTTP `GET` URL caching and adds query-cost security overhead, while forcing deeply nested mobile dashboards onto a dozen sequential REST calls slows page loads. Picking the protocol by client diversity, caching needs, and latency budget aligns operational trade-offs with actual workload constraints. [src:helsinki-fso] [src:grpc-docs]

## The rule

Use REST + OpenAPI as the default for public and cacheable HTTP APIs, GraphQL when diverse UI clients query deeply connected graphs (guarded by depth/cost limits and DataLoader batching), and gRPC + Protobuf for high-throughput internal microservice RPCs and streaming. [src:graphql-spec] [src:grpc-docs]

## How to do it

1. Start public developer APIs with REST so `curl`, browsers, and CDN caches work natively with zero extra SDK overhead. [src:helsinki-fso]
2. If adopting GraphQL, add a per-request DataLoader to batch child lookups into `WHERE id = ANY($1)` and cap maximum query depth (an application-chosen cap such as depth <= 6) and node cost. [src:graphql-spec]
3. Disable GraphQL schema introspection in production if the schema is private, and inspect the JSON `errors` array in monitoring rather than relying on HTTP `200 OK` alone. [src:graphql-spec]
4. Use gRPC with `.proto` service contracts and explicit per-call deadlines (`context.WithTimeout` or deadline metadata) for internal service meshes requiring binary framing or streaming. [src:grpc-docs]
5. Avoid mixing all three styles unnecessarily in one small team; introduce a second style only when concrete workload limits justify the operational cost. [src:kleppmann-ddia]

## Worked example

```quarry-example
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/graphql-depth-and-batch
  title: Reject overly deep GraphQL queries and batch deduplicated resolver IDs
  code: |
    function queryDepth(node) {
      if (!node.children || node.children.length === 0) return 1;
      return 1 + Math.max(...node.children.map(queryDepth));
    }

    function checkQuery(query, maxDepth) {
      const depth = queryDepth(query);
      if (depth > maxDepth) return { status: 400, error: "max-depth-exceeded", depth };
      return { status: 200, depth };
    }

    const usersDb = new Map([[10, "Ada"], [12, "Lin"], [15, "Sam"]]);
    let sqlQueries = 0;
    function batchLoadUsers(requestedIds) {
      const unique = [...new Set(requestedIds)];
      sqlQueries += 1; // Simulates one SELECT ... WHERE id = ANY($1)
      return { sqlQueries, fetchedIds: unique, names: unique.map((id) => usersDb.get(id)) };
    }

    const shallowQuery = { name: "feed", children: [{ name: "author", children: [{ name: "name" }] }] };
    const deepQuery = { name: "u", children: [{ name: "f", children: [{ name: "u", children: [{ name: "f" }] }] }] };

    console.log("Within limit:", JSON.stringify(checkQuery(shallowQuery, 3)));
    console.log("Over limit:", JSON.stringify(checkQuery(deepQuery, 3)));
    console.log("Batched load:", JSON.stringify(batchLoadUsers([10, 12, 10, 15, 12])));
  stdin: ""
  output: |
    Within limit: {"status":200,"depth":3}
    Over limit: {"status":400,"error":"max-depth-exceeded","depth":4}
    Batched load: {"sqlQueries":1,"fetchedIds":[10,12,15],"names":["Ada","Lin","Sam"]}
  text: '`checkQuery` admits the depth-3 query (`200`) and rejects the depth-4 query with `400` (`max-depth-exceeded`) before resolvers run, while `batchLoadUsers` deduplicates `[10, 12, 10, 15, 12]` and resolves all three rows in one simulated batched lookup. [src:graphql-spec]'
```

## Trace

```quarry-trace
caption: Evaluate protocol behavior across caching, error signaling, and schema contracts
columns:
- Dimension
- REST
- GraphQL
- gRPC
rows:
- cells:
  - Schema contract
  - OpenAPI 3.1 (optional)
  - SDL (validated by GraphQL)
  - '`.proto` (typical codegen)'
  text: GraphQL validates operations against its SDL schema, typical gRPC services use Protobuf `.proto` contracts (though the gRPC transport itself does not enforce Protobuf), and REST commonly pairs with OpenAPI 3.1. [src:graphql-spec] [src:grpc-docs] [src:helsinki-fso]
- cells:
  - CDN GET caching
  - Standard HTTP caching for cacheable `GET` responses, keyed by the request URI and any applicable `Vary` headers. An `ETag` is optional and supports revalidation.
  - Cacheable `GET` (optionally paired with persisted queries)
  - Uses HTTP/2 `POST` RPC framing rather than standard HTTP `GET` CDN caching [src:grpc-docs]
  text: Because `POST /graphql` sends the query in the request body, it bypasses ordinary `GET` CDN caching unless read operations move to cacheable `GET` requests (where persisted query hashes keep URLs short and cacheable); gRPC targets internal service-to-service hops where public CDN caching is rarely needed. [src:helsinki-fso] [src:graphql-spec] [src:grpc-docs]
- cells:
  - Error reporting
  - HTTP `4xx`/`5xx`, optionally with RFC 9457 Problem Details
  - HTTP `200` with `errors[]` (including alongside partial data) or non-`200` for request failures
  - gRPC status (`DEADLINE_EXCEEDED`, etc.)
  text: REST reports errors with HTTP `4xx`/`5xx` statuses (optionally with RFC 9457 Problem Details), gRPC uses structured status codes, and GraphQL monitoring should inspect both the HTTP status (request failures can return non-`200` depending on media type) and the JSON `errors[]` array inside HTTP `200` responses (which can appear alongside partial data). [src:rfc-9457] [src:graphql-spec] [src:grpc-docs]
- cells:
  - Streaming
  - SSE / chunked HTTP [src:helsinki-fso]
  - Subscriptions (WS/SSE) [src:graphql-spec]
  - Native HTTP/2 client/server/bidi streams
  text: REST streams one-way updates over standard HTTP via SSE or chunked responses, GraphQL supports subscriptions over transports such as WebSockets or SSE, and gRPC handles multiplexed binary streams natively over HTTP/2. [src:helsinki-fso] [src:graphql-spec] [src:grpc-docs]
```

## The trap

Deploying GraphQL without depth/complexity limits lets a short cyclic query (`user { friends { friends { friends ... } } }`) trigger exponential database fan-out and exhaust database or worker resources. Similarly, sharing one DataLoader instance globally across requests leaks User A's cached private records into User B's query; always instantiate DataLoader fresh per HTTP request. [src:graphql-spec]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/qc-dataloader-scope
  q: Why must a GraphQL DataLoader be created per incoming HTTP request rather than shared globally across requests?
  a: A global DataLoader shares its in-memory cache across requests, which can serve stale data and leak User A's cached private records into User B's query.
  why: Per-request DataLoaders batch and deduplicate lookups within one query without crossing tenant or freshness boundaries.
  cite: graphql-spec
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/qc-grpc-deadlines
  q: Why are gRPC deadlines valuable in multi-hop internal microservice chains?
  a: Propagating a gRPC deadline gives each downstream call the remaining time budget; when the deadline expires, cancellation signals cooperative services to stop work the caller can no longer use.
  why: Automatic propagation depends on the language library and configuration, and handler code must check cancellation contexts to stop ongoing work.
  cite: grpc-docs
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/qc-graphql-monitoring
  q: Why can alerting solely on HTTP `5xx` status rates miss serious failures in a GraphQL API?
  a: GraphQL servers typically return HTTP `200 OK` even when resolvers fail, reporting failures inside the JSON `errors` array.
  why: Because execution failures can still produce HTTP `200 OK` (including alongside partial data), GraphQL monitoring must inspect the JSON `errors` array in addition to HTTP status codes rather than alerting on HTTP `5xx` alone.
  cite: graphql-spec
```
