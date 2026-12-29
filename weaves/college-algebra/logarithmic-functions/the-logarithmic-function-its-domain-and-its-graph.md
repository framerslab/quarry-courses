---
id: e8647daf-d203-5902-8d99-6de483e2e86b
slug: the-logarithmic-function-its-domain-and-its-graph
title: The logarithmic function, its domain and its graph
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The logarithmic function, its domain and its graph

## In plain words

The rule f(x) = log_{b} x is a function: each positive input has one logarithm. Its graph is the graph of y = b^{x} flipped across the line y = x, because the logarithm undoes the power: every point (a, c) of y = b^{x} becomes the point (c, a) of y = log_{b} x. Picture a road map and the same map held up to a mirror placed along y = x: every landmark moves to the swapped position. So the exponential graph's horizontal asymptote y = 0 becomes the vertical asymptote x = 0, its y-intercept (0, 1) becomes the x-intercept (1, 0), and its range of positive numbers becomes the logarithm's domain, x > 0.

## Picture

```quarry-visual
kind: graph
params:
  fn: log
  base: 2
  xr:
  - -4
  - 8
  yr:
  - -4
  - 8
  compare:
    fn: exp
    base: 2
caption: y = log_{2} x (solid) and y = 2^{x} (dashed) are mirror images across the line y = x.
```

![The graph of y = log₂ x for x from −4 to 8, solid, beside y = 2^x, dashed.](./assets/diagrams/the-logarithmic-function-its-domain-and-its-graph-picture-1.svg)

## Why it works

A logarithm is defined only for a positive input, so the domain of log_{b} x is x > 0, and the domain of log_{b} (g(x)) is every x where g(x) > 0. Every real number is a logarithm of some positive number, since log_{b} (b^{y}) = y, so the range is all real numbers. The graph is the exponential graph flipped across y = x because the two functions undo each other: if b^{a} = c, then log_{b} c = a.

## The rule

For b > 0 and b ≠ 1, f(x) = log_{b} x has domain x > 0, range all real numbers, x-intercept (1, 0) and vertical asymptote x = 0. For b > 1 it rises from left to right; for 0 < b < 1 it falls. The domain of log_{b} (g(x)) is the set of x with g(x) > 0.

## How to do it

1. Find the domain: set the inside of the logarithm greater than 0 and solve.
2. For a linear inside with a nonzero slope, such as x − h or a − x, mark the vertical asymptote where the inside equals 0: as x moves toward that line from the domain side, the inside shrinks to 0 through positive values and the logarithm grows without bound in size.
3. Mark the point where the inside equals 1 (the logarithm there is 0, so the output is whatever is added after the logarithm) and the point where the inside equals b (the logarithm there is 1).
4. For log_{b} (x − h) with b > 1, draw the curve rising steeply immediately to the right of the asymptote and flattening as x grows; with 0 < b < 1 it falls instead. When the inside is a − x, the curve is the mirror image across the asymptote, so each direction reverses.

## Worked example

```quarry-example
title: Domain and asymptote of a shifted logarithm
q: 'Find the domain, the vertical asymptote and the x-intercept of f(x) = log (x + 4). In plain words: the inside must be positive; find where it is 0 and where it is 1.'
steps:
- do: x + 4 > 0, so x > −4.
  because: The input of a logarithm must be positive.
- do: The vertical asymptote is x = −4.
  because: As x moves toward −4 from the right, x + 4 shrinks toward 0 through positive values and log (x + 4) falls without bound, so the graph runs down beside the line x = −4.
- do: x + 4 = 1 gives x = −3, so the x-intercept is (−3, 0).
  because: log 1 = 0, so the output is 0 where the inside is 1.
a: Domain x > −4; asymptote x = −4; x-intercept (−3, 0)
check: x + 4 > 0 exactly when x > −4; as x moves toward −4 from the right, x + 4 shrinks toward 0 through positive values and log (x + 4) falls without bound; and f(−3) = log 1 = 0, f(6) = log 10 = 1.
id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/example
```

## The trap

Taking the domain as x > 0 for every logarithm. The condition is on the inside: log (x + 4) is defined for x > −4, and log (5 − x) for x < 5.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw y = log_{2} x. It passes (1, 0), (2, 1), (4, 2) and ([[1|2]], −1), rises slowly to the right, and drops toward the y-axis without touching it as x moves toward 0.
  visual:
    kind: graph
    params:
      fn: log
      base: 2
      xr:
      - -1
      - 9
      yr:
      - -4
      - 4
      points:
      - - 1
        - 0
        - (1, 0)
      - - 2
        - 1
        - (2, 1)
      - - 4
        - 2
        - (4, 2)
    caption: y = log_{2} x passes (1, 0), (2, 1) and (4, 2); the y-axis, x = 0, is its vertical asymptote.
