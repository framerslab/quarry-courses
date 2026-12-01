---
id: fc7ab354-d66d-5260-a9a7-d29768d0f520
slug: overview
title: Power functions and polynomial functions
version: "1.0.0"
contentType: reference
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
  lessons:
  - power-functions
  - end-behavior-of-a-power-function
  - polynomial-vocabulary
  - end-behavior-of-a-polynomial-comes-from-its-leading-term
  - intercepts-of-a-polynomial
  - turning-points
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.3 Power Functions and Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-3-power-functions-and-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
---

# Power functions and polynomial functions

## The story

**The big picture.** Learn to read a polynomial formula and predict its graph. Start with a single power of x, then add powers together and read where the graph's two ends point, where it crosses the axes and where it turns. Use these skills to sort formulas, find where a graph crosses the axes and judge which graph shapes a formula can have.

**Power functions:** recognize a function of the form kx^{p} and use the number in front, k, and the power, p, to graph it.

**End behavior of a power function:** use the sign of k and whether p is even or odd to predict where both ends of the graph point.

**Polynomial vocabulary:** decide whether a formula is a polynomial and name its parts: terms, coefficients, degree and the leading term.

**End behavior of a polynomial:** use the leading term to predict both ends and check with a table.

**Intercepts of a polynomial:** find where the graph crosses the axes, by putting in x = 0 and by factoring.

**Turning points:** count the places where the graph changes direction and use the count to find the least possible degree.

## In picture-book words

```quarry-eli5
text: |-
  Picture a hiking trail drawn on graph paper, walked from left to right. The x-axis is sea level. The y-axis is a signpost standing where x is 0. In this unit the trail is the graph of a **polynomial**: a sum of pieces, each one a number times x raised to a whole-number power, such as x² − 2x − 3. One piece alone, such as 2x³, is a **power function**, the building block of every trail.

  First, step far back until the details vanish. All you can see is where the two ends of the trail head: up or down. That distant view is the **end behavior**, and one piece decides it: the **leading term**, the piece with the highest power of x. When the degree is 1 or more, a positive number in front of it sends the right end up, and a negative number sends it down. An even power makes the left end match the right end. An odd power makes the left end do the opposite.

  Then walk up close and mark three kinds of spots. The trail passes the signpost at the **y-intercept**, which you find by putting in 0 for x. It touches sea level at the **x-intercepts**, which you find by solving f(x) = 0, and factoring is the way in. Each hilltop and each bottom of a dip is a **turning point**. The highest power in the formula is the **degree**, and a trail of degree n, for n of 1 or more, has at most n − 1 turning points.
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
    - 8
    points:
    - - -1
      - 0
      - sea level (−1, 0)
    - - 3
      - 0
      - sea level (3, 0)
    - - 0
      - -3
      - signpost (0, −3)
    - - 1
      - -4
      - valley (1, −4)
  caption: 'This trail is y = x² − 2x − 3: both ends climb, it passes the signpost at (0, −3), touches sea level at (−1, 0) and (3, 0), and turns once, at the valley (1, −4).'
```

## The plan

