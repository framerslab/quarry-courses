---
id: "97621a06-e616-5253-8d95-94aa3032a101"
slug: the-intermediate-value-theorem
title: The Intermediate Value Theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.4 Graphs of Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-4-graphs-of-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: The Intermediate Value Theorem, and its corollary that opposite signs of f(a) and f(b) give a zero between a and b.
---

# The Intermediate Value Theorem

## In plain words

**The big picture.** Locate a zero even when factoring is difficult. The earlier lessons found exact zeros and described crossings. Here, opposite output signs guarantee a zero between two inputs because polynomial graphs are unbroken. Next, use that idea to check a sketch.

An unbroken trail going from below sea level to above it must pass through sea level. A polynomial’s graph is unbroken too. Opposite output signs force at least one zero between the inputs. The **Intermediate Value Theorem** gives this guarantee; intermediate means in between. It locates a zero without needing its exact value.

## Picture

```quarry-visual
kind: graph
params:
  fn: cube
  a: 1
  b: 1
  h: 0
  k: -2
  xr:
  - -1
  - 2.5
  yr:
  - -4
  - 8
  points:
  - - 1
    - -1
    - (1, −1)
  - - 2
    - 6
    - (2, 6)
caption: The curve y = x³ − 2 is below the x-axis at x = 1 and above it at x = 2, so it must cross the axis somewhere between.
```

![The graph of y = x³ − 2 for x from −1 to 2.5.](./assets/diagrams/the-intermediate-value-theorem-picture-1.svg)

## Why it works

Polynomial outputs change without jumps or gaps. An unbroken curve joining a point below the x-axis to one above it must meet the axis. Equal signs give no such guarantee: the curve could stay on one side or cross and return.

## The rule

Intermediate Value Theorem, zero version: let f be a polynomial and let a < b. If f(a) and f(b) have opposite signs, then there is at least one number c with a < c < b and f(c) = 0. [src:openstax] General version: f takes every value between f(a) and f(b) at some input between a and b. [src:openstax]

## How to do it

1. Check the Intermediate Value Theorem’s condition for f(x) = x³ + x − 3 on 1 <= x <= 2. It is a polynomial, so its graph is unbroken throughout this interval.
2. Evaluate both endpoints by substitution: f(1) = 1 + 1 − 3 = −1 and f(2) = 8 + 2 − 3 = 7. These outputs put one endpoint below the axis and the other above it.
3. Apply the theorem: the opposite signs guarantee at least one zero between 1 and 2. They do not identify an exact zero or prove there is only one.
4. To narrow the interval to consecutive tenths, test f(1.1) = −0.569, f(1.2) = −0.072 and f(1.3) = 0.497. Apply the same sign-change rule to 1.2 and 1.3: at least one zero lies between them. Matching signs at 1.1 and 1.2 alone give no conclusion about that smaller interval.
5. Check with the theorem’s general version: f(x) = 0 means x³ + x = 3. At 1.2, x³ + x = 2.928; at 1.3, it is 3.497. The unbroken graph reaches 3 between those inputs, confirming the same interval.

## Table

```quarry-table
head:
- Signs of f(a) and f(b)
- What the theorem tells you
- What it does not tell you
rows:
- - Opposite, such as − and +
  - At least one zero lies between a and b
  - How many zeros there are, or exactly where
- - Same, such as + and +
  - Nothing about zeros
  - It does not say there is no zero between a and b
- - One output is exactly 0
  - That input is already a zero
  - Whether other zeros lie between a and b
```

## Worked example

