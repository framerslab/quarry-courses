---
id: "68c9fc47-6c6c-5a43-b987-9a16947e592a"
slug: recursion-and-amortized-analysis
title: Recursion trees and amortized analysis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/complexity-and-linear-structures/recursion-and-amortized-analysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: erickson-alg
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms, Appendix II: Solving Recurrences'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/notes/99-recurrences.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Divide and Conquer Recurrences (Recursion Trees)
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 2 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/c08a3b63dfe5f6f6b32257d35f86ae63_MIT6_006S20_r02.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Dynamic Array Sequence
  - id: cornell-amortized-analysis
    publisher: Cornell University
    title: 'CS 3110 lecture notes: Lecture 25: Amortized Analysis'
    url: https://www.cs.cornell.edu/courses/cs3110/2014fa/lectures/25/lec25.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cmu-amortized-analysis
    publisher: Carnegie Mellon University
    title: "15-451: Algorithm Design and Analysis (lecture notes): Amortized Analysis"
    url: https://www.cs.cmu.edu/~15451-s25/notes/lecture07.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: The doubling algorithm
  - id: erickson-amortized
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms, Lecture 9: Amortized Analysis'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/notes/09-amortize.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: sedgewick-stacks-slides
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 1.3 Bags, Queues, and Stacks (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/13StacksAndQueues.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Stack: resizing-array implementation'
  - id: cornell-recursion
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 6. Recursion'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec06/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Space Complexity
---

# Recursion trees and amortized analysis

## In plain words

A recurrence expresses a recursive algorithm's cost in terms of smaller inputs, and a recursion tree visualizes total work by summing the cost of every depth level. [src:erickson-alg] Amortized analysis bounds the average cost per operation over any sequence of operations, which proves that an array that doubles when full costs O(1) per append on average, even with its occasional expensive resizes. [src:cornell-amortized-analysis]

## Picture

```quarry-visual
caption: 'Recursion tree for T(n) = 2T(n/2) + n: each internal level costs n for powers of two, and the leaf level costs n * T(1) [src:erickson-alg]'
alt: Top-down binary recursion tree showing a root subproblem splitting into smaller child subproblems across successive levels.
text: 'For powers of two n >= 4, the figure shows the first two splits: the root of size n branches into two nodes of size n/2 at level 1 and four nodes of size n/4 at level 2 (for n = 1 the root is a leaf, and for n = 2 the tree stops at level 1). For every positive power of two n, each of the log2(n) internal levels sums to work n and the leaf level costs n * T(1) (which equals n when T(1) = 1). [src:erickson-alg]'
drawing:
  kind: mermaid
  params:
    title: 'Recursion tree: T(n) = 2T(n/2) + n'
    source: |-
      flowchart TD
        R[n] --> L1[n/2]
        R --> R1[n/2]
        L1 --> LL[n/4]
        L1 --> LR[n/4]
        R1 --> RL[n/4]
        R1 --> RR[n/4]
  alt: Top-down binary recursion tree showing a root subproblem splitting into smaller child subproblems across successive levels.
```

![Top-down binary recursion tree showing a root subproblem splitting into smaller child subproblems across successive levels.](./assets/diagrams/recursion-and-amortized-analysis-picture-1.svg)

## Why it works

In a divide-and-conquer recurrence T(n) = a * T(n / b) + f(n), the root level costs f(n) and the next level costs a * f(n / b). If each level costs a constant factor less than the one above, the root dominates; if all levels cost the same, they count equally; if each costs a constant factor more, the leaves dominate. This is the core intuition behind the Master Theorem: for T(n) = 2T(n/2) + n with T(1) = Theta(1), each of the log2(n) internal levels costs n and the leaf level costs n * T(1) = Theta(n), giving Theta(n log n); for T(n) = 2T(n/2) + 1, the n leaves dominate, giving Theta(n). [src:erickson-alg]

In a dynamic array starting at capacity 1 that doubles whenever full, appending n elements triggers copies at powers of two strictly less than n: 1, 2, 4, ..., up to the largest power of two below n. That geometric series sums to fewer than 2n copies in total (and n - 1 copies when n is a power of two), so n appends perform fewer than 3n writes altogether, or O(1) amortized time per append. [src:cmu-amortized-analysis]

## The rule

Sum work level by level in a recursion tree to solve divide-and-conquer recurrences. [src:erickson-alg] In aggregate amortized analysis, divide the total work of the sequence by n. [src:erickson-amortized] Doubling a full buffer copies fewer than 2n items over n appends, so an append takes O(1) amortized time. [src:cmu-amortized-analysis] Growing by a fixed number of slots takes O(n) amortized time. [src:cornell-amortized-analysis]

## How to do it

1. Write the recurrence T(n) = a * T(n / b) + f(n) and record the base case where recursion stops. [src:erickson-alg]
2. Compute the number of subproblems per level (a^k), the subproblem size (n / b^k), and the tree height, about log_b(n) when recursion stops at a constant size. [src:erickson-alg]
3. Add up the level costs to get the total work, and remember that call-stack space is proportional to recursion depth when each frame has constant size. [src:erickson-alg] [src:cornell-recursion]
4. For amortized bounds, total all work across a worst-case sequence of n operations (or charge each cheap operation extra credits to prepay future resizes) and divide by n. [src:erickson-amortized] [src:cornell-amortized-analysis]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/complexity-and-linear-structures/recursion-and-amortized-analysis/doubling-array-amortized
  title: Count total writes across doubling resizes
  code: |
    def simulate_appends(count):
        capacity = 1
        size = 0
        total_writes = 0
        for _ in range(count):
            if size == capacity:
                total_writes += size
                capacity *= 2
            size += 1
            total_writes += 1
        return capacity, total_writes

    for n in (1, 4, 8, 16):
        cap, writes = simulate_appends(n)
        print(n, cap, writes)
  stdin: ""
  output: "1 1 1\n4 4 7\n8 8 15\n16 16 31\n"
  text: Whenever an append arrives while the array is already full (size == capacity), doubling copies all existing elements before writing the new item. Across any power-of-two count n, total writes equal 2n - 1, so average cost stays strictly under 2 writes per append.
```

## Trace

```quarry-trace
caption: Trace of doubling-array appends up to n = 8
columns:
- 'Append #'
- Resize copy
- New cap
- Total writes
rows:
- cells:
  - "1"
  - "0"
  - "1"
  - "1"
  text: First item fits into the initial capacity of 1 with 1 write.
- cells:
  - "2"
  - "1"
  - "2"
  - "3"
  text: 'Array is full at size 1: copy 1 item, double capacity to 2, write the new item.'
- cells:
  - "3"
  - "2"
  - "4"
  - "6"
  text: 'Array is full at size 2: copy 2 items, double capacity to 4, write the new item.'
- cells:
  - "4"
  - "0"
  - "4"
  - "7"
  text: 'Spare slot is open: 1 write and no resize.'
- cells:
  - "5"
  - "4"
  - "8"
  - "12"
  text: 'Full at size 4: copy 4 items, double capacity to 8, write item 5.'
- cells:
  - "6 to 8"
  - "0"
  - "8"
  - "15"
  text: Three cheap appends fill slots 6, 7, and 8 for 1 write each, reaching 15 = 2(8) - 1 writes total.
```

## The trap

Amortized O(1) does not mean every single call finishes in O(1) worst-case time, nor does it assume random inputs. [src:erickson-amortized] A single append that triggers resizing still takes O(n) time, and halving an array as soon as it is half full causes O(n) thrashing if you alternate append and pop there; halve it only when it is a quarter full. [src:mit-6006] [src:sedgewick-stacks-slides]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/complexity-and-linear-structures/recursion-and-amortized-analysis/fixed-increment-resize
  q: If a dynamic array grows by adding 10 slots whenever it fills instead of doubling, what is the amortized time of appending n items?
  a: O(n) amortized per append (O(n^2) total).
  why: With 10 initial slots, each append arriving at a full array triggers a resize at multiples of 10 strictly below n, copying 10 + 20 + 30 + ... up to the largest multiple of 10 less than n. That arithmetic series sums to Theta(n^2) total writes across n appends, which is Theta(n) (and O(n)) amortized per append.
  cite: cornell-amortized-analysis
- id: data-structures-and-algorithms/complexity-and-linear-structures/recursion-and-amortized-analysis/recurrence-halving
  q: What is the tight bound for T(n) = T(n / 2) + Theta(1) (with T(1) = Theta(1)), where n is a power of two and each step makes one recursive call on half the input?
  a: Theta(log n).
  why: Each level of the recursion tree has one node doing Theta(1) (positive constant) work, and halving n reaches the base case after Theta(log n) levels.
  cite: erickson-alg
```
