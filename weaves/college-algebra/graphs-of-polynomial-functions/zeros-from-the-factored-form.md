---
id: fe8a55c9-143e-55ab-b41f-86db08e38872
slug: zeros-from-the-factored-form
title: Zeros from the factored form
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Zeros from the factored form

## In plain words

**The big picture.** Find where a polynomial meets the x-axis. Use the factoring you already know: a product is zero when a factor is zero. Solve each factor to find those inputs. Next, repeated factors tell you how the graph meets the axis.

Think of lights wired in one string: one failed bulb turns the whole string off. One zero factor makes a whole product zero. **Factored form** writes a polynomial as multiplied pieces called factors. In f(x) = (x − 3)(x + 2), either bracket can make the output zero. Such an input is a **zero**. On the graph, each real zero marks a meeting with the x-axis.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  b: 1
  h: 0.5
  k: -6.25
  xr:
  - -4
  - 5
  yr:
  - -7
  - 8
  points:
  - - -2
    - 0
    - (−2, 0)
  - - 3
    - 0
    - (3, 0)
caption: The graph of f(x) = (x − 3)(x + 2) meets the x-axis at x = −2 and x = 3, the two inputs that make a factor 0.
```

![The graph of y = (x − 0.5)² − 6.25 for x from −4 to 5.](./assets/diagrams/zeros-from-the-factored-form-picture-1.svg)

## Why it works

At x = 3, the factor x − 3 is zero, so f(3) = 0 × 5 = 0. Two nonzero numbers cannot multiply to zero. Therefore a product equals zero exactly when at least one factor equals zero. Solving each factor finds every zero of the product.

## The rule

If f(x) = (x − c) · (other factors), then f(c) = 0: c is a zero of f, and the graph meets the x-axis at the point (c, 0). In factored form the zeros are exactly the inputs that make at least one factor 0, so x + c gives −c, a lone x gives 0, and a factor that is a nonzero number gives none.

## How to do it

1. Use the zero-product rule on f(x) = −2x(x + 4)(x − 1): a product is zero exactly when a factor is zero. This formula is already one product, so its factors can be solved separately.
2. Skip −2: it is a number other than zero, so it can never make the product zero. Set the factors containing x equal to zero: x = 0, x + 4 = 0 and x − 1 = 0.
3. Solve each equation by keeping both sides equal. Subtract 4 in x + 4 = 0 to get x = −4; add 1 in x − 1 = 0 to get x = 1. The lone x gives x = 0.
4. Use the intercept rule: each real zero c gives the point (c, 0). List the distinct zeros −4, 0 and 1, and plot (−4, 0), (0, 0) and (1, 0). Every factor containing x has been used, so this list is complete.
5. Check by substitution in the original product: f(−4) = −2 · (−4) · 0 · (−5) = 0, f(0) = −2 · 0 · 4 · (−1) = 0 and f(1) = −2 · 1 · 5 · 0 = 0. Each proposed zero makes a factor zero.

## Table

```quarry-table
head:
- Factor
- Set it equal to 0 and solve
- Zero it gives
rows:
- - x − 3
  - x − 3 = 0, add 3 to both sides
  - x = 3
- - x + 2
  - x + 2 = 0, subtract 2 from both sides
  - x = −2
- - x
  - x = 0 already
  - x = 0
- - "2x − 5"
  - "2x − 5 = 0, so 2x = 5, then divide by 2"
  - x = [[5|2]]
- - "7, only a number"
  - "7 is never 0"
  - none
- - x² + 4
  - x² = −4, and no real number squares to a negative
  - none
```

## Worked example

```quarry-example
title: Three factors, a number in front and a lone x
q: Find every zero of f(x) = −2x(x + 4)(x − 1).
steps:
- do: 'Check the shape: f(x) = −2 · x · (x + 4) · (x − 1) is one product, with nothing added or subtracted outside the factors.'
  because: Zeros can be read off only from a product. A term added at the end, such as + 6, would break the rule.
- do: Skip the factor −2.
  because: It is −2 for every input. It is never 0, so it cannot make the product 0, and −2 is not a zero.
- do: 'Set the lone x equal to 0: x = 0.'
  because: 'This finds the input that makes the factor x equal 0, since x is the same as (x − 0). Plug it back in: f(0) = −2 · 0 · 4 · (−1) = 0.'
- do: 'Set x + 4 = 0, then subtract 4 from both sides: x = −4.'
  because: 'This finds the one input that makes x + 4 equal 0. Plug it back in: −4 + 4 = 0, so f(−4) = −2 · (−4) · 0 · (−5) = 0. The gotcha: a plus inside the factor gives a negative zero.'
- do: 'Set x − 1 = 0, then add 1 to both sides: x = 1.'
  because: 'This finds the one input that makes x − 1 equal 0. Plug it back in: 1 − 1 = 0, so f(1) = −2 · 1 · 5 · 0 = 0.'
- do: 'List the zeros from smallest to largest: −4, 0, 1.'
  because: Every factor that holds an x has been used. By the zero product property, any input that gives 0 must make some factor 0, so there are no other zeros.
a: |-
  x = −4
  x = 0
  x = 1
  On the graph: the points (−4, 0), (0, 0) and (1, 0).
check: Multiply out, a second way to the same zeros. First (x + 4)(x − 1) = x² + 3x − 4, then −2x times that gives f(x) = −2x³ − 6x² + 8x. In this form f(−4) = −2(−64) − 6(16) + 8(−4) = 128 − 96 − 32 = 0, f(0) = 0 − 0 + 0 = 0 and f(1) = −2 − 6 + 8 = 0. The table, worked from this form for the inputs −5 to 2, holds 0 in the output row only under −4, 0 and 1. The input 2, which is not on the list, gives f(2) = −16 − 24 + 16 = −24.
visuals:
- kind: note
  params:
    lines:
    - '−2: only a number, no zero'
    - 'x: gives x = 0'
    - 'x + 4: gives x = −4'
    - 'x − 1: gives x = 1'
  caption: Each factor with an x gives one zero, and the number in front gives none.
- kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -5
    - -4
    - -3
    - -2
    - -1
    - 0
    - 1
    - 2
    "y":
    - 60
    - 0
    - -24
    - -24
    - -12
    - 0
    - 0
    - -24
    solve: 0
  caption: The three 0s in the output row sit under −4, 0 and 1, one for each factor with an x.