```quarry-example
title: Trapping a zero that factoring does not find
q: |-
  Let f(x) = x³ + x − 3.
  (a) Show that f has a zero between 1 and 2.
  (b) Find two tenths next to each other, such as 1.6 and 1.7, that the zero lies between.
steps:
- do: Say what the question asks. A zero is an input whose output is 0. Part (a) asks you to prove such an input exists between 1 and 2. Part (b) asks you to shrink that stretch to one tenth wide.
  because: This polynomial has no factoring that falls out by grouping, so you cannot read the zero from brackets. The Intermediate Value Theorem lets you trap it instead.
- do: Note that f is a polynomial.
  because: A polynomial has an unbroken graph, which is what the theorem needs.
- do: 'Compute f(1) = 1³ + 1 − 3 = 1 + 1 − 3 = −1. Sign: −.'
  because: Replace every x with 1. The output is negative, so the graph is below the x-axis at x = 1.
- do: 'Compute f(2) = 2³ + 2 − 3 = 8 + 2 − 3 = 7. Sign: +.'
  because: Replace every x with 2. The output is positive, so the graph is above the x-axis at x = 2.
- do: 'Conclude part (a): f(1) < 0 and f(2) > 0, so f has at least one zero between 1 and 2.'
  because: Opposite signs at the two ends of an unbroken curve force a crossing between them.
- do: Decide where to test next. The output −1 is much closer to 0 than the output 7, so start near x = 1.
  because: This is a hint for where to look first, not a guarantee. It saves work when it is right.
- do: 'Compute f(1.1) = 1.331 + 1.1 − 3 = −0.569. Sign: −.'
  because: "1.1³ = 1.1 × 1.1 × 1.1 = 1.331. The output is still negative, so the zero is to the right of 1.1."
- do: 'Compute f(1.2) = 1.728 + 1.2 − 3 = −0.072. Sign: −.'
  because: "1.2³ = 1.44 × 1.2 = 1.728. Still negative, but very close to 0."
- do: 'Compute f(1.3) = 2.197 + 1.3 − 3 = 0.497. Sign: +.'
  because: "1.3³ = 1.69 × 1.3 = 2.197. The sign has flipped to positive."
- do: 'Conclude part (b): the sign flips between the columns under 1.2 and 1.3 in the table, so the zero is between 1.2 and 1.3.'
  because: f(1.2) < 0 and f(1.3) > 0, and the theorem applies to this shorter stretch the same way.
a: |-
  (a) f(1) = −1 is negative and f(2) = 7 is positive, so f has at least one zero between 1 and 2.
  (b) The zero is between 1.2 and 1.3.
check: 'Second way, using the general version. A zero of f is an input where x³ + x equals 3. At x = 1.2, x³ + x = 1.728 + 1.2 = 2.928, a little short of 3. At x = 1.3, x³ + x = 2.197 + 1.3 = 3.497, past 3. So x³ + x hits 3 between 1.2 and 1.3, the same stretch. One more plug: f(1.21) = 1.771561 + 1.21 − 3 ≈ −0.018 (rounded), very close to 0, and 1.21 is between 1.2 and 1.3.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - 1
    - 1.1
    - 1.2
    - 1.3
    - 2
    "y":
    - -1
    - -0.569
    - -0.072
    - 0.497
    - 7
  caption: The outputs are negative through the column under 1.2 and positive from the column under 1.3 on, so the zero is trapped between those two columns.
id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/example
asks: Prove a zero exists and narrow its location to consecutive tenths.
plan: Find opposite signs, then test tenths and keep a sign-changing pair.
```

## The trap

Wrong: matching endpoint signs mean no zero. Right: matching signs give no conclusion.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Put a dot below the x-axis and a dot above it. Now join the dots without lifting your pencil. A straight path crosses the axis once. A wiggly path crosses it too, maybe several times. No unbroken path can get from below to above and miss the axis. The crossing point's x-value is a zero.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: -3
      xr:
      - 0
      - 3
      yr:
      - -3
      - 3
      points:
      - - 1
        - -1
        - below
      - - 2
        - 1
        - above
      marks:
      - intercepts
    caption: The dot at x = 1 is below the axis and the dot at x = 2 is above it, so the path between them crosses the axis.
- label: As a story
  text: An elevator starts at basement level 2 and ends at floor 5. It never teleports, so at some moment it passes the ground floor, level 0. You were not watching, and you still know it happened. The clock times are the inputs, the levels are the outputs, and a moment when the elevator is at level 0 is a zero.
- label: With small numbers
  text: Take f(x) = x² − 2. At x = 1 the output is 1 − 2 = −1, which is negative. At x = 2 the output is 4 − 2 = 2, which is positive. So a zero sits between 1 and 2. It is the number whose square is 2, which is √{2} ≈ 1.414 (rounded), and 1.414 is between 1 and 2.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 0
      k: -2
      xr:
      - -3
      - 3
      yr:
      - -3
      - 5
      points:
      - - 1
        - -1
        - (1, −1)
      - - 2
        - 2
        - (2, 2)
    caption: Between the labeled points the curve climbs from below the x-axis to above it, crossing at √{2}.
- label: Why it must be true
  text: Take f(x) = x³ + x − 3. At x = 1 the output is −1. At x = 2 the output is 7. As x slides from 1 to 2, the output slides from −1 to 7 without skipping any number, because the graph has no breaks. The number 0 sits between −1 and 7, so the output lands on 0 at some x along the way.
  visual:
    kind: number_line
    params:
      lo: -1
      hi: 7
      lo_closed: true
      hi_closed: true
      notation: false
      marks:
      - - -1
        - f(1)
      - - 0
        - "0"
      - - 7
        - f(2)
    caption: The outputs run from −1 to 7 with no gaps, and 0 is on the way.
- label: As a rule of thumb
  text: 'Opposite signs: a zero between. Same signs: no promise. One output equal to 0: you already found a zero.'
