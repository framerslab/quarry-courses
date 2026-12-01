---
id: c40c873f-6edb-57ac-84b6-f661d4b36502
slug: overview
title: Graphs of polynomial functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/graphs-of-polynomial-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - zeros-from-the-factored-form
  - multiplicity-and-what-the-graph-does-at-a-zero
  - the-intermediate-value-theorem
  - sketching-a-polynomial-from-its-features
  - writing-a-formula-from-a-graph
  - largest-and-smallest-values-on-an-interval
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
---

# Graphs of polynomial functions

## The story

**The big picture.** Connect polynomial formulas to the shapes of their graphs. Zeros, repeated factors and output signs explain where a curve meets the axis and which side it uses. Work from a formula to a sketch, then from graph features back to a formula. Finish by finding the largest and smallest outputs on an allowed interval.

**Zeros from the factored form:** solve each factor to find the x-intercepts.

**Multiplicity and what the graph does at a zero:** use factor counts to predict crossings and touches.

**The Intermediate Value Theorem:** use opposite output signs to locate and narrow an interval containing a zero.

**Sketching a polynomial from its features:** combine zeros, multiplicities, intercepts, ends and interval signs.

**Writing a formula from a graph:** turn zeros into factors and use another point to find the scale.

**Largest and smallest values on an interval:** compare interior high and low points with included endpoints.

Use these methods to solve polynomial equations by factoring, locate zeros from a table, sketch and match graphs, build lowest-degree formulas, and compare local and global extreme values, including box volumes on a restricted interval.

## In picture-book words

```quarry-eli5
text: |-
  Picture a hiking trail drawn from the side. The flat line across the page is sea level, and that line is the x-axis. The graph of a polynomial is the trail. The spots where the trail meets sea level are the zeros, and the **factored form** of the formula names them: a factor like (x − 3) names the spot at 3. At each spot the trail does one of two things. It passes through sea level to the other side, or it touches sea level and turns back. The **multiplicity**, the number of times that spot's factor appears, tells you which: an odd count passes through, an even count turns back.

  The trail has no gaps. If it is below sea level at one spot and above sea level at another, it met sea level somewhere between them. That promise is the **Intermediate Value Theorem**, and it traps a zero even when factoring does not find it. Now you can draw the map from a handful of facts: the zeros, what the trail does at each one, whether each stretch between neighboring zeros runs above or below sea level, and whether the two far ends climb or drop. Join the facts with one smooth line.

  You can also work backward. From a drawn trail, read the zeros and what the trail does at each one. When every zero of the polynomial is real, so the graph shows them all, start from the simplest formula that fits: the lowest power at each zero and no other factor. Then use one more point, one that is not at sea level, to find the number in front of the formula. That number makes every height taller, shorter or upside down. Last, check the formula against any other given point and the two arms. If a point fails, recheck the readings and the arithmetic first; then raise only a power the graph leaves open, an even power above 2 at a touch or an odd power above 3 at a flattened crossing, while a straight crossing stays at power 1. Last come the hills and valleys. A hilltop is the highest spot in its own neighborhood, and a valley bottom is the lowest in its own. On a walk from a trailhead to an end marker, the highest spot of all may be a hilltop, or it may be the end marker, if the trail is still climbing when the walk stops.
visual:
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
    compare:
      fn: square
      a: 1
      b: 1
      h: 1
      k: 0
    points:
    - - -1
      - 0
      - passes through
    - - 3
      - 0
      - passes through
    - - 1
      - 0
      - touches, turns back
    - - 1
      - -4
      - valley bottom
    - - 4
      - 5
      - end marker
  caption: The solid trail passes through sea level at x = −1 and x = 3, the dashed trail only touches sea level at x = 1 and turns back, and the solid trail is still climbing at the end marker.
```

## The plan

