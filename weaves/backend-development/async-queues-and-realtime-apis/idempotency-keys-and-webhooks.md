---
id: d358c08c-693b-567a-9eb5-2cdb6f9529c4
slug: idempotency-keys-and-webhooks
title: Idempotency keys and webhooks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ietf-idempotency
    publisher: Internet Engineering Task Force (IETF)
    title: 'IETF HTTPAPI Draft: The Idempotency-Key HTTP Header Field'
    url: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
    accessed: "2026-12-09"
  - id: geewax-api
    publisher: Manning Publications
    title: 'JJ Geewax: API Design Patterns (Idempotency & Webhooks)'
    url: https://www.manning.com/books/api-design-patterns
    accessed: "2026-12-09"
  - id: owasp-webhooks
    publisher: OWASP Foundation
    title: OWASP API Security & Webhook Verification Guidance
    url: https://api-security.owasp.org/
    accessed: "2026-12-09"
---

# Idempotency keys and webhooks

## In plain words

Because at-least-once queues and network retries inevitably deliver duplicate requests, mutating endpoints and webhook receivers rely on **idempotency keys** to apply each effect at most once. `POST` endpoints are not naturally idempotent under HTTP, so APIs accept a client-generated `Idempotency-Key` header (typically a UUID) and bind it atomically to the request fingerprint (SHA-256 of method, path, and body) and stored response. [src:geewax-api] [src:ietf-idempotency]

Persisting the idempotency key inside the same database transaction as the ledger write (or coordinating with an idempotent downstream operation) provides atomic deduplication even if a worker crashes mid-flight. If a retry arrives with the same key and identical fingerprint after completion, the API replays the saved status and body without executing the charge again; if the same key arrives with a *different* payload, the API rejects it with `422 Unprocessable Content` (or `409 Conflict`) to catch client bugs; and if the first call is still running, return `409 Conflict` so the caller retries later. [src:ietf-idempotency] [src:geewax-api]

**Webhooks** flip HTTP direction so providers push asynchronous events (`invoice.paid`, `shipment.delivered`) to your endpoint. Webhook consumers verify an **HMAC-SHA256 signature** computed over the *raw* request bytes plus a signed timestamp, reject timestamps outside an allowed tolerance window (such as `abs(now - timestamp) <= 300s`), compare digests in constant time, commit the unique `event_id` in a deduplication table (`INSERT INTO events (id) VALUES ($1) ON CONFLICT (id) DO NOTHING`) atomically with an outbox write or durable enqueue to catch duplicates inside the window, and return `200 OK` only after durable acceptance. [src:owasp-webhooks] [src:geewax-api]

## Picture

```quarry-visual
caption: After completion, matching retries can replay the saved response from the idempotency store; executing the side effect once also requires coordinating it with the idempotency record or using an idempotent downstream operation. [src:ietf-idempotency]
alt: 'Sequence diagram across Client, PaymentAPI, and IdemStore: first POST with Key K1 inserts K1 plus hash and saves 201 ch_99 (response lost to timeout); retried POST with Key K1 looks up K1 and verifies the payload hash, replaying cached 201 ch_99 when the hash matches or returning 422 when the hash differs. [src:ietf-idempotency]'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant A as PaymentAPI
        participant S as IdemStore
        C->>A: POST /charges (Key K1)
        A->>S: INSERT K1 + hash
        S-->>A: new key locked
        A->>S: save 201 ch_99
        A-->>C: 201 (timeout lost)
        C->>A: Retry POST (Key K1)
        A->>S: lookup K1 + verify hash
        alt Hash matches
          S-->>A: cached 201 ch_99
          A-->>C: 201 ch_99 (replayed)
        else Hash differs
          A-->>C: 422 body mismatch
        end
    title: Idempotent POST retry flow
  alt: Sequence diagram showing Client sending POST /charges with Key K1, PaymentAPI recording K1 plus hash and saving 201 ch_99, and on retry looking up K1 and verifying the payload hash before either replaying cached 201 ch_99 on match or returning 422 on mismatch. [src:ietf-idempotency]
```

![Sequence diagram showing Client sending POST /charges with Key K1, PaymentAPI recording K1 plus hash and saving 201 ch_99, and on retry looking up K1 and verifying the payload hash before either replaying cached 201 ch_99 on match or returning 422 on mismatch.](./assets/diagrams/idempotency-keys-and-webhooks-picture-1.svg)

## Why it works