```

## Ways to say and write it

```quarry-forms
words: If the outputs at two inputs have opposite signs, the polynomial has a zero somewhere between those two inputs.
sentence: A polynomial that is negative at one input and positive at another must equal 0 at some input between them.
math:
- If a < b and f(a) < 0 < f(b), then f(c) = 0 for some c with a < c < b
- If a < b and f(a) > 0 > f(b), then f(c) = 0 for some c with a < c < b
- 'Opposite signs test: f(a) · f(b) < 0'
- The zero c is in the interval (a, b)
- 'Graph words: the curve meets the x-axis somewhere between x = a and x = b'
analogy: An elevator that goes from basement level 2 up to floor 5 has to pass the ground floor on the way.
visual:
  kind: number_line
  params:
    lo: 1
    hi: 2
    lo_closed: false
    hi_closed: false
    notation: true
    marks:
    - - 1
      - f is −
    - - 2
      - f is +
  caption: The output is negative at one end and positive at the other, so a zero is trapped somewhere inside the shaded stretch.
```

## Strategy

```quarry-strategy
title: Keep the guarantee precise
steps:
- A sign change guarantees at least one zero. It does not give the exact zero, and it does not show there is only one.
```

## Going further

```quarry-parts
- title: Read or compute endpoint signs
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1
      - 1.1
      - 1.2
      - 1.3
      - 2
      "y":
      - -1
      - -0.569
      - -0.072
      - 0.497
      - 7
    caption: The outputs are negative through the column under 1.2 and positive from the column under 1.3 on, so the zero is trapped between those two columns.
  plain: |-
    What it asks: Prove a zero lies between two given inputs.

    The table evaluates f(x) = x³ + x − 3. Read the output sign at each input.
  strategy:
    title: The plan
    steps:
    - Confirm the graph is unbroken throughout the interval; a polynomial is.
    - Compute the output at each end. Work out a power before the minus sign in front of it.
    - An output of zero gives an exact zero. Otherwise compare signs.
    - Opposite signs guarantee at least one zero between the inputs; matching signs give no conclusion.
  tips:
  - 'Trap: A minus sign before an even power stays outside the power.'
  - 'Trick: Once the outputs are computed, their signs decide the theorem.'
  facts: []
- title: Read several intervals from a table
  visual:
    kind: fntable
    params:
      in: x
      out: p(x)
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - -14
      - 1
      - 4
      - 1
      - -2
      - 1
      - 16
    caption: Read along the output row and watch for the places where the sign flips.
  plain: |-
    What it asks: Find every guaranteed interval between neighboring table inputs.

    The table evaluates p(x) = x³ − 4x + 1. Each neighboring sign change gives an interval.
  strategy:
    title: The plan
    steps:
    - Read the table in increasing input order.
    - Mark positive, negative or zero beside every output.
    - Record each neighboring pair with opposite signs.
    - Report exact zero entries separately; equal signs give no conclusion.
  tips:
  - 'Trap: Skipping a table column combines intervals that should be checked separately.'
  - 'Trick: Mark signs first, then scan only for sign changes.'
  facts: []
- title: Narrow a zero’s location
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 1
      - 1.1
      - 1.2
      - 1.3
      - 2
      "y":
      - -1
      - -0.569
      - -0.072
      - 0.497
      - 7
    caption: The outputs are negative through the column under 1.2 and positive from the column under 1.3 on, so the zero is trapped between those two columns.
  plain: |-
    What it asks: Trap a zero to the requested interval width.

    Use the table for f(x) = x³ + x − 3 to keep the sign-changing pair of tenths.
  strategy:
    title: The plan
    steps:
    - Start with two outputs of opposite signs.
    - Choose an input inside the interval and evaluate it.
    - If the output is zero, report that exact zero.
    - Otherwise keep the smaller interval whose endpoint signs differ.
    - Repeat to the requested precision and state the final interval.
  tips:
  - 'Trap: Choosing an interval by closeness alone can discard the zero.'
  - 'Trick: Keep the sign-changing pair after every calculation.'
  facts: []
- title: An equation with a nonzero target
  plain: |-
    What it asks: Prove a solution exists when the equation does not equal zero.

    The new function measures the difference between the two sides. Its zero means they are equal.
  strategy:
    title: The plan
    steps:
    - Move the target to the left side and call that expression a new function.
    - Check that the new function is a polynomial.
    - Evaluate it at both endpoints.
    - Opposite signs prove it has a zero, which solves the original equation.
  tips:
  - 'Trap: Testing the original outputs against zero ignores the target.'
  - 'Trick: Subtract the target before doing the sign test.'
  facts: []
```

## Common mistakes

```quarry-counter
- wrong: f(x) = (x − 1)(x − 3) has f(0) = 3 and f(4) = 3. Both are positive, so f has no zero between 0 and 4.
  why: 'The theorem only speaks when the signs are opposite. Matching signs tell you nothing. Here the curve dips below the axis between the two points: f(2) = −1.'
  right: Say no conclusion, then test more inputs or factor. This f has zeros at x = 1 and x = 3, both between 0 and 4.
