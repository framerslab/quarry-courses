---
id: "0f37da40-e0a2-5b13-8e70-4d61eaca0da9"
slug: big-o-time-and-space-complexity
title: Big-O time and space complexity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/complexity-and-linear-structures/big-o-time-and-space-complexity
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
    title: 'Open Data Structures: 1.3 Mathematical Background'
    url: https://opendatastructures.org/ods-python/1_3_Mathematical_Background.html
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
    section: "1.3.3 Asymptotic Notation"
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 1 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/c6d8f06c6f11e3342633dec85498f551_MIT6_006S20_r01.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Asymptotic Notation
  - id: cornell-analyzing-complexity
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 5. Analyzing Complexity'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec05/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cornell-recursion
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 6. Recursion'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec06/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Space Complexity
  - id: erickson-intro
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms, Chapter 0: Introduction'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/book/00-intro.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Lattice Multiplication
  - id: sedgewick-mergesort-slides
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 2.2 Mergesort (lecture slides)'
    url: https://algs4.cs.princeton.edu/lectures/keynote/22Mergesort.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Mergesort: empirical analysis'
  - id: opendsa-misunderstandings
    publisher: OpenDSA Project
    title: 'CS3 Data Structures & Algorithms: 4.10. Common Misunderstandings'
    url: https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/AnalMisunderstanding.html
    accessed: "2026-12-24"
    license: MIT License
  - id: psf-timecomplexity
    publisher: Python Software Foundation
    title: 'Python built-ins reference: Time complexity of operations on built-in types'
    url: https://docs.python.org/3/builtins/time-complexity.html
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
---

# Big-O time and space complexity

## In plain words

Asymptotic complexity describes how an algorithm's running time and auxiliary memory grow as the input size n becomes large. [src:cornell-analyzing-complexity] Big-O gives an upper bound, Big-Omega gives a lower bound, and Big-Theta gives a tight bound from both sides. [src:mit-6006] By dropping constant multipliers and lower-order terms, asymptotic bounds compare algorithms independently of hardware speed. [src:cornell-analyzing-complexity]

Two programs that solve the same task can both finish in an instant on a thousand items yet differ by hours on a million items. [src:sedgewick-mergesort-slides] Growth classes say how fast operation counts pull apart as n increases. [src:morin-ods]

## Picture

```quarry-visual
caption: Step growth for O(log n), O(n), and O(n^2) as n doubles from 1 to 8
alt: Line chart with input size n on the horizontal axis and step count on the vertical axis, plotting three curves for O(log n), O(n), and O(n^2) where the logarithmic curve stays low, the linear curve rises steadily, and the quadratic curve climbs steeply.
text: Across input sizes n = 1, 2, 4, and 8, the plotted curves show O(log n) rising from 0 to 3 steps, O(n) rising linearly from 1 to 8 steps, and O(n^2) climbing from 1 to 64 steps.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Growth rates across input size n
      data:
        values:
        - "n": 1
          steps: 0
          order: O(log n)
        - "n": 2
          steps: 1
          order: O(log n)
        - "n": 4
          steps: 2
          order: O(log n)
        - "n": 8
          steps: 3
          order: O(log n)
        - "n": 1
          steps: 1
          order: O(n)
        - "n": 2
          steps: 2
          order: O(n)
        - "n": 4
          steps: 4
          order: O(n)
        - "n": 8
          steps: 8
          order: O(n)
        - "n": 1
          steps: 1
          order: O(n^2)
        - "n": 2
          steps: 4
          order: O(n^2)
        - "n": 4
          steps: 16
          order: O(n^2)
        - "n": 8
          steps: 64
          order: O(n^2)
      mark: line
      encoding:
        x:
          field: "n"
          type: quantitative
          title: Input size n
        "y":
          field: steps
          type: quantitative
          title: Steps
        color:
          field: order
          type: nominal
  alt: Line chart with input size n on the horizontal axis and step count on the vertical axis, plotting three curves for O(log n), O(n), and O(n^2) where the logarithmic curve stays low, the linear curve rises steadily, and the quadratic curve climbs steeply.
```

![Line chart with input size n on the horizontal axis and step count on the vertical axis, plotting three curves for O(log n), O(n), and O(n^2) where the logarithmic curve stays low, the linear curve rises steadily, and the quadratic curve climbs steeply.](./assets/diagrams/big-o-time-and-space-complexity-picture-1.svg)

## Why it works

Wall-clock seconds change with the CPU, interpreter version, and background load, whereas counting elementary operations as a function of n captures the algorithm's intrinsic scaling law. [src:cornell-analyzing-complexity] Auxiliary space is the extra memory in use beyond the input itself, such as helper arrays or recursion frames, and an algorithm can sometimes spend more of it to save time. [src:cornell-analyzing-complexity] [src:cornell-recursion]

