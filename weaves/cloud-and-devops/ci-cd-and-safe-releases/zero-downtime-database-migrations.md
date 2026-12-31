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
  - id: twelve-factor
    publisher: "12factor.net"
    title: 'The Twelve-Factor App: XII. Admin processes'
    url: https://12factor.net/admin-processes
    accessed: "2026-12-24"
    license: All rights reserved
  - id: prisma-expand-contract
    publisher: Prisma
    title: 'Prisma''s Data Guide: Using the expand and contract pattern for schema changes'
    url: https://www.prisma.io/dataguide/types/relational/expand-and-contract-pattern
    accessed: "2026-12-24"
    license: All rights reserved
  - id: dora-database-changes
    publisher: DORA (Google Cloud)
    title: 'DORA Capabilities: Database change management'
    url: https://dora.dev/capabilities/database-change-management/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: gitlab-multi-version
    publisher: GitLab
    title: 'GitLab Docs: Backwards compatibility across updates'
    url: https://docs.gitlab.com/development/multi_version_compatibility/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: gitlab-avoiding-downtime
    publisher: GitLab
    title: 'GitLab Docs: Avoiding downtime in migrations'
    url: https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: gitlab-batched-migrations
    publisher: GitLab
    title: 'GitLab Docs: Batched background migrations'
    url: https://docs.gitlab.com/development/database/batched_background_migrations/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Throttling batched migrations
  - id: aws-rollback-safety
    publisher: Amazon Web Services
    title: 'The Amazon Builders'' Library: Ensuring rollback safety during deployments'
    url: https://builder.aws.com/content/3F04j2yRAAMBuPSPs50xwXZqg01/ensuring-rollback-safety-during-deployments
    accessed: "2026-12-24"
    license: All rights reserved
  - id: flyway-undo-migrations
    publisher: Redgate
    title: 'Redgate Flyway documentation: Undo migrations'
    url: https://documentation.red-gate.com/flyway/flyway-concepts/migrations/undo-migrations
    accessed: "2026-12-24"
    license: All rights reserved
  - id: flyway-roll-back-strategy
    publisher: Redgate
    title: 'Redgate Flyway documentation: Implementing a roll back strategy'
    url: https://documentation.red-gate.com/fd/implementing-a-roll-back-strategy-138347142.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ef-core-applying-migrations
    publisher: Microsoft
    title: 'EF Core documentation: Applying Migrations'
    url: https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgresql-alter-table
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: ALTER TABLE'
    url: https://www.postgresql.org/docs/current/sql-altertable.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: postgresql-create-index
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: CREATE INDEX'
    url: https://www.postgresql.org/docs/current/sql-createindex.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: postgresql-explicit-locking
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Explicit Locking'
    url: https://www.postgresql.org/docs/current/explicit-locking.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: twelve-factor-disposability
    publisher: "12factor.net"
    title: 'The Twelve-Factor App: IX. Disposability'
    url: https://12factor.net/disposability
    accessed: "2026-12-24"
    license: All rights reserved
  - id: kubernetes-probes
    publisher: Kubernetes
    title: 'Kubernetes Documentation: Liveness, Readiness, and Startup Probes'
    url: https://kubernetes.io/docs/concepts/workloads/pods/probes/
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Staged database schema migrations

## In plain words

Database schema changes cannot swap instantaneously alongside application binaries; delivery pipelines store versioned SQL migrations in source control, as a general rule undo a schema change on a live production database by rolling forward with a new migration, and split breaking changes into expand-and-contract steps so old and new application versions can query the same database while coexisting. [src:dora-database-changes] [src:gitlab-multi-version] [src:flyway-roll-back-strategy]

Stateless app containers can be swapped in seconds, whereas a shared backing database must stay compatible with both old and new code during rollout. [src:twelve-factor-disposability] [src:flyway-undo-migrations] During a rolling or canary deploy, both versions N and N+1 serve live traffic at once and query the same database schema. [src:gitlab-multi-version] Running migrations inside each web container's startup command can make concurrent replicas attempt the same migration at once, unless the migration tool takes a database-wide lock first, and delays pod readiness, so pipelines execute migrations as a one-off pre-deploy admin job. [src:ef-core-applying-migrations] [src:kubernetes-probes] [src:twelve-factor] If a deploy immediately renames or drops a column, running version N instances fail when querying the old column and rolling back version N+1 breaks against the altered schema. [src:gitlab-avoiding-downtime] [src:flyway-undo-migrations]

The expand-and-contract pattern separates a column rename or schema change into staged releases: first expand by adding the new nullable column and building indexes concurrently; [src:prisma-expand-contract] [src:postgresql-create-index] second deploy app code that dual-writes both old and new columns and, once no running version or rollback target writes only the old column, backfill all historical rows in throttled batches; [src:prisma-expand-contract] [src:aws-rollback-safety] [src:gitlab-batched-migrations] third enforce new-column constraints and switch reads to the new column; [src:gitlab-multi-version] [src:aws-rollback-safety] [src:prisma-expand-contract] fourth retire all readers and rollback targets of the old column, drop its NOT NULL constraint if it has one, and then stop writing to it; [src:prisma-expand-contract] [src:aws-rollback-safety] and finally contract by dropping the obsolete column once no running version or rollback target uses it. [src:prisma-expand-contract] [src:gitlab-avoiding-downtime] [src:aws-rollback-safety]