```quarry-plan
know:
- 'A **power function** is f(x) = kx^{p}: one fixed nonzero number times x raised to one fixed power. Whole-number powers also make polynomials; negative and fractional powers need their own domain checks.'
- The names of a polynomial's parts. A term is one piece. A coefficient is the number that multiplies the power of x. The degree is the highest power of x with a coefficient other than 0, once like terms are combined; the zero polynomial has none. The leading term is the term with the highest power, wherever it sits in the line. The leading coefficient is the number in front of the leading term.
- The end behavior of a polynomial is the end behavior of its leading term. Far to the left and far to the right, the other terms do not change where the arms point.
- The two questions that set the arms of a polynomial of degree 1 or more. Is the leading coefficient positive or negative? Positive points the right arm up, negative points it down. Is the degree even or odd? Even makes the left arm match the right arm, odd makes it point the opposite way.
- 'The y-intercept is the point (0, f(0)): put in 0 for x. The x-intercepts are the points where f(x) = 0: set the polynomial equal to 0 and solve.'
- 'The zero product property: if A · B = 0, then A = 0 or B = 0. This is why factoring finds the x-intercepts.'
- 'A polynomial of degree n, n at least 1, has at most n − 1 turning points. The words at most matter: n − 1 is a ceiling, not a promise.'
rebuild:
- The four end behavior poses of a polynomial of degree 1 or more (both arms up, both arms down, left down with right up, left up with right down). Do not memorize the four rows. Ask the two questions, sign and then even or odd, and you have the pose in ten seconds.
- Why the leading term wins. Put a large input into x² + 100x. At x = 1000 the two pieces are 1,000,000 and 100,000, and the gap only grows as x grows. Close to x = 0 the smaller power can be ahead, far away it never is.
- 'The symmetry of a power function. Do not memorize it; rebuild it. For every x, (−x)^{p} = (−1)^{p} · x^{p}, so f(−x) = f(x) when p is even and f(−x) = −f(x) when p is odd. One pair of opposite inputs shows it: (−2)² = 4 and 2² = 4 give the same output, and an even power''s graph mirrors across the y-axis; (−2)³ = −8 and 2³ = 8 give opposite outputs, and an odd power''s graph looks the same after a half turn around (0, 0).'
- The basic shapes with no number in front. Even powers from 2 up, such as x², bend into a U, while x^{0} is the flat line y = 1. Odd powers such as x³ climb from the lower left, through (0, 0), to the upper right. Plot x = −2, −1, 0, 1, 2 to see either one again.
- Doubling the input of a power function. Doubling x makes x² four times as large, because (2x) · (2x) = 4x², and makes x³ eight times as large, because (2x) · (2x) · (2x) = 8x³.
- The y-intercept is the constant term. Put in x = 0 and every term that holds an x becomes 0, so only the term with no x is left.
- 'The backward turning point rule. Start from at most n − 1 turning points and add 1: a polynomial graph that is not a flat line, with t turning points, has a degree of at least t + 1. Three turning points means degree 4 or more.'
- Standard form. Sort the terms by power, highest first. You never need to memorize the order of a given polynomial, you rewrite it.
- 'Sorting functions: simplify, test the one-power form, then test whole-number exponents. The labels can overlap.'
- 'Building a polynomial: give each zero r a factor x − r, choose the leading sign from the right end, and check the given height at x = 0.'
- A graph with t turns requires degree at least t + 1. A curved flat crossing can rule out degree 1 even with no turns.
sheet:
- 'Power function: f(x) = kx^{p}, k ≠ 0, p fixed. Polynomial: every power of x is a whole number, after simplifying without changing the domain.'
- 'Standard form: f(x) = a_{n}x^{n} + ... + a_{2}x² + a_{1}x + a_{0}, with a_{n} ≠ 0. Degree: n. Leading term: a_{n}x^{n}. Leading coefficient: a_{n}. Constant term: a_{0}.'
- 'End behavior, n even and at least 2, a_{n} > 0: as x → −∞, f(x) → ∞, and as x → ∞, f(x) → ∞ (both arms up).'
- 'End behavior, n even and at least 2, a_{n} < 0: as x → −∞, f(x) → −∞, and as x → ∞, f(x) → −∞ (both arms down).'
- 'End behavior, n odd, a_{n} > 0: as x → −∞, f(x) → −∞, and as x → ∞, f(x) → ∞ (left arm down, right arm up).'
- 'End behavior, n odd, a_{n} < 0: as x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞ (left arm up, right arm down).'
- 'Symmetry of kx^{p}: p even gives f(−x) = f(x), a mirror across the y-axis. p odd gives f(−x) = −f(x), the same graph after a half turn around (0, 0).'
- 'y-intercept: (0, f(0)), and f(0) is the constant term. x-intercepts: (c, 0) for every real number c with f(c) = 0.'
- 'Zero product property: if A · B = 0, then A = 0 or B = 0.'
- 'Turning points: degree n, 1 or more, allows at most n − 1. A polynomial that is not constant, with t turning points, has degree at least t + 1.'
devices:
- 'Power function: think of a floor tile and a box. A square tile with side x covers x², and a cube-shaped box with side x holds x³.'
- 'Leading term: the tallest player in the team photo leads, wherever that player stands in the row. Look for the highest power, not the first position.'
- 'End behavior comes from the leading term: the fast runner wins the long race, whatever head start the others get.'
- 'The two arms, for degree 1 or more: the sign steers the right arm, positive up and negative down. Then **E**ven means **E**qual arms, and **O**dd means **O**pposite arms.'
- 'Intercepts: the letter in the name is the one you find, and the other letter is 0. For the y-intercept, x is 0. For the x-intercepts, y is 0.'
- 'Zero product property: a 0 answer needs a 0 factor.'
- 'Turning points: at most one fewer than the degree, for degree 1 or more. Anchor it to the U of x²: degree 2, one valley, 2 − 1 = 1.'
```

