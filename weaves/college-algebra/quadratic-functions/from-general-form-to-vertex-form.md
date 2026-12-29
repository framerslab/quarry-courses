---
id: "88fcffb5-2f07-5760-9566-974764eb8e7b"
slug: from-general-form-to-vertex-form
title: From general form to vertex form
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# From general form to vertex form

## In plain words

**The big picture:** You will rewrite a quadratic so its vertex is visible. Completing the square keeps every output the same. This uses the vertex form from the last lesson. Next, the vertex will tell you which outputs are possible.

A suitcase can hold the same clothes in two arrangements. General form, ax² + bx + c, shows the coefficients. Vertex form, a(x − h)² + k, puts the turning point in view. Completing the square rearranges the same function without changing its outputs.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 2
  h: 3
  k: -5
  xr:
  - -1
  - 7
  yr:
  - -6
  - 14
  marks:
  - vertex
  points:
  - - 0
    - 13
    - (0, 13)
  - - 3
    - -5
    - (3, −5)
  - - 6
    - 13
    - (6, 13)
caption: The graph of f(x) = 2x² − 12x + 13 turns at (3, −5), the vertex that the vertex form 2(x − 3)² − 5 shows on sight.
```

![The graph of y = 2(x − 3)² − 5 for x from −1 to 7, with the vertex marked.](./assets/diagrams/from-general-form-to-vertex-form-picture-1.svg)

## Why it works

Adding a number and subtracting it right away changes nothing, so the function stays the same while its look on the page changes. Factor a out of the first two terms: a(x² + [[b|a]]x) + c. Half of [[b|a]] is [[b|2a]], and its square is [[b²|4a²]]. Add and subtract that square inside the parentheses. The first three terms fold into (x + [[b|2a]])². The subtracted square leaves the parentheses multiplied by a, as −[[b²|4a]]. The result is a(x + [[b|2a]])² + c − [[b²|4a]]. Matching it to a(x − h)² + k gives h = −[[b|2a]].

## The rule

General form: f(x) = ax² + bx + c, with a ≠ 0. Completing the square turns it into f(x) = a(x + [[b|2a]])² + c − [[b²|4a]]. So the vertex (h, k) has h = −[[b|2a]] and k = f(h). The number a is the same in both forms.

## How to do it

1. Use the completing-the-square rule on f(x) = 2x² − 12x + 13. Factor 2 from the two x terms to get 2(x² − 6x) + 13. Completing the square needs a bare x² inside the parentheses; the 13 stays outside.
2. Find the missing term: half of −6 is −3, and (−3)² = 9. Since (x − 3)² = x² − 6x + 9, adding 9 completes the square.
3. Preserve the value by adding and subtracting the same number: 2(x² − 6x + 9 − 9) + 13. The added 9 and subtracted 9 cancel.
4. Rewrite the square and distribute the outside 2: 2(x − 3)² − 18 + 13. The subtracted 9 becomes −18 because it was inside the factor of 2.
5. Combine −18 + 13 = −5 to get 2(x − 3)² − 5. By the vertex form rule, h = 3 and k = −5, so the vertex is (3, −5).
6. Check by expanding: 2(x − 3)² − 5 = 2(x² − 6x + 9) − 5 = 2x² − 12x + 13. The original formula is recovered. The shortcut also gives h = [[−(−12)|2 × 2]] = 3 and k = f(3) = −5.

## Table

```quarry-table
head:
- Step
- 'With numbers: 2x² − 12x + 13'
- 'With letters: ax² + bx + c'
rows:
- - Factor a out of the first two terms
  - "2(x² − 6x) + 13"
  - a(x² + [[b|a]]x) + c
- - Half of the number on x
  - −3
  - '[[b|2a]]'
- - The square of that half
  - "9"
  - '[[b²|4a²]]'
- - Add and subtract the square inside
  - "2(x² − 6x + 9 − 9) + 13"
  - a(x² + [[b|a]]x + [[b²|4a²]] − [[b²|4a²]]) + c
- - Fold the square, move the leftover out times a
  - "2(x − 3)² − 18 + 13"
  - a(x + [[b|2a]])² − [[b²|4a]] + c
- - Read h
  - h = 3
  - h = −[[b|2a]]
- - Read k
  - k = −5
  - k = c − [[b²|4a]]
