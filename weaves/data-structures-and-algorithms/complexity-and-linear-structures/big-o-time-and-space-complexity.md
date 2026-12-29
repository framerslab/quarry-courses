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
    title: 'Open Data Structures: Introduction and Asymptotic Notation'
    url: https://opendatastructures.org/
    accessed: "2026-12-09"
    license: CC BY 4.0
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020) Syllabus"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/syllabus/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: khan-algorithms
    publisher: Khan Academy
    title: 'Algorithms: Asymptotic Notation (Cormen and Balkcom)'
    url: https://www.khanacademy.org/computing/computer-science/algorithms
    accessed: "2026-12-09"
  - id: psf-timecomplexity
    publisher: Python Software Foundation
    title: 'Python Wiki: TimeComplexity'
    url: https://wiki.python.org/moin/TimeComplexity
    accessed: "2026-12-09"
---

# Big-O time and space complexity

## In plain words

Asymptotic complexity describes how an algorithm's running time and auxiliary memory grow as the input size n becomes large. Big-O gives an upper bound, Big-Omega gives a lower bound, and Big-Theta gives a tight bound from both sides. By dropping constant multipliers and lower-order terms, asymptotic bounds compare algorithms independently of hardware speed. [src:morin-ods] [src:mit-6006]

Two programs that solve the same task can behave identically on ten items yet differ by hours on a million items. Growth classes quantify how operation counts diverge as input size n increases, independent of timing benchmarks. [src:khan-algorithms]

## Picture

```quarry-visual
caption: Step growth for O(log n), O(n), and O(n^2) as n doubles from 1 to 8 [src:mit-6006]
alt: Line chart with input size n on the horizontal axis and step count on the vertical axis, plotting three curves for O(log n), O(n), and O(n^2) where the logarithmic curve stays low, the linear curve rises steadily, and the quadratic curve climbs steeply.
text: Across input sizes n = 1, 2, 4, and 8, the plotted curves show O(log n) rising from 0 to 3 steps, O(n) rising linearly from 1 to 8 steps, and O(n^2) climbing from 1 to 64 steps. [src:mit-6006]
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

Wall-clock seconds change with the CPU, interpreter version, and background load, whereas counting elementary operations as a function of n captures the algorithm's intrinsic scaling law. [src:morin-ods] Space complexity tracks the extra memory allocated beyond the input itself, such as auxiliary arrays or recursion frames, which often trades off directly against time. [src:mit-6006]

Common growth orders from fastest to slowest are O(1), O(log n), O(n), O(n log n), O(n^2), and O(2^n). Formally, f(n) is O(g(n)) if positive constants c and n0 exist such that f(n) <= c * g(n) for every n >= n0; Big-Omega reverses the inequality, and Big-Theta holds when both bounds apply. [src:khan-algorithms]

## The rule

Drop constant factors and lower-order terms to classify worst-case time and auxiliary space by their dominant growth rate in n. Write O(g(n)) for an upper bound, Omega(g(n)) for a lower bound, and Theta(g(n)) when upper and lower bounds match. [src:morin-ods] [src:mit-6006]

## How to do it

1. Define the input size n (for example, list length or number of digits) and choose the dominant basic operation to count. [src:mit-6006]
2. Sum work across sequential blocks by keeping the largest term, and multiply work across nested loops. [src:morin-ods]
3. Evaluate worst-case inputs unless average-case or best-case behavior is explicitly asked for. [src:khan-algorithms]
4. Count auxiliary space separately by tracking every new container and active call-stack frame created during execution. [src:mit-6006]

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
  text: When target -1 is absent and all values are distinct, linear_checks performs n comparisons in O(n) time while pair_checks performs n(n - 1) / 2 comparisons in O(n^2) time. Both use O(1) auxiliary space because they store only scalar counters. [src:morin-ods] [src:khan-algorithms]
```

## Trace

```quarry-trace
caption: Worst-case comparison counts as input size n doubles [src:khan-algorithms]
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
  text: Linear checks 4 items; pairs check 4 * 3 / 2 = 6 combinations. [src:khan-algorithms]
- cells:
  - "8"
  - "8"
  - "28"
  - "4.67x"
  text: Doubling n doubles linear work to 8 and multiplies pair work to 8 * 7 / 2 = 28. [src:khan-algorithms]
- cells:
  - "16"
  - "16"
  - "120"
  - "4.29x"
  text: Doubling again doubles linear work to 16 while pair work climbs to 16 * 15 / 2 = 120, approaching 4x per doubling. [src:morin-ods]
```

## The trap

Do not confuse Big-O with worst case: Big-O is an upper-bound notation that can describe best, average, or worst case, and O(n^2) technically upper-bounds a linear function too. Also watch hidden loops inside Python built-ins: calling `x in a_list` inside a loop over n items is O(n^2), not O(n). [src:mit-6006] [src:psf-timecomplexity]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/complexity-and-linear-structures/big-o-time-and-space-complexity/simplify-polynomial
  q: What is the tight Theta bound for an algorithm that executes 5n^2 + 30n + 100 steps for every input of size n?
  a: Theta(n^2).
  why: For large n, the n^2 term dominates 30n + 100, and the constant factor 5 is dropped in asymptotic notation.
  cite: mit-6006
- id: data-structures-and-algorithms/complexity-and-linear-structures/big-o-time-and-space-complexity/auxiliary-space-copy
  q: A function builds and returns a reversed copy of an n-element Python list in one pass. What are its time and auxiliary space complexities?
  a: O(n) time and O(n) auxiliary space.
  why: One pass visits each element once in O(n) time, and storing a new list of length n requires O(n) extra memory.
  cite: psf-timecomplexity
```
