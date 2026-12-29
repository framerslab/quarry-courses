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
  - id: morin-ods
    publisher: Athabasca University Press
    title: 'Open Data Structures: Stacks, Queues, and Deques'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Stacks and Queues'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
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
---

# Stacks, queues and sliding windows

## In plain words

A stack enforces Last-In, First-Out (LIFO) order at one end, while a queue enforces First-In, First-Out (FIFO) order across opposite ends, and a deque supports O(1) operations at both ends. Prefix sums precompute running totals for O(1) range-sum queries, and sliding windows maintain a moving subarray aggregate in linear O(n) time. [src:morin-ods] [src:psf-collections]

These four patterns appear everywhere in parsers, schedulers, breadth-first search, and stream analytics because they turn repeated linear rescans into constant-time updates. [src:sedgewick-algs4]

## Picture

```quarry-visual
caption: LIFO stack pops the newest item while FIFO queue dequeues the oldest item [src:sedgewick-algs4]
alt: 'Left-to-right flow diagram splitting from Push/Enq into two paths: the LIFO path enters Stack top and pops the Last out; the FIFO path enters Queue and dequeues the First out.'
drawing:
  kind: mermaid
  params:
    title: LIFO stack versus FIFO queue
    source: |-
      flowchart LR
        In([Push/Enq]) -->|LIFO| St[Stack top]
        St -->|pop| OutS([Last out])
        In -->|FIFO| Qu[Queue]
        Qu -->|popleft| OutQ([First out])
  alt: 'Left-to-right flow diagram splitting from Push/Enq into two paths: the LIFO path enters Stack top and pops the Last out; the FIFO path enters Queue and dequeues the First out.'
```

![Left-to-right flow diagram splitting from Push/Enq into two paths: the LIFO path enters Stack top and pops the Last out; the FIFO path enters Queue and dequeues the First out.](./assets/diagrams/stacks-queues-prefix-sums-and-sliding-windows-picture-1.svg)

## Why it works

Stacks naturally track nested scopes such as function calls and matching brackets because the most recently opened delimiter must close first. [src:sedgewick-algs4] Queues preserve arrival order for task buffers and level-by-level graph traversal; in Python, `collections.deque` implements a doubly linked block buffer so both `append` and `popleft` run in O(1) time. [src:psf-collections]

Prefix sums store `prefix[i]` as the sum of the first i elements (`prefix[0] = 0`), allowing any slice sum `nums[l:r]` to be computed as `prefix[r] - prefix[l]` in O(1) time after an O(n) build. When a window of width k slides one step right, adding the entering element and subtracting the leaving element updates the sum in O(1) time instead of resumming k items. [src:morin-ods]

## The rule

Use a Python list as a LIFO stack (`append` and `pop`), use `collections.deque` as a FIFO queue (`append` and `popleft`), build a length n + 1 prefix-sum array for O(1) range sums, and update a fixed-size sliding-window sum in O(1) per shift by subtracting the outgoing value and adding the incoming value. [src:psf-collections] [src:psf-datastructures]

## How to do it

1. For bracket matching, push each opening delimiter onto a stack, reject any closing delimiter when the stack is empty or when `stack.pop()` does not match it, and reject the input if any opening delimiters remain on the stack at the end. [src:sedgewick-algs4]
2. For FIFO queues in Python, import `deque` from `collections` and use `append` at the rear with `popleft` at the front. [src:psf-collections]
3. For range sums, precompute `prefix = [0]` and append `prefix[-1] + x` for each x; read sum of `[l, r)` as `prefix[r] - prefix[l]`. [src:morin-ods]
4. For a fixed-width sliding window of size k, sum the first k elements once to initialize the window sum, then on each index i >= k add `nums[i]` and subtract `nums[i - k]`. [src:morin-ods]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows/brackets-prefix-and-window
  title: Validate brackets, dequeue with deque, and slide a window
  code: "from collections import deque\n\ndef balanced(text):\n    pairs = {\")\": \"(\", \"]\": \"[\", \"}\": \"{\"}\n    stack = []\n    for ch in text:\n        if ch in \"([{\":\n            stack.append(ch)\n        elif ch in pairs:\n            if not stack or stack.pop() != pairs[ch]:\n                return False\n    return not stack\n\ndef max_window_sum(nums, k):\n    window = sum(nums[:k])\n    best = window\n    for i in range(k, len(nums)):\n        window += nums[i] - nums[i - k]\n        if window > best:\n            best = window\n    return best\n\nq = deque([\"A\", \"B\"])\nq.append(\"C\")\nfirst = q.popleft()\nprint(balanced(\"([{}])\"), balanced(\"([)]\")) \nprint(first, list(q))\nprint(max_window_sum([4, 2, 7, 1, 5, 3], 3))\n"
  stdin: ""
  output: |
    True False
    A ['B', 'C']
    13
  text: The stack accepts `([{}])` because every closing bracket matches the top opener and rejects `([)]` on mismatch. `deque.popleft()` removes `'A'` in O(1) time, and `max_window_sum` scans all 3-element windows in one O(n) pass to find 13. [src:psf-collections] [src:sedgewick-algs4]
```

## Trace

```quarry-trace
caption: Sliding window of size k = 3 across [4, 2, 7, 1, 5, 3] [src:morin-ods]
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
  text: Sum the first 3 elements once to initialize both window and best. [src:morin-ods]
- cells:
  - '[2, 7, 1]'
  - "+1 - 4"
  - "10"
  - "13"
  text: Index 3 enters (1) and index 0 leaves (4); sum drops to 10 while best stays 13. [src:morin-ods]
- cells:
  - '[7, 1, 5]'
  - "+5 - 2"
  - "13"
  - "13"
  text: Index 4 enters (5) and index 1 leaves (2); sum returns to 13. [src:morin-ods]
- cells:
  - '[1, 5, 3]'
  - "+3 - 7"
  - "9"
  - "13"
  text: Index 5 enters (3) and index 2 leaves (7); final maximum window sum is 13. [src:morin-ods]
```

## The trap

Never use `list.pop(0)` to implement a queue in Python: removing index 0 shifts every remaining element in O(n) time, turning an O(n) queue loop into O(n^2). Also avoid variable-size shrinking sliding windows when an array contains negative numbers, because shrinking no longer monotonically reduces the sum; use prefix sums with a hash map instead. [src:psf-collections] [src:psf-datastructures]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows/prefix-range-sum
  q: Given prefix sums `prefix = [0, 3, 8, 10, 17]` for `[3, 5, 2, 7]`, what is the sum of indices 1 through 3 inclusive (`[5, 2, 7]`) using `prefix`?
  a: "14, computed as `prefix[4] - prefix[1] = 17 - 3`."
  why: Because `prefix[r]` sums indices 0 through r - 1, subtracting `prefix[1]` removes element 0 and leaves indices 1, 2, and 3.
  cite: morin-ods
- id: data-structures-and-algorithms/complexity-and-linear-structures/stacks-queues-prefix-sums-and-sliding-windows/deque-vs-list-pop
  q: Why should a Python FIFO queue call `deque.popleft()` instead of `list.pop(0)`?
  a: '`deque.popleft()` runs in O(1) time, whereas `list.pop(0)` takes O(n) time.'
  why: A Python list must shift all remaining elements left when slot 0 is removed, while `collections.deque` updates a front pointer in constant time.
  cite: psf-collections
```
