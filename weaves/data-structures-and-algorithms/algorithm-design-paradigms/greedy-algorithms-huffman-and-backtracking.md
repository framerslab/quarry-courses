---
id: cd0ead11-c55d-5215-8ef1-00a1b4eba642
slug: greedy-algorithms-huffman-and-backtracking
title: Greedy choice, Huffman and backtracking
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/algorithm-design-paradigms/greedy-algorithms-huffman-and-backtracking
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
    title: 'Algorithms, Chapter 4: Greedy Algorithms'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/book/04-greedy.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: laaksonen-cph
    publisher: Antti Laaksonen (CSES)
    title: Competitive Programmer's Handbook
    url: https://cses.fi/book/book.pdf#page=67
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: 'Chapter 6: Greedy algorithms'
  - id: washington-cse421
    publisher: University of Washington
    title: 'CSE 421 Introduction to Algorithms: Lecture 5, Greedy Algorithms'
    url: https://courses.cs.washington.edu/courses/cse421/23au/lectures/lecture05-greedy.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Interval Scheduling
  - id: dasgupta-algorithms
    publisher: University of California, Berkeley
    title: 'Algorithms (Dasgupta, Papadimitriou and Vazirani), Chapter 5: Greedy algorithms'
    url: https://people.eecs.berkeley.edu/~vazirani/algorithms/chap5.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "5.2 Huffman encoding"
  - id: hello-algo-greedy
    publisher: Hello Algo
    title: 'Hello Algo: Greedy algorithms'
    url: https://github.com/krahets/hello-algo/blob/main/en/docs/chapter_greedy/greedy_algorithm.md
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: hello-algo-backtracking
    publisher: Hello Algo
    title: 'Hello Algo: Backtracking'
    url: https://github.com/krahets/hello-algo/blob/main/en/docs/chapter_backtracking/backtracking_algorithm.md
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: stanford-cs106b
    publisher: Stanford University
    title: 'CS 106B Programming Abstractions (Fall 2025): Backtracking 1'
    url: https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1262/lectures/11-backtracking1/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: codepath-permutations
    publisher: CodePath
    title: 'CodePath Computer Science Guides: Permutations'
    url: https://guides.codepath.org/compsci/Permutations
    accessed: "2026-12-24"
    license: All rights reserved
---

# Greedy choice, Huffman and backtracking

## In plain words

A greedy algorithm builds a solution step by step by always picking the locally best option without revisiting earlier choices; its answer is shown to be optimal by proving that the problem has both optimal substructure and the greedy-choice property (as in earliest-finish interval scheduling and Huffman coding). [src:hello-algo-greedy] When a greedy rule does not preserve optimality, another method such as dynamic programming or backtracking may apply; backtracking searches candidate combinations systematically via choose, explore, and unchoose while pruning infeasible branches early. [src:hello-algo-greedy] [src:stanford-cs106b] [src:hello-algo-backtracking]

Test a candidate greedy rule on small counterexamples, and establish optimality with a proof such as an exchange argument. [src:erickson-alg]

## Picture

```quarry-visual
caption: Huffman prefix tree for frequencies A:5, B:9, C:12, D:20 (total 86 bits)
alt: Top-down Huffman binary tree diagram with binary bit-labeled edges leading from the root to symbol leaves placed at shallower depths for higher-frequency symbols and deeper depths for rarer symbols.
text: Rooted at total weight 46, branch 0 reaches leaf D:20 (code 0); branch 1 reaches internal node 26, which splits 0 to C:12 (code 10) and 1 to internal node 14, which splits 0 to A:5 (code 110) and 1 to B:9 (code 111).
drawing:
  kind: mermaid
  params:
    title: Huffman tree built from symbol frequencies
    source: |-
      flowchart TD
        R((46)) -->|0| D[D:20]
        R -->|1| N26((26))
        N26 -->|0| C[C:12]
        N26 -->|1| N14((14))
        N14 -->|0| A[A:5]
        N14 -->|1| B[B:9]
  alt: Top-down Huffman binary tree diagram with binary bit-labeled edges leading from the root to symbol leaves placed at shallower depths for higher-frequency symbols and deeper depths for rarer symbols.
```

![Top-down Huffman binary tree diagram with binary bit-labeled edges leading from the root to symbol leaves placed at shallower depths for higher-frequency symbols and deeper depths for rarer symbols.](./assets/diagrams/greedy-algorithms-huffman-and-backtracking-picture-1.svg)

## Why it works

In interval scheduling, selecting the compatible activity with the earliest finish time leaves the most activities to choose from afterward; an exchange argument proves no schedule can do better by starting with an interval that finishes later. [src:erickson-alg] [src:laaksonen-cph] In Huffman prefix coding, repeatedly merging the two lowest-frequency trees with a min-heap in O(n log n) gives a more frequent symbol a code at most as long as a rarer symbol's code, and no codeword is a prefix of another. [src:erickson-alg] [src:laaksonen-cph]

Other problems ask for every arrangement or for one that meets a set of constraints, such as generating subsets, permutations, or placing non-attacking queens on a board. [src:hello-algo-backtracking] [src:stanford-cs106b] Backtracking traverses the decision tree with DFS, appending a choice to a shared `path`, recursing, and popping that choice afterward, so the search itself holds O(depth) memory; every stored solution adds its own. Pruning skips a subtree as soon as it cannot lead to a solution. [src:hello-algo-backtracking] [src:codepath-permutations]

