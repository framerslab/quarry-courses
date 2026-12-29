---
id: "782daac6-d389-5c60-a58c-940280300158"
slug: rbac-abac-and-bola-defense
title: RBAC, ABAC, and BOLA defense
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/data-models-auth-and-access/rbac-abac-and-bola-defense
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: owasp-api-bola
    publisher: OWASP Foundation
    title: 'OWASP API Security Top 10: API1 Broken Object Level Authorization & API5 BFLA'
    url: https://api-security.owasp.org/
    accessed: "2026-12-09"
  - id: owasp-authz
    publisher: OWASP Foundation
    title: OWASP Authorization Cheat Sheet (RBAC, ABAC, and Default Deny)
    url: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
    accessed: "2026-12-09"
---

# RBAC, ABAC, and BOLA defense

## In plain words

Authentication verifies who the caller is via session cookies or signed JWT claims, whereas **authorization** decides whether that principal may perform the requested action on the target object. Treating an authenticated token as permission to read any ID in the database creates **Broken Object Level Authorization (BOLA)**, the top critical vulnerability on the OWASP API Security Top 10. [src:owasp-api-bola] [src:owasp-authz]

Backends enforce authorization in two complementary layers. **Role-Based Access Control (RBAC)** checks coarse function-level capabilities (`viewer`, `editor`, `admin`) to enforce function-level authorization (addressing Broken Function Level Authorization, BFLA), while **Attribute-Based Access Control (ABAC)** evaluates fine-grained rules over subject, resource, action, and context (`resource.tenantId === user.tenantId && resource.status !== "locked"`). Under default-deny, any request reaching the policy check without a matching allow rule returns a deny decision (`403 Forbidden`). [src:owasp-authz]

Whenever an endpoint accesses a tenant-owned or user-owned record, enforce object-level authorization using the verified server-side principal (for example, scoping the SQL predicate with `WHERE id = $1 AND tenant_id = $2` alongside per-document permission checks) rather than trusting an unverified owner parameter from the request. Returning `404 Not Found` uniformly when a scoped lookup finds no matching row yields the same status code whether an ID is absent or belongs to another tenant. [src:owasp-api-bola]

## Picture

```quarry-visual
caption: Protected API requests pass identity, function-level policy, and object-level permission checks under default deny. [src:owasp-authz]
alt: 'Top-down decision flowchart: Request enters AuthN check (No -> 401), then Function-level policy check (No -> 403), then Object-level permission check (No -> 404/403, Yes -> 200 OK). [src:owasp-authz]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R[API Request] --> A{Valid AuthN?}
        A -->|No| E401[401 Unauth]
        A -->|Yes| B{Action allowed?}
        B -->|No| E403[403 Forbidden]
        B -->|Yes| C{Object permitted?}
        C -->|No| E404[404 / 403]
        C -->|Yes| OK[200 Allowed]
    title: Default-deny AuthZ pipeline
  alt: Flowchart checking Valid AuthN (No gives 401), Action allowed (No gives 403), and Object permitted (No gives 404/403, Yes gives 200 Allowed). [src:owasp-authz]
```

![Flowchart checking Valid AuthN (No gives 401), Action allowed (No gives 403), and Object permitted (No gives 404/403, Yes gives 200 Allowed).](./assets/diagrams/rbac-abac-and-bola-defense-picture-1.svg)

## Why it works

BOLA exploits require no specialized tooling: an attacker changes `/v1/invoices/1042` to `/v1/invoices/1043`. Centralizing function-level checks on protected actions and object-level authorization inside data-access queries targets horizontal and vertical privilege escalation. [src:owasp-api-bola]

## The rule

Enforce default-deny function-level authorization (RBAC/ABAC) for each protected action and object-level authorization whenever an endpoint accesses a protected object: a request may identify the target object, while verified server-side identity and policy determine access. [src:owasp-api-bola] [src:owasp-authz]

## How to do it

1. Require authentication globally by default and mark only explicit public routes (`/healthz`, `/login`) as unauthenticated. [src:owasp-authz]
2. Extract `userId`, `tenantId`, and `role` from the verified session or JWT (or explicitly verify that the caller is authorized for a requested tenant) instead of trusting an unverified `user_id` or `tenant_id` sent in the request body or query string. [src:owasp-authz]
3. Check function-level permissions (`canReadInvoice(user)`, `canDeleteInvoice(user)`) in centralized policy helpers before performing protected reads or mutations. [src:owasp-authz]
4. Enforce object-level authorization on every protected record access (for example, adding `AND tenant_id = $2` or `AND owner_id = $2` in SQL `SELECT`, `UPDATE`, and `DELETE` queries when policy scopes access by tenant or owner). [src:owasp-api-bola]
5. Write automated cross-tenant negative tests verifying that User A receives `403` or `404` when requesting User B's valid resource ID. [src:owasp-api-bola]

## Worked example

