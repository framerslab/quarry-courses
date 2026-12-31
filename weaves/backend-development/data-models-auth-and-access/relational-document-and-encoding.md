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
  - id: azure-data-modeling
    publisher: Microsoft
    title: 'Azure Cosmos DB documentation: Data modeling in Azure Cosmos DB for NoSQL'
    url: https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgres-foreign-keys
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Foreign Keys'
    url: https://www.postgresql.org/docs/current/tutorial-fk.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: azure-data-models
    publisher: Microsoft
    title: 'Azure Architecture Center: Understand data models'
    url: https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/understand-data-store-models
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mongodb-unbounded-arrays
    publisher: MongoDB
    title: 'MongoDB Database Manual: Avoid Unbounded Arrays'
    url: https://www.mongodb.com/docs/manual/data-modeling/design-antipatterns/unbounded-arrays/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 3.0 US
  - id: dynamodb-item-size
    publisher: Amazon Web Services
    title: 'Amazon DynamoDB Developer Guide: DynamoDB read and write operations'
    url: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/read-write-operations.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: mongodb-data-consistency
    publisher: MongoDB
    title: 'MongoDB Database Manual: Data Consistency'
    url: https://www.mongodb.com/docs/manual/data-modeling/data-consistency/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 3.0 US
  - id: rfc-8259-json
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format'
    url: https://www.rfc-editor.org/rfc/rfc8259.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: rfc-8949-cbor
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 8949: Concise Binary Object Representation (CBOR)'
    url: https://www.rfc-editor.org/rfc/rfc8949.html#section-1.1
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "1.1. Objectives"
  - id: grpc-json-comparison
    publisher: Microsoft
    title: 'ASP.NET Core documentation: Compare gRPC services with HTTP APIs'
    url: https://learn.microsoft.com/en-us/aspnet/core/grpc/comparison?view=aspnetcore-11.0
    accessed: "2026-12-24"
    license: All rights reserved
  - id: protobuf-encoding
    publisher: Google
    title: 'Protocol Buffers Documentation: Encoding'
    url: https://protobuf.dev/programming-guides/encoding/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: protobuf-proto3
    publisher: Google
    title: 'Protocol Buffers Documentation: Language Guide (proto 3)'
    url: https://protobuf.dev/programming-guides/proto3/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: protobuf-best-practices
    publisher: Google
    title: 'Protocol Buffers Documentation: Proto Best Practices'
    url: https://protobuf.dev/best-practices/dos-donts/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: protobuf-unknown-fields
    publisher: Google
    title: 'Protocol Buffers Java API reference: UnknownFieldSet'
    url: https://protobuf.dev/reference/java/api-docs/com/google/protobuf/UnknownFieldSet.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-rollback-safety
    publisher: Amazon Web Services
    title: 'Amazon Builders'' Library: Ensuring rollback safety during deployments'
    url: https://builder.aws.com/content/3F04j2yRAAMBuPSPs50xwXZqg01/ensuring-rollback-safety-during-deployments
    accessed: "2026-12-24"
    license: All rights reserved
  - id: fowler-parallel-change
    publisher: Martin Fowler
    title: 'Danilo Sato: Parallel Change'
    url: https://martinfowler.com/bliki/ParallelChange.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: confluent-schema-evolution
    publisher: Confluent
    title: 'Confluent Documentation: Schema Evolution and Compatibility for Schema Registry on Confluent Platform'
    url: https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html
    accessed: "2026-12-24"
    license: All rights reserved
---

# Relational, NoSQL, and encoding

## In plain words

Choosing a data model depends on how records relate and evolve. Normalized relational tables store shared entities in one authoritative place with foreign keys, whereas document stores embed tightly coupled tree data for single-read locality. Many-to-many relationships (such as users, teams, and invoices) fit SQL tables where joins reference one source row and foreign keys enforce referential integrity; self-contained hierarchies (such as a form definition or immutable audit snapshot) fit document storage directly. [src:azure-data-modeling] [src:postgres-foreign-keys]

