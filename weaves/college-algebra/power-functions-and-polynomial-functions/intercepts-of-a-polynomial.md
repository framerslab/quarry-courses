---
id: "8094e4cc-e41d-5f59-a139-0f2f4c2feabb"
slug: intercepts-of-a-polynomial
title: Intercepts of a polynomial
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Intercepts of a polynomial

## In plain words

**The big picture.** Find where a polynomial graph meets each axis. Set the input to zero for the y-intercept and the output to zero for x-intercepts. Add these points to the end behavior you already know; next, use turns to narrow the possible degree.

Picture a hiking trail drawn on graph paper. The x-axis is sea level. The y-axis is a signpost standing at the start, where x is 0. The **y-intercept** is the spot where the trail passes the signpost, and you find its height by putting 0 in for x. The **x-intercepts** are the spots where the trail touches sea level, so the height there is 0. Finding them means solving f(x) = 0, which is harder, because x sits inside powers. The way in is factoring: rewriting the polynomial as pieces multiplied together. Each piece is called a factor. A product can be 0 only when one of its factors is 0, so each factor hands you one small equation you can solve.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  b: 1
  h: 1
  k: -4
  xr:
  - -3
  - 5
  yr:
  - -5
  - 6
  points:
  - - -1
    - 0
    - (−1, 0)
  - - 3
    - 0
    - (3, 0)
  - - 0
    - -3
    - (0, −3)
caption: The graph of f(x) = x² − 2x − 3 = (x + 1)(x − 3) meets the x-axis at −1 and 3 and passes the y-axis at −3.
```

![The graph of y = (x − 1)² − 4 for x from −3 to 5.](./assets/diagrams/intercepts-of-a-polynomial-picture-1.svg)

## Why it works

Every point on the y-axis has x = 0, so the graph can meet that axis only at (0, f(0)). Every point on the x-axis has y = 0, so the graph meets that axis only where f(x) = 0. Factoring works because of a fact about zero: two numbers that are both not zero never multiply to zero. So when a product is 0, at least one factor must be 0. No other number behaves this way. A product of 6 could be 1 · 6, 2 · 3 or many other pairs, so it fixes neither factor's value; it tells you only that neither factor is 0.

## The rule

y-intercept: the point (0, f(0)). When the polynomial is written term by term, f(0) is the constant term, the term with no x. x-intercepts: the points (c, 0) for every real number c with f(c) = 0. Zero product property: if A · B = 0, then A = 0 or B = 0.

## How to do it

1. For f(x) = 2x² − 4x − 30, use the y-intercept rule: set x = 0 because every point on the y-axis has that input. f(0) = −30, so the y-intercept is (0, −30).
2. Use the x-intercept rule: set the output to zero because every point on the x-axis has height zero. Solve 2x² − 4x − 30 = 0. Pull out the common factor 2 to get 2(x² − 2x − 15) = 0; distributing 2 gives back all three terms.
3. Factor x² − 2x − 15: look for two numbers whose product is −15, the number with no x, and whose sum is −2, the number in front of x. They are 3 and −5, so x² − 2x − 15 = (x + 3)(x − 5). Multiplying out checks it: x² − 5x + 3x − 15 = x² − 2x − 15.
4. Apply the zero product property to 2(x + 3)(x − 5) = 0. The factor 2 cannot be zero, so solve x + 3 = 0 or x − 5 = 0. This gives x = −3 or x = 5. Use the x-intercept rule to write (−3, 0) and (5, 0).
5. Check each input in the original formula: f(−3) = 18 + 12 − 30 = 0 and f(5) = 50 − 20 − 30 = 0. Both points have the required height zero. Check the y-intercept with the factored form too: 2(0 + 3)(0 − 5) = −30.

## Table

```quarry-table
head:
- Question
- y-intercept
- x-intercepts
rows:
- - What is set to 0
  - 'the input: x = 0'
  - 'the output: f(x) = 0'
- - What you do
  - put 0 in for x and compute
  - factor, set each factor to 0, and keep the real solutions
- - How many there are
  - exactly one
  - 'for a polynomial other than 0: none, one, or several, never more than its degree; for the zero polynomial, every x'
- - How it is written
  - (0, f(0))
  - (c, 0)
- - Shortcut
  - the constant term
  - each real value that makes a factor 0, a lone x out front included
```

## Worked example

```quarry-example
title: Both kinds of intercept for f(x) = 2x² − 4x − 30
q: Find the y-intercept and the x-intercepts of f(x) = 2x² − 4x − 30.
steps:
- do: 'Say what is asked. For the y-intercept: the input is 0, find the output. For the x-intercepts: the output is 0, find every input that gives it.'
  because: The two questions set different things to zero, so they are two separate jobs.
- do: 'Put 0 in for x: f(0) = 2(0)² − 4(0) − 30 = 0 − 0 − 30 = −30. The y-intercept is (0, −30).'
  because: Every point on the y-axis has x = 0. Each term that has an x becomes 0, so only the constant term −30 is left.
- do: Write the equation 2x² − 4x − 30 = 0.
  because: The graph meets the x-axis only where the output is 0.
- do: 'Pull the shared 2 out front: 2(x² − 2x − 15) = 0.'
  because: "2 divides all three coefficients: 2, −4 and −30. Multiply back to test it: 2 · x² = 2x², 2 · (−2x) = −4x, 2 · (−15) = −30."
- do: Find two numbers that multiply to −15 and add to −2. They are 3 and −5.
  because: The product is negative, so the two signs differ. The sum is negative, so the number farther from 0 carries the minus. The pairs that make 15 are 1 with 15 and 3 with 5. Only 3 and −5 add to −2.
- do: 'Write the factored form: 2(x + 3)(x − 5) = 0.'
  because: 'Multiplying out confirms it: (x + 3)(x − 5) = x² − 5x + 3x − 15 = x² − 2x − 15, the bracket from the step before.'
- do: Set each factor that contains x equal to 0. x + 3 = 0 gives x = −3. x − 5 = 0 gives x = 5. The factor 2 is never 0, so it gives nothing.
  because: A product is 0 only when one of its factors is 0. These two small equations find every input that makes the output 0.
- do: Plug each value back into the original formula. f(−3) = 2(9) − 4(−3) − 30 = 18 + 12 − 30 = 0. f(5) = 2(25) − 4(5) − 30 = 50 − 20 − 30 = 0.
  because: Plugging back shows that each value really gives an output of 0. It uses the original formula, so it would catch a factoring mistake.
- do: 'Write the x-intercepts as points: (−3, 0) and (5, 0).'
  because: An intercept is a point on the graph, and on the x-axis the second coordinate is 0.
a: |-
  y-intercept: (0, −30)
  x-intercepts: (−3, 0) and (5, 0)
check: 'Second way, from the factored form: putting 0 into 2(x + 3)(x − 5) gives 2 · 3 · (−5) = −30, the same y-intercept. In the table, the two 0s in the output row sit under the inputs −3 and 5, and the column for x = 0 holds −30. The leading term 2x² says both arms point up, and a graph that sits at −30 when x = 0 with both arms up must meet the x-axis once on each side of 0, which matches −3 and 5.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -4
    - -3
    - -2
    - 0
    - 2
    - 4
    - 5
    - 6
    "y":
    - 18
    - 0
    - -14
    - -30
    - -30
    - -14
    - 0
    - 18
    solve: 0
  caption: The output is 0 in exactly two columns, the ones for x = −3 and x = 5, and the column for x = 0 holds the y-intercept −30.
