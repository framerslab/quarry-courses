---
id: f607ab38-e8d0-5242-b857-cb978ed30887
slug: heaps-priority-queues-and-tries
title: Binary heaps, priority queues and tries
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries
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
    title: 'Open Data Structures: Binary Heaps'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: psf-heapq
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: heapq'
    url: https://docs.python.org/3.13/library/heapq.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Priority Queues and Tries'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
---

# Binary heaps, priority queues and tries

## In plain words

A binary heap implements a priority queue inside a compact array, offering O(1) peek at the minimum (or maximum), O(log n) push and pop, and O(n) bottom-up heapify. A trie (prefix tree) stores strings character by character along shared root-to-node paths, supporting O(L) insertion and prefix queries for a string of length L regardless of dictionary size. [src:morin-ods] [src:psf-heapq]

Heaps power top-k streaming queries, event schedulers, and Dijkstra's algorithm, while tries power autocomplete and prefix routing. [src:sedgewick-algs4]

## Picture

```quarry-visual
caption: Min-heap stored as array [2, 5, 7, 9, 8], with nodes labeled by array index and key [src:morin-ods]
alt: Top-down diagram of a complete binary min-heap tree showing each node labeled with its array index and key, with every parent key less than or equal to its children.
text: Root [0] 2 connects to children [1] 5 and [2] 7, and [1] 5 connects to [3] 9 and [4] 8, matching the array [2, 5, 7, 9, 8]. [src:morin-ods]
drawing:
  kind: mermaid
  params:
    title: Min-heap array [2, 5, 7, 9, 8]
    source: |-
      flowchart TD
        H0["[0] 2"] --> H1["[1] 5"]
        H0 --> H2["[2] 7"]
        H1 --> H3["[3] 9"]
        H1 --> H4["[4] 8"]
  alt: Top-down diagram of a complete binary min-heap tree showing each node labeled with its array index and key, with every parent key less than or equal to its children.
```

![Top-down diagram of a complete binary min-heap tree showing each node labeled with its array index and key, with every parent key less than or equal to its children.](./assets/diagrams/heaps-priority-queues-and-tries-picture-1.svg)

## Why it works

Because a binary heap is a complete binary tree filled level by level from left to right, it needs zero child pointers: for index i in a 0-based array, `parent = (i - 1) // 2` (for non-root `i > 0`), `left = 2 * i + 1`, and `right = 2 * i + 2`. [src:psf-heapq] Pushing appends at the end and sifts up at most log2(n) levels; popping swaps the root with the last element and sifts down at most log2(n) levels. Building a heap bottom-up via `heapq.heapify` sifts down from `n // 2 - 1` to `0`; since half the nodes are leaves (0 swaps) and most internal nodes sit near the bottom, total work sums to O(n), not O(n log n). [src:morin-ods]

For finding the k largest values in a stream of n items, push the first k items into a min-heap; once the heap reaches size k, ignore any incoming item less than or equal to `heap[0]` and replace `heap[0]` only when the incoming value is strictly larger, running in O(n log k) time and O(k) memory. A trie shares common prefixes in nested dictionaries with an end-of-word marker (`"#"`), answering `starts_with(prefix)` in O(len(prefix)) time without scanning unrelated words. [src:sedgewick-algs4]

## The rule

In a 0-based min-heap array of length n, every non-root node at index i (`1 <= i < n`) satisfies `a[(i - 1) // 2] <= a[i]`, giving O(1) peek, O(log n) push/pop, and O(n) `heapify`. In a trie, each edge is labeled with one character so lookup and prefix search take O(L) time in key length L. [src:psf-heapq] [src:morin-ods]

## How to do it

