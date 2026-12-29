---
id: e2bb330e-ff20-5200-b657-4723292e4309
slug: classic-dp-patterns-knapsack-and-sequences
title: Knapsack, LCS and P vs NP awareness
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/algorithm-design-paradigms/classic-dp-patterns-knapsack-and-sequences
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
    title: 'Algorithms: Dynamic Programming and NP-Hardness'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020) Syllabus"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: acm-cs2023
    publisher: ACM / IEEE-CS / AAAI
    title: 'Computer Science Curricula 2023: Complexity Classes P and NP'
    url: https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm
    accessed: "2026-12-09"
---

# Knapsack, LCS and P vs NP awareness

## In plain words

Two-dimensional dynamic programming models choices across two indices: 0/1 Knapsack tracks `(item prefix i, remaining capacity w)` in O(n * W) time, while Longest Common Subsequence (LCS) and Edit Distance align prefixes `(i, j)` of two strings in O(m * n) time. Understanding why O(n * W) is pseudo-polynomial introduces the boundary between P (polynomial-time solvable) and NP (polynomial-time verifiable) problems. [src:erickson-alg] [src:acm-cs2023]

These two 2D table patterns model resource-allocation and sequence-alignment recurrences, while the distinction between P and NP-hard problems identifies when exact solutions rely on pseudo-polynomial DP or pruning, or when engineers turn to heuristics and approximation instead of polynomial-time exact algorithms. [src:mit-6006]

## Picture

```quarry-visual
caption: Exponential 2^n subset search overtakes O(n * W) DP (at W = 10) past n = 5 [src:mit-6006]
alt: Line chart with item count n on the horizontal axis and state count on the vertical axis, comparing an exponential brute-force curve against a linear fixed-capacity DP line as the exponential curve rises steeply past the linear line.
text: Across n = 2, 4, 6, and 8, Brute 2^n grows from 4 to 16, 64, and 256, crossing above DP 10n (W = 10) which rises linearly from 20 to 40, 60, and 80. [src:mit-6006]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Exponential subset search versus dynamic programming states
      data:
        values:
        - "n": 2
          states: 4
          method: Brute 2^n
        - "n": 4
          states: 16
          method: Brute 2^n
        - "n": 6
          states: 64
          method: Brute 2^n
        - "n": 8
          states: 256
          method: Brute 2^n
        - "n": 2
          states: 20
          method: DP 10n
        - "n": 4
          states: 40
          method: DP 10n
        - "n": 6
          states: 60
          method: DP 10n
        - "n": 8
          states: 80
          method: DP 10n
      mark: line
      encoding:
        x:
          field: "n"
          type: quantitative
          title: Items n
        "y":
          field: states
          type: quantitative
          title: States
        color:
          field: method
          type: nominal
  alt: Line chart with item count n on the horizontal axis and state count on the vertical axis, comparing an exponential brute-force curve against a linear fixed-capacity DP line as the exponential curve rises steeply past the linear line.
```

![Line chart with item count n on the horizontal axis and state count on the vertical axis, comparing an exponential brute-force curve against a linear fixed-capacity DP line as the exponential curve rises steeply past the linear line.](./assets/diagrams/classic-dp-patterns-knapsack-and-sequences-picture-1.svg)

## Why it works

In 0/1 Knapsack, each item is either skipped (`dp[i - 1][w]`) or, when `w >= weight[i]`, taken once (`value[i] + dp[i - 1][w - weight[i]]`), so row `i` depends only on row `i - 1`; iterating capacity `cap` backward from `W` down to `weight[i]` compresses the table from O(n * W) space to a single 1D array of O(W) space without reusing the same item twice. [src:mit-6006] In LCS on strings `a` and `b`, matching characters extend the diagonal `1 + dp[i - 1][j - 1]`, while mismatched characters take `max(dp[i - 1][j], dp[i][j - 1])` in O(m * n) time. [src:erickson-alg]

Notice a subtle complexity fact: 0/1 Knapsack is NP-hard, yet its DP runs in O(n * W). There is no contradiction because capacity `W` is encoded in `b = log2(W)` bits, making `W = 2^b` exponential in the input's bit length (pseudo-polynomial). Problems in P are solvable in polynomial time in input bit length; problems in NP have candidate answers verifiable in polynomial time, and NP-complete problems (like SAT and Traveling Salesperson) have no known polynomial exact algorithm, guiding engineers toward DP on small parameters, heuristics, or approximations. [src:acm-cs2023]

## The rule

For 0/1 Knapsack, set `dp[i][w] = max(dp[i - 1][w], v_i + dp[i - 1][w - w_i])` when `w >= w_i` and `dp[i][w] = dp[i - 1][w]` when `w < w_i` (iterating capacity downward in 1D); for LCS, set `dp[i][j] = 1 + dp[i - 1][j - 1]` on match or `max(dp[i - 1][j], dp[i][j - 1])` on mismatch. Distinguish runtime that scales with a numeric value W (pseudo-polynomial) from polynomial time in input bit length, and identify NP-hard problem families. [src:erickson-alg] [src:acm-cs2023]