## The rule

Prove that greedy choices preserve optimality, often by an exchange argument, before relying on a greedy algorithm. [src:erickson-alg] If that property fails, try another method such as dynamic programming or backtracking. [src:hello-algo-greedy] In backtracking, choose, explore, and unchoose, and prune infeasible branches early. [src:stanford-cs106b] [src:hello-algo-backtracking]

## How to do it

1. For greedy scheduling, sort intervals by finish time in O(n log n) and accept each interval whose `start >= last_finish`. [src:erickson-alg] [src:washington-cse421]
2. For Huffman coding, push symbol weights into a min-heap (`heapq`) and repeatedly merge the two smallest nodes, adding each merged sum to the total encoded bit cost. [src:dasgupta-algorithms]
3. Test any new greedy heuristic on small adversarial inputs before trusting it (for example, with coin denominations `[1, 3, 4]` and target `6`, the greedy largest-coin rule picks 3 coins `4 + 1 + 1`, whereas the optimal solution uses 2 coins `3 + 3`). [src:laaksonen-cph]
4. For backtracking, prune infeasible partial states first when the problem has constraints, handle the base case by recording a copy (`list(path)`), and explore branches by recursing on skip options or by appending a choice, recursing, and popping it afterward (the subset example below has no infeasible branches and recurses on the skip branch before appending). [src:hello-algo-backtracking] [src:stanford-cs106b]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/algorithm-design-paradigms/greedy-algorithms-huffman-and-backtracking/greedy-huffman-and-subsets
  title: Schedule intervals, compute Huffman bits, and backtrack subsets
  code: |
    import heapq

    def max_non_overlapping(intervals):
        chosen = []
        end = float("-inf")
        for start, finish in sorted(intervals, key=lambda iv: iv[1]):
            if start >= end:
                chosen.append((start, finish))
                end = finish
        return chosen

    def huffman_total_bits(freqs):
        heap = list(freqs)
        heapq.heapify(heap)
        total = 0
        while len(heap) > 1:
            merged = heapq.heappop(heap) + heapq.heappop(heap)
            total += merged
            heapq.heappush(heap, merged)
        return total

    def subsets(nums):
        out, path = [], []
        def dfs(i):
            if i == len(nums):
                out.append(list(path))
                return
            dfs(i + 1)
            path.append(nums[i])
            dfs(i + 1)
            path.pop()
        dfs(0)
        return out

    print(max_non_overlapping([(1, 4), (3, 5), (0, 6), (5, 7), (8, 9)]))
    print(huffman_total_bits([5, 9, 12, 20]))
    print(subsets([1, 2]))
  stdin: ""
  output: |
    [(1, 4), (5, 7), (8, 9)]
    86
    [[], [2], [1], [1, 2]]
  text: Sorting by finish time selects three compatible intervals `(1, 4)`, `(5, 7)`, and `(8, 9)`. Huffman merging sums the internal nodes `14 + 26 + 46 = 86` bits, matching `20*1 + 12*2 + 5*3 + 9*3`, and backtracking emits all `2^2 = 4` subsets.
```

## Trace

```quarry-trace
caption: Min-heap merges building the Huffman tree for [5, 9, 12, 20]
columns:
- Step
- Two smallest
- Merged node
- Running bits
rows:
- cells:
  - "1"
  - "5 and 9"
  - "14"
  - "14"
  text: Pop 5 and 9, push 14; the heap now holds 12, 14, and 20.
- cells:
  - "2"
  - "12 and 14"
  - "26"
  - "40"
  text: Pop 12 and 14, push 26; the heap now holds 20 and 26, and the total is 14 + 26 = 40.
- cells:
  - "3"
  - "20 and 26"
  - "46"
  - "86"
  text: Final merge creates root 46; total weighted bit length is 40 + 46 = 86.
```

## The trap

Two common mistakes break greedy and backtracking solutions: sorting intervals by start time or shortest duration instead of earliest finish time can give too few intervals (a long interval that starts first, or a short one across the boundary between two longer ones), and appending `path` directly (`out.append(path)`) instead of a copy (`list(path)`) fills `out` with aliases to the same mutated list, ending as all empty lists. [src:laaksonen-cph] [src:codepath-permutations]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/algorithm-design-paradigms/greedy-algorithms-huffman-and-backtracking/greedy-coin-counterexample
  q: For coin denominations `[1, 3, 4]` and target amount `6`, what does the greedy largest-coin rule choose versus the true minimum?
  a: Greedy picks 3 coins (`4 + 1 + 1`), while the optimal answer is 2 coins (`3 + 3`).
  why: Taking the largest coin 4 first leaves remainder 2, forcing two 1-coins; this coin set does not have the greedy-choice property.
  cite: laaksonen-cph
- id: data-structures-and-algorithms/algorithm-design-paradigms/greedy-algorithms-huffman-and-backtracking/why-copy-backtrack-path
  q: In backtracking, why must you append `list(path)` rather than `path` when recording a complete solution?
  a: '`path` is mutated in place by subsequent `pop()` calls, so storing `path` directly aliases every recorded solution to the final empty list.'
  why: Copying `list(path)` snapshots the current elements before the recursion unwinds and removes them.
  cite: codepath-permutations
```
