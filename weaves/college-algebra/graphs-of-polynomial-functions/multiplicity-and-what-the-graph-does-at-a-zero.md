---
id: "0aada7d8-1df3-54b0-8f29-69eaa32d18ac"
slug: multiplicity-and-what-the-graph-does-at-a-zero
title: Multiplicity and what the graph does at a zero
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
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
    claim: The number of times a factor appears in the factored form is the multiplicity of its zero; the graph crosses the x-axis at a zero of odd multiplicity and touches and turns at a zero of even multiplicity.
---

# Multiplicity and what the graph does at a zero

## In plain words

**The big picture.** Predict how a graph meets the x-axis at each zero. After finding zeros, count how often each factor appears. Odd counts cross; even counts touch and turn. Next, use output signs to locate zeros that are harder to find.

A graph can cross the x-axis like a bird diving through water, or touch and turn like a stone skipping off it. **Multiplicity** counts how many times a zero’s factor appears. An odd count makes a crossing; an even count makes a touch and turn. Larger counts make the curve flatter near that zero.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  b: 1
  h: 2
  k: 0
  xr:
  - 0
  - 4
  yr:
  - -3
  - 4
  compare:
    fn: cube
    a: 1
    b: 1
    h: 2
    k: 0
  points:
  - - 2
    - 0
    - zero at x = 2
caption: 'Both graphs have a zero at x = 2: the solid one, y = (x − 2)², touches the axis and turns back, and the dashed one, y = (x − 2)³, flattens and crosses.'
```

![The graph of y = (x − 2)² for x from 0 to 4, solid, beside y = (x − 2)³, dashed.](./assets/diagrams/multiplicity-and-what-the-graph-does-at-a-zero-picture-1.svg)

## Why it works

Close to a zero at x = c, every other factor keeps its sign, so only (x − c)^{m} can change the sign of the output. Left of c, x − c is negative. Right of c, it is positive. An odd power of a negative number is negative, so the output changes sign and the graph crosses. An even power of a negative number is positive, so the sign is the same on both sides and the graph touches and turns back. The flattening comes from small numbers: 0.1² = 0.01 and 0.1³ = 0.001, so a higher power pins the graph closer to the axis.

## The rule

Let c be a zero of a polynomial f that is not the constant 0. If the factor (x − c) appears exactly m times in the factored form of f(x), then c has multiplicity m. [src:openstax] Odd m: the graph crosses the x-axis at x = c. Even m: the graph touches the x-axis at x = c and turns back. [src:openstax] The larger m is, the flatter the graph lies near x = c.

## How to do it

1. Use the zero-product rule on f(x) = x(x − 3)²(x + 2)³. Solve x = 0, x − 3 = 0 and x + 2 = 0 to get the zeros 0, 3 and −2. These are the inputs where a factor becomes zero.
2. Use the multiplicity rule: count how often each zero’s factor appears. The lone x counts once, (x − 3)² counts twice and (x + 2)³ counts three times. Thus 0 has multiplicity 1, 3 has multiplicity 2 and −2 has multiplicity 3.
3. Apply odd crosses and even touches. At 0, multiplicity 1 gives a crossing; at 3, multiplicity 2 gives a touch and turn; at −2, multiplicity 3 gives a flattened crossing. Odd powers change sign across a zero; even powers keep the same sign.
4. Check the count using the product’s degree: x · x² · x³ = x^{6}, and 1 + 2 + 3 = 6. All factors here are powers of x − c, so their multiplicities account for the whole degree.
5. Check the predicted crossings with signs on both sides, without passing another zero. Around −2, f(−3) = 108 and f(−1) = −16 have opposite signs. Around 0, f(−1) = −16 and f(1) = 108 have opposite signs. Around 3, f(2) = 128 and f(4) = 864 are both positive, which agrees with a touch and turn.

## Table

```quarry-table
head:
- Multiplicity
- Odd or even
- What the graph does at the zero
- Close up it looks like, for some number A ≠ 0
rows:
- - "1"
  - odd
  - crosses at a slant
  - y = A(x − c)
- - "2"
  - even
  - touches and turns back
  - y = A(x − c)²
- - "3"
  - odd
  - flattens, then crosses
  - y = A(x − c)³
- - "4, 6, 8"
  - even
  - touches and turns back, flatter than a parabola
  - y = A(x − c)^{m}, m = 4, 6, 8
- - "5, 7, 9"
  - odd
  - flattens even more, then crosses
  - y = A(x − c)^{m}, m = 5, 7, 9
```

## Worked example

```quarry-example
title: Three zeros, three different behaviors
q: For f(x) = x(x − 3)²(x + 2)³, find each zero, its multiplicity, and whether the graph crosses the x-axis there or touches it and turns back.
steps:
- do: 'Say what the question asks: find every input that makes the output 0, count how many times each one''s factor appears, and use that count to say what the graph does at that spot.'
  because: A zero of a polynomial is an input whose output is 0, and the multiplicity is the count of its factor.
- do: 'List the factors with their exponents: x has exponent 1, (x − 3) has exponent 2, and (x + 2) has exponent 3.'
  because: No exponent written means the factor appears once, so the lone x counts once.
- do: 'Set x = 0. This finds the input that makes the first factor zero. Plug it back in: f(0) = 0 · (0 − 3)² · (0 + 2)³ = 0 · 9 · 8 = 0. So 0 is a zero with multiplicity 1.'
  because: The factor x is the same as (x − 0), and one zero factor makes the whole product 0.
- do: 'Set x − 3 = 0, so x = 3. This finds the input that makes the second factor zero. Plug it back in: f(3) = 3 · (0)² · (5)³ = 3 · 0 · 125 = 0. So 3 is a zero with multiplicity 2.'
  because: The exponent on (x − 3) is 2.
- do: 'Set x + 2 = 0, so x = −2. This finds the input that makes the third factor zero. Plug it back in: f(−2) = (−2) · (−5)² · (0)³ = (−2) · 25 · 0 = 0. So −2 is a zero with multiplicity 3.'
  because: The exponent on (x + 2) is 3.
- do: 'Sort the multiplicities into odd and even. At x = 0 the multiplicity is 1, odd: the graph crosses at a slant. At x = 3 it is 2, even: the graph touches and turns back. At x = −2 it is 3, odd: the graph flattens, then crosses.'
  because: An odd count of the factor lets the sign of the output change across the zero. An even count does not.
- do: 'Add the multiplicities: 1 + 2 + 3 = 6. Multiply the leading pieces: x · x² · x³ = x^{6}, so the degree is 6. The two numbers match.'
  because: When every factor has the form (x − c), the multiplicities add up to the degree, so no zero was missed.
a: |-
  x = −2: multiplicity 3, the graph flattens and crosses.
  x = 0: multiplicity 1, the graph crosses at a slant.
  x = 3: multiplicity 2, the graph touches the x-axis and turns back.
check: 'Plug in a number on each side of every zero and watch the sign. The table shows the values. f(−3) = (−3)(−6)²(−1)³ = (−3)(36)(−1) = 108 and f(−1) = (−1)(−4)²(1)³ = −16: positive, then negative, so the graph crosses at −2. f(−1) = −16 and f(1) = (1)(−2)²(3)³ = 108: negative, then positive, so it crosses at 0. f(2) = (2)(−1)²(4)³ = 128 and f(4) = (4)(1)²(6)³ = 864: positive on both sides, so it touches at 3 and turns back.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -3
    - -2
    - -1
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 108
    - 0
    - -16
    - 0
    - 108
    - 128
    - 0
    - 864
    solve: 0
  caption: 'The three highlighted 0s are the zeros: the outputs beside −2 and beside 0 have opposite signs, and the outputs on both sides of 3 are positive.'