- label: As a swap of a table
  text: y = 2^{x} pairs x = −1, 0, 1, 2 with [[1|2]], 1, 2, 4. Swap the rows and you have y = log_{2} x pairing [[1|2]], 1, 2, 4 with −1, 0, 1, 2. The outputs of one are the inputs of the other.
  visual:
    kind: fntable
    params:
      in: x
      out: log₂ x
      x:
      - "1/2"
      - 1
      - 2
      - 4
      - 8
      "y":
      - -1
      - 0
      - 1
      - 2
      - 3
    caption: 'y = log_{2} x: the rows of y = 2^{x} swapped.'
- label: With a shift
  text: y = log_{2} (x − 3) moves the graph 3 units right. Its inside must be positive, so x − 3 > 0 and the domain is x > 3. The asymptote moves too, to x = 3.
  visual:
    kind: graph
    params:
      fn: log
      base: 2
      h: 3
      xr:
      - -1
      - 12
      yr:
      - -4
      - 4
      points:
      - - 4
        - 0
        - (4, 0)
      - - 5
        - 1
        - (5, 1)
    caption: 'y = log_{2} (x − 3): the curve moves 3 units right, and its vertical asymptote is the line x = 3.'
```

## Common mistakes

```quarry-counter
- wrong: The domain of log_{2} (x − 3) is x > 0.
  why: At x = 2 the inside is −1, and log_{2} (−1) has no value.
  right: x − 3 > 0, so x > 3.
- wrong: The graph of y = log x crosses the y-axis at (0, 0).
  why: log 0 has no value, so the graph has no point with x = 0.
  right: It crosses the x-axis at (1, 0) and has the y-axis as its asymptote.
```

## Tips

- Inside > 0 gives the domain.
- For a linear inside with a nonzero slope, inside = 0 gives the asymptote.
- Inside = 1 makes the logarithm 0.

## Reminders

```quarry-remind
- skill: Solving a linear inequality
  text: x + 4 > 0 gives x > −4; 5 − x > 0 gives x < 5. Multiplying or dividing by a negative number turns the sign around.
- skill: Inverse graphs
  text: 'The graph of an inverse function is the graph of the function flipped across the line y = x: (a, c) becomes (c, a).'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the plain domain'
  q: What is the domain of f(x) = ln x?
  steps:
  - do: ln x needs x > 0.
    because: The input of a logarithm must be positive.
  - do: The domain is x > 0, written (0, ∞).
    because: Every positive number has a natural logarithm.
  a: x > 0
  check: ln x is defined exactly when x > 0, because the values of e^{y} are exactly the positive numbers.
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/ladder/rung-1-the-plain-domain
- title: 'Rung 2: a reflected inside'
  q: Find the domain of g(x) = log_{3} (5 − x).
  steps:
  - do: "5 − x > 0."
    because: The inside must be positive.
  - do: "5 > x, so x < 5."
    because: Add x to both sides.
  a: x < 5
  check: "5 − x > 0 for every x < 5 and 5 − x ≤ 0 for every x ≥ 5; for example, g(4) = log_{3} 1 = 0."
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/ladder/rung-2-a-reflected-inside
- title: 'Rung 3: points of a graph'
  q: Give three points of y = log_{5} x.
  steps:
  - do: y = 0 at x = 1.
    because: log_{5} 1 = 0.
  - do: y = 1 at x = 5.
    because: log_{5} 5 = 1.
  - do: y = −1 at x = [[1|5]].
    because: log_{5} [[1|5]] = −1.
  a: (1, 0), (5, 1), ([[1|5]], −1)
  check: "5⁰ = 1, 5¹ = 5 and 5^{−1} = [[1|5]]."
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/ladder/rung-3-points-of-a-graph
- title: 'Rung 4: a shifted logarithm'
  q: For h(x) = log_{2} (x − 1) + 3, find the domain, the asymptote and the value at x = 9.
  steps:
  - do: x − 1 > 0, so x > 1.
    because: The inside must be positive.
  - do: The asymptote is x = 1.
    because: As x moves toward 1 from the right, x − 1 shrinks toward 0 through positive values, log_{2} (x − 1) falls without bound, and adding 3 keeps it falling.
  - do: h(9) = log_{2} 8 + 3 = 3 + 3 = 6.
    because: "9 − 1 = 8 = 2³."
  a: Domain x > 1; asymptote x = 1; h(9) = 6
  check: x − 1 > 0 exactly when x > 1; as x moves toward 1 from the right, log_{2} (x − 1) falls without bound and adding 3 keeps it falling; and 2^{h(9) − 3} = 2³ = 8 = 9 − 1.
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/ladder/rung-4-a-shifted-logarithm
```

## Flash cards

```quarry-flash
- q: What is the domain of log_{b} x?
  a: x > 0.
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/flash/what-is-the-domain-of-log-b
- q: Where is the vertical asymptote of y = log (x − 2)?
  a: x = 2, where the inside is 0.
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/flash/where-is-the-vertical-asymptote-of
- q: Which point lies on y = log_{b} x for every allowed base b?
  a: (1, 0), because log_{b} 1 = 0.
  id: college-algebra/logarithmic-functions/the-logarithmic-function-its-domain-and-its-graph/flash/which-point-lies-on-y
```