id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/example
asks: Find every input that makes the output zero.
plan: Skip the number in front, set each factor with an x equal to zero, then solve.
```

## The trap

Wrong: copy the sign inside a factor. Right: solve the factor equal to zero, then substitute to check.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw each factor as its own line. The line y = x − 3 is at height 0 when x is 3, and the line y = x + 2 is at height 0 when x is −2. The product f(x) = (x − 3)(x + 2) multiplies the two heights, so it is 0 at both spots. Anywhere else both heights are not 0, so their product is not 0 either.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: -3
      compare:
        fn: line
        m: 1
        c: 2
      xr:
      - -4
      - 5
      yr:
      - -8
      - 8
      points:
      - - 3
        - 0
        - x = 3
      - - -2
        - 0
        - x = −2
    caption: 'Each factor is 0 at its own spot: the solid line y = x − 3 at x = 3, the dashed line y = x + 2 at x = −2.'
- label: With small numbers
  text: Work out f(x) = (x − 3)(x + 2) for the inputs −3 through 4 and read along the output row of the table. It holds a 0 in exactly two columns, the ones under −2 and 3. In every other column neither factor is 0, so the output is not 0.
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
      - 6
      - 0
      - -4
      - -6
      - -6
      - -4
      - 0
      - 6
      solve: 0
    caption: The two 0s in the output row sit under −2 and 3, the inputs that make a factor 0.
- label: As a story
  text: 'A rectangle''s area is its length times its width. Squash one side down to nothing and the area is gone, however long the other side is. Any product of two numbers behaves the same way, negative numbers included: if either number is 0, so is the product. Take the factors (x − 3) and (x + 2). At x = 3 the first factor is 0, and at x = −2 the second one is. Either way the product is 0.'
  visual:
    kind: area
    params:
      rows:
      - x − 3
      cols:
      - x + 2
      cells:
      - - (x − 3)(x + 2)
    caption: For x above 3 both factors are positive and the product is this rectangle's area; a side of 0 leaves no area.
- label: Why it must be true
  text: Zero times any number is 0, so each factor (x − c) makes f(c) = 0. And two numbers that are both not 0 never multiply to 0 (3 × 5 = 15, −2 × 0.5 = −1), so any input that makes f equal 0 must make some factor 0. Together these say the factors show every zero and nothing else.
  visual:
    kind: note
    params:
      lines:
      - "0 × any number = 0"
      - "3 × 5 = 15, not 0"
      - a · b = 0 means a = 0 or b = 0
      - (x − 3)(x + 2) = 0 means x = 3 or x = −2
    caption: A product is 0 only when one of its factors is 0.
- label: Rule of thumb
  text: 'Ask each factor: what number makes you 0? For x − c the answer is c, for x + c it is −c, and for a lone x it is 0. A factor that is a nonzero number, such as 7, never answers. When x has a number in front, such as 2x − 5, solve the small equation instead of reading the number off.'
  visual:
    kind: note
    params:
      lines:
      - x − 3 gives 3
      - x + 2 gives −2
      - x gives 0
      - "2x − 5 gives [[5|2]]"
      - "7 gives no zero"
    caption: 'Each factor answers one question: what input makes me 0?'
```

## Ways to say and write it

```quarry-forms
words: 'Say: 3 is a zero of f. Or say: f of 3 is 0. Both mean that putting 3 in gives 0 out.'
sentence: A number c is a zero of a polynomial f when f(c) = 0. Every factor (x − c) in the factored form of f makes c a zero.
math:
- f(c) = 0
- f(3) = 0 and f(−2) = 0 for f(x) = (x − 3)(x + 2)
- the point (c, 0) on the graph, an x-intercept
- 'the zeros of f: x = −2 or x = 3'
- '{x | f(x) = 0}, the set of all the zeros'
analogy: 'Like the spots where a roller coaster track passes ground level on its way into or out of a tunnel: the height of the track there is exactly 0.'
visual:
  kind: machine
  params:
    input: "3"
    rule: f(x) = (x − 3)(x + 2)
    output: "0"
  caption: 'A zero is an input the machine turns into 0: 3 goes in, and (3 − 3)(3 + 2) = 0 × 5 = 0 comes out.'
```

## Strategy

```quarry-strategy
title: Choose a factoring route
flow:
- ask: Is the formula already one product?
  "yes": Solve each factor.
  "no": Take out a common factor, then look for squares, a trinomial or grouping.
```

## Going further