```quarry-plan
know:
- A product is 0 exactly when at least one of its factors is 0.
- A zero of a polynomial is an input whose output is 0. On the graph a real zero c marks the point (c, 0), where the curve meets the x-axis.
- 'For a polynomial that is not the constant 0, the multiplicity of a zero is how many times its factor appears. Odd multiplicity: the graph crosses the x-axis. Even multiplicity: the graph touches the x-axis and turns back. A larger multiplicity makes the graph lie flatter there.'
- 'Intermediate Value Theorem: if f(a) and f(b) have opposite signs, the polynomial has at least one zero between a and b.'
- On a closed interval, the global maximum and the global minimum each sit at a local maximum or local minimum inside the interval, or at an endpoint. Check every one of them.
- A maximum or minimum is an output, a y-value. The place where it happens is an input, an x-value.
rebuild:
- 'The zero a factor gives. Do not memorize a sign rule. Set the factor equal to 0 and solve: x + 2 = 0 gives x = −2, and x − 3 = 0 gives x = 3. A lone x gives the zero 0. A factor that is a nonzero number gives no zero, because it is never 0. This takes ten seconds.'
- 'Why the Intermediate Value Theorem is true: the graph of a polynomial is one unbroken curve, so it cannot get from below the x-axis to above it without meeting it. The theorem promises at least one zero in between. It does not say where.'
- 'The sign of f on a stretch between neighboring zeros: the zeros cut the x-axis into intervals, and f(x) keeps one sign on each interval. Plug in one test point from inside the interval and read the sign of the output.'
- 'The y-intercept: plug in 0 for x. The point is (0, f(0)).'
- 'A formula of lowest degree from a graph, when every zero is real: each zero c gives the factor (x − c), the behavior at the zero gives the lowest multiplicity that fits, and one point that is not on the x-axis gives the number a in front. Substitute that point and solve the equation for a. Then check every other given point and both arms; after a failed check, recheck the readings and the arithmetic first; then raise only a power the graph leaves open, an even power above 2 at a touch or an odd power above 3 at a flattened crossing, while a straight crossing stays at power 1.'
- 'Why the largest value can sit at an endpoint: the graph may still be climbing when the interval ends and finish higher than every hilltop before it. Compare the endpoint''s height with every other candidate.'
- The box whose volume you make as large as possible is the same search for a global maximum.
sheet:
- 'Formula of lowest degree from a graph whose zeros are all real: f(x) = a(x − c_{1})^{m_{1}}(x − c_{2})^{m_{2}}··· with a ≠ 0. To find a, substitute one point (x_{0}, y_{0}) that is not on the x-axis and solve.'
- 'Multiplicity read from a graph, lowest that fits: a straight crossing is 1, a touch and turn is 2, a flattened crossing is 3.'
- 'Sketch checklist: the zeros, cross or touch at each zero, the y-intercept (0, f(0)), the end behavior from the leading term, one test point in each interval between neighboring zeros, then one smooth line.'
- 'End behavior: the two arms follow the leading term. Look up which way each arm goes if you do not remember it.'
- 'Intermediate Value Theorem, full wording: let f be a polynomial and let a < b. If f(a) and f(b) have opposite signs, there is at least one c with a < c < b and f(c) = 0. General version: f takes every value between f(a) and f(b) at some input between a and b.'
- 'Global maximum and global minimum on a <= x <= b: list every local maximum and local minimum inside the interval, add x = a and x = b, and compare the outputs.'
devices:
- 'A product is 0 when one factor is 0: old holiday lights wired in a row. One dead bulb darkens the whole string.'
- 'A real zero c marks the point (c, 0) on the x-axis: zero means zero height. The trail is at sea level there.'
- 'Multiplicity: the diving bird and the skipping stone. An odd count dives through the surface. An even count bounces off it. **O**dd goes to the **O**ther side.'
- 'Intermediate Value Theorem: the thermometer. From 3 degrees below zero in the morning to 5 degrees above zero at noon, it had to read exactly 0 on the way. Intermediate means in between.'
- 'Global maximum and global minimum: hilltops, valley bottoms, and both ends of the walk. Look at all of them before you name the highest or the lowest.'
- 'Maximum and minimum are outputs: how high is y, where is x.'
```

