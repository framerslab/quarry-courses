---
id: "1c22f51b-aefd-5057-b061-c3520fe1d8d2"
slug: overview
title: Querying and filtering tables
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/querying-and-filtering-tables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - tables-select-and-where-filtering
  - null-logic-sorting-and-limiting-rows
  - logical-evaluation-order-and-expressions
  - string-date-casting-and-null-functions
---

# Querying and filtering tables

## The story

Read rows from relational tables with SELECT and WHERE, evaluate three-valued NULL logic, follow SQL's logical clause evaluation order, and transform values with string, date, casting, and NULL-handling functions.

## Vocabulary

```quarry-vocab
- id: sql/querying-and-filtering-tables/term/relation-table
  term: Table (relation)
  plain: A named set of rows that share one fixed list of typed columns.
- id: sql/querying-and-filtering-tables/term/predicate
  term: Predicate
  plain: A condition in WHERE that tests each row and yields TRUE, FALSE, or UNKNOWN.
- id: sql/querying-and-filtering-tables/term/null
  term: "NULL"
  plain: A marker showing that a column value is missing or unknown, distinct from zero or an empty string.
- id: sql/querying-and-filtering-tables/term/alias
  term: Alias
  plain: A temporary name given to a column or expression with AS for one query.
- id: sql/querying-and-filtering-tables/term/coalesce
  term: COALESCE
  plain: A scalar function that returns the first non-NULL expression in its argument list.
```
