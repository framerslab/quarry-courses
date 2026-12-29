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
    title: 'Open Data Structures: Counting Sort and Radix Sort'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: erickson-alg
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms: Quickselect and Order Statistics'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020) Syllabus"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Quicksort and Selection'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
---

# Counting sort, radix sort, quickselect

## In plain words

Non-comparison sorts break the Omega(n log n) barrier by exploiting integer structure rather than pairwise comparisons: counting sort places keys in `[0, k)` directly into frequency buckets in O(n + k) time, and least-significant-digit (LSD) radix sort chains d stable counting passes in O(d(n + b)) time. Quickselect finds the k-th smallest element in O(n) expected time by recursing on only one partition side. [src:morin-ods] [src:erickson-alg]

Bounded integer keys and single-rank queries (such as finding the median) can be solved in linear time without a full O(n log n) comparison sort. [src:mit-6006]

## Picture

```quarry-visual
caption: LSD radix sort runs stable counting passes from ones to hundreds digit [src:morin-ods]
alt: Top-down pipeline diagram showing an integer list passing through three successive digit-sorting stages from ones to tens to hundreds.
text: Starting with [170, 45, 75, 90], stable counting passes sort by ones digit into [170, 90, 45, 75], by tens digit into [45, 170, 75, 90], and by hundreds digit into [45, 75, 90, 170]. [src:morin-ods]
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

Counting sort counts occurrences of each integer key in an array of length k, converts counts into prefix end-positions, and walks the input in reverse to place each item directly into its final slot in O(n + k) time; walking backward guarantees stability. [src:morin-ods] LSD radix sort relies on that stability: after pass j sorts by digit j, any tie on digit j keeps the sorted order already established by digits 0 through j - 1, giving O(d(n + b)) total time for d base-b digits. [src:mit-6006]

Quickselect reuses quicksort's partitioning step to locate the k-th smallest item without sorting both sides. Because it recurses into only the single side containing index k, balanced splits produce the geometric sum `n + n/2 + n/4 + ... < 2n`; even when splits are uneven, a uniformly random pivot lands in the middle half of the array with probability 1/2 and shrinks the remaining subproblem to at most 3n/4, so the active size still shrinks by a constant factor in expectation and total expected work forms a convergent geometric series in O(n) time instead of O(n log n). [src:erickson-alg]

## The rule

Use counting sort in O(n + k) time when integer keys span a small range k, LSD radix sort in O(d(n + b)) time with a stable per-digit subroutine when keys have d base-b digits, and Quickselect in O(n) expected time when only the k-th order statistic is needed. [src:morin-ods] [src:erickson-alg]

## How to do it

1. For stable counting sort, count frequencies, compute prefix sums over the count array, and iterate `reversed(nums)` to write items into `out`. [src:morin-ods]
2. For LSD radix sort on non-negative integers, call stable counting sort for `exp = 1, 10, 100, ...` (or base `b = 256` bytes) until `max_val // exp == 0`. [src:mit-6006]
3. For Quickselect on 0-based rank k, choose a uniformly random pivot (such as `random.choice(nums)`) for O(n) expected time on any input; deterministic median-of-three avoids sorted-input blowup but can still take Theta(n^2) on adversarial inputs without an input-distribution assumption. [src:sedgewick-algs4] [src:erickson-alg]
4. Next, partition into `less`, `equal`, and `greater`: recurse on `less` if `k < len(less)`, return `pivot` if `k < len(less) + len(equal)`, else recurse on `greater` with `k - len(less) - len(equal)`. [src:erickson-alg]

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
  text: '`radix_sort` calls `max(arr)` to determine the number of digits and then runs three stable base-10 digit passes to order `[170, 45, 75, 90]` without key-to-key comparisons during those passes. `quickselect` with 0-based rank `k = 2` chooses a uniformly random pivot on each recursive call and recurses on only the side containing rank `k`, returning 75 (the third-smallest value) in O(n) expected time on any input (unlike deterministic median-of-three, which can take Theta(n^2) without an input-distribution assumption). [src:morin-ods] [src:erickson-alg]'
```

## Trace

```quarry-trace
caption: Digit-by-digit state of LSD radix sort on [170, 45, 75, 90] [src:mit-6006]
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
  text: Walking backward keeps original order among ties on digit 0 and digit 5. [src:morin-ods]
- cells:
  - tens (10)
  - "7, 9, 4, 7"
  - '[45, 170, 75, 90]'
  - "170 before 75"
  text: Both 170 and 75 have tens digit 7; stability preserves 170 before 75 from the ones pass. [src:mit-6006]
- cells:
  - hundreds (100)
  - "0, 1, 0, 0"
  - '[45, 75, 90, 170]'
  - "45, 75, 90 stay ordered"
  text: All three two-digit numbers share hundreds digit 0 and stay in their sorted tens order before 170. [src:mit-6006]
```

## The trap

Using an unstable subroutine inside LSD radix sort destroys earlier digit orderings and produces wrong output. Also watch key range k in counting sort: sorting five 32-bit integers with raw counting sort allocates a 4-billion-entry count table in O(k) space; switch to radix sort (base 256 or 1024) or a comparison sort when k >> n. [src:morin-ods] [src:mit-6006]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/hashing-and-sorting/counting-radix-sort-and-quickselect/why-radix-needs-stability
  q: Why must each per-digit pass of LSD radix sort be stable?
  a: Stability preserves the sorted order from less significant digits whenever two keys tie on the current digit.
  why: Without stability, a later digit pass could reorder items whose lower digits were already placed in order.
  cite: mit-6006
- id: data-structures-and-algorithms/hashing-and-sorting/counting-radix-sort-and-quickselect/quickselect-expected-time
  q: Why does randomized Quickselect run in O(n) expected time while Quicksort runs in O(n log n) expected time?
  a: Quickselect recurses into only one side of the partition instead of both sides, so the active subproblem shrinks geometrically in expectation.
  why: With a random pivot, half of all pivots land in the middle half and shrink the remaining subproblem to at most 3n/4 (and balanced splits halve it to n/2), making expected total work a convergent geometric series in O(n), whereas Quicksort recurses on both sides and sums O(n) work across O(log n) levels.
  cite: erickson-alg
```
