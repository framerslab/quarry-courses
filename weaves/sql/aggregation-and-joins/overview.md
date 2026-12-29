---
id: ad4ff8d6-de9e-5516-b223-166bca4969b5
slug: overview
title: Aggregation and joins
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/aggregation-and-joins
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - aggregates-group-by-and-having
  - case-expressions-and-conditional-aggregation
  - inner-and-left-joins-without-row-duplication
  - self-joins-anti-joins-and-set-operations
---

# Aggregation and joins

## The story

Summarize grouped rows with aggregate functions, GROUP BY, HAVING, and conditional CASE expressions, then combine tables with INNER, OUTER, self-joins, anti-joins, and set operations.

## Vocabulary

```quarry-vocab
- id: sql/aggregation-and-joins/term/aggregate-function
  term: Aggregate function
  plain: A function such as COUNT, SUM, AVG, MIN, or MAX that collapses a set of rows into one value.
- id: sql/aggregation-and-joins/term/having
  term: HAVING
  plain: A clause that filters grouped summary rows after GROUP BY and aggregate functions run.
- id: sql/aggregation-and-joins/term/cardinality
  term: Join cardinality
  plain: How many rows in one table can match a single row in another table (1:1, 1:N, or M:N).
- id: sql/aggregation-and-joins/term/anti-join
  term: Anti-join
  plain: A pattern that returns rows from one table that have no matching row in another table.
- id: sql/aggregation-and-joins/term/set-operation
  term: Set operation
  plain: An operator (UNION, UNION ALL, INTERSECT, EXCEPT) that combines the row sets of two compatible SELECT queries.
```