```quarry-parts
- title: Zeros of a product
  visual:
    kind: note
    params:
      lines:
      - f(x) = −2x(x + 4)(x − 1)
      - '−2: only a number, no zero'
      - 'x: gives x = 0'
      - 'x + 4: gives x = −4'
      - 'x − 1: gives x = 1'
    caption: Each factor with an x gives one zero, and the number in front gives none.
  plain: 'What it asks: Find zeros or intercepts from a factored formula.'
  strategy:
    title: The plan
    steps:
    - Write the formula as one product; factor any sums first.
    - Set each factor that contains x equal to zero. A number on its own, such as −2, gives no zero.
    - Solve each small equation, keeping every real solution.
    - Substitute into the original formula. Write each distinct zero once, or each intercept as a point.
  tips:
  - 'Trap: A nonzero number outside the factors is not a zero.'
  - 'Trick: Solve a factor such as x + 4 = 0 before reading its sign: its zero is −4, not 4.'
  facts: []
- title: A difference of squares or a sum of squares
  visual:
    kind: note
    params:
      lines:
      - q(x) = (x − 2)(x² − 49)
      - x² − 49 = (x − 7)(x + 7)
      - x − 2 gives 2
      - x − 7 gives 7
      - x + 7 gives −7
    caption: A difference of squares splits into two factors, so it gives two zeros.
  plain: 'What it asks: Decide which quadratic factors give real zeros.'
  strategy:
    title: The plan
    steps:
    - Look for a square minus a positive square.
    - Split a difference of squares into a minus bracket and a plus bracket.
    - Solve both brackets and every other factor that has an x.
    - A square plus a positive number gives no real zero; check the remaining candidates.
  tips:
  - 'Trap: Treating a sum of positive squares as a difference creates false real zeros.'
  - 'Trick: Set the squared quantity equal to the number first; its sign decides whether real roots exist.'
  facts: []
- title: Pull out what every term shares, then split the trinomial
  plain: |-
    What it asks: Find intercepts when all terms share a factor.

    Divide each term by the common factor. The remaining quadratic has three terms, so it is a trinomial. Its two bracket constants must have the right product and sum. The same method works with t or x.
  facts:
  - 'Why the common factor comes out: 3t² · t² = 3t^{4}, 3t² · (−2t) = −6t³ and 3t² · (−15) = −45t². Multiplying back gives the three terms you started with.'
  - 'Why the two numbers work: (t + p)(t + q) = t² + (p + q)t + pq. The middle number is the sum p + q, and the last number is the product pq.'
  - 'Rule: x² + bx + c = (x + p)(x + q) when p · q = c and p + q = b.'
  - 'Signs: when c is negative, the two numbers have opposite signs. When c is positive, both carry the sign of b.'
  - 'An intercept is a point, so write both coordinates: the zero 5 gives the point (5, 0).'
  visual:
    kind: note
    params:
      lines:
      - "3t^{4} − 6t³ − 45t²"
      - = 3t²(t² − 2t − 15)
      - 'Pairs that multiply to −15: 1 and −15, −1 and 15, 3 and −5, −3 and 5'
      - "3 + (−5) = −2"
      - = 3t²(t + 3)(t − 5)
    caption: The common factor comes out first, then the pair 3 and −5 splits the trinomial.
  example:
    id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/parts/common-factor-then-trinomial/example
    title: A common factor, then a trinomial
    q: Find the t-intercepts of h(t) = 3t^{4} − 6t³ − 45t².
    hints:
    - Every term can be divided by the same number and by the same power of t. Take that out in front first.
    - For the trinomial left in the bracket, look for two numbers that multiply to −15 and add to −2.
    steps:
    - do: Look for what every term shares. The numbers 3, −6 and −45 can all be divided by 3. The powers t^{4}, t³ and t² all hold at least t². So the common factor is 3t².
      because: A common factor is a piece that divides every term. Taking it out leaves a shorter formula to factor.
    - do: 'Pull it out: h(t) = 3t²(t² − 2t − 15).'
      because: 'Each term is divided by 3t²: 3t^{4} ÷ 3t² = t², −6t³ ÷ 3t² = −2t and −45t² ÷ 3t² = −15. Multiply back to be sure: 3t² · t² = 3t^{4}, 3t² · (−2t) = −6t³, 3t² · (−15) = −45t².'
    - do: Factor t² − 2t − 15. Find two numbers that multiply to −15 and add to −2. The pairs that multiply to −15 are 1 and −15, −1 and 15, 3 and −5, −3 and 5. Their sums are −14, 14, −2 and 2. The pair 3 and −5 adds to −2.
      because: (t + p)(t + q) multiplies out to t² + (p + q)t + pq, so the two numbers must add to the middle number and multiply to the last number.
    - do: 'Write the brackets: t² − 2t − 15 = (t + 3)(t − 5). So h(t) = 3t²(t + 3)(t − 5).'
      because: 'Multiply back: t² − 5t + 3t − 15 = t² − 2t − 15.'
    - do: Set each factor that holds t equal to 0. t² = 0 gives t = 0. t + 3 = 0 gives t = −3. t − 5 = 0 gives t = 5. The 3 in front gives no zero.
      because: A product is 0 only when one of its factors is 0, and the number 3 is never 0.
    - do: 'Write each zero as a point on the horizontal axis: (−3, 0), (0, 0) and (5, 0).'
      because: An intercept is a point of the graph. Its second coordinate is 0 because the output there is 0.
    a: |-
      h(t) = 3t²(t + 3)(t − 5)
      t-intercepts: (−3, 0), (0, 0) and (5, 0)
    check: 'Plug each zero into the original formula. h(−3) = 3(81) − 6(−27) − 45(9) = 243 + 162 − 405 = 0. h(0) = 0 − 0 − 0 = 0. h(5) = 3(625) − 6(125) − 45(25) = 1875 − 750 − 1125 = 0. An input that is not on the list gives another output: h(1) = 3 − 6 − 45 = −48.'
    visual:
      kind: fntable
      params:
        in: t
        out: h(t)
        x:
        - -4
        - -3
        - -1
        - 0
        - 1
        - 5
        - 6
        "y":
        - 432
        - 0
        - -36
        - 0
        - -48
        - 0
        - 972
        solve: 0
      caption: The three 0s in the output row sit under −3, 0 and 5.
    asks: Find the horizontal-axis intercepts as points.
    plan: Take out the common factor, split the trinomial, solve each factor and check.
  counter:
  - wrong: t² − 2t − 15 = (t − 3)(t + 5), because 3 · 5 = 15.
    why: 'Multiply back: (t − 3)(t + 5) = t² + 2t − 15. The middle term has the wrong sign, because −3 + 5 = 2, not −2.'
    right: 'The pair must add to −2, so the larger number carries the minus sign: 3 and −5. t² − 2t − 15 = (t + 3)(t − 5).'
  - wrong: After pulling out 3t², the zeros of h(t) = 3t²(t + 3)(t − 5) are only −3 and 5.
    why: The t² in front is a factor that holds t. At t = 0 it is 0, so the whole product is 0.
    right: 'There are three zeros: −3, 0 and 5. The graph meets the horizontal axis at (−3, 0), (0, 0) and (5, 0).'
  strategy:
    title: The plan
    steps:
    - Take out the largest number and power shared by every term.
    - For the remaining trinomial, find two numbers whose product is the last coefficient and whose sum is the middle coefficient.
    - Write the two brackets and set every factor that has the letter equal to zero.
    - Solve and substitute into the original formula.
    - 'Write each intercept as a point: (input, 0).'
  tips:
  - 'Trap: Dropping the power outside the brackets loses the zero at the origin.'
  - 'Trick: Check the product and the sum before writing brackets.'
- title: Group four terms
  visual:
    kind: area
    params:
      rows:
      - x²
      - −9
      cols:
      - x
      - "1"
      cells:
      - - x³
        - x²
      - - −9x
        - −9
    caption: 'A multiplication grid: the rows x² and −9 times the columns x and 1 give the four terms, so the four terms make (x² − 9)(x + 1), the two factors that grouping finds.'
  plain: 'What it asks: Find zeros when two pairs share a bracket.'
  strategy:
    title: The plan
    steps:
    - Group the terms into two pairs.
    - Take out a common factor from each pair.
    - Check that both remaining brackets match, including signs.
    - Take out the shared bracket and factor any difference of squares.
    - Solve every factor that has an x and substitute into the original sum.
  tips:
  - 'Trap: Mismatched brackets cannot be taken out as one common factor.'
  - 'Trick: Expand each grouped product once to check its signs.'
  facts: []
- title: A formula that factors like a quadratic
  plain: |-
    What it asks: Find real zeros when the powers fit a quadratic pattern.

    The powers four, two and zero form a quadratic in x squared. Factor that smaller pattern first, then solve for x. Keep exact square roots in the answer.
  facts:
  - 'Why x^{4} is a square: x² · x² = x^{4}, so x^{4} = (x²)².'
  - 'Rule: x^{4} + bx² + c = (x² + p)(x² + q) when p · q = c and p + q = b.'
  - 'x² − k with k positive: x² = k, so x = √{k} or x = −√{k}. When k is a perfect square such as 9, the bracket also splits as a difference of squares: x² − 9 = (x − 3)(x + 3).'
  - 'x² + k with k positive: no real zero, because x² is never negative.'
  - Exact answers keep the square-root sign. A decimal such as 1.414 is a rounded value, good for placing the point on a graph.
  visual:
    kind: note
    params:
      lines:
      - x^{4} + 5x² − 14, with x² as the block
      - block² + 5 · block − 14
      - "7 · (−2) = −14 and 7 + (−2) = 5"
      - (block + 7)(block − 2)
      - (x² + 7)(x² − 2)
      - 'x² + 7: no zero. x² − 2: x = √{2} or x = −√{2}'
    caption: Reading x² as one block turns a formula of degree 4 into a trinomial.
  example:
    id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/parts/a-formula-that-factors-like-a-quadratic/example
    title: A number in front, a block, and zeros that are square roots
    q: Find the x-intercepts of f(x) = 3x^{4} + 15x² − 42.
    hints:
    - Every term can be divided by 3. Take the 3 out first.
    - 'Read x² as one block. The bracket is then a trinomial: block² + 5 · block − 14.'
    steps:
    - do: 'Pull out the common factor 3: f(x) = 3(x^{4} + 5x² − 14).'
      because: "3, 15 and −42 can all be divided by 3. Multiply back: 3 · x^{4} = 3x^{4}, 3 · 5x² = 15x², 3 · (−14) = −42."
    - do: Read x² as one block. Since x^{4} = (x²)², the bracket is block² + 5 · block − 14.
      because: The first power, 4, is twice the middle power, 2, and the last term has no x. That is the shape of a trinomial.
    - do: Find two numbers that multiply to −14 and add to 5. The pairs that multiply to −14 are 1 and −14, −1 and 14, 2 and −7, −2 and 7. Their sums are −13, 13, −5 and 5. The pair −2 and 7 adds to 5.
      because: 'The same rule as for any trinomial: the two numbers multiply to the last number and add to the middle number.'
    - do: 'Write the brackets with x² back in place of the block: f(x) = 3(x² + 7)(x² − 2).'
      because: 'Multiply back: x^{4} − 2x² + 7x² − 14 = x^{4} + 5x² − 14.'
    - do: Take x² + 7. Setting it equal to 0 gives x² = −7. No real number works, so this bracket gives no zero.
      because: A square is never negative, so x² + 7 is always 7 or more.
    - do: Take x² − 2. Setting it equal to 0 gives x² = 2, so x = √{2} or x = −√{2}.
      because: 'Two numbers square to 2: the positive square root and its negative. √{2} is about 1.414.'
    - do: 'Write the intercepts as points: (−√{2}, 0) and (√{2}, 0).'
      because: The 3 in front and the bracket x² + 7 are never 0, so they add no intercepts.
    a: |-
      f(x) = 3(x² + 7)(x² − 2)
      x-intercepts: (−√{2}, 0) and (√{2}, 0)
    check: 'Plug x² = 2 into the original formula. Then x^{4} = 2 · 2 = 4, so the output is 3(4) + 15(2) − 42 = 12 + 30 − 42 = 0, for √{2} and for −√{2}. The signs on each side agree with a crossing between 1 and 2: f(1) = 3 + 15 − 42 = −24 is negative and f(2) = 48 + 60 − 42 = 66 is positive, and 1.414 is between 1 and 2.'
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
        - 2
        "y":
        - 66
        - -24
        - -42
        - -24
        - 66
      caption: The output changes sign between −2 and −1 and between 1 and 2, where −√{2} and √{2} sit.
    asks: Find the real x-intercepts as points.
    plan: Take out the common number 3, factor in x squared, then solve the brackets over the real numbers.
  counter:
  - wrong: x² − 2 = 0 gives x = 1, because 2 ÷ 2 = 1.
    why: x² means x times x, not 2 times x. 1 · 1 = 1, not 2.
    right: 'x² = 2 gives x = √{2} or x = −√{2}. Check: √{2} · √{2} = 2.'
  - wrong: x² + 7 gives the zeros √{7} and −√{7}.
    why: 'Plug in: (√{7})² + 7 = 7 + 7 = 14, not 0. The plus sign makes the bracket 7 or more for every real x.'
    right: Only a bracket x² minus a positive number gives real zeros. x² + 7 gives none.
  strategy:
    title: The plan
    steps:
    - Take out any common factor.
    - Treat x squared as one temporary variable.
    - Factor that quadratic, then replace the temporary variable with x squared.
    - Solve each bracket. When x² equals a positive number, x is its square root or the negative of it. When x² equals a negative number, there is no real solution.
    - Include zeros from the common factor and check them in the original formula.
  tips:
  - 'Trap: Keeping only the positive square root loses a real zero.'
  - 'Trick: A bracket x squared plus a positive number has no real zero.'
```

