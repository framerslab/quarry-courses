---
id: "8d20a697-bf78-5867-9343-8eaa4b793c43"
slug: dynamic-arrays-linked-lists-and-two-pointers
title: Arrays, linked lists and two pointers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/complexity-and-linear-structures/dynamic-arrays-linked-lists-and-two-pointers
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
    title: 'Open Data Structures: Linked Lists and Array Lists'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Bags, Queues, and Stacks'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
  - id: psf-timecomplexity
    publisher: Python Software Foundation
    title: 'Python Wiki: TimeComplexity'
    url: https://wiki.python.org/moin/TimeComplexity
    accessed: "2026-12-09"
  - id: acm-cs2023
    publisher: ACM / IEEE-CS / AAAI
    title: 'Computer Science Curricula 2023: Algorithmic Foundations'
    url: https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm
    accessed: "2026-12-09"
---

# Arrays, linked lists and two pointers

## In plain words

A dynamic array stores items in contiguous memory slots for O(1) indexed lookup and O(1) amortized end appends, whereas a linked list connects heap-allocated nodes by pointers for O(1) insertion or removal at a known node. The two-pointer technique walks two indices across a linear sequence in one pass, replacing nested loops with O(n) scans. [src:morin-ods] [src:psf-timecomplexity]

Choosing between contiguous storage and linked nodes depends on whether you index by position or splice near the front and middle. Meanwhile, two-pointer scans turn sorted pair search, partitioning, and in-place reversal into linear work with O(1) extra space. [src:sedgewick-algs4]

## Picture

```quarry-visual
caption: Singly linked list nodes linked by next references from Head [src:morin-ods]
alt: Left-to-right diagram of a singly linked list where Head points to the first node and each node links via a next arrow to the following node.
text: Head points to Node 10, whose next pointer links to Node 20, whose next pointer links to Node 30. [src:morin-ods]
drawing:
  kind: mermaid
  params:
    title: Singly linked list pointer chain
    source: |-
      flowchart LR
        H([Head]) --> N1[Node 10]
        N1 -->|next| N2[Node 20]
        N2 -->|next| N3[Node 30]
  alt: Left-to-right diagram of a singly linked list where Head points to the first node and each node links via a next arrow to the following node.
```

![Left-to-right diagram of a singly linked list where Head points to the first node and each node links via a next arrow to the following node.](./assets/diagrams/dynamic-arrays-linked-lists-and-two-pointers-picture-1.svg)

## Why it works

Contiguous arrays compute the address of index i directly as base + i * slot_size in O(1) time and benefit from CPU cache locality, but inserting or deleting at index 0 shifts all n elements in O(n) time. [src:morin-ods] Linked lists avoid shifting by rewiring one or two pointers (in singly or doubly linked form), yet reaching index i requires walking i links in O(n) time. [src:sedgewick-algs4]

On a sorted array, opposite-end two pointers start at index 0 and n - 1: if the pair sum is too small, advancing the left pointer strictly increases the sum; if too large, retreating the right pointer strictly decreases it, eliminating an entire row or column of candidate pairs on every step. Even low-level flags like testing parity (`n & 1`) work in O(1) bit time alongside pointer loops. [src:acm-cs2023]

## The rule

Use a dynamic array (Python list) for O(1) random access and amortized O(1) end appends, and a linked list when splicing at known node references without shifting. On sorted or linear sequences, move two pointers monotonically so each monotone pointer crosses each element at most once; together the two pointers make O(n) moves using O(1) extra space. [src:morin-ods] [src:psf-timecomplexity]

## How to do it

