---
id: "19cd2fb2-047e-5765-b9ea-b5207346e811"
slug: overview
title: Algorithm design paradigms
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/algorithm-design-paradigms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - greedy-algorithms-huffman-and-backtracking
  - dynamic-programming-memoization-and-tabulation
  - classic-dp-patterns-knapsack-and-sequences
---

# Algorithm design paradigms

## The story

Decide when a local greedy choice is provably optimal, explore constrained search spaces with backtracking, collapse exponential recursion into dynamic programming tables bounded by distinct subproblem states, and recognize NP-hard problems.

## Vocabulary

```quarry-vocab
- id: greedy-choice-property
  term: Greedy-choice property
  plain: A problem property guaranteeing that a locally optimal decision at the current step can always be extended to a globally optimal solution.
- id: backtracking
  term: Backtracking
  plain: A depth-first search over partial solutions that explores valid extensions, prunes invalid branches early, and undoes each choice upon return.
- id: memoization
  term: Memoization
  plain: Top-down dynamic programming that caches each recursive subproblem's result on first computation so a repeated call looks the result up instead of computing it again.
- id: optimal-substructure
  term: Optimal substructure
  plain: A property in which an optimal solution to a problem can be built directly from optimal solutions to its smaller subproblems.
```
