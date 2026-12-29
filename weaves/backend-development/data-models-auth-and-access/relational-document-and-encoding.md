---
id: "113cda68-34f0-5946-93b7-3b9017bdac67"
slug: relational-document-and-encoding
title: Relational, NoSQL, and encoding
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/data-models-auth-and-access/relational-document-and-encoding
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
    title: 'Martin Kleppmann: Designing Data-Intensive Applications (Data Models & Encoding)'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
  - id: openapi-spec
    publisher: OpenAPI Initiative / Linux Foundation
    title: OpenAPI Specification
    url: https://spec.openapis.org/oas/latest.html
    accessed: "2026-12-09"
  - id: mdn-server
    publisher: Mozilla
    title: 'MDN Web Docs: Server-Side Website Programming'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side
    accessed: "2026-12-09"
---

# Relational, NoSQL, and encoding

## In plain words

Choosing a data model depends on how records relate and evolve. Normalized relational tables store shared entities in one authoritative place with foreign keys, whereas document stores embed tightly coupled tree data for single-read locality. Many-to-many relationships (such as users, teams, and invoices) fit SQL tables where joins reference one source row and foreign keys enforce referential integrity; self-contained hierarchies (such as a form definition or immutable audit snapshot) fit document storage directly. [src:kleppmann-ddia] [src:mdn-server]

On the wire, a UTF-8 JSON payload transmits text field names, values, and structural punctuation as text bytes, whereas binary formats like **Protocol Buffers** encode numeric field tags and wire types. JSON is self-describing and human-readable in public REST APIs, while Protobuf omits repeated text field names on the wire and enforces explicit typed schemas for internal RPCs where compact binary framing is preferred (renaming a Protobuf field leaves binary wire encoding unchanged, though it can affect generated source code and Protobuf JSON serialization). [src:kleppmann-ddia]

Rolling deployments run old and new server versions side by side, so API and storage contracts must preserve **backward and forward compatibility** across versions. During a rollout, add optional fields with defaults so older readers and writers continue operating, wait until dependent readers and writers migrate before retiring fields, permanently reserve deleted Protobuf field tag numbers so they are never reused, and split breaking renames across multiple deploys. [src:kleppmann-ddia] [src:openapi-spec]

## Picture

```quarry-visual
caption: JSON trades extra field-name bytes for readability; Protobuf encodes compact numeric tags. [src:kleppmann-ddia]
alt: Three-column table comparing JSON (UTF-8) and Protobuf (bin) across Field identity and Evolution rules, highlighting Protobuf's numeric tags. [src:kleppmann-ddia]
drawing:
  kind: value_rows
  params:
    headings:
    - Format
    - Field identity
    - Evolution rules
    rows:
    - - JSON (UTF-8)
      - Text key names
      - Add opt keys
    - - Protobuf (bin)
      - Numeric tags
      - Never reuse tag
    focus:
    - 2
  alt: Table comparing JSON (UTF-8) text key names and optional key addition against Protobuf numeric tags that must never be reused. [src:kleppmann-ddia]
```

![Table comparing JSON (UTF-8) text key names and optional key addition against Protobuf numeric tags that must never be reused.](./assets/diagrams/relational-document-and-encoding-picture-1.svg)

## Why it works

Early data-model and encoding choices harden quickly once production databases and event streams accumulate years of records. Choosing the wrong model leads to painful migrations or stale duplicated copies across documents, while tight schema coupling forces coordinated stop-the-world outages instead of zero-downtime rolling releases. [src:kleppmann-ddia]

## The rule

Default to relational tables when entities share many-to-many references or transactional invariants; embed documents for cohesive subtrees; and keep JSON and Protobuf schemas compatible during rollout by adding optional fields only where existing readers tolerate unknown keys or tags and new readers handle missing fields (supplying defaults in application code for JSON), retiring fields only after dependent readers and writers migrate, and reserving deleted Protobuf field numbers permanently. [src:kleppmann-ddia]

## How to do it

1. Map entity relationships first: if the same record is updated independently and referenced from multiple parents, normalize it into a relational table. [src:kleppmann-ddia]
2. Use JSON for external developer-facing HTTP APIs and consider Protobuf for internal RPCs or event streams where typed binary schemas fit. [src:kleppmann-ddia]
3. Configure readers to ignore unknown additive fields so older running servers can parse payloads written by newly deployed nodes (forward compatibility). [src:kleppmann-ddia]
4. Supply sensible defaults whenever a newly added optional field is absent in older stored records (backward compatibility). [src:kleppmann-ddia]
5. Mark deleted Protobuf field numbers `reserved` so future schema edits do not reuse an old tag number. [src:kleppmann-ddia]

## Worked example

