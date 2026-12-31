---
id: ed090bef-2bbb-59f8-a117-be7ee6730938
slug: dynamic-programming-memoization-and-tabulation
title: 'Dynamic programming: memo and tables'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/algorithm-design-paradigms/dynamic-programming-memoization-and-tabulation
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
    title: 'Algorithms, Chapter 3: Dynamic Programming'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/book/03-dynprog.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Lecture 15, Recursive Algorithms"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/9eb3e9a51a7b5b60b0f67c2277f8b0ee_MIT6_006S20_lec15.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: psf-functools
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: functools.lru_cache'
    url: https://docs.python.org/3.13/library/functools.html#functools.lru_cache
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
  - id: laaksonen-cph
    publisher: Antti Laaksonen (CSES)
    title: Competitive Programmer's Handbook
    url: https://cses.fi/book/book.pdf#page=75
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: 'Chapter 7: Dynamic programming'
  - id: dasgupta-algorithms
    publisher: University of California, Berkeley
    title: 'Algorithms (Dasgupta, Papadimitriou and Vazirani), Chapter 6: Dynamic programming'
    url: https://people.eecs.berkeley.edu/~vazirani/algorithms/chap6.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "6.4 Knapsack"
  - id: mit-lecture-18
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Lecture 18, Pseudopolynomial"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/mit6_006s20_lec18.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: cp-algorithms-dp
    publisher: Algorithms for Competitive Programming
    title: Introduction to Dynamic Programming
    url: https://cp-algorithms.com/dynamic_programming/intro-to-dp.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: codepath-house-robber
    publisher: CodePath
    title: 'CodePath Computer Science Guides: House Robber'
    url: https://guides.codepath.org/compsci/House-Robber
    accessed: "2026-12-24"
    license: All rights reserved
  - id: dai-value-iteration
    publisher: Journal of Artificial Intelligence Research
    title: Topological Value Iteration Algorithms (Dai, Mausam, Weld and Goldsmith, 2011)
    url: https://arxiv.org/pdf/1401.3910
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cpython-recursion-limit
    publisher: Python Software Foundation
    title: 'CPython 3.13 source: Include/internal/pycore_ceval.h'
    url: https://github.com/python/cpython/blob/3.13/Include/internal/pycore_ceval.h
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: psf-exceptions
    publisher: Python Software Foundation
    title: 'Python 3.13 documentation: Built-in Exceptions, RecursionError'
    url: https://docs.python.org/3.13/builtins/exceptions.html#RecursionError
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
---

# Dynamic programming: memo and tables

## In plain words

Dynamic programming (DP) solves counting and optimization problems whose answer is built from smaller subproblems that come up again and again (overlapping subproblems): it computes each distinct state once and stores its answer. An optimization problem also needs optimal substructure. [src:mit-6006] [src:laaksonen-cph] Top-down memoization caches recursive calls on demand, whereas bottom-up tabulation fills a table iteratively in topological dependency order, collapsing exponential search trees into tables bounded by the number of distinct subproblem states (polynomial in input size for sequence problems like Edit Distance, or pseudo-polynomial when a state axis is a numeric target like `amount` or capacity `W`). [src:mit-6006] [src:dasgupta-algorithms] [src:mit-lecture-18]

For DP recurrences with acyclic dependencies, computing the table corresponds to a shortest-path or aggregation pass over a directed acyclic graph (DAG) of subproblem states. [src:mit-6006] [src:mit-lecture-18]

## Picture

```quarry-visual
caption: 'DP state DAG: intermediate states like [0,1] and [1,1] lie on multiple paths and are computed once'
alt: Left-to-right directed acyclic graph of subproblem states showing upstream states feeding into shared downstream states.
text: State [0,0] feeds [0,1] and [1,0]; [0,1] feeds both [0,2] and [1,1], [1,0] also feeds [1,1], and both [0,2] and [1,1] feed the final sink state [1,2], so intermediate shared states are computed once instead of along every path.
drawing:
  kind: mermaid
  params:
    title: Overlapping subproblems DP DAG
    source: |-
      flowchart LR
        A00[0,0] --> A01[0,1]
        A00 --> A10[1,0]
        A01 --> A02[0,2]
        A01 --> A11[1,1]
        A10 --> A11
        A02 --> A12[1,2]
        A11 --> A12
  alt: Left-to-right directed acyclic graph of subproblem states showing upstream states feeding into shared downstream states.
```

![Left-to-right directed acyclic graph of subproblem states showing upstream states feeding into shared downstream states.](./assets/diagrams/dynamic-programming-memoization-and-tabulation-picture-1.svg)

## Why it works

A naive recursive solution for coin change or Fibonacci can make exponentially many calls, because separate branches reach the same smaller inputs again and again. [src:erickson-alg] [src:laaksonen-cph] Caching each state's result on first computation, in a cache that drops nothing, turns every repeated recursive call into a cache lookup, so each unique state (such as `rem` from `0` to `amount` in minimum coin change) is evaluated at most once instead of once per path through the call tree. [src:cp-algorithms-dp] [src:laaksonen-cph]

Top-down memoization (`@lru_cache` or a dict) computes only reachable states and keeps the natural recursive structure, [src:psf-functools] [src:dasgupta-algorithms] while bottom-up tabulation removes recursion-stack overhead and, when later states need only a few recent ones, allows rolling variables (for instance, keeping only the previous two values in Fibonacci or House Robber to drop auxiliary space from O(n) to O(1)). [src:dasgupta-algorithms] [src:cp-algorithms-dp] [src:codepath-house-robber]