## Picture

```quarry-visual
caption: Four expand-and-contract migration stages separating schema expansion, dual-write backfill, cutover, and cleanup. [src:prisma-expand-contract]
alt: 'Sequential stage tiles illustrating expand-and-contract migration: Expand adds the new column, Dual-write keeps both columns in sync while backfilling the new column from the old column, Switch moves reads to the new column and retires old-column writes, and Contract drops the unused old column.'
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
  alt: 'Sequential stage tiles illustrating expand-and-contract migration: Expand adds the new column, Dual-write keeps both columns in sync while backfilling the new column from the old column, Switch moves reads to the new column and retires old-column writes, and Contract drops the unused old column.'
```

![Sequential stage tiles illustrating expand-and-contract migration: Expand adds the new column, Dual-write keeps both columns in sync while backfilling the new column from the old column, Switch moves reads to the new column and retires old-column writes, and Contract drops the unused old column.](./assets/diagrams/zero-downtime-database-migrations-picture-1.svg)

## Why it works

An untested ALTER TABLE statement that rewrites a large table takes an exclusive lock that blocks every query on that table, such as the reads and writes of a checkout, until the rewrite ends, [src:postgresql-alter-table] [src:postgresql-explicit-locking] and running a destructive down-migration during an emergency rollback can permanently erase new customer orders written during the canary window. [src:flyway-roll-back-strategy] [src:ef-core-applying-migrations]

## The rule

Commit numbered migrations in Git, as a general rule undo a schema change on a live production database with a new forward migration, [src:dora-database-changes] [src:flyway-roll-back-strategy] run compatible prerequisite migrations as one-off admin tasks before rollout, [src:twelve-factor] [src:dora-database-changes] keep schema changes compatible across coexisting versions via expand-and-contract, [src:gitlab-multi-version] and contract only after all running versions and allowed rollback versions have stopped reading and writing the old column. [src:prisma-expand-contract] [src:aws-rollback-safety]

## How to do it

1. Store numbered SQL migration scripts (such as 0042_add_full_name.sql) in version control tracked by a migration history table. [src:dora-database-changes]
2. Run compatible prerequisite migrations as an explicit one-off pre-deploy admin job (Twelve-Factor admin process), and stop the release when that job fails. [src:twelve-factor]
3. For renames or type changes, run Expand first (ADD COLUMN nullable, then CREATE INDEX CONCURRENTLY, which must run outside a transaction block) [src:prisma-expand-contract] [src:postgresql-create-index] so that running code keeps the old column name it expects and no in-place type change rewrites the whole table under an exclusive lock. [src:gitlab-avoiding-downtime] [src:postgresql-alter-table]
4. Deploy app code that dual-writes old and new columns, retire every version that writes only the old column, as a running instance and as a rollback target, before starting the throttled backfill, [src:prisma-expand-contract] [src:aws-rollback-safety] [src:gitlab-batched-migrations] enforce new-column constraints and switch reads once the backfill is complete, [src:gitlab-multi-version] [src:aws-rollback-safety] [src:prisma-expand-contract] retire all readers and rollback targets of the old column, drop its NOT NULL constraint if it has one, and then stop writing to it, [src:prisma-expand-contract] [src:aws-rollback-safety] and run Contract (DROP COLUMN) in a separate final release. [src:prisma-expand-contract] [src:gitlab-avoiding-downtime]

## Worked example

