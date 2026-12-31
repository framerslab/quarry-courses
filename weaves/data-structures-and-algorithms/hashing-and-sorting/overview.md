---
id: "0945a9e1-0798-5d2b-acb8-447010f553df"
slug: overview
title: Hashing and sorting
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/hashing-and-sorting
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - hash-tables-collisions-and-load-factor
  - binary-search-and-invariants
  - merge-sort-quicksort-and-sorting-bounds
  - counting-radix-sort-and-quickselect
---

# Hashing and sorting

## The story

Map keys to buckets in O(1) expected time, keep binary search invariants tight, compare O(n log n) comparison sorts against their decision-tree lower bound, sort integers by their digits with radix sort, and find one rank with Quickselect.

## Vocabulary

```quarry-vocab
- id: load-factor
  term: Load factor
  plain: The ratio alpha = n / m of stored entries n to bucket slots m in a hash table, which controls average probe and chain lengths.
- id: loop-invariant
  term: Loop invariant
  plain: A condition that holds before a loop begins and after every iteration, so what it says when the loop ends can prove the result right.
- id: stable-sort
  term: Stable sort
  plain: A sorting algorithm that preserves the original relative order of elements whose sort keys are equal.
- id: order-statistic
  term: Order statistic
  plain: The k-th smallest element in a collection, such as the minimum, the maximum, or the middle element, which Quickselect with a random pivot finds in O(n) expected time.
```
