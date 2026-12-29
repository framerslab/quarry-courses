---
id: b354986d-cd01-5527-9286-c7712c714e41
slug: zero-downtime-database-migrations
title: Staged database schema migrations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: humble-farley
    publisher: Pearson / Addison-Wesley
    title: 'Jez Humble and David Farley: Continuous Delivery: Managing Data and Database Migrations'
    url: https://www.pearson.com/en-us/subject-catalog/p/continuous-delivery-reliable-software-releases-through-build-test-and-deployment-automation/P200000009113/9780321601919
    accessed: "2026-12-09"
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: Admin Processes'
    url: https://12factor.net/
    accessed: "2026-12-09"
  - id: google-sre
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Data Integrity and Release Safety'
    url: https://sre.google/sre-book/table-of-contents/
    accessed: "2026-12-09"
---

# Staged database schema migrations

## In plain words

Database schema changes cannot swap instantaneously alongside application binaries; delivery pipelines store versioned forward-only SQL migrations in source control and split breaking changes into expand-and-contract steps so old and new application versions can query the same database while coexisting. [src:humble-farley] [src:twelve-factor]

Stateless app containers can be swapped in seconds, whereas a shared backing database must stay compatible with both old and new code during rollout. During a rolling or canary deploy, both versions N and N+1 serve live traffic at once and query the same database schema. Running migrations inside each web container's startup command causes concurrent replicas to race on schema locks and delays pod readiness, so pipelines execute migrations as a one-off pre-deploy admin job. If a deploy immediately renames or drops a column, running version N instances fail when querying the old column and rolling back version N+1 breaks against the altered schema. [src:humble-farley] [src:twelve-factor]

The expand-and-contract pattern separates a column rename or schema change into staged releases: first expand by adding the new nullable column and building indexes concurrently; second deploy app code that dual-writes both old and new columns and, once all old single-writing instances are retired, backfill all historical rows in throttled batches; third retire rollback targets that write only the old column before enforcing new-column constraints and switching reads to the new column; fourth retire all readers and rollback targets of the old column before stopping writes to it; and finally contract by dropping the obsolete column once no running version or rollback target uses it. [src:humble-farley] [src:google-sre]

## Picture

```quarry-visual
caption: Four expand-and-contract migration stages separating schema expansion, dual-write backfill, cutover, and cleanup. [src:humble-farley]
alt: 'Sequential stage tiles illustrating expand-and-contract migration: Expand adds the new column, Dual-write keeps both columns in sync while backfilling the new column from the old column, Switch moves reads to the new column and retires old-column writes, and Contract drops the unused old column. [src:humble-farley]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Expand"
      - Add new column
    - - "2. Dual-write"
      - Sync & backfill
    - - "3. Switch"
      - Retire old path
    - - "4. Contract"
      - Drop old column
  alt: 'Sequential stage tiles illustrating expand-and-contract migration: Expand adds the new column, Dual-write keeps both columns in sync while backfilling the new column from the old column, Switch moves reads to the new column and retires old-column writes, and Contract drops the unused old column. [src:humble-farley]'
```

![Sequential stage tiles illustrating expand-and-contract migration: Expand adds the new column, Dual-write keeps both columns in sync while backfilling the new column from the old column, Switch moves reads to the new column and retires old-column writes, and Contract drops the unused old column.](./assets/diagrams/zero-downtime-database-migrations-picture-1.svg)

## Why it works

An untested ALTER TABLE statement that rewrites a 50-million-row table takes an exclusive lock that blocks every checkout for ten minutes, and running a destructive down-migration during an emergency rollback can permanently erase new customer orders written during the canary window. [src:humble-farley] [src:google-sre]

## The rule

Commit numbered, forward-only migrations in Git, run compatible prerequisite migrations as one-off admin tasks before rollout, keep schema changes compatible across coexisting versions via expand-and-contract, and contract only after all running versions and allowed rollback versions have stopped reading and writing the old column. [src:humble-farley] [src:twelve-factor]

## How to do it

1. Store numbered SQL migration scripts (such as 0042_add_full_name.sql) in version control tracked by a migration history table. [src:humble-farley]
2. Run compatible prerequisite migrations as an explicit one-off pre-deploy admin job (Twelve-Factor admin process) rather than letting starting replicas race on schema locks and delay pod readiness. [src:twelve-factor]
3. For renames or type changes, run Expand first (ADD COLUMN nullable, CREATE INDEX CONCURRENTLY) to avoid a full table-rewrite write block. [src:humble-farley]
4. Deploy app code that dual-writes old and new columns, retire all old single-writing instances before starting the throttled backfill, retire old-writer rollback targets before enforcing new-column constraints and switching reads, retire all readers and rollback targets of the old column before stopping writes to it, and run Contract (DROP COLUMN) in a separate final release. [src:humble-farley]

## Worked example

