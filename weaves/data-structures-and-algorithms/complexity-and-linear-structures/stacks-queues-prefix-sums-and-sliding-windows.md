---
id: f3c0d2c9-2f31-5d79-860f-5bda141dc601
slug: stacks-queues-prefix-sums-and-sliding-windows
title: Stacks, queues and sliding windows
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 1.3 Bags, Queues, and Stacks'
    url: https://algs4.cs.princeton.edu/13stacks/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sedgewick-stacks-slides
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 1.3 Bags, Queues, and Stacks (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/13StacksAndQueues.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Stack applications
  - id: psf-collections
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: collections.deque'
    url: https://docs.python.org/3.13/library/collections.html#collections.deque
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
  - id: psf-datastructures
    publisher: Python Software Foundation
    title: 'Python 3.13 Tutorial: Data Structures'
    url: https://docs.python.org/3.13/tutorial/datastructures.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
  - id: laaksonen-cph
    publisher: Antti Laaksonen (CSES)
    title: Competitive Programmer's Handbook
    url: https://cses.fi/book/book.pdf#page=87
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: "8 Amortized analysis"
  - id: usaco-prefix-sums
    publisher: USACO Guide
    title: Introduction to Prefix Sums
    url: https://usaco.guide/silver/prefix-sums
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: hirzel-sliding-windows
    publisher: DEBS 2017 (authors' copy)
    title: 'Tutorial: Sliding-Window Aggregation Algorithms (Hirzel, Schneider and Tangwongsan)'
    url: https://hirzels.com/martin/papers/debs17-tutorial.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "4.2 Subtract on Evict"
  - id: cornell-graph-traversals
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 22. Graph Traversals'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec22/
    accessed: "2026-12-24"
    license: All rights reserved
    section: BFS Traversals
  - id: pythonds-parentheses
    publisher: Open Book Project
    title: 'Problem Solving with Algorithms and Data Structures (Miller and Ranum): 3.6. Simple Balanced Parentheses'
    url: https://openbookproject.net/books/pythonds/BasicDS/SimpleBalancedParentheses.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: pythonds-symbols
    publisher: Open Book Project
    title: 'Problem Solving with Algorithms and Data Structures (Miller and Ranum): 3.7. Balanced Symbols (A General Case)'
    url: https://openbookproject.net/books/pythonds/BasicDS/BalancedSymbols%28AGeneralCase%29.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: cses-subarray-sums-ii
    publisher: CSES
    title: 'CSES Problem Set: Subarray Sums II'
    url: https://cses.fi/problemset/task/1661
    accessed: "2026-12-24"
    license: All rights reserved
  - id: usaco-subarray-sums-ii
    publisher: USACO Guide
    title: 'Solution: Subarray Sums II (CSES)'
    url: https://usaco.guide/problems/cses-1661-subarray-sums-ii/solution
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
---

# Stacks, queues and sliding windows

## In plain words

A stack enforces Last-In, First-Out (LIFO) order at one end, while a queue enforces First-In, First-Out (FIFO) order across opposite ends, and a deque supports O(1) operations at both ends. [src:sedgewick-algs4] [src:psf-collections] Prefix sums precompute running totals for O(1) range-sum queries, and a sliding window keeps the sum of a moving subarray up to date in O(n) time over the whole array. [src:usaco-prefix-sums] [src:laaksonen-cph]

Parsers in compilers use stacks, a round-robin scheduler can run on a deque, and breadth-first search takes its vertices from a queue. [src:sedgewick-stacks-slides] [src:psf-collections] [src:cornell-graph-traversals] Stream analytics summarizes its most recent data with sliding windows. [src:hirzel-sliding-windows]

## Picture

```quarry-visual
caption: LIFO stack pops the newest item while FIFO queue dequeues the oldest item [src:sedgewick-algs4]
alt: 'Left-to-right flow diagram splitting from Push/Enq into two paths: the LIFO path enters Stack top and pops the last item inserted; the FIFO path enters Queue and dequeues the first item inserted.'
drawing:
  kind: mermaid
  params:
    title: LIFO stack versus FIFO queue
    source: |-
      flowchart LR
        In([Push/Enq]) -->|LIFO| St[Stack top]
        St -->|pop| OutS([Last inserted])
        In -->|FIFO| Qu[Queue]
        Qu -->|popleft| OutQ([First inserted])
  alt: 'Left-to-right flow diagram splitting from Push/Enq into two paths: the LIFO path enters Stack top and pops the last item inserted; the FIFO path enters Queue and dequeues the first item inserted.'
```

![Left-to-right flow diagram splitting from Push/Enq into two paths: the LIFO path enters Stack top and pops the last item inserted; the FIFO path enters Queue and dequeues the first item inserted.](./assets/diagrams/stacks-queues-prefix-sums-and-sliding-windows-picture-1.svg)

## Why it works

Stacks naturally track nested scopes such as function calls and matching brackets because the most recently opened delimiter must close first. [src:sedgewick-stacks-slides] [src:pythonds-parentheses] Queues preserve arrival order for task buffers and level-by-level graph traversal; in Python, both `append` and `popleft` of a `collections.deque` run in O(1) time. [src:sedgewick-algs4] [src:cornell-graph-traversals] [src:psf-collections]

Prefix sums store `prefix[i]` as the sum of the first i elements (`prefix[0] = 0`), so the sum of `nums[l:r]` with `0 <= l <= r <= n` is `prefix[r] - prefix[l]` in O(1) time after an O(n) build. [src:usaco-prefix-sums] When a window of width k slides one step right, adding the entering element and subtracting the leaving element updates the sum in O(1) time instead of resumming k items. [src:hirzel-sliding-windows]

## The rule

Use a Python list as a stack with `append` and `pop`, and a `collections.deque` as a queue with `append` and `popleft`. [src:psf-datastructures] Build a prefix-sum array of length n + 1 for O(1) range sums. [src:usaco-prefix-sums] When a fixed-size window moves one step, add the value that enters and subtract the value that leaves. [src:hirzel-sliding-windows]

## How to do it

1. For bracket matching, push each opening delimiter onto a stack, reject any closing delimiter when the stack is empty or when `stack.pop()` does not match it, and reject the input if any opening delimiters remain on the stack at the end. [src:pythonds-symbols]
2. For FIFO queues in Python, import `deque` from `collections` and use `append` at the rear with `popleft` at the front. [src:psf-datastructures]
3. For range sums, precompute `prefix = [0]` and append `prefix[-1] + x` for each x; for `0 <= l <= r <= n`, the sum of `[l, r)` is `prefix[r] - prefix[l]`. [src:usaco-prefix-sums]
4. For a fixed-width sliding window of size k, check that `1 <= k <= n`, sum the first k elements once to initialize the window sum, then on each index i >= k add `nums[i]` and subtract `nums[i - k]`. [src:psf-collections] [src:hirzel-sliding-windows]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows/brackets-prefix-and-window
  title: Validate brackets, dequeue with deque, and slide a window
  code: "from collections import deque\n\ndef balanced(text):\n    pairs = {\")\": \"(\", \"]\": \"[\", \"}\": \"{\"}\n    stack = []\n    for ch in text:\n        if ch in \"([{\":\n            stack.append(ch)\n        elif ch in pairs:\n            if not stack or stack.pop() != pairs[ch]:\n                return False\n    return not stack\n\ndef max_window_sum(nums, k):\n    if not 1 <= k <= len(nums):\n        raise ValueError(\"k must be between 1 and len(nums)\")\n    window = sum(nums[:k])\n    best = window\n    for i in range(k, len(nums)):\n        window += nums[i] - nums[i - k]\n        if window > best:\n            best = window\n    return best\n\nq = deque([\"A\", \"B\"])\nq.append(\"C\")\nfirst = q.popleft()\nprint(balanced(\"([{}])\"), balanced(\"([)]\")) \nprint(first, list(q))\nprint(max_window_sum([4, 2, 7, 1, 5, 3], 3))\n"
  stdin: ""
  output: |
    True False
    A ['B', 'C']
    13
  text: The stack accepts `([{}])` because every closing bracket matches the top opener and rejects `([)]` on mismatch. `deque.popleft()` removes `'A'` in O(1) time, and `max_window_sum` scans all 3-element windows in one O(n) pass to find 13.
```

## Trace

```quarry-trace
caption: Sliding window of size k = 3 across [4, 2, 7, 1, 5, 3]
columns:
- Window
- Update
- Window sum
- Best
rows:
- cells:
  - '[4, 2, 7]'
  - initial sum
  - "13"
  - "13"
  text: Sum the first 3 elements once to initialize both window and best.
- cells:
  - '[2, 7, 1]'
  - "+1 - 4"
  - "10"
  - "13"
  text: Index 3 enters (1) and index 0 leaves (4); sum drops to 10 while best stays 13.
- cells:
  - '[7, 1, 5]'
  - "+5 - 2"
  - "13"
  - "13"
  text: Index 4 enters (5) and index 1 leaves (2); sum returns to 13.
- cells:
  - '[1, 5, 3]'
  - "+3 - 7"
  - "9"
  - "13"
  text: Index 5 enters (3) and index 2 leaves (7); final maximum window sum is 13.
```

## The trap

Do not use `list.pop(0)` for a queue that can grow large: removing index 0 shifts every remaining element, so emptying a queue of n items takes O(n^2) time instead of O(n). [src:psf-collections] [src:psf-datastructures] Also, the window that grows and shrinks toward a target sum is a method for arrays of positive numbers; where an array may hold negative ones, use prefix sums with a hash map instead. [src:laaksonen-cph] [src:cses-subarray-sums-ii] [src:usaco-subarray-sums-ii]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows/prefix-range-sum
  q: Given prefix sums `prefix = [0, 3, 8, 10, 17]` for `[3, 5, 2, 7]`, what is the sum of indices 1 through 3 inclusive (`[5, 2, 7]`) using `prefix`?
  a: "14, computed as `prefix[4] - prefix[1] = 17 - 3`."
  why: Because `prefix[r]` sums indices 0 through r - 1, subtracting `prefix[1]` removes element 0 and leaves indices 1, 2, and 3.
  cite: usaco-prefix-sums
- id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows/deque-vs-list-pop
  q: Why should a Python FIFO queue call `deque.popleft()` instead of `list.pop(0)`?
  a: '`deque.popleft()` runs in O(1) time, whereas `list.pop(0)` takes O(n) time.'
  why: A Python list must shift all remaining elements left when slot 0 is removed, while `collections.deque` updates a front pointer in constant time.
  cite: psf-collections
```
