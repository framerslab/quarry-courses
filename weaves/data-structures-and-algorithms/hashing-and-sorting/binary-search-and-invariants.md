---
id: "2d2151a7-3dca-5a74-bd16-199ce6941271"
slug: binary-search-and-invariants
title: Binary search and loop invariants
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/hashing-and-sorting/binary-search-and-invariants
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cornell-binary-search
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 5. Analyzing Complexity'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec05/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Binary Search
  - id: usaco-binary-search
    publisher: USACO Guide
    title: Binary Search
    url: https://usaco.guide/silver/binary-search
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: wpi-binary-search
    publisher: Worcester Polytechnic Institute
    title: CS 2223 lecture notes, Mar 14 2023
    url: https://web.cs.wpi.edu/~heineman/html/teaching_/cs2223/d23/days/day02.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: "1.2 Mathematics of BINARY ARRAY SEARCH"
  - id: psf-bisect
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: bisect'
    url: https://docs.python.org/3.13/library/bisect.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
---

# Binary search and loop invariants

## In plain words

Binary search finds a target or boundary in a sorted or monotonic domain by testing the midpoint and discarding half of the remaining candidates on every step, finishing in O(log n) checks and O(1) extra space. Defining a loop invariant over the active bounds specifies how the endpoints update on each comparison and applies identically to binary search on the answer. [src:cornell-binary-search] [src:usaco-binary-search]

Any yes-or-no predicate that switches from False to True once across an ordered range of answers can be binary searched without ever building an explicit array. [src:usaco-binary-search]

## Picture

```quarry-visual
caption: 'Half-open binary search on [lo, hi): each midpoint check leaves at most half the active indices [src:cornell-binary-search]'
alt: Top-down binary decision diagram showing a half-open index interval splitting at its midpoint into a lower range on True or an upper range on False at each step.
text: Starting at [0, 8) with mid 4, a True result sets hi = 4 to search [0, 4) (keeping 4 as a possible first-True answer) and a False result sets lo = 5 to search [5, 8) with mid 6, which then splits to [5, 6) on True or [7, 8) on False.
drawing:
  kind: mermaid
  params:
    title: Half-open binary search interval halving
    source: |-
      flowchart TD
        I0["[0, 8) mid 4"] -->|True: hi = 4| L1["[0, 4) mid 2"]
        I0 -->|False: lo = 5| R1["[5, 8) mid 6"]
        R1 -->|True: hi = 6| RL["[5, 6) mid 5"]
        R1 -->|False: lo = 7| RR["[7, 8) mid 7"]
  alt: Top-down binary decision diagram showing a half-open index interval splitting at its midpoint into a lower range on True or an upper range on False at each step.
```

![Top-down binary decision diagram showing a half-open index interval splitting at its midpoint into a lower range on True or an upper range on False at each step.](./assets/diagrams/binary-search-and-invariants-picture-1.svg)

## Why it works

Starting from initial width `N = hi - lo`, every iteration tests `mid` and leaves at most `floor(N_current / 2)` indices in the active range, so the search terminates in at most `ceil(log2(N + 1))` predicate checks. [src:cornell-binary-search] [src:wpi-binary-search] Framing lower bound on the half-open interval `[lo, hi)` with the invariant that every index below `lo` fails the predicate and every index at or above `hi` satisfies it determines the boundary updates directly: `lo = mid + 1` when `mid` fails and `hi = mid` when `mid` succeeds (keeping `mid` as a possible answer). [src:cornell-binary-search] [src:usaco-binary-search]

The exact same half-open template solves optimization problems like finding the smallest whole-number truck capacity that ships a list of packages with whole-number weights, in their given order, within D days: if capacity C works, every capacity > C also works, so feasibility is monotonic in C. [src:usaco-binary-search]

## The rule

When a predicate is False up to some index and True from there on, keep a half-open range `[lo, hi)`. [src:usaco-binary-search] Every index below `lo` is False, and every index at or above `hi` is True. [src:cornell-binary-search] Set `lo = mid + 1` on False and `hi = mid` on True until `lo == hi`. [src:cornell-binary-search] [src:usaco-binary-search] From an initial width N, this takes at most `ceil(log2(N + 1))` checks. [src:cornell-binary-search] [src:wpi-binary-search]

## How to do it

