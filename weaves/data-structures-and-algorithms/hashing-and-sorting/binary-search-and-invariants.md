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
  - id: khan-algorithms
    publisher: Khan Academy
    title: 'Algorithms: Binary Search (Cormen and Balkcom)'
    url: https://www.khanacademy.org/computing/computer-science/algorithms
    accessed: "2026-12-09"
  - id: psf-bisect
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: bisect'
    url: https://docs.python.org/3.13/library/bisect.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Searching'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
---

# Binary search and loop invariants

## In plain words

Binary search finds a target or boundary in a sorted or monotonic domain by testing the midpoint and discarding half of the remaining candidates on every step, finishing in O(log n) time and O(1) space. Defining a loop invariant over the active bounds specifies how the endpoints update on each comparison and applies identically to binary search on the answer. [src:khan-algorithms] [src:psf-bisect]

Any yes-or-no predicate that switches from False to True once across an ordered range of answers can be binary searched without ever building an explicit array. [src:sedgewick-algs4]

## Picture

```quarry-visual
caption: 'Half-open binary search on [lo, hi): each midpoint check leaves at most half the active indices [src:psf-bisect]'
alt: Top-down binary decision diagram showing a half-open index interval splitting at its midpoint into a lower range on True or an upper range on False at each step.
text: Starting at [0, 8) with mid 4, a True result sets hi = 4 to search [0, 4) (keeping 4 as a possible first-True answer) and a False result sets lo = 5 to search [5, 8) with mid 6, which then splits to [5, 6) on True or [7, 8) on False. [src:psf-bisect]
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

Starting from initial width `N = hi - lo`, every iteration tests `mid` and leaves at most `floor(N_current / 2)` indices in the active range, so the search terminates in at most `ceil(log2(N + 1))` predicate checks. [src:khan-algorithms] Framing lower bound on the half-open interval `[lo, hi)` with the invariant that every index below `lo` fails the predicate and every index at or above `hi` satisfies it determines the boundary updates directly: `lo = mid + 1` when `mid` fails and `hi = mid` when `mid` succeeds (keeping `mid` as a possible answer). [src:psf-bisect]

The exact same half-open template solves optimization problems like finding the smallest truck capacity that ships all packages within D days: if capacity C works, every capacity > C also works, so feasibility is monotonic in C. [src:sedgewick-algs4]

## The rule

Maintain a half-open search range `[lo, hi)` of initial width `N = hi - lo` where every index below `lo` is False and every index at or above `hi` is True, updating `lo = mid + 1` on False and `hi = mid` on True until `lo == hi`. Each update leaves at most `floor(N_current / 2)` indices, so the worst case uses `ceil(log2(N + 1))` predicate checks (O(log(N + 1))). [src:psf-bisect] [src:sedgewick-algs4]

## How to do it

1. Verify that the array is sorted or that the feasibility test `ok(mid)` is monotonic (all False followed by all True). [src:sedgewick-algs4]
2. Set `lo` to the lowest possible index or answer and `hi` to one past the highest index (or the maximum feasible answer). [src:psf-bisect]
3. Loop `while lo < hi:` and compute `mid = lo + (hi - lo) // 2` (which rounds down, guaranteeing `lo <= mid < hi`). [src:khan-algorithms]
4. If `mid` fails the condition, set `lo = mid + 1`; otherwise keep `mid` as a valid boundary by setting `hi = mid`. When the loop ends, `lo` is the first valid position, or the initial upper bound (`len(nums)` on an array) if no element qualifies. [src:psf-bisect]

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
  text: '`lower_bound` returns index 1 for repeated key 4 (matching Python''s `bisect_left`) and insertion index 4 for absent key 5. `min_ship_capacity` searches capacities in `[4, 16]` and converges on 6 in four checks: `[3, 2]`, `[2, 4]`, and `[1, 4]` fit in 3 days. [src:psf-bisect] [src:sedgewick-algs4]'
```

## Trace

```quarry-trace
caption: Binary search on shipping capacity for [3, 2, 2, 4, 1, 4] in 3 days [src:sedgewick-algs4]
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
  text: Capacity 10 ships in 2 days (feasible), so set hi = 10 to search smaller capacities. [src:sedgewick-algs4]
- cells:
  - "4"
  - "10"
  - "7"
  - "3 (<= 3)"
  text: Capacity 7 ships in 3 days (feasible), so tighten hi = 7. [src:sedgewick-algs4]
- cells:
  - "4"
  - "7"
  - "5"
  - "4 (> 3)"
  text: Capacity 5 needs 4 days (infeasible), so advance lo = 6. [src:sedgewick-algs4]
- cells:
  - "6"
  - "7"
  - "6"
  - "3 (<= 3)"
  text: Capacity 6 ships in 3 days (feasible), so set hi = 6; lo == hi == 6 terminates. [src:sedgewick-algs4]
```

## The trap

Two classic boundary bugs break binary search in different ways: setting `lo = mid` when `mid` rounds down causes an infinite loop (`lo = 4, hi = 5` computes `mid = 4` forever), whereas setting `hi = len(nums) - 1` in `lower_bound` still terminates but returns the wrong index (`len(nums) - 1` instead of `len(nums)`) when the target is larger than every element. Always verify both that each branch strictly shrinks `hi - lo` and that the initial range includes every valid return value. [src:psf-bisect] [src:khan-algorithms]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/hashing-and-sorting/binary-search-and-invariants/binary-search-million
  q: At most how many midpoint checks does binary search need on a sorted array of 1,048,576 (2^20) elements?
  a: At most 21 checks (20 halvings to reach one element, plus checking it).
  why: Each check halves the search space, and 2^20 elements halve to size 1 after 20 steps.
  cite: khan-algorithms
- id: data-structures-and-algorithms/hashing-and-sorting/binary-search-and-invariants/why-lo-equals-mid-plus-one
  q: In `while lo < hi:` with `mid = lo + (hi - lo) // 2`, why is setting `lo = mid` dangerous when `hi == lo + 1`?
  a: '`mid` equals `lo`, so `lo = mid` leaves the interval unchanged and loops forever.'
  why: Floor division biases `mid` toward `lo`, so moving the lower bound must exclude `mid` with `lo = mid + 1`.
  cite: psf-bisect
```
