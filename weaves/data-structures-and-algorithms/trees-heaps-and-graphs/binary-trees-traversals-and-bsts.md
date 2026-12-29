---
id: "23275737-ae73-5eca-8091-6810d7b8f42e"
slug: binary-trees-traversals-and-bsts
title: Binary trees, traversals and BSTs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/trees-heaps-and-graphs/binary-trees-traversals-and-bsts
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
    title: 'Open Data Structures: Binary Trees and Binary Search Trees'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020) Syllabus"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: Binary Search Trees'
    url: https://algs4.cs.princeton.edu/home/
    accessed: "2026-12-09"
---

# Binary trees, traversals and BSTs

## In plain words

A binary tree organizes nodes hierarchically with at most two children (left and right) per node, traversed by depth-first orders (preorder, inorder, postorder) or breadth-first level order. A binary search tree (BST) adds the ordering invariant that every left-subtree key is smaller and every right-subtree key is larger, supporting search and insert in O(h) time for tree height h. [src:morin-ods] [src:mit-6006]

Because height h determines speed, balanced trees keep h = O(log n), whereas inserting already-sorted keys into an unbalanced BST skews h to O(n). [src:sedgewick-algs4]

## Picture

```quarry-visual
caption: 'BST rooted at 8: left subtree keys (1, 3, 6) are smaller and right keys (10, 14) are larger [src:morin-ods]'
alt: Top-down diagram of a binary search tree showing a root node with a left subtree of smaller keys and a right subtree of larger keys.
text: The tree is rooted at 8, with left child 3 (whose children are 1 and 6) and right child 10 (whose right child is 14); an inorder walk produces the sorted sequence 1, 3, 6, 8, 10, 14. [src:morin-ods]
drawing:
  kind: mermaid
  params:
    title: Binary search tree invariant
    source: |-
      flowchart TD
        N8((8)) -->|left| N3((3))
        N8 -->|right| N10((10))
        N3 --> N1((1))
        N3 --> N6((6))
        N10 --> N14((14))
  alt: Top-down diagram of a binary search tree showing a root node with a left subtree of smaller keys and a right subtree of larger keys.
```

![Top-down diagram of a binary search tree showing a root node with a left subtree of smaller keys and a right subtree of larger keys.](./assets/diagrams/binary-trees-traversals-and-bsts-picture-1.svg)

## Why it works

Every traversal visits each of the n nodes once in O(n) time, differing only in when the node is processed relative to its children: preorder (root, left, right) copies structure, inorder (left, root, right) emits BST keys in sorted order, postorder (left, right, root) computes bottom-up aggregates like subtree height, and BFS uses a queue to visit depth by depth. [src:morin-ods]

In a BST, comparing target against the current node eliminates one entire subtree on each step, taking O(h) time. A complete or balanced tree (such as an AVL or Red-Black tree maintained via local rotations) holds h = Theta(log n), whereas inserting ascending keys into a plain BST builds a single right-leaning chain with h = n - 1. [src:sedgewick-algs4]

## The rule

A valid BST enforces `all(left subtree) < node.val < all(right subtree)` at every node, so inorder traversal yields keys in sorted order and lookup and insertion follow a single downward path in O(h) time (a successful lookup can stop at an internal node, while insertion follows the path to an empty child position). Keeping height balanced at h = O(log n) guarantees logarithmic operations. [src:morin-ods] [src:mit-6006]

## How to do it