id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/example
asks: Find each zero, its multiplicity and its behavior.
plan: Solve each factor, read its power, then use odd for crossing and even for touch.
```

## The trap

Wrong: cross at every zero. Right: cross at odd multiplicity and touch at even multiplicity.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'The picture shows two graphs with a zero at x = 2. The dashed line y = x − 2 has the factor once: it cuts through the axis at a slant. The solid parabola y = (x − 2)² has the factor twice: it comes down, touches the axis at one point and goes back up. The cubic y = (x − 2)³, in the picture at the top of this lesson, has the factor three times: it levels off against the axis, then slips through. Zoom in on a zero of multiplicity m of any polynomial other than the constant 0 and you see y = (x − c)^{m} stretched, and possibly flipped upside down; these three pictures are m = 1, 2 and 3.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 2
      k: 0
      xr:
      - 0
      - 4
      yr:
      - -2
      - 4
      compare:
        fn: identity
        a: 1
        b: 1
        h: 2
        k: 0
      points:
      - - 2
        - 0
        - zero at x = 2
    caption: At the same zero, the dashed line crosses the axis and the solid parabola only touches it.
- label: As a story
  text: 'The x-axis is the surface of a pond. A diving bird is an odd multiplicity: it goes through the surface and ends up on the other side. A skipping stone is an even multiplicity: it meets the surface and comes back up on the side it came from. A higher multiplicity is a plane on a long, low approach: it skims close to the surface for a while before it does its move.'
- label: With small numbers
  text: 'Stand close to the zero of y = (x − 2)², at x = 1.9 and at x = 2.1. The table shows the outputs: (−0.1)² = 0.01 and (0.1)² = 0.01. Both are positive, so the graph is above the axis on both sides. It only touched. Now cube instead of square: (−0.1)³ = −0.001 and (0.1)³ = 0.001. One is negative and one is positive, so the graph crossed. Notice how small 0.001 is next to 0.1. That smallness is the flattening.'
  visual:
    kind: fntable
    params:
      in: x
      out: (x − 2)²
      x:
      - 1.8
      - 1.9
      - 2
      - 2.1
      - 2.2
      "y":
      - 0.04
      - 0.01
      - 0
      - 0.01
      - 0.04
      solve: 0
    caption: The outputs on both sides of the zero at x = 2 are positive, so the graph never gets below the axis there.
- label: Why it must be true
  text: Write (x − c)^{m} as m copies of (x − c) multiplied together. To the left of c, every copy is negative. Negatives cancel in pairs, because two negatives multiply to a positive. With an even number of copies, every negative has a partner, so the product is positive, the same sign it has on the right of c. With an odd number of copies, one negative is left without a partner, so the product is negative, and the sign flips as you pass c.
- label: As a rule of thumb
  text: Odd goes through. Even bounces. Bigger exponent, flatter landing. Say it while you point at each exponent in the factored form.
```

## Ways to say and write it

```quarry-forms
words: 'Say: three is a zero of multiplicity two. Some people say: three is a double zero, or three is a repeated zero.'
sentence: The factor (x − 3) appears twice in the factored form, so 3 is a zero of multiplicity 2, and the graph touches the x-axis at 3 and turns back.
math:
- (x − 3)² is a factor of f(x) and (x − 3)³ is not
- f(x) = (x − 3)²·q(x) with q(3) ≠ 0
- 'zero: x = 3, multiplicity 2'
- 'graph words: touches the x-axis at (3, 0) and turns back'
analogy: 'One guest whose name is written twice on the list: one person, counted twice.'
visual:
  kind: graph
  params:
    fn: square
    a: 1
    b: 1
    h: 3
    k: 0
    xr:
    - 0
    - 6
    yr:
    - -2
    - 6
    points:
    - - 3
      - 0
      - zero 3, multiplicity 2
  caption: The graph of y = (x − 3)² meets the x-axis at one point, x = 3, and stays on the same side of the axis.
```

## Strategy

```quarry-strategy
title: Check the total
steps:
- When every factor has the form x − c, the multiplicities add to the degree. A factor with no real zero, such as x² + 4, also adds to the degree.
```

## Going further

