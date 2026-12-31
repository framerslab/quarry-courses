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
  - id: azure-load-leveling
    publisher: Microsoft
    title: 'Azure Architecture Center: Queue-Based Load Leveling pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ietf-idempotency
    publisher: Internet Engineering Task Force (IETF)
    title: 'IETF HTTPAPI Draft: The Idempotency-Key HTTP Header Field'
    url: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
    accessed: "2026-12-09"
  - id: virtuous-idempotency
    publisher: Virtuous
    title: 'Virtuous API Docs: Idempotency & Safe Reprocessing'
    url: https://docs.virtuous.org/crm/webhooks/idempotency-and-safe-processing
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-idempotent-apis
    publisher: Amazon Web Services
    title: 'Amazon Builders'' Library: Making retries safe with idempotent APIs'
    url: https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sent-idempotency
    publisher: Sent
    title: 'Sent API reference: Idempotency'
    url: https://docs.sent.dm/reference/api/idempotency
    accessed: "2026-12-24"
    license: All rights reserved
  - id: figment-idempotency
    publisher: Figment
    title: 'Figment API documentation: Idempotency Requests'
    url: https://docs.figment.io/reference/idempotency-requests
    accessed: "2026-12-24"
    license: All rights reserved
  - id: checkout-idempotency
    publisher: Checkout.com
    title: 'Checkout.com documentation: Idempotency'
    url: https://www.checkout.com/docs/developer-resources/api/idempotency
    accessed: "2026-12-24"
    license: All rights reserved
  - id: standard-webhooks
    publisher: Standard Webhooks
    title: Standard Webhooks specification
    url: https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md
    accessed: "2026-12-24"
    license: Apache License 2.0
  - id: stripe-webhooks
    publisher: Stripe
    title: 'Stripe Documentation: Receive Stripe events in your webhook endpoint'
    url: https://docs.stripe.com/webhooks
    accessed: "2026-12-24"
    license: All rights reserved
  - id: slack-verifying-requests
    publisher: Slack
    title: 'Slack Developer Docs: Verifying requests from Slack'
    url: https://docs.slack.dev/authentication/verifying-requests-from-slack/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: shopify-verify-webhooks
    publisher: Shopify
    title: 'Shopify developer documentation: Verify webhook deliveries'
    url: https://shopify.dev/docs/apps/build/webhooks/verify-deliveries
    accessed: "2026-12-24"
    license: All rights reserved
  - id: adyen-webhook-events
    publisher: Adyen
    title: 'Adyen Docs: Handle webhook events'
    url: https://docs.adyen.com/development-resources/webhooks/handle-webhook-events
    accessed: "2026-12-24"
    license: All rights reserved
  - id: stripe-manage-endpoints
    publisher: Stripe
    title: 'Stripe Documentation: Manage webhook endpoints'
    url: https://docs.stripe.com/events/manage-webhook-endpoints
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgres-insert
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: INSERT'
    url: https://www.postgresql.org/docs/current/sql-insert.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: node-crypto
    publisher: OpenJS Foundation
    title: 'Node.js documentation: Crypto'
    url: https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b
    accessed: "2026-12-24"
    license: All rights reserved
    section: crypto.timingSafeEqual(a, b)
  - id: postgres-lock-timeout
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Client Connection Defaults'
    url: https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-LOCK-TIMEOUT
    accessed: "2026-12-28"
    license: PostgreSQL License
    section: lock_timeout
---

# Idempotency keys and webhooks

## In plain words

Because at-least-once queues and network retries can deliver the same request twice, mutating endpoints and webhook receivers rely on **idempotency keys**, so that a repeated request does not repeat its effect. [src:azure-load-leveling] [src:ietf-idempotency] [src:virtuous-idempotency] `POST` endpoints are not naturally idempotent under HTTP, so APIs accept a client-generated `Idempotency-Key` header (typically a UUID) and bind it to the request fingerprint (SHA-256 of method, path with its query string, and body) and stored response. [src:ietf-idempotency] [src:sent-idempotency] [src:figment-idempotency]

Persisting the idempotency key inside the same database transaction as the ledger write (or coordinating with an idempotent downstream operation) provides atomic deduplication even if a worker crashes mid-flight. [src:aws-idempotent-apis] [src:virtuous-idempotency] If a retry arrives with the same key and identical fingerprint after completion, the API replays the saved status and body without executing the charge again; [src:sent-idempotency] [src:figment-idempotency] if the same key arrives with a *different* payload, the API rejects it with `422 Unprocessable Content` (or `409 Conflict`) to catch client bugs; [src:ietf-idempotency] [src:figment-idempotency] and if the first call is still running, it returns `409 Conflict` so the caller retries later. [src:ietf-idempotency] [src:figment-idempotency] In PostgreSQL, insert the key with `ON CONFLICT DO NOTHING`. While another open transaction holds the same key, this insert waits, so set a short `lock_timeout`; when it runs out, roll the transaction back and answer `409`. [src:postgres-insert] [src:postgres-lock-timeout] An insert that adds no row means the first call has committed: read its saved row with a new `SELECT` (at the default `READ COMMITTED` level) and compare the fingerprints.