```quarry-example
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/compatible-decoder
  title: Decode v1 and v2 payloads with backward and forward compatibility
  code: |
    function decodeV1(msg) {
      // Old reader knows only id and cents; ignores unknown additive fields.
      return { id: msg.id, cents: msg.cents };
    }

    function decodeV2(msg) {
      // New reader defaults missing optional locale for old v1 records.
      return { id: msg.id, cents: msg.cents, locale: msg.locale ?? "en-US" };
    }

    const oldRecord = { id: 7, cents: 1500 };
    const newRecord = { id: 8, cents: 2400, locale: "fr-FR" };

    console.log("v2 reading old:", JSON.stringify(decodeV2(oldRecord)));
    console.log("v1 reading new:", JSON.stringify(decodeV1(newRecord)));
  stdin: ""
  output: |
    v2 reading old: {"id":7,"cents":1500,"locale":"en-US"}
    v1 reading new: {"id":8,"cents":2400}
  text: The v2 decoder fills the default `"en-US"` when reading an older record (backward compatible), while the v1 decoder ignores the optional `locale` metadata field without changing the meaning of `cents` during a rolling deploy (forward compatible). [src:kleppmann-ddia]
```

## Trace

```quarry-trace
caption: Compare how data-model and encoding decisions behave under real workload changes
columns:
- Change scenario
- Relational / JSON
- Document / Protobuf
- Operational impact
rows:
- cells:
  - Rename a user's org name
  - Update 1 `orgs` row
  - Update every embedded copy intended to reflect the current organization name
  - Normalized tables keep one source row. [src:kleppmann-ddia]
  text: Denormalized copies can go stale when the source value changes; copies intended to stay current can be updated or synchronized asynchronously. [src:kleppmann-ddia]
- cells:
  - Read full invoice tree
  - Join 3 tables (one example schema)
  - Single document key lookup
  - Embedding fetches the full snapshot in one lookup without joins. [src:kleppmann-ddia]
  text: Immutable snapshots such as finalized invoices rarely require cross-document updates. [src:kleppmann-ddia]
- cells:
  - Add new optional `currency` field
  - JSON adds `"currency"` key (requires old readers to accept unknown keys and new readers to handle absence)
  - Protobuf adds unused tag `4` (old readers skip unknown tag; new readers handle absence)
  - Preserves rolling-deploy compatibility; requiring it immediately breaks old records [src:kleppmann-ddia]
  text: Compatibility holds only when existing JSON readers accept the new key, new readers handle its absence, and Protobuf tag `4` is available for use; requiring `currency` before writers upgrade fails on records written by still-running old writers, and retiring an old field must wait until dependent readers and writers migrate across separate deploys. [src:kleppmann-ddia]
- cells:
  - Reuse Protobuf tag `2`
  - N/A
  - Reusing a retired tag can cause readers to misinterpret data or skip the field, depending on the old and new wire types.
  - Silent data corruption or dropped fields during rolling deploys unless the retired tag is reserved. [src:kleppmann-ddia]
  text: Because binary Protobuf identifies fields on the wire by tag number and wire type rather than field name, an older decoder reading a reused tag parses the new bytes under the old schema's type (or skips them if wire types differ), causing silent misinterpretation across mixed-version servers. [src:kleppmann-ddia]
```

## The trap

Embedding unbounded lists (such as all comments or audit events) inside a single document forces reads and appends to load and rewrite an ever-growing payload (read/write amplification) until it hits storage size limits (for example, 16 MB); store unbounded one-to-many records in a separate table or collection indexed by the parent key (such as `user_id`). Also watch for single-deploy JSON key renames (such as changing `cents` to `amount_cents` in one rollout): first deploy readers that accept both names while new writers dual-write both names, wait until every reader accepts `amount_cents` and every old writer emitting only `cents` is retired, stop writing `cents`, and remove `cents` in a final deploy. [src:kleppmann-ddia]

## Quick checks

```quarry-quick
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/qc-forward-compat
  q: What does forward compatibility mean during a rolling backend deployment?
  a: Older code still running on un-upgraded servers can parse and process data written by newer code without failing on unknown fields.
  why: During a rolling deploy, upgraded instances begin writing payloads with new optional fields (such as a `locale` property) before all older instances are replaced; if older readers reject unknown keys, live traffic fails mid-rollout.
  cite: kleppmann-ddia
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/qc-protobuf-tag
  q: Why does renaming a Protobuf field name preserve binary wire compatibility, whereas changing a field's tag number or reusing a retired tag puts compatibility at risk?
  a: Binary Protobuf encodes fields by numeric tag numbers and wire types rather than text names (renaming can affect generated source code and JSON encoding). Changing a tag breaks the binary mapping, and reusing a retired tag can cause older decoders to misinterpret data or skip the field depending on the old and new wire types.
  why: Binary decoders match fields by tag number and interpret bytes according to the encoded wire type, so reserving retired tags prevents old and new definitions from colliding.
  cite: kleppmann-ddia
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/qc-unbounded-embed
  q: Why should a document database avoid embedding an unbounded array of user activity logs inside the `user` document?
  a: The document grows without limit, increasing read/write amplification and eventually hitting document size caps.
  why: Unbounded one-to-many collections belong in a separate table or collection indexed by `user_id`.
  cite: kleppmann-ddia
```