```quarry-parts
- title: 'Multiplicity 1: crosses at a slant'
  plain: |-
    What it asks: Describe the crossing at a simple zero.

    A factor appearing once changes sign at its zero. Close up, the curve looks like a slanted line.
  facts:
  - 'Factor: (x − c), with no exponent written'
  - "1 is odd, so the graph crosses"
  - 'Close up it looks like a slanted line through (c, 0): y = A(x − c) for some number A ≠ 0'
  - Sometimes called a simple zero
  visual:
    kind: graph
    params:
      fn: identity
      a: 1
      b: 1
      h: 2
      k: 0
      xr:
      - 0
      - 4
      yr:
      - -2
      - 2
      points:
      - - 2
        - 0
        - crosses at a slant
    caption: The line y = x − 2 goes through the x-axis at x = 2 without leveling off.
  example:
    title: Two zeros of multiplicity 1
    q: What does the graph of f(x) = (x + 1)(x − 4) do at each zero?
    steps:
    - do: 'Say what is asked: find the inputs that make the output 0, then say whether the graph crosses or touches at each one.'
      because: The zeros are where the graph meets the x-axis, and the multiplicity decides what happens there.
    - do: 'Set x + 1 = 0, so x = −1. Set x − 4 = 0, so x = 4. Each step finds the input that makes one factor zero. Plug back in: f(−1) = (0)(−5) = 0 and f(4) = (5)(0) = 0.'
      because: Each factor (x − c) gives a zero at x = c.
    - do: Read the exponents. Neither factor has one written, so both multiplicities are 1.
      because: No exponent written means the factor appears once.
    - do: "1 is odd, so the graph crosses the x-axis at a slant at both zeros."
      because: An odd multiplicity changes the sign of the output across the zero.
    a: |-
      x = −1: multiplicity 1, crosses at a slant.
      x = 4: multiplicity 1, crosses at a slant.
    check: f(−2) = (−1)(−6) = 6, f(0) = (1)(−4) = −4 and f(5) = (6)(1) = 6. The signs go positive, negative, positive, so the graph changes sides at −1 and again at 4.
    id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/parts/multiplicity-1-crosses-at-a-slant/example
    asks: Find what the graph does at each zero.
    plan: Solve each factor, read its power, then use odd for crossing and even for touch.
  strategy:
    title: The plan
    steps:
    - Solve the factor equal to zero.
    - Read its power and decide whether it is odd or even.
    - State crossing or touch, with flattening when the power exceeds one.
    - Check the outputs just to either side.
  tips:
  - 'Trap: The coefficient changes height; the exponent counts repeated factors.'
  - 'Trick: Combine repeated factors before deciding odd or even.'
- title: 'Multiplicity 2: touches and turns back'
  plain: |-
    What it asks: Describe a touch at a double zero.

    A squared factor has the same sign on both sides of its zero. The curve touches and turns like a bouncing ball.
  facts:
  - 'Factor: (x − c)²'
  - "2 is even, so the output has the same sign on both sides of c"
  - 'Close up it looks like y = A(x − c)² for some number A ≠ 0: the parabola y = (x − c)² stretched, and upside down when A < 0'
  - Sometimes called a double zero
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      b: 1
      h: -3
      k: 0
      xr:
      - -6
      - 0
      yr:
      - -5
      - 2
      points:
      - - -3
        - 0
        - touches from below
    caption: The graph of y = −(x + 3)² rises to the x-axis at x = −3, touches it, and goes back down.
  example:
    title: A bounce from below
    q: What does the graph of f(x) = −(x + 3)² do at its zero?
    steps:
    - do: 'Say what is asked: find the input that makes the output 0, then decide between crossing and touching.'
      because: That is what the factored form tells you.
    - do: 'Set x + 3 = 0, so x = −3. This finds the input that makes the factor zero. Plug back in: f(−3) = −(0)² = 0.'
      because: The factor (x + 3) is (x − (−3)), so its zero is −3.
    - do: 'Read the exponent: 2. The multiplicity is 2, which is even, so the graph touches the x-axis and turns back.'
      because: An even power gives the same sign on both sides of the zero.
    - do: Look at the minus sign out front. It makes every other output negative, so the graph touches the axis from below.
      because: A square is never negative, and the minus sign in front flips it to never positive.
    a: |-
      Zero: x = −3, multiplicity 2.
      The graph touches the x-axis at (−3, 0) from below and turns back down.
    check: f(−4) = −(−1)² = −1 and f(−2) = −(1)² = −1. Both outputs are negative, so the graph is below the axis on both sides of −3. It touched and did not cross.
    id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/parts/multiplicity-2-touches-and-turns-back/example
    asks: Find what the graph does at its zero.
    plan: Solve the factor and read its power, then use the minus sign in front to say whether the graph is above or below the axis.
  strategy:
    title: The plan
    steps:
    - Solve the factor equal to zero.
    - Read its power and decide whether it is odd or even.
    - State crossing or touch, with flattening when the power exceeds one.
    - Check the outputs just to either side.
  tips:
  - 'Trap: The coefficient changes height; the exponent counts repeated factors.'
  - 'Trick: Combine repeated factors before deciding odd or even.'
- title: 'Multiplicity 3: flattens, then crosses'
  plain: |-
    What it asks: Describe a flattened crossing at a triple zero.

    A cubed factor changes sign and lies flat at its zero. The curve crosses after flattening.
  facts:
  - 'Factor: (x − c)³'
  - "3 is odd, so the graph crosses"
  - 'Close up it looks like y = A(x − c)³ for some number A ≠ 0: flat where it meets the axis, then through'
  - Sometimes called a triple zero
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      b: 1
      h: 1
      k: 0
      xr:
      - -1
      - 3
      yr:
      - -3
      - 3
      points:
      - - 1
        - 0
        - flattens, then crosses
    caption: The graph of y = (x − 1)³ lies almost flat along the x-axis near x = 1, then passes to the other side.
  example:
    title: How flat is flat
    q: What does the graph of f(x) = (x − 1)³ do at its zero, and how far from the x-axis is it at x = 0.9 and x = 1.1?
    steps:
    - do: 'Say what is asked: find the zero, decide between crossing and touching, then find the outputs for two inputs close to the zero.'
      because: The outputs near the zero show how tightly the graph hugs the axis.
    - do: 'Set x − 1 = 0, so x = 1. Plug back in: f(1) = (0)³ = 0. The exponent is 3, so the multiplicity is 3.'
      because: The exponent counts how many times the factor appears.
    - do: "3 is odd, so the graph crosses."
      because: An odd power of a negative number is negative, so the sign changes across the zero.
    - do: Compute f(0.9) = (−0.1)³ = −0.001 and f(1.1) = (0.1)³ = 0.001.
      because: (0.1)(0.1)(0.1) = 0.001, and three negatives multiply to a negative.
    - do: 'Compare with the line y = x − 1 at the same inputs: −0.1 and 0.1. The cubic is 100 times closer to the axis.'
      because: "0.1 ÷ 0.001 = 100. That closeness is what flattening means."
    a: |-
      Zero: x = 1, multiplicity 3.
      The graph flattens and crosses the x-axis at (1, 0).
      f(0.9) = −0.001 and f(1.1) = 0.001.
    check: Farther out, f(0) = (−1)³ = −1 and f(2) = (1)³ = 1. Negative on the left and positive on the right, so the graph did cross.
    id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/parts/multiplicity-3-flattens-then-crosses/example
    asks: Find the zero, what the graph does there, and the output at each of the two inputs.
    plan: Solve the factor and read its power, then compute the output at each nearby input.
  strategy:
    title: The plan
    steps:
    - Solve the factor equal to zero.
    - Read its power and decide whether it is odd or even.
    - State crossing or touch, with flattening when the power exceeds one.
    - Check the outputs just to either side.
  tips:
  - 'Trap: The coefficient changes height; the exponent counts repeated factors.'
  - 'Trick: Combine repeated factors before deciding odd or even.'
- title: 'Multiplicity 4 and up: the same two moves, flatter'
  plain: |-
    What it asks: Compare higher powers near a zero.

    Higher even powers touch; higher odd powers cross. Less than one unit from the zero, a larger power gives an output closer to zero.
  facts:
  - 'Even multiplicity 4, 6, 8: touches and turns back, flatter near the zero than a parabola'
  - 'Odd multiplicity 5, 7, 9: flattens and crosses, flatter near the zero than a cubic'
  - 'Within one unit of c, but not at c itself, a higher power is smaller: (x − c)^{4} is closer to 0 than (x − c)², and (x − c)^{6} closer still, so a higher multiplicity lies flatter against the axis near the zero'
  visual:
    kind: fntable
    params:
      in: x
      out: (x − 1)^{4}
      x:
      - 0
      - 0.5
      - 1
      - 1.5
      - 2
      "y":
      - 1
      - 0.0625
      - 0
      - 0.0625
      - 1
      solve: 0
    caption: Half a unit from the zero at x = 1 the output is only 0.0625, so the graph is still very close to the axis.
  example:
    title: Squared against fourth power
    q: 'At x = 1.5, which graph is closer to the x-axis: y = (x − 1)² or y = (x − 1)^{4}?'
    steps:
    - do: 'Say what is asked: put the input 1.5 into both formulas and compare the two outputs. The smaller output is closer to the axis.'
      because: The output is the height of the graph above the x-axis.
    - do: 'Compute the inside first: 1.5 − 1 = 0.5.'
      because: Parentheses come first.
    - do: 'Square it: (0.5)² = 0.5 · 0.5 = 0.25.'
      because: Squaring means multiplying the number by itself.
    - do: 'Raise it to the fourth power: (0.5)^{4} = 0.25 · 0.25 = 0.0625.'
      because: A fourth power is a square of a square.
    - do: 'Compare: 0.0625 < 0.25, so the fourth power graph is closer to the axis. Both outputs are positive, so both graphs touch and turn back at x = 1.'
      because: Multiplying a number between 0 and 1 by itself makes it smaller, and both exponents are even.
    a: 'y = (x − 1)^{4} is closer: its height is 0.0625, against 0.25 for y = (x − 1)².'
    check: 'With fractions: 0.5 = [[1|2]], so the square is [[1|4]] and the fourth power is [[1|16]]. One sixteenth is smaller than one quarter, which agrees.'
    id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/parts/multiplicity-4-and-up-the-same-two-moves-flatter/example
    asks: Compare higher powers near a zero.
    plan: Evaluate both powers at the same input; the smaller output is nearer the axis.
  strategy:
    title: The plan
    steps:
    - Find the distance of the input from the zero.
    - Raise that same distance to each power.
    - Compare the outputs without their signs; the smaller is nearer the axis.
    - Use odd or even powers to decide crossing or touch.
  tips:
  - 'Trap: The coefficient changes height; the exponent counts repeated factors.'
  - 'Trick: Combine repeated factors before deciding odd or even.'
- title: Factor first, then count
  plain: |-
    What it asks: Find multiplicities hidden in an expanded formula.

    Factor the sum before counting. Keep any power of x taken out in front. Recognize a perfect-square trinomial by checking its two end squares and its middle term.
  facts:
  - 'x³ in front is the factor x three times: the zero 0 with multiplicity 3.'
  - 'A perfect square with a number in front of x: a²x² + 2abx + b² = (ax + b)². Test the two ends first: 4x² = (2x)² and 25 = 5². Then test the middle: 2 · 2x · 5 = 20x.'
  - A bracket (ax + b)^{m} gives one zero, the solution of ax + b = 0, with multiplicity m. The number a changes the height of the graph. It does not change the count.
  - 'The same factor in two places: add the powers. x² · x³ = x^{5}.'
  - 'Check: add the multiplicities. When every factor holds x to the first power, the total equals the degree.'
  visual:
    kind: note
    params:
      lines:
      - "4x^{5} + 20x^{4} + 25x³"
      - = x³(4x² + 20x + 25)
      - "4x² = (2x)², 25 = 5², 2 · 2x · 5 = 20x"
      - = x³(2x + 5)²
      - 'zero 0: multiplicity 3'
      - 'zero −[[5|2]]: multiplicity 2'
    caption: Pull out the power of x, then test the bracket for a perfect square.
  example:
    id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/parts/factor-first-then-count/example
    title: A power of x in front and a perfect square with a number in front of x
    q: Find the zeros of f(x) = 4x^{5} + 20x^{4} + 25x³, their multiplicities, and what the graph does at each.
    hints:
    - Every term holds x³. Take it out in front. It is a factor with its own zero and multiplicity.
    - 'Test the bracket for a perfect square: are the two ends squares, and is the middle twice the product of their roots?'
    steps:
    - do: 'Say what is asked: factor the formula fully, then read each zero, the power on its factor, and whether that power is odd or even.'
      because: Multiplicities can be read only from the factored form.
    - do: 'Pull out the common factor x³: f(x) = x³(4x² + 20x + 25).'
      because: 'x³ is the highest power of x in every term. Multiply back: x³ · 4x² = 4x^{5}, x³ · 20x = 20x^{4}, x³ · 25 = 25x³.'
    - do: 'Test the bracket for a perfect square. The ends are squares: 4x² = (2x)² and 25 = 5². The middle should be 2 · 2x · 5 = 20x, and it is.'
      because: (a + b)² = a² + 2ab + b². Here a is 2x and b is 5.
    - do: 'Write the factored form: f(x) = x³(2x + 5)².'
      because: 'Multiply back: (2x + 5)(2x + 5) = 4x² + 10x + 10x + 25 = 4x² + 20x + 25.'
    - do: Read the first zero. x³ is the factor x three times, so x = 0 has multiplicity 3.
      because: A bare power of x is (x − 0) raised to that power.
    - do: 'Read the second zero. Set 2x + 5 = 0: subtract 5 to get 2x = −5, then divide by 2 to get x = −[[5|2]]. The power on the bracket is 2, so the multiplicity is 2.'
      because: The zero comes from solving the inside of the bracket. The multiplicity is the power outside.
    - do: 'Decide the behavior. At 0 the multiplicity 3 is odd: the graph flattens and crosses. At −[[5|2]] the multiplicity 2 is even: the graph touches the x-axis and turns back.'
      because: Odd goes through, even bounces, and 3 or more lies flat.
    - do: 'Add the multiplicities: 3 + 2 = 5, the degree of 4x^{5} + 20x^{4} + 25x³.'
      because: The count matches the degree, so no zero was missed.
    a: |-
      f(x) = x³(2x + 5)²
      x = −[[5|2]]: multiplicity 2, touches and turns back.
      x = 0: multiplicity 3, flattens and crosses.
    check: 'Use the original formula on each side of the zeros. f(−3) = 4(−243) + 20(81) + 25(−27) = −972 + 1620 − 675 = −27 and f(−1) = −4 + 20 − 25 = −9: negative on both sides of −[[5|2]], so the graph touched, from below. f(−1) = −9 and f(1) = 4 + 20 + 25 = 49: negative, then positive across 0, so it crossed. At the zero itself the factored form gives f(−[[5|2]]) = (−[[5|2]])³ · (−5 + 5)² = 0.'
    visual:
      kind: fntable
      params:
        in: x
        out: f(x)
        x:
        - -3
        - -2.5
        - -1
        - 0
        - 1
        "y":
        - -27
        - 0
        - -9
        - 0
        - 49
        solve: 0
      caption: Negative on both sides of −2.5, the touch. A sign change across 0, the crossing.
    asks: Find each zero, its multiplicity and what the graph does there.
    plan: Take out the common power of x, factor the perfect square, then read zeros, powers and behavior.
  counter:
  - wrong: f(x) = x³(2x + 5)² has the zero −5 with multiplicity 2.
    why: The zero is the input that makes the inside 0, and 2 · (−5) + 5 = −5, not 0.
    right: 'Solve 2x + 5 = 0: x = −[[5|2]]. Check: 2 · (−[[5|2]]) + 5 = −5 + 5 = 0.'
  - wrong: After pulling out x³, the only zero of f(x) = x³(2x + 5)² is −[[5|2]], because x³ is not a bracket.
    why: x³ is a factor that holds x. At x = 0 it is 0, so f(0) = 0.
    right: "0 is a zero with multiplicity 3, the power on x."
  strategy:
    title: The plan
    steps:
    - Factor completely, including any bracket under a power.
    - Set each factor that has an x equal to zero and solve.
    - Add powers belonging to the same zero.
    - Odd counts cross; even counts touch and turn. Counts above one flatten at the axis.
    - Check signs close to each zero, without crossing another zero.
  tips:
  - 'Trap: The coefficient changes height; the exponent counts repeated factors.'
  - 'Trick: Combine repeated factors before deciding odd or even.'
- title: A factor in more than one place
  visual:
    kind: note
    params:
      lines:
      - f(x) = (x² − 4)²(x + 2)
      - x² − 4 = (x − 2)(x + 2)
      - (x² − 4)² = (x − 2)²(x + 2)²
      - 'x + 2 in two places: powers 2 and 1 add to 3'
      - f(x) = (x − 2)²(x + 2)³
      - 'zero 2: multiplicity 2, touches'
      - 'zero −2: multiplicity 3, flattens and crosses'
      - 'check: 2 + 3 = 5, the degree'
    caption: Factor the bracket under the power, then add the powers of the factor that appears twice.
  plain: |-
    What it asks: Count one zero whose factor appears in several brackets.

    The factored form separates zeros and powers. If a zero’s factor appears elsewhere too, combine the powers before counting.
  strategy:
    title: The plan
    steps:
    - Factor every bracket, distributing any outside power to each factor.
    - Collect all copies of the factor for the same zero.
    - Add their exponents.
    - An odd total crosses and an even total touches; then check the degree.
  tips:
  - 'Trap: Reading only one copy gives the wrong multiplicity.'
  - 'Trick: Write the repeated factor once with the sum of its powers.'
  facts: []
```

