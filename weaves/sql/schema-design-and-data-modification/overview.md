---
id: e43bc9b6-e23a-54a7-a5a4-18e29bdf65ad
slug: overview
title: Schema design and data modification
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/schema-design-and-data-modification
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - primary-keys-foreign-keys-and-constraints
  - normalization-and-erd-modeling
  - modifying-data-safely-with-insert-update-delete
---

# Schema design and data modification

## The story

Define tables with keys and integrity constraints, normalize flat spreadsheets into 1NF through 3NF schemas modeled with ERDs, and insert, update, upsert, and delete rows with preview checks and RETURNING.

## Vocabulary

```quarry-vocab
- id: sql/schema-design-and-data-modification/term/primary-key
  term: Primary key
  plain: A column or set of columns that identifies each row, so its value must be present and different in every row of the table.
- id: sql/schema-design-and-data-modification/term/foreign-key
  term: Foreign key
  plain: A column referencing a parent table's primary or unique key so no orphan child row can exist.
- id: sql/schema-design-and-data-modification/term/normalization
  term: Normalization
  plain: Structuring tables (1NF through 3NF) so each independent fact is stored in one table and referenced by key rather than repeated across rows.
- id: sql/schema-design-and-data-modification/term/junction-table
  term: Junction table
  plain: An associative table holding foreign keys to two parent tables to model a many-to-many relationship.
- id: sql/schema-design-and-data-modification/term/upsert
  term: Upsert
  plain: An INSERT ... ON CONFLICT statement that inserts a new row or updates the conflicting row atomically.
```