Mobile networks drop responses after the server already committed a payment. Without `Idempotency-Key` storage on `POST` routes and `event_id` deduplication on webhook receivers, ordinary client retries turn into duplicate charges and double-shipped orders. [src:ietf-idempotency] [src:geewax-api]

## The rule

Store `(scope, idempotency_key)` with a unique constraint and payload hash, replay saved responses on matching retries, reject mismatched payloads on reused keys, and verify raw-body HMAC signatures plus timestamps before deduplicating and queuing incoming webhooks. [src:ietf-idempotency] [src:owasp-webhooks]

## How to do it

1. Scope idempotency keys by `(tenant_id, key)` with a unique index so one tenant cannot collide with or read another tenant's cached response. [src:ietf-idempotency]
2. Compute a SHA-256 fingerprint over the HTTP method, target path, and canonical request body (or over the canonical body alone when the key store is already scoped to one fixed endpoint) and compare it on key hit so reusing a key with different parameters returns `422` instead of replaying the earlier response. [src:ietf-idempotency]
3. Set a bounded retention TTL on idempotency records (for example 24 to 72 hours) so storage stays bounded while covering expected client retry windows. [src:ietf-idempotency] [src:geewax-api]
4. For incoming webhooks, first verify that the signed timestamp falls within your allowed tolerance window (for example `abs(now - timestamp) <= 300s`, returning `400` if out of window), then preserve the exact raw request body bytes before JSON parsing to assemble the provider-defined signing input (for example, `timestamp + "." + rawBody`), compute HMAC-SHA256, validate decoded signature format and length, and compare in constant time (returning `401` on mismatch). [src:owasp-webhooks]
5. Only after both timestamp and HMAC checks pass, insert `webhook_event_id` (`INSERT INTO events (id) VALUES ($1) ON CONFLICT (id) DO NOTHING RETURNING id`) inside a transaction: only when the insert adds a new event ID, write the outbox record or durable enqueue in that durable acceptance path before answering `200 OK`; if no row is inserted (an already-accepted duplicate), answer `200 OK` without queuing the work again; and if durable acceptance fails, roll back and return `5xx` so the sender retries. [src:owasp-webhooks] [src:geewax-api]

## Worked example

```quarry-example
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/idempotent-charge-store
  title: Deduplicate retried POST charges with tenant-scoped keys and SHA-256 payload hashes
  code: |
    const crypto = require("crypto");
    const idem = new Map();
    let chargesRun = 0;

    function canonicalJson(value) {
      if (Array.isArray(value)) return `[${value.map(canonicalJson).join(",")}]`;
      if (value && typeof value === "object") {
        return `{${Object.keys(value).sort().map((k) => `${JSON.stringify(k)}:${canonicalJson(value[k])}`).join(",")}}`;
      }
      return JSON.stringify(value);
    }

    function postCharge(tenantId, key, body) {
      const scopedKey = JSON.stringify([tenantId, key]);
      const payloadHash = crypto.createHash("sha256").update(canonicalJson(body)).digest("hex");
      if (idem.has(scopedKey)) {
        const saved = idem.get(scopedKey);
        if (saved.payloadHash !== payloadHash) {
          return { replayed: false, response: { status: 422, error: "key-reused-with-different-body" } };
        }
        return { replayed: true, response: saved.response };
      }
      chargesRun += 1;
      const response = { status: 201, chargeId: `ch_${chargesRun}`, cents: body.cents };
      idem.set(scopedKey, { payloadHash, response });
      return { replayed: false, response };
    }

    console.log("1st:", JSON.stringify(postCharge("t-1", "k-1", { cents: 500, currency: "USD" })));
    console.log("Retry:", JSON.stringify(postCharge("t-1", "k-1", { currency: "USD", cents: 500 })));
    console.log("Mismatch:", JSON.stringify(postCharge("t-1", "k-1", { cents: 999, currency: "USD" })));
    console.log("Charges executed:", chargesRun);
  stdin: ""
  output: "1st: {\"replayed\":false,\"response\":{\"status\":201,\"chargeId\":\"ch_1\",\"cents\":500}}\nRetry: {\"replayed\":true,\"response\":{\"status\":201,\"chargeId\":\"ch_1\",\"cents\":500}}\nMismatch: {\"replayed\":false,\"response\":{\"status\":422,\"error\":\"key-reused-with-different-body\"}}\nCharges executed: 1\n"
  text: 'This process-local `Map` illustrates idempotency lookup for one fixed charge endpoint using collision-free tuple keys (`JSON.stringify([tenantId, key])`; production systems enforce a shared `(tenant_id, key)` unique constraint in durable storage) and recursive key-sorted canonical JSON (`canonicalJson`) before hashing: the retry for tenant `t-1` with key `k-1` sends keys in reversed order yet matches the SHA-256 hash and replays the exact saved `response` (`ch_1`) without incrementing `chargesRun` (`replayed` is diagnostic metadata outside the HTTP response body), while reusing `k-1` with a different amount returns `422`. [src:ietf-idempotency]'
```