## Common mistakes

```quarry-counter
- wrong: In f(x) = (x − 5)², the zero is 2 and its multiplicity is 5.
  why: The two numbers were swapped. The zero comes from setting the inside equal to 0. The multiplicity is the exponent outside.
  right: 'x − 5 = 0 gives the zero x = 5. The exponent 2 is the multiplicity. Check: f(5) = 0² = 0, while f(2) = (−3)² = 9, which is not 0.'
- wrong: In f(x) = (x² − 4)(x − 2), the factor (x − 2) has no exponent, so 2 is a zero of multiplicity 1 and the graph crosses there.
  why: The factoring is not finished. x² − 4 = (x − 2)(x + 2) hides a second copy of (x − 2).
  right: 'f(x) = (x − 2)²(x + 2). The zero 2 has multiplicity 2, so the graph touches and turns back. Check: f(1) = (−3)(−1) = 3 and f(3) = (5)(1) = 5, positive on both sides.'
- wrong: An even multiplicity means the graph stays above the x-axis near that zero.
  why: Even means the same side on both sides. It does not say which side. The other factors and the sign out front decide that.
  right: 'f(x) = −(x − 1)² touches the axis at x = 1 from below: f(0) = −1 and f(2) = −1.'
- wrong: g(x) = (x² + 4)(x − 1) has a factor with an even exponent, so the graph touches the axis somewhere because of x² + 4.
  why: The rule is about factors of the form (x − c). The factor x² + 4 is never 0, because x² is never negative, so x² + 4 is always 4 or more. It gives no zero at all.
  right: The only zero is x = 1, with multiplicity 1. The graph crosses there and meets the axis nowhere else.
- wrong: In f(x) = (2x − 6)², the zero is 6.
  why: The zero is the input that makes the inside 0, and 2 · 6 − 6 = 6, not 0.
  right: 'Set 2x − 6 = 0, so x = 3. Check: f(3) = (6 − 6)² = 0. The multiplicity is still 2, because (2x − 6)² = 4(x − 3)².'
- wrong: A zero of multiplicity 3 means the graph crosses the x-axis three times.
  why: Multiplicity counts copies of one factor, and all the copies give the same zero. The graph meets the axis at that one place only.
  right: y = (x − 1)³ meets the x-axis once, at x = 1. It flattens there and crosses once.
```