## Common mistakes

```quarry-counter
- wrong: The zeros of f(x) = (x + 5)(x − 1) are 5 and −1.
  why: 'That copies the numbers with the signs they have inside the factors. Plug in 5: (5 + 5)(5 − 1) = 10 · 4 = 40, not 0.'
  right: 'Ask what makes each factor 0: x + 5 = 0 at x = −5, and x − 1 = 0 at x = 1. The zeros are −5 and 1: f(−5) = 0 · (−6) = 0 and f(1) = 6 · 0 = 0.'
- wrong: f(x) = 4(x − 2) has two zeros, 4 and 2.
  why: The 4 is only a number. It stays 4 for every input, so it is never 0, and f(4) = 4 · 2 = 8, not 0.
  right: 'The only zero is 2: f(2) = 4 · 0 = 0. A number in front changes how tall the graph is, not where it meets the x-axis.'
- wrong: f(x) = x(x − 4) has one zero, 4.
  why: The lone x is a factor too. It is (x − 0), and f(0) = 0 · (−4) = 0.
  right: There are two zeros, 0 and 4. The graph passes through the origin (0, 0) and through (4, 0).
- wrong: The factor 3x − 6 gives the zero 6.
  why: 'Plug in 6: 3 · 6 − 6 = 18 − 6 = 12, not 0. The 3 in front of x changes the answer.'
  right: 'Solve 3x − 6 = 0: add 6 to get 3x = 6, then divide by 3 to get x = 2. Check: 3 · 2 − 6 = 0.'
- wrong: f(x) = (x − 2)(x + 3) + 6 has zeros 2 and −3.
  why: The + 6 outside the brackets makes f a sum, not a product, so the rule does not apply. f(2) = 0 · 5 + 6 = 6, not 0.
  right: 'Multiply out first: x² + x − 6 + 6 = x² + x = x(x + 1). The zeros are 0 and −1: f(0) = (−2)(3) + 6 = 0 and f(−1) = (−3)(2) + 6 = 0.'
- wrong: x² + 9 = (x − 3)(x + 3), so (x − 1)(x² + 9) has zeros 1, 3 and −3.
  why: '(x − 3)(x + 3) multiplies out to x² − 9, not x² + 9. Plug in 3: (3 − 1)(9 + 9) = 2 · 18 = 36, not 0.'
  right: x² + 9 is never 0, because x² is never negative, so x² + 9 is always 9 or more. The only zero is 1.
```