```quarry-example
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/expand-contract-sql
  title: Staged expand-and-contract column rename from name to full_name
  code: |-
    -- Release 1 (Expand): compatible with v1 and v2 simultaneously
    ALTER TABLE users ADD COLUMN full_name TEXT;
    CREATE INDEX CONCURRENTLY idx_users_full_name ON users (full_name);

    -- Release 2 (Dual-write first, then backfill after all v1 writers are retired)
    -- Deploy App v2 everywhere so all writes update both name and full_name;
    -- once no v1 writers remain, loop batched backfill across all ID ranges (first chunk shown):
    UPDATE users SET full_name = name
    WHERE id BETWEEN 1 AND 10000 AND full_name IS DISTINCT FROM name;

    -- Release 3 (Retire v1 rollback target + validate + switch reads):
    -- Retire App v1 as a rollback target first (it inserts rows without full_name);
    -- then validate full_name and deploy App v3 (reads full_name, still dual-writes both)
    ALTER TABLE users ADD CONSTRAINT users_full_name_nn CHECK (full_name IS NOT NULL) NOT VALID;
    ALTER TABLE users VALIDATE CONSTRAINT users_full_name_nn;

    -- Release 4 (Retire old-reader rollback targets + stop writing name):
    -- Retire App v2 as a rollback target first (it still reads name) so only v3+ remain;
    -- relax any NOT NULL constraint on name, then deploy App v4 (reads and writes full_name only)
    ALTER TABLE users ALTER COLUMN name DROP NOT NULL;

    -- Release 5 (Contract, once v4 is deployed everywhere and v3 is retired as a rollback target):
    ALTER TABLE users DROP COLUMN name;
  stdin: ""
  output: |-
    Illustrative psql command status output across the five staged releases: [src:humble-farley]
    -- Release 1 (Expand)
    ALTER TABLE
    CREATE INDEX
    -- Release 2 (First backfill batch after all v1 writers are retired)
    UPDATE 10000
    -- Release 3 (Validate constraint after retiring v1 rollback target)
    ALTER TABLE
    ALTER TABLE
    -- Release 4 (Relax NOT NULL on old column after retiring v2 rollback target)
    ALTER TABLE
    -- Release 5 (Contract after v4 is everywhere and v3 rollback target is retired)
    ALTER TABLE
  text: Each staged release runs standard PostgreSQL DDL or batched DML, emitting psql command status tags such as ALTER TABLE, CREATE INDEX, and UPDATE <rowcount>. Release 1 adds full_name and builds its index concurrently while allowing ordinary writes; Release 2 deploys dual-writing App v2 everywhere and retires all v1 writers before starting the throttled backfill (shown here for the first ID chunk 1 to 10000; production backfill jobs iterate with parameterized start and end ID bounds across all chunks); Release 3 retires App v1 as a rollback target before adding and validating the NOT NULL check constraint and switching reads in App v3; Release 4 retires rollback targets that still read name (App v2) before dropping any NOT NULL constraint on name and deploying App v4 to write full_name only; and Release 5 drops name only after v4 is deployed everywhere and no running version or rollback target reads or writes name. [src:humble-farley]
```

## Trace

```quarry-trace
caption: Compare single-step DDL against staged expand-and-contract migration patterns. [src:humble-farley]
columns:
- Migration operation
- Lock / compatibility risk
- Staged migration pattern
rows:
- cells:
  - RENAME COLUMN directly
  - Breaks running v1 queries at once
  - Add the new column, dual-write and backfill, switch reads, retire all use of the old column, then drop it
  text: Old pods keep querying the old column name during rolling updates, so all reads and writes to the old column must be retired before dropping it. [src:humble-farley]
- cells:
  - CREATE INDEX on big table
  - Blocks writes while scanning table
  - CREATE INDEX CONCURRENTLY
  text: Concurrent index builds allow live writes to proceed. [src:humble-farley]
- cells:
  - Run down-migration on rollback
  - May drop columns or lose newly written data, depending on the migration
  - Roll back app code; migrate forward
  text: Depending on the migration, a down-migration may drop newly added columns or lose newly written data; rolling back application code while migrating forward avoids destructive drops. [src:google-sre]
- cells:
  - Auto-migrate on pod startup
  - Concurrent replicas lock/collide
  - Single pre-deploy admin job
  text: Twelve-Factor runs migrations as a one-off admin task. [src:twelve-factor]
```

## The trap

Writing destructive rollback scripts (DROP TABLE or DROP COLUMN in down.sql) and triggering them automatically when an app deploy fails destroys any customer writes recorded after the migration ran. Keep schema changes additive during rollout so rolling back only reverts application code, and fix schema issues with a new forward migration. [src:humble-farley] [src:google-sre]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/qc-rename-outage
  q: Why does executing ALTER TABLE orders RENAME COLUMN total TO total_cents right before a rolling deploy cause immediate production errors?
  a: Existing running app instances still query the old column name total while the rolling update is in progress.
  why: During rolling or canary deployments, versions N and N+1 share the same database simultaneously.
  cite: humble-farley
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/qc-forward-only
  q: Why do production pipelines prefer forward-only additive migrations over running destructive down-migrations during an emergency rollback?
  a: Down-migrations that drop new columns or tables can permanently delete real user data written during the partial rollout.
  why: When migrations remain additive and backward-compatible, rolling back only the application binary avoids executing destructive DROP statements against new writes.
  cite: google-sre
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/qc-admin-job
  q: Why should database migrations run as a dedicated one-off pipeline job rather than inside each web container's boot command?
  a: Running migrations inside every web container causes concurrent replicas to race on schema locks and delays pod readiness.
  why: Twelve-Factor treats schema migrations as one-off administrative processes executed once per release.
  cite: twelve-factor
```