- wrong: f(x) = x³ − 4x has f(−3) = −15 and f(3) = 15. The signs are opposite, so f has exactly one zero between −3 and 3.
  why: The theorem promises at least one zero, not exactly one. Factoring gives x³ − 4x = x(x − 2)(x + 2), so the zeros are −2, 0 and 2. All three are between −3 and 3.
  right: Say at least one zero. To count them, factor. Testing more inputs finds more sign changes, which only gives a lower count, and it can miss a zero where the graph touches and turns.
- wrong: f(x) = (x − 2)² has f(1) = 1 and f(3) = 1. There is no sign change, so 2 cannot be a zero.
  why: A zero with even multiplicity touches the x-axis and turns back, so the sign is the same on both sides. The sign test cannot see it.
  right: f(2) = 0, so 2 is a zero. A sign change finds zeros where the graph crosses. A zero where the graph only touches needs factoring or a direct plug.
- wrong: y = [[1|x]] is −1 at x = −1 and 1 at x = 1. The signs are opposite, so y = [[1|x]] has a zero between −1 and 1.
  why: This function is not a polynomial. Its graph has a break at x = 0, where the bottom of the fraction would be 0, and it jumps from below the axis to above it without touching. 1 divided by a number is never 0.
  right: Use the theorem only when the graph is unbroken on the whole stretch. Every polynomial qualifies. A fraction with x in the bottom must be checked for breaks first.
```

## Tips

- Memory cue: opposite signs, a zero between. Same signs, no promise.
- Quick test for opposite signs: multiply the two outputs. A negative product means opposite signs, because a product of two numbers is negative only when exactly one of them is negative.
- Write + or − beside every output as you compute it. The flip is then visible at a glance.
- The output that is closer to 0 hints at which end the zero is nearer. Use it to choose the next test input, then let the signs decide.
- Report the result as a stretch: the zero is between 1.2 and 1.3. Give a single number only when an output comes out to exactly 0.
- If an output is exactly 0, stop. That input is a zero and no trapping is needed.
- To check your work, redo it with the constant moved to the other side: a zero of x³ + x − 3 is an input where x³ + x equals 3.

## Reminders

```quarry-remind
- skill: Evaluating a polynomial
  text: Replace every x with the number, do the powers first, then multiply, then add and subtract. For f(x) = x³ + x − 3, f(2) = 2³ + 2 − 3 = 8 + 2 − 3 = 7.
- skill: Powers of a negative number
  text: 'An odd power keeps the minus sign and an even power loses it: (−2)³ = −8 and (−2)² = 4. Put the negative number in parentheses before you raise it to a power.'
- skill: Cubing a decimal
  text: 'Multiply in two stages: 1.2³ = 1.2 × 1.2 × 1.2 = 1.44 × 1.2 = 1.728.'
- skill: Zero of a polynomial
  text: A zero of a polynomial is an input c with f(c) = 0. On the graph a real zero c marks the point (c, 0), where the curve meets the x-axis. For f(x) = (x − 1)(x − 3), the zeros are 1 and 3.
- skill: Sign and position
  text: A positive output puts the point above the x-axis. A negative output puts it below. f(1) = −1 means the point (1, −1) is below the axis.
- skill: Multiplicity at a zero
  text: 'An odd multiplicity crosses the x-axis, so the sign changes there. An even multiplicity touches and turns, so the sign stays the same: (x − 2)² is positive on both sides of 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: two outputs, read the signs'
  q: A polynomial g has g(2) = −5 and g(3) = 4. Another polynomial h has h(2) = 6 and h(3) = 4. For each one, does the Intermediate Value Theorem promise a zero between 2 and 3?
  steps:
  - do: 'Say what the question asks: is there surely an input between 2 and 3 whose output is 0?'
    because: A zero of a polynomial is an input that gives output 0.
  - do: 'For g, write the signs: g(2) = −5 is negative, g(3) = 4 is positive.'
    because: Only the signs matter for the theorem.
  - do: 'Conclude for g: the signs are opposite, so g has at least one zero between 2 and 3.'
    because: g is a polynomial, so its graph is unbroken and must cross the x-axis on the way from below to above.
  - do: 'For h, write the signs: h(2) = 6 is positive, h(3) = 4 is positive.'
    because: Both points are above the x-axis.
  - do: 'Conclude for h: the signs match, so the theorem promises nothing. There may be a zero between 2 and 3, or there may not.'
    because: A curve can stay above the axis the whole way, or dip below and come back. Two points on the same side cannot tell you which.
  a: |-
    g: yes, at least one zero between 2 and 3.
    h: no promise either way.
  check: Product test. g(2) · g(3) = (−5)(4) = −20, which is negative, so the signs are opposite. h(2) · h(3) = (6)(4) = 24, which is positive, so the signs match.
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-1-two-outputs-read-the-signs
  asks: Use endpoint signs to decide what the theorem guarantees.
  plan: Check that the graph is unbroken, find the output at each end, then compare the signs.
