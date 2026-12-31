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
  - id: mysql-glossary
    publisher: Oracle (MySQL)
    title: 'MySQL 8.4 Reference Manual: MySQL Glossary'
    url: https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_ddl
    accessed: "2026-12-25"
    license: All rights reserved
    section: DDL
  - id: pg-alter-table
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 5.8 Modifying Tables'
    url: https://www.postgresql.org/docs/current/ddl-alter.html#DDL-ALTER-ADDING-A-COLUMN
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: "5.8.1 Adding a Column"
  - id: aalto-er-diagrams
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Entity-Relationship Diagrams'
    url: https://opencs.aalto.fi/en/courses/databases/part-5/7-entity-relationship-diagrams
    accessed: "2026-12-25"
    license: All rights reserved
  - id: aalto-constraints
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Constraints and Integrity Rules'
    url: https://opencs.aalto.fi/en/courses/databases/part-6/4-constraints-and-integrity-rules
    accessed: "2026-12-25"
    license: All rights reserved
  - id: sqlite-types
    publisher: SQLite Consortium
    title: 'SQLite Documentation: Datatypes In SQLite'
    url: https://www.sqlite.org/datatype3.html#sort_order
    accessed: "2026-12-28"
    license: Public Domain
    section: "4.1 Sort Order"
  - id: sqlite-strict
    publisher: SQLite Consortium
    title: 'SQLite Documentation: STRICT Tables'
    url: https://www.sqlite.org/stricttables.html
    accessed: "2026-12-28"
    license: Public Domain
---

# Keys, constraints, and DDL

## In plain words

Data Definition Language (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`) declares a table's columns, data types, defaults, and constraints. [src:mysql-glossary] [src:sqlite-createtable] A `PRIMARY KEY` identifies every row uniquely, a `FOREIGN KEY` requires every child reference to match a parent key, `NOT NULL`, `UNIQUE`, and `CHECK` restrict stored values, and `DEFAULT` supplies a value when an `INSERT` omits that column. [src:pg-constraints] [src:sqlite-createtable]

## Picture

```quarry-visual
caption: One-to-many relationships link MEMBER and BOOK (each with primary key id) to LOAN (with primary key id and foreign keys mem_id and book_id). [src:pg-constraints] [src:aalto-er-diagrams]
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

When multiple scripts, import jobs, or manual queries write to the same database, schema constraints (`NOT NULL`, `UNIQUE`, `CHECK`, and `FOREIGN KEY`) cause the database engine itself to reject writes that violate those declared rules. In PostgreSQL and SQLite, a `UNIQUE` column without `NOT NULL` treats `NULL` values as distinct, so multiple rows may store `NULL` in that column unless `NOT NULL` is also declared. [src:pg-constraints] [src:sqlite-createtable]

Foreign keys also specify what happens when a referenced parent row is deleted: `ON DELETE RESTRICT` blocks deleting a parent that has child rows, `ON DELETE CASCADE` deletes dependent child rows automatically, and `ON DELETE SET NULL` clears the child foreign key, so that column must allow `NULL`. With no `ON DELETE` clause the action is `NO ACTION`, which usually ends in an error too. [src:pg-constraints] In SQLite, run `PRAGMA foreign_keys = ON;` on each connection, before any transaction begins, so foreign keys are actively checked. [src:sqlite-fk]

## The rule

Give every table a `PRIMARY KEY`, enforce column restrictions with `NOT NULL`, `UNIQUE`, and `CHECK`, use `DEFAULT` to supply a fallback value when an `INSERT` omits a column, and link parent-child tables with `FOREIGN KEY ... REFERENCES parent(id)` plus an explicit `ON DELETE` policy. [src:pg-constraints] [src:sqlite-createtable]

## How to do it

1. Choose a stable `PRIMARY KEY` (`INTEGER PRIMARY KEY` or a natural unique code) for every table. In SQLite, add `NOT NULL` to a key of any other type, which accepts `NULL` without it. [src:sqlite-createtable]
2. Add `NOT NULL` to every column that must always hold a value, `DEFAULT` for standard fallback values, and `CHECK (...)` for domain rules such as `price >= 0`.
3. Declare `REFERENCES parent(id)` with `ON DELETE RESTRICT`, `ON DELETE CASCADE`, or `ON DELETE SET NULL` according to whether child records should block deletion, disappear, or stay detached with a `NULL` in the child column.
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
    INSERT INTO loans (id, member_id, book_title) VALUES
      (10, 1, 'River Maps'),
      (11, 2, 'Night Sky');

    SELECT id, email, tier
    FROM members
    WHERE id = 1;

    DELETE FROM members WHERE id = 1;

    SELECT id, member_id, book_title
    FROM loans;
  stdin: ""
  output: "id | email           | tier    \n---+-----------------+---------\n1  | ana@example.org | standard\n\nid | member_id | book_title\n---+-----------+-----------\n11 | 2         | Night Sky \n"
  text: The preview shows that member 1 received the default tier, `'standard'`. [src:sqlite-createtable] When member 1 is deleted, `ON DELETE CASCADE` automatically deletes loan 10, so the `loans` table holds only Ben's loan 11. [src:sqlite-fk]
- id: sql/schema-design-and-data-modification/primary-keys-foreign-keys-and-constraints/alter-table-add-column
  title: Add a constrained column to an existing table with ALTER TABLE
  code: |-
    CREATE TABLE books (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL
    );
    INSERT INTO books (id, title) VALUES (1, 'River Maps'), (2, 'Night Sky');

    ALTER TABLE books
    ADD COLUMN copies INTEGER NOT NULL DEFAULT 1 CHECK (copies >= 0);

    SELECT id, title, copies
    FROM books
    ORDER BY id;
  stdin: ""
  output: "id | title      | copies\n---+------------+-------\n1  | River Maps | 1     \n2  | Night Sky  | 1     \n"
  text: '`ALTER TABLE ... ADD COLUMN` gives existing rows the `DEFAULT 1` value and enforces `copies >= 0` on all subsequent writes. [src:pg-alter-table] [src:sqlite-createtable] An ordinary SQLite table also accepts text in an `INTEGER` column, and text passes this check because SQLite ranks it above every number. [src:sqlite-types] Create the table as `STRICT` to have the type enforced too. [src:sqlite-strict]'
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
  - INSERT INTO loans (id, member_id, book_title) VALUES (10, 1, 'River Maps')
  - FOREIGN KEY member_id -> members(id)
  - Accepted (member 1 exists)
  text: The parent row is there, so the loan is stored.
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

In SQLite, foreign key checks default to OFF for backwards compatibility unless you execute `PRAGMA foreign_keys = ON;` on the connection, outside a transaction. [src:sqlite-fk] Also use `ON DELETE CASCADE` with care on financial or audit tables, where deleting a customer could erase required invoice history; prefer `ON DELETE RESTRICT` when history must remain intact. [src:aalto-constraints]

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