```quarry-example
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/expand-contract-sql
  title: Staged expand-and-contract column rename from name to full_name
  code: |-
    -- users.name is TEXT NOT NULL at the start
    -- Release 1 (Expand): compatible with v1 and v2 simultaneously
    ALTER TABLE users ADD COLUMN full_name TEXT;
    -- Run the index build outside a transaction block, or it fails
    CREATE INDEX CONCURRENTLY idx_users_full_name ON users (full_name);

    -- Release 2 (Dual-write first, then backfill after v1 is retired)
    -- Deploy App v2 everywhere so all writes update both name and full_name;
    -- retire App v1 as a rollback target too (it writes name only and would leave full_name stale);
    -- then loop batched backfill across all ID ranges (first chunk shown):
    UPDATE users SET full_name = name
    WHERE id BETWEEN 1 AND 10000 AND full_name IS DISTINCT FROM name;

    -- Release 3 (Validate + switch reads, once the backfill is complete):
    -- Validate full_name, then deploy App v3 (reads full_name, still dual-writes both)
    ALTER TABLE users ADD CONSTRAINT users_full_name_nn CHECK (full_name IS NOT NULL) NOT VALID;
    -- Commit here: in one transaction the first lock would block the table during the scan
    ALTER TABLE users VALIDATE CONSTRAINT users_full_name_nn;

    -- Release 4 (Retire old-reader rollback targets + stop writing name):
    -- Retire App v2 as a rollback target first (it still reads name) so only v3+ remain;
    -- relax any NOT NULL constraint on name, then deploy App v4 (reads and writes full_name only)
    ALTER TABLE users ALTER COLUMN name DROP NOT NULL;

    -- Release 5 (Contract, once v4 is deployed everywhere and v3 is retired as a rollback target):
    ALTER TABLE users DROP COLUMN name;
  stdin: ""
  output: |-
    Illustrative psql command status output across the five staged releases:
    -- Release 1 (Expand)
    ALTER TABLE
    CREATE INDEX
    -- Release 2 (First backfill batch, if all 10,000 ids exist and no row is in sync already)
    UPDATE 10000
    -- Release 3 (Validate constraint after the backfill)
    ALTER TABLE
    ALTER TABLE
    -- Release 4 (Relax NOT NULL on old column after retiring v2 rollback target)
    ALTER TABLE
    -- Release 5 (Contract after v4 is everywhere and v3 rollback target is retired)
    ALTER TABLE
  text: Each staged release runs standard PostgreSQL DDL or batched DML, emitting psql command status tags such as ALTER TABLE, CREATE INDEX, and UPDATE <rowcount>. Release 1 adds full_name and builds its index concurrently while allowing ordinary writes; Release 2 deploys dual-writing App v2 everywhere and retires App v1, both its running instances and its use as a rollback target, before starting the throttled backfill (shown here for the first ID chunk 1 to 10000; production backfill jobs iterate with parameterized start and end ID bounds across all chunks); Release 3 adds the NOT NULL check constraint, commits, validates it while ordinary reads and writes go on, [src:postgresql-alter-table] and switches reads in App v3; Release 4 retires rollback targets that still read name (App v2) before dropping any NOT NULL constraint on name and deploying App v4 to write full_name only; and Release 5 drops name only after v4 is deployed everywhere and no running version or rollback target reads or writes name.
```

## Trace

```quarry-trace
caption: Compare single-step DDL against staged expand-and-contract migration patterns.
columns:
- Migration operation
- Lock / compatibility risk
- Staged migration pattern
rows:
- cells:
  - RENAME COLUMN directly
  - v1 queries that name the old column fail after the rename
  - Add the new column, dual-write and backfill, switch reads, retire all use of the old column, then drop it
  text: A rename and a rollout do not take effect in the same instant, so for a while one of the two versions meets a column name it does not know. [src:gitlab-avoiding-downtime] [src:prisma-expand-contract]
- cells:
  - CREATE INDEX on big table
  - Blocks writes while scanning table [src:postgresql-create-index]
  - CREATE INDEX CONCURRENTLY
  text: The concurrent build lets writes go on, but it usually takes longer, and a failed build can leave an invalid index to drop. [src:postgresql-create-index]
- cells:
  - Run down-migration on rollback
  - May drop columns or lose newly written data, depending on the migration
  - Roll back app code; migrate forward
  text: A backward-compatible additive migration, such as a new nullable column, leaves the old application version working, so an emergency rollback has no schema step to undo. [src:flyway-undo-migrations] [src:flyway-roll-back-strategy]
- cells:
  - Auto-migrate on pod startup
  - Concurrent replicas can lock or collide
  - Single pre-deploy admin job
  text: A migration tool that takes a database-wide lock avoids the collision, but the pods that start together then wait for one another. [src:ef-core-applying-migrations]
```

## The trap

Writing destructive rollback scripts (DROP TABLE or DROP COLUMN in down.sql) and triggering them automatically when an app deploy fails destroys the customer data that the dropped table or column held. [src:flyway-roll-back-strategy] [src:ef-core-applying-migrations] Keep schema changes additive and compatible with the old version during rollout so rolling back only reverts application code, and fix schema issues with a new forward migration. [src:dora-database-changes] [src:flyway-undo-migrations] [src:flyway-roll-back-strategy]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/qc-rename-outage
  q: Why does executing ALTER TABLE orders RENAME COLUMN total TO total_cents right before a rolling deploy cause immediate production errors?
  a: Existing running app instances still query the old column name total while the rolling update is in progress.
  why: The rename takes effect for every connection at once, while the instances are replaced one batch at a time.
  cite: gitlab-avoiding-downtime
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/qc-forward-only
  q: Why do production pipelines prefer forward-only additive migrations over running destructive down-migrations during an emergency rollback?
  a: Down-migrations that drop new columns or tables can permanently delete real user data written during the partial rollout.
  why: When the old version can run against the changed schema, the application can go back while the schema stays as it is.
  cite: flyway-roll-back-strategy
- id: cloud-and-devops/ci-cd-and-safe-releases/zero-downtime-database-migrations/qc-admin-job
  q: Why should database migrations run as a dedicated one-off pipeline job rather than inside each web container's boot command?
  a: Running migrations inside every web container can make concurrent replicas attempt the same migration at once, unless the migration tool takes a database-wide lock first, and delays pod readiness.
  why: Twelve-Factor treats a database migration as a one-off admin process, run against a release with the same code and configuration as the app.
  cite: twelve-factor
```