```quarry-example
- id: backend-development/data-models-auth-and-access/rbac-abac-and-bola-defense/tenant-scoped-policy
  title: Enforce role and tenant ownership checks on object access
  code: |
    const invoices = [
      { id: "inv-1", tenantId: "t-a", amount: 500 },
      { id: "inv-2", tenantId: "t-b", amount: 900 }
    ];

    const ROLE_PERMS = new Map([
      ["viewer", new Set(["read"])],
      ["admin", new Set(["read", "delete"])]
    ]);

    function authorize(user, action, invoiceId) {
      if (!user) return { status: 401 };
      const perms = ROLE_PERMS.get(user.role) || new Set();
      if (!perms.has(action)) return { status: 403, reason: "bfla-denied" };
      const doc = invoices.find((inv) => inv.id === invoiceId && inv.tenantId === user.tenantId);
      if (!doc) return { status: 404, reason: "scoped-not-found" };
      return { status: 200, doc };
    }

    const alice = { id: "u-1", tenantId: "t-a", role: "viewer" };
    console.log("Own read:", JSON.stringify(authorize(alice, "read", "inv-1")));
    console.log("Cross-tenant read:", JSON.stringify(authorize(alice, "read", "inv-2")));
    console.log("Viewer delete:", JSON.stringify(authorize(alice, "delete", "inv-1")));
  stdin: ""
  output: |
    Own read: {"status":200,"doc":{"id":"inv-1","tenantId":"t-a","amount":500}}
    Cross-tenant read: {"status":404,"reason":"scoped-not-found"}
    Viewer delete: {"status":403,"reason":"bfla-denied"}
  text: Alice reads her own tenant's `inv-1` (`200`), receives `404` when requesting Tenant B's `inv-2` (object-level check), and receives `403` when attempting `delete` as a `viewer` (function-level check); using a `Map` for `ROLE_PERMS` also ensures unrecognized role names default to deny without prototype-lookup errors. [src:owasp-api-bola]
```

## Trace

```quarry-trace
caption: Distinguish common OWASP API authorization bugs and their concrete fixes
columns:
- Vulnerability
- Broken pattern
- Defense
rows:
- cells:
  - BOLA (API1)
  - '`SELECT * FROM docs WHERE id = $1`'
  - Enforce caller permission for the specific document and action (for example, `AND tenant_id = $2` from the verified session).
  text: Enforces object-level authorization for the requested document and action; a verified tenant filter enforces tenant isolation and suffices only when policy grants the caller that action on every document in the tenant. [src:owasp-api-bola]
- cells:
  - BFLA (API5)
  - Hiding an Admin button in UI only
  - Check `role === "admin"` on the backend route.
  text: UI visibility is not a security boundary because attackers call backend APIs directly. [src:owasp-api-bola]
- cells:
  - Client-supplied owner
  - Reading `tenantId` from `req.body`
  - Use the tenant scope from the verified token or session, or verify that the caller is authorized for a requested tenant before using it.
  text: 'If a handler accepts `req.body.tenantId` without checking membership, a caller in Tenant A can send `tenantId: "t-b"` and read or alter Tenant B''s records; multi-tenant workspace switchers must first pass an explicit server-side membership check for the requested tenant. [src:owasp-authz]'
- cells:
  - ID enumeration
  - Returning `403` on others' IDs, `404` on missing
  - Return `404` uniformly when scoped lookup finds no row.
  text: A tenant-scoped `WHERE` query yields zero rows in both cases, avoiding an oracle that reveals which resource IDs exist in other tenants. [src:owasp-api-bola]
```

## The trap

Relying on UUIDs instead of sequential integers does NOT fix BOLA: if a UUID leaks in logs, referrer headers, or shared links, an endpoint without an object-level authorization check still hands over another tenant's private record. Always enforce server-side object authorization regardless of ID format. [src:owasp-api-bola]

## Quick checks

```quarry-quick
- id: backend-development/data-models-auth-and-access/rbac-abac-and-bola-defense/qc-uuid-not-bola-fix
  q: A user belongs to Tenant A and Tenant B and sends `GET /v1/invoices/inv-9?tenant_id=t-c`, where `t-c` is another organization. What server checks apply, and how does returning `404` on scoped misses prevent an existence oracle?
  a: Verify the caller's identity and permission to read invoices in `t-c` before looking up `inv-9`; deny this caller because they only have access to Tenants A and B. For an authorized tenant, scope the lookup by invoice ID and tenant ID (`WHERE id = $1 AND tenant_id = $2`) and enforce any invoice-specific access policy. Returning the same `404 Not Found` for an absent invoice and for one outside the caller's authorized scope avoids revealing whether the invoice exists elsewhere.
  why: Returning `403` for existing cross-tenant IDs and `404` for absent ones lets an attacker probe IDs to map which invoices belong to other organizations; verifying tenant membership before querying prevents a multi-tenant caller from pivoting into an unauthorized organization via a tampered query parameter.
  cite: owasp-api-bola
- id: backend-development/data-models-auth-and-access/rbac-abac-and-bola-defense/qc-bola-vs-bfla
  q: How does BOLA (API1) differ from BFLA (API5)?
  a: BOLA is access to an unauthorized object through a function the caller may use; BFLA is access to a function the caller lacks permission to use.
  why: Defending protected endpoints requires function-level authorization for each protected action and object-level authorization whenever an object is accessed.
  cite: owasp-api-bola
- id: backend-development/data-models-auth-and-access/rbac-abac-and-bola-defense/qc-default-deny
  q: What should a policy engine return when no explicit permission rule matches an incoming user role and action?
  a: Return a deny decision; for an authenticated caller, the HTTP handler returns `403 Forbidden`.
  why: In a default-deny lookup (such as a role-to-permissions `Map`), an unrecognized role or an action not explicitly granted to that role evaluates to no matching permission and fails closed.
  cite: owasp-authz
```