id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/example
```

## The trap

The most common mistake is reading the number inside a bracket with its sign unchanged. The factor (x + 3) does not give an intercept at 3. It gives −3, because −3 is the value that makes x + 3 equal 0. To avoid it, write the small equation x + 3 = 0 every time, solve it, and plug the answer back in. If the output is not 0, the sign is wrong.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Put a finger on the y-axis and slide it up or down until it touches the curve. There is one meeting point, and that is the y-intercept. Now slide a finger along the x-axis from left to right. Every place it touches the curve is an x-intercept. For f(x) = x² − 6x + 5 the finger on the y-axis stops at height 5, and the finger on the x-axis stops twice, at 1 and at 5. The formula agrees: f(0) = 5, and x² − 6x + 5 = (x − 1)(x − 5).'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 3
      k: -4
      xr:
      - -1
      - 7
      yr:
      - -5
      - 7
      points:
      - - 1
        - 0
        - (1, 0)
      - - 5
        - 0
        - (5, 0)
      - - 0
        - 5
        - (0, 5)
    caption: The graph of f(x) = x² − 6x + 5 has one point on the y-axis and two points on the x-axis.
- label: As a story
  text: 'A scoreboard shows two dials multiplied together. Tonight the board reads 0. You cannot see the dials, but you know one of them is set to 0, because any two settings that are not 0 multiply to something that is not 0. Tomorrow the board reads 12. Now you know almost nothing: the dials could be 3 and 4, or 2 and 6, or 1 and 12. That is why, to solve with factors, you first move everything to one side so the other side reads 0. Zero is the only reading that names a value some dial must hold.'
- label: With small numbers
  text: 'Take f(x) = (x − 1)(x − 4) and try the inputs 0 through 5. In the table, the output row reads 4, 0, −2, −2, 0, 4. The two 0s sit under the inputs 1 and 4. Those are exactly the inputs that make one bracket 0: at x = 1 the product is 0 · (−3), and at x = 4 it is 3 · 0. At every other input both brackets are nonzero, so the product is nonzero. The column for x = 0 holds 4, which is the y-intercept: (−1)(−4) = 4.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 4
      - 0
      - -2
      - -2
      - 0
      - 4
      solve: 0
    caption: The output is 0 only under x = 1 and x = 4, the two inputs that make a bracket of (x − 1)(x − 4) equal 0.
- label: As a rule of thumb
  text: 'For the y-intercept, cover every term that has an x. What is left, the constant term, is the height. For the x-intercepts, read each bracket and flip the sign: (x − 5) gives 5, and (x + 3) gives −3. The flip works only when the bracket is x plus or minus a number. When a number multiplies x, as in (2x − 3), do not guess. Solve 2x − 3 = 0 to get x = [[3|2]].'
```

## Ways to say and write it

```quarry-forms
words: 'Say: f has x-intercepts at negative 2 and 2, and its y-intercept is negative 4.'
sentence: The graph of f(x) = x² − 4 meets the x-axis where x is −2 and where x is 2, and it crosses the y-axis at a height of −4.
math:
- f(0) = −4
- f(x) = 0 when x = −2 or x = 2
- 'y-intercept: (0, −4)'
- 'x-intercepts: (−2, 0) and (2, 0)'
- x² − 4 = (x − 2)(x + 2)
analogy: On a trail map, the y-intercept is the height at the starting signpost, and the x-intercepts are the places where the trail touches sea level.
visual:
  kind: graph
  params:
    fn: square
    a: 1
    b: 1
    h: 0
    k: -4
    xr:
    - -4
    - 4
    yr:
    - -5
    - 6
    points:
    - - -2
      - 0
      - (−2, 0)
    - - 2
      - 0
      - (2, 0)
    - - 0
      - -4
      - (0, −4)
  caption: For f(x) = x² − 4, the two points on the x-axis have y = 0 and the one point on the y-axis has x = 0.
```

## Strategy

```quarry-strategy
title: Finding the intercepts of a polynomial
steps:
- 'y-intercept: put 0 in for every x and compute. Write the point (0, f(0)).'
- 'x-intercepts: write f(x) = 0, with 0 alone on one side.'
- 'Pull out anything every term shares: a number, a power of x, or both.'
- 'Factor what is left: a square minus a square, or three terms by the multiply and add search.'
- Set each factor that contains x equal to 0 and solve. Skip any factor that can never be 0.
- Write each answer as a point (c, 0), then plug each one back into the original formula.
flow:
- ask: Are you looking for the y-intercept?
  "yes": Put 0 in for every x. The point is (0, f(0)). No factoring is needed.
  "no": You want the x-intercepts. If the polynomial is 0 itself, every x is one. Otherwise write f(x) = 0 and go on.
- ask: Is the polynomial already written as brackets multiplied together?
  "yes": Set each factor that contains x, a lone x out front included, to 0 and solve each small equation.
  "no": Go on.
- ask: Does every term share a number or a power of x?
  "yes": Pull it out front. If the shared piece contains x, then x = 0 is one x-intercept. Then go on with what is left in the bracket.
  "no": Go on.
- ask: Does a bracket have two terms, a square minus a square?
  "yes": 'Split it: a² − b² = (a − b)(a + b).'
  "no": Go on.
- ask: Does a bracket have three terms in the shape x² + bx + c?
  "yes": Find two numbers that multiply to c and add to b, if there are any, and write (x + m)(x + n). If there are none, the bracket does not split this way.
  "no": Go on.
- ask: Is a leftover factor always positive, such as x² + 4, or a plain number other than 0, such as 3?
  "yes": It is never 0. It gives no x-intercept, so skip it.
  "no": Set it to 0 and solve.
```

## Going further