## Refreshers

```quarry-refresh
title: Factoring by grouping and special products
plain: 'Factoring means rewriting a sum as a multiplication. It is multiplying run backward: instead of asking what 3 × 4 makes, you ask which numbers multiply to make 12. Grouping is a way to factor four terms: split them into two pairs, pull the shared piece out of each pair, then pull out the bracket that both pairs share. Two patterns, called special products, are worth knowing on sight. A difference of squares, a² − b², factors as (a − b)(a + b). A perfect square trinomial, a² + 2ab + b², factors as (a + b)².'
steps:
- 'The problem: factor x³ + 2x² − 4x − 8 completely. In plain words: rewrite it as brackets multiplied together, so that later you can read its zeros.'
- 'Split the four terms into two pairs: (x³ + 2x²) + (−4x − 8). Keep the minus sign with the 4x and the 8, because a sign belongs to the term that follows it.'
- 'Pull the biggest shared piece out of the first pair: x³ + 2x² = x²(x + 2), because x² goes into both x³ and 2x². Multiply back to see it: x² · x = x³ and x² · 2 = 2x².'
- 'Pull −4 out of the second pair: −4x − 8 = −4(x + 2). Taking out −4 and not 4 makes the leftover bracket (x + 2), the same as the first one. Multiply back: −4 · x = −4x and −4 · 2 = −8.'
- 'Now both pieces share the bracket (x + 2), so pull it out front: x²(x + 2) − 4(x + 2) = (x + 2)(x² − 4). This is the same move as 5 · 7 − 3 · 7 = (5 − 3) · 7, where the shared 7 comes out front.'
- 'Look at x² − 4. It is a square minus a square, x² − 2², so it is a difference of squares: x² − 4 = (x − 2)(x + 2). Multiply back: x² + 2x − 2x − 4 = x² − 4, because the two middle terms cancel.'
- 'Put it together: x³ + 2x² − 4x − 8 = (x + 2)(x − 2)(x + 2) = (x + 2)²(x − 2). The bracket (x + 2) shows up twice, so it is written once with a power of 2.'
- 'Check with a number, x = 1. Original: 1 + 2 − 4 − 8 = −9. Factored: (1 + 2)² · (1 − 2) = 9 · (−1) = −9. They agree, a quick check on the factoring that the steps above carried out.'
- 'The other pattern, on a new problem: factor x² + 6x + 9. The ends are squares, x² and 3², and the middle is 2 · x · 3 = 6x, so it is a perfect square trinomial: x² + 6x + 9 = (x + 3)². With a minus in the middle the bracket gets a minus: x² − 6x + 9 = (x − 3)².'
why: 'Grouping works because of the distributive rule, a(b + c) = ab + ac, read from right to left: a shared piece can always be pulled out front. The difference of squares works because when you multiply (a − b)(a + b), the two middle terms, +ab and −ab, cancel and leave a² − b². The perfect square works because (a + b)(a + b) makes the middle term ab twice. The picture shows it for x > 0: a square of side x + 3 is one x² piece, two 3x pieces and one 9 piece.'
tryit:
- q: Factor x³ − 3x² − 9x + 27 completely.
  a: |-
    (x − 3)²(x + 3)
    Group: x²(x − 3) − 9(x − 3) = (x − 3)(x² − 9). Then x² − 9 = (x − 3)(x + 3).
    Check at x = 1: 1 − 3 − 9 + 27 = 16 and (−2)² · 4 = 16.
  id: college-algebra/graphs-of-polynomial-functions/refresh/factoring-by-grouping-and-special-products/try/factor-x3-3x2-9x
- q: Factor 4x² − 25.
  a: |-
    (2x − 5)(2x + 5), because 4x² = (2x)² and 25 = 5²: a difference of squares.
    Check at x = 1: 4 − 25 = −21 and (−3)(7) = −21.
  id: college-algebra/graphs-of-polynomial-functions/refresh/factoring-by-grouping-and-special-products/try/factor-4x2-25
- q: Factor x² − 10x + 25.
  a: |-
    (x − 5)², because the ends are x² and 5² and the middle is 2 · x · 5 = 10x with a minus sign.
    Check at x = 1: 1 − 10 + 25 = 16 and (−4)² = 16.
  id: college-algebra/graphs-of-polynomial-functions/refresh/factoring-by-grouping-and-special-products/try/factor-x2-10x-25
visual:
  kind: area
  params:
    rows:
    - x
    - "3"
    cols:
    - x
    - "3"
    cells:
    - - x²
      - "3x"
    - - "3x"
      - "9"
  caption: For x > 0, a square of side x + 3 holds x², two pieces of 3x and a 9, a picture of (x + 3)² = x² + 6x + 9.
counter:
- wrong: x² + 9 = (x + 3)(x − 3), or x² + 9 = (x + 3)²
  why: 'Multiply back: (x + 3)(x − 3) = x² − 9 and (x + 3)² = x² + 6x + 9. Neither one is x² + 9. The pattern needs a difference, a minus between the squares.'
  right: x² + 9 does not factor with real numbers. Only a difference such as x² − 9 = (x − 3)(x + 3) uses the pattern.
- wrong: 'Pulling 4 out of the second pair: −4x − 8 = 4(−x − 2)'
  why: The statement is true, but the brackets (x + 2) and (−x − 2) have opposite signs, so they do not match yet. Taking out −4 in place of 4, or writing −x − 2 = −(x + 2), shows the shared bracket.
  right: 'Pull out −4: −4x − 8 = −4(x + 2). Now both pairs share (x + 2).'
tips:
- Check any factoring by plugging one small number, such as x = 1, into both the original and the factored form. The two results must match.
- If the two brackets after grouping do not match, try pulling a negative number out of the second pair.
- After grouping, look again at each bracket. A bracket such as x² − 4 or x² − 9 can still be factored as a difference of squares.
remind:
- skill: Distributing
  text: 'A number outside a bracket multiplies every term inside: 3(x + 2) = 3x + 6. Factoring reads this from right to left.'
id: college-algebra/graphs-of-polynomial-functions/refresh/factoring-by-grouping-and-special-products
```