## Refreshers

```quarry-refresh
title: Exponents and powers of negative numbers
plain: 'An exponent is a counting instruction. The small raised number says how many copies of the base, the number underneath it, to multiply together: 2⁴ means 2 · 2 · 2 · 2 = 16. It does not mean 2 times 4. When the base is negative, write it in parentheses, (−2)⁴, so that every copy carries its minus sign. Now think of each minus sign as an about-face, a half turn on the spot. Two about-faces leave you facing forward again, so a pair of negatives makes a positive. With an even number of negative copies, every minus sign has a partner and the answer is positive. With an odd number, one is left over and the answer is negative.'
steps:
- 'The task ''find (−2)³'' asks for the number you get by multiplying three copies of −2: (−2) · (−2) · (−2). The exponent 3 counts the copies of the base −2.'
- 'Multiply the first two copies: (−2) · (−2) = 4, because a negative times a negative is a positive, like two about-faces.'
- 'Multiply by the last copy: 4 · (−2) = −8, because a positive times a negative is a negative. So (−2)³ = −8: one minus sign had no partner.'
- 'Write (−2)⁴ as four copies: (−2) · (−2) · (−2) · (−2). Pair them up: (−2) · (−2) = 4 and (−2) · (−2) = 4, because each pair of negatives is a positive.'
- 'Multiply the two pairs: 4 · 4 = 16. So (−2)⁴ = 16: every minus sign had a partner.'
- Compare −2⁴, written without parentheses. The exponent belongs only to the number it touches, the 2, so −2⁴ = −(2 · 2 · 2 · 2) = −16. The parentheses are what make the minus sign part of every copy.
why: 'Multiplying by −1 flips a number to the other side of 0 on the number line: 3 lands on −3, and a second flip brings it back to 3. Each copy of −2 is one flip and one doubling. After an even number of flips you are back on the positive side; after an odd number you are on the negative side. So the size of (−2)^{n} doubles at every step while its sign alternates: −2, 4, −8, 16. This is why an even power gives the same output for x and for −x, and an odd power keeps the sign of x.'
tryit:
- q: Find (−3)³ and (−3)⁴.
  a: |-
    (−3)³ = −27, because (−3) · (−3) = 9 and 9 · (−3) = −27: three minus signs, one without a partner
    (−3)⁴ = 81, because the four copies pair off into 9 · 9 = 81
  id: college-algebra/power-functions-and-polynomial-functions/refresh/exponents-and-powers-of-negative-numbers/try/find-3-3-and-3-4
- q: Decide the sign of (−1)⁷, then find −5² and (−5)².
  a: |-
    (−1)⁷ = −1, negative, because 7 is odd
    −5² = −25, because the square belongs only to the 5
    (−5)² = 25, because the parentheses make the whole −5 get squared
  id: college-algebra/power-functions-and-polynomial-functions/refresh/exponents-and-powers-of-negative-numbers/try/decide-the-sign-of-1-7-then
visual:
  kind: fntable
  params:
    in: "n"
    out: (−2)^{n}
    x:
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    "y":
    - -2
    - 4
    - -8
    - 16
    - -32
    - 64
    eval:
    - 3
    - 4
  caption: 'The highlighted columns under 3 and 4 hold −8 and 16. Along the whole output row the sign flips at every step: negative under the odd counts, positive under the even ones.'
counter:
- wrong: (−2)⁴ = −16, because the base is negative.
  why: Four negative copies pair off into two positives, (−2)(−2) = 4 and (−2)(−2) = 4, so no minus sign survives.
  right: (−2)⁴ = 16.
- wrong: −2⁴ = 16.
  why: 'Without parentheses the exponent touches only the 2, so the minus sign is not copied: −2⁴ = −(2 · 2 · 2 · 2).'
  right: −2⁴ = −16; only (−2)⁴ = 16.
- wrong: "2³ = 6."
  why: An exponent counts copies to multiply; it is not a multiplier. 2³ = 2 · 2 · 2.
  right: "2³ = 8, while 2 · 3 = 6."
tips:
- 'Count the minus signs: an even count gives a positive answer, an odd count gives a negative one.'
- On a calculator, put the −2 in parentheses before raising it to a power. Many calculators read −2 to the fourth without parentheses as −(2⁴) and show −16.
- 'A positive base stays positive at every power: 2⁵ = 32. Only a negative base can flip.'
- 'A plain number such as 7 is treated as 7x⁰, power 0, because any nonzero number to the power 0 is 1. Follow the pattern down: 2³ = 8, 2² = 4, 2¹ = 2, and halving once more gives 2⁰ = 1.'
remind:
- skill: Sign rules for multiplying
  text: 'Same signs give a positive, different signs give a negative: (−3) · (−4) = 12 and (−3) · 4 = −12.'
id: college-algebra/power-functions-and-polynomial-functions/refresh/exponents-and-powers-of-negative-numbers
```