```

## Worked example

```quarry-example
title: Completing the square with a number in front
q: Rewrite f(x) = 2x² − 12x + 13 in vertex form and name the vertex.
steps:
- do: Read a = 2, b = −12, c = 13.
  because: The signs belong to the numbers. The x term is −12x, so b is −12.
- do: 'Factor 2 out of the first two terms only: f(x) = 2(x² − 6x) + 13.'
  because: Completing the square needs a bare x² inside the parentheses. 2x² ÷ 2 = x² and −12x ÷ 2 = −6x. The 13 stays outside.
- do: 'Take half of −6, which is −3, and square it: (−3)² = 9.'
  because: (x − 3)² expands to x² − 6x + 9, so 9 is the piece that x² − 6x is missing.
- do: 'Add and subtract 9 inside the parentheses: f(x) = 2(x² − 6x + 9 − 9) + 13.'
  because: Adding 9 and subtracting 9 together add 0, so the function is unchanged.
- do: 'Fold the first three terms into a square and move the −9 out, multiplied by 2: f(x) = 2(x − 3)² − 18 + 13.'
  because: x² − 6x + 9 = (x − 3)². The −9 sat inside parentheses that are multiplied by 2, so it leaves as 2 × (−9) = −18.
- do: 'Combine the plain numbers: −18 + 13 = −5. So f(x) = 2(x − 3)² − 5.'
  because: Start at −18 on the number line and move up 13. You land on −5.
- do: 'Read the vertex: h = 3 and k = −5.'
  because: The pattern is a(x − h)² + k. Here x − 3 shows h = 3, and the number added at the end is k = −5.
a: |-
  f(x) = 2(x − 3)² − 5
  Vertex: (3, −5)
check: 'Second way, the formula: h = −[[b|2a]] = −[[−12|2·2]] = [[12|4]] = 3. Then k = f(3) = 2(3)² − 12(3) + 13 = 18 − 36 + 13 = −5. Same vertex. One more look: at x = 0 the general form gives 13, and the vertex form gives 2(−3)² − 5 = 18 − 5 = 13.'
visual:
  kind: area
  params:
    rows:
    - x
    - −3
    cols:
    - x
    - −3
    cells:
    - - x²
      - −3x
    - - −3x
      - "9"
  caption: This grid multiplies (x − 3) by itself; the −3 labels and the −3x pieces are signed terms, not lengths. The x² and the two −3x pieces make x² − 6x. The corner, 9, is the piece that is added and then taken away.
id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/example
asks: Rewrite the same function so its vertex is visible.
plan: Factor out the leading coefficient, complete the square inside, then combine constants and read the vertex.
```

## The trap

Wrong: move the subtracted square outside unchanged. Right: multiply it by a as it leaves the bracket.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw x² + 4x as a square, x by x, with two strips beside it, each x long and 2 wide. Together they almost make a bigger square with side x + 2. One corner is missing: a 2 by 2 piece with area 4. Add the corner and you have (x + 2)². Take the 4 away again so nothing has changed: x² + 4x = (x + 2)² − 4. The side of the corner is always half the number on x.'
  visual:
    kind: area
    params:
      rows:
      - x
      - "2"
      cols:
      - x
      - "2"
      cells:
      - - x²
        - "2x"
      - - "2x"
        - "4"
    caption: The square x² and the two strips 2x make x² + 4x. The corner 4 completes the big square with side x + 2.
- label: As a story
  text: You are 9 short of finishing a square, so you borrow 9 and pay it back in the same breath. Your balance has not changed, but now the square is finished. When a number a stands in front of the parentheses, the loan happened inside, where everything counts a times. So the payback that leaves the parentheses is a times as large. In 2(x² − 6x + 9 − 9), the −9 leaves as −18.
- label: With small numbers
  text: 'Take f(x) = 2x² − 12x + 13. At x = 0 the output is 13. The output is 13 again wherever 2x² − 12x = 0. Factor: 2x(x − 6) = 0, so x = 0 or x = 6. Two points at the same height sit as mirror images across the axis of symmetry, so the axis is halfway between them: halfway between 0 and 6 is 3. In letters the two points are x = 0 and x = −[[b|a]], and halfway between them is −[[b|2a]]. When b = 0 the two are one point, x = 0, and the axis is x = 0, which is −[[b|2a]].'
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: 3
      k: -5
      xr:
      - -1
      - 7
      yr:
      - -6
      - 14
      marks:
      - vertex
      points:
      - - 0
        - 13
        - (0, 13)
      - - 6
        - 13
        - (6, 13)
      - - 3
        - -5
        - (3, −5)
      hlines:
      - 13
    caption: The points (0, 13) and (6, 13) are at the same height, and the vertex sits halfway between them at x = 3.
- label: Why it must be true
  text: 'Expand the vertex form and compare it to the general form. (x − h)² = x² − 2hx + h², so a(x − h)² + k = ax² − 2ahx + ah² + k. For this to equal ax² + bx + c, the x terms must match: −2ah = b. Divide both sides by −2a to get h = −[[b|2a]]. The plain numbers must match too: ah² + k = c, so k = c − ah². With a = 2, b = −12, c = 13: h = 3 and k = 13 − 2(9) = −5.'
- label: As a rule of thumb
  text: 'Opposite of b, over twice a. That is the x-value of the vertex. Then put that x back into the function to get the y-value. For f(x) = 2x² − 12x + 13: the opposite of −12 is 12, twice a is 4, and 12 ÷ 4 = 3. Then f(3) = 18 − 36 + 13 = −5. The vertex is (3, −5), found without completing the square.'
```