## The rule

For a recurrence without cycles, define the state, the base cases, the transition, and an order that computes smaller states first. [src:mit-6006] A recurrence with cycles needs another method, such as value iteration. [src:dai-value-iteration] Total time is at most the number of distinct states times the largest work per state. [src:mit-6006]

## How to do it

1. Define `dp[state]` in one plain sentence specifying exactly what optimal value or count it represents. [src:mit-6006]
2. Fill base cases (such as `dp[0] = 0`) and initialize unreachable minimization states to a sentinel larger than any valid answer (such as `amount + 1` or `float('inf')`). [src:laaksonen-cph]
3. Write the recurrence expressing `dp[state]` in terms of strictly smaller subproblem states, and confirm the dependency graph is acyclic before using memoization or a single-pass table. [src:mit-6006]
4. Choose an acyclic evaluation order: top-down memoization with `@lru_cache(maxsize=None)` or a bottom-up `for` loop filling smaller states before larger ones. [src:psf-functools] [src:mit-6006]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/algorithm-design-paradigms/dynamic-programming-memoization-and-tabulation/coin-change-memo-and-table
  title: Solve minimum coin change top-down and bottom-up
  code: |
    from functools import lru_cache

    def min_coins_memo(coins, amount):
        @lru_cache(maxsize=None)
        def solve(rem):
            if rem == 0:
                return 0
            best = float("inf")
            for c in coins:
                if c <= rem:
                    best = min(best, 1 + solve(rem - c))
            return best
        ans = solve(amount)
        return -1 if ans == float("inf") else ans

    def min_coins_table(coins, amount):
        dp = [amount + 1] * (amount + 1)
        dp[0] = 0
        for a in range(1, amount + 1):
            for c in coins:
                if c <= a and dp[a - c] + 1 < dp[a]:
                    dp[a] = dp[a - c] + 1
        return dp

    dp = min_coins_table((1, 3, 4), 6)
    print(min_coins_memo((1, 3, 4), 6))
    print(dp)
  stdin: ""
  output: "2\n[0, 1, 2, 1, 1, 2, 2]\n"
  text: Both memoization and tabulation find the optimal 2-coin solution (`3 + 3 = 6`) for coins `(1, 3, 4)`, where greedy failed with 3 coins. Each of the 7 states evaluates at most 3 coin transitions in O(amount * len(coins)) time.
```

## Trace

```quarry-trace
caption: Bottom-up DP table filling for coins (1, 3, 4) up to amount 6
columns:
- Amount a
- Candidate transitions
- dp[a]
- Coins used
rows:
- cells:
  - "0"
  - base case
  - "0"
  - none
  text: Zero coins are needed to make amount 0.
- cells:
  - "1, 2"
  - "1 + dp[a - 1]"
  - "1, 2"
  - (1), (1+1)
  text: Only coin 1 fits for amounts 1 and 2.
- cells:
  - "3"
  - min(1+dp[2], 1+dp[0])
  - "1"
  - (3)
  text: Single coin 3 beats three 1-coins.
- cells:
  - "4"
  - min(1+dp[3], 1+dp[1], 1+dp[0])
  - "1"
  - (4)
  text: Single coin 4 beats 3+1 or 1+3.
- cells:
  - "5"
  - min(1+dp[4], 1+dp[2], 1+dp[1])
  - "2"
  - (4+1)
  text: Taking coin 1 from 5 leaves 4 (1 + dp[4] = 2), and taking coin 4 from 5 leaves 1 (1 + dp[1] = 2), giving 2 coins.
- cells:
  - "6"
  - min(1+dp[5]=3, 1+dp[3]=2, 1+dp[2]=3)
  - "2"
  - (3+3)
  text: Transitioning via coin 3 reuses dp[3] = 1 to reach optimal answer 2.
```

## The trap

Python's default recursion limit is around 1,000 frames, so deep top-down memoization (`amount = 5000` with a coin of 1) can crash with `RecursionError`; a bottom-up table needs no recursion. [src:cpython-recursion-limit] [src:psf-exceptions] Also ensure every argument of a function under `@lru_cache` is hashable (pass a `tuple` of coins, not a `list`) and never let a memoized or single-pass table recurrence depend on itself in a cycle (a cyclic recurrence needs another method, such as value iteration). [src:psf-functools] [src:mit-6006] [src:dai-value-iteration]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/algorithm-design-paradigms/dynamic-programming-memoization-and-tabulation/dp-time-formula
  q: A DP table has `amount + 1` states, and each state checks `k` coin denominations in O(1) each. What is the total running time?
  a: O((amount + 1) * k) time, which simplifies to O(amount * k) for positive amounts.
  why: Every state is solved once with O(k) work per state, so multiplying `amount + 1` states by O(k) gives O((amount + 1) * k), or O(amount * k) for positive amounts.
  cite: mit-6006
- id: data-structures-and-algorithms/algorithm-design-paradigms/dynamic-programming-memoization-and-tabulation/memo-vs-tabulation
  q: When is bottom-up tabulation preferred over top-down memoization?
  a: When recursion depth risks overflowing the call stack or when rolling variables can cut the auxiliary space.
  why: Iterative tabulation fills states in dependency order using a loop rather than recursion stack frames, and an optional rolling-variable optimization can discard older states once later transitions no longer read them (whereas a full table, such as the coin-change example above, retains every entry).
  cite: erickson-alg
```