## Tips

- Ask each factor one question: what input makes you 0? That input is the zero.
- Memory device: **the zero wears the opposite sign**. x − 3 gives 3 and x + 3 gives −3. The shortcut holds only when x stands alone with no number in front; for 2x − 5, solve instead.
- Check every zero by plugging it into the original formula. The output must come out exactly 0; any other number means a sign or a solving step slipped.
- A lone x is the factor (x − 0), so it gives the zero 0 and the graph passes through the origin.
- A factor that shows up more than once, such as (x − 4)² = (x − 4)(x − 4), still gives only the one zero 4. How many times it repeats changes what the graph does there; the next lesson takes that up.
- You will also hear a zero called a root: a solution of f(x) = 0. Keep the word apart from the square-root sign, although a root can be a square root: the roots of x² − 2 are √2 and −√2. The point (c, 0) where the graph meets the x-axis is called an x-intercept.

## Reminders

```quarry-remind
- skill: Zero times anything
  text: 'A product with a 0 in it is 0: 7 × 0 = 0 and (−4) × 0 × 12 = 0.'
- skill: Solving a linear equation
  text: 'Do the same thing to both sides to undo each step: 2x − 5 = 0, add 5 to get 2x = 5, divide by 2 to get x = [[5|2]].'
- skill: Plugging in a negative number
  text: 'Wrap it in parentheses first: at x = −4, x + 4 = (−4) + 4 = 0 and x − 1 = (−4) − 1 = −5.'
- skill: Powers of a negative number
  text: 'An even power comes out positive and an odd power negative: (−4)² = 16 and (−4)³ = −64.'
- skill: Multiplying two brackets
  text: 'Multiply each term of the first by each term of the second: (x + 4)(x − 1) = x² − x + 4x − 4 = x² + 3x − 4.'
- skill: Difference of squares
  text: a² − b² = (a − b)(a + b), so x² − 25 = (x − 5)(x + 5). It needs a minus between the squares; x² + 25 does not split this way.
- skill: Factoring by grouping
  text: 'Pull a common factor from each pair, then pull out the shared bracket: x³ + 5x² − x − 5 = x²(x + 5) − 1(x + 5) = (x² − 1)(x + 5).'
- skill: A square is never negative
  text: "3² = 9, (−3)² = 9 and 0² = 0, so x² is 0 or more and x² + 1 is 1 or more."
- skill: Factoring x² + bx + c
  text: 'Find two numbers that multiply to c and add to b: x² + 7x + 12 = (x + 3)(x + 4), because 3 · 4 = 12 and 3 + 4 = 7.'
- skill: Square roots
  text: '√{9} = 3 because 3 · 3 = 9. When the number is not a perfect square, keep the sign: √{5} · √{5} = 5, and √{5} is about 2.236.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: two minus signs'
  q: Find the zeros of f(x) = (x − 2)(x − 7).
  steps:
  - do: 'Set the first factor equal to 0: x − 2 = 0, then add 2 to both sides: x = 2.'
    because: 'This finds the input that makes x − 2 equal 0. Plug it back in: 2 − 2 = 0, so f(2) = 0 · (−5) = 0.'
  - do: 'Set the second factor equal to 0: x − 7 = 0, then add 7 to both sides: x = 7.'
    because: 'This finds the input that makes x − 7 equal 0. Plug it back in: f(7) = 5 · 0 = 0.'
  - do: 'List the zeros: 2 and 7.'
    because: Each factor gave one zero, and by the zero product property no other input makes the product 0.
  a: |-
    x = 2
    x = 7
  check: 'Multiply out: (x − 2)(x − 7) = x² − 9x + 14. Then f(2) = 4 − 18 + 14 = 0 and f(7) = 49 − 63 + 14 = 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 4.5
      k: -6.25
      xr:
      - 0
      - 9
      yr:
      - -7
      - 15
      points:
      - - 2
        - 0
        - (2, 0)
      - - 7
        - 0
        - (7, 0)
    caption: The graph of f meets the x-axis at 2 and at 7, one point for each factor.
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-1-two-minus-signs
  asks: Find the inputs that make the product zero.
  plan: Set each bracket equal to zero and solve.
- title: 'rung 2: a plus sign gives a negative zero'
  q: Find the zeros of g(x) = (x + 6)(x − 1).
  steps:
  - do: 'Set x + 6 = 0, then subtract 6 from both sides: x = −6.'
    because: 'This finds the input that makes x + 6 equal 0. Plug it back in: −6 + 6 = 0, so g(−6) = 0 · (−7) = 0. The gotcha: the plus in the factor gives a negative zero.'
  - do: 'Set x − 1 = 0, then add 1 to both sides: x = 1.'
    because: 'This finds the input that makes x − 1 equal 0. Plug it back in: g(1) = 7 · 0 = 0.'
  - do: 'List the zeros from smallest to largest: −6, 1.'
    because: Each factor gave one zero, and no other input makes either factor 0.
  a: |-
    x = −6
    x = 1
  check: 'Multiply out: (x + 6)(x − 1) = x² + 5x − 6. Then g(−6) = 36 − 30 − 6 = 0 and g(1) = 1 + 5 − 6 = 0. The tempting wrong answer 6 gives g(6) = 12 · 5 = 60, not 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: -2.5
      k: -12.25
      xr:
      - -8
      - 3
      yr:
      - -13
      - 10
      points:
      - - -6
        - 0
        - (−6, 0)
      - - 1
        - 0
        - (1, 0)
    caption: The graph of g meets the x-axis at −6, on the negative side, because the factor is x + 6.
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-2-a-plus-sign-gives-a-negative-zero
  asks: Find the inputs that make the product zero.
  plan: Set each bracket equal to zero and solve.
- title: 'rung 3: a number in front and a lone x'
  q: Find the zeros of h(x) = 5x(x − 8).
  steps:
  - do: Skip the factor 5.
    because: 'It is 5 for every input and never 0, so it cannot make the product 0. The gotcha: 5 is not a zero.'
  - do: 'Set the lone x equal to 0: x = 0.'
    because: 'This finds the input that makes the factor x equal 0, since x is (x − 0). Plug it back in: h(0) = 5 · 0 · (−8) = 0.'
  - do: 'Set x − 8 = 0, then add 8 to both sides: x = 8.'
    because: 'This finds the input that makes x − 8 equal 0. Plug it back in: h(8) = 5 · 8 · 0 = 0.'
  a: |-
    x = 0
    x = 8
  check: 'Multiply out: h(x) = 5x² − 40x. Then h(0) = 0 − 0 = 0 and h(8) = 5 · 64 − 40 · 8 = 320 − 320 = 0. The tempting 5 gives h(5) = 125 − 200 = −75, not 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: 5
      b: 1
      h: 4
      k: -80
      xr:
      - -2
      - 10
      yr:
      - -90
      - 70
      points:
      - - 0
        - 0
        - (0, 0)
      - - 8
        - 0
        - (8, 0)
    caption: The graph of h passes through the origin, the zero from the lone x, and meets the axis again at 8, while the 5 adds no zero.
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-3-a-number-in-front-and-a-lone-x
  asks: Find the inputs that make the product zero.
  plan: Skip the number in front, set each factor with an x equal to zero, then solve.
- title: 'rung 4: a number in front of x inside a factor'
  q: Find the zeros of p(x) = (2x − 5)(x + 3).
  steps:
  - do: 'Set 2x − 5 = 0. Add 5 to both sides: 2x = 5. Divide both sides by 2: x = [[5|2]].'
    because: 'This finds the input that makes 2x − 5 equal 0. The gotcha: reading off the 5 would be wrong because of the 2 in front of x. Plug it back in: 2 · [[5|2]] = 5, and 5 − 5 = 0.'
  - do: 'Set x + 3 = 0, then subtract 3 from both sides: x = −3.'
    because: 'This finds the input that makes x + 3 equal 0. Plug it back in: −3 + 3 = 0.'
  - do: 'List the zeros from smallest to largest: −3, [[5|2]].'
    because: '[[5|2]] is 2.5, which is more than −3.'
  a: |-
    x = −3
    x = [[5|2]], which is 2.5
  check: 'Pull the 2 out of the first factor: 2x − 5 = 2(x − [[5|2]]), because 2 · [[5|2]] = 5. So p(x) = 2(x − [[5|2]])(x + 3), and the factor (x − [[5|2]]) has the plain shape x − c with c = [[5|2]]. The tempting 5 gives p(5) = 5 · 8 = 40, not 0.'
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      b: 1
      h: -0.25
      k: -15.125
      xr:
      - -5
      - 4
      yr:
      - -16
      - 16
      points:
      - - -3
        - 0
        - (−3, 0)
      - - 2.5
        - 0
        - (2.5, 0)
    caption: The graph of p meets the x-axis at −3 and at 2.5, which is [[5|2]], and not at 5.
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-4-a-number-in-front-of-x-inside-a-factor
  asks: Find the zeros, including one from a factor like 2x − 5.
  plan: Set each bracket equal to zero; divide by the number multiplying x.
- title: 'rung 5: factor a difference of squares first'
  q: Find the zeros of q(x) = (x − 2)(x² − 49).
  steps:
  - do: 'Factor x² − 49 as a difference of squares: x² − 49 = (x − 7)(x + 7).'
    because: "49 is 7², and a² − b² = (a − b)(a + b). Now every factor has the shape x − c or x + c."
  - do: 'Rewrite: q(x) = (x − 2)(x − 7)(x + 7).'
    because: It is the same polynomial, now fully in factored form.
  - do: 'Set each factor equal to 0: x − 2 = 0 gives x = 2, x − 7 = 0 gives x = 7, and x + 7 = 0 gives x = −7.'
    because: 'Each small equation finds the one input that makes that factor 0. Plug them back in: 2 − 2 = 0, 7 − 7 = 0 and −7 + 7 = 0.'
  - do: 'List the zeros from smallest to largest: −7, 2, 7.'
    because: 'Three factors with x give three zeros. The gotcha: stopping at 7 and forgetting −7.'
  a: |-
    x = −7
    x = 2
    x = 7
  check: 'Solve x² − 49 = 0 a second way: add 49 to both sides to get x² = 49, and both 7 and −7 square to 49, since 7² = 49 and (−7)² = 49. Plug into the original: q(7) = 5 · (49 − 49) = 0, q(−7) = (−9) · (49 − 49) = 0 and q(2) = 0 · (4 − 49) = 0.'
  visual:
    kind: note
    params:
      lines:
      - x² − 49 = (x − 7)(x + 7)
      - x − 2 gives 2
      - x − 7 gives 7
      - x + 7 gives −7
    caption: A difference of squares splits into two factors, so it gives two zeros.
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-5-factor-a-difference-of-squares-first
  asks: Find every real zero.
  plan: Split the difference of squares into two brackets, then set each factor equal to zero.
- title: 'rung 6: a factor that is never 0'
  q: Find the zeros of r(x) = (x + 3)(x² + 4).
  steps:
  - do: 'Set x + 3 = 0, then subtract 3 from both sides: x = −3.'
    because: 'This finds the input that makes x + 3 equal 0. Plug it back in: r(−3) = 0 · (9 + 4) = 0.'
  - do: Try to set x² + 4 = 0. Subtracting 4 from both sides gives x² = −4.
    because: This asks which input would make the second factor 0.
  - do: No real number works, so x² + 4 gives no zero.
    because: 'A square is never negative: 2² = 4 and (−2)² = 4. So x² + 4 is always 4 or more. The gotcha: x² + 4 does not split into (x − 2)(x + 2), which multiplies out to x² − 4.'
  - do: The only zero is −3.
    because: Only the first factor can ever be 0.
  a: x = −3, the only zero
  check: 'Look at the table of the second factor, x² + 4: its smallest output is the 4 under 0, and no column holds a 0. That matches the reason: x² is never below 0, so x² + 4 is never below 4. The tempting extra zero 2 gives r(2) = 5 · 8 = 40, not 0.'
  visuals:
  - kind: squares
    params: {}
    caption: The graph of y = x² never dips below the x-axis, so x² + 4 never gets down to 0.
  - kind: fntable
    params:
      in: x
      out: x² + 4
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - 13
      - 8
      - 5
      - 4
      - 5
      - 8
      - 13
    caption: The smallest output of x² + 4 is the 4 under 0, and no column holds a 0.
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-6-a-factor-that-is-never-0
  asks: Find every real zero.
  plan: Set each factor equal to zero; a square plus a positive number has no real solution.
- title: 'rung 7: factor by grouping first'
  q: Find the zeros of s(x) = x³ + x² − 9x − 9.
  steps:
  - do: 'Notice that s is a sum of four terms, not a product, so factor it first. Group the terms in pairs: (x³ + x²) + (−9x − 9).'
    because: Zeros can be read only from factored form, and each pair has a common factor.
  - do: 'Pull the common factor out of each pair: x²(x + 1) − 9(x + 1).'
    because: x³ + x² = x²(x + 1) and −9x − 9 = −9(x + 1). Both pairs now hold the same bracket (x + 1).
  - do: 'Pull out the shared bracket: (x² − 9)(x + 1).'
    because: 'This is distributing run backward: x² · (x + 1) − 9 · (x + 1) = (x² − 9)(x + 1).'
  - do: 'Factor x² − 9 as a difference of squares: s(x) = (x − 3)(x + 3)(x + 1).'
    because: "9 is 3², and a² − b² = (a − b)(a + b)."
  - do: 'Set each factor equal to 0: x − 3 = 0 gives 3, x + 3 = 0 gives −3, and x + 1 = 0 gives −1.'
    because: 'Each small equation finds the one input that makes that factor 0. Plug them back in: 3 − 3 = 0, −3 + 3 = 0 and −1 + 1 = 0.'
  - do: 'List the zeros from smallest to largest: −3, −1, 3.'
    because: Three factors with x give three zeros.
  a: |-
    x = −3
    x = −1
    x = 3
  check: 'Plug each zero into the original four terms, a second way: s(−3) = −27 + 9 + 27 − 9 = 0, s(−1) = −1 + 1 + 9 − 9 = 0 and s(3) = 27 + 9 − 27 − 9 = 0.'
  visual:
    kind: area
    params:
      rows:
      - x²
      - −9
      cols:
      - x
      - "1"
      cells:
      - - x³
        - x²
      - - −9x
        - −9
    caption: 'A multiplication grid: the rows x² and −9 times the columns x and 1 give the four terms, so the four terms make (x² − 9)(x + 1), the two factors that grouping finds.'
  id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/rung-7-factor-by-grouping-first
  asks: Find the zeros of a four-term polynomial.
  plan: Group pairs, take out the shared bracket, then solve every factor.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/common-factor-then-a-trinomial
  title: 'rung 8: a common factor, then a trinomial'
  q: Find the x-intercepts of f(x) = x³ − 2x² − 24x.
  hints:
  - Every term holds an x. Take it out in front.
  - For x² − 2x − 24, look for two numbers that multiply to −24 and add to −2.
  steps:
  - do: 'Pull out the common factor x: f(x) = x(x² − 2x − 24).'
    because: 'Every term holds at least one x. Multiply back: x · x² = x³, x · (−2x) = −2x², x · (−24) = −24x.'
  - do: 'Find two numbers that multiply to −24 and add to −2. Try the pairs with the larger number negative: 1 and −24 add to −23, 2 and −12 add to −10, 3 and −8 add to −5, 4 and −6 add to −2. The pair is 4 and −6.'
    because: The product is negative, so the numbers have opposite signs. The sum is negative, so the larger one carries the minus sign.
  - do: 'Write the brackets: f(x) = x(x + 4)(x − 6).'
    because: 'Multiply back: (x + 4)(x − 6) = x² − 6x + 4x − 24 = x² − 2x − 24.'
  - do: 'Set each factor equal to 0: x = 0, x + 4 = 0 gives x = −4, and x − 6 = 0 gives x = 6.'
    because: Each small equation finds the one input that makes that factor 0. The lone x in front is a factor too.
  - do: 'Write the points from left to right: (−4, 0), (0, 0) and (6, 0).'
    because: An x-intercept is a point on the x-axis, so its second coordinate is 0.
  a: |-
    f(x) = x(x + 4)(x − 6)
    x-intercepts: (−4, 0), (0, 0) and (6, 0)
  check: 'Plug into the original formula: f(−4) = −64 − 32 + 96 = 0, f(0) = 0 and f(6) = 216 − 72 − 144 = 0. The tempting wrong sign fails: f(4) = 64 − 32 − 96 = −64, not 0.'
  visual:
    kind: note
    params:
      lines:
      - x³ − 2x² − 24x = x(x² − 2x − 24)
      - "4 · (−6) = −24 and 4 + (−6) = −2"
      - x(x + 4)(x − 6)
      - x gives 0, x + 4 gives −4, x − 6 gives 6
    caption: A common factor first, then two numbers that multiply to −24 and add to −2.
  asks: Find the x-intercepts as points.
  plan: Take out the common x, factor the trinomial, set each factor equal to zero, then write the points.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/grouping-with-a-number-in-front-of-x
  title: 'rung 9: grouping when the shared bracket has a number in front of x'
  q: Find the zeros of g(x) = 3x³ − 2x² − 27x + 18.
  hints:
  - 'Four terms and no factor shared by all of them: group the terms in pairs.'
  - The shared bracket is 3x − 2. Solve 3x − 2 = 0 for its zero. Do not read the 2 off.
  steps:
  - do: 'Group the terms in pairs: (3x³ − 2x²) + (−27x + 18).'
    because: Four terms with no factor shared by all of them call for grouping. Each pair has its own common factor.
  - do: 'Pull the common factor out of each pair: x²(3x − 2) − 9(3x − 2).'
    because: "3x³ − 2x² = x²(3x − 2). Taking −9 out of the second pair gives −27x + 18 = −9(3x − 2), the same bracket."
  - do: 'Pull out the shared bracket: g(x) = (3x − 2)(x² − 9).'
    because: Both pieces hold (3x − 2), so it comes out in front, the way 5 · 7 − 3 · 7 = (5 − 3) · 7.
  - do: 'Factor x² − 9 as a difference of squares: g(x) = (3x − 2)(x − 3)(x + 3).'
    because: "9 is 3², and a² − b² = (a − b)(a + b)."
  - do: 'Set each factor equal to 0. 3x − 2 = 0: add 2 to get 3x = 2, then divide by 3 to get x = [[2|3]]. x − 3 = 0 gives x = 3. x + 3 = 0 gives x = −3.'
    because: Each small equation finds the input that makes that factor 0. The 3 in front of x means you solve the equation.
  - do: 'List the zeros from smallest to largest: −3, [[2|3]], 3.'
    because: '[[2|3]] is between 0 and 1.'
  a: |-
    x = −3
    x = [[2|3]]
    x = 3
  check: Plug each zero into the original formula. g(3) = 81 − 18 − 81 + 18 = 0. g(−3) = −81 − 18 + 81 + 18 = 0. g([[2|3]]) = 3 · [[8|27]] − 2 · [[4|9]] − 27 · [[2|3]] + 18 = [[8|9]] − [[8|9]] − 18 + 18 = 0. The tempting 2 gives g(2) = 24 − 8 − 54 + 18 = −20, not 0.
  visual:
    kind: area
    params:
      rows:
      - x²
      - −9
      cols:
      - "3x"
      - −2
      cells:
      - - "3x³"
        - −2x²
      - - −27x
        - "18"
    caption: The rows x² and −9 times the columns 3x and −2 give the four terms, so g(x) = (x² − 9)(3x − 2).
  asks: Find the zeros of a four-term polynomial.
  plan: Group pairs, take out the shared bracket, then solve every factor.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/a-common-factor-then-a-trinomial-in-x-squared
  title: 'rung 10: a common factor, then a trinomial in x²'
  q: Find the x-intercepts of p(x) = x^{5} − 10x³ + 9x.
  hints:
  - Every term holds an x. Take it out, then read x² as one block in what is left.
  - Both brackets you get are differences of squares, so each one splits again.
  steps:
  - do: 'Pull out the common factor x: p(x) = x(x^{4} − 10x² + 9).'
    because: 'Every term holds at least one x. Multiply back: x · x^{4} = x^{5}, x · (−10x²) = −10x³, x · 9 = 9x.'
  - do: 'Read x² as one block: the bracket is block² − 10 · block + 9. Find two numbers that multiply to 9 and add to −10: −1 and −9.'
    because: The product is positive and the sum is negative, so both numbers are negative. −1 · (−9) = 9 and −1 + (−9) = −10.
  - do: 'Write the brackets: p(x) = x(x² − 1)(x² − 9).'
    because: 'Multiply back: x^{4} − 9x² − x² + 9 = x^{4} − 10x² + 9.'
  - do: 'Factor each difference of squares: x² − 1 = (x − 1)(x + 1) and x² − 9 = (x − 3)(x + 3). So p(x) = x(x − 1)(x + 1)(x − 3)(x + 3).'
    because: "1 is 1² and 9 is 3², and a² − b² = (a − b)(a + b)."
  - do: 'Set each factor equal to 0: x = 0, x = 1, x = −1, x = 3 and x = −3.'
    because: Five factors that hold x give five zeros, which fits the degree 5.
  - do: 'Write the points from left to right: (−3, 0), (−1, 0), (0, 0), (1, 0) and (3, 0).'
    because: Each zero c gives the x-intercept (c, 0).
  a: |-
    p(x) = x(x − 1)(x + 1)(x − 3)(x + 3)
    x-intercepts: (−3, 0), (−1, 0), (0, 0), (1, 0) and (3, 0)
  check: 'Plug into the original formula: p(1) = 1 − 10 + 9 = 0, p(−1) = −1 + 10 − 9 = 0, p(3) = 243 − 270 + 27 = 0, p(−3) = −243 + 270 − 27 = 0 and p(0) = 0. An input that is not on the list gives another output: p(2) = 32 − 80 + 18 = −30.'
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
      - 0
      - 30
      - 0
      - 0
      - 0
      - -30
      - 0
      solve: 0
    caption: Five 0s in the output row, under −3, −1, 0, 1 and 3.
  asks: Find the x-intercepts as points.
  plan: Take out x, factor the bracket as a quadratic in x squared, split each difference of squares, then solve every factor.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/ladder/zeros-that-are-square-roots
  title: 'rung 11: zeros that are square roots'
  q: Find the zeros of q(x) = x^{6} − 4x^{4} − 12x².
  hints:
  - Every term holds x². Take x² out in front, then read x² as one block in what is left.
  - A bracket x² minus a number gives two zeros, a square root and its negative. A bracket x² plus a number gives none.
  steps:
  - do: 'Pull out the common factor x²: q(x) = x²(x^{4} − 4x² − 12).'
    because: 'Every term holds at least x². Multiply back: x² · x^{4} = x^{6}, x² · (−4x²) = −4x^{4}, x² · (−12) = −12x².'
  - do: 'Read x² as one block: the bracket is block² − 4 · block − 12. Find two numbers that multiply to −12 and add to −4: 2 and −6.'
    because: "2 · (−6) = −12 and 2 + (−6) = −4."
  - do: 'Write the brackets: q(x) = x²(x² + 2)(x² − 6).'
    because: 'Multiply back: x^{4} − 6x² + 2x² − 12 = x^{4} − 4x² − 12.'
  - do: 'Take the x² in front: x² = 0 gives x = 0.'
    because: The factor in front holds x, so it gives a zero.
  - do: 'Take x² + 2: setting it equal to 0 gives x² = −2. No real number works, so this bracket gives no zero.'
    because: A square is never negative, so x² + 2 is always 2 or more.
  - do: 'Take x² − 6: setting it equal to 0 gives x² = 6, so x = √{6} or x = −√{6}.'
    because: Both square to 6. 6 is not a perfect square, so the exact answer keeps the square-root sign. √{6} is about 2.449.
  - do: 'List the zeros from smallest to largest: −√{6}, 0, √{6}.'
    because: −√{6} is about −2.449 and √{6} is about 2.449.
  a: |-
    x = −√{6}
    x = 0
    x = √{6}
  check: 'Plug x² = 6 into the original formula: x^{4} = 36 and x^{6} = 216, so the output is 216 − 4(36) − 12(6) = 216 − 144 − 72 = 0. The signs on each side agree: q(2) = 64 − 64 − 48 = −48 is negative and q(3) = 729 − 324 − 108 = 297 is positive, and 2.449 is between 2 and 3.'
  visual:
    kind: note
    params:
      lines:
      - x^{6} − 4x^{4} − 12x² = x²(x^{4} − 4x² − 12)
      - = x²(x² + 2)(x² − 6)
      - x² gives 0
      - x² + 2 gives no zero
      - x² − 6 gives √{6} and −√{6}
    caption: 'Three kinds of bracket: one gives 0, one gives nothing, and one gives a square root and its negative.'
  asks: Find exact real zeros after factoring a quadratic in x squared.
  plan: Keep the common power of x; factor in x squared and take both real square roots.
```