- title: 'Rung 2: reading sign changes from a table'
  q: The table shows values of the polynomial p(x) = x³ − 4x + 1. Between which neighboring inputs in the table must p have a zero?
  visual:
    kind: fntable
    params:
      in: x
      out: p(x)
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - -14
      - 1
      - 4
      - 1
      - -2
      - 1
      - 16
    caption: Read along the output row and watch for the places where the sign flips.
  steps:
  - do: 'Say what the question asks: no output in the table is 0, so look for neighbors in the output row with opposite signs.'
    because: Each pair of neighbors with opposite signs traps a zero between their inputs.
  - do: 'Write the sign of each output, left to right: −, +, +, +, −, +, +.'
    because: The outputs are −14, 1, 4, 1, −2, 1, 16.
  - do: Mark the flips. The sign changes from the column under −3 to the column under −2, from the column under 0 to the column under 1, and from the column under 1 to the column under 2.
    because: Those are the three places where a − sits next to a +.
  - do: 'Conclude: p has at least one zero in each of those three stretches.'
    because: p is a polynomial, so the theorem applies to each pair of neighbors separately.
  a: |-
    Between −3 and −2.
    Between 0 and 1.
    Between 1 and 2.
  check: 'Product test on each pair of neighbors: (−14)(1) = −14, (1)(4) = 4, (4)(1) = 4, (1)(−2) = −2, (−2)(1) = −2, (1)(16) = 16. Exactly three products are negative, and they are the same three pairs. Recomputing one table entry: p(1) = 1 − 4 + 1 = −2, which matches the column under 1.'
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-2-reading-sign-changes-from-a-table
  asks: List guaranteed intervals between neighboring table inputs.
  plan: Read output signs left to right and record each change.
- title: 'Rung 3: compute the two outputs yourself'
  q: Show that f(x) = 2x³ − 3x² + 2x − 3 has a zero between 1 and 2.
  steps:
  - do: 'Say what the question asks: prove there is an input between 1 and 2 whose output is 0.'
    because: You do not have to find the zero, only show that it exists.
  - do: 'Compute f(1) = 2(1) − 3(1) + 2(1) − 3 = 2 − 3 + 2 − 3 = −2. Sign: −.'
    because: "1³ = 1 and 1² = 1, so each term is its coefficient."
  - do: 'Compute f(2) = 2(8) − 3(4) + 2(2) − 3 = 16 − 12 + 4 − 3 = 5. Sign: +.'
    because: "2³ = 8 and 2² = 4. Powers first, then multiply, then add and subtract."
  - do: 'Conclude: f(1) < 0 and f(2) > 0, and f is a polynomial, so f has at least one zero between 1 and 2.'
    because: This is the Intermediate Value Theorem, zero version.
  a: f(1) = −2 and f(2) = 5 have opposite signs, so f has at least one zero between 1 and 2.
  check: 'Second way: factor by grouping. 2x³ − 3x² + 2x − 3 = x²(2x − 3) + 1(2x − 3) = (2x − 3)(x² + 1). Setting 2x − 3 = 0 finds the one input that makes that bracket zero: x = [[3|2]] = 1.5. The other bracket, x² + 1, is never 0 because x² is never negative. Plug back in: f(1.5) = 2(3.375) − 3(2.25) + 2(1.5) − 3 = 6.75 − 6.75 + 3 − 3 = 0. The zero is 1.5, and 1.5 is between 1 and 2.'
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-3-compute-the-two-outputs-yourself
  asks: Use endpoint signs to decide what the theorem guarantees.
  plan: Check that the graph is unbroken, find the output at each end, then compare the signs.
- title: 'Rung 4: the same-sign trap'
  q: Let f(x) = (x − 1)(x − 3). Compute f(0) and f(4). Does the Intermediate Value Theorem say that f has no zero between 0 and 4?
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 2
      k: -1
      xr:
      - -1
      - 5
      yr:
      - -2
      - 5
      points:
      - - 0
        - 3
        - (0, 3)
      - - 4
        - 3
        - (4, 3)
      - - 2
        - -1
        - (2, −1)
      - - 1
        - 0
        - "1"
      - - 3
        - 0
        - "3"
    caption: Both end points are above the x-axis, yet the curve dips below the axis between them and meets it twice.
  steps:
  - do: 'Say what the question asks: the two outputs will tell you the signs at the ends. Then decide what, if anything, the theorem says.'
    because: The theorem is a promise only when the signs are opposite.
  - do: 'Compute f(0) = (0 − 1)(0 − 3) = (−1)(−3) = 3. Sign: +.'
    because: A negative times a negative is positive.
  - do: 'Compute f(4) = (4 − 1)(4 − 3) = (3)(1) = 3. Sign: +.'
    because: Both brackets are positive at x = 4.
  - do: 'Conclude: the signs match, so the theorem says nothing about the stretch from 0 to 4. It does not say there is no zero.'
    because: Two points on the same side of the axis do not show what the curve does between them.
  - do: 'Test one input between them: f(2) = (2 − 1)(2 − 3) = (1)(−1) = −1. Sign: −.'
    because: A new test point can uncover a hidden sign change.
  - do: Now use the theorem twice. From x = 0 to x = 2 the sign goes + to −, so there is a zero between 0 and 2. From x = 2 to x = 4 the sign goes − to +, so there is a zero between 2 and 4.
    because: Each shorter stretch has opposite signs at its ends.
  a: |-
    f(0) = 3 and f(4) = 3.
    No. Matching signs give no conclusion. In fact f has two zeros between 0 and 4.
  check: 'Second way: read the zeros from the factored form. The factor (x − 1) gives a zero at x = 1 and the factor (x − 3) gives a zero at x = 3. The zero 1 is between 0 and 2, and the zero 3 is between 2 and 4, matching the two sign changes.'
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-4-the-same-sign-trap
  asks: Decide what equal endpoint signs allow you to conclude.
  plan: Compute both outputs, then distinguish a guarantee from a claim that no zero exists.
