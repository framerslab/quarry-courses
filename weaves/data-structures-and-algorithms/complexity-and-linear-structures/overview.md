---
id: a7b0d9bd-995d-554a-99f3-f8e005e85fae
slug: overview
title: Complexity and linear structures
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/complexity-and-linear-structures
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - big-o-time-and-space-complexity
  - recursion-and-amortized-analysis
  - dynamic-arrays-linked-lists-and-two-pointers
  - stacks-queues-prefix-sums-and-sliding-windows
---

# Complexity and linear structures

## The story

Measure how running time and memory scale with input size, analyze recursive work and amortized resizing, and build the core linear containers and pointer patterns in Python.

## Vocabulary

```quarry-vocab
- id: big-o-notation
  term: Big-O notation
  plain: An asymptotic upper bound on how an algorithm's time or memory grows as input size n increases, ignoring constant factors and lower-order terms.
- id: amortized-cost
  term: Amortized cost
  plain: The average cost per operation over a worst-case sequence of operations, even when occasional individual operations are expensive.
- id: linked-list
  term: Linked list
  plain: A linear sequence of nodes where each node stores a value and a reference to the next node rather than occupying contiguous memory slots.
- id: sliding-window
  term: Sliding window
  plain: A contiguous range bounded by two indices that moves across a sequence, updating a running aggregate in O(1) per shift instead of recomputing from scratch.
```