```quarry-refresh
title: End behavior from the leading term
plain: 'End behavior is what the graph does far out on the left and far out on the right: for a polynomial that is not constant, whether each arm points up or down. You do not need the whole formula to know. The leading term, the term with the highest power of x, decides it alone. Think of a tug of war between an elephant and a few mice: when x is large, the highest power is the elephant and every other term is a mouse. Two facts about the leading term settle everything: whether its power (the degree) is even or odd, and whether the number in front (the leading coefficient) is positive or negative.'
steps:
- 'The problem: describe the end behavior of f(x) = −2x³ + 5x² − 7. In plain words: say which way the graph''s left arm and right arm point.'
- 'Find the leading term: −2x³, because 3 is the highest power. The degree is 3, which is odd, and the leading coefficient is −2, which is negative.'
- 'Right arm: imagine a large positive input, such as x = 10. Then x³ = 1000 is positive, and −2 · 1000 = −2000 is negative. So the right arm goes down. The right arm always follows the sign of the leading coefficient, because a positive number raised to any power stays positive.'
- 'Left arm: imagine a large negative input, such as x = −10. An odd power keeps the minus sign: (−10)³ = −1000. Then −2 · (−1000) = 2000 is positive. So the left arm goes up. With an odd degree the left arm is always the opposite of the right arm.'
- See that the other terms do not change the outcome. f(10) = −2000 + 500 − 7 = −1507, still far below zero. f(−10) = 2000 + 500 − 7 = 2493, still far above zero.
- 'Write the answer: as x goes to ∞, f(x) goes to −∞. As x goes to −∞, f(x) goes to ∞. In picture words: left arm up, right arm down.'
- 'For comparison, an even degree: g(x) = 3x^{4} − x. An even power erases the minus sign, (−10)^{4} = 10000, so both far ends give positive outputs and both arms go up. With a negative leading coefficient, as in −3x^{4}, both arms go down.'
why: 'When x is far from 0, each extra power of x multiplies the size again, so the highest power outgrows every other term. At x = 100, the term −2x³ is −2,000,000 while 5x² is only 50,000. The lower terms still matter near the middle of the graph, where they shape the hills and valleys, but they cannot turn the arms around. The even or odd split comes from signs: a negative number multiplied an even number of times turns positive, and multiplied an odd number of times stays negative.'
tryit:
- q: Describe the end behavior of f(x) = 3x^{4} − x³ + 2.
  a: |-
    Both arms go up.
    The leading term is 3x^{4}: even degree, positive leading coefficient.
    As x goes to ∞ and as x goes to −∞, f(x) goes to ∞.
  id: college-algebra/graphs-of-polynomial-functions/refresh/end-behavior-from-the-leading-term/try/describe-the-end-behavior-of-f-x
- q: Describe the end behavior of g(x) = −x^{5} + 4x.
  a: |-
    Left arm up, right arm down.
    The leading term is −x^{5}: odd degree, negative leading coefficient.
    As x goes to −∞, g(x) goes to ∞. As x goes to ∞, g(x) goes to −∞.
  id: college-algebra/graphs-of-polynomial-functions/refresh/end-behavior-from-the-leading-term/try/describe-the-end-behavior-of-g-x
- q: Describe the end behavior of h(x) = −2(x + 1)(x − 3)² without multiplying everything out.
  a: |-
    Left arm up, right arm down.
    Multiply only the leading pieces of each factor: −2 · x · x² = −2x³.
    Odd degree, negative leading coefficient.
  id: college-algebra/graphs-of-polynomial-functions/refresh/end-behavior-from-the-leading-term/try/describe-the-end-behavior-of-h-x
visual:
  kind: graph
  params:
    fn: cube
    a: -2
    xr:
    - -2
    - 2
    yr:
    - -16
    - 16
  caption: y = −2x³ has an odd degree and a negative leading coefficient, so the left arm rises and the right arm falls.
counter:
- wrong: Reading the end behavior of f(x) = 4 + x − 5x² from the first term written, the 4.
  why: The leading term is the one with the highest power of x, wherever it sits in the formula. Here it is written last.
  right: 'The leading term is −5x²: even degree, negative leading coefficient, so both arms go down.'
tips:
- 'Right arm: the sign of the leading coefficient. Left arm: the same as the right arm for an even degree, the opposite for an odd degree.'
- Picture y = x² (both arms up) and y = x³ (left down, right up). A minus sign in front flips each picture upside down.
- In factored form, multiply only the highest power from each factor, and do not forget a number or a minus sign in front.
id: college-algebra/graphs-of-polynomial-functions/refresh/end-behavior-from-the-leading-term
```