## Flash cards

```quarry-flash
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/flash/what-is-a-zero-of-a
  q: What is a zero of a polynomial, and where does it show up on the graph?
  a: |-
    It is an input that gives the output 0.
    On the graph, a real zero c marks the point (c, 0) where the curve meets the x-axis.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/flash/why-does-one-factor-equal-to
  q: Why does one factor equal to 0 make the whole product 0?
  a: |-
    Zero times any number is 0.
    It works like holiday lights wired in a row: one burned-out bulb makes the whole string go dark.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/flash/what-zero-does-the-factor-x
  q: What zero does the factor (x + 9) give?
  a: |-
    −9, not 9.
    Ask what input makes the factor 0: −9 + 9 = 0.
- id: college-algebra/graphs-of-polynomial-functions/zeros-from-the-factored-form/flash/find-the-zeros-of-f-x
  q: Find the zeros of f(x) = 3x(x − 4)(x + 6).
  a: |-
    The zeros are −6, 0 and 4.
    x + 6 = 0 gives x = −6, the lone x gives x = 0, and x − 4 = 0 gives x = 4.
    The 3 is only a number, so it gives no zero.
```

## What to keep

- What a test asks from this lesson: the zeros of a polynomial, or its x-intercepts written as points, from a formula that is factored and from a formula you must factor first.
- Four ways to factor first, in the order to try them: pull out a common factor, group four terms in pairs, split a trinomial with two numbers that multiply to its last number and add to its middle number, and read x² as one block when the powers are 4 and 2.
- After factoring, take the brackets one at a time. A number gives no zero. A power of x gives 0. x − c gives c. ax − b is solved. x² − k gives √{k} and −√{k}. x² + k gives none.
