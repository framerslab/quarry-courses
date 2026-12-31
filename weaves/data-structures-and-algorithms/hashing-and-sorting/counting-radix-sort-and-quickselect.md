---
id: c1baba00-80d0-55cf-bcea-799bb35be9b5
slug: counting-radix-sort-and-quickselect
title: Counting sort, radix sort, quickselect
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/hashing-and-sorting/counting-radix-sort-and-quickselect
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: morin-ods
    publisher: Athabasca University Press
    title: 'Open Data Structures (in pseudocode), 11.2: Counting Sort and Radix Sort'
    url: https://opendatastructures.org/ods-python.pdf#page=243
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 5 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/cda4cc0c0e626bfbd30bc15fb78c3994_MIT6_006S20_r05.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Radix Sort
  - id: cmu-selection
    publisher: Carnegie Mellon University
    title: "15-451: Algorithm Design and Analysis (lecture notes): Introduction and Linear-time Selection"
    url: https://www.cs.cmu.edu/~15451-f25/lectures/lecture01.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: erickson-alg
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms, Chapter 1: Recursion'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/book/01-recursion.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Linear-Time Selection
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 2.3 Quicksort (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/23Quicksort.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Selection
---

# Counting sort, radix sort, quickselect

## In plain words

The Omega(n log n) bound does not apply to non-comparison sorts, which use the structure of integers instead of pairwise comparisons: counting sort places keys in `[0, k)` by how often each occurs in O(n + k) time, and least-significant-digit (LSD) radix sort chains d stable counting passes, one per base-b digit, in O(d(n + b)) time. [src:morin-ods] Quickselect with a random pivot finds the k-th smallest element in O(n) expected time by recursing on only one partition side. [src:cmu-selection]

The median of an odd number of items is the middle rank, so finding it needs no full sort. [src:cmu-selection]

## Picture

```quarry-visual
caption: LSD radix sort runs stable counting passes from ones to hundreds digit
alt: Top-down pipeline diagram showing an integer list passing through three successive digit-sorting stages from ones to tens to hundreds.
text: Starting with [170, 45, 75, 90], stable counting passes sort by ones digit into [170, 90, 45, 75], by tens digit into [45, 170, 75, 90], and by hundreds digit into [45, 75, 90, 170].
drawing:
  kind: mermaid
  params:
    title: LSD radix sort digit passes
    source: |-
      flowchart TD
        In[170, 45, 75, 90] -->|ones| P1[170, 90, 45, 75]
        P1 -->|tens| P2[45, 170, 75, 90]
        P2 -->|hundreds| Out[45, 75, 90, 170]
  alt: Top-down pipeline diagram showing an integer list passing through three successive digit-sorting stages from ones to tens to hundreds.
```

![Top-down pipeline diagram showing an integer list passing through three successive digit-sorting stages from ones to tens to hundreds.](./assets/diagrams/counting-radix-sort-and-quickselect-picture-1.svg)

## Why it works

Counting sort counts occurrences of each integer key in an array of length k, converts counts into prefix end-positions, and walks the input in reverse to place each item directly into its final slot in O(n + k) time; walking backward guarantees stability. [src:morin-ods] LSD radix sort relies on that stability: after pass j sorts by digit j, any tie on digit j keeps the sorted order already established by digits 0 through j - 1, giving O(d(n + b)) total time for d base-b digits. [src:mit-6006] [src:morin-ods]

Quickselect reuses quicksort's partitioning step to locate the k-th smallest item without sorting both sides. [src:erickson-alg] Because it recurses into only the single side containing index k, balanced splits produce the geometric sum `n + n/2 + n/4 + ... + 1 < 2n`; even when splits are uneven, a uniformly random pivot has a probability of at least 1/2 of leaving at most 3n/4 items on either side, so the active size still shrinks by a constant factor in expectation and total expected work forms a convergent geometric series in O(n) time instead of O(n log n). [src:sedgewick-algs4] [src:cmu-selection] [src:erickson-alg]

## The rule

Use counting sort in O(n + k) time when integer keys span a small range of k values. [src:morin-ods] Use LSD radix sort in O(d(n + b)) time, with one stable pass per digit, when keys have d digits in base b. [src:morin-ods] Use Quickselect with a random pivot, in O(n) expected time, when you need only the k-th smallest item. [src:cmu-selection]

## How to do it

1. For stable counting sort, count frequencies, compute prefix sums over the count array, and iterate `reversed(nums)` to write items into `out`. [src:morin-ods]
2. For LSD radix sort on non-negative integers, call stable counting sort for `exp = 1, 10, 100, ...` (or base `b = 256`, one byte a digit) until `max_val // exp == 0`. [src:mit-6006] [src:morin-ods]
3. For Quickselect on 0-based rank k, choose a uniformly random pivot (such as `random.choice(nums)`) for O(n) expected time on any input; deterministic median-of-three (the median of the first, middle, and last items) avoids sorted-input blowup but can still take Theta(n^2) on adversarial inputs without an input-distribution assumption. [src:cmu-selection] [src:erickson-alg]
4. Next, partition into `less`, `equal`, and `greater`: recurse on `less` if `k < len(less)`, return `pivot` if `k < len(less) + len(equal)`, else recurse on `greater` with `k - len(less) - len(equal)`. [src:cmu-selection]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/hashing-and-sorting/counting-radix-sort-and-quickselect/counting-radix-and-quickselect
  title: Run LSD radix sort and find the median with Quickselect
  code: |
    import random

    def counting_sort_by_digit(nums, exp):
        counts = [0] * 10
        for x in nums:
            counts[(x // exp) % 10] += 1
        for d in range(1, 10):
            counts[d] += counts[d - 1]
        out = [0] * len(nums)
        for x in reversed(nums):
            digit = (x // exp) % 10
            counts[digit] -= 1
            out[counts[digit]] = x
        return out

    def radix_sort(nums):
        if not nums:
            return []
        arr = list(nums)
        exp = 1
        limit = max(arr)
        while limit // exp > 0:
            arr = counting_sort_by_digit(arr, exp)
            exp *= 10
        return arr

    def quickselect(nums, k):
        pivot = random.choice(nums)
        less = [x for x in nums if x < pivot]
        equal = [x for x in nums if x == pivot]
        greater = [x for x in nums if x > pivot]
        if k < len(less):
            return quickselect(less, k)
        if k < len(less) + len(equal):
            return pivot
        return quickselect(greater, k - len(less) - len(equal))

    print(radix_sort([170, 45, 75, 90]))
    print(quickselect([170, 45, 75, 90, 12], 2))
  stdin: ""
  output: |
    [45, 75, 90, 170]
    75
  text: '`radix_sort` calls `max(arr)` to determine the number of digits and then runs three stable base-10 digit passes to order `[170, 45, 75, 90]` without key-to-key comparisons during those passes. `quickselect` with 0-based rank `k = 2` chooses a uniformly random pivot on each recursive call and recurses on only the side containing rank `k`, returning 75 (the third-smallest value) in O(n) expected time on any input (unlike deterministic median-of-three, which can take Theta(n^2) without an input-distribution assumption).'
```

## Trace

```quarry-trace
caption: Digit-by-digit state of LSD radix sort on [170, 45, 75, 90]
columns:
- Pass (exp)
- Extracted digits
- Output order
- Tie kept
rows:
- cells:
  - ones (1)
  - "0, 5, 5, 0"
  - '[170, 90, 45, 75]'
  - "170 before 90; 45 before 75"
  text: Walking backward keeps original order among ties on digit 0 and digit 5.
- cells:
  - tens (10)
  - "7, 9, 4, 7"
  - '[45, 170, 75, 90]'
  - "170 before 75"
  text: Both 170 and 75 have tens digit 7; stability preserves 170 before 75 from the ones pass.
- cells:
  - hundreds (100)
  - "0, 1, 0, 0"
  - '[45, 75, 90, 170]'
  - "45, 75, 90 stay ordered"
  text: All three two-digit numbers share hundreds digit 0 and stay in their sorted tens order before 170.
```

## The trap

Using an unstable subroutine inside LSD radix sort can undo the order of earlier digits and give wrong output. [src:mit-6006] Also watch key range k in counting sort: a count table with one slot for every 32-bit value has about 4 billion entries, even to sort five integers; switch to radix sort (base 256 or 1024) or a comparison sort when k >> n. [src:morin-ods] [src:mit-6006]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/hashing-and-sorting/counting-radix-sort-and-quickselect/why-radix-needs-stability
  q: Why must every digit pass of LSD radix sort after the first be stable?
  a: Stability preserves the sorted order from less significant digits whenever two keys tie on the current digit.
  why: The ones pass puts 11 before 12. An unstable tens pass could then put 12 before 11, because both have tens digit 1.
  cite: mit-6006
- id: data-structures-and-algorithms/hashing-and-sorting/counting-radix-sort-and-quickselect/quickselect-expected-time
  q: Why does randomized Quickselect run in O(n) expected time while randomized Quicksort runs in O(n log n) expected time?
  a: Quickselect recurses into only one side of the partition instead of both sides, so the active subproblem shrinks geometrically in expectation.
  why: At least half of all pivots leave at most 3n/4 items on either side, making expected total work a convergent geometric series in O(n), whereas Quicksort recurses on both sides and sums O(n) work across O(log n) levels.
  cite: cmu-selection
```