```quarry-parts
- title: 'The y-intercept: put in 0'
  plain: 'The y-intercept answers one question: what does the polynomial give when x is 0? Think of a vending machine. You press the button marked 0 and read what drops out. No solving is needed, only arithmetic.'
  facts:
  - 'Formula: the y-intercept is the point (0, f(0)).'
  - 'Written term by term: f(0) is the constant term, the term with no x, because every other term has an x and turns into 0.'
  - 'No constant term showing: the constant is 0, so the graph passes through (0, 0).'
  - 'Factored form: put 0 in every bracket and multiply. For 2(x + 3)(x − 5) that is 2 · 3 · (−5) = −30.'
  - 'How many: exactly one, because 0 is always an allowed input for a polynomial and each input has one output.'
  visual:
    kind: machine
    params:
      input: "0"
      rule: "4x³ − 7x² + x − 9"
      output: −9
    caption: The input 0 wipes out every term that has an x, so only the constant term −9 comes out.
  example:
    title: A y-intercept from a formula written term by term
    q: Find the y-intercept of g(x) = 4x³ − 7x² + x − 9.
    steps:
    - do: 'Say what is asked: the input is 0, find the output.'
      because: The y-intercept is the point of the graph on the y-axis, and there x = 0.
    - do: 'Replace every x with 0: g(0) = 4(0)³ − 7(0)² + 0 − 9.'
      because: Putting in 0 means every x in the formula becomes 0.
    - do: 'Compute each term: 4 · 0 = 0, 7 · 0 = 0, and 0 stays 0. So g(0) = 0 − 0 + 0 − 9 = −9.'
      because: Every power 0^{n} with n of 1 or more is 0, and any number times 0 is 0.
    - do: 'Write the point: (0, −9).'
      because: The first coordinate is the input 0 and the second is the output −9.
    a: The y-intercept is (0, −9).
    check: 'Second way: look for the term with no x. It is −9, the constant term, and it matches the computed value.'
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/parts/the-y-intercept-put-in-0/example
  counter:
  - wrong: The y-intercept of g(x) = 4x³ − 7x² + x − 9 is 4, the first number in the formula.
    why: "4 is the leading coefficient. It multiplies x³, and when x = 0 that whole term is 0."
    right: 'The y-intercept comes from the constant term: (0, −9).'
- title: 'Already factored: read each bracket'
  plain: When the polynomial already comes as brackets multiplied together, most of the work is done. Think of a string of lights wired so that one dead bulb turns the whole string dark. Each bracket is a bulb. Find the x that makes one bracket 0, and the whole product is 0.
  facts:
  - 'Rule: if A · B · C = 0, then A = 0 or B = 0 or C = 0.'
  - A bracket (x − c) gives the x-intercept c. A bracket (x + c) gives −c.
  - 'A bracket with a number on x, such as (2x − 3), needs its small equation solved: 2x − 3 = 0, so 2x = 3, so x = [[3|2]].'
  - A number out front other than 0, such as the 2 in 2(x + 3)(x − 5), gives no intercept.
  visual:
    kind: note
    params:
      lines:
      - h(x) = (x − 4)(x + 1)(2x − 3)
      - x − 4 = 0 gives x = 4
      - x + 1 = 0 gives x = −1
      - "2x − 3 = 0 gives x = [[3|2]]"
    caption: Each bracket becomes its own small equation, and each small equation gives one x-intercept.
  example:
    title: Three brackets, three x-intercepts
    q: Find the x-intercepts of h(x) = (x − 4)(x + 1)(2x − 3).
    steps:
    - do: 'Say what is asked: the output is 0, find every input that gives it. Write (x − 4)(x + 1)(2x − 3) = 0.'
      because: The graph meets the x-axis only where the output is 0.
    - do: 'Set the first bracket to 0: x − 4 = 0. Add 4 to both sides: x = 4.'
      because: If this bracket is 0, the whole product is 0. This finds the one input that makes this bracket 0.
    - do: 'Set the second bracket to 0: x + 1 = 0. Subtract 1 from both sides: x = −1.'
      because: The same reasoning applies to each bracket in turn.
    - do: 'Set the third bracket to 0: 2x − 3 = 0. Add 3 to both sides: 2x = 3. Divide both sides by 2: x = [[3|2]].'
      because: A number sits on x here, so the sign flip shortcut is not enough. The equation has to be solved.
    - do: Plug each back in. h(4) = (0)(5)(5) = 0. h(−1) = (−5)(0)(−5) = 0. At x = [[3|2]] the last bracket is 2 · [[3|2]] − 3 = 0, so the product is 0.
      because: Each value makes one bracket 0, and 0 times anything is 0.
    a: 'x-intercepts: (4, 0), (−1, 0) and ([[3|2]], 0)'
    check: 'Second way: multiply the brackets out. (x − 4)(x + 1) = x² − 3x − 4, and times (2x − 3) that is 2x³ − 9x² + x + 12. In this form h(4) = 128 − 144 + 4 + 12 = 0 and h(−1) = −2 − 9 − 1 + 12 = 0. The degree is 3 and three x-intercepts were found, which is the most a degree 3 polynomial can have.'
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/parts/already-factored-read-each-bracket/example
- title: Pull out what every term shares
  plain: 'Sometimes every term carries the same passenger: a number that divides every coefficient, or an x that appears in every term. Pulling it out front is like noticing that every item on a receipt was bought in packs of 3, and writing 3 × (the list) instead. It is the first thing to try, every time.'
  facts:
  - 'Pattern: ab + ac = a(b + c). The shared piece a goes out front, and each term is divided by a.'
  - 'Shared number: when the coefficients are integers, not all 0, use their greatest common factor, the largest positive integer that divides every one of them.'
  - 'Shared x: use the lowest power of x that appears in every term.'
  - When the shared piece contains x, then x = 0 is one of the x-intercepts.
  - 'Test: multiply the front piece back through the bracket. You must get the original polynomial.'
  visual:
    kind: area
    params:
      rows:
      - "3x"
      cols:
      - x
      - −4
      cells:
      - - "3x²"
        - −12x
    caption: 'An area model where a part can count as negative: the shared side 3x runs along both parts, 3x · x = 3x² and 3x · (−4) = −12x, so 3x² − 12x = 3x(x − 4).'
  example:
    title: A shared factor with x in it
    q: Find the x-intercepts of p(x) = 3x² − 12x.
    steps:
    - do: 'Say what is asked: the output is 0, find every input that gives it. Write 3x² − 12x = 0.'
      because: x-intercepts are the points where the output is 0.
    - do: Find what both terms share. 3 divides 3 and 12, and each term has at least one x. The shared piece is 3x.
      because: "3x² = 3x · x and 12x = 3x · 4."
    - do: 'Pull it out: 3x(x − 4) = 0.'
      because: 'Multiply back to test: 3x · x = 3x² and 3x · (−4) = −12x.'
    - do: Set each factor to 0. 3x = 0 gives x = 0, after dividing both sides by 3. x − 4 = 0 gives x = 4.
      because: The front piece 3x contains x, so it is a factor that can be 0. Together the two equations find every input with output 0.
    - do: 'Plug back into the original: p(0) = 3(0)² − 12(0) = 0, and p(4) = 3(16) − 12(4) = 48 − 48 = 0.'
      because: Both outputs are 0, so both points are on the x-axis.
    a: 'x-intercepts: (0, 0) and (4, 0)'
    check: 'Second way: test a point between the intercepts in both forms. At x = 1 the original gives 3 − 12 = −9, and the factored form gives 3 · 1 · (1 − 4) = −9. The two forms agree, as they must; multiplying 3x back through (x − 4) gives 3x² − 12x, which proves the factoring.'
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/parts/pull-out-what-every-term-shares/example
  counter:
  - wrong: "3x² − 12x = 0, so divide both sides by x to get 3x − 12 = 0, and the only answer is x = 4."
    why: Dividing by x is allowed only when x is not 0, and here x = 0 is one of the answers. The division throws it away.
    right: 'Factor instead: 3x(x − 4) = 0, so x = 0 or x = 4.'
- title: 'Three terms: x² + bx + c'
  plain: 'When a three-term polynomial x² + bx + c factors, it comes from two brackets, (x + m)(x + n). Multiplying them out gives x² + (m + n)x + mn. So the last number c is the two mystery numbers multiplied, and the middle number b is the same two numbers added. Factoring is that puzzle run backwards: find two numbers that multiply to c and add to b. Some, such as x² + 1, have no such pair of real numbers.'
  facts:
  - 'Pattern: x² + bx + c = (x + m)(x + n), where m · n = c and m + n = b.'
  - 'c positive: m and n have the same sign, and it is the sign of b.'
  - 'c negative: m and n have different signs, and the one farther from 0 takes the sign of b; when b = 0 they are opposites, such as 4 and −4.'
  - 'Method, for integers b and c: list the pairs of integers that multiply to c, then pick the pair with the right sum. When no pair has that sum, as for x² − 2, there is no factoring with integers, and another method is needed.'
  - If a number other than 1 sits on x², first try to pull it out as a shared factor.
  visual:
    kind: explorer
    name: factoring-drill
    params:
      level: 1
      p: 2
      q: 5
    caption: The area picture shows (x + 2)(x + 5) as four parts, x², 5x, 2x and 10, which add up to x² + 7x + 10.
  example:
    title: Multiply to 10, add to 7
    q: Find the x-intercepts of q(x) = x² + 7x + 10.
    steps:
    - do: 'Say what is asked: the output is 0, find every input that gives it. Write x² + 7x + 10 = 0.'
      because: x-intercepts are where the output is 0.
    - do: Look for two numbers that multiply to 10 and add to 7. The pairs that multiply to 10 are 1 with 10, which add to 11, and 2 with 5, which add to 7. Use 2 and 5.
      because: The last number 10 is positive and the middle number 7 is positive, so both numbers are positive.
    - do: 'Write the brackets: (x + 2)(x + 5) = 0.'
      because: 'Multiply back to test: x² + 5x + 2x + 10 = x² + 7x + 10.'
    - do: Set each bracket to 0. x + 2 = 0 gives x = −2. x + 5 = 0 gives x = −5.
      because: A product is 0 only when one of its factors is 0. These find every input with output 0.
    - do: 'Plug back into the original: q(−2) = 4 − 14 + 10 = 0, and q(−5) = 25 − 35 + 10 = 0.'
      because: (−2)² = 4 and (−5)² = 25, since a negative number squared is positive.
    a: 'x-intercepts: (−2, 0) and (−5, 0)'
    check: 'Second way: the y-intercept must agree in both forms. From the original, q(0) = 10. From the brackets, (0 + 2)(0 + 5) = 10. They match, and the degree 2 polynomial has two x-intercepts, the most it can have.'
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/parts/three-terms-x2-bx-c/example
- title: 'Two terms: a square minus a square'
  plain: 'A square minus a square, such as x² − 49, has only two terms and no middle term. It still comes from two brackets: the same two things, once with a minus and once with a plus. When you multiply the brackets out, the two middle terms cancel each other, like one step forward and one step back.'
  facts:
  - 'Pattern: a² − b² = (a − b)(a + b).'
  - 'Why: (a − b)(a + b) = a² + ab − ab − b², and the middle terms ab and −ab cancel.'
  - 'Squares to recognize: 1, 4, 9, 16, 25, 36, 49, 64, 81, 100.'
  - 'A square plus a positive number, such as x² + 49, does not split this way, and for real x it is never 0: x² + 49 is at least 49.'
  visual:
    kind: area
    params:
      rows:
      - x
      - −7
      cols:
      - x
      - "+7"
      cells:
      - - x²
        - "7x"
      - - −7x
        - −49
    caption: The two middle parts 7x and −7x cancel, leaving x² − 49.
  example:
    title: A square minus a square
    q: Find the x-intercepts of r(x) = x² − 49.
    steps:
    - do: 'Say what is asked: the output is 0, find every input that gives it. Write x² − 49 = 0.'
      because: x-intercepts are where the output is 0.
    - do: 'Recognize the shape: x² is a square and 49 = 7² is a square, with a minus between them.'
      because: That is the pattern a² − b² with a = x and b = 7.
    - do: 'Factor: (x − 7)(x + 7) = 0.'
      because: 'Multiply back to test: x² + 7x − 7x − 49 = x² − 49.'
    - do: Set each bracket to 0. x − 7 = 0 gives x = 7. x + 7 = 0 gives x = −7.
      because: A product is 0 only when one of its factors is 0.
    - do: 'Plug back: r(7) = 49 − 49 = 0 and r(−7) = 49 − 49 = 0.'
      because: (−7)² = 49, since a negative number squared is positive.
    a: 'x-intercepts: (7, 0) and (−7, 0)'
    check: 'Second way: test a different input in both forms. At x = 8 the original gives 64 − 49 = 15, and the brackets give (8 − 7)(8 + 7) = 1 · 15 = 15. The forms agree.'
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/parts/two-terms-a-square-minus-a-square/example
  counter:
  - wrong: x² + 49 = (x + 7)(x − 7), so its x-intercepts are 7 and −7.
    why: (x + 7)(x − 7) multiplies out to x² − 49, not x² + 49. And x² is never negative, so x² + 49 is always at least 49.
    right: f(x) = x² + 49 has no x-intercepts. Its only intercept is the y-intercept (0, 49).
- title: Fourth powers and real intercepts
  plain: A fourth power can hide two layers of squares. Picture opening a box and finding a smaller box inside. First split a difference of squares in x². Then split the factor that is a difference of squares in x. Stop to check whether the other factor can be zero for a real input.
  facts:
  - 'Why: (A − B)(A + B) = A² − B² because the middle products cancel.'
  - 'Rule: x⁴ − b⁴ = (x − b)(x + b)(x² + b²). For b ≠ 0, the last factor is positive for every real x.'
  - 'Method: find f(0), set f(x) = 0, remove a nonzero common coefficient, factor twice, and substitute the real zeros back.'
  - Degree limits the number of real intercepts; it does not promise that many.
  visual:
    kind: note
    params:
      lines:
      - x⁴ − 625 = (x² − 25)(x² + 25)
      - x² − 25 = (x − 5)(x + 5)
      - x² + 25 > 0 for real x
    caption: The always-positive factor creates no real intercept.
  example:
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/extension/quartic-example
    title: Factor twice to find real intercepts
    q: Find the y-intercept and every real x-intercept of f(x) = x⁴ − 625.
    asks: Find the y-intercept and every real x-intercept of f(x) = x⁴ − 625.
    plan: Treat x⁴ as the square of x². Factor twice, then ask whether each factor can be zero for real x.
    hints:
    - Treat x⁴ as the square of x². Factor twice, then ask whether each factor can be zero for real x.
    steps:
    - do: f(0) = −625. The y-intercept is (0, −625).
      because: Every positive power of 0 is 0.
    - do: 'Set f(x) = 0: x⁴ − 625 = 0.'
      because: An x-intercept is an input where the output is 0. Here the leading coefficient is 1, so there is no number to divide out.
    - do: x⁴ − 625 = (x² − 25)(x² + 25).
      because: 'This is a difference of squares: (x²)² − (25)².'
    - do: x² − 25 = (x − 5)(x + 5).
      because: Factor the difference of squares again, using 25 = 5².
    - do: The real zeros are −5 and 5; x² + 25 gives none.
      because: For real x, x² + 25 ≥ 25 > 0, so it cannot equal 0.
    - do: 'x-intercepts: (−5, 0) and (5, 0).'
      because: Every x-intercept has output 0. Complex zeros are not points on this real graph.
    a: |-
      y-intercept: (0, −625)
      x-intercepts: (−5, 0) and (5, 0)
    check: 'The complete factorization is (x − 5)(x + 5)(x² + 25). Multiply back: (x − 5)(x + 5) = x² − 25, and (x² − 25)(x² + 25) = x⁴ − 625. At x = 5 or x = −5, x⁴ = 625, so f(x) = 625 − 625 = 0. These are the only real zeros because x² + 25 is always positive.'
    visual:
      kind: note
      params:
        lines:
        - x⁴ − 625 = (x² − 25)(x² + 25)
        - x² − 25 = (x − 5)(x + 5)
        - x² + 25 > 0 for real x
      caption: The always-positive factor creates no real intercept.
  counter:
  - wrong: A degree-4 polynomial must have four real x-intercepts.
    why: Some of its zeros may be nonreal. An always-positive factor has no real zero.
    right: List only real points on the x-axis.
  tips:
  - For an exam, practice this method with the answer folded. Check each step against the reason beside it.
- title: Build a formula from its intercepts
  plain: Reading intercepts from factors can be run backward. Think of each factor as a switch that turns the output to zero at one input. Build one switch for each given intercept. The sign in front points the far ends. The y-intercept checks the height of the whole graph.
  facts:
  - 'Why: x − r equals 0 when x = r. A product containing that factor also equals 0 there.'
  - When n distinct zeros are given for degree n, use f(x) = a(x − r₁)···(x − rₙ). These factors use the whole degree.
  - 'Method: write the factors, choose a from the right end if a is restricted to 1 or −1, then substitute 0 to check the given y-intercept.'
  - If the multiplier is unrestricted, solve for it using the given point. If fewer zeros than the degree are supplied, extra information may be needed.
  visual:
    kind: graph
    params:
      fn: square
      h: 1
      k: -36
      xr:
      - -7
      - 9
      yr:
      - -40
      - 32
      points:
      - - -5
        - 0
        - (−5, 0)
      - - 7
        - 0
        - (7, 0)
      - - 0
        - -35
        - (0, −35)
    caption: The curve meets the three given intercepts and rises at both ends.
  example:
    id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/extension/construct-example
    title: Build the formula from graph clues
    q: A degree-2 polynomial has x-intercepts (−5, 0) and (7, 0), y-intercept (0, −35), and both ends rising. Its leading coefficient is 1 or −1. Find its formula.
    asks: A degree-2 polynomial has x-intercepts (−5, 0) and (7, 0), y-intercept (0, −35), and both ends rising. Its leading coefficient is 1 or −1. Find its formula.
    plan: Translate each zero into a factor. Pick the leading sign from the right end, then check the y-intercept.
    hints:
    - Translate each zero into a factor. Pick the leading sign from the right end, then check the y-intercept.
    steps:
    - do: Start with f(x) = a(x + 5)(x − 7).
      because: Each intercept r requires the factor x − r. Two distinct zeros use the two factors allowed by degree 2.
    - do: Choose a = 1.
      because: The right end rises, so the leading coefficient is positive. The allowed choices are 1 and −1.
    - do: 'Check the height: f(0) = (5)(−7) = −35.'
      because: The given y-intercept must agree; it is a separate requirement.
    - do: 'Expand: f(x) = x² − 2x − 35.'
      because: The middle products are −7x and 5x, which combine to −2x.
    a: f(x) = (x + 5)(x − 7) = x² − 2x − 35.
    check: 'Substitution: f(−5) = 25 + 10 − 35 = 0; f(7) = 49 − 14 − 35 = 0. The leading term x² gives both ends up.'
    visual:
      kind: graph
      params:
        fn: square
        h: 1
        k: -36
        xr:
        - -7
        - 9
        yr:
        - -40
        - 32
        points:
        - - -5
          - 0
          - (−5, 0)
        - - 7
          - 0
          - (7, 0)
        - - 0
          - -35
          - (0, −35)
      caption: The curve meets the three given intercepts and rises at both ends.
  counter:
  - wrong: The zero −5 gives the factor x − 5.
    why: At x = −5, x − 5 equals −10, not 0.
    right: Use x − (−5) = x + 5.
  tips:
  - For an exam, practice this method with the answer folded. Check each step against the reason beside it.
```