1. Verify that the array is sorted from smallest to largest, or that the feasibility test `ok(mid)` is monotonic (all False followed by all True). [src:usaco-binary-search]
2. Set `lo` to the lowest possible index or answer and `hi` to one past the highest index (or to any answer known to be feasible, such as `sum(weights)` in the shipping example). [src:cornell-binary-search] [src:usaco-binary-search]
3. Loop `while lo < hi:` and compute `mid = lo + (hi - lo) // 2` (which rounds down, guaranteeing `lo <= mid < hi`). [src:cornell-binary-search]
4. If `mid` fails the condition, set `lo = mid + 1`; otherwise keep `mid` as a valid boundary by setting `hi = mid`. When the loop ends, `lo` is the first valid position, or the initial upper bound (`len(nums)` on an array) if no element qualifies. [src:cornell-binary-search] [src:usaco-binary-search]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/hashing-and-sorting/binary-search-and-invariants/lower-bound-and-answer-search
  title: Find lower bound and search on a monotonic answer
  code: |
    def lower_bound(nums, target):
        lo, hi = 0, len(nums)
        while lo < hi:
            mid = lo + (hi - lo) // 2
            if nums[mid] < target:
                lo = mid + 1
            else:
                hi = mid
        return lo

    def min_ship_capacity(weights, days):
        lo, hi = max(weights), sum(weights)
        while lo < hi:
            mid = lo + (hi - lo) // 2
            used, load = 1, 0
            for w in weights:
                if load + w > mid:
                    used += 1
                    load = 0
                load += w
            if used <= days:
                hi = mid
            else:
                lo = mid + 1
        return lo

    print(lower_bound([2, 4, 4, 4, 9, 12], 4))
    print(lower_bound([2, 4, 4, 4, 9, 12], 5))
    print(min_ship_capacity([3, 2, 2, 4, 1, 4], 3))
  stdin: ""
  output: "1\n4\n6\n"
  text: '`lower_bound` returns index 1 for repeated key 4 (matching Python''s `bisect_left`) and insertion index 4 for absent key 5. [src:psf-bisect] `min_ship_capacity` searches capacities in `[4, 16]` and converges on 6 in four checks: `[3, 2]`, `[2, 4]`, and `[1, 4]` fit in 3 days. Each check scans all n packages, and the number of checks grows with the logarithm of the width of the capacity range.'
```

## Trace

```quarry-trace
caption: Binary search on shipping capacity for [3, 2, 2, 4, 1, 4] in 3 days
columns:
- lo
- hi
- mid
- Days used
rows:
- cells:
  - "4"
  - "16"
  - "10"
  - "2 (<= 3)"
  text: Capacity 10 ships in 2 days (feasible), so set hi = 10 to search smaller capacities.
- cells:
  - "4"
  - "10"
  - "7"
  - "3 (<= 3)"
  text: Capacity 7 ships in 3 days (feasible), so tighten hi = 7.
- cells:
  - "4"
  - "7"
  - "5"
  - "4 (> 3)"
  text: Capacity 5 needs 4 days (infeasible), so advance lo = 6.
- cells:
  - "6"
  - "7"
  - "6"
  - "3 (<= 3)"
  text: Capacity 6 ships in 3 days (feasible), so set hi = 6; lo == hi == 6 terminates.
```

## The trap

Two classic boundary bugs break binary search in different ways: setting `lo = mid` when `mid` rounds down can loop forever (`lo = 4, hi = 5` computes `mid = 4` forever), whereas setting `hi = len(nums) - 1` in `lower_bound` still terminates but returns the wrong index (`len(nums) - 1` instead of `len(nums)`) when the target is larger than every element. Always verify both that each branch strictly shrinks `hi - lo` and that every valid return value lies between the initial `lo` and `hi`, `hi` included. [src:usaco-binary-search] [src:cornell-binary-search]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/hashing-and-sorting/binary-search-and-invariants/binary-search-million
  q: At most how many midpoint checks does binary search need on a sorted array of 1,048,576 (2^20) elements?
  a: At most 21 checks (20 halvings to reach one element, plus checking it).
  why: With N = 2^20, the bound ceil(log2(N + 1)) gives 21, because N + 1 is a little more than 2^20.
  cite: cornell-binary-search
- id: data-structures-and-algorithms/hashing-and-sorting/binary-search-and-invariants/why-lo-equals-mid-plus-one
  q: In `while lo < hi:` with `mid = lo + (hi - lo) // 2`, why is setting `lo = mid` dangerous when `hi == lo + 1`?
  a: '`mid` equals `lo`, so `lo = mid` leaves the interval unchanged and loops forever.'
  why: Floor division biases `mid` toward `lo`, so moving the lower bound must exclude `mid` with `lo = mid + 1`.
  cite: usaco-binary-search
```