## Ways to say and write it

```quarry-forms
words: 'Say the general form as: f of x equals a x squared, plus b x, plus c. Say the vertex formula as: h equals negative b over two a.'
sentence: The general form of a quadratic function lists an x² term, an x term and a plain number. Completing the square rewrites it as a times a square plus a number, which is the vertex form, and the vertex sits at x equal to the opposite of b divided by twice a.
math:
- f(x) = ax² + bx + c, a ≠ 0
- f(x) = a(x − h)² + k
- h = −[[b|2a]]
- k = f(h) = c − [[b²|4a]]
- ax² + bx + c = a(x + [[b|2a]])² + c − [[b²|4a]]
analogy: 'One suitcase packed two ways: the same contents, but in the second packing the thing you need, the vertex, is on top.'
visual:
  kind: note
  params:
    lines:
    - 'General form: f(x) = ax² + bx + c'
    - 'Vertex form: f(x) = a(x − h)² + k'
    - h = −[[b|2a]]
    - k = f(h)
    - Same a in both forms
  caption: Two ways to write one quadratic function, and the two facts that carry you from the first to the second.
```

## Going further

```quarry-parts
- title: Complete a square
  plain: 'What it asks: Rewrite a quadratic without changing its value.'
  strategy:
    title: The plan
    steps:
    - Read a, b and c with their signs.
    - Factor a out of the first two terms; leave c outside.
    - Halve the coefficient of x inside, then square that half.
    - Add and subtract that square inside the bracket.
    - Rewrite the perfect square, then multiply the remaining inside constant by a.
    - Combine constants, read (h, k), and expand to check.
  tips:
  - 'Wrong: halve b before factoring out a. Right: halve the coefficient inside the bracket.'
  - 'Trick: a stays the same in both forms.'
  visual:
    kind: area
    params:
      rows:
      - x
      - −3
      cols:
      - x
      - −3
      cells:
      - - x²
        - −3x
      - - −3x
        - "9"
    caption: This grid multiplies (x − 3) by itself; the −3 labels and the −3x pieces are signed terms, not lengths. The x² and the two −3x pieces make x² − 6x. The corner, 9, is the piece that is added and then taken away.
- title: Find only the vertex
  plain: 'What it asks: Use the coefficients when the question asks for the turning point.'
  strategy:
    title: The plan
    steps:
    - Read a and b, including their signs.
    - Compute h as negative b divided by twice a.
    - Substitute h into the original function to find k.
    - Write (h, k); use the same a to form a(x − h)² + k if requested.
    - Expand the vertex form to check the original coefficients.
  tips:
  - 'Wrong: give h as the maximum or minimum value. Right: that value is k = f(h).'
  - 'Trick: when only the vertex is needed, this route avoids completing the square.'
  visual:
    kind: graph
    params:
      fn: square
      a: 2
      h: 3
      k: -5
      xr:
      - -1
      - 7
      yr:
      - -6
      - 14
      marks:
      - vertex
      points:
      - - 0
        - 13
        - (0, 13)
      - - 3
        - -5
        - (3, −5)
      - - 6
        - 13
        - (6, 13)
    caption: The graph of f(x) = 2x² − 12x + 13 turns at (3, −5), the vertex that the vertex form 2(x − 3)² − 5 shows on sight.
```