On the wire, a UTF-8 JSON payload transmits text field names, values, and structural punctuation as text bytes, whereas binary formats like **Protocol Buffers** encode numeric field tags and wire types. [src:rfc-8259-json] [src:protobuf-encoding] JSON is self-describing and human-readable in public REST APIs [src:rfc-8949-cbor] [src:grpc-json-comparison], while Protobuf omits repeated text field names on the wire and gives both sides an explicit typed schema, which fits internal RPCs where compact binary framing is preferred [src:protobuf-encoding] [src:grpc-json-comparison] (renaming a Protobuf field leaves binary wire encoding unchanged, though it can affect generated source code and Protobuf JSON serialization). [src:protobuf-encoding] [src:protobuf-proto3] [src:protobuf-best-practices]

Rolling deployments run old and new server versions side by side, so API and storage contracts must preserve **backward and forward compatibility** across versions. [src:aws-rollback-safety] During a rollout, add optional fields with defaults so older readers and writers continue operating, wait until dependent readers and writers migrate before retiring fields, permanently reserve deleted Protobuf field tag numbers so they are never reused, and split breaking renames across multiple deploys. [src:protobuf-proto3] [src:fowler-parallel-change]

## Picture

```quarry-visual
caption: JSON trades extra field-name bytes for readability; Protobuf encodes compact numeric tags. [src:grpc-json-comparison] [src:protobuf-encoding]
alt: Three-column table comparing JSON (UTF-8) and Protobuf (bin) across Field identity and Evolution rules, highlighting Protobuf's numeric tags.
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
  alt: Table comparing JSON (UTF-8) text key names and optional key addition against Protobuf numeric tags that must never be reused.
```

![Table comparing JSON (UTF-8) text key names and optional key addition against Protobuf numeric tags that must never be reused.](./assets/diagrams/relational-document-and-encoding-picture-1.svg)

## Why it works

Early encoding choices harden once production databases hold years of records: a service can stop reading an old format only once no record it must read is left in that format. [src:aws-rollback-safety] Copies duplicated across documents can serve stale data, while an incompatible schema change made in one step means upgrading every producer and consumer at the same time, or moving them to a new topic with the new schema. [src:mongodb-data-consistency] [src:confluent-schema-evolution]

## The rule

Default to relational tables when entities share many-to-many references or transactional invariants [src:azure-data-modeling] [src:azure-data-models]; embed documents for cohesive subtrees [src:azure-data-modeling]; and keep JSON and Protobuf schemas compatible during rollout by adding optional fields only where existing servers tolerate unknown keys or tags, and keep them when they write a record back, and new readers handle missing fields (supplying defaults in application code for JSON) [src:confluent-schema-evolution] [src:aws-rollback-safety] [src:protobuf-proto3], retiring fields only after dependent readers and writers migrate, and reserving deleted Protobuf field numbers permanently. [src:fowler-parallel-change] [src:protobuf-proto3]

## How to do it

1. Map entity relationships first: if the same record is updated independently and referenced from multiple parents, normalize it into a relational table. [src:azure-data-modeling]
2. Use JSON for external developer-facing HTTP APIs and consider Protobuf for internal RPCs or event streams where typed binary schemas fit. [src:grpc-json-comparison] [src:confluent-schema-evolution]
3. Configure readers to ignore unknown additive fields so older running servers can parse payloads written by newly deployed nodes (forward compatibility). A server that writes a record back must update only the fields it knows and keep the others, or the new field is lost. [src:aws-rollback-safety] [src:confluent-schema-evolution]
4. Supply sensible defaults whenever a newly added optional field is absent in older stored records (backward compatibility). [src:confluent-schema-evolution]
5. Mark deleted Protobuf field numbers `reserved` so future schema edits do not reuse an old tag number. [src:protobuf-proto3]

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
  text: 'The v2 decoder fills the default `"en-US"` when reading an older record (backward compatible), while the v1 decoder ignores the optional `locale` metadata field without changing the meaning of `cents` during a rolling deploy (forward compatible). `decodeV1` is for reading only: writing its result back over the record would drop `locale`.'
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
  - Normalized tables keep one source row. [src:azure-data-modeling]
  text: Denormalized copies can go stale when the source value changes; copies intended to stay current can be updated or synchronized asynchronously. [src:mongodb-data-consistency]