1. Use Python's `heapq` module (`heappush`, `heappop`, `heapreplace`, `heapify`) for min-heaps; negate numeric keys (or wrap priority tuples `(-prio, item)`) when you need a max-heap. [src:psf-heapq]
2. To keep the top k largest items in a stream, push the first k items into a min-heap until `len(heap) == k`; once full, `heap[0]` is the cutoff threshold, so replace it with `heapreplace` only when an incoming item is strictly larger than `heap[0]`. [src:psf-heapq]
3. Build a trie using nested dicts where each node maps characters to child dicts and stores a sentinel key like `"#": True` at completed words. [src:sedgewick-algs4]
4. Distinguish `starts_with(prefix)` (walking every character succeeds) from `search(word)` (walking succeeds AND `"#" in node`). [src:sedgewick-algs4]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries/heap-top-k-and-trie
  title: Select top-k values with heapq and query prefixes with a Trie
  code: |
    import heapq

    def top_k_largest(nums, k):
        heap = []
        for x in nums:
            if len(heap) < k:
                heapq.heappush(heap, x)
            elif x > heap[0]:
                heapq.heapreplace(heap, x)
        return sorted(heap, reverse=True)

    class Trie:
        def __init__(self):
            self.root = {}

        def insert(self, word):
            node = self.root
            for ch in word:
                node = node.setdefault(ch, {})
            node["#"] = True

        def starts_with(self, prefix):
            node = self.root
            for ch in prefix:
                if ch not in node:
                    return False
                node = node[ch]
            return True

    print(top_k_largest([5, 1, 9, 3, 7, 2, 8], 3))
    trie = Trie()
    for word in ("cat", "car", "dog"):
        trie.insert(word)
    print(trie.starts_with("ca"), trie.starts_with("do"), trie.starts_with("da"))
  stdin: ""
  output: |
    [9, 8, 7]
    True True False
  text: '`top_k_largest` holds at most three elements in its min-heap at once, evicting the smallest whenever a larger element arrives and returning `[9, 8, 7]`. The trie shares the `c -> a` branch between `cat` and `car`, answering three prefix queries in O(L) steps each. [src:psf-heapq] [src:sedgewick-algs4]'
```

## Trace

```quarry-trace
caption: Size-3 min-heap state during top_k_largest([5, 1, 9, 3, 7, 2, 8], 3) [src:psf-heapq]
columns:
- Incoming x
- Action
- Min heap[0]
- Heap elements
rows:
- cells:
  - "5, 1, 9"
  - push first 3
  - "1"
  - '[1, 5, 9]'
  text: Heap fills to capacity k = 3; root holds the smallest of the three (1). [src:psf-heapq]
- cells:
  - "3"
  - "3 > 1: heapreplace"
  - "3"
  - '[3, 5, 9]'
  text: Evicts 1 and sifts 3 into the root in O(log k). [src:psf-heapq]
- cells:
  - "7"
  - "7 > 3: heapreplace"
  - "5"
  - '[5, 7, 9]'
  text: Evicts 3; 5 becomes the new root cutoff. [src:psf-heapq]
- cells:
  - "2"
  - "2 <= 5: ignore"
  - "5"
  - '[5, 7, 9]'
  text: Smaller than heap[0], so skipped in O(1). [src:psf-heapq]
- cells:
  - "8"
  - "8 > 5: heapreplace"
  - "7"
  - '[7, 8, 9]'
  text: Evicts 5, leaving the top 3 elements {7, 8, 9}. [src:psf-heapq]
```

## The trap

Do not assume a binary heap array is fully sorted: only parent-to-child order holds, so searching for an arbitrary element or finding the maximum in a min-heap still takes O(n) time. In a trie, forgetting the end-of-word sentinel (`"#"`) causes `search("ca")` to falsely report that `"ca"` was inserted when only `"cat"` exists. [src:morin-ods] [src:sedgewick-algs4]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries/heapify-linear-time
  q: What is the worst-case time complexity of converting an unsorted n-element array into a binary heap using bottom-up `heapify`?
  a: O(n) time.
  why: Half of the nodes are leaves requiring zero swaps, a quarter sift at most 1 level, and the weighted sum of sift distances converges to fewer than 2n operations.
  cite: morin-ods
- id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries/heap-child-indices
  q: In a 0-based binary heap array, what are the array indices of the left and right children of node index 3?
  a: Left child at index 7 (`2 * 3 + 1`) and right child at index 8 (`2 * 3 + 2`), when those indices exist within the heap.
  why: In 0-based complete binary tree indexing, children of index i sit at `2i + 1` and `2i + 2` whenever those positions are less than the heap length.
  cite: psf-heapq
```