## Common mistakes

```quarry-counter
- wrong: "2(x² − 6x + 9 − 9) + 13 becomes 2(x − 3)² − 9 + 13 = 2(x − 3)² + 4."
  why: 'The −9 was inside parentheses multiplied by 2, so it is worth −18, not −9. Test x = 3: the original gives 18 − 36 + 13 = −5, but the wrong form gives 4.'
  right: "2(x − 3)² − 18 + 13 = 2(x − 3)² − 5."
- wrong: For f(x) = 2x² − 12x + 13, h = [[−12|2·2]] = −3.
  why: 'The formula has its own minus sign in front: h = −[[b|2a]]. Since b is already −12, the opposite of b is +12.'
  right: h = −[[−12|4]] = [[12|4]] = 3.
- wrong: For f(x) = x² + 6x + 2, add 9 to finish the square and write (x + 3)² + 2.
  why: 'Adding 9 without subtracting it changes the function. Test x = 0: the original gives 2, but (0 + 3)² + 2 = 11.'
  right: x² + 6x + 9 − 9 + 2 = (x + 3)² − 7. At x = 0 this gives 9 − 7 = 2.
- wrong: For f(x) = 3x² + 12x + 7, half of 12 is 6, so start with 3(x + 6)².
  why: The halving happens after a is factored out. 3(x + 6)² expands to 3x² + 36x + 108, which has the wrong x term.
  right: 'Factor first: 3(x² + 4x) + 7. Half of 4 is 2, which leads to 3(x + 2)² − 5.'
- wrong: Use h = −[[b|2a]] on f(x) = 4x − 7.
  why: There is no x² term, so a = 0 and the formula would divide by 0. This is not a quadratic function. Its graph is a line, and a line has no vertex.
  right: The formula applies only when a ≠ 0, that is, when there is an x² term.
```

## Tips

- For the vertex alone, use h = −[[b|2a]] and k = f(h).
- The leading coefficient a stays the same in both forms.
- Check x = 0 in both forms. Expanding checks every coefficient.

## Reminders

