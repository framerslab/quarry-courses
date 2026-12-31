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
  - id: azure-api-design
    publisher: Microsoft
    title: 'Azure Architecture Center: API design for microservices'
    url: https://learn.microsoft.com/en-us/azure/architecture/microservices/design/api-design
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rfc-9111-caching
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9111: HTTP Caching'
    url: https://www.rfc-editor.org/rfc/rfc9111.html#section-2
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "2. Overview of Cache Operation"
  - id: helsinki-fso
    publisher: University of Helsinki
    title: 'Full Stack Open, part 3: Node.js and Express'
    url: https://fullstackopen.com/en/part3/node_js_and_express/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 3.0
  - id: graphql-over-http
    publisher: GraphQL Foundation
    title: 'Learn GraphQL: Serving over HTTP'
    url: https://graphql.org/learn/serving-over-http/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: graphql-queries
    publisher: GraphQL Foundation
    title: 'Learn GraphQL: Queries'
    url: https://graphql.org/learn/queries/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: graphql-schema
    publisher: GraphQL Foundation
    title: 'Learn GraphQL: Schemas and Types'
    url: https://graphql.org/learn/schema/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: graphql-performance
    publisher: GraphQL Foundation
    title: 'Learn GraphQL: Performance'
    url: https://graphql.org/learn/performance/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: graphql-security
    publisher: GraphQL Foundation
    title: 'Learn GraphQL: Security'
    url: https://graphql.org/learn/security/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: graphql-subscriptions
    publisher: GraphQL Foundation
    title: 'Learn GraphQL: Subscriptions'
    url: https://graphql.org/learn/subscriptions/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: dataloader
    publisher: GraphQL Foundation
    title: 'DataLoader: README'
    url: https://github.com/graphql/dataloader
    accessed: "2026-12-24"
    license: MIT License
  - id: grpc-docs
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'gRPC Documentation: Core Concepts, HTTP/2, Protobuf, and Deadlines'
    url: https://grpc.io/docs/what-is-grpc/core-concepts/
    accessed: "2026-12-09"
  - id: grpc-comparison
    publisher: Microsoft
    title: 'ASP.NET Core documentation: Compare gRPC services with HTTP APIs'
    url: https://learn.microsoft.com/en-us/aspnet/core/grpc/comparison?view=aspnetcore-11.0
    accessed: "2026-12-24"
    license: All rights reserved
  - id: grpc-deadlines
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'gRPC Documentation: Deadlines'
    url: https://grpc.io/docs/guides/deadlines/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: grpc-http2-protocol
    publisher: Cloud Native Computing Foundation (CNCF)
    title: gRPC over HTTP2 (protocol specification)
    url: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
    accessed: "2026-12-24"
    license: Apache License 2.0
  - id: rfc-9457
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9457: Problem Details for HTTP APIs'
    url: https://www.rfc-editor.org/rfc/rfc9457.html
    accessed: "2026-12-09"
  - id: rfc-6202-http-push
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6202: Known Issues and Best Practices for the Use of Long Polling and Streaming in Bidirectional HTTP'
    url: https://www.rfc-editor.org/rfc/rfc6202.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
---

# REST, GraphQL, and gRPC tradeoffs

## In plain words

No single API style wins every workload. **REST** excels for public APIs that benefit from standard HTTP caching, clear noun resources, and OpenAPI tooling. [src:azure-api-design] [src:rfc-9111-caching] [src:helsinki-fso] Standard HTTP clients (browsers, `curl`, and CDNs) understand REST out of the box without special runtime libraries. [src:azure-api-design] [src:helsinki-fso] [src:graphql-performance]

**GraphQL** exposes a single typed schema endpoint (commonly `POST /graphql` carrying a JSON request body, or `GET /graphql` carrying query parameters in the URL, with both typically returning JSON responses) [src:graphql-over-http] [src:graphql-schema] where clients select the exact nested fields they need in one request, reducing over-fetching and multiple round trips on complex UI views. [src:graphql-queries] [src:azure-api-design] Careless resolvers can reintroduce **N+1 SQL loops** unless batched with **DataLoader**; `POST` requests bypass default HTTP GET/CDN caching unless read queries use cacheable `GET` (often paired with persisted queries); [src:graphql-performance] [src:rfc-9111-caching] and servers that accept queries from anyone need limits on query depth and complexity. [src:graphql-security]