Common growth orders, from the slowest-growing to the fastest-growing, are O(1), O(log n), O(n), O(n log n), O(n^2), and O(2^n). [src:cornell-analyzing-complexity] Formally, f(n) is O(g(n)) if positive constants c and n0 exist such that f(n) <= c * g(n) for every n >= n0; Big-Omega reverses the inequality, and Big-Theta holds when both bounds apply. [src:mit-6006]

## The rule

Drop constant factors and lower-order terms to classify worst-case time and auxiliary space by their dominant growth rate in n. [src:cornell-analyzing-complexity] Write O(g(n)) for an upper bound, Omega(g(n)) for a lower bound, and Theta(g(n)) when upper and lower bounds match. [src:mit-6006]

## How to do it

1. Define the input size n (for example, list length or number of digits) and choose the dominant basic operation to count. [src:cornell-analyzing-complexity] [src:erickson-intro]
2. For sequential blocks, keep the largest term. For nested loops, add up the inner loop's work over every outer step; when each outer step does the same work, that sum is a multiplication. [src:cornell-analyzing-complexity]
3. Evaluate worst-case inputs unless average-case or best-case behavior is explicitly asked for. [src:cornell-analyzing-complexity] [src:opendsa-misunderstandings]
4. Count auxiliary space separately, as the most extra memory in use at one moment: the containers that exist then and the active call-stack frames. [src:cornell-recursion]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/complexity-and-linear-structures/big-o-time-and-space-complexity/count-work-steps
  title: Compare linear scan and quadratic pair checks
  code: |
    def linear_checks(items, target):
        steps = 0
        for value in items:
            steps += 1
            if value == target:
                return True, steps
        return False, steps

    def pair_checks(items):
        steps = 0
        n = len(items)
        for i in range(n):
            for j in range(i + 1, n):
                steps += 1
                if items[i] == items[j]:
                    return True, steps
        return False, steps

    for size in (4, 8, 16):
        data = list(range(size))
        print(size, linear_checks(data, -1)[1], pair_checks(data)[1])
  stdin: ""
  output: "4 4 6\n8 8 28\n16 16 120\n"
  text: When target -1 is absent and all values are distinct, linear_checks performs n comparisons in O(n) time while pair_checks performs n(n - 1) / 2 comparisons in O(n^2) time. Both use O(1) auxiliary space because they store only scalar counters.
```

## Trace

```quarry-trace
caption: Worst-case comparison counts as input size n doubles
columns:
- "n"
- linear_checks
- pair_checks
- Pair ratio
rows:
- cells:
  - "4"
  - "4"
  - "6"
  - '-'
  text: Linear checks 4 items; pairs check 4 * 3 / 2 = 6 combinations.
- cells:
  - "8"
  - "8"
  - "28"
  - "4.67x"
  text: Doubling n doubles linear work to 8 and multiplies pair work to 8 * 7 / 2 = 28.
- cells:
  - "16"
  - "16"
  - "120"
  - "4.29x"
  text: Doubling again doubles linear work to 16 while pair work climbs to 16 * 15 / 2 = 120, approaching 4x per doubling.
```

## The trap

Do not confuse Big-O with worst case: Big-O is an upper-bound notation that can describe best, average, or worst case, and O(n^2) technically upper-bounds a linear function too. [src:opendsa-misunderstandings] [src:cornell-analyzing-complexity] Also watch hidden loops inside Python built-ins: calling `x in a_list` on a list of n items inside a loop of n steps can make n * n comparisons, so the loop is O(n^2), not O(n). [src:psf-timecomplexity] [src:cornell-analyzing-complexity]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/complexity-and-linear-structures/big-o-time-and-space-complexity/simplify-polynomial
  q: What is the tight Theta bound for an algorithm that executes 5n^2 + 30n + 100 steps for every input of size n?
  a: Theta(n^2).
  why: For large n, the n^2 term dominates 30n + 100, and the constant factor 5 is dropped in asymptotic notation.
  cite: mit-6006
- id: data-structures-and-algorithms/complexity-and-linear-structures/big-o-time-and-space-complexity/auxiliary-space-copy
  q: A function builds and returns a reversed copy of an n-element Python list in one pass, with constant work per element. What are its time and its auxiliary space, counting the returned list?
  a: O(n) time and O(n) auxiliary space.
  why: Constant work on each of n elements adds up to O(n) time, and the new list holds n references.
  cite: psf-timecomplexity
```
