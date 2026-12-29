---
id: "3e18d05f-3889-52b6-b804-082b1de9f639"
slug: primary-keys-foreign-keys-and-constraints
title: Keys, constraints, and DDL
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/schema-design-and-data-modification/primary-keys-foreign-keys-and-constraints
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-constraints
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 5.5 Constraints'
    url: https://www.postgresql.org/docs/current/ddl-constraints.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-createtable
    publisher: SQLite Consortium
    title: 'SQLite Query Language: CREATE TABLE'
    url: https://www.sqlite.org/lang_createtable.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: sqlite-fk
    publisher: SQLite Consortium
    title: 'SQLite Documentation: Foreign Key Support'
    url: https://www.sqlite.org/foreignkeys.html
    accessed: "2026-12-09"
    license: Public Domain
---

# Keys, constraints, and DDL

## In plain words

Data Definition Language (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`) declares a table's columns, data types, defaults, and constraints. A `PRIMARY KEY` identifies every row uniquely, a `FOREIGN KEY` requires every child reference to match a parent key, `NOT NULL`, `UNIQUE`, and `CHECK` restrict stored values, and `DEFAULT` supplies a value when an `INSERT` omits that column. [src:pg-constraints] [src:sqlite-createtable]

## Picture

```quarry-visual
caption: One-to-many relationships link MEMBER and BOOK (each with primary key id) to LOAN (with primary key id and foreign keys mem_id and book_id). [src:pg-constraints]
alt: An entity-relationship diagram showing one-to-many relationships from MEMBER (id PK, email) and BOOK (id PK, title) to LOAN (id PK, mem_id FK, book_id FK).
drawing:
  kind: mermaid
  params:
    source: |-
      erDiagram
        MEMBER ||..o{ LOAN : borrows
        BOOK ||..o{ LOAN : lent_as
        MEMBER {
          int id PK
          text email
        }
        LOAN {
          int id PK
          int mem_id FK
          int book_id FK
        }
        BOOK {
          int id PK
          text title
        }
    title: Keys enforcing table links
  alt: 'ER diagram: MEMBER (id PK, email) borrows LOAN (id PK, mem_id FK, book_id FK), and BOOK (id PK, title) is lent_as LOAN.'
```

![ER diagram: MEMBER (id PK, email) borrows LOAN (id PK, mem_id FK, book_id FK), and BOOK (id PK, title) is lent_as LOAN.](./assets/diagrams/primary-keys-foreign-keys-and-constraints-picture-1.svg)

## Why it works

When multiple scripts, import jobs, or manual queries write to the same database, schema constraints (`NOT NULL`, `UNIQUE`, `CHECK`, and `FOREIGN KEY`) cause the database engine itself to reject writes that violate those declared rules. In PostgreSQL and SQLite, a `UNIQUE` column without `NOT NULL` treats `NULL` values as distinct, so multiple rows may store `NULL` in that column unless `NOT NULL` is also declared. [src:pg-constraints]

Foreign keys also specify what happens when a referenced parent row is deleted: `ON DELETE RESTRICT` (the default) blocks deleting a parent that has child rows, `ON DELETE CASCADE` deletes dependent child rows automatically, and `ON DELETE SET NULL` clears the child foreign key. In SQLite, run `PRAGMA foreign_keys = ON;` on each connection so foreign keys are actively checked. [src:sqlite-fk]

## The rule

Give every table a `PRIMARY KEY`, enforce column restrictions with `NOT NULL`, `UNIQUE`, and `CHECK`, use `DEFAULT` to supply a fallback value when an `INSERT` omits a column, and link parent-child tables with `FOREIGN KEY ... REFERENCES parent(id)` plus an explicit `ON DELETE` policy. [src:pg-constraints] [src:sqlite-fk]

## How to do it

1. Choose a stable `PRIMARY KEY` (`INTEGER PRIMARY KEY` or a natural unique code) for every table.
2. Add `NOT NULL` to every column that must always hold a value, `DEFAULT` for standard fallback values, and `CHECK (...)` for domain rules such as `price >= 0`.
3. Declare `REFERENCES parent(id)` with `ON DELETE RESTRICT`, `ON DELETE CASCADE`, or `ON DELETE SET NULL` according to whether child records should block deletion, disappear, or stay detached.
4. Use `ALTER TABLE tbl ADD COLUMN ...` to append a new column to an existing table definition.

## Worked example

```quarry-example
- id: sql/schema-design-and-data-modification/primary-keys-foreign-keys-and-constraints/ddl-constraints-and-cascade
  title: Enforce UNIQUE, DEFAULT, CHECK, and ON DELETE CASCADE
  code: |-
    PRAGMA foreign_keys = ON;
    CREATE TABLE members (
      id INTEGER PRIMARY KEY,
      email TEXT NOT NULL UNIQUE,
      tier TEXT NOT NULL DEFAULT 'standard'
        CHECK (tier IN ('standard', 'plus'))
    );
    CREATE TABLE loans (
      id INTEGER PRIMARY KEY,
      member_id INTEGER NOT NULL
        REFERENCES members(id) ON DELETE CASCADE,
      book_title TEXT NOT NULL
    );
    INSERT INTO members (id, email) VALUES (1, 'ana@example.org');
    INSERT INTO members (id, email, tier) VALUES (2, 'ben@example.org', 'plus');
    INSERT INTO loans VALUES (10, 1, 'River Maps'), (11, 2, 'Night Sky');

    DELETE FROM members WHERE id = 1;

    SELECT l.id, l.member_id, l.book_title, m.tier
    FROM loans AS l
    INNER JOIN members AS m ON m.id = l.member_id;
  stdin: ""
  output: |
    id | member_id | book_title | tier
    ---+-----------+------------+-----
    11 | 2         | Night Sky  | plus
  text: Member 1 receives the `'standard'` default tier. When member 1 is deleted, `ON DELETE CASCADE` automatically deletes loan 10, leaving only Ben's loan 11. [src:sqlite-fk]
- id: sql/schema-design-and-data-modification/primary-keys-foreign-keys-and-constraints/alter-table-add-column
  title: Add a constrained column to an existing table with ALTER TABLE
  code: |-
    CREATE TABLE books (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL
    );
    INSERT INTO books VALUES (1, 'River Maps'), (2, 'Night Sky');

    ALTER TABLE books
    ADD COLUMN copies INTEGER NOT NULL DEFAULT 1 CHECK (copies >= 0);

    SELECT id, title, copies
    FROM books
    ORDER BY id;
  stdin: ""
  output: "id | title      | copies\n---+------------+-------\n1  | River Maps | 1     \n2  | Night Sky  | 1     \n"
  text: '`ALTER TABLE ... ADD COLUMN` backfills existing rows with the `DEFAULT 1` value and enforces `copies >= 0` on all subsequent writes. [src:sqlite-createtable]'
```

## Trace

```quarry-trace
caption: How constraints inspect each write on members and loans [src:pg-constraints]
columns:
- Write attempt
- Constraint tested
- Outcome
rows:
- cells:
  - INSERT INTO members (id, email) VALUES (1, 'ana@example.org')
  - DEFAULT 'standard', CHECK tier
  - Accepted with tier = 'standard'
  text: Omitting tier lets its declared default supply 'standard' before CHECK validates it.
- cells:
  - INSERT INTO members (id, email, tier) VALUES (3, 'ana@example.org', 'plus')
  - UNIQUE (email)
  - Rejected (duplicate email)
  text: UNIQUE blocks a second row with the same email.
- cells:
  - INSERT INTO loans (id, member_id, book_title) VALUES (12, 99, 'Maps')
  - FOREIGN KEY member_id -> members(id)
  - Rejected (member 99 absent)
  text: Foreign key rejects orphan loan rows.
- cells:
  - DELETE FROM members WHERE id = 1
  - ON DELETE CASCADE
  - Deletes member 1 and loan 10
  text: Child rows referencing member 1 cascade automatically.
```

## The trap

In SQLite, foreign key checks default to OFF for backwards compatibility unless you execute `PRAGMA foreign_keys = ON;` on the connection. Also use `ON DELETE CASCADE` with care on financial or audit tables, where deleting a customer could erase required invoice history; prefer `ON DELETE RESTRICT` when history must remain intact. [src:sqlite-fk] [src:pg-constraints]

## Quick checks

```quarry-quick
- id: sql/schema-design-and-data-modification/primary-keys-foreign-keys-and-constraints/qc-unique-null
  q: In PostgreSQL and SQLite, does a `UNIQUE` column without `NOT NULL` allow two rows to both hold `NULL`?
  a: Yes, by default. In PostgreSQL and SQLite, a default `UNIQUE` constraint treats `NULL` values as distinct, so multiple rows can store `NULL`.
  why: By default in PostgreSQL and SQLite, a UNIQUE column without NOT NULL treats NULL values as distinct rather than equal, so multiple rows can store NULL in that column.
  cite: pg-constraints
- id: sql/schema-design-and-data-modification/primary-keys-foreign-keys-and-constraints/qc-on-delete-cascade
  q: What happens when you delete a parent row referenced by a child `FOREIGN KEY` declared with `ON DELETE CASCADE`?
  a: All child rows referencing that parent key are deleted automatically in the same operation.
  why: ON DELETE CASCADE propagates parent deletions to dependent child rows to keep referential integrity intact.
  cite: sqlite-fk
```
