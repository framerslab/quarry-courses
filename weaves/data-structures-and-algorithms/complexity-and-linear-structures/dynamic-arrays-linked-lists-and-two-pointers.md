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
    title: 'Open Data Structures (in pseudocode), chapter 3: Linked Lists'
    url: https://opendatastructures.org/ods-python.pdf#page=73
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
  - id: psf-timecomplexity
    publisher: Python Software Foundation
    title: 'Python built-ins reference: Time complexity of operations on built-in types'
    url: https://docs.python.org/3/builtins/time-complexity.html
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: mit-6006-r02
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 2 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/c08a3b63dfe5f6f6b32257d35f86ae63_MIT6_006S20_r02.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Sequence Implementations
  - id: mit-6006-r01
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 1 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/c6d8f06c6f11e3342633dec85498f551_MIT6_006S20_r01.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Model of Computation
  - id: dive-structs
    publisher: Dive into Systems
    title: 'Dive into Systems: 2.7. C Structs'
    url: https://diveintosystems.org/book/C2-C_depth/structs.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Self-Referential Structs
  - id: dive-arrays
    publisher: Dive into Systems
    title: 'Dive into Systems: 7.7. Arrays'
    url: https://diveintosystems.org/book/C7-x86_64/arrays.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: dive-locality
    publisher: Dive into Systems
    title: 'Dive into Systems: 11.3. Locality'
    url: https://diveintosystems.org/book/C11-MemHierarchy/locality.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: Locality Examples in Code
  - id: usaco-two-pointers
    publisher: USACO Guide
    title: Two Pointers
    url: https://usaco.guide/silver/two-pointers
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: codepath-two-sum-ii
    publisher: CodePath
    title: 'CodePath Computer Science Guides: Two Sum II'
    url: https://guides.codepath.org/compsci/Two-Sum-II
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cornell-analyzing-complexity
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 5. Analyzing Complexity'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec05/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: codepath-reverse-a-string
    publisher: CodePath
    title: 'CodePath Computer Science Guides: Reverse a String'
    url: https://guides.codepath.org/compsci/Reverse-a-String
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Approach #1: Two Pointer'
  - id: laaksonen-cph
    publisher: Antti Laaksonen (CSES)
    title: Competitive Programmer's Handbook
    url: https://cses.fi/book/book.pdf#page=106
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: "10.2 Bit operations"
  - id: handbook-linked-list
    publisher: Tech Interview Handbook
    title: Linked list cheatsheet for coding interviews
    url: https://www.techinterviewhandbook.org/algorithms/linked-list/
    accessed: "2026-12-24"
    license: MIT License
  - id: codepath-find-the-middle
    publisher: CodePath
    title: 'CodePath Computer Science Guides: Find the Middle'
    url: https://guides.codepath.org/compsci/Find-the-Middle
    accessed: "2026-12-24"
    license: All rights reserved
---

# Arrays, linked lists and two pointers

## In plain words

A dynamic array stores items in contiguous memory slots for O(1) indexed lookup. Its end appends take O(1) amortized time when it grows by a constant factor. A linked list connects separate nodes by pointers. A new node goes in after a known node in O(1) time, and a node comes out in O(1) time when the node before it is known. [src:mit-6006-r02] [src:morin-ods] [src:dive-structs] The two-pointer technique walks two indices across a sequence in one pass, and can replace a pair of nested loops with an O(n) scan. [src:usaco-two-pointers]

Choosing between contiguous storage and linked nodes depends on whether you index by position or splice at nodes you already hold. [src:morin-ods] Meanwhile, two-pointer scans turn sorted pair search, partitioning, and in-place reversal into linear work with O(1) extra space. [src:codepath-two-sum-ii] [src:cornell-analyzing-complexity] [src:codepath-reverse-a-string]

## Picture

```quarry-visual
caption: Singly linked list nodes linked by next references from Head
alt: Left-to-right diagram of a singly linked list where Head points to the first node and each node links via a next arrow to the following node.
text: Head points to Node 10, whose next pointer links to Node 20, whose next pointer links to Node 30.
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

Contiguous arrays compute the address of index i directly as base + i * slot_size in O(1) time and benefit from CPU cache locality, but inserting at index 0 shifts all n elements, and deleting index 0 shifts the n - 1 that stay, so both take O(n) time. [src:dive-arrays] [src:dive-locality] [src:psf-timecomplexity] A linked list shifts nothing: a splice changes a fixed number of pointers, up to four for an insertion between two nodes of a doubly linked list. Yet reaching index i means walking i links, which is O(n) time. [src:morin-ods] [src:mit-6006-r02]

On an array sorted from smallest to largest, opposite-end two pointers start at index 0 and n - 1: if the pair sum is too small, advancing the left pointer can only keep or raise the sum; if too large, retreating the right pointer can only keep or lower it, so every step narrows the pairs left to search. [src:usaco-two-pointers] A parity test such as `n & 1` on a machine-word integer takes O(1) time, so a pointer loop can use one at every step and stay O(n). [src:laaksonen-cph] [src:mit-6006-r01]

## The rule

Use a dynamic array (a Python list) for O(1) indexing and amortized O(1) end appends. [src:psf-timecomplexity] Use a linked list to splice in O(1) time after a node you already hold. [src:morin-ods] On an array sorted from smallest to largest, move two pointers inward to find a pair sum in O(n) moves and O(1) extra space. [src:usaco-two-pointers] [src:codepath-two-sum-ii]

## How to do it

1. In a singly linked list, save curr.nxt before overwriting curr.nxt so you never orphan the remaining chain. [src:handbook-linked-list]
2. Use a dummy sentinel head node whenever an operation might insert or delete at the front of a linked list. [src:handbook-linked-list]
3. For opposite-end two pointers on a list sorted from smallest to largest, initialize left = 0 and right = len(nums) - 1; when the sum is below the target advance left by 1, and when the sum is above the target retreat right by 1. [src:usaco-two-pointers]
4. For fast-and-slow pointers on a linked list, start both at the head. While `fast` and the node after it exist, advance slow by 1 node and fast by 2. If they meet after a move, the list has a cycle; if the loop ends, slow is at the midpoint, the second of the two when the length is even. Both take O(1) space. [src:codepath-find-the-middle] [src:mit-6006-r02]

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
  text: reverse_list rewires each next reference in one O(n) pass with O(1) extra space, turning 10 -> 20 -> 30 into 30 -> 20 -> 10. has_pair_sum narrows the sorted array from both ends in four steps instead of checking all ten pairs.
```

## Trace

```quarry-trace
caption: Two-pointer search for sum 18 in [2, 5, 7, 11, 15]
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
  text: "17 < 18, so 2 cannot reach 18 even with the largest value; move left to 1."
- cells:
  - "2"
  - "1 (5)"
  - "4 (15)"
  - "20"
  text: "20 > 18, so 15 is too large with every remaining index; move right to 3."
- cells:
  - "3"
  - "1 (5)"
  - "3 (11)"
  - "16"
  text: "16 < 18; move left to 2."
- cells:
  - "4"
  - "2 (7)"
  - "3 (11)"
  - "18"
  text: "18 matches target; return (7, 11)."
```

## The trap

Do not use this two-pointer search on an array that is not sorted from smallest to largest: that order is what guarantees that advancing left never lowers the sum and retreating right never raises it. [src:usaco-two-pointers] In a singly linked list, overwriting curr.nxt before saving the old next pointer breaks the chain and loses the rest of the list. [src:handbook-linked-list]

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
  why: 'An array computes a slot''s address from its index. Here, only the node before stores the address of the next one: reaching the 5th node means following 4 links.'
  cite: morin-ods
```