## Tips

- Memory device: odd goes through, even bounces. Bigger exponent, flatter landing.
- The zero comes from inside the parentheses. The multiplicity is the exponent outside.
- No exponent written means multiplicity 1. A bare x is the factor (x − 0), so x³ means a zero at 0 with multiplicity 3.
- Check your count: add the multiplicities. When every factor has the form (x − c), apart from a number out front, the total equals the degree.
- Check the behavior: plug in one number a little left of the zero and one a little right, with no other zero between them. Opposite signs mean it crossed. Matching signs mean it touched.
- Finish the factoring before you read any exponent. A bracket such as x² − 9 still hides two factors.
- A number out front, such as −2, changes which side of the axis the graph is on. It never changes crossing into touching.

## Reminders

```quarry-remind
- skill: Zeros from the factored form
  text: Each factor (x − c) gives a zero at x = c. The factor (x + 5) is (x − (−5)), so its zero is x = −5.
- skill: Sign of a product
  text: 'A product is negative when an odd number of its factors are negative: (−2)(−2)(−2) = −8, but (−2)(−2) = 4.'
- skill: Odd and even numbers
  text: 'Even numbers split into pairs with nothing left over: 2, 4, 6. Odd numbers leave one over: 1, 3, 5.'
- skill: Powers of numbers between 0 and 1
  text: 'Multiplying a number between 0 and 1 by itself makes it smaller: 0.1 · 0.1 = 0.01, and 0.1 · 0.1 · 0.1 = 0.001.'
- skill: Adding exponents
  text: 'Multiplying powers of the same thing adds the exponents: (x − 3)² · (x − 3) = (x − 3)³, the same way x² · x = x³.'
- skill: Difference of squares
  text: a² − b² = (a − b)(a + b). For example, x² − 9 = (x − 3)(x + 3).
- skill: Perfect square trinomial
  text: a² − 2ab + b² = (a − b)². For example, x² − 6x + 9 = (x − 3)², because 2 · 3 = 6 and 3 · 3 = 9.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one factor, squared'
  q: Find the zero of f(x) = (x − 4)², its multiplicity, and what the graph does there.
  steps:
  - do: 'Say what is asked: find the input that makes the output 0, count how many times its factor appears, and decide between crossing and touching.'
    because: Those are the three things the factored form tells you.
  - do: 'Set x − 4 = 0, so x = 4. This finds the input that makes the factor zero. Plug it back in: f(4) = (4 − 4)² = 0² = 0.'
    because: A factor (x − c) gives a zero at x = c.
  - do: 'Read the exponent: 2. The multiplicity is 2.'
    because: The exponent counts how many times the factor appears.
  - do: "2 is even, so the graph touches the x-axis at x = 4 and turns back."
    because: An even power gives the same sign on both sides of the zero.
  a: |-
    Zero: x = 4, multiplicity 2.
    The graph touches the x-axis at (4, 0) and turns back.
  check: f(3) = (−1)² = 1 and f(5) = (1)² = 1. Both outputs are positive, so the graph is above the axis on both sides of 4. It touched and did not cross.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 4
      k: 0
      xr:
      - 1
      - 7
      yr:
      - -2
      - 6
      points:
      - - 4
        - 0
        - touches
      - - 3
        - 1
        - (3, 1)
      - - 5
        - 1
        - (5, 1)
    caption: The points on each side of the zero are both above the axis, so the graph only touches at x = 4.
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/rung-1-one-factor-squared
  asks: Find each zero, its multiplicity and its behavior.
  plan: Solve each factor, read its power, then use odd for crossing and even for touch.
- title: 'Rung 2: two factors, one of them cubed'
  q: Find the zeros of g(x) = (x + 1)(x − 2)³, their multiplicities, and what the graph does at each.
  steps:
  - do: 'Say what is asked: find each input that makes the output 0, read the exponent on its factor, and decide what the graph does there.'
    because: Each factor gives one zero and one multiplicity.
  - do: 'Set x + 1 = 0, so x = −1. Plug back in: g(−1) = (0)(−3)³ = 0. The factor has no exponent written, so the multiplicity is 1.'
    because: (x + 1) is (x − (−1)), and it appears once.
  - do: 'Set x − 2 = 0, so x = 2. Plug back in: g(2) = (3)(0)³ = 0. The exponent is 3, so the multiplicity is 3.'
    because: The exponent on (x − 2) is 3.
  - do: Both multiplicities are odd, so the graph crosses at both zeros. At −1 it crosses at a slant. At 2 it flattens first, then crosses.
    because: Odd goes through, and a multiplicity of 3 lies flat against the axis.
  - do: 'Add the multiplicities: 1 + 3 = 4. The leading pieces give x · x³ = x^{4}, degree 4. They match.'
    because: The multiplicities add up to the degree when every factor has the form (x − c).
  a: |-
    x = −1: multiplicity 1, crosses at a slant.
    x = 2: multiplicity 3, flattens and crosses.
  check: g(−2) = (−1)(−4)³ = (−1)(−64) = 64, g(0) = (1)(−2)³ = −8 and g(3) = (4)(1)³ = 4. The signs go positive, negative, positive, so the graph changes sides at −1 and again at 2.
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/rung-2-two-factors-one-of-them-cubed
  asks: Find each zero, its multiplicity and its behavior.
  plan: Solve each factor, read its power, then use odd for crossing and even for touch.
- title: 'Rung 3: a number out front and a bare power of x'
  q: Find the zeros of h(x) = −2x³(x − 5)², their multiplicities, and what the graph does at each.
  steps:
  - do: 'Say what is asked: find the inputs that make the output 0, with their multiplicities, and the behavior at each.'
    because: Same three questions as before, with two new wrinkles in the formula.
  - do: Set the −2 aside. It gives no zero.
    because: A nonzero number stays nonzero, whatever x is.
  - do: 'Read x³ as (x − 0)³. Its zero is x = 0 with multiplicity 3. Plug back in: h(0) = −2 · 0³ · (−5)² = −2 · 0 · 25 = 0.'
    because: A bare x is the factor (x − 0), and its exponent is the multiplicity.
  - do: 'Set x − 5 = 0, so x = 5, with multiplicity 2. Plug back in: h(5) = −2 · 125 · 0² = 0.'
    because: The exponent on (x − 5) is 2.
  - do: 'At 0 the multiplicity 3 is odd: the graph flattens and crosses. At 5 the multiplicity 2 is even: the graph touches and turns back.'
    because: Odd goes through, even bounces.
  a: |-
    x = 0: multiplicity 3, flattens and crosses.
    x = 5: multiplicity 2, touches and turns back.
    The −2 gives no zero.
  check: h(−1) = −2 · (−1)³ · (−6)² = −2 · (−1) · 36 = 72, h(1) = −2 · 1 · (−4)² = −32 and h(6) = −2 · 216 · 1² = −432. The sign changes from positive to negative across 0, so the graph crosses there. It is negative on both sides of 5, so the graph touches there, from below. Also 3 + 2 = 5, the degree.
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/rung-3-a-number-out-front-and-a-bare-power-of-x
  asks: Find each zero, its multiplicity and its behavior.
  plan: Solve each factor, read its power, then use odd for crossing and even for touch.
- title: 'Rung 4: factor first'
  q: Find the zeros of p(x) = x³ − 6x² + 9x, their multiplicities, and what the graph does at each.
  steps:
  - do: 'Say what is asked: the same three things, but this formula is not factored yet, so factoring comes first.'
    because: Multiplicities can only be read from the factored form.
  - do: 'Pull out the common factor x: p(x) = x(x² − 6x + 9).'
    because: Every term has at least one x in it.
  - do: 'Recognize x² − 6x + 9 as a perfect square trinomial: it equals (x − 3)².'
    because: "3 · 3 = 9 and 2 · 3 = 6, and (x − 3)² = x² − 6x + 9."
  - do: 'Write the factored form: p(x) = x(x − 3)².'
    because: Now every factor has the form (x − c).
  - do: 'Read the zeros. x = 0 has multiplicity 1. x = 3 has multiplicity 2. Plug back into the original formula: p(0) = 0 − 0 + 0 = 0 and p(3) = 27 − 54 + 27 = 0.'
    because: Plugging into the original formula is also a quick check on the factoring.
  - do: 'At 0 the multiplicity is odd: the graph crosses at a slant. At 3 it is even: the graph touches and turns back.'
    because: Odd goes through, even bounces.
  a: |-
    p(x) = x(x − 3)².
    x = 0: multiplicity 1, crosses at a slant.
    x = 3: multiplicity 2, touches and turns back.
  check: 'Using the original formula: p(−1) = −1 − 6 − 9 = −16, p(1) = 1 − 6 + 9 = 4 and p(4) = 64 − 96 + 36 = 4. Negative, then positive across 0: it crossed. Positive on both sides of 3: it touched.'
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/rung-4-factor-first
  asks: Find each zero, its multiplicity and its behavior.
  plan: Factor fully, combine repeated factors, then use odd for crossing and even for touch.
- title: 'Rung 5: a repeated factor hiding behind grouping'
  q: Find the zeros of k(x) = x³ − 3x² − 9x + 27, their multiplicities, and what the graph does at each.
  steps:
  - do: 'Say what is asked: factor the formula fully, then read each zero, its multiplicity and the behavior.'
    because: With four terms and no common factor, grouping is the tool to try.
  - do: 'Group in pairs and factor each pair: (x³ − 3x²) + (−9x + 27) = x²(x − 3) − 9(x − 3).'
    because: x² comes out of the first pair and −9 out of the second, leaving the same bracket (x − 3) in both.
  - do: 'Pull out the shared bracket: k(x) = (x − 3)(x² − 9).'
    because: Both pieces contain (x − 3).
  - do: 'Factor the difference of squares: x² − 9 = (x − 3)(x + 3).'
    because: x² − 9 is x² − 3², and a² − b² = (a − b)(a + b).
  - do: 'Collect the copies: k(x) = (x − 3)(x − 3)(x + 3) = (x − 3)²(x + 3).'
    because: 'The factor (x − 3) appeared in two places, so its exponents add: 1 + 1 = 2.'
  - do: 'Read the zeros. x = 3 has multiplicity 2. x = −3 has multiplicity 1. Plug back into the original formula: k(3) = 27 − 27 − 27 + 27 = 0 and k(−3) = −27 − 27 + 27 + 27 = 0.'
    because: Both inputs give output 0, a check that agrees with the factoring.
  - do: 'At 3 the multiplicity is even: the graph touches and turns back. At −3 it is odd: the graph crosses at a slant.'
    because: Odd goes through, even bounces.
  a: |-
    k(x) = (x − 3)²(x + 3).
    x = −3: multiplicity 1, crosses at a slant.
    x = 3: multiplicity 2, touches and turns back.
  check: 'Using the original formula: k(−4) = −64 − 48 + 36 + 27 = −49, k(0) = 27 and k(4) = 64 − 48 − 36 + 27 = 7. Negative, then positive across −3: it crossed. Positive on both sides of 3: it touched. Also 2 + 1 = 3, the degree.'
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/rung-5-a-repeated-factor-hiding-behind-grouping
  asks: Find each zero, its multiplicity and its behavior.
  plan: Factor fully, combine repeated factors, then use odd for crossing and even for touch.
- title: 'Rung 6: a power on a bracket that still factors'
  q: Find the zeros of r(x) = (x² − 1)²(x − 1), their multiplicities, and what the graph does at each.
  steps:
  - do: 'Say what is asked: the formula looks factored, but one bracket can be broken down further. Break it down, then read the zeros, multiplicities and behavior.'
    because: A multiplicity read before the factoring is finished can be wrong.
  - do: 'Factor the inside of the squared bracket: x² − 1 = (x − 1)(x + 1).'
    because: x² − 1 is a difference of squares, x² − 1².
  - do: 'Apply the square to both factors: (x² − 1)² = (x − 1)²(x + 1)².'
    because: 'A power on a product goes onto each factor: (ab)² = a²b².'
  - do: 'Collect the copies of (x − 1): r(x) = (x − 1)²(x + 1)²(x − 1) = (x − 1)³(x + 1)².'
    because: 'The same factor in two places adds its exponents: 2 + 1 = 3.'
  - do: 'Read the zeros. x = 1 has multiplicity 3. x = −1 has multiplicity 2. Plug back into the original formula: r(1) = (1 − 1)²(0) = 0 and r(−1) = (1 − 1)²(−2) = 0.'
    because: Both inputs make the output 0.
  - do: 'At 1 the multiplicity 3 is odd: the graph flattens and crosses. At −1 the multiplicity 2 is even: the graph touches and turns back.'
    because: Odd goes through, even bounces, and 3 or more lies flat.
  a: |-
    r(x) = (x − 1)³(x + 1)².
    x = −1: multiplicity 2, touches and turns back.
    x = 1: multiplicity 3, flattens and crosses.
  check: 'Using the original formula: r(−2) = (4 − 1)²(−3) = 9 · (−3) = −27, r(0) = (0 − 1)²(−1) = −1 and r(2) = (4 − 1)²(1) = 9. Negative on both sides of −1: it touched, from below. Negative, then positive across 1: it crossed. Also 3 + 2 = 5, and the degree is 5 because (x²)² · x = x^{5}.'
  id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/rung-6-a-power-on-a-bracket-that-still-factors
  asks: Find each zero, its multiplicity and its behavior.
  plan: Factor fully, combine repeated factors, then use odd for crossing and even for touch.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/a-number-in-front-of-x-inside-a-bracket-with-a-power
  title: 'Rung 7: a number in front of x inside a bracket with a power'
  q: Find the zeros of h(x) = x^{4}(4x − 3)³(x + 2)², their multiplicities, and what the graph does at each.
  hints:
  - The formula is a product already. Take the factors one at a time.
  - For (4x − 3)³, solve 4x − 3 = 0 for the zero. The power 3 is its multiplicity.
  steps:
  - do: 'Say what is asked: for each factor, the input that makes it 0, the power on it, and what that power tells the graph to do.'
    because: The formula is fully factored, so the powers can be read as they stand.
  - do: 'Take x^{4}: the zero is 0, with multiplicity 4. Plug back: h(0) = 0 · (−3)³ · 2² = 0.'
    because: A bare power of x is (x − 0) raised to that power.
  - do: 'Take (4x − 3)³: set 4x − 3 = 0, add 3 to get 4x = 3, then divide by 4 to get x = [[3|4]]. The multiplicity is 3.'
    because: 'The 4 in front of x means you solve the small equation. Check: 4 · [[3|4]] − 3 = 3 − 3 = 0.'
  - do: 'Take (x + 2)²: set x + 2 = 0, so x = −2. The multiplicity is 2.'
    because: 'A plus inside the bracket gives a negative zero: −2 + 2 = 0.'
  - do: 'Decide the behavior. At −2 the multiplicity 2 is even: the graph touches and turns back. At 0 the multiplicity 4 is even: the graph touches and turns back, flatter than a parabola. At [[3|4]] the multiplicity 3 is odd: the graph flattens and crosses.'
    because: Odd goes through, even bounces, and a larger power lies flatter.
  - do: 'Add the multiplicities: 4 + 3 + 2 = 9, the degree.'
    because: The leading pieces multiply to x^{4} · (4x)³ · x² = 64x^{9}.
  a: |-
    x = −2: multiplicity 2, touches and turns back.
    x = 0: multiplicity 4, touches and turns back.
    x = [[3|4]]: multiplicity 3, flattens and crosses.
  check: 'Plug in a number on each side of every zero. h(−3) = 81 · (−15)³ · (−1)² = 81 · (−3375) · 1, which is negative, and h(−1) = 1 · (−7)³ · 1² = −343: negative on both sides of −2, a touch. h(−1) = −343 and h([[1|2]]) = [[1|16]] · (−1)³ · [[25|4]] = −[[25|64]]: negative on both sides of 0, a touch. h([[1|2]]) is negative and h(1) = 1 · 1³ · 3² = 9 is positive: a crossing at [[3|4]].'
  asks: Find each zero, its multiplicity and its behavior.
  plan: Solve each factor, read its power, then use odd for crossing and even for touch.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/a-trinomial-bracket-that-is-a-perfect-square
  title: 'Rung 8: a trinomial bracket that is a perfect square'
  q: Find the zeros of g(x) = (5x + 2)³(x² − 14x + 49), their multiplicities, and what the graph does at each.
  hints:
  - The second bracket is not finished. Test it for a perfect square.
  - For (5x + 2)³, solve 5x + 2 = 0 for the zero.
  steps:
  - do: 'Say what is asked: finish the factoring, then read each zero, its multiplicity and the behavior.'
    because: A trinomial bracket can hide a repeated factor.
  - do: Test x² − 14x + 49 for a perfect square. The ends are x² and 49 = 7². The middle should be 2 · x · 7 = 14x with a minus sign, and it is. So x² − 14x + 49 = (x − 7)².
    because: 'a² − 2ab + b² = (a − b)². Multiply back: (x − 7)(x − 7) = x² − 7x − 7x + 49.'
  - do: 'Write the factored form: g(x) = (5x + 2)³(x − 7)².'
    because: Every bracket now holds x to the first power, with its own power outside.
  - do: 'Take (5x + 2)³: set 5x + 2 = 0, subtract 2 to get 5x = −2, then divide by 5 to get x = −[[2|5]]. The multiplicity is 3.'
    because: 'Check: 5 · (−[[2|5]]) + 2 = −2 + 2 = 0.'
  - do: 'Take (x − 7)²: the zero is 7, with multiplicity 2.'
    because: x − 7 = 0 at x = 7, and the power outside is 2.
  - do: 'Decide the behavior. At −[[2|5]] the multiplicity 3 is odd: the graph flattens and crosses. At 7 the multiplicity 2 is even: the graph touches and turns back.'
    because: Odd goes through, even bounces.
  a: |-
    g(x) = (5x + 2)³(x − 7)²
    x = −[[2|5]]: multiplicity 3, flattens and crosses.
    x = 7: multiplicity 2, touches and turns back.
  check: 'Use the original formula. g(−1) = (−3)³ · (1 + 14 + 49) = −27 · 64 = −1728 and g(0) = 2³ · 49 = 8 · 49 = 392: negative, then positive across −[[2|5]], so the graph crossed. g(0) = 392 and g(8) = 42³ · (64 − 112 + 49) = 42³ · 1 are both positive: the same sign on both sides of 7, so the graph touched. Also 3 + 2 = 5, the degree.'
  asks: Find each zero, its multiplicity and its behavior.
  plan: Factor fully, combine repeated factors, then use odd for crossing and even for touch.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/a-power-of-x-in-front-then-a-trinomial
  title: 'Rung 9: a power of x in front, then a trinomial'
  q: Find the zeros of p(x) = x^{5} − 4x^{4} − 12x³, their multiplicities, and what the graph does at each.
  hints:
  - Every term holds x³. Take it out in front.
  - For x² − 4x − 12, look for two numbers that multiply to −12 and add to −4.
  steps:
  - do: 'Say what is asked: factor first, then read each zero, its multiplicity and the behavior.'
    because: The formula is a sum of three terms, so no power can be read from it as it stands.
  - do: 'Pull out the common factor x³: p(x) = x³(x² − 4x − 12).'
    because: 'x³ is the highest power of x in every term. Multiply back: x³ · x² = x^{5}, x³ · (−4x) = −4x^{4}, x³ · (−12) = −12x³.'
  - do: 'Find two numbers that multiply to −12 and add to −4: 2 and −6. So x² − 4x − 12 = (x + 2)(x − 6).'
    because: "2 · (−6) = −12 and 2 + (−6) = −4. Multiply back: x² − 6x + 2x − 12 = x² − 4x − 12."
  - do: 'Write the factored form: p(x) = x³(x + 2)(x − 6).'
    because: Every factor is now x, or x plus or minus a number, with its power.
  - do: Read the zeros. x³ gives 0 with multiplicity 3. x + 2 gives −2 with multiplicity 1. x − 6 gives 6 with multiplicity 1.
    because: No power written on a bracket means the factor appears once.
  - do: Decide the behavior. At −2 and at 6 the graph crosses at a slant. At 0 it flattens and crosses.
    because: All three multiplicities are odd, and the 3 at 0 lies flat.
  a: |-
    p(x) = x³(x + 2)(x − 6)
    x = −2: multiplicity 1, crosses at a slant.
    x = 0: multiplicity 3, flattens and crosses.
    x = 6: multiplicity 1, crosses at a slant.
  check: Use the original formula. p(−3) = −243 − 324 + 324 = −243, p(−1) = −1 − 4 + 12 = 7, p(1) = 1 − 4 − 12 = −15 and p(7) = 16807 − 9604 − 4116 = 3087. The signs go negative, positive, negative, positive, so the graph changes sides at −2, at 0 and at 6. Also 1 + 3 + 1 = 5, the degree.
  asks: Find each zero, its multiplicity and its behavior.
  plan: Factor fully, combine repeated factors, then use odd for crossing and even for touch.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/ladder/x-as-a-factor-in-two-places
  title: 'Rung 10: x as a factor in two places'
  q: Find the zeros of r(x) = 5x²(4x^{5} − 4x^{4} + x³), their multiplicities, and what the graph does at each.
  hints:
  - 'The bracket is not finished: every term inside holds x³. Take it out and join it with the x² in front.'
  - After that, test what is left in the bracket for a perfect square.
  steps:
  - do: 'Say what is asked: the formula looks factored, but the bracket can be broken down further. Finish the factoring, then read the zeros, multiplicities and behavior.'
    because: A multiplicity read before the factoring is finished can be wrong.
  - do: 'Pull x³ out of the bracket: 4x^{5} − 4x^{4} + x³ = x³(4x² − 4x + 1).'
    because: 'x³ is the highest power of x in every term of the bracket. Multiply back: x³ · 4x² = 4x^{5}, x³ · (−4x) = −4x^{4}, x³ · 1 = x³.'
  - do: 'Join the two powers of x: r(x) = 5x² · x³(4x² − 4x + 1) = 5x^{5}(4x² − 4x + 1).'
    because: 'The same factor in two places adds its powers: 2 + 3 = 5.'
  - do: Test 4x² − 4x + 1 for a perfect square. The ends are (2x)² and 1². The middle should be 2 · 2x · 1 = 4x with a minus sign, and it is. So 4x² − 4x + 1 = (2x − 1)².
    because: 'a² − 2ab + b² = (a − b)². Multiply back: (2x − 1)(2x − 1) = 4x² − 2x − 2x + 1.'
  - do: 'Write the factored form: r(x) = 5x^{5}(2x − 1)².'
    because: The 5 in front is a number, so it gives no zero.
  - do: Read the zeros. x^{5} gives 0 with multiplicity 5. 2x − 1 = 0 gives 2x = 1, so x = [[1|2]], with multiplicity 2.
    because: 'Check: 2 · [[1|2]] − 1 = 1 − 1 = 0.'
  - do: 'Decide the behavior. At 0 the multiplicity 5 is odd: the graph flattens and crosses. At [[1|2]] the multiplicity 2 is even: the graph touches and turns back.'
    because: Odd goes through, even bounces.
  a: |-
    r(x) = 5x^{5}(2x − 1)²
    x = 0: multiplicity 5, flattens and crosses.
    x = [[1|2]]: multiplicity 2, touches and turns back.
    The 5 gives no zero.
  check: 'Use the original formula at −1 and at 1. r(−1) = 5 · 1 · (−4 − 4 − 1) = 5 · (−9) = −45 and r(1) = 5 · 1 · (4 − 4 + 1) = 5. Between the zeros, the factored form gives r([[1|4]]) = 5 · ([[1|4]])^{5} · ([[1|2]] − 1)² = 5 · [[1|1024]] · [[1|4]] = [[5|4096]], which is positive. Negative at −1, then positive at [[1|4]]: the graph crossed at 0. Positive at [[1|4]] and at 1: the same sign on both sides of [[1|2]], so it touched. Also 5 + 2 = 7, the degree.'
  asks: Find each zero, its multiplicity and its behavior.
  plan: Factor fully, combine repeated factors, then use odd for crossing and even for touch.
```

