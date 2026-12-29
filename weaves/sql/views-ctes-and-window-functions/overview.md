---
id: "81903948-532b-5291-a8a8-c9559818a11e"
slug: overview
title: Views, CTEs, and window functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/views-ctes-and-window-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - creating-and-querying-views
  - subqueries-and-common-table-expressions
  - window-functions-partition-and-ranking
  - lag-lead-and-running-totals
---

# Views, CTEs, and window functions

## The story

Package reusable queries as live views, structure multi-step logic and recursive hierarchies with WITH CTEs, and compute rankings, deltas, and running totals across partitions without collapsing rows.

## Vocabulary

```quarry-vocab
- id: sql/views-ctes-and-window-functions/term/view
  term: View
  plain: A named virtual table stored as a SELECT definition that re-evaluates its base tables on every query.
- id: sql/views-ctes-and-window-functions/term/cte
  term: Common Table Expression (CTE)
  plain: A temporary named result set introduced by WITH that exists for the duration of one SQL statement.
- id: sql/views-ctes-and-window-functions/term/window-function
  term: Window function
  plain: A function with an OVER clause that computes across related rows while keeping every detail row in the output.
- id: sql/views-ctes-and-window-functions/term/partition
  term: Window partition
  plain: A subset of rows grouped by PARTITION BY inside OVER so ranking or running calculations reset per group.
- id: sql/views-ctes-and-window-functions/term/frame-clause
  term: Frame clause
  plain: A ROWS or RANGE boundary inside OVER that controls which neighboring rows enter a window aggregate.
```