```quarry-refresh
title: Reading an intercept from a formula
plain: 'An intercept is a spot where a graph meets an axis. Picture the axes as two roads on a map that cross at the origin, the point (0, 0): the x-axis runs east and west, the y-axis runs north and south. On a graph, east-west position is the input x and north-south position is the height, the output. Every spot on the north-south road has east-west position 0, so a graph meets the y-axis where x = 0. Every spot on the east-west road has north-south position 0, so a graph meets the x-axis where the output is 0. The rule is a swap: to land on one axis, set the other letter to 0.'
steps:
- 'The task ''find the y-intercept'' asks where the graph of f(x) = x² − 4 meets the y-axis. Every point there has x = 0, so put 0 in for x: f(0) = 0² − 4 = 0 − 4 = −4.'
- 'Write the answer as a point with x first: (0, −4), the spot 4 units below the origin.'
- 'The task ''find the x-intercepts'' asks where the graph meets the x-axis. Every point there has height 0, so set the output to 0: x² − 4 = 0. This step finds every input whose output is 0.'
- 'Add 4 to both sides: x² = 4, because doing the same thing to both sides keeps them equal.'
- 'Ask which numbers square to 4: 2 · 2 = 4 and (−2) · (−2) = 4, so x = 2 or x = −2. The negative one counts too, since an even power of a negative number is positive.'
- 'Plug each back in to confirm: f(2) = 2² − 4 = 4 − 4 = 0 and f(−2) = (−2)² − 4 = 4 − 4 = 0. So the x-intercepts are (2, 0) and (−2, 0).'
why: 'Each axis is a line on which one coordinate stays 0. The y-axis is every point (0, y): you have not moved left or right. The x-axis is every point (x, 0): you are at height 0. A point lies on the graph exactly when its height equals the output, y = f(x). Put the two facts together: on the y-axis x = 0, so the height there is f(0); on the x-axis the height is 0, so f(x) = 0. One input gives only one output, which is why a function has at most one y-intercept.'
tryit:
- q: Find the y-intercept and the x-intercept of g(x) = 3x − 12.
  a: |-
    y-intercept (0, −12), because g(0) = 3 · 0 − 12 = −12
    x-intercept (4, 0), because 3x − 12 = 0 gives 3x = 12, so x = 4
  id: college-algebra/power-functions-and-polynomial-functions/refresh/reading-an-intercept-from-a-formula/try/find-the-y-intercept-and-the-x-intercept
- q: Find the y-intercept and the x-intercepts of h(x) = x² − 25.
  a: |-
    y-intercept (0, −25), because h(0) = 0 − 25 = −25
    x-intercepts (5, 0) and (−5, 0), because x² = 25 and both 5 · 5 and (−5) · (−5) equal 25
  id: college-algebra/power-functions-and-polynomial-functions/refresh/reading-an-intercept-from-a-formula/try/find-the-y-intercept-and-the-x-intercepts
visual:
  kind: graph
  params:
    fn: square
    k: -4
    xr:
    - -4
    - 4
    yr:
    - -5
    - 6
    points:
    - - 0
      - -4
      - (0, −4)
    - - -2
      - 0
      - (−2, 0)
    - - 2
      - 0
      - (2, 0)
  caption: The graph of f(x) = x² − 4 meets the y-axis once, at (0, −4), and the x-axis twice, at (−2, 0) and (2, 0).
counter:
- wrong: The x-intercept of g(x) = 3x − 12 is (0, 4).
  why: On the x-axis the height is 0, so the 0 belongs in the second spot; the first spot holds the x value.
  right: (4, 0).
- wrong: For f(x) = x² − 4, the only x-intercept is at x = 2.
  why: (−2)² = 4 as well, so −2 also gives output 0.
  right: 'x = 2 or x = −2: the points (2, 0) and (−2, 0).'
- wrong: Finding the y-intercept by setting f(x) = 0.
  why: f(x) = 0 finds where the height is 0, which is the x-axis, not the y-axis.
  right: 'y-intercept: put x = 0. x-intercepts: set f(x) = 0.'
tips:
- 'Memory cue: to land on one axis, set the other letter to 0. On the y-axis, x = 0; on the x-axis, y = 0.'
- 'For a polynomial the y-intercept is the plain number term: in 2x³ + 5x − 7, every term with x becomes 0 at x = 0, so f(0) = −7.'
- Check each x-intercept by plugging it back in; the output must come out exactly 0.
remind:
- skill: Solving a linear equation
  text: 'Undo the steps in reverse order: 3x − 12 = 0, add 12 to both sides to get 3x = 12, then divide both sides by 3 to get x = 4.'
- skill: Order of operations
  text: 'Powers come before subtraction: 0² − 4 = 0 − 4 = −4.'
id: college-algebra/power-functions-and-polynomial-functions/refresh/reading-an-intercept-from-a-formula
```