**Webhooks** flip HTTP direction so providers push asynchronous events (such as `invoice.paid`) to your endpoint. [src:stripe-webhooks] Webhook consumers verify an **HMAC-SHA256 signature** computed over the *raw* request bytes plus a signed timestamp (Standard Webhooks signs the message ID as well), [src:standard-webhooks] [src:slack-verifying-requests] reject timestamps outside an allowed tolerance window (such as `abs(now - timestamp) <= 300s`), [src:slack-verifying-requests] compare digests in constant time, [src:standard-webhooks] commit the unique `event_id` in a deduplication table (`INSERT INTO events (id) VALUES ($1) ON CONFLICT (id) DO NOTHING`) in the same transaction as the outbox row to catch duplicates inside the window, [src:virtuous-idempotency] and return `200 OK` only after durable acceptance. [src:adyen-webhook-events]

## Picture

```quarry-visual
caption: After completion, matching retries can replay the saved response from the idempotency store; [src:figment-idempotency] executing the side effect once also requires coordinating it with the idempotency record or using an idempotent downstream operation. [src:aws-idempotent-apis] [src:virtuous-idempotency]
alt: 'Sequence diagram across Client, PaymentAPI, and IdemStore: first POST with Key K1 inserts K1 plus hash and saves 201 ch_99 (response lost to timeout); retried POST with Key K1 looks up K1 and verifies the payload hash, replaying cached 201 ch_99 when the hash matches or returning 422 when the hash differs.'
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
  alt: Sequence diagram showing Client sending POST /charges with Key K1, PaymentAPI recording K1 plus hash and saving 201 ch_99, and on retry looking up K1 and verifying the payload hash before either replaying cached 201 ch_99 on match or returning 422 on mismatch.
```

![Sequence diagram showing Client sending POST /charges with Key K1, PaymentAPI recording K1 plus hash and saving 201 ch_99, and on retry looking up K1 and verifying the payload hash before either replaying cached 201 ch_99 on match or returning 422 on mismatch.](./assets/diagrams/idempotency-keys-and-webhooks-picture-1.svg)

## Why it works

A request can time out after the server already committed a payment, and the client cannot tell. [src:ietf-idempotency] Without `Idempotency-Key` storage on `POST` routes and `event_id` deduplication on webhook receivers, ordinary retries can turn into repeated charges and duplicate emails. [src:ietf-idempotency] [src:azure-load-leveling] [src:virtuous-idempotency]

## The rule

Store `(scope, idempotency_key)` with a unique constraint and payload hash, [src:ietf-idempotency] replay saved responses on matching retries, reject mismatched payloads on reused keys, [src:sent-idempotency] and verify raw-body HMAC signatures plus timestamps before deduplicating and queuing incoming webhooks. [src:standard-webhooks] [src:stripe-manage-endpoints]

## How to do it

1. Scope idempotency keys by `(tenant_id, key)` with a unique index so one tenant cannot collide with or read another tenant's cached response. [src:ietf-idempotency] [src:figment-idempotency]
2. Compute a SHA-256 fingerprint over the HTTP method, target path with its query string, and canonical request body (or over the canonical body alone when the key store is already scoped to one fixed endpoint that takes no query parameters) and compare it on key hit so reusing a key with different parameters returns `422` instead of replaying the earlier response. [src:ietf-idempotency] [src:figment-idempotency] [src:sent-idempotency]
3. Set a bounded retention TTL on idempotency records (for example 24 to 72 hours) [src:sent-idempotency] [src:checkout-idempotency] so storage stays bounded while covering expected client retry windows. [src:ietf-idempotency] [src:virtuous-idempotency]
4. For incoming webhooks, first verify that the signed timestamp falls within your allowed tolerance window (for example `abs(now - timestamp) <= 300s`, returning `400` if out of window), [src:slack-verifying-requests] [src:stripe-webhooks] then preserve the exact raw request body bytes before JSON parsing to assemble the provider-defined signing input (for example, `msg_id.timestamp.payload` in Standard Webhooks), compute HMAC-SHA256, [src:slack-verifying-requests] [src:standard-webhooks] validate decoded signature format and length, and compare in constant time (returning `401` on mismatch). [src:shopify-verify-webhooks]
5. Only after both timestamp and HMAC checks pass, insert `webhook_event_id` (`INSERT INTO events (id) VALUES ($1) ON CONFLICT (id) DO NOTHING RETURNING id`) inside a transaction: only when the insert adds a new event ID, write the outbox record in the same transaction, commit, and answer `200 OK`; [src:adyen-webhook-events] [src:postgres-insert] [src:virtuous-idempotency] if no row is inserted (an already-accepted duplicate), end the transaction and answer `200 OK` without queuing the work again; [src:stripe-manage-endpoints] and if durable acceptance fails, roll back and return `5xx`, so a provider that has attempts left can deliver the event again. [src:virtuous-idempotency] [src:standard-webhooks]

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
  text: 'This process-local `Map` illustrates idempotency lookup for one fixed charge endpoint using collision-free tuple keys (`JSON.stringify([tenantId, key])`; production systems enforce a shared `(tenant_id, key)` unique constraint in durable storage) and recursive key-sorted canonical JSON (`canonicalJson`) before hashing: the retry for tenant `t-1` with key `k-1` sends keys in reversed order yet matches the SHA-256 hash and replays the exact saved `response` (`ch_1`) without incrementing `chargesRun` (`replayed` is diagnostic metadata outside the HTTP response body), while reusing `k-1` with a different amount returns `422`.'