## Common mistakes

```quarry-counter
- wrong: (x − 2)(x + 3) = 6, so x − 2 = 6 or x + 3 = 6, which gives x = 8 or x = 3.
  why: 'Only a product of 0 forces one factor to be 0. A product of 6 fixes neither factor; it only rules out 0 for each. Test x = 8: (6)(11) = 66, not 6.'
  right: 'Get 0 on one side first. Multiply out: x² + x − 6 = 6, so x² + x − 12 = 0, so (x + 4)(x − 3) = 0, so x = −4 or x = 3. Test: (−6)(−1) = 6 and (1)(6) = 6.'
- wrong: x² − 5x = 0, so divide both sides by x to get x − 5 = 0. The only x-intercept is 5.
  why: 'Dividing by x assumes x is not 0, but x = 0 is one of the answers: 0² − 5(0) = 0. The division throws that intercept away.'
  right: 'Factor instead of dividing: x(x − 5) = 0, so x = 0 or x = 5.'
- wrong: f(x) = (x + 3)(x − 5) has x-intercepts at 3 and −5.
  why: 'Test it: f(3) = (6)(−2) = −12, not 0. The intercept is the value that makes the bracket 0, which has the opposite sign from the number you see.'
  right: x + 3 = 0 gives x = −3, and x − 5 = 0 gives x = 5. The x-intercepts are (−3, 0) and (5, 0).
- wrong: Every polynomial has x-intercepts, so f(x) = x² + 9 must cross the x-axis somewhere.
  why: x² is never negative, so x² + 9 is always 9 or more. The output is never 0. Here the rule 'set f(x) = 0 and solve' has no solution to find.
  right: f(x) = x² + 9 has no x-intercepts. It still has its one y-intercept, (0, 9).
- wrong: The y-intercept of f(x) = x² − 2x − 3 is (−3, 0).
  why: The point (−3, 0) has y = 0, so it is on the x-axis, not the y-axis. The coordinates are in the wrong order.
  right: The input is 0 and the output is −3, so the y-intercept is (0, −3).
```

