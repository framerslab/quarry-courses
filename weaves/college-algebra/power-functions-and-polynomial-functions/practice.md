---
id: c4aad00b-1528-5a71-98d5-6b8a8d5db836
slug: practice
title: 'Power functions and polynomial functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Power functions and polynomial functions: practice

## Worked examples

```quarry-examples
- title: The leading term wins, but you may have to go far
  q: Let p(x) = 40x² + 3 − x³. Name its leading term and predict where its two arms point. Then use the table of values in the picture to check the prediction, and explain why p(10) is still positive.
  steps:
  - do: 'Say what is asked: find the term that rules far from 0, use it to predict both arms, then compare the prediction with real outputs from the table.'
    because: The prediction comes from one term; the table is the evidence for or against it.
  - do: 'List each term''s power: 40x² has power 2, 3 has power 0 and −x³ has power 3. The highest is 3, so the leading term is −x³, the degree is 3 and the leading coefficient is −1.'
    because: The leading term is the term with the highest power, wherever it is written, and −x³ means −1 · x³.
  - do: 'Predict from −x³: as x → −∞, p(x) → ∞, and as x → ∞, p(x) → −∞. Left arm up, right arm down.'
    because: For a big positive x, x³ is a big positive number and the minus sign makes it negative. For a big negative x, x³ is negative, since three minus signs leave one without a partner, and the minus sign in front makes it positive.
  - do: 'Read the table: the column under 10 holds 3003 and the column under 20 holds 8003. Both are positive, which seems to break the prediction for the right arm.'
    because: At x = 10, the term 40x² is 4000 while x³ is only 1000, so for now the x² term is the bigger one.
  - do: 'Find where x³ catches up for positive x. Write both terms with their shared x²: x³ = x · x² and 40x² = 40 · x². So x³ is bigger than 40x² exactly when x is bigger than 40.'
    because: Both terms carry the same factor x², so comparing them comes down to comparing x with 40.
  - do: 'Read the table past that point: the column under 40 holds 3, the column under 41 holds −1678 and the column under 100 holds −599,997.'
    because: At x = 40 the two big terms cancel, 64,000 − 64,000, leaving the 3. One step later x³ is ahead and the outputs turn negative.
  - do: 'See why they stay negative from 41 on: for x > 40 the gap x³ − 40x² equals x² · (x − 40), so p(x) = 3 − x² · (x − 40). At x = 41 the gap is 1,681, far more than 3, and both x² and x − 40 keep growing, so p(x) stays negative and sinks below any floor.'
    because: Pulling out the shared x² gives x³ − 40x² = x² · x − x² · 40 = x² · (x − 40). This is the leading term taking over for good, which is what as x → ∞, p(x) → −∞ says.
  - do: 'Check the left arm with one big negative input: p(−100) = 40 · 10,000 + 3 − (−1,000,000) = 400,000 + 3 + 1,000,000 = 1,400,003, positive.'
    because: (−100)³ = −1,000,000, since three negative copies leave one minus sign unpaired, and subtracting a negative number adds it.
  a: |-
    Leading term −x³ (degree 3, leading coefficient −1)
    As x → −∞, p(x) → ∞, and as x → ∞, p(x) → −∞: left arm up, right arm down
    p(10) = 3003 is positive because at x = 10 the term 40x², which is 4000, is still larger than x³, which is 1000; past x = 40 the term x³ is the larger one, and from x = 41 on p(x) is negative
  check: Compare p with its leading term alone at a much bigger input. At x = 1000, −x³ = −1,000,000,000 and p(1000) = 40,000,000 + 3 − 1,000,000,000 = −959,999,997. The two have the same sign and differ by only about 4 percent (rounded), so far out the leading term does decide the answer, and the right arm points down.
  visual:
    kind: fntable
    params:
      in: x
      out: p(x)
      x:
      - 10
      - 20
      - 40
      - 41
      - 100
      "y":
      - 3003
      - 8003
      - 3
      - -1678
      - -599997
    caption: Under 10, 20 and 40 the outputs are positive; under 41 and 100 they are negative and plunging. From x = 41 on, the leading term −x³ is in charge.
  id: college-algebra/power-functions-and-polynomial-functions/example/the-leading-term-wins-but-you-may-have-to-go-far
- title: Ends, intercepts and turns of a written-out polynomial
  q: Let g(x) = 9x² − x⁴. Find its leading term, where its two arms point, its y-intercept and x-intercepts, and the most turning points its graph can have.
  steps:
  - do: 'Say what is asked: which term rules far away, where the two arms point, where the graph meets each axis, and how many turns are possible.'
    because: 'Each part has its own tool: the leading term for the arms, x = 0 and g(x) = 0 for the axes, and the degree for the turns.'
  - do: 'List the powers: 9x² has power 2 and −x⁴ has power 4. So the leading term is −x⁴, the degree is 4 and the leading coefficient is −1.'
    because: The highest power names the leading term, even when it is written last, and −x⁴ means −1 · x⁴.
  - do: 'Arms: as x → −∞, g(x) → −∞, and as x → ∞, g(x) → −∞. Both arms point down.'
    because: For any big x, positive or negative, x⁴ is a big positive number, because four minus signs pair off, and the minus sign in front makes it a big negative number.
  - do: 'y-intercept: put in x = 0. g(0) = 9 · 0² − 0⁴ = 0, so the point is (0, 0).'
    because: Every point on the y-axis has x = 0, and both terms contain x, so both become 0.
  - do: 'x-intercepts: set g(x) = 0, that is 9x² − x⁴ = 0. This step finds every input whose output is 0.'
    because: Every point on the x-axis has height 0.
  - do: 'Factor out the shared x²: 9x² − x⁴ = x² · (9 − x²).'
    because: Both terms contain x² as a factor, 9x² = x² · 9 and x⁴ = x² · x², and multiplying back gives 9x² − x⁴ again.
  - do: Set each factor to 0. From x² = 0, x = 0. From 9 − x² = 0, x² = 9, so x = 3 or x = −3.
    because: A product is 0 only when one of its factors is 0, and both 3 · 3 and (−3) · (−3) equal 9.
  - do: 'Plug each back in: g(3) = 9 · 9 − 81 = 0 and g(−3) = 9 · 9 − 81 = 0. The x-intercepts are (−3, 0), (0, 0) and (3, 0).'
    because: Each must give output 0. For −3, (−3)² = 9 and (−3)⁴ = 81, because the minus signs pair off.
  - do: 'Turning points: at most 4 − 1 = 3.'
    because: A polynomial of degree n has at most n − 1 turning points.
  a: |-
    Leading term −x⁴ (degree 4, leading coefficient −1)
    As x → −∞, g(x) → −∞, and as x → ∞, g(x) → −∞: both arms down
    y-intercept (0, 0)
    x-intercepts (−3, 0), (0, 0) and (3, 0)
    At most 3 turning points
  check: A second look with numbers. The columns under −10 and 10 in the table hold g(−10) = 900 − 10,000 = −9100 and g(10) = −9100, both negative, as the leading term −x⁴ predicts for both arms. The three 0s in the output row sit under −3, 0 and 3, the same x-intercepts the factoring gave.
  visual:
    kind: fntable
    params:
      in: x
      out: g(x)
      x:
      - -10
      - -3
      - -1
      - 0
      - 1
      - 3
      - 10
      "y":
      - -9100
      - 0
      - 8
      - 0
      - 8
      - 0
      - -9100
      solve: 0
    caption: The highlighted 0s sit under −3, 0 and 3, the x-intercepts; the outputs under −10 and 10 are both negative, which agrees with both arms pointing down.
  id: college-algebra/power-functions-and-polynomial-functions/example/ends-intercepts-and-turns-of-a-written-out-polynomial
- title: Everything from a factored polynomial
  q: Let f(x) = −2x(x − 3)(x + 1). Find its degree, leading term and leading coefficient, where its two arms point, its y-intercept and x-intercepts, and the most turning points its graph can have.
  steps:
  - do: 'Say what is asked: name the polynomial''s parts, say where its arms point, find where it meets each axis, and bound its turns.'
    because: 'Naming the targets first tells you which tool each one needs: the leading term for the arms, x = 0 and f(x) = 0 for the axes, the degree for the turns.'
  - do: 'Find the leading term without multiplying everything out: multiply the number in front by the x part of each factor, −2 · x · x · x = −2x³.'
    because: Every other product in the full multiplication uses the −3 or the 1 in place of at least one x, so it has a lower power. Only this product reaches x³.
  - do: 'Read off the parts: the degree is 3, the leading term is −2x³ and the leading coefficient is −2.'
    because: The degree is the highest power, and the leading coefficient is the number, with its sign, in front of that power.
  - do: 'Arms: as x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞. Left arm up, right arm down.'
    because: Far from 0 the graph follows −2x³. For a big positive x, x³ is positive and −2 makes it negative; for a big negative x, x³ is negative and −2 makes it positive.
  - do: 'y-intercept: put in x = 0. f(0) = −2 · 0 · (0 − 3) · (0 + 1) = 0, so the point is (0, 0).'
    because: Every point on the y-axis has x = 0, and a product with a factor of 0 is 0.
  - do: 'x-intercepts: set f(x) = 0, that is −2x(x − 3)(x + 1) = 0. This step finds every input whose output is 0.'
    because: Every point on the x-axis has height 0.
  - do: 'Set each factor that contains x to 0: x = 0; x − 3 = 0 gives x = 3; x + 1 = 0 gives x = −1.'
    because: A product is 0 only when one of its factors is 0. The factor −2 is never 0, so it adds no intercept.
  - do: 'Plug each back in: f(3) = −2 · 3 · 0 · 4 = 0 and f(−1) = −2 · (−1) · (−4) · 0 = 0. The x-intercepts are (−1, 0), (0, 0) and (3, 0).'
    because: Each value makes one factor 0, so the whole product is 0, as an x-intercept requires.
  - do: 'Turning points: at most 3 − 1 = 2.'
    because: A polynomial of degree n has at most n − 1 turning points.
  a: |-
    Degree 3, leading term −2x³, leading coefficient −2
    As x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞: left arm up, right arm down
    y-intercept (0, 0)
    x-intercepts (−1, 0), (0, 0) and (3, 0)
    At most 2 turning points
  check: 'Multiply it out a second way. (x − 3)(x + 1) = x² + x − 3x − 3 = x² − 2x − 3, then −2x · (x² − 2x − 3) = −2x³ + 4x² + 6x. The leading term is −2x³ again, and there is no plain number term, so f(0) = 0 again. For the arms, the column under 10 in the table holds f(10) = −2 · 10 · 7 · 11 = −1540, negative, and the column under −10 holds 2340, positive: right arm down, left arm up.'
  visuals:
  - kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -10
      - -1
      - 0
      - 3
      - 10
      "y":
      - 2340
      - 0
      - 0
      - 0
      - -1540
      solve: 0
    caption: The highlighted 0s sit under −1, 0 and 3; the outputs at the two ends, 2340 and −1540, have the signs the leading term predicts.
  - kind: graph
    params:
      fn: cube
      a: -2
      xr:
      - -3
      - 3
      yr:
      - -10
      - 10
    caption: 'The leading term alone, y = −2x³. Far from 0 the graph of f follows these arms: left up, right down.'
  id: college-algebra/power-functions-and-polynomial-functions/example/everything-from-a-factored-polynomial
- title: Reading limits on the degree from a graph
  q: The dots in the picture trace the graph of a polynomial whose formula is hidden. Past both edges of the picture the graph keeps rising without end. What can you say about its degree, and about the sign of its leading coefficient?
  steps:
  - do: 'Say what is asked: with no formula, find the smallest degree the picture allows, whether the degree is even or odd, and the sign of the leading coefficient.'
    because: A picture cannot show the exact degree, but its turns and its arms put limits on it.
  - do: 'Count the turning points, reading left to right: the dots fall into a valley near x = −1.6, climb to a hilltop at x = 0, fall into a valley near x = 1.6, then climb again. That makes 3 turning points.'
    because: A turning point is a spot where falling switches to rising or rising switches to falling.
  - do: 'Run the turning-point rule backward: degree n allows at most n − 1 turning points, so 3 turning points need n − 1 to be at least 3, which means n is at least 4.'
    because: A polynomial of degree 3 could turn at most twice, too few for this picture.
  - do: 'Read the arms: both point up, and the question says they keep rising past the edges. Matching arms come from an even degree, and arms that point up come from a positive leading coefficient.'
    because: Far from 0 the graph follows its leading term. An even power turns big negative and big positive inputs into big positive numbers, so the arms match, and a positive coefficient keeps them pointing up.
  - do: 'Combine the two clues: the degree is an even number that is at least 4, so 4, 6, 8 and so on, and the leading coefficient is positive.'
    because: Both clues describe the same polynomial, so both must hold at once.
  a: |-
    The degree is even and at least 4: it could be 4, 6, 8 and so on
    The leading coefficient is positive
  check: 'The dots were drawn from f(x) = x⁴ − 5x² + 4. Its leading term is x⁴: degree 4, which is even, and leading coefficient 1, which is positive, as found. Its crossings agree with the picture too: f(1) = 1 − 5 + 4 = 0 and f(2) = 16 − 20 + 4 = 0, and f(−1) and f(−2) are 0 as well, because even powers give the same output for x and −x.'
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -3
      - 3
      yr:
      - -3
      - 6
      points:
      - - -2.3
        - 5.53
        - ""
      - - -2.2
        - 3.23
        - ""
      - - -2.1
        - 1.4
        - ""
      - - -2
        - 0
        - ""
      - - -1.9
        - -1.02
        - ""
      - - -1.8
        - -1.7
        - ""
      - - -1.7
        - -2.1
        - ""
      - - -1.6
        - -2.25
        - ""
      - - -1.5
        - -2.19
        - ""
      - - -1.4
        - -1.96
        - ""
      - - -1.3
        - -1.59
        - ""
      - - -1.2
        - -1.13
        - ""
      - - -1.1
        - -0.59
        - ""
      - - -1
        - 0
        - ""
      - - -0.9
        - 0.61
        - ""
      - - -0.8
        - 1.21
        - ""
      - - -0.7
        - 1.79
        - ""
      - - -0.6
        - 2.33
        - ""
      - - -0.5
        - 2.81
        - ""
      - - -0.4
        - 3.23
        - ""
      - - -0.3
        - 3.56
        - ""
      - - -0.2
        - 3.8
        - ""
      - - -0.1
        - 3.95
        - ""
      - - 0
        - 4
        - ""
      - - 0.1
        - 3.95
        - ""
      - - 0.2
        - 3.8
        - ""
      - - 0.3
        - 3.56
        - ""
      - - 0.4
        - 3.23
        - ""
      - - 0.5
        - 2.81
        - ""
      - - 0.6
        - 2.33
        - ""
      - - 0.7
        - 1.79
        - ""
      - - 0.8
        - 1.21
        - ""
      - - 0.9
        - 0.61
        - ""
      - - 1
        - 0
        - ""
      - - 1.1
        - -0.59
        - ""
      - - 1.2
        - -1.13
        - ""
      - - 1.3
        - -1.59
        - ""
      - - 1.4
        - -1.96
        - ""
      - - 1.5
        - -2.19
        - ""
      - - 1.6
        - -2.25
        - ""
      - - 1.7
        - -2.1
        - ""
      - - 1.8
        - -1.7
        - ""
      - - 1.9
        - -1.02
        - ""
      - - 2
        - 0
        - ""
      - - 2.1
        - 1.4
        - ""
      - - 2.2
        - 3.23
        - ""
      - - 2.3
        - 5.53
        - ""
    caption: The dots trace the hidden polynomial, with heights rounded to two decimals; the line along the x-axis is y = 0, so each crossing of it is an x-intercept. Count the two valleys and the hilltop between the rising arms.
  id: college-algebra/power-functions-and-polynomial-functions/example/reading-limits-on-the-degree-from-a-graph
- title: Building a polynomial to order
  q: Write a polynomial of degree 3 whose graph meets the x-axis at x = −2, x = 1 and x = 4 and whose right arm points down, that is, as x → ∞, f(x) → −∞. Then find its y-intercept.
  steps:
  - do: 'Say what is asked: build a formula whose output is 0 at the inputs −2, 1 and 4, whose highest power is 3, and whose graph falls on the right.'
    because: Each requirement controls one piece of the formula, so you can meet them one at a time.
  - do: 'Make one factor for each intercept: x + 2 is 0 when x = −2, x − 1 is 0 when x = 1, and x − 4 is 0 when x = 4. Start with (x + 2)(x − 1)(x − 4).'
    because: A product is 0 when one factor is 0, so each factor creates one intercept. The factor for an intercept at x = c is x − c, so −2 gives x − (−2) = x + 2.
  - do: 'Find this product''s leading term: x · x · x = x³. The degree is 3, as asked, but with leading coefficient 1 the right arm points up, the wrong way.'
    because: For a big positive x, x³ is a big positive number.
  - do: 'Put a minus sign in front: f(x) = −(x + 2)(x − 1)(x − 4). Its leading term is −x³, so the right arm now points down.'
    because: Multiplying by −1 flips the sign of every output, which flips both arms, but it leaves every 0 as 0, so the intercepts stay where they were.
  - do: 'y-intercept: put in x = 0. f(0) = −(0 + 2)(0 − 1)(0 − 4) = −(2 · (−1) · (−4)) = −8, so the point is (0, −8).'
    because: Every point on the y-axis has x = 0. Inside the parentheses, 2 · (−1) = −2 and (−2) · (−4) = 8; the minus sign in front makes it −8.
  a: |-
    f(x) = −(x + 2)(x − 1)(x − 4)
    Any positive number times this formula also works, for example −3(x + 2)(x − 1)(x − 4)
    y-intercept of f(x) = −(x + 2)(x − 1)(x − 4): (0, −8)
  check: 'Plug in each intercept: f(−2) = −(0)(−3)(−6) = 0, f(1) = −(3)(0)(−3) = 0 and f(4) = −(6)(3)(0) = 0. For the right arm, f(10) = −(12)(9)(6) = −648, negative, as asked. Multiplying everything out gives −x³ + 3x² + 6x − 8, whose plain number term −8 is the y-intercept again.'
  visuals:
  - kind: note
    params:
      lines:
      - x = −2 → factor (x + 2)
      - x = 1 → factor (x − 1)
      - x = 4 → factor (x − 4)
      - right arm down → a minus sign in front
      - f(x) = −(x + 2)(x − 1)(x − 4)
    caption: One factor per intercept, then one sign in front to point the arms.
  - kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -10
      - -2
      - 0
      - 1
      - 4
      - 10
      "y":
      - 1232
      - 0
      - -8
      - 0
      - 0
      - -648
      solve: 0
    caption: The highlighted 0s sit under −2, 1 and 4; the output under 10 is negative, which agrees with the right arm pointing down, and the output under 0 is the y-intercept −8.
  id: college-algebra/power-functions-and-polynomial-functions/example/building-a-polynomial-to-order
```