```

## Trace

```quarry-trace
caption: Walk through four core verification and ingestion steps of a webhook receiver
columns:
- Step
- Check performed
- Outcome / if failed
rows:
- cells:
  - "1. Timestamp window"
  - '`abs(now - headerTs) <= 300s`'
  - Return `400` (rejects out-of-window timestamp).
  text: Blocks replay of an old captured request outside the tolerance window once signature verification in Step 2 authenticates the timestamp along with the payload. [src:stripe-webhooks]
- cells:
  - "2. HMAC over signing input"
  - 'HMAC over the provider''s signing input (in Standard Webhooks: message ID, timestamp and raw bytes [src:standard-webhooks]); check format & length, then `timingSafeEqual(expected, got)`'
  - Return `401` (rejects malformed or invalid signature).
  text: The signature covers the timestamp as well, so this step also shows that Step 1's timestamp came from the sender. [src:standard-webhooks] [src:stripe-webhooks] Node.js throws when the two buffers differ in length, so compare the lengths first. [src:node-crypto] A valid request replayed inside the window passes both steps; Step 3 catches it once its event ID has been recorded.
- cells:
  - "3. Atomic dedup + outbox"
  - '`INSERT INTO events (id) VALUES ($1) ON CONFLICT (id) DO NOTHING RETURNING id`; write outbox only when a new row is inserted'
  - 'New event: commit dedup + outbox together. Duplicate: end the transaction, enqueue nothing. Write error: roll back transaction.'
  text: For example, if a handler marks `evt_9` seen in one transaction and crashes before writing the outbox row, a later provider retry hits the existing `evt_9` row and silently drops the event; pairing `RETURNING id` with the outbox write in one transaction prevents that split state. [src:virtuous-idempotency] [src:postgres-insert]
- cells:
  - "4. Acknowledge after durable commit"
  - Send HTTP status based on Step 3's commit outcome
  - 'Committed new event or already-accepted duplicate: `200 OK`. Rolled-back write failure: `500` or `503`, so the sender can deliver it again.'
  text: The slow work runs later in a worker, so the sender gets its answer quickly. [src:adyen-webhook-events] [src:stripe-manage-endpoints]
```

## The trap

Computing the webhook HMAC signature over `JSON.stringify(req.body)` instead of the raw HTTP request bytes breaks whenever key order, whitespace, or Unicode escaping differs from the sender's wire payload. [src:stripe-manage-endpoints] [src:standard-webhooks] Likewise, answering an already-processed duplicate event with an error status can make the sender deliver it again, and some senders disable an endpoint that keeps failing. [src:stripe-manage-endpoints] [src:shopify-verify-webhooks] [src:standard-webhooks]

## Quick checks

```quarry-quick
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/qc-reused-key-diff-body
  q: What should an API return if a client sends an already-used `Idempotency-Key` for a request with other content, such as another amount?
  a: Return `422 Unprocessable Content` (or `409 Conflict`) instead of replaying the earlier response or running a new write.
  why: Validating a request payload fingerprint catches bugs where a client accidentally reuses one key across unrelated actions.
  cite: ietf-idempotency
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/qc-webhook-raw-bytes
  q: Why must a webhook endpoint verify the HMAC-SHA256 signature against the raw request body bytes rather than parsed-and-re-stringified JSON?
  a: JSON parsing and re-serialization can change whitespace, key order, or escaping, producing a different HMAC digest than the sender signed.
  why: One JSON value can be written as many different texts, and a signature covers one exact sequence of bytes.
  cite: stripe-manage-endpoints
- id: backend-development/async-queues-and-realtime-apis/idempotency-keys-and-webhooks/qc-webhook-timestamp
  q: Why do signed webhook headers include a timestamp inside the HMAC input?
  a: Signing the timestamp stops someone from altering it to make an old captured request appear fresh, letting the receiver reject requests outside the allowed time window (paired with `event_id` deduplication for replays inside the window).
  why: If a webhook sent an unsigned timestamp header, an attacker could replay a week-old captured payload with a forged current timestamp and pass the 300-second window check; signing the timestamp means the forged value no longer matches the HMAC, so the request fails with `401`.
  cite: stripe-webhooks
```
