---
id: "0366c849-5a6e-5bb4-a2fb-14c480493d3d"
slug: overview
title: Transactions, indexing, and query safety
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/transactions-indexing-and-query-safety
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - transactions-and-acid-guarantees
  - b-tree-indexes-and-reading-explain-plans
  - sql-injection-and-parameterized-queries
---

# Transactions, indexing, and query safety

## The story

Group multi-step writes in ACID transactions with isolation levels, inspect B-tree index lookups through EXPLAIN query plans, and bind user inputs separately from SQL syntax using parameterized queries.

## Vocabulary

```quarry-vocab
- id: sql/transactions-indexing-and-query-safety/term/transaction
  term: Transaction
  plain: A sequence of SQL statements executed as one atomic unit that either commits whole or rolls back whole.
- id: sql/transactions-indexing-and-query-safety/term/acid
  term: ACID
  plain: 'The four transaction properties: Atomicity, Consistency, Isolation, and Durability.'
- id: sql/transactions-indexing-and-query-safety/term/b-tree-index
  term: B-tree index
  plain: A balanced tree structure keeping indexed column keys sorted so the engine locates matching rows in logarithmic steps.
- id: sql/transactions-indexing-and-query-safety/term/sargable
  term: Sargable predicate
  plain: A WHERE condition written on a bare column so the query planner can search an index directly.
- id: sql/transactions-indexing-and-query-safety/term/parameterized-query
  term: Parameterized query
  plain: A prepared SQL statement whose placeholders bind user values separately from the parsed SQL grammar.
```