## Traps

```quarry-traps
- Taking the first term written as the leading term. In 3 + 2x − 7x⁴ the leading term is −7x⁴, the term with the highest power, wherever it sits.
- Dropping the sign of a coefficient. In 5x² − 8x the coefficient of x is −8, and in −x³ the leading coefficient is −1, not 1. That sign decides whether an arm points up or down.
- Treating −2⁴ as (−2)⁴. Without parentheses the power touches only the 2, so −2⁴ = −16, while (−2)⁴ = 16. When you put a negative input into x⁴, keep it in parentheses.
- 'Setting the wrong letter to 0. For the y-intercept put x = 0; for the x-intercepts set f(x) = 0. Then write each point with x first: an x-intercept at x = 3 is the point (3, 0), not (0, 3).'
- 'Dividing both sides by x when solving x³ − 4x = 0. That throws away the intercept at x = 0. Factor x out instead: x(x² − 4) = 0 keeps x = 0 along with x = 2 and x = −2.'
- 'Reading ''at most n − 1 turning points'' as ''exactly n − 1''. The graph of x³ has degree 3 and no turning points. Read from a graph, the count gives only a lower limit on the degree: 2 turning points means degree 3 or more.'
- Judging the arms from a few small inputs. For p(x) = 40x² + 3 − x³, p(10) = 3003 is positive, yet the right arm points down; the leading term −x³ only takes over a little past x = 40, and p(41) = −1678.
- Missing a minus sign hidden inside a factor. In (2 − x)(x + 1)², the x part of the first factor is −x, so the leading term is −x³ and the right arm points down.
```