**gRPC** pairs **HTTP/2 multiplexing** with compact **Protocol Buffers** contracts (`.proto`) for low-latency internal service-to-service calls and bidirectional streaming. [src:grpc-comparison] From the `.proto` file, code generation produces the message types, a client, and a server interface or base class to implement, [src:grpc-comparison] while gRPC deadlines pass remaining timeout budgets across downstream calls (depending on language library and configuration) so cooperative handlers can cancel work once a caller's budget expires. [src:grpc-deadlines]

## Picture

```quarry-visual
caption: Compare REST for public cacheable APIs, GraphQL for flexible UI graphs, and gRPC for internal RPCs.
alt: Three-column table comparing REST / OpenAPI (HTTP + JSON, Public and CDN), GraphQL (POST typically carries a JSON body, GET carries query parameters in the URL, and both typically receive JSON responses; Complex UI read), and gRPC (HTTP/2 + Proto, Internal RPC).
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
  alt: 'Table contrasting REST / OpenAPI (HTTP + JSON, Public and CDN), GraphQL (POST/GET->JSON: POST typically carries a JSON body, GET carries query parameters in the URL, and both typically receive JSON responses; Complex UI read), and gRPC (HTTP/2 + Proto, Internal RPC).'
```

![Table contrasting REST / OpenAPI (HTTP + JSON, Public and CDN), GraphQL (POST/GET->JSON: POST typically carries a JSON body, GET carries query parameters in the URL, and both typically receive JSON responses; Complex UI read), and gRPC (HTTP/2 + Proto, Internal RPC).](./assets/diagrams/rest-graphql-and-grpc-tradeoffs-picture-1.svg)

## Why it works

Adopting GraphQL over `POST` for a simple CRUD public API gives up default HTTP `GET` URL caching and adds query-cost security overhead, [src:rfc-9111-caching] [src:graphql-over-http] [src:graphql-security] while a deeply nested dashboard can need several round trips to a REST API. [src:graphql-queries]

## The rule

Use REST + OpenAPI as the default for public and cacheable HTTP APIs, [src:azure-api-design] [src:rfc-9111-caching] GraphQL when diverse UI clients query deeply connected graphs (guarded by depth/cost limits and DataLoader batching), [src:azure-api-design] [src:graphql-security] [src:graphql-performance] and gRPC + Protobuf for high-throughput internal microservice RPCs and streaming. [src:grpc-comparison]

## How to do it

1. For a public REST API, publish an OpenAPI description, and send `Cache-Control` on the `GET` responses that a CDN may store. [src:azure-api-design] [src:rfc-9111-caching]
2. If adopting GraphQL, add a per-request DataLoader to batch child lookups into `WHERE id = ANY($1)`, and return one result for each requested ID in the requested order, because SQL may leave rows out or reorder them [src:dataloader], and cap maximum query depth (an application-chosen cap such as depth <= 6) and node cost. [src:graphql-security]
3. Disable GraphQL schema introspection in production if the schema is private, [src:graphql-security] and inspect the JSON `errors` array in monitoring rather than relying on HTTP `200 OK` alone. [src:graphql-over-http]
4. Use gRPC with `.proto` service contracts and an explicit deadline on every call for internal services that need compact binary messages or streaming. [src:grpc-docs] [src:grpc-deadlines] [src:grpc-comparison]
5. Avoid mixing all three styles unnecessarily in one small team; introduce a second style only when concrete workload limits justify the operational cost.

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
      sqlQueries += 1;
      const rows = [...usersDb].filter(([id]) => unique.includes(id)); // SELECT ... WHERE id = ANY($1)
      const nameById = new Map(rows);
      return { sqlQueries, fetchedIds: unique, names: requestedIds.map((id) => nameById.get(id) ?? null) };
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
    Batched load: {"sqlQueries":1,"fetchedIds":[10,12,15],"names":["Ada","Lin","Ada","Sam","Lin"]}
  text: '`checkQuery` admits the depth-3 query (`200`) and rejects the depth-4 query with `400` (`max-depth-exceeded`) before resolvers run, while `batchLoadUsers` deduplicates `[10, 12, 10, 15, 12]`, fetches three rows in one simulated lookup, and returns one name for each of the five requested IDs, in their order.'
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
  - Typed schema, often written in SDL
  - '`.proto` (typical codegen)'
  text: GraphQL checks each operation against its schema before it runs it. [src:graphql-schema] gRPC can carry other message formats, but Protobuf is the usual choice. [src:grpc-docs]