- title: 'Rung 5: find the two integers yourself'
  q: Find two consecutive integers that trap a zero of f(x) = x³ + 2x + 5.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -2
      - -1
      - 0
      - 1
      "y":
      - -7
      - 2
      - 5
      - 8
    caption: The only sign flip in the output row is between the columns under −2 and −1.
  steps:
  - do: 'Say what the question asks: find inputs such as 4 and 5, or −3 and −2, whose outputs have opposite signs.'
    because: Opposite signs at consecutive integers trap a zero between them.
  - do: 'Start at 0: f(0) = 0 + 0 + 5 = 5. Sign: +.'
    because: "0 is the quickest input to compute."
  - do: 'Try 1: f(1) = 1 + 2 + 5 = 8. Sign: +. The outputs are growing, so going right will not help.'
    because: For any positive x, the terms x³ and 2x are positive, so the output is more than 5. No zero can be to the right of 0.
  - do: 'Go left. f(−1) = (−1)³ + 2(−1) + 5 = −1 − 2 + 5 = 2. Sign: +.'
    because: 'An odd power of a negative number is negative: (−1)³ = −1.'
  - do: 'Keep going left. f(−2) = (−2)³ + 2(−2) + 5 = −8 − 4 + 5 = −7. Sign: −.'
    because: (−2)³ = −8. The sign has flipped.
  - do: 'Conclude: f(−2) < 0 and f(−1) > 0, so a zero lies between −2 and −1.'
    because: f is a polynomial and the signs at the two ends are opposite.
  a: A zero lies between −2 and −1.
  check: 'Second way, using the general version. A zero of f is an input where x³ + 2x equals −5. At x = −2, x³ + 2x = −8 − 4 = −12. At x = −1, x³ + 2x = −1 − 2 = −3. The target −5 is between −12 and −3, so it is hit between −2 and −1. One more plug: f(−1.5) = −3.375 − 3 + 5 = −1.375, negative, while f(−1) = 2 is positive, so the zero is between −1.5 and −1, inside the stretch found.'
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-5-find-the-two-whole-numbers-yourself
  asks: Find a sign-changing interval at the requested precision.
  plan: Try inputs in order, then keep consecutive endpoints with opposite output signs.
- title: 'Rung 6: narrow the trap to one tenth'
  q: The polynomial f(x) = x³ − 3x − 5 has a zero between 2 and 3. Find two tenths next to each other, such as 2.6 and 2.7, that the zero lies between.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 2
      - 2.1
      - 2.2
      - 2.3
      - 3
      "y":
      - -3
      - -2.039
      - -0.952
      - 0.267
      - 13
    caption: The outputs stay negative through the column under 2.2 and turn positive in the column under 2.3.
  steps:
  - do: 'Say what the question asks: shrink the stretch from 2 to 3 down to a stretch one tenth wide that still has opposite signs at its ends.'
    because: A shorter trap pins the zero down more closely.
  - do: Confirm the starting trap. f(2) = 8 − 6 − 5 = −3, sign −. f(3) = 27 − 9 − 5 = 13, sign +.
    because: Never trust a claimed trap without checking the two signs.
  - do: Decide where to start. The output −3 is closer to 0 than 13 is, so begin near x = 2 and step right by tenths.
    because: A hint for where to look first. The sign check is what decides.
  - do: 'Compute f(2.1) = 9.261 − 6.3 − 5 = −2.039. Sign: −.'
    because: "2.1³ = 4.41 × 2.1 = 9.261, and 3 × 2.1 = 6.3."
  - do: 'Compute f(2.2) = 10.648 − 6.6 − 5 = −0.952. Sign: −.'
    because: "2.2³ = 4.84 × 2.2 = 10.648, and 3 × 2.2 = 6.6."
  - do: 'Compute f(2.3) = 12.167 − 6.9 − 5 = 0.267. Sign: +.'
    because: "2.3³ = 5.29 × 2.3 = 12.167, and 3 × 2.3 = 6.9. The sign has flipped."
  - do: 'Conclude: f(2.2) < 0 and f(2.3) > 0, so the zero is between 2.2 and 2.3.'
    because: The theorem applies to the stretch from 2.2 to 2.3 the same way it applied from 2 to 3.
  a: The zero is between 2.2 and 2.3.
  check: 'Second way, using the general version. A zero of f is an input where x³ − 3x equals 5. At x = 2.2, x³ − 3x = 10.648 − 6.6 = 4.048, short of 5. At x = 2.3, x³ − 3x = 12.167 − 6.9 = 5.267, past 5. So 5 is hit between 2.2 and 2.3. One more plug: f(2.28) = 11.852352 − 6.84 − 5 ≈ 0.012 (rounded), very close to 0, and 2.28 is between 2.2 and 2.3.'
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-6-narrow-the-trap-to-one-tenth
  asks: Find a sign-changing interval at the requested precision.
  plan: Try inputs in order, then keep consecutive endpoints with opposite output signs.