## Quick checks

```quarry-quick
- q: Is f(x) = 7x⁵ a power function? If so, name k and p.
  a: |-
    Yes: k = 7 and p = 5
    It is one number times x to one whole-number power, with nothing added on
  id: college-algebra/power-functions-and-polynomial-functions/quick/is-f-x-7x5-a-power
- q: Is g(x) = 3x² + 1 a power function? Is it a polynomial?
  a: |-
    Not a power function, because the + 1 adds a second term
    It is a polynomial: each term is a number times a whole-number power of x, and the plain number 1 counts as power 0
  id: college-algebra/power-functions-and-polynomial-functions/quick/is-g-x-3x2-1
- q: Where do the arms of f(x) = −4x⁶ point? Write both arrow statements.
  a: |-
    As x → −∞, f(x) → −∞, and as x → ∞, f(x) → −∞: both arms down
    For every big input, positive or negative, x⁶ is a big positive number, and −4 makes it negative
  id: college-algebra/power-functions-and-polynomial-functions/quick/where-do-the-arms-of-f-x
- q: For h(x) = 4 − 9x² + x³, give the degree, the leading term and the leading coefficient.
  a: |-
    Degree 3
    Leading term x³, the highest power, even though it is written last
    Leading coefficient 1, because x³ means 1 · x³
  id: college-algebra/power-functions-and-polynomial-functions/quick/for-h-x-4-9x2
- q: Where do the arms of p(x) = 2x³ − 100x² + 5 point?
  a: |-
    Left arm down, right arm up: as x → −∞, p(x) → −∞, and as x → ∞, p(x) → ∞
    Far from 0 the leading term 2x³ outweighs the other terms, and an odd power with a positive coefficient points this way
  id: college-algebra/power-functions-and-polynomial-functions/quick/where-do-the-arms-of-p-x
- q: Find the y-intercept and the x-intercepts of f(x) = (x − 2)(x + 5).
  a: |-
    y-intercept (0, −10), because f(0) = (−2)(5) = −10
    x-intercepts (2, 0) and (−5, 0), because a product is 0 only when a factor is 0, so x − 2 = 0 or x + 5 = 0
  id: college-algebra/power-functions-and-polynomial-functions/quick/find-the-y-intercept-and-the-x-intercepts
- q: A polynomial has degree 5. What is the largest number of turning points its graph can have?
  a: "4, because a polynomial of degree n has at most n − 1 turning points"
  id: college-algebra/power-functions-and-polynomial-functions/quick/a-polynomial-has-degree-5-what
- q: The graph of a polynomial has 3 turning points. What is the smallest degree it can have?
  a: "4, because degree n allows at most n − 1 turning points, so n − 1 must be at least 3"
  id: college-algebra/power-functions-and-polynomial-functions/quick/the-graph-of-a-polynomial-has
```