## Tips

- Memory cue: to find one letter's intercept, set the other letter to zero. For the y-intercept, x is 0. For the x-intercepts, y is 0.
- Check a factoring by multiplying it back out. Check an x-intercept by plugging it into the original formula, not the factored one, because a wrong factoring would agree with itself.
- Sign cue for x² + bx + c: when c is positive, the two numbers share the sign of b. When c is negative, the signs differ and the number farther from 0 takes the sign of b (when b = 0 the two numbers are opposites, such as 4 and −4).
- Count check: a polynomial of degree n has at most n x-intercepts. Each x-intercept c matches a factor (x − c), and more than n such factors multiplied together would produce a power higher than x^{n}. Three x-intercepts for a degree 2 polynomial means there is an error.
- End behavior check: if the leading term says both arms point up and the y-intercept is below the x-axis, the graph must meet the x-axis at least once on each side of 0.
- Two views of the y-intercept: it is the constant term when the polynomial is written term by term, and it is what you get by putting 0 in every bracket of the factored form. The two must agree.

## Reminders

```quarry-remind
- skill: Reading an intercept from a formula
  text: 'Set x = 0 for the y-intercept and set the output to 0 for the x-intercepts. For y = 2x − 6: x = 0 gives y = −6, and y = 0 gives x = 3.'
- skill: Solving a small equation
  text: Undo what is done to x, the same on both sides. x + 3 = 0 becomes x = −3. For 2x − 3 = 0, add 3 to get 2x = 3, then divide by 2 to get x = [[3|2]].
- skill: Multiplying two brackets
  text: 'Each term in the first bracket multiplies each term in the second: (x + 2)(x + 5) = x² + 5x + 2x + 10 = x² + 7x + 10.'
- skill: Signs when multiplying
  text: 'Two negatives multiply to a positive, and a negative times a positive is negative: (−4)(−5) = 20 and 3 · (−5) = −15.'
- skill: Powers of negative numbers
  text: 'An even power of a negative is positive and an odd power is negative: (−3)² = 9 and (−2)³ = −8.'
- skill: Zero times anything
  text: 'Any number times 0 is 0, and every power 0^{n} with n of 1 or more is 0: 0 · 57 = 0 and 0³ = 0.'
- skill: Degree
  text: The degree of a polynomial is its highest power of x. For x³ + 2x² − 8x the degree is 3.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: already factored'
  q: Find the y-intercept and the x-intercepts of f(x) = (x − 2)(x + 6).
  steps:
  - do: 'Say what is asked: first the output when the input is 0, then every input whose output is 0.'
    because: These are the two intercept questions, and each sets a different thing to 0.
  - do: 'Put 0 in each bracket: f(0) = (0 − 2)(0 + 6) = (−2)(6) = −12. The y-intercept is (0, −12).'
    because: On the y-axis x is 0. A negative times a positive is negative.
  - do: Set each bracket to 0. x − 2 = 0 gives x = 2. x + 6 = 0 gives x = −6.
    because: The polynomial is already a product, and a product is 0 only when one of its factors is 0. This finds every input with output 0.
  - do: 'Plug back: f(2) = (0)(8) = 0 and f(−6) = (−8)(0) = 0.'
    because: Each value makes one bracket 0, and 0 times anything is 0.
  a: |-
    y-intercept: (0, −12)
    x-intercepts: (2, 0) and (−6, 0)
  check: 'Second way: multiply the brackets out. (x − 2)(x + 6) = x² + 6x − 2x − 12 = x² + 4x − 12. The constant term is −12, matching the y-intercept. In this form f(2) = 4 + 8 − 12 = 0 and f(−6) = 36 − 24 − 12 = 0.'
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-1-already-factored
- title: 'Rung 2: a shared x'
  q: Find the y-intercept and the x-intercepts of f(x) = x² − 5x.
  steps:
  - do: 'Put 0 in for x: f(0) = 0² − 5(0) = 0. The y-intercept is (0, 0).'
    because: There is no constant term showing, so the constant is 0 and the graph passes through the origin.
  - do: 'Write x² − 5x = 0 and pull out the shared x: x(x − 5) = 0.'
    because: 'Each term has at least one x. Multiply back to test: x · x = x² and x · (−5) = −5x.'
  - do: Set each factor to 0. The lone x gives x = 0. The bracket x − 5 = 0 gives x = 5.
    because: The x out front is a factor too, and it can be 0. Leaving it out would lose an intercept.
  - do: 'Plug back: f(0) = 0 and f(5) = 25 − 25 = 0.'
    because: Both outputs are 0, so both points are on the x-axis.
  a: |-
    y-intercept: (0, 0)
    x-intercepts: (0, 0) and (5, 0)
  check: 'The origin (0, 0) sits on both axes, so it is the y-intercept and one of the x-intercepts at the same time. Second way: test x = 1 in both forms. The original gives 1 − 5 = −4, and the factored form gives 1 · (1 − 5) = −4.'
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-2-a-shared-x
- title: 'Rung 3: three terms, both numbers negative'
  q: Find the y-intercept and the x-intercepts of f(x) = x² − 9x + 20.
  steps:
  - do: 'Put 0 in for x: f(0) = 0 − 0 + 20 = 20. The y-intercept is (0, 20).'
    because: The terms with x become 0, leaving the constant term.
  - do: Write x² − 9x + 20 = 0. Look for two numbers that multiply to 20 and add to −9.
    because: A three-term x² + bx + c factors as (x + m)(x + n) with m · n = c and m + n = b.
  - do: 'The product 20 is positive and the sum −9 is negative, so both numbers are negative. Try the pairs: −1 with −20 adds to −21, −2 with −10 adds to −12, −4 with −5 adds to −9. Use −4 and −5.'
    because: Two negatives multiply to a positive and add to a negative, which is what this polynomial needs.
  - do: Write (x − 4)(x − 5) = 0.
    because: 'Multiply back to test: x² − 5x − 4x + 20 = x² − 9x + 20.'
  - do: 'Set each bracket to 0: x − 4 = 0 gives x = 4, and x − 5 = 0 gives x = 5.'
    because: A product is 0 only when one of its factors is 0. This finds every input with output 0.
  - do: 'Plug back into the original: f(4) = 16 − 36 + 20 = 0 and f(5) = 25 − 45 + 20 = 0.'
    because: Both outputs are 0.
  a: |-
    y-intercept: (0, 20)
    x-intercepts: (4, 0) and (5, 0)
  check: 'Second way: put 0 into the factored form. (0 − 4)(0 − 5) = (−4)(−5) = 20, the same y-intercept the original gave.'
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-3-three-terms-both-numbers-negative
- title: 'Rung 4: a shared number, then a square minus a square'
  q: Find the y-intercept and the x-intercepts of f(x) = 3x² − 75.
  steps:
  - do: 'Put 0 in for x: f(0) = 3(0)² − 75 = −75. The y-intercept is (0, −75).'
    because: The term with x becomes 0, leaving the constant term.
  - do: 'Write 3x² − 75 = 0 and pull out the shared 3: 3(x² − 25) = 0.'
    because: "3 divides both coefficients, and 75 ÷ 3 = 25. Always look for a shared factor first."
  - do: 'Recognize x² − 25 as x² − 5², a square minus a square. Factor: 3(x − 5)(x + 5) = 0.'
    because: a² − b² = (a − b)(a + b) with a = x and b = 5. The middle terms 5x and −5x cancel.
  - do: 'Set each bracket to 0: x − 5 = 0 gives x = 5, and x + 5 = 0 gives x = −5. The 3 out front is never 0.'
    because: Only a factor that contains x can be made 0 by choosing x.
  - do: 'Plug back into the original: f(5) = 3(25) − 75 = 0 and f(−5) = 3(25) − 75 = 0.'
    because: (−5)² = 25, the same as 5².
  a: |-
    y-intercept: (0, −75)
    x-intercepts: (5, 0) and (−5, 0)
  check: 'Second way: put 0 into the factored form. 3(0 − 5)(0 + 5) = 3 · (−5) · 5 = −75, matching the y-intercept from the original.'
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-4-a-shared-number-then-a-square-minus-a-square
- title: 'Rung 5: degree 3, a shared x and then three terms'
  q: Find the y-intercept and the x-intercepts of f(x) = x³ + 2x² − 8x.
  steps:
  - do: 'Put 0 in for x: f(0) = 0 + 0 − 0 = 0. The y-intercept is (0, 0).'
    because: Every term has an x, so every term becomes 0.
  - do: 'Write x³ + 2x² − 8x = 0 and pull out the shared x: x(x² + 2x − 8) = 0.'
    because: 'The lowest power of x in every term is x. Multiply back to test: x · x² = x³, x · 2x = 2x², x · (−8) = −8x.'
  - do: Factor the bracket. Two numbers that multiply to −8 and add to 2 are 4 and −2. So x(x + 4)(x − 2) = 0.
    because: 'The product is negative, so the signs differ. The sum is positive, so the bigger number is the positive one. Test: (x + 4)(x − 2) = x² − 2x + 4x − 8 = x² + 2x − 8.'
  - do: 'Set each factor to 0: x = 0, then x + 4 = 0 gives x = −4, then x − 2 = 0 gives x = 2.'
    because: There are three factors that contain x, and any one of them being 0 makes the product 0.
  - do: 'Plug back into the original: f(−4) = −64 + 32 + 32 = 0, f(2) = 8 + 8 − 16 = 0, and f(0) = 0.'
    because: (−4)³ = −64 because an odd power of a negative is negative, and (−4)² = 16 because an even power is positive.
  a: |-
    y-intercept: (0, 0)
    x-intercepts: (−4, 0), (0, 0) and (2, 0)
  check: 'Second way: test x = 1 in both forms. The original gives 1 + 2 − 8 = −5, and the factored form gives 1 · (1 + 4) · (1 − 2) = 1 · 5 · (−1) = −5. The degree is 3 and three x-intercepts were found, the most possible.'
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-5-degree-3-a-shared-x-and-then-three-terms
- title: 'Rung 6: a factor that is never 0'
  q: Find the y-intercept and the x-intercepts of f(x) = x^{4} − 16.
  steps:
  - do: 'Put 0 in for x: f(0) = 0 − 16 = −16. The y-intercept is (0, −16).'
    because: The term with x becomes 0, leaving the constant term.
  - do: 'Write x^{4} − 16 = 0. See it as a square minus a square: x^{4} = (x²)² and 16 = 4². Factor: (x² − 4)(x² + 4) = 0.'
    because: a² − b² = (a − b)(a + b) with a = x² and b = 4.
  - do: 'The first bracket is again a square minus a square: x² − 4 = (x − 2)(x + 2). So (x − 2)(x + 2)(x² + 4) = 0.'
    because: x² − 2² splits the same way. Keep factoring until no bracket can be split further.
  - do: 'Set the first two brackets to 0: x − 2 = 0 gives x = 2, and x + 2 = 0 gives x = −2.'
    because: These find the inputs that make those brackets 0.
  - do: Look at x² + 4. It gives no x-intercept.
    because: x² is never negative, so x² + 4 is always 4 or more. It can never be 0.
  - do: 'Plug back into the original: f(2) = 16 − 16 = 0 and f(−2) = (−2)^{4} − 16 = 16 − 16 = 0.'
    because: An even power of a negative number is positive, so (−2)^{4} = 16.
  a: |-
    y-intercept: (0, −16)
    x-intercepts: (2, 0) and (−2, 0)
  check: 'Second way: put 0 into the factored form. (0 − 2)(0 + 2)(0 + 4) = (−2)(2)(4) = −16, matching the y-intercept. Also test x = 1 in both forms: 1 − 16 = −15, and (−1)(3)(5) = −15. The degree is 4 but there are only 2 x-intercepts. That is allowed: the degree is the most there can be, not a promise.'
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-6-a-factor-that-is-never-0
- title: 'Rung 7: a negative out front and x² treated as one block'
  q: Find the y-intercept and the x-intercepts of f(x) = −2x^{4} + 20x² − 18.
  steps:
  - do: 'Put 0 in for x: f(0) = −2(0) + 20(0) − 18 = −18. The y-intercept is (0, −18).'
    because: The terms with x become 0, leaving the constant term.
  - do: 'Write −2x^{4} + 20x² − 18 = 0 and pull out −2: −2(x^{4} − 10x² + 9) = 0.'
    because: '−2 divides −2, 20 and −18. Taking the negative out makes the first term inside positive. Each sign inside flips: 20 ÷ (−2) = −10 and −18 ÷ (−2) = 9.'
  - do: Treat x² as one block. Since x^{4} = (x²)², the bracket reads block² − 10 · block + 9. Two numbers that multiply to 9 and add to −10 are −1 and −9. So −2(x² − 1)(x² − 9) = 0.
    because: 'The three-term method works on any block, not only on a plain x. Test: (x² − 1)(x² − 9) = x^{4} − 9x² − x² + 9 = x^{4} − 10x² + 9.'
  - do: Each bracket is a square minus a square. x² − 1 = (x − 1)(x + 1) and x² − 9 = (x − 3)(x + 3). So −2(x − 1)(x + 1)(x − 3)(x + 3) = 0.
    because: "1 = 1² and 9 = 3², so the pattern a² − b² = (a − b)(a + b) applies twice."
  - do: 'Set each bracket to 0: x = 1, x = −1, x = 3, x = −3. The −2 out front is never 0.'
    because: Four brackets contain x, and each gives one small equation. Together they find every input with output 0.
  - do: 'Plug back into the original: f(1) = −2 + 20 − 18 = 0, and f(3) = −2(81) + 20(9) − 18 = −162 + 180 − 18 = 0. The inputs −1 and −3 give the same outputs.'
    because: Every power of x in this polynomial is even, so a negative input gives the same result as its positive partner.
  a: |-
    y-intercept: (0, −18)
    x-intercepts: (−3, 0), (−1, 0), (1, 0) and (3, 0)
  check: 'Second way: put 0 into the factored form. −2(−1)(1)(−3)(3) = −2 · 9 = −18, matching the y-intercept. Then test x = 2 in both forms: the original gives −32 + 80 − 18 = 30, and the factored form gives −2(1)(3)(−1)(5) = −2 · (−15) = 30. The degree is 4 and four x-intercepts were found, the most possible.'
  visual:
    kind: note
    params:
      lines:
      - −2x^{4} + 20x² − 18
      - = −2(x^{4} − 10x² + 9)
      - = −2(x² − 1)(x² − 9)
      - = −2(x − 1)(x + 1)(x − 3)(x + 3)
    caption: Each line pulls the polynomial apart one stage further until every bracket holds a single x.
  id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/ladder/rung-7-a-negative-out-front-and-x2-treated-as-one-block
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/extension/quartic-practice-positive
  title: 'Rung 8: a fourth power with a positive factor'
  q: Find the y-intercept and every real x-intercept of f(x) = 3x⁴ − 3888.
  asks: Find the y-intercept and every real x-intercept of f(x) = 3x⁴ − 3888.
  plan: Treat x⁴ as the square of x². Factor twice, then ask whether each factor can be zero for real x.
  hints:
  - Treat x⁴ as the square of x². Factor twice, then ask whether each factor can be zero for real x.
  steps:
  - do: f(0) = −3888. The y-intercept is (0, −3888).
    because: Every positive power of 0 is 0.
  - do: Set f(x) = 0. Divide by 3 to get x⁴ − 1296 = 0.
    because: A nonzero constant factor cannot create or remove a zero.
  - do: x⁴ − 1296 = (x² − 36)(x² + 36).
    because: 'This is a difference of squares: (x²)² − (36)².'
  - do: x² − 36 = (x − 6)(x + 6).
    because: Factor the difference of squares again, using 36 = 6².
  - do: The real zeros are −6 and 6; x² + 36 gives none.
    because: For real x, x² + 36 ≥ 36 > 0, so it cannot equal 0.
  - do: 'x-intercepts: (−6, 0) and (6, 0).'
    because: Every x-intercept has output 0. Complex zeros are not points on this real graph.
  a: |-
    y-intercept: (0, −3888)
    x-intercepts: (−6, 0) and (6, 0)
  check: 'The complete factorization is 3(x − 6)(x + 6)(x² + 36). Multiply back: (x − 6)(x + 6) = x² − 36, and 3(x² − 36)(x² + 36) = 3(x⁴ − 1296) = 3x⁴ − 3888. At x = 6 or x = −6, x⁴ = 1296, so f(x) = 3 · 1296 − 3888 = 0. These are the only real zeros because x² + 36 is always positive.'
  visual:
    kind: note
    params:
      lines:
      - x⁴ − 1296 = (x² − 36)(x² + 36)
      - x² − 36 = (x − 6)(x + 6)
      - x² + 36 > 0 for real x
    caption: The always-positive factor creates no real intercept.
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/extension/quartic-practice-negative
  title: 'Rung 9: a fourth power with a negative factor'
  q: Find the y-intercept and every real x-intercept of f(x) = −2x⁴ + 512.
  asks: Find the y-intercept and every real x-intercept of f(x) = −2x⁴ + 512.
  plan: Treat x⁴ as the square of x². Factor twice, then ask whether each factor can be zero for real x.
  hints:
  - Treat x⁴ as the square of x². Factor twice, then ask whether each factor can be zero for real x.
  steps:
  - do: f(0) = 512. The y-intercept is (0, 512).
    because: Every positive power of 0 is 0.
  - do: Set f(x) = 0. Divide by −2 to get x⁴ − 256 = 0.
    because: A nonzero constant factor cannot create or remove a zero.
  - do: x⁴ − 256 = (x² − 16)(x² + 16).
    because: 'This is a difference of squares: (x²)² − (16)².'
  - do: x² − 16 = (x − 4)(x + 4).
    because: Factor the difference of squares again, using 16 = 4².
  - do: The real zeros are −4 and 4; x² + 16 gives none.
    because: For real x, x² + 16 ≥ 16 > 0, so it cannot equal 0.
  - do: 'x-intercepts: (−4, 0) and (4, 0).'
    because: Every x-intercept has output 0. Complex zeros are not points on this real graph.
  a: |-
    y-intercept: (0, 512)
    x-intercepts: (−4, 0) and (4, 0)
  check: 'The complete factorization is −2(x − 4)(x + 4)(x² + 16). Multiply back: (x − 4)(x + 4) = x² − 16, and −2(x² − 16)(x² + 16) = −2(x⁴ − 256) = −2x⁴ + 512. At x = 4 or x = −4, x⁴ = 256, so f(x) = −2 · 256 + 512 = 0. These are the only real zeros because x² + 16 is always positive.'
  visual:
    kind: note
    params:
      lines:
      - x⁴ − 256 = (x² − 16)(x² + 16)
      - x² − 16 = (x − 4)(x + 4)
      - x² + 16 > 0 for real x
    caption: The always-positive factor creates no real intercept.
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/extension/construct-practice-down
  title: 'Rung 10: build a downward quadratic'
  q: A degree-2 polynomial has x-intercepts (−4, 0) and (9, 0), y-intercept (0, 36), and both ends falling. Its leading coefficient is 1 or −1. Find its formula.
  asks: A degree-2 polynomial has x-intercepts (−4, 0) and (9, 0), y-intercept (0, 36), and both ends falling. Its leading coefficient is 1 or −1. Find its formula.
  plan: Use a factor for each zero and a minus sign to make the right end fall.
  hints:
  - Use a factor for each zero and a minus sign to make the right end fall.
  steps:
  - do: f(x) = a(x + 4)(x − 9).
    because: The two zeros give two linear factors, which use the full degree.
  - do: a = −1, so f(x) = −(x + 4)(x − 9).
    because: The right end falls, so the leading coefficient must be negative.
  - do: f(0) = −(4)(−9) = 36.
    because: This checks the given y-intercept.
  - do: f(x) = −x² + 5x + 36.
    because: Expand the two brackets, then apply the minus sign to every term.
  a: f(x) = −(x + 4)(x − 9) = −x² + 5x + 36.
  check: The expanded form gives f(−4) = −16 − 20 + 36 = 0 and f(9) = −81 + 45 + 36 = 0. Its leading term −x² sends both ends down.
  visual:
    kind: note
    params:
      lines:
      - zero −4 → x + 4
      - zero 9 → x − 9
      - right end down → a = −1
      - f(0) must be 36
    caption: Check all the clues, including the height at x = 0.
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/extension/construct-practice-cubic
  title: 'Rung 11: build a cubic from all its intercepts'
  q: A degree-3 polynomial has x-intercepts (−6, 0), (2, 0) and (5, 0), y-intercept (0, −60), left end rising and right end falling. Its leading coefficient is 1 or −1. Find its formula.
  asks: A degree-3 polynomial has x-intercepts (−6, 0), (2, 0) and (5, 0), y-intercept (0, −60), left end rising and right end falling. Its leading coefficient is 1 or −1. Find its formula.
  plan: Three distinct intercepts require three factors. After choosing the sign, test x = 0.
  hints:
  - Three distinct intercepts require three factors. After choosing the sign, test x = 0.
  steps:
  - do: f(x) = a(x + 6)(x − 2)(x − 5).
    because: The three distinct zeros require three linear factors. They use the full degree.
  - do: a = −1.
    because: The right end falls, so use the negative allowed coefficient.
  - do: f(0) = −(6)(−2)(−5) = −60.
    because: This agrees with the required y-intercept.
  - do: (x − 2)(x − 5) = x² − 7x + 10. Then (x + 6)(x² − 7x + 10) = x³ − 7x² + 10x + 6x² − 42x + 60 = x³ − x² − 32x + 60. So f(x) = −x³ + x² + 32x − 60.
    because: Multiply x and then 6 by each term of the quadratic, combine like terms, then apply the minus sign to every term.
  a: f(x) = −(x + 6)(x − 2)(x − 5) = −x³ + x² + 32x − 60.
  check: 'At −6: 216 + 36 − 192 − 60 = 0. At 2: −8 + 4 + 64 − 60 = 0. At 5: −125 + 25 + 160 − 60 = 0. Odd degree and a negative leading term give the stated opposite ends.'
  visual:
    kind: note
    params:
      lines:
      - zeros −6, 2, 5 → (x + 6)(x − 2)(x − 5)
      - right end down → multiply by −1
      - degree 3 → three linear factors
      - f(0) = −60
    caption: The zeros, degree, sign and y-intercept must all agree.
```