## How to do it

1. For 0/1 Knapsack in O(W) space, loop over items in the outer loop and iterate `cap` backward from `capacity` down to `w` so each item is used at most once. [src:mit-6006]
2. For unbounded knapsack (unlimited copies of each item), iterate `cap` forward from `w` up to `capacity` instead. [src:mit-6006]
3. For two-sequence DP (LCS or Edit Distance), allocate an `(m + 1) x (n + 1)` grid with row 0 and column 0 representing empty prefixes. [src:erickson-alg]
4. Before trying to optimize an exponential search into polynomial time, check whether the problem matches a known NP-hard family (Knapsack with huge W, TSP, Subset Sum, Graph Coloring) where pseudo-polynomial DP, pruning, or approximation is the right tool. [src:acm-cs2023]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/algorithm-design-paradigms/classic-dp-patterns-knapsack-and-sequences/knapsack-and-lcs
  title: Run 1D-compressed 0/1 Knapsack and 2D LCS
  code: |
    def knapsack_01(weights, values, capacity):
        dp = [0] * (capacity + 1)
        for w, v in zip(weights, values):
            for cap in range(capacity, w - 1, -1):
                if dp[cap - w] + v > dp[cap]:
                    dp[cap] = dp[cap - w] + v
        return dp[capacity]

    def lcs_length(a, b):
        m, n = len(a), len(b)
        dp = [[0] * (n + 1) for _ in range(m + 1)]
        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if a[i - 1] == b[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1] + 1
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
        return dp[m][n]

    print(knapsack_01([2, 3, 4], [3, 4, 5], 5))
    print(lcs_length("ABCBDAB", "BDCAB"))
  stdin: ""
  output: "7\n4\n"
  text: '`knapsack_01` combines item `(w=2, v=3)` and item `(w=3, v=4)` for maximum value 7 within capacity 5 while using only O(W) space. `lcs_length` finds length 4 (for example, `BCAB` or `BDAB`) across the two strings in O(m * n) time. [src:erickson-alg] [src:mit-6006]'
```

## Trace

```quarry-trace
caption: "1D 0/1 Knapsack array updates for weights [2, 3, 4], values [3, 4, 5], capacity 5 [src:mit-6006]"
columns:
- Item (w, v)
- Sweep order
- dp[0..5] after
- Best at cap 5
rows:
- cells:
  - init
  - '-'
  - '[0, 0, 0, 0, 0, 0]'
  - "0"
  text: Zero items give value 0 at every capacity. [src:mit-6006]
- cells:
  - (2, 3)
  - "5 down to 2"
  - '[0, 0, 3, 3, 3, 3]'
  - "3"
  text: Iterating downward prevents taking item (2, 3) twice at capacity 4 or 5. [src:mit-6006]
- cells:
  - (3, 4)
  - "5 down to 3"
  - '[0, 0, 3, 4, 4, 7]'
  - "7"
  text: At cap 5, dp[5 - 3] + 4 = dp[2] + 4 = 7 combines items (2, 3) and (3, 4). [src:mit-6006]
- cells:
  - (4, 5)
  - "5 down to 4"
  - '[0, 0, 3, 4, 5, 7]'
  - "7"
  text: Cap 4 improves to 5, while cap 5 stays at 7 because 7 > dp[1] + 5 = 5. [src:mit-6006]
```

## The trap

Iterating capacity forward (`range(w, capacity + 1)`) in 1D 0/1 Knapsack silently turns the algorithm into unbounded knapsack by reusing the updated `dp[cap - w]` from the same item; for `w=2, v=3, cap=5`, forward iteration wrongly returns 6 from taking item 0 twice. In Python, also never initialize a 2D table with `[ [0] * (n + 1) ] * (m + 1)`, which makes every row alias the same list object. [src:mit-6006] [src:erickson-alg]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/algorithm-design-paradigms/classic-dp-patterns-knapsack-and-sequences/reverse-capacity-loop
  q: In the 1D space-optimized 0/1 Knapsack loop, why must `cap` iterate from `capacity` down to `w` instead of `w` up to `capacity`?
  a: Iterating downward reads `dp[cap - w]` from the previous item's row before it is overwritten, ensuring each item is used at most once.
  why: Iterating upward would read values already updated with the current item, allowing the same item to be selected multiple times.
  cite: mit-6006
- id: data-structures-and-algorithms/algorithm-design-paradigms/classic-dp-patterns-knapsack-and-sequences/pseudo-polynomial-knapsack
  q: Why does 0/1 Knapsack's O(n * W) DP algorithm not prove P = NP?
  a: Because `W` is exponential in the number of bits `log2(W)` required to write `W` in the input, making O(n * W) pseudo-polynomial rather than polynomial in input size.
  why: True polynomial time must be polynomial in the bit length of the encoded input, not the numerical magnitude of an integer parameter.
  cite: acm-cs2023
```
