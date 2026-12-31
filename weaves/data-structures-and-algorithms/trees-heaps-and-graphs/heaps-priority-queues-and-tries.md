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
    title: 'Open Data Structures (in pseudocode), 11.1.3: Heap-sort'
    url: https://opendatastructures.org/ods-python.pdf#page=237
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
  - id: psf-heapq
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference: heapq'
    url: https://docs.python.org/3.13/library/heapq.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 2.4 Priority Queues (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/24PriorityQueues.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cornell-heaps
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 18. Heaps and Priority Queues'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec18/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: opendsa-heaps
    publisher: OpenDSA Project
    title: 'CS3 Data Structures & Algorithms, 7.17: Heaps and Priority Queues'
    url: https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/Heaps.html
    accessed: "2026-12-24"
    license: MIT License
  - id: mit-binary-heaps
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Lecture 8: Binary Heaps"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/40d4851e550507ca14dc778b9b2266cc_MIT6_006S20_lec8.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: mit-recitation-8
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 8 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/701c2f339890cbf9c0c2a3495d007f26_MIT6_006S20_r08.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Exercises
  - id: cpython-heapq
    publisher: Python Software Foundation
    title: 'CPython 3.13 source: Lib/heapq.py, with its algorithm notes for nlargest'
    url: https://raw.githubusercontent.com/python/cpython/3.13/Lib/heapq.py
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: python-cheat-sheet
    publisher: Python Cheat Sheet (pythonsheets.com)
    title: 'Heap: Implement Max Heap'
    url: https://www.pythonsheets.com/notes/basic/python-heap.html
    accessed: "2026-12-24"
    license: MIT License
    section: Implement Max Heap
  - id: washington-heaps
    publisher: University of Washington
    title: 'CSE 373 lecture 14: Heap Percolations (lecture slides)'
    url: https://courses.cs.washington.edu/courses/cse373/21sp/lectures/lecture14.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: waterloo-tries
    publisher: University of Waterloo
    title: 'CS 240 Module 6: Dictionaries for special keys (lecture slides)'
    url: https://student.cs.uwaterloo.ca/~cs240/w25/modules/class_module06.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Tries
  - id: stanford-tries
    publisher: Stanford University
    title: 'CS 106X Lecture 28: Beyond BSTs (lecture slides)'
    url: https://web.stanford.edu/class/archive/cs/cs106x/cs106x.1162/lectures/28-BeyondBSTs.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Tries
  - id: chicago-tries
    publisher: University of Chicago
    title: 'CMSC 12200 Programming Assignment 1: An Auto-Completing Keyboard using Tries'
    url: https://classes.cs.uchicago.edu/archive/2018/winter/12200-1/pa/pa1/index.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'A better data structure: Tries'
  - id: penn-tries
    publisher: University of Pennsylvania
    title: 'CIS 1920 Homework 1: Tries'
    url: https://www.cis.upenn.edu/~cis1920/tliu/s23/hws/hw1.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: Tries in Python
  - id: sedgewick-tries
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 5.2 Tries (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/52Tries.pdf
    accessed: "2026-12-24"
    license: All rights reserved
---

# Binary heaps, priority queues and tries

## In plain words

A binary heap implements a priority queue inside a compact array, offering O(1) peek at the minimum (or maximum), O(log n) push and pop, and O(n) bottom-up heapify. [src:cornell-heaps] [src:morin-ods] A trie (prefix tree) stores strings character by character along shared root-to-node paths, so inserting a string of length L, or asking whether any stored string starts with it, takes O(L) steps regardless of dictionary size. [src:waterloo-tries] [src:stanford-tries]

Heaps power top-k streaming queries, event schedulers, and Dijkstra's algorithm, while tries power autocomplete and prefix routing. [src:sedgewick-algs4] [src:psf-heapq] [src:sedgewick-tries]

## Picture

```quarry-visual
caption: Min-heap stored as array [2, 5, 7, 9, 8], with nodes labeled by array index and key
alt: Top-down diagram of a complete binary min-heap tree showing each node labeled with its array index and key, with every parent key less than or equal to its children.
text: Root [0] 2 connects to children [1] 5 and [2] 7, and [1] 5 connects to [3] 9 and [4] 8, matching the array [2, 5, 7, 9, 8].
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

Because a binary heap is a complete binary tree filled level by level from left to right, it needs zero child pointers: for index i in a 0-based array, `parent = (i - 1) // 2` (for non-root `i > 0`), `left = 2 * i + 1`, and `right = 2 * i + 2`. [src:cornell-heaps] [src:mit-binary-heaps] Pushing appends at the end and sifts up at most log2(n) levels; popping swaps the root with the last element, removes the old root from the end, and sifts the new root down at most log2(n) levels. [src:cornell-heaps] [src:mit-binary-heaps] Building a heap bottom-up, as `heapq.heapify` does, sifts down every node that has a child, children before their parents; since at least half the nodes are leaves (0 swaps) and most internal nodes sit near the bottom, total work sums to O(n), not O(n log n). [src:morin-ods] [src:cpython-heapq]

For the k largest values in a stream of n items (k at least 1), a min-heap keeps the best k seen so far. Its root is the smallest of them, so one comparison with `heap[0]` tells whether a new item belongs, and a replacement costs O(log k). The whole stream takes O(n log k) time (O(n) when k is 1) and O(k) memory. [src:sedgewick-algs4] [src:cpython-heapq] A trie shares common prefixes in nested dictionaries with an end-of-word marker, answering `starts_with(prefix)` in O(len(prefix)) time without scanning unrelated words. [src:penn-tries] [src:waterloo-tries] [src:chicago-tries]

## The rule

In a 0-based min-heap array, every parent is at most each of its children: `a[(i - 1) // 2] <= a[i]` for every index i from 1 up. [src:psf-heapq] Peek takes O(1), push and pop take O(log n), and `heapify` takes O(n). [src:cornell-heaps] In a trie, each edge holds one character, so a lookup or a prefix query takes O(L) steps for length L. [src:waterloo-tries] [src:chicago-tries]

## How to do it

1. Use Python's `heapq` module (`heappush`, `heappop`, `heapreplace`, `heapify`) for min-heaps; when you need a max-heap, negate numeric keys, or push tuples `(-prio, count, item)` in which a running count breaks ties between equal priorities. [src:psf-heapq] [src:python-cheat-sheet]
2. To keep the top k largest items in a stream, push the first k items into a min-heap until `len(heap) == k`; once full, `heap[0]` is the cutoff threshold, so replace it with `heapreplace` only when an incoming item is strictly larger than `heap[0]`. [src:cpython-heapq] [src:psf-heapq]
3. Build a trie using nested dicts where each node maps characters to child dicts and stores an end marker at completed words. Use a marker that cannot be one of the characters, such as the longer string `"<end>"`. [src:penn-tries] [src:waterloo-tries]
4. Distinguish `starts_with(prefix)` (the trie holds at least one word and walking every character succeeds) from `search(word)` (walking succeeds AND the end marker is in the node). [src:chicago-tries]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries/heap-top-k-and-trie
  title: Select top-k values with heapq and query prefixes with a Trie
  code: |
    import heapq

    def top_k_largest(nums, k):
        if k < 1:
            return []
        heap = []
        for x in nums:
            if len(heap) < k:
                heapq.heappush(heap, x)
            elif x > heap[0]:
                heapq.heapreplace(heap, x)
        return sorted(heap, reverse=True)

    class Trie:
        END = "<end>"

        def __init__(self):
            self.root = {}

        def insert(self, word):
            node = self.root
            for ch in word:
                node = node.setdefault(ch, {})
            node[self.END] = True

        def starts_with(self, prefix):
            node = self.root
            for ch in prefix:
                if ch not in node:
                    return False
                node = node[ch]
            return bool(node)  # False only in an empty trie

    print(top_k_largest([5, 1, 9, 3, 7, 2, 8], 3))
    trie = Trie()
    for word in ("cat", "car", "dog"):
        trie.insert(word)
    print(trie.starts_with("ca"), trie.starts_with("do"), trie.starts_with("da"))
  stdin: ""
  output: |
    [9, 8, 7]
    True True False
  text: '`top_k_largest` holds at most three elements in its min-heap at once. Once the heap is full, it evicts the smallest whenever a larger element arrives, returning `[9, 8, 7]`. The marker `"<end>"` has more than one character, so no letter of a word can equal it. The trie shares the `c -> a` branch between `cat` and `car`, answering three prefix queries in O(L) steps each.'
```

## Trace

```quarry-trace
caption: Size-3 min-heap state during top_k_largest([5, 1, 9, 3, 7, 2, 8], 3)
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
  text: Heap fills to capacity k = 3; root holds the smallest of the three (1).
- cells:
  - "3"
  - "3 > 1: heapreplace"
  - "3"
  - '[3, 5, 9]'
  text: Evicts 1 and sifts 3 into the root in O(log k).
- cells:
  - "7"
  - "7 > 3: heapreplace"
  - "5"
  - '[5, 7, 9]'
  text: Evicts 3; 5 becomes the new root cutoff.
- cells:
  - "2"
  - "2 <= 5: ignore"
  - "5"
  - '[5, 7, 9]'
  text: Smaller than heap[0], so skipped in O(1).
- cells:
  - "8"
  - "8 > 5: heapreplace"
  - "7"
  - '[7, 8, 9]'
  text: Evicts 5, leaving the top 3 elements {7, 8, 9}.
```

## The trap

Do not count on a binary heap array being fully sorted: only parent-to-child order is guaranteed, and siblings can come in either order. [src:opendsa-heaps] Finding an arbitrary element takes a linear scan of the array, and finding the minimum of a max-heap means searching its leaves, at least half of the array, which is linear too. [src:washington-heaps] [src:mit-recitation-8] In a trie, a `search` that follows the path but skips the check for the end-of-word marker falsely reports that `"ca"` was inserted when only `"cat"` exists. [src:chicago-tries] [src:sedgewick-tries]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries/heapify-linear-time
  q: What is the worst-case time complexity of converting an unsorted n-element array into a binary heap using bottom-up `heapify`?
  a: O(n) time.
  why: At least half of the nodes are leaves and need no swaps, about a quarter sift down at most 1 level, about an eighth at most 2, and so on. The total stays below 2n swaps.
  cite: morin-ods
- id: data-structures-and-algorithms/trees-heaps-and-graphs/heaps-priority-queues-and-tries/heap-child-indices
  q: In a 0-based binary heap array, what are the array indices of the left and right children of node index 3?
  a: Left child at index 7 (`2 * 3 + 1`) and right child at index 8 (`2 * 3 + 2`), when those indices exist within the heap.
  why: In 0-based complete binary tree indexing, children of index i sit at `2i + 1` and `2i + 2` whenever those positions are less than the heap length.
  cite: psf-heapq
```
