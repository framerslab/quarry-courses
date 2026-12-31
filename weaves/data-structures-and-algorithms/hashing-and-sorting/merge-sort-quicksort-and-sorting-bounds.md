---
id: "7c9d6edf-6ee1-5f37-8cf2-4be9364f4b94"
slug: merge-sort-quicksort-and-sorting-bounds
title: Merge sort, quicksort and lower bounds
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/hashing-and-sorting/merge-sort-quicksort-and-sorting-bounds
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cornell-sorting
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 7. Sorting Algorithms'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec07/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cornell-heaps
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 18. Heaps and Priority Queues'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec18/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Heap Sort
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 5 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/cda4cc0c0e626bfbd30bc15fb78c3994_MIT6_006S20_r05.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Comparison Sorting
  - id: morin-ods
    publisher: Athabasca University Press
    title: 'Open Data Structures (in pseudocode), chapter 11: Sorting Algorithms'
    url: https://opendatastructures.org/ods-python.pdf#page=229
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
  - id: cpython-listsort
    publisher: Python Software Foundation
    title: 'CPython 3.13 source: Objects/listsort.txt, the notes on timsort'
    url: https://github.com/python/cpython/blob/3.13/Objects/listsort.txt
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: mit-merge-sort
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 3 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/1869dbf640ded6b31f1bd369d2001ef5_MIT6_006S20_r03.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Merge Sort
  - id: sedgewick-mergesort-slides
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 2.2 Mergesort (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/22Mergesort.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Stability
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 2.3 Quicksort (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/23Quicksort.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: lamarca-ladner
    publisher: Academic Press (Journal of Algorithms)
    title: The Influence of Caches on the Performance of Sorting (LaMarca and Ladner)
    url: https://www.cs.auckland.ac.nz/~mcw/Teaching/refs/sorting/ladner-lamarca-cach-sorting.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "6.2. Memory Optimizations for Quicksort"
  - id: erickson-alg
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms, Chapter 1: Recursion'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/book/01-recursion.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Quicksort
---

# Merge sort, quicksort and lower bounds

## In plain words

Comparison-based sorting orders items using pairwise comparisons alone, and the times here count each comparison as one step. Insertion sort runs in O(n^2) worst case (O(n) when the data is so nearly sorted that only O(n) pairs are out of order), merge sort runs in stable O(n log n) worst-case time using O(n) extra space, quicksort with a random pivot runs in O(n log n) expected time on distinct keys and can partition in place (the worked Python example below builds three new lists for clarity), and heapsort runs in O(n log n) worst-case time in O(1) space. [src:cornell-sorting] [src:cornell-heaps] [src:morin-ods] Every comparison sort requires Omega(n log n) worst-case comparisons. [src:mit-6006]

Python's built-in Timsort is a stable merge sort that uses insertion sort to lengthen short runs; its author's strongest argument for it is that real lists are often partly sorted, and its price is extra memory while it merges. [src:cpython-listsort]

## Picture

```quarry-visual
caption: 'Reference functions for insertion sort and merge sort: n(n - 1)/2 first exceeds n log2 n at integer n = 7 (plotted segments intersect at n = 16/3)'
alt: Line chart with item count n on the horizontal axis and work count on the vertical axis, comparing the Merge curve against the Insertion curve as Insertion starts lower and then climbs steeply above Merge.
text: Merge (n log2 n) grows from 2 at n = 2 to 8, 24, and 64 at n = 4, 8, and 16. Insertion (n(n - 1) / 2) starts lower, at 1 and 6, and then reaches 28 at n = 8 and 120 at n = 16. By the formulas, Insertion first exceeds Merge at integer n = 7 (21 against 19.65); the straight segments drawn between n = 4 and n = 8 meet at n = 16/3.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Merge vs insertion sort work
      data:
        values:
        - "n": 2
          ops: 2
          sort: Merge
        - "n": 4
          ops: 8
          sort: Merge
        - "n": 8
          ops: 24
          sort: Merge
        - "n": 16
          ops: 64
          sort: Merge
        - "n": 2
          ops: 1
          sort: Insertion
        - "n": 4
          ops: 6
          sort: Insertion
        - "n": 8
          ops: 28
          sort: Insertion
        - "n": 16
          ops: 120
          sort: Insertion
      mark: line
      encoding:
        x:
          field: "n"
          type: quantitative
          title: Items n
        "y":
          field: ops
          type: quantitative
          title: Work
        color:
          field: sort
          type: nominal
  alt: Line chart with item count n on the horizontal axis and work count on the vertical axis, comparing the Merge curve against the Insertion curve as Insertion starts lower and then climbs steeply above Merge.
```

![Line chart with item count n on the horizontal axis and work count on the vertical axis, comparing the Merge curve against the Insertion curve as Insertion starts lower and then climbs steeply above Merge.](./assets/diagrams/merge-sort-quicksort-and-sorting-bounds-picture-1.svg)

## Why it works

Merge sort splits the array in half unconditionally and merges two sorted halves in linear time, obeying T(n) = 2T(n/2) + O(n) = Theta(n log n) on every input; taking from the left half on ties (`<=`) makes it stable. [src:mit-merge-sort] [src:cornell-sorting] [src:sedgewick-mergesort-slides] Quicksort partitions items around a pivot first and recurses on each side; with a random pivot it averages Theta(n log n) on distinct keys, and its scans have good cache locality, though an extreme pivot at every step makes it take Theta(n^2) time. [src:cornell-sorting] [src:sedgewick-algs4] [src:lamarca-ladner]

Why can no comparison sort beat Omega(n log n) in the worst case? There are `n!` possible permutations of n distinct items, and every binary comparison splits the remaining valid permutations in at most two. A binary decision tree with at least `n!` leaves must have height at least `log2(n!) = Omega(n log n)` by Stirling's approximation. [src:mit-6006] [src:morin-ods]

## The rule

Any comparison-based sorting algorithm requires Omega(n log n) comparisons in the worst case. [src:mit-6006] Choose merge sort for stability with guaranteed O(n log n) time, and heapsort for the same time guarantee in O(1) extra space. [src:cornell-sorting] [src:cornell-heaps] Choose quicksort with random pivots for speed on average, and insertion sort for tiny or nearly sorted lists. [src:cornell-sorting] [src:morin-ods]

## How to do it

1. For merge sort, recursively sort `nums[:mid]` and `nums[mid:]`, then merge with two indices using `left[i] <= right[j]` to preserve stability. [src:sedgewick-mergesort-slides]
2. For quicksort, pick a middle, median-of-three, or random pivot and use 3-way partitioning (`less`, `equal`, `greater`) so duplicate keys do not trigger O(n^2) splits. [src:sedgewick-algs4]
3. Use a stable sort whenever you sort records by a secondary key and then by a primary key (for example, sort by name, then stably by department). [src:sedgewick-mergesort-slides]
4. Use the decision-tree bound `ceil(log2(n!))` to prove when a comparison-only algorithm cannot be asymptotically faster. [src:mit-6006]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/hashing-and-sorting/merge-sort-quicksort-and-sorting-bounds/merge-and-quicksort
  title: Sort an array with merge sort and 3-way quicksort
  code: |
    def merge_sort(nums):
        if len(nums) <= 1:
            return list(nums)
        mid = len(nums) // 2
        left = merge_sort(nums[:mid])
        right = merge_sort(nums[mid:])
        out = []
        i = j = 0
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                out.append(left[i])
                i += 1
            else:
                out.append(right[j])
                j += 1
        out.extend(left[i:])
        out.extend(right[j:])
        return out

    def quicksort(nums):
        if len(nums) <= 1:
            return list(nums)
        pivot = nums[len(nums) // 2]
        less = [x for x in nums if x < pivot]
        equal = [x for x in nums if x == pivot]
        greater = [x for x in nums if x > pivot]
        return quicksort(less) + equal + quicksort(greater)

    sample = [38, 27, 43, 3, 9, 82, 10]
    print(merge_sort(sample))
    print(quicksort(sample))
  stdin: ""
  output: |
    [3, 9, 10, 27, 38, 43, 82]
    [3, 9, 10, 27, 38, 43, 82]
  text: Both algorithms sort the 7-element list into `[3, 9, 10, 27, 38, 43, 82]`. Notice `merge_sort` combines sorted halves with `<=` so equal items keep their original order, while 3-way `quicksort` allocates three new lists (`less`, `equal`, and `greater`) rather than partitioning in place, placing all keys equal to `pivot` into `equal` in one step.
```

## Trace

```quarry-trace
caption: Merge sort splitting and merging [38, 27, 43, 3], shown level by level
columns:
- Phase
- Sublists
- Action
- Result
rows:
- cells:
  - Split 1
  - '[38, 27] and [43, 3]'
  - halve at mid = 2
  - two lists of size 2
  text: Divide the 4-element input into two balanced halves.
- cells:
  - Split 2
  - '[38], [27], [43], [3]'
  - halve to base case
  - four sorted singletons
  text: Lists of length 1 are trivially sorted.
- cells:
  - Merge 1
  - '[38]+[27], [43]+[3]'
  - compare fronts
  - '[27, 38] and [3, 43]'
  text: Each pair merges in linear time with 1 comparison.
- cells:
  - Merge 2
  - '[27, 38]+[3, 43]'
  - pick 3, 27, 38, 43
  - '[3, 27, 38, 43]'
  text: Linear merge emits the final sorted list using 3 comparisons.
```

## The trap

Always picking the first or last element as quicksort's pivot causes O(n^2) time and O(n) stack depth on an already-sorted or reverse-sorted array of distinct keys. [src:cornell-sorting] [src:erickson-alg] Using strict `<` instead of `<=` during merge sort's combine step silently destroys stability. [src:mit-merge-sort] [src:sedgewick-mergesort-slides]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/hashing-and-sorting/merge-sort-quicksort-and-sorting-bounds/decision-tree-lower-bound
  q: Why does every comparison-based sorting algorithm need at least Omega(n log n) comparisons in the worst case?
  a: A binary decision tree distinguishing all n! permutations must have height at least log2(n!) = Omega(n log n).
  why: Each pairwise comparison has two outcomes, so height h can distinguish at most 2^h permutations; requiring 2^h >= n! yields h = Omega(n log n).
  cite: mit-6006
- id: data-structures-and-algorithms/hashing-and-sorting/merge-sort-quicksort-and-sorting-bounds/quicksort-worst-case
  q: What input causes deterministic first-element quicksort to run in O(n^2) time?
  a: An already-sorted (or reverse-sorted) list of distinct keys.
  why: The first element is always the smallest (or largest), creating partitions of sizes 0 and n - 1 at every level.
  cite: cornell-sorting
```