1. In a singly linked list, save curr.nxt before overwriting curr.nxt so you never orphan the remaining chain. [src:morin-ods]
2. Use a dummy sentinel head node whenever an operation might insert or delete at the front of a linked list. [src:sedgewick-algs4]
3. For opposite-end two pointers on a sorted list, initialize left = 0 and right = len(nums) - 1; when the sum is below the target advance left by 1, and when the sum is above the target retreat right by 1. [src:acm-cs2023]
4. For fast-and-slow pointers on a linked list, advance slow by 1 node and fast by 2 nodes to find the midpoint or detect a cycle in O(1) space. [src:sedgewick-algs4]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/complexity-and-linear-structures/dynamic-arrays-linked-lists-and-two-pointers/linked-list-and-two-pointers
  title: Reverse a singly linked list and find a sorted pair sum
  code: |
    class Node:
        def __init__(self, value, nxt=None):
            self.value = value
            self.nxt = nxt

    def reverse_list(head):
        prev = None
        curr = head
        while curr is not None:
            nxt = curr.nxt
            curr.nxt = prev
            prev = curr
            curr = nxt
        return prev

    def has_pair_sum(nums, target):
        left, right = 0, len(nums) - 1
        while left < right:
            total = nums[left] + nums[right]
            if total == target:
                return (nums[left], nums[right])
            if total < target:
                left += 1
            else:
                right -= 1
        return None

    head = Node(10, Node(20, Node(30)))
    rev = reverse_list(head)
    out = []
    while rev is not None:
        out.append(rev.value)
        rev = rev.nxt
    print(out)
    print(has_pair_sum([2, 5, 7, 11, 15], 18))
  stdin: ""
  output: |
    [30, 20, 10]
    (7, 11)
  text: reverse_list rewires each next reference in one O(n) pass with O(1) extra space, turning 10 -> 20 -> 30 into 30 -> 20 -> 10. has_pair_sum narrows the sorted array from both ends in four steps instead of checking all ten pairs. [src:morin-ods] [src:sedgewick-algs4]
```

## Trace

```quarry-trace
caption: Two-pointer search for sum 18 in [2, 5, 7, 11, 15] [src:acm-cs2023]
columns:
- Step
- left (val)
- right (val)
- Sum
rows:
- cells:
  - "1"
  - "0 (2)"
  - "4 (15)"
  - "17"
  text: "17 < 18, so 2 cannot reach 18 even with the largest value; move left to 1. [src:acm-cs2023]"
- cells:
  - "2"
  - "1 (5)"
  - "4 (15)"
  - "20"
  text: "20 > 18, so 15 is too large with every remaining index; move right to 3. [src:acm-cs2023]"
- cells:
  - "3"
  - "1 (5)"
  - "3 (11)"
  - "16"
  text: "16 < 18; move left to 2. [src:acm-cs2023]"
- cells:
  - "4"
  - "2 (7)"
  - "3 (11)"
  - "18"
  text: "18 matches target; return (7, 11). [src:acm-cs2023]"
```

## The trap

Applying opposite-end two pointers to an unsorted array fails silently because moving left or right no longer guarantees monotonic sums. In a singly linked list, overwriting curr.nxt before saving the old next pointer breaks the chain and loses the rest of the list. [src:morin-ods] [src:sedgewick-algs4]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/complexity-and-linear-structures/dynamic-arrays-linked-lists-and-two-pointers/list-insert-front-cost
  q: What is the time complexity of `nums.insert(0, x)` on a Python list of length n, and why?
  a: O(n) time.
  why: A Python list is backed by a contiguous array of object references, so inserting at index 0 must shift all n existing references one slot right.
  cite: psf-timecomplexity
- id: data-structures-and-algorithms/complexity-and-linear-structures/dynamic-arrays-linked-lists-and-two-pointers/linked-list-indexing
  q: Why does reading the k-th node (1-based) of a singly linked list without an auxiliary index take O(k) time instead of O(1)?
  a: A singly linked list provides no direct index lookup, so reaching the k-th node requires following k - 1 next pointers from the head, taking Theta(k) time.
  why: Because nodes are linked sequentially rather than indexed by slot offset, finding position k cannot be computed by direct arithmetic and requires traversing the preceding k - 1 links.
  cite: morin-ods
```