## Flash cards

```quarry-flash
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/flash/how-do-you-find-the-y-intercept
  q: How do you find the y-intercept of a polynomial f(x)?
  a: Put 0 in for every x and do the arithmetic. The point is (0, f(0)). When the polynomial is written term by term, f(0) is the constant term, the term with no x. For f(x) = x² − 5x + 6, the y-intercept is (0, 6).
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/flash/think-of-the-graph-as-a
  q: Think of the graph as a hiking trail and the x-axis as sea level. What equation finds the x-intercepts, and why that one?
  a: Solve f(x) = 0. The x-intercepts are the spots where the trail touches sea level, and the height there is 0. Each solution c is written as the point (c, 0).
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/flash/a-polynomial-factors-as-x
  q: A polynomial factors as (x + 3)(x − 2). What are its x-intercepts?
  a: |-
    (−3, 0) and (2, 0).
    Write each small equation: x + 3 = 0 gives x = −3, and x − 2 = 0 gives x = 2.
    The sign flips from what you see in the bracket. Plug each answer back in. The output must be 0.
- id: college-algebra/power-functions-and-polynomial-functions/intercepts-of-a-polynomial/flash/why-does-factoring-help-only-when
  q: Why can you set each factor to 0 when the product equals 0, but read no factor off when the product is some other number such as 6?
  a: Two numbers that are both not zero never multiply to zero. So a product of 0 means at least one factor is 0, and each factor gives one small equation to solve. A product of 6 could be 1 · 6, 2 · 3, 4 · 1.5 or endless other pairs, so it pins neither factor to a value; you learn only that neither one is 0.
```

## What to keep

- Exam skills: find both kinds of intercepts, keep the zero from a common x factor, and factor fourth powers.
- Build a polynomial from its intercepts, degree, end directions and y-intercept. Accept equivalent factored or expanded formulas.