```quarry-refresh
title: Arrow notation
plain: 'The arrow → is read ''goes to''. The symbol ∞, infinity, is not a number: it stands for ''bigger than any number you can name''. So x → ∞ says x keeps growing, past 10, 100, 1000 and on without end, and x → −∞ says x heads far to the left, past −10, −100, −1000. Picture an elevator in a building with no top floor: ''goes to infinity'' means it passes every floor and never stops. To read a graph this way, walk along it to the far right or the far left and watch your height. If the height climbs past every floor, the output goes to ∞; if it sinks past every basement level, the output goes to −∞.'
steps:
- 'Read the question ''as x → ∞, what does f(x) do?'' as: walk right along the graph forever, and say whether your height climbs or sinks.'
- 'Walk right on the graph of f(x) = −2x + 1: the line falls. The numbers agree: f(10) = −19, f(100) = −199, f(1000) = −1999, because −2 times a big positive number is a big negative number.'
- 'The heights sink below any floor you name, so write: as x → ∞, f(x) → −∞. Read it aloud as ''as x goes to infinity, f of x goes to negative infinity''.'
- 'Now walk left, x → −∞: f(−10) = 21, f(−100) = 201, f(−1000) = 2001, because −2 times a big negative number is a big positive number.'
- 'The heights climb past any ceiling, so write: as x → −∞, f(x) → ∞.'
- 'Say the pair in arm words: the left arm points up and the right arm points down.'
why: 'The arrows are a convention, a shared shorthand chosen so one short line can say what a graph does far away without listing endless numbers. ∞ is never plugged in, because it is not a number; x → ∞ describes a process, x passing 10, 100, 1000 and every number after. Each statement pairs a direction for x with a direction for the height. A graph has two far ends, so you need two statements: the left end and the right end can go different ways, as this line shows.'
tryit:
- q: The graph of f(x) = 3x − 4 is a line that rises to the right. Find f(100) and f(−100), then write both arrow statements.
  a: |-
    f(100) = 296 and f(−100) = −304
    As x → ∞, f(x) → ∞, because the heights keep climbing to the right
    As x → −∞, f(x) → −∞, because the heights keep sinking to the left
  id: college-algebra/power-functions-and-polynomial-functions/refresh/arrow-notation/try/the-graph-of-f-x-3x
- q: For g(x) = x², find g(−100) and g(100), then write both arrow statements.
  a: |-
    g(−100) = 10,000 and g(100) = 10,000
    As x → −∞, g(x) → ∞
    As x → ∞, g(x) → ∞: both arms point up, because an even power of a big negative number is a big positive number
  id: college-algebra/power-functions-and-polynomial-functions/refresh/arrow-notation/try/for-g-x-x2-find-g-100
visual:
  kind: graph
  params:
    fn: line
    m: -2
    c: 1
    xr:
    - -5
    - 5
    yr:
    - -10
    - 10
  caption: 'Walk right and the line falls forever: as x → ∞, f(x) → −∞. Walk left and it rises forever: as x → −∞, f(x) → ∞.'
counter:
- wrong: Reading as x → ∞, f(x) → −∞ as f(∞) = −∞.
  why: ∞ is not a number, so it cannot be plugged in; the arrows describe a trend, the heights sinking as x grows.
  right: 'Say: as x grows without end, f(x) sinks without end.'
- wrong: For f(x) = −2x + 1, writing as x → −∞, f(x) → −∞ because both sides have a minus sign.
  why: 'Walking left, x is a big negative number, and −2 times a big negative number is a big positive number: f(−100) = 201.'
  right: As x → −∞, f(x) → ∞.
- wrong: 'Mixing up the two arrows: reading x → −∞ as ''the graph goes down''.'
  why: The arrow after x tells which way you walk, left (−∞) or right (∞). The arrow after f(x) tells whether the height goes up (∞) or down (−∞).
  right: x → −∞ means walk left; f(x) → −∞ means the height sinks.
tips:
- x → ∞ is about the right end of the graph and x → −∞ about the left end; the arrow after f(x) says up (∞) or down (−∞).
- 'Check with one big input, such as 1000 or −1000: the sign of the output should agree with the arm you found. If it does not, the input may not be far enough out yet.'
- 'Arm words and arrows say the same thing: left arm up means as x → −∞, f(x) → ∞.'
remind:
- skill: Multiplying signed numbers
  text: 'A negative times a negative is a positive: −2 · (−100) = 200.'
- skill: Evaluating a function
  text: 'f(10) means put 10 in for x: for f(x) = −2x + 1, f(10) = −20 + 1 = −19.'
id: college-algebra/power-functions-and-polynomial-functions/refresh/arrow-notation
```