```quarry-remind
- skill: Completing the square
  text: Half the number on x, then square it. x² + 6x = (x + 3)² − 9, because half of 6 is 3 and 3² = 9.
- skill: Factoring a number out
  text: 'Divide each term by the number and write it in front: 2x² − 12x = 2(x² − 6x). Distribute back to test it.'
- skill: Distributing
  text: 'A number in front of parentheses multiplies every term inside: 2(x² − 9) = 2x² − 18.'
- skill: Sign rules
  text: 'A negative times a negative is positive: (−2)(−9) = 18. A negative divided by a negative is positive: [[−6|−2]] = 3.'
- skill: Half of an odd number, and squaring a fraction
  text: 'Half of 5 is [[5|2]]. To square a fraction, square the top and the bottom: ([[5|2]])² = [[25|4]].'
- skill: Adding a whole number to a fraction
  text: 'Write the whole number with the same bottom: −[[25|4]] + 1 = −[[25|4]] + [[4|4]] = −[[21|4]].'
- skill: Expanding a square
  text: (x − 3)² means (x − 3)(x − 3) = x² − 6x + 9. It is not x² − 9 and not x² + 9.
- skill: Reading h from vertex form
  text: The form subtracts h. (x − 3)² gives h = 3. (x + 2)² is (x − (−2))², so h = −2.
- skill: Evaluating a function
  text: 'f(3) means put 3 wherever x is. Square before multiplying: 2(3)² = 2 × 9 = 18, not 6² = 36.'
- skill: A minus in front of a square
  text: −x² means −(x²). At x = 3 it is −9, not 9.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: no number in front, no constant'
  q: Rewrite f(x) = x² + 4x in vertex form and name the vertex.
  steps:
  - do: Read a = 1, b = 4, c = 0.
    because: The number in front of x² is 1, so nothing needs factoring out. There is no plain number, so c = 0.
  - do: 'Half of 4 is 2. Square it: 2² = 4.'
    because: (x + 2)² expands to x² + 4x + 4, so 4 is the piece that x² + 4x is missing.
  - do: 'Add and subtract 4: f(x) = x² + 4x + 4 − 4.'
    because: Adding 4 and taking 4 away leaves the function unchanged.
  - do: 'Fold the first three terms: f(x) = (x + 2)² − 4.'
    because: x² + 4x + 4 = (x + 2)(x + 2).
  - do: 'Read the vertex: (x + 2)² is (x − (−2))², so h = −2 and k = −4.'
    because: Vertex form subtracts h, so a plus sign inside the square means h is negative.
  a: |-
    f(x) = (x + 2)² − 4
    Vertex: (−2, −4)
  check: 'Formula: h = −[[4|2·1]] = −2, and f(−2) = (−2)² + 4(−2) = 4 − 8 = −4. Same vertex.'
  visual:
    kind: area
    params:
      rows:
      - x
      - "2"
      cols:
      - x
      - "2"
      cells:
      - - x²
        - "2x"
      - - "2x"
        - "4"
    caption: x² and the two 2x strips are the function. The corner 4 is added to finish the square and then subtracted.
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-1-no-number-in-front-no-constant
  asks: Convert general form to vertex form and name the vertex.
  plan: Factor out a, add and subtract the square of half the inside coefficient, then simplify and expand to check.
- title: 'Rung 2: a negative b and a constant'
  q: Rewrite f(x) = x² − 8x + 10 in vertex form and name the vertex.
  steps:
  - do: Read a = 1, b = −8, c = 10.
    because: The x term is −8x, so b carries the minus sign.
  - do: 'Half of −8 is −4. Square it: (−4)² = 16.'
    because: (x − 4)² expands to x² − 8x + 16, so 16 completes the square.
  - do: 'Add and subtract 16 right after the x term: f(x) = x² − 8x + 16 − 16 + 10.'
    because: The +16 and −16 cancel, so the function is unchanged. The 10 waits at the end.
  - do: 'Fold the first three terms: f(x) = (x − 4)² − 16 + 10.'
    because: x² − 8x + 16 = (x − 4)².
  - do: Combine −16 + 10 = −6. So f(x) = (x − 4)² − 6.
    because: Start at −16 and move up 10 to land on −6.
  - do: 'Read the vertex: h = 4, k = −6.'
    because: x − 4 shows h = 4, and the number at the end is k.
  a: |-
    f(x) = (x − 4)² − 6
    Vertex: (4, −6)
  check: 'Formula: h = −[[−8|2·1]] = [[8|2]] = 4, and f(4) = 16 − 32 + 10 = −6. Also at x = 0: the general form gives 10, and the vertex form gives (−4)² − 6 = 16 − 6 = 10.'
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-2-a-negative-b-and-a-constant
  asks: Convert general form to vertex form and name the vertex.
  plan: Factor out a, add and subtract the square of half the inside coefficient, then simplify and expand to check.
- title: 'Rung 3: an odd b, so fractions appear'
  q: Rewrite f(x) = x² + 5x + 1 in vertex form and name the vertex.
  steps:
  - do: Read a = 1, b = 5, c = 1.
    because: No factoring is needed because a = 1.
  - do: 'Half of 5 is [[5|2]]. Square it: ([[5|2]])² = [[25|4]].'
    because: 'Squaring a fraction squares the top and the bottom: 5² = 25 and 2² = 4. Keep the fraction exact, do not round.'
  - do: 'Add and subtract [[25|4]]: f(x) = x² + 5x + [[25|4]] − [[25|4]] + 1.'
    because: The two fractions cancel, so the function is unchanged.
  - do: 'Fold the first three terms: f(x) = (x + [[5|2]])² − [[25|4]] + 1.'
    because: x² + 5x + [[25|4]] = (x + [[5|2]])².
  - do: Combine −[[25|4]] + 1 = −[[25|4]] + [[4|4]] = −[[21|4]].
    because: To add a whole number to quarters, write 1 as [[4|4]]. Then −25 + 4 = −21 on top.
  - do: Write f(x) = (x + [[5|2]])² − [[21|4]] and read h = −[[5|2]], k = −[[21|4]].
    because: A plus sign inside the square means h is negative.
  a: |-
    f(x) = (x + [[5|2]])² − [[21|4]]
    Vertex: (−[[5|2]], −[[21|4]])
  check: 'Formula: h = −[[5|2·1]] = −[[5|2]]. Then f(−[[5|2]]) = [[25|4]] − [[25|2]] + 1 = [[25|4]] − [[50|4]] + [[4|4]] = −[[21|4]]. Same vertex.'
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-3-an-odd-b-so-fractions-appear
  asks: Convert general form to vertex form and name the vertex.
  plan: Factor out a, add and subtract the square of half the inside coefficient, then simplify and expand to check.
- title: 'Rung 4: a number in front of x²'
  q: Rewrite f(x) = 3x² + 12x + 7 in vertex form and name the vertex.
  steps:
  - do: Read a = 3, b = 12, c = 7.
    because: Now a is not 1, so one extra step is needed.
  - do: 'Factor 3 out of the first two terms only: f(x) = 3(x² + 4x) + 7.'
    because: "3x² ÷ 3 = x² and 12x ÷ 3 = 4x. The 7 stays outside."
  - do: 'Half of 4 is 2. Square it: 2² = 4.'
    because: Halve the number on x inside the parentheses, which is 4. Do not halve the original 12.
  - do: 'Add and subtract 4 inside: f(x) = 3(x² + 4x + 4 − 4) + 7.'
    because: Inside the parentheses, +4 − 4 adds 0.
  - do: 'Fold the square and move the −4 out times 3: f(x) = 3(x + 2)² − 12 + 7.'
    because: x² + 4x + 4 = (x + 2)², and 3 × (−4) = −12.
  - do: Combine −12 + 7 = −5. So f(x) = 3(x + 2)² − 5, and the vertex is (−2, −5).
    because: x + 2 is x − (−2), so h = −2. The number at the end is k.
  a: |-
    f(x) = 3(x + 2)² − 5
    Vertex: (−2, −5)
  check: 'Formula: h = −[[12|2·3]] = −[[12|6]] = −2. Then f(−2) = 3(4) + 12(−2) + 7 = 12 − 24 + 7 = −5. Same vertex.'
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-4-a-number-in-front-of-x2
  asks: Convert general form to vertex form and name the vertex.
  plan: Factor out a, add and subtract the square of half the inside coefficient, then simplify and expand to check.
- title: 'Rung 5: a negative in front'
  q: Rewrite f(x) = −x² + 6x − 4 in vertex form and name the vertex.
  steps:
  - do: Read a = −1, b = 6, c = −4.
    because: −x² means −1 times x², so a = −1.
  - do: 'Factor −1 out of the first two terms: f(x) = −(x² − 6x) − 4.'
    because: '−x² ÷ (−1) = x² and 6x ÷ (−1) = −6x. Distribute back to test it: −(x² − 6x) = −x² + 6x.'
  - do: 'Half of −6 is −3. Square it: (−3)² = 9.'
    because: (x − 3)² expands to x² − 6x + 9.
  - do: 'Add and subtract 9 inside: f(x) = −(x² − 6x + 9 − 9) − 4.'
    because: Inside the parentheses, +9 − 9 adds 0.
  - do: 'Fold the square and move the −9 out times −1: f(x) = −(x − 3)² + 9 − 4.'
    because: (−1) × (−9) = +9. A negative times a negative is positive.
  - do: Combine 9 − 4 = 5. So f(x) = −(x − 3)² + 5, and the vertex is (3, 5).
    because: x − 3 shows h = 3, and the number at the end is k = 5. Since a is negative, the parabola opens down.
  a: |-
    f(x) = −(x − 3)² + 5
    Vertex: (3, 5)
  check: 'Formula: h = −[[6|2·(−1)]] = [[−6|−2]] = 3. Then f(3) = −(3²) + 6(3) − 4 = −9 + 18 − 4 = 5. Same vertex.'
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-5-a-negative-in-front
  asks: Convert general form to vertex form and name the vertex.
  plan: Factor out a, add and subtract the square of half the inside coefficient, then simplify and expand to check.
- title: 'Rung 6: a negative in front and fractions'
  q: Rewrite f(x) = −2x² + 6x + 1 in vertex form and name the vertex.
  steps:
  - do: Read a = −2, b = 6, c = 1.
    because: Each number keeps its sign.
  - do: 'Factor −2 out of the first two terms: f(x) = −2(x² − 3x) + 1.'
    because: −2x² ÷ (−2) = x² and 6x ÷ (−2) = −3x.
  - do: 'Half of −3 is −[[3|2]]. Square it: (−[[3|2]])² = [[9|4]].'
    because: A negative squared is positive, and squaring a fraction squares top and bottom.
  - do: 'Add and subtract [[9|4]] inside: f(x) = −2(x² − 3x + [[9|4]] − [[9|4]]) + 1.'
    because: Inside the parentheses the two fractions add 0.
  - do: 'Fold the square and move −[[9|4]] out times −2: f(x) = −2(x − [[3|2]])² + [[9|2]] + 1.'
    because: (−2) × (−[[9|4]]) = [[18|4]] = [[9|2]]. A negative times a negative is positive.
  - do: Combine [[9|2]] + 1 = [[9|2]] + [[2|2]] = [[11|2]]. So f(x) = −2(x − [[3|2]])² + [[11|2]].
    because: Write 1 as [[2|2]] so both numbers are in halves.
  - do: 'Read the vertex: h = [[3|2]], k = [[11|2]].'
    because: x − [[3|2]] shows h, and the number at the end is k.
  a: |-
    f(x) = −2(x − [[3|2]])² + [[11|2]]
    Vertex: ([[3|2]], [[11|2]])
  check: 'Formula: h = −[[6|2·(−2)]] = [[−6|−4]] = [[3|2]]. Then f([[3|2]]) = −2([[9|4]]) + 6([[3|2]]) + 1 = −[[9|2]] + 9 + 1 = −[[9|2]] + [[20|2]] = [[11|2]]. Same vertex.'
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-6-a-negative-in-front-and-fractions
  asks: Convert general form to vertex form and name the vertex.
  plan: Factor out a, add and subtract the square of half the inside coefficient, then simplify and expand to check.
- title: 'Rung 7: the formula first, then the vertex form'
  q: For f(x) = [[1|2]]x² − 3x + 2, find the vertex with h = −[[b|2a]], then write the vertex form.
  steps:
  - do: Read a = [[1|2]], b = −3, c = 2.
    because: The formula needs a and b with their signs.
  - do: Compute h = −[[b|2a]] = −[[−3|2·[[1|2]]]] = [[3|1]] = 3.
    because: This finds the x-value of the vertex. The opposite of −3 is 3, and 2 × [[1|2]] = 1.
  - do: Compute k = f(3) = [[1|2]](3)² − 3(3) + 2 = [[9|2]] − 9 + 2 = [[9|2]] − 7 = [[9|2]] − [[14|2]] = −[[5|2]].
    because: The vertex is a point on the graph, so its y-value is the output when the input is 3. Write 7 as [[14|2]] to subtract in halves.
  - do: 'Write the vertex form: f(x) = [[1|2]](x − 3)² − [[5|2]].'
    because: The a is the same in both forms, and h and k go into their slots.
  a: |-
    Vertex: (3, −[[5|2]])
    f(x) = [[1|2]](x − 3)² − [[5|2]]
  check: 'Expand the answer: (x − 3)² = x² − 6x + 9. Multiply by [[1|2]]: [[1|2]]x² − 3x + [[9|2]]. Then [[9|2]] − [[5|2]] = [[4|2]] = 2. The result is [[1|2]]x² − 3x + 2, the function we started with.'
  id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/ladder/rung-7-the-formula-first-then-the-vertex-form
  asks: Find the vertex directly and use it to write vertex form.
  plan: Compute h as negative b divided by twice a. Evaluate f(h) for k and keep the original a.
```