## Flash cards

```quarry-flash
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/flash/what-is-the-multiplicity-of-a
  q: What is the **multiplicity** of a zero?
  a: It is the number of times the factor for that zero appears in the factored form. In (x − 2)³(x + 1)², the zero x = 2 has multiplicity 3 and the zero x = −1 has multiplicity 2.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/flash/think-of-the-x-axis-as-the
  q: Think of the x-axis as the surface of a pond. What does the graph do at a zero with odd multiplicity, and at a zero with even multiplicity?
  a: |-
    Odd: the graph **crosses** the x-axis, like a diving bird going through the surface.
    Even: the graph **touches and turns back**, like a skipping stone that bounces off the surface and stays on the same side.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/flash/a-factor-such-as-x
  q: In a fully factored formula with repeated factors combined, the factor (x + 4) appears with no exponent written. What is the multiplicity of its zero, and how does the graph pass through the x-axis there?
  a: |-
    The multiplicity is 1, because in the combined form the factor appears exactly once.
    The zero is x = −4, and the graph crosses there at a slant, without flattening.
- id: college-algebra/graphs-of-polynomial-functions/multiplicity-and-what-the-graph-does-at-a-zero/flash/why-does-an-even-multiplicity-make
  q: Why does an even multiplicity make the graph stay on the same side of the x-axis at x = c?
  a: |-
    Left of c, x − c is negative. Right of c, it is positive.
    An even power of a negative number is positive, so (x − c)^{m} has the same sign on both sides.
    The output does not change sign, so the graph touches and turns back.
```

## What to keep

- What a test asks from this lesson: every zero with its multiplicity, and whether the graph crosses or touches there. The formula may be factored, or it may be a sum you must factor first.
- Before you count: pull out the highest power of x every term shares, split any trinomial, and join powers of the same factor.
- A bracket (ax + b)^{m} gives one zero, the solution of ax + b = 0, with multiplicity m.