1. For recursive DFS traversals, handle the base case `if root is None: return` first, then order `visit(root)` before (preorder), between (inorder), or after (postorder) recursing on `left` and `right`. [src:morin-ods]
2. For BFS level-order traversal, return `[]` if `root is None`; otherwise seed a `collections.deque` with `root` and enqueue `node.left` and `node.right` only when each child is not `None` as each node is popped. [src:sedgewick-algs4]
3. For BST search or insert, branch left when `val < node.val` and right when `val > node.val`, stopping at a match or empty link. [src:mit-6006]
4. To validate a BST, pass allowable `(low, high)` bounds down the recursion instead of checking only immediate children. [src:sedgewick-algs4]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/trees-heaps-and-graphs/binary-trees-traversals-and-bsts/bst-insert-and-traversals
  title: Build a BST and run inorder DFS and level-order BFS
  code: |
    from collections import deque

    class TreeNode:
        def __init__(self, val, left=None, right=None):
            self.val = val
            self.left = left
            self.right = right

    def insert(root, val):
        if root is None:
            return TreeNode(val)
        if val < root.val:
            root.left = insert(root.left, val)
        elif val > root.val:
            root.right = insert(root.right, val)
        return root

    def inorder(root, out):
        if root is None:
            return
        inorder(root.left, out)
        out.append(root.val)
        inorder(root.right, out)

    def level_order(root):
        if root is None:
            return []
        out, q = [], deque([root])
        while q:
            node = q.popleft()
            out.append(node.val)
            if node.left is not None:
                q.append(node.left)
            if node.right is not None:
                q.append(node.right)
        return out

    root = None
    for x in (8, 3, 10, 1, 6, 14):
        root = insert(root, x)
    seq = []
    inorder(root, seq)
    print(seq)
    print(level_order(root))
  stdin: ""
  output: |
    [1, 3, 6, 8, 10, 14]
    [8, 3, 10, 1, 6, 14]
  text: Inserting `(8, 3, 10, 1, 6, 14)` builds the tree pictured above. `inorder` outputs the keys in strict sorted order `[1, 3, 6, 8, 10, 14]`, while `level_order` visits depth 0 (`8`), depth 1 (`3, 10`), and depth 2 (`1, 6, 14`). [src:morin-ods] [src:mit-6006]
```

## Trace

```quarry-trace
caption: Inorder DFS walk across the BST rooted at 8 [src:morin-ods]
columns:
- Call
- Action
- Emitted
- Output so far
rows:
- cells:
  - inorder(8) -> inorder(3) -> inorder(1)
  - left is None
  - "1"
  - '[1]'
  text: Descends all the way left to 1 before emitting the smallest key. [src:morin-ods]
- cells:
  - return to 3
  - left subtree done
  - "3"
  - '[1, 3]'
  text: Emits 3 and descends into its right child 6. [src:morin-ods]
- cells:
  - inorder(6) -> return to 8
  - emit 6 then 8
  - "6, 8"
  - '[1, 3, 6, 8]'
  text: Finishes 8's entire left subtree before emitting root 8. [src:morin-ods]
- cells:
  - inorder(10) -> inorder(14)
  - visit right subtree
  - "10, 14"
  - '[1, 3, 6, 8, 10, 14]'
  text: "10 has no left child, so emits 10 then right child 14. [src:morin-ods]"
```

## The trap

Checking only `node.left.val < node.val < node.right.val` does NOT validate a BST: a node with value 9 placed as the right child of 3 inside the left subtree of 8 satisfies the local check on 3 yet violates 8's left-subtree bound. Always propagate ancestor `(low, high)` bounds through every recursive call. [src:sedgewick-algs4] [src:mit-6006]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/trees-heaps-and-graphs/binary-trees-traversals-and-bsts/bst-worst-case-height
  q: If you insert the sorted keys 1, 2, 3, ..., n into an initially empty unbalanced BST, what is the resulting height and search time?
  a: Height n - 1 and O(n) worst-case search time.
  why: Every new key is larger than all previous keys, attaching as a right child and forming a linked list of length n.
  cite: sedgewick-algs4
- id: data-structures-and-algorithms/trees-heaps-and-graphs/binary-trees-traversals-and-bsts/inorder-sorted-property
  q: Which traversal of a binary search tree visits its keys in non-decreasing sorted order?
  a: Inorder traversal (left subtree, current node, right subtree).
  why: Every key in the left subtree is smaller than the current node and every key in the right subtree is larger, so visiting left, root, right emits keys in ascending order.
  cite: morin-ods
```