```quarry-refresh
title: Sign of a product
plain: 'Often you need to know only whether an answer is positive or negative, not its size. For a product, you can tell by counting. Each negative factor flips the sign once, like a light switch: flip once and the light is off, flip twice and it is on again. So an even number of negative factors gives a positive product, and an odd number gives a negative product. Positive factors never flip anything, and a single zero factor makes the whole product 0. This is how you will tell, without heavy arithmetic, whether a polynomial''s graph is above or below the x-axis.'
steps:
- 'The problem: is f(x) = (x + 1)(x − 2)(x − 5) positive or negative at x = 3? In plain words: the input is 3, and you want only the sign of the output.'
- 'Put 3 into each factor separately: 3 + 1 = 4, 3 − 2 = 1, 3 − 5 = −2. Work one factor at a time so that no sign gets lost.'
- 'Write only the signs: (+)(+)(−). Count the negatives: there is one.'
- One is odd, so the product is negative. Each negative factor flips the sign once, and one flip leaves it negative.
- 'Confirm by multiplying: 4 · 1 · (−2) = −8, which is negative.'
- 'Now the same question at x = 0: 0 + 1 = 1, 0 − 2 = −2, 0 − 5 = −5. Signs: (+)(−)(−). Two negatives, an even count, so the product is positive. Confirm: 1 · (−2) · (−5) = 10.'
- A squared factor counts as two factors. In (x − 2)²(x − 5) at x = 0, the piece (x − 2)² is (−2)(−2) = 4, which is positive. A squared factor can never be negative, so it never changes the sign. Here the sign comes from (x − 5) = −5 alone, and the product is 4 · (−5) = −20.
why: 'Multiplying by a negative number reflects a number to the other side of 0 on the number line. Two reflections bring it back to the side where it started, which is why a negative times a negative is positive: (−2)(−5) = 10. So negatives cancel in pairs. If the count is even, every negative has a partner and the product is positive. If the count is odd, one negative is left without a partner and the product is negative.'
tryit:
- q: Without multiplying, is (−3)(−2)(4)(−1) positive or negative?
  a: |-
    Negative. There are three negative factors, and three is odd.
    Check: (−3)(−2) = 6, then 6 · 4 = 24, then 24 · (−1) = −24.
  id: college-algebra/graphs-of-polynomial-functions/refresh/sign-of-a-product/try/without-multiplying-is-3-2-4-1-positive-or
- q: Is (x − 1)(x + 4) positive or negative at x = −2?
  a: |-
    Negative. The factors are −2 − 1 = −3 and −2 + 4 = 2: one negative factor.
    Check: (−3)(2) = −6.
  id: college-algebra/graphs-of-polynomial-functions/refresh/sign-of-a-product/try/is-x-1-x-4
- q: Is (x + 3)²(x − 1) positive or negative at x = −5?
  a: |-
    Negative. (x + 3)² = (−2)² = 4 is positive, and x − 1 = −6 is negative: one sign flip.
    Check: 4 · (−6) = −24.
  id: college-algebra/graphs-of-polynomial-functions/refresh/sign-of-a-product/try/is-x-3-2-x-1
visual:
  kind: number_line
  params:
    pieces:
    - - null
      - -1
      - false
      - false
    - - 2
      - 5
      - false
      - false
    marks:
    - - -2
      - "3 negatives"
    - - 0
      - "2 negatives"
    - - 3
      - "1 negative"
    - - 6
      - "0 negatives"
  caption: 'The shaded stretches are where (x + 1)(x − 2)(x − 5) is negative: there the count of negative factors is odd, 3 or 1.'
counter:
- wrong: (−2)² = −4
  why: Squaring means (−2)(−2). That is two negative factors, an even count, so the result is positive.
  right: '(−2)² = 4. Only when the bracket is missing does the minus stay outside: −2² means −(2²) = −4.'
- wrong: A product that contains a negative factor must be negative.
  why: It depends on how many negative factors there are. (−2)(−5) contains negatives and equals 10.
  right: 'Count the negative factors. Even count: positive. Odd count: negative.'
tips:
- Count the negative factors. Even count, positive product. Odd count, negative product.
- Write the signs alone, such as (+)(−)(−), before doing any arithmetic.
- If any factor is 0, the product is 0. Zero is neither positive nor negative.
id: college-algebra/graphs-of-polynomial-functions/refresh/sign-of-a-product
```