- title: 'Rung 7: an equation whose target is not 0'
  q: Does the equation x³ − x = 4 have a solution between 1 and 2?
  steps:
  - do: 'Say what the question asks: is there an input between 1 and 2 that makes x³ − x come out to exactly 4?'
    because: A solution of an equation is an input that makes both sides equal.
  - do: 'Move the 4 to the left side: x³ − x − 4 = 0. Name the left side h(x) = x³ − x − 4.'
    because: 'Subtracting 4 from both sides turns the question into: does h have a zero between 1 and 2? The sign test works on zeros.'
  - do: 'Compute h(1) = 1 − 1 − 4 = −4. Sign: −.'
    because: Replace every x with 1.
  - do: 'Compute h(2) = 8 − 2 − 4 = 2. Sign: +.'
    because: Replace every x with 2, powers first.
  - do: 'Conclude: h is a polynomial with h(1) < 0 and h(2) > 0, so h has a zero between 1 and 2. That zero is a solution of x³ − x = 4.'
    because: h(c) = 0 means c³ − c − 4 = 0, which is the same as c³ − c = 4.
  a: Yes. The equation x³ − x = 4 has at least one solution between 1 and 2.
  check: 'Second way, using the general version without moving the 4. Let g(x) = x³ − x. Then g(1) = 0 and g(2) = 6. The target 4 is between 0 and 6, so g takes the value 4 at some input between 1 and 2. A closer look: g(1.7) = 4.913 − 1.7 = 3.213, below 4, and g(1.8) = 5.832 − 1.8 = 4.032, a little above 4, so the solution is between 1.7 and 1.8, inside the stretch from 1 to 2.'
  id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/rung-7-an-equation-whose-target-is-not-0
  asks: Prove whether the equation has a solution in the interval.
  plan: Subtract the target, evaluate the resulting polynomial at both ends, then compare signs.
- id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/decimal-ends
  title: 'Rung 8: decimal ends'
  q: Show that f(x) = x³ − 40x + 2 has a zero between 0.02 and 0.2.
  hints:
  - Compute the output at each end, powers first. Cubing 0.02 gives a number with six decimal places.
  - Only the two signs matter. Opposite signs trap a zero.
  steps:
  - do: 'Say what the question asks: prove there is an input between 0.02 and 0.2 whose output is 0.'
    because: You do not have to find the zero, only show that it exists.
  - do: 'Cube 0.02: 0.02 × 0.02 = 0.0004, then 0.0004 × 0.02 = 0.000008.'
    because: "2 × 2 × 2 = 8, and each 0.02 has two decimal places, so the answer has six."
  - do: 'Compute f(0.02) = 0.000008 − 40(0.02) + 2 = 0.000008 − 0.8 + 2 = 1.200008. Sign: +.'
    because: "40 × 0.02 = 0.8. The output is positive, so the graph is above the x-axis at x = 0.02."
  - do: 'Compute f(0.2) = 0.008 − 40(0.2) + 2 = 0.008 − 8 + 2 = −5.992. Sign: −.'
    because: "0.2³ = 0.2 × 0.2 × 0.2 = 0.008, and 40 × 0.2 = 8. The output is negative, so the graph is below the x-axis at x = 0.2."
  - do: 'Conclude: f is a polynomial, f(0.02) > 0 and f(0.2) < 0, so f has at least one zero between 0.02 and 0.2.'
    because: This is the Intermediate Value Theorem, zero version. Opposite signs at the two ends of an unbroken curve force a crossing between them.
  a: f(0.02) = 1.200008 is positive and f(0.2) = −5.992 is negative, so f has at least one zero between 0.02 and 0.2.
  check: Narrow it with one more pair. f(0.05) = 0.000125 − 2 + 2 = 0.000125, which is positive. f(0.06) = 0.000216 − 2.4 + 2 = −0.399784, which is negative. So the zero is between 0.05 and 0.06, inside the stretch from 0.02 to 0.2.
  visual:
    kind: note
    params:
      lines:
      - f(0.02) = 1.200008, positive
      - f(0.05) = 0.000125, positive
      - f(0.06) = −0.399784, negative
      - f(0.2) = −5.992, negative
    caption: The sign flips between 0.05 and 0.06, inside the stretch from 0.02 to 0.2.
  asks: Use endpoint signs to decide what the theorem guarantees.
  plan: Check that the graph is unbroken, find the output at each end, then compare the signs.