## Trace

```quarry-trace
caption: Walk through four core verification and ingestion steps of a webhook receiver [src:owasp-webhooks] [src:geewax-api]
columns:
- Step
- Check performed
- Outcome / if failed
rows:
- cells:
  - "1. Timestamp window"
  - '`abs(now - headerTs) <= 300s`'
  - Return `400` (rejects out-of-window timestamp).
  text: Blocks replay of an old captured request outside the tolerance window once signature verification in Step 2 authenticates the timestamp along with the payload. [src:owasp-webhooks]
- cells:
  - "2. HMAC over signing input"
  - HMAC over provider-defined signing input (timestamp + raw bytes); check format & length, then `timingSafeEqual(expected, got)`
  - Return `401` (rejects malformed or invalid signature).
  text: Compute the HMAC over the provider-defined signing input covering both the timestamp and raw request bytes (so Step 1's timestamp is authenticated with the payload), reject malformed signatures, confirm matching buffer lengths before calling `timingSafeEqual(expected, got)` (Node.js throws on mismatched lengths), and return `401` on mismatch; valid replays inside the 300-second window are deduplicated in Step 3. [src:owasp-webhooks]
- cells:
  - "3. Atomic dedup + outbox"
  - '`INSERT INTO events (id) VALUES ($1) ON CONFLICT (id) DO NOTHING RETURNING id`; write outbox only when a new row is inserted'
  - 'New event: commit dedup + outbox together. Duplicate: skip enqueue. Write error: roll back transaction.'
  text: For example, if a handler marks `evt_9` seen in one transaction and crashes before writing the outbox row, a later provider retry hits the existing `evt_9` row and silently drops the event; pairing `RETURNING id` with the outbox write in one transaction prevents that split state. [src:owasp-webhooks] [src:geewax-api]
- cells:
  - "4. Acknowledge after durable commit"
  - Send HTTP status based on Step 3's commit outcome
  - 'Committed new event or already-accepted duplicate: `200 OK`. Rolled-back write failure: `500` or `503` so the sender retries.'
  text: Returning `200 OK` only after durable acceptance (or for an already-accepted duplicate) keeps the HTTP handler fast while heavy work runs asynchronously in a worker, whereas `5xx` on rollback signals the sender to retry. [src:owasp-webhooks] [src:geewax-api]
```

## The trap

Computing the webhook HMAC signature over `JSON.stringify(req.body)` instead of the raw HTTP request bytes breaks whenever key order, whitespace, or Unicode escaping differs from the sender's wire payload. Likewise, forgetting to return `200 OK` on an already-processed duplicate webhook event causes the sender to keep retrying it until it disables your webhook endpoint. [src:owasp-webhooks]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/qc-reused-key-diff-body
  q: What should an API return if a client sends an already-used `Idempotency-Key` with a different request body?
  a: Return `422 Unprocessable Content` (or `409 Conflict`) instead of replaying the earlier response or running a new write.
  why: Validating a request payload fingerprint catches bugs where a client accidentally reuses one key across unrelated actions.
  cite: ietf-idempotency
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/qc-webhook-raw-bytes
  q: Why must a webhook endpoint verify the HMAC-SHA256 signature against the raw request body bytes rather than parsed-and-re-stringified JSON?
  a: JSON parsing and re-serialization can change whitespace, key order, or escaping, producing a different HMAC digest than the sender signed.
  why: Cryptographic signatures bind to the exact byte sequence sent over the wire.
  cite: owasp-webhooks
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/qc-webhook-timestamp
  q: Why do signed webhook headers include a timestamp inside the HMAC input?
  a: Signing the timestamp stops someone from altering it to make an old captured request appear fresh, letting the receiver reject requests outside the allowed time window (paired with `event_id` deduplication for replays inside the window).
  why: If a webhook sent an unsigned timestamp header, an attacker could replay a week-old captured payload with a forged current timestamp and pass the 300-second window check; signing the timestamp ensures any tampering invalidates the HMAC and fails with `401`.
  cite: owasp-webhooks
```