## Vocabulary

```quarry-vocab
- term: power function
  plain: 'One fixed nonzero number times x raised to a fixed power, with nothing added: f(x) = kx^{p}. The power can be whole, negative or fractional.'
  like: 'Like the area of a square, s², or the volume of a cube, s³: one length used as every factor.'
  example: f(x) = 2x³ is a power function with k = 2 and p = 3. f(x) = 2x³ + 1 is not, because 1 is added on.
  visual:
    kind: graph
    params:
      fn: cube
      a: 2
      xr:
      - -2.5
      - 2.5
      yr:
      - -10
      - 10
    caption: 'The power function f(x) = 2x³: one number, 2, times x³. Its left arm points down and its right arm points up.'
  id: college-algebra/power-functions-and-polynomial-functions/term/power-function
- term: polynomial
  plain: A function built by adding or subtracting pieces, each a number times x to a whole-number power. Simplified without changing where it is defined, it has no x in the bottom of a fraction, under a root, or up in an exponent.
  like: 'Like a shopping receipt: several lines, each an amount of one item, all added into one total.'
  example: f(x) = x² − 2x − 3 is a polynomial. g(x) = [[1|x]] + 2 is not, because x sits in the bottom of a fraction.
  visual:
    kind: graph
    params:
      fn: square
      h: 1
      k: -4
      xr:
      - -3
      - 5
      yr:
      - -5
      - 6
    caption: 'The polynomial f(x) = x² − 2x − 3 draws one smooth, unbroken curve: no gaps, no jumps and no sharp corners.'
  id: college-algebra/power-functions-and-polynomial-functions/term/polynomial
- term: term
  plain: One piece of a polynomial, cut off from the others at each plus or minus sign. The sign in front stays with its piece.
  like: 'Like one line on a receipt: a single item with its amount, and a discount line keeps its minus sign.'
  example: "4x³ − 2x + 7 has three terms: 4x³, −2x and 7."
  visual:
    kind: note
    params:
      lines:
      - "4x³ − 2x + 7"
      - 'first term: 4x³'
      - 'second term: −2x'
      - 'third term: 7'
      - the minus sign stays with the 2x
    caption: Cut at each plus or minus sign, and keep each sign with the piece after it.
  id: college-algebra/power-functions-and-polynomial-functions/term/term
- term: coefficient
  plain: The number multiplying the x part of a term, sign included. In −5x² the coefficient is −5. When no number is written, it is 1, so x³ has coefficient 1.
  like: 'Like the 3 in 3 apples: it says how many of that item you have.'
  example: In 6x⁴ − x³ + 2, the coefficient of x⁴ is 6 and the coefficient of x³ is −1.
  visual:
    kind: note
    params:
      lines:
      - '−5x²: coefficient −5'
      - 'x³: coefficient 1, an unwritten 1'
      - '−x: coefficient −1'
      - '[[1|2]]x⁴: coefficient [[1|2]]'
    caption: The coefficient is the number in front, sign included; an empty spot means 1.
  id: college-algebra/power-functions-and-polynomial-functions/term/coefficient
- term: degree
  plain: The highest power of x in a polynomial once it is multiplied out and like terms are combined, counting only terms whose coefficient is not 0. The zero polynomial has no degree. It is not the number of terms, nor the biggest coefficient. A plain number counts as power 0.
  like: 'Like the tallest building on a skyline: it is the one you notice from far away.'
  example: "6x⁵ − x² + 1 has degree 5: its powers are 5, 2 and 0, and 5 is the highest."
  visual:
    kind: note
    params:
      lines:
      - "6x⁵ − x² + 1"
      - 'powers: 5, 2 and 0'
      - 'highest power: 5'
      - 'degree: 5'
    caption: Write the power on each term and keep the largest; the number of terms does not matter.
  id: college-algebra/power-functions-and-polynomial-functions/term/degree
- term: leading term
  plain: The term with the highest power of x, sign and coefficient included. It need not be written first. When x is far from 0, it outweighs all the other terms.
  like: 'Like the loudest instrument in a band: up close you hear everyone, from far away only the drums.'
  example: In 3 + 2x − 7x⁴, the leading term is −7x⁴, even though 3 is written first.
  visual:
    kind: note
    params:
      lines:
      - "3 + 2x − 7x⁴"
      - 'powers: 0, 1 and 4'
      - 'highest power: 4'
      - 'leading term: −7x⁴'
    caption: Hunt for the highest power wherever it sits, and keep its sign and coefficient with it.
  id: college-algebra/power-functions-and-polynomial-functions/term/leading-term
- term: leading coefficient
  plain: The coefficient of the leading term, its sign included. Together with the degree, it decides where the graph's two ends point. In 3 + 2x − 7x⁴ it is −7.
  like: 'Like the sign on the biggest entry in a bank statement: it decides whether the balance heads up or down.'
  example: In 3 + 2x − 7x⁴ the leading coefficient is −7; in x⁵ − 4x it is 1.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      xr:
      - -3
      - 3
      yr:
      - -6
      - 6
      compare:
        fn: square
        a: 1
    caption: The dashed y = x² has leading coefficient 1 and both arms up; the solid y = −x² has leading coefficient −1 and both arms down.
  id: college-algebra/power-functions-and-polynomial-functions/term/leading-coefficient
- term: end behavior
  plain: What a graph does far to the left and far to the right. For a polynomial of degree 1 or more, each arm heads up forever or down forever.
  like: Like asking where two roads lead once they leave town, ignoring every bend inside the town.
  example: 'For f(x) = −x³: as x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞. Left arm up, right arm down.'
  visual:
    kind: graph
    params:
      fn: cube
      a: -1
      xr:
      - -2.5
      - 2.5
      yr:
      - -8
      - 8
    caption: 'The graph of f(x) = −x³: the left arm heads up and the right arm heads down, whatever happens near the middle.'
  id: college-algebra/power-functions-and-polynomial-functions/term/end-behavior
- term: turning point
  plain: 'A spot where the graph, read left to right, switches between rising and falling: a hilltop or a valley floor. A polynomial of degree n, n at least 1, has at most n − 1.'
  like: Like the crest of a hill on a hiking trail, where climbing turns into walking downhill.
  example: 'y = −x² + 4 has one turning point, the hilltop at (0, 4). y = x³ has none: it rises the whole way.'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      k: 4
      xr:
      - -3
      - 3
      yr:
      - -5
      - 5
      marks:
      - vertex
    caption: 'The hilltop at (0, 4) is a turning point: reading left to right, the graph stops rising and starts falling there.'
  id: college-algebra/power-functions-and-polynomial-functions/term/turning-point
```
