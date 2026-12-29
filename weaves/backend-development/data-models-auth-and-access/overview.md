---
id: "6a72fe9e-1146-5d3b-a2a6-525ee0b8bf3d"
slug: overview
title: Data models, auth, and access control
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/data-models-auth-and-access
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - relational-document-and-encoding
  - password-hashing-and-sessions
  - jwt-refresh-and-oauth2-pkce
  - rbac-abac-and-bola-defense
---

# Data models, auth, and access control

## The story

Choose between relational and document storage, evolve JSON and Protobuf schemas across rolling deploys, hash passwords with Argon2id, manage HttpOnly sessions, rotate JWT refresh tokens, implement OAuth 2.0 PKCE, and enforce server-side authorization checks against BOLA.

## Vocabulary

```quarry-vocab
- id: schema-evolution
  term: Schema evolution
  plain: Updating data formats so older code reads newer records (forward compatibility) and newer code reads older records (backward compatibility).
- id: argon2id
  term: Argon2id
  plain: A memory-hard password hashing algorithm designed to resist GPU and ASIC brute-force cracking using configurable memory, iteration, and parallelism costs.
- id: pkce
  term: PKCE
  plain: 'Proof Key for Code Exchange: an OAuth 2.0 extension where the token endpoint checks that the submitted code verifier matches the code challenge bound to the authorization code before issuing tokens.'
- id: bola
  term: BOLA
  plain: 'Broken Object Level Authorization (OWASP API1): failing to verify that the authenticated caller owns or may access the specific object ID requested.'
- id: rbac
  term: RBAC
  plain: 'Role-Based Access Control: granting permissions to named roles (viewer, editor, admin) and assigning users to those roles.'
```