- id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/ladder/a-minus-sign-in-front-of-an-even-power
  title: 'Rung 9: a minus sign in front of an even power'
  q: Show that g(x) = −x^{4} + 20 has a zero between 2 and 3.
  hints:
  - 'Do the power before the minus sign: at x = 2, −x^{4} is −(2^{4}), which is −16.'
  - Opposite signs at the two ends trap a zero.
  steps:
  - do: 'Say what the question asks: prove there is an input between 2 and 3 whose output is 0.'
    because: Two outputs with opposite signs are enough.
  - do: 'Compute g(2) = −(2^{4}) + 20 = −16 + 20 = 4. Sign: +.'
    because: "2^{4} = 2 · 2 · 2 · 2 = 16. The power comes first, then the minus sign in front."
  - do: 'Compute g(3) = −(3^{4}) + 20 = −81 + 20 = −61. Sign: −.'
    because: "3^{4} = 3 · 3 · 3 · 3 = 81."
  - do: 'Conclude: g is a polynomial, g(2) > 0 and g(3) < 0, so g has at least one zero between 2 and 3.'
    because: The graph goes from above the x-axis to below it without a break, so it crosses the axis on the way. The theorem works for + then − as well as for − then +.
  a: g(2) = 4 is positive and g(3) = −61 is negative, so g has at least one zero between 2 and 3.
  check: 'Second way, using the general version. A zero of g is an input where x^{4} equals 20. At x = 2, x^{4} = 16, short of 20. At x = 3, x^{4} = 81, past 20. So x^{4} hits 20 between 2 and 3. One more pair: g(2.1) = −19.4481 + 20 = 0.5519 and g(2.2) = −23.4256 + 20 = −3.4256, so the zero is between 2.1 and 2.2.'
  visual:
    kind: note
    params:
      lines:
      - g(2) = 4, positive
      - g(2.1) = 0.5519, positive
      - g(2.2) = −3.4256, negative
      - g(3) = −61, negative
    caption: The sign flips between 2.1 and 2.2, inside the stretch from 2 to 3.
  asks: Use endpoint signs to decide what the theorem guarantees.
  plan: Check that the graph is unbroken, find the output at each end, then compare the signs.
```

## Flash cards

```quarry-flash
- id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/flash/a-polynomial-f-has-f-a-negative
  q: A polynomial f has f(a) negative and f(b) positive, with a < b. What does the Intermediate Value Theorem promise?
  a: 'At least one zero between them: a number c with a < c < b and f(c) = 0. A thermometer that goes from below zero to above zero must read exactly 0 on the way, and an unbroken graph does the same.'
- id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/flash/for-the-polynomial-f-x-x3
  q: For the polynomial f(x) = x³ − x − 1, f(1) = −1 and f(2) = 5. What can you conclude?
  a: The signs are opposite (− then +), so f has at least one zero between 1 and 2. The theorem does not say exactly where the zero is, only that it is there.
- id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/flash/a-polynomial-is-positive-at-x
  q: A polynomial is positive at x = 0 and positive at x = 4. Does that prove there is no zero between 0 and 4?
  a: No. Matching signs promise nothing. f(x) = (x − 1)(x − 3) is positive at 0 and at 4, yet it has zeros at 1 and 3. Write no conclusion and test more inputs.
- id: college-algebra/graphs-of-polynomial-functions/the-intermediate-value-theorem/flash/a-polynomial-has-f-1-negative-and
  q: A polynomial has f(1) negative and f(2) positive. You test the middle and find f(1.5) is positive. Which piece do you keep to narrow down the zero?
  a: Keep the piece from 1 to 1.5. Its two ends have opposite signs (− at 1, + at 1.5), so a zero is between 1 and 1.5.
```

## What to keep

- What a test asks from this lesson: show that a polynomial has a zero between two given inputs. Compute the two outputs, write the sign of each, and finish with the sentence: the signs are opposite, so by the Intermediate Value Theorem there is at least one zero between them.
- Powers first. A minus sign in front waits until after the power: −2^{4} is −16. A decimal cubed has three times as many decimal places: 0.02³ = 0.000008.
- Matching signs prove nothing either way.