## Vocabulary

```quarry-vocab
- term: zero of a polynomial
  plain: An input that makes the polynomial's output equal 0. On the graph, it is a place where the curve meets the x-axis.
  like: The spot where a thrown ball's path meets the ground.
  example: f(x) = x² − 4 has zeros at x = −2 and x = 2, because f(−2) = 4 − 4 = 0 and f(2) = 4 − 4 = 0.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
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
        - zero at −2
      - - 2
        - 0
        - zero at 2
    caption: The graph of y = x² − 4 meets the x-axis at its two zeros, −2 and 2.
  id: college-algebra/graphs-of-polynomial-functions/term/zero-of-a-polynomial
- term: multiplicity
  plain: 'The number of times the same factor appears in the factored form: the exponent on that factor. It decides whether the graph crosses the x-axis or only touches it.'
  like: 'The same name written twice on a guest list: one guest, counted two times.'
  example: In f(x) = (x − 2)²(x + 1), the zero 2 has multiplicity 2 and the zero −1 has multiplicity 1.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: 0
      xr:
      - -1
      - 5
      yr:
      - -2
      - 8
      points:
      - - 2
        - 0
        - 'multiplicity 2: touches'
    caption: In y = (x − 2)² the factor appears twice, so the graph touches the x-axis at 2 and turns back without crossing.
  id: college-algebra/graphs-of-polynomial-functions/term/multiplicity
- term: Intermediate Value Theorem
  plain: If a polynomial's output is negative at one input and positive at another, the output must be 0 somewhere between them, because the graph is one unbroken curve.
  like: Walking from the basement to the roof, you must pass the ground floor.
  example: f(x) = x³ − 2 has f(1) = −1 and f(2) = 6. The sign changes, so a zero lies between 1 and 2.
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      h: 0
      k: -2
      xr:
      - -1
      - 3
      yr:
      - -4
      - 8
      points:
      - - 1
        - -1
        - f(1) = −1
      - - 2
        - 6
        - f(2) = 6
    caption: One point is below the x-axis and one is above it, so the unbroken curve must cross the axis between them.
  id: college-algebra/graphs-of-polynomial-functions/term/intermediate-value-theorem
- term: local maximum
  plain: 'The height of a point that is at least as high as every point close to it: the top of a hill on the graph, read as a y-value. Parts of the graph farther away may still be higher.'
  like: The top of one hill in a range of hills.
  example: f(x) = −(x − 1)² + 3 has a local maximum at the point (1, 3). The maximum value is 3, and it occurs at x = 1.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      h: 1
      k: 3
      xr:
      - -2
      - 4
      yr:
      - -4
      - 5
      points:
      - - 1
        - 3
        - local maximum
    caption: The hilltop at (1, 3) is higher than every nearby point on the curve.
  id: college-algebra/graphs-of-polynomial-functions/term/local-maximum
- term: local minimum
  plain: 'The height of a point that is at least as low as every point close to it: the bottom of a valley on the graph, read as a y-value. Parts of the graph farther away may still be lower.'
  like: The bottom of one dip in a bumpy road.
  example: f(x) = (x + 1)² − 2 has a local minimum at the point (−1, −2). The minimum value is −2, and it occurs at x = −1.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: -1
      k: -2
      xr:
      - -4
      - 2
      yr:
      - -3
      - 6
      points:
      - - -1
        - -2
        - local minimum
    caption: The valley bottom at (−1, −2) is lower than every nearby point on the curve.
  id: college-algebra/graphs-of-polynomial-functions/term/local-minimum
- term: global maximum
  plain: The largest output on the whole graph, or on the whole stated interval. No point anywhere is higher. Some graphs have none, because an arm rises without end.
  like: The tallest peak in the whole mountain range.
  example: On −2 <= x <= 3, f(x) = x³ − 3x has global maximum 18, at x = 3. The hilltop at x = −1 reaches only 2, so it is a local maximum and not the global one.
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
      - 3
      "y":
      - -2
      - 2
      - 0
      - -2
      - 2
      - 18
      solve: 18
    caption: The largest output in the row is 18, under x = 3, far above the hilltop value 2 under x = −1.
  id: college-algebra/graphs-of-polynomial-functions/term/global-maximum
- term: global minimum
  plain: The smallest output on the whole graph, or on the whole stated interval. No point anywhere is lower. Some graphs have none, because an arm falls without end.
  like: The deepest spot in the whole lake.
  example: f(x) = (x − 2)² − 1 has global minimum −1, at x = 2. A square is never negative, so the output can never go below −1.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 2
      k: -1
      xr:
      - -1
      - 5
      yr:
      - -3
      - 7
      hlines:
      - -1
      points:
      - - 2
        - -1
        - global minimum
    caption: No part of the curve goes below the horizontal line through the lowest point, (2, −1).
  id: college-algebra/graphs-of-polynomial-functions/term/global-minimum
```