- cells:
  - CDN GET caching
  - Standard HTTP caching for cacheable `GET` responses, keyed by the request URI and any applicable `Vary` headers. An `ETag` is optional and supports revalidation. [src:rfc-9111-caching]
  - Cacheable `GET` (optionally paired with persisted queries)
  - Uses HTTP/2 `POST` RPC framing rather than standard HTTP `GET` CDN caching [src:grpc-http2-protocol] [src:rfc-9111-caching]
  text: A whole GraphQL query can be too long for a `GET` URL. A persisted query sends a hash in its place, and the server looks the full query up. [src:graphql-performance]
- cells:
  - Error reporting
  - HTTP `4xx`/`5xx`, optionally with RFC 9457 Problem Details [src:rfc-9457]
  - HTTP `200` with `errors[]` (including alongside partial data) or non-`200` for request failures [src:graphql-over-http]
  - gRPC status (`DEADLINE_EXCEEDED`, etc.) [src:grpc-docs]
  text: 'Monitor the JSON body as well as the status: a GraphQL `200` can carry `errors[]` next to partial data. [src:graphql-over-http]'
- cells:
  - Streaming
  - SSE / chunked HTTP [src:rfc-6202-http-push]
  - Subscriptions (WS/SSE) [src:graphql-subscriptions]
  - Native HTTP/2 client/server/bidi streams [src:grpc-docs]
  text: A page in a browser cannot call a gRPC service directly. Browser clients go through gRPC-Web or a JSON translation of the service. [src:grpc-comparison]
```

## The trap

Deploying GraphQL without depth/complexity limits lets a short query that nests a recursive list field (`{ user { friends { friends { friends { name } } } } }`) multiply the rows fetched at every level and exhaust database or worker resources. [src:graphql-security] [src:graphql-performance] Similarly, one DataLoader shared by all requests can serve User A's cached private records to User B, who may have no right to them, so create a new DataLoader for each request. [src:dataloader]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/qc-dataloader-scope
  q: Why must a GraphQL DataLoader be created per incoming HTTP request rather than shared globally across requests?
  a: A global DataLoader shares its in-memory cache across requests, which can serve stale data and leak User A's cached private records into User B's query.
  why: A cache that lives for one request starts empty, so it holds nothing that another user's request has loaded.
  cite: dataloader
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/qc-grpc-deadlines
  q: Why are gRPC deadlines valuable in multi-hop internal microservice chains?
  a: Propagating a gRPC deadline gives each downstream call the remaining time budget; when the deadline expires, cancellation signals cooperative services to stop work the caller can no longer use.
  why: Automatic propagation depends on the language library and configuration, and handler code must check cancellation contexts to stop ongoing work.
  cite: grpc-deadlines
- id: backend-development/async-queues-and-realtime-apis/rest-graphql-and-grpc-tradeoffs/qc-graphql-monitoring
  q: Why can alerting solely on HTTP `5xx` status rates miss serious failures in a GraphQL API?
  a: GraphQL servers typically return HTTP `200 OK` even when resolvers fail, reporting failures inside the JSON `errors` array.
  why: When one resolver fails, the response can hold data for the other fields, `null` for the failed one, and an entry in `errors`, so its HTTP status alone looks healthy.
  cite: graphql-over-http
```