- cells:
  - Read full invoice tree
  - Join 3 tables (one example schema)
  - Single document key lookup
  - Embedding fetches the full snapshot in one lookup without joins. [src:azure-data-modeling]
  text: Embedding suits data that changes infrequently, such as a finalized invoice. [src:azure-data-modeling]
- cells:
  - Add new optional `currency` field
  - JSON adds `"currency"` key (requires old readers to accept unknown keys and new readers to handle absence)
  - Protobuf adds unused tag `4` (old readers skip unknown tag; new readers handle absence) [src:protobuf-proto3]
  - Fits a rolling deploy when old servers also keep the field in a record they rewrite; requiring it immediately breaks old records [src:confluent-schema-evolution]
  text: Records that servers on the old version create arrive without `currency`, so keep the field optional until the last old writer is gone and the stored records without it are filled in. Tag `4` must be a number this message has never used. [src:confluent-schema-evolution] [src:protobuf-proto3] [src:fowler-parallel-change]
- cells:
  - Reuse Protobuf tag `2`
  - N/A
  - Reusing a retired tag can cause readers to misinterpret data or skip the field, depending on the old and new wire types. [src:protobuf-proto3]
  - Silent data corruption or dropped fields during rolling deploys. Reserving the retired tag prevents its reuse. [src:protobuf-proto3] [src:protobuf-unknown-fields]
  text: 'Both sides of the rollout are at risk: each server decodes tag `2` under its own schema, whichever version wrote the bytes. [src:protobuf-encoding] [src:protobuf-proto3]'
```

## The trap

Embedding unbounded lists (such as all comments or audit events) inside a single document lets that document grow until it hits a size limit (16 MiB in MongoDB). Reads and updates can also cost more as it grows: DynamoDB charges for the size of the whole item, even when a call reads or changes a few attributes. Store unbounded one-to-many records in a separate table or collection indexed by the parent key (such as `user_id`). [src:mongodb-unbounded-arrays] [src:azure-data-modeling] [src:dynamodb-item-size] Also watch for single-deploy JSON key renames (such as changing `cents` to `amount_cents` in one rollout): first deploy readers that accept both names and prefer `cents`, then writers that write both names. Once every old writer is retired, copy `cents` to `amount_cents` in each stored record with one atomic update, so no newer value is overwritten. Then switch the readers to `amount_cents`, and stop writing `cents` when the last reader has switched. [src:fowler-parallel-change] [src:aws-rollback-safety]

## Quick checks

```quarry-quick
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/qc-forward-compat
  q: What does forward compatibility mean during a rolling backend deployment?
  a: Older code still running on un-upgraded servers can parse and process data written by newer code without failing on unknown fields.
  why: During a rolling deploy, upgraded instances begin writing payloads with new optional fields (such as a `locale` property) before all older instances are replaced; an older reader that rejects unknown keys fails on those payloads.
  cite: confluent-schema-evolution
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/qc-protobuf-tag
  q: Why does renaming a Protobuf field name preserve binary wire compatibility, whereas changing a field's tag number or reusing a retired tag puts compatibility at risk?
  a: Binary Protobuf encodes fields by numeric tag numbers and wire types rather than text names (renaming can affect generated source code and JSON encoding). Changing a tag breaks the binary mapping, and reusing a retired tag can cause older decoders to misinterpret data or skip the field depending on the old and new wire types.
  why: Each decoder looks a tag up in its own schema to learn what the bytes mean, so one tag number with two meanings gives two readings of the same message.
  cite: protobuf-proto3
- id: backend-development/data-models-auth-and-access/relational-document-and-encoding/qc-unbounded-embed
  q: Why should a document database avoid embedding an unbounded array of user activity logs inside the `user` document?
  a: The document keeps growing, so reads and updates of it can cost more and more, and it can reach the document size limit.
  why: Unbounded one-to-many collections belong in a separate table or collection indexed by `user_id`.
  cite: mongodb-unbounded-arrays
```