## Flash cards

```quarry-flash
- id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/flash/general-form-and-vertex-form-are
  q: General form and vertex form are like one suitcase packed two ways. What stays the same, and what changes?
  a: |-
    The function stays the same, and so does the number a.
    Only the look changes: vertex form puts the vertex (h, k) on top.
- id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/flash/use-the-shortcut-to-find-the
  q: Use the shortcut to find the vertex of f(x) = 2x² − 12x + 13.
  a: |-
    h = −[[b|2a]] = −[[−12|4]] = 3
    k = f(3) = 18 − 36 + 13 = −5
    Vertex: (3, −5)
- id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/flash/in-2-x2-6x-9
  q: In 2(x² − 6x + 9 − 9) + 13, what does the −9 become when it leaves the parentheses?
  a: |-
    It becomes −18, not −9.
    Everything inside the parentheses is multiplied by 2, so it leaves as 2 × (−9). Times a on the way out.
- id: college-algebra/quadratic-functions/from-general-form-to-vertex-form/flash/a-vertex-form-reads-f-x
  q: A vertex form reads f(x) = (x + 4)² − 6. What is the vertex?
  a: |-
    (−4, −6).
    The form is a(x − h)² + k, so a plus sign inside the square means h is negative: x + 4 is x − (−4).
```
