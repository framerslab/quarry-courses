---
id: "814483ff-fb30-56d6-929c-537e1dc83994"
slug: what-a-zero-remainder-means
title: What a zero remainder means
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# What a zero remainder means

## In plain words

**The big picture.** Use division to decide whether an expression is a factor. A zero remainder means the divisor fits exactly. Build on the earlier division methods, then factor the quotient further. These factors prepare you to find zeros of polynomial functions in the next unit.

A factor makes an exact fit. Think of filling boxes with nothing left on the table. In polynomial division, a zero remainder means the divisor fits exactly: the dividend equals divisor × quotient. Those are two factors of the original polynomial. Look at the quotient next; it may split into smaller factors.

## Picture

```quarry-visual
kind: area
params:
  rows:
  - x − 4
  cols:
  - x² + 7x + 10
  cells:
  - - x³ + 3x² − 18x − 40
caption: Notice that a zero remainder means the divisor and the quotient are the two sides of a rectangle that the dividend fills exactly.
```

![Notice that a zero remainder means the divisor and the quotient are the two sides of a rectangle that the dividend fills exactly.](./assets/diagrams/what-a-zero-remainder-means-picture-1.svg)

## Why it works

The division identity is dividend = divisor × quotient + remainder. When the remainder is zero, only the product remains. That makes the divisor a factor. Conversely, a polynomial written as divisor × quotient divides with nothing left over. A nonzero remainder prevents that exact product.

## The rule

If a division gives remainder 0, the divisor is a factor of the dividend, and dividend = divisor × quotient. If the remainder is not 0, the divisor is not a factor. For a divisor x − c, with P(x) standing for the dividend and Q(x) for the quotient: remainder 0 means P(x) = (x − c) · Q(x).

## How to do it

1. Use the synthetic-division rule to test the proposed factor x − 4 of x³ + 3x² − 18x − 40. Put 4 in the box: x = 4 makes the divisor zero, since 4 − 4 = 0. Write the complete coefficient row 1, 3, −18, −40.
2. Use bring down, multiply, add: bring down 1, multiply 1 × 4 = 4, and add 3 + 4 = 7. This starts the quotient row one power below the cubic dividend.
3. Repeat multiply, add: 7 × 4 = 28 and −18 + 28 = 10; then 10 × 4 = 40 and −40 + 40 = 0. Using each newest bottom number gives the bottom row 1, 7, 10, 0.
4. Use the zero-remainder rule: the last entry is 0, so x − 4 is a factor. The other entries give quotient x² + 7x + 10. Write x³ + 3x² − 18x − 40 = (x − 4)(x² + 7x + 10) because the division identity has no leftover term.
5. Use the quadratic factoring rule: find two numbers whose product is 10 and whose sum is 7. They are 2 and 5, so x² + 7x + 10 = (x + 2)(x + 5). Keep the original divisor to get (x − 4)(x + 2)(x + 5); every factor is linear.
6. Check by multiplication: (x − 4)(x + 2) = x² − 2x − 8. Then (x² − 2x − 8)(x + 5) = x³ + 5x² − 2x² − 10x − 8x − 40 = x³ + 3x² − 18x − 40. This recovers every coefficient of the original polynomial.

## Table

```quarry-table
head:
- Division
- Remainder
- What it tells you
- How to write the dividend
rows:
- - "12 ÷ 3"
  - "0"
  - "3 is a factor of 12"
  - "12 = 3 × 4"
- - "14 ÷ 3"
  - "2"
  - "3 is not a factor of 14"
  - "14 = 3 × 4 + 2"
- - (x² + 2x − 15) ÷ (x − 3)
  - "0"
  - x − 3 is a factor
  - x² + 2x − 15 = (x − 3)(x + 5)
- - (x² + 2x − 13) ÷ (x − 3)
  - "2"
  - x − 3 is not a factor
  - x² + 2x − 13 = (x − 3)(x + 5) + 2
```

## Worked example

```quarry-example
title: Show a factor, then factor completely
q: Show that x − 4 is a factor of x³ + 3x² − 18x − 40. Then factor x³ + 3x² − 18x − 40 completely.
steps:
- do: 'Say what the question asks. Show that x − 4 is a factor means: divide by x − 4 and get remainder 0. Factor completely means: write the polynomial as a product of pieces that cannot be split again.'
  because: 'Knowing the target tells you when to stop: a remainder of 0 for the first part, no more splitting for the second.'
- do: Choose the method and the number. The divisor x − 4 has the form x − c with c = 4, so use synthetic division with 4.
  because: 'Synthetic division is built for a divisor of the form x − c. The number 4 is the one that makes the divisor equal 0: 4 − 4 = 0.'
- do: 'Write the coefficients of the dividend in descending powers as the top row: 1, 3, −18, −40.'
  because: The dividend has an x³ term, an x² term, an x term and a constant, so no power is missing and no 0 is needed.
- do: 'Bring down the 1. Multiply 1 × 4 = 4, write it under the 3, and add: 3 + 4 = 7.'
  because: Each new bottom number is the top number plus 4 times the bottom number before it.
- do: 'Multiply 7 × 4 = 28, write it under the −18, and add: −18 + 28 = 10.'
  because: Same move, one column to the right.
- do: 'Multiply 10 × 4 = 40, write it under the −40, and add: −40 + 40 = 0. The bottom row is 1, 7, 10, 0.'
  because: The last number of the bottom row is the remainder, and here it is 0.
- do: 'Read the bottom row: the remainder is 0 and the quotient is x² + 7x + 10.'
  because: The numbers before the last one are the coefficients of the quotient, and the quotient starts one degree below the dividend, so x³ drops to x².
- do: 'Write the multiplication: x³ + 3x² − 18x − 40 = (x − 4)(x² + 7x + 10).'
  because: The division algorithm says dividend = divisor × quotient + remainder, and the remainder is 0. This shows x − 4 is a factor.
- do: Factor the quotient x² + 7x + 10. Look for two numbers that multiply to 10 and add to 7. They are 2 and 5, so x² + 7x + 10 = (x + 2)(x + 5).
  because: "2 × 5 = 10 and 2 + 5 = 7, which match the last number and the middle number of the quotient."
- do: 'Put every piece in one product: (x − 4)(x + 2)(x + 5).'
  because: The divisor stays in the answer because it is one of the factors. Each piece now has degree 1, so nothing can be split again.
a: |-
  x − 4 is a factor, because the remainder is 0.
  x³ + 3x² − 18x − 40 = (x − 4)(x + 2)(x + 5)
check: 'Multiply back. (x − 4)(x + 2) = x² + 2x − 4x − 8 = x² − 2x − 8. Then (x² − 2x − 8)(x + 5) = x³ + 5x² − 2x² − 10x − 8x − 40 = x³ + 3x² − 18x − 40, the original dividend. A number test agrees: at x = 1 the original is 1 + 3 − 18 − 40 = −54, and the factored form is (−3)(3)(6) = −54.'
visual:
  kind: note
  params:
    lines:
    - 'Dividing by x − 4: use c = 4'
    - 'Top row: 1   3   −18   −40'
    - 'Middle row: 4   28   40'
    - 'Bottom row: 1   7   10   0'
    - 'Quotient: x² + 7x + 10'
    - 'Remainder: 0, so x − 4 is a factor'
  caption: 'Notice the 0 at the end of the bottom row: it is the remainder, and it says x − 4 is a factor.'
id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/example
asks: Confirm the proposed factor and factor the whole polynomial.
plan: Divide by x − 4, check for remainder zero, then factor the quadratic quotient and multiply all factors back.
```

## The trap

Wrong: give only the factored quotient. Right: include the divisor too, so the product rebuilds the original polynomial.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw a rectangle whose area is the dividend. Make one side the divisor. If the remainder is 0, the other side is the quotient and the rectangle is filled exactly, with no extra strip hanging off the edge. Side times side equals area, so divisor × quotient = dividend.
  visual:
    kind: area
    params:
      rows:
      - x − 4
      cols:
      - x² + 7x + 10
      cells:
      - - x³ + 3x² − 18x − 40
    caption: Notice that the two sides, x − 4 and x² + 7x + 10, multiply to fill the whole area with nothing left over.
- label: With small numbers
  text: "12 ÷ 3 = 4 with remainder 0, so 12 = 3 × 4 and 3 is a factor of 12. 14 ÷ 3 = 4 with remainder 2, so 14 = 3 × 4 + 2. The extra + 2 is what stops 3 from being a factor of 14. A polynomial division reads the same way: remainder 0 means a clean multiplication, any other remainder means a multiplication plus an extra piece."
  visual:
    kind: area
    params:
      rows:
      - "3"
      cols:
      - "4"
      cells:
      - - "12"
    caption: Notice that 3 rows of 4 make exactly 12, which is why 3 is a factor of 12.
- label: As a story
  text: A baker packs rolls into bags of 6. If the last bag comes out full and the tray is empty, the number of rolls is 6 times the number of bags. If rolls are still on the tray, it is not. The rolls on the tray are the remainder. An empty tray is a remainder of 0, and it tells you the bag size is a factor of the total.
- label: Why it must be true
  text: 'Start from the division algorithm: dividend = divisor × quotient + remainder. Adding 0 changes nothing, so with remainder 0 the line reads dividend = divisor × quotient. A factor is one of the pieces in a multiplication. The divisor is one of the pieces in this multiplication. So the divisor is a factor.'
- label: As a rule of thumb
  text: In synthetic division, look at the last number of the bottom row before anything else. If it is 0, the divisor x − c is a factor, and the other numbers in the bottom row are the coefficients of the other factor. If it is anything else, x − c is not a factor.
```

## Ways to say and write it

```quarry-forms
words: 'Say: x minus c goes into the polynomial evenly. Or: x minus c divides it with nothing left over.'
sentence: The divisor is a factor of the dividend because the remainder of the division is zero.
math:
- dividend = divisor × quotient + 0
- dividend = divisor × quotient
- P(x) = (x − c) · Q(x)
- '[[P(x)|x − c]] = Q(x) for x ≠ c, with remainder 0'
analogy: "24 eggs fill 4 cartons of 6 with no egg left on the table, so 24 = 6 × 4."
visual:
  kind: note
  params:
    lines:
    - remainder = 0
    - dividend = divisor × quotient
    - the divisor is a **factor**
    - 'remainder ≠ 0: not a factor'
  caption: Notice that a remainder of 0 turns the division algorithm into a plain multiplication.
```

## Strategy

```quarry-strategy
title: 'What it asks: test a factor and finish factoring'
steps:
- Divide by the proposed factor, with zeros for missing powers.
- Check the remainder. If it is nonzero, the proposed factor fails.
- If it is zero, write the dividend as divisor × quotient.
- Factor each piece further where it factors, with integers unless the question says otherwise.
- Keep all factors, including the original divisor, and multiply back.
```

## Going further

```quarry-parts
- title: The graph gives a factor
  plain: An x-intercept is a point on the horizontal axis, where the output is zero. Think of that axis as sea level. If its input is c, then x − c is a factor. With a given quadratic factor and the cubic's leading coefficient, you can recover the remaining linear factor.
  visual:
    kind: graph
    params:
      fn: cube
      a: 2
      b: 1
      h: 0
      k: -128
      xr:
      - -2
      - 6
      yr:
      - -256
      - 256
      points:
      - - 4
        - 0
        - (4, 0)
      marks:
      - intercepts
    caption: The marked point lies on the horizontal axis, where the output is zero.
  facts:
  - 'Why: P(x) = (x − c)Q(x) + R gives P(c) = R. A point (c, 0) means remainder zero.'
  - Use this method when the given quadratic is nonzero at c. If it also vanishes there, this point alone does not determine the remaining factor.
  example:
    id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/parts/graph-factor/example
    title: Read a factor from a graph
    q: The graph shows a cubic with leading coefficient 2. One factor is x² + 4x + 16. Use the marked x-intercept to write the cubic in factored form.
    hints:
    - At an x-intercept the output is zero. An input c gives the factor x − c.
    - The leading coefficients of the factors must multiply to the given leading coefficient.
    visual:
      kind: graph
      params:
        fn: cube
        a: 2
        b: 1
        h: 0
        k: -128
        xr:
        - -2
        - 6
        yr:
        - -256
        - 256
        points:
        - - 4
          - 0
          - (4, 0)
        marks:
        - intercepts
      caption: The marked point lies on the horizontal axis, where the output is zero.
    steps:
    - do: Read the marked point (4, 0). The input is 4, so x − (4) is a factor.
      because: On the horizontal axis the output is zero. In P(c) = (c − c)Q(c) + R, only R remains, so R = 0.
    - do: The given quadratic x² + 4x + 16 starts with 1x². Multiplying it by x − 4 would start with 1x³. Multiply the product by 2 to obtain the required 2x³.
      because: The degrees 2 and 1 add to 3. The leading coefficients must multiply to the given cubic coefficient.
    - do: Write 2(x − 4)(x² + 4x + 16).
      because: Keep the given quadratic and the linear factor together, with the required multiplier.
    a: "2(x − 4)(x² + 4x + 16)\nExpanded check: 2x³ − 128\nThe factors may be written in any order."
    check: 'Expand the two polynomial factors: x³ + 4x² + 16x − 4x² − 16x − 64 = x³ − 64. Multiply by 2 to get 2x³ − 128. At x = 4 this gives 128 − 128 = 0. Dividing 2x³ − 128 by x − 4 gives bottom row 2, 8, 32, 0, so the quotient is 2(x² + 4x + 16).'
    asks: Find the missing linear factor and the multiplier for the cubic.
    plan: Read the marked x-intercept, pair its factor with the given quadratic, then match the leading coefficient.
  strategy:
    title: 'What it asks: write a cubic in factored form from its graph'
    steps:
    - Read c from the marked point (c, 0) on the horizontal axis.
    - Substitute c in the given quadratic. If it is zero, another fact is needed to determine the remaining factor.
    - Write x − c beside the given quadratic factor.
    - 'Match the leading coefficient: divide the cubic''s leading coefficient by the quadratic''s leading coefficient for the outside multiplier.'
    - Expand to check the degree, leading coefficient and marked intercept.
  counter:
  - wrong: Use x + c for an intercept at c, or use a nonzero y-intercept as a root.
    why: A factor x − c must become zero at the input c.
    right: Read the horizontal coordinate of a point whose output is zero, then write x − c.
  tips:
  - 'Trick: multiply the outside multiplier by the factors'' constant terms. The product is the graph''s y-intercept.'
```

## Common mistakes

```quarry-counter
- wrong: The remainder is 0, so the answer to the division is 0.
  why: The remainder is what is left over, not the result. 12 ÷ 3 has remainder 0, yet the result is 4, not 0.
  right: A remainder of 0 means the division came out even. The result is the quotient, and dividend = divisor × quotient.
- wrong: x³ + 3x² − 18x − 40 = (x + 2)(x + 5), because the quotient factors that way.
  why: (x + 2)(x + 5) multiplies out to x² + 7x + 10, a polynomial of degree 2. The original has degree 3. The divisor was dropped.
  right: x³ + 3x² − 18x − 40 = (x − 4)(x + 2)(x + 5), with the divisor kept as a factor.
- wrong: Dividing x³ − 4x² + x + 5 by x − 2 gives remainder −1, which is close to 0, so x − 2 is a factor.
  why: There is no close. A remainder of −1 means x³ − 4x² + x + 5 = (x − 2)(x² − 2x − 3) − 1, and the extra − 1 breaks the plain multiplication.
  right: x − 2 is not a factor. Only a remainder of exactly 0 counts.
- wrong: Synthetic division with the number 4 ended in 0, so x + 4 is a factor.
  why: The number used in synthetic division is c, and the divisor is x − c. Using 4 means the divisor was x − 4.
  right: x − 4 is the factor. Using −4 would test x + 4, since x + 4 = x − (−4).
- wrong: The quotient x² + x + 3 must factor, so write it as (x + 1)(x + 3).
  why: "1 × 3 = 3 is right, but 1 + 3 = 4, not 1. Multiplying out gives x² + 4x + 3, a different polynomial."
  right: 'x² + x + 3 does not factor with integers. Leave it: x³ + 2x − 3 = (x − 1)(x² + x + 3).'
- wrong: Stopping at (x − 4)(x² + 7x + 10) when the question says factor completely.
  why: The statement is true, but x² + 7x + 10 can still be split, so the factoring is not finished.
  right: 'Factor the quotient too: (x − 4)(x + 2)(x + 5).'
```

## Tips

- Trick: to test x − c without finding the quotient, evaluate the dividend at c. A zero result confirms the factor.
- For complete factoring, division supplies the quotient you must factor next.
- The degrees of all factors must add to the dividend's degree.
- The factors' constant terms must multiply to the dividend's constant term.
- A matching input is a spot check. Expanding the product checks every coefficient.

## Reminders

```quarry-remind
- skill: What a factor is
  text: 'A factor is one of the pieces multiplied together to make a product: 3 and 4 are factors of 12 because 3 × 4 = 12.'
- skill: The division algorithm
  text: 'dividend = divisor × quotient + remainder. For 17 ÷ 5: 17 = 5 × 3 + 2.'
- skill: The number used in synthetic division
  text: Dividing by x − c uses c. Dividing by x + 3 uses −3, because x + 3 = x − (−3).
- skill: Zeros for missing terms
  text: 'Write a 0 for each missing power before dividing: x³ − 13x − 12 has coefficients 1, 0, −13, −12.'
- skill: Factoring x² + bx + c
  text: Find two numbers that multiply to c and add to b. For x² + 7x + 10 they are 2 and 5, so x² + 7x + 10 = (x + 2)(x + 5).
- skill: Multiplying signed numbers
  text: 'Same signs give a positive, different signs give a negative: (−3)(−3) = 9 and (−4)(2) = −8.'
- skill: Multiplying two binomials
  text: 'Multiply each term of the first by each term of the second, then collect like terms: (x − 3)(x + 5) = x² + 5x − 3x − 15 = x² + 2x − 15.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: whole numbers first'
  q: Is 7 a factor of 91? If it is, write 91 as a multiplication.
  steps:
  - do: 'Say what the question asks: divide 91 by 7 and see whether anything is left over.'
    because: A factor is a number that divides with remainder 0.
  - do: Divide the tens. 7 goes into 9 one time. 1 × 7 = 7, and 9 − 7 = 2.
    because: Long division works from the left digit.
  - do: Bring down the 1 to make 21. 7 goes into 21 three times. 3 × 7 = 21, and 21 − 21 = 0.
    because: The 2 left from the tens joins the next digit.
  - do: 'Read the result: quotient 13, remainder 0. So 91 = 7 × 13.'
    because: dividend = divisor × quotient + remainder, and the remainder is 0.
  a: |-
    Yes, 7 is a factor of 91.
    91 = 7 × 13
  check: 'Multiply back: 7 × 13 = 7 × 10 + 7 × 3 = 70 + 21 = 91.'
  visual:
    kind: area
    params:
      rows:
      - "7"
      cols:
      - "13"
      cells:
      - - "91"
    caption: Notice that 7 rows of 13 fill 91 exactly, with nothing left over.
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/rung-1-whole-numbers-first
  asks: Use the remainder to decide whether the proposed divisor is a factor.
  plan: Divide the whole number and look for remainder zero. Check by multiplication.
- title: 'Rung 2: a quadratic and a divisor x − c'
  q: Is x − 3 a factor of x² + 2x − 15? If it is, write x² + 2x − 15 in factored form.
  steps:
  - do: 'Say what the question asks: divide x² + 2x − 15 by x − 3 and see whether the remainder is 0.'
    because: Remainder 0 is the test for a factor.
  - do: The divisor is x − 3, so use synthetic division with c = 3. The top row is 1, 2, −15.
    because: "3 is the number that makes x − 3 equal 0: 3 − 3 = 0. No power of x is missing in the dividend."
  - do: 'Bring down the 1. Multiply 1 × 3 = 3 and add: 2 + 3 = 5.'
    because: Each bottom number is the top number plus 3 times the bottom number before it.
  - do: 'Multiply 5 × 3 = 15 and add: −15 + 15 = 0. The bottom row is 1, 5, 0.'
    because: The last bottom number is the remainder.
  - do: 'Read the result: remainder 0, quotient x + 5. Write x² + 2x − 15 = (x − 3)(x + 5).'
    because: With remainder 0, dividend = divisor × quotient. The quotient starts one degree below x², so 1, 5 means x + 5.
  a: |-
    Yes, x − 3 is a factor.
    x² + 2x − 15 = (x − 3)(x + 5)
  check: 'Multiply back: (x − 3)(x + 5) = x² + 5x − 3x − 15 = x² + 2x − 15.'
  visual:
    kind: note
    params:
      lines:
      - 'Dividing by x − 3: use c = 3'
      - 'Top row: 1   2   −15'
      - 'Middle row: 3   15'
      - 'Bottom row: 1   5   0'
      - 'Quotient: x + 5'
      - 'Remainder: 0'
    caption: Notice the bottom row ends in 0, so x − 3 is a factor and 1, 5 gives the other factor x + 5.
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/rung-2-a-quadratic-and-a-divisor-x-c
  asks: Use the remainder to decide whether the proposed divisor is a factor.
  plan: Use 3 in the box. A zero remainder lets you write divisor × quotient.
- title: 'Rung 3: the remainder is not zero'
  q: Is x − 2 a factor of x³ − 4x² + x + 5?
  steps:
  - do: 'Say what the question asks: divide by x − 2 and see whether the remainder is 0.'
    because: Only a remainder of exactly 0 means factor.
  - do: Use synthetic division with c = 2. The top row is 1, −4, 1, 5.
    because: The divisor is x − 2, and every power from x³ down to the constant is present.
  - do: 'Bring down the 1. Multiply 1 × 2 = 2 and add: −4 + 2 = −2.'
    because: Top number plus 2 times the bottom number before it.
  - do: 'Multiply −2 × 2 = −4 and add: 1 + (−4) = −3.'
    because: Same move, next column. A negative times a positive is negative.
  - do: 'Multiply −3 × 2 = −6 and add: 5 + (−6) = −1. The bottom row is 1, −2, −3, −1.'
    because: The last bottom number is the remainder.
  - do: 'Read the result: the remainder is −1, not 0. So x − 2 is not a factor. The honest statement is x³ − 4x² + x + 5 = (x − 2)(x² − 2x − 3) − 1.'
    because: The division algorithm still holds, but the extra − 1 means the dividend is not a plain multiplication by x − 2.
  a: |-
    No. The remainder is −1, so x − 2 is not a factor.
    x³ − 4x² + x + 5 = (x − 2)(x² − 2x − 3) − 1
  check: 'Multiply and add back: (x − 2)(x² − 2x − 3) = x³ − 2x² − 3x − 2x² + 4x + 6 = x³ − 4x² + x + 6. Subtract 1 to get x³ − 4x² + x + 5, the original dividend. Also, putting x = 2 into the dividend gives 8 − 16 + 2 + 5 = −1, the same number as the remainder.'
  visual:
    kind: note
    params:
      lines:
      - 'Dividing by x − 2: use c = 2'
      - 'Top row: 1   −4   1   5'
      - 'Middle row: 2   −4   −6'
      - 'Bottom row: 1   −2   −3   −1'
      - 'Remainder: −1, not 0'
      - x − 2 is not a factor
    caption: Notice the bottom row ends in −1, not 0, so x − 2 is not a factor.
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/rung-3-the-remainder-is-not-zero
  asks: Use the remainder to decide whether the proposed divisor is a factor.
  plan: Use 2 in the box and read the remainder before deciding whether the divisor is a factor.
- title: 'Rung 4: a divisor x + c and a missing term'
  q: Show that x + 3 is a factor of x³ − 13x − 12. Then factor x³ − 13x − 12 completely.
  steps:
  - do: 'Say what the question asks: divide by x + 3, get remainder 0, then keep splitting until no piece can be split again.'
    because: Remainder 0 proves the factor, and completely means no piece is left that still factors.
  - do: Find the number for synthetic division. Write x + 3 as x − (−3), so c = −3.
    because: Synthetic division uses the number that makes the divisor 0, and −3 + 3 = 0.
  - do: 'Write the top row with a 0 for the missing x² term: 1, 0, −13, −12.'
    because: x³ − 13x − 12 is x³ + 0x² − 13x − 12. Without the 0, every later number lands in the wrong column.
  - do: 'Bring down the 1. Multiply 1 × (−3) = −3 and add: 0 + (−3) = −3.'
    because: Top number plus −3 times the bottom number before it.
  - do: 'Multiply −3 × (−3) = 9 and add: −13 + 9 = −4.'
    because: A negative times a negative is positive.
  - do: 'Multiply −4 × (−3) = 12 and add: −12 + 12 = 0. The bottom row is 1, −3, −4, 0.'
    because: The last bottom number is the remainder, and it is 0, so x + 3 is a factor.
  - do: Write x³ − 13x − 12 = (x + 3)(x² − 3x − 4).
    because: Remainder 0 gives dividend = divisor × quotient, and 1, −3, −4 are the coefficients of the quotient starting at x².
  - do: Factor x² − 3x − 4. Two numbers that multiply to −4 and add to −3 are −4 and 1. So x² − 3x − 4 = (x − 4)(x + 1).
    because: −4 × 1 = −4 and −4 + 1 = −3.
  - do: 'Write every factor: (x + 3)(x − 4)(x + 1).'
    because: The divisor x + 3 is a factor and stays in the answer.
  a: |-
    x + 3 is a factor, because the remainder is 0.
    x³ − 13x − 12 = (x + 3)(x − 4)(x + 1)
  check: 'Multiply back: (x + 3)(x − 4) = x² − 4x + 3x − 12 = x² − x − 12. Then (x² − x − 12)(x + 1) = x³ + x² − x² − x − 12x − 12 = x³ − 13x − 12. Number test at x = 2: the original is 8 − 26 − 12 = −30, and the factored form is (5)(−2)(3) = −30.'
  visual:
    kind: note
    params:
      lines:
      - 'Dividing by x + 3: use c = −3'
      - 'Top row: 1   0   −13   −12'
      - 'Middle row: −3   9   12'
      - 'Bottom row: 1   −3   −4   0'
      - 'Quotient: x² − 3x − 4'
      - 'Remainder: 0'
    caption: Notice the 0 in the top row holding the place of the missing x² term, and the 0 at the end of the bottom row.
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/rung-4-a-divisor-x-c-and-a-missing-term
  asks: Confirm the proposed factor and factor completely.
  plan: Use −3 in the box with a zero for the missing x² term. Factor the quadratic quotient.
- title: 'Rung 5: the quotient does not factor again'
  q: Show that x − 1 is a factor of x³ + 2x − 3. Then factor x³ + 2x − 3 as far as it will go using integers.
  steps:
  - do: 'Say what the question asks: divide by x − 1, get remainder 0, then split the quotient if it can be split.'
    because: Remainder 0 proves the factor. The quotient may or may not factor again.
  - do: 'Use synthetic division with c = 1. Write a 0 for the missing x² term: the top row is 1, 0, 2, −3.'
    because: x³ + 2x − 3 is x³ + 0x² + 2x − 3.
  - do: 'Bring down the 1. Multiply 1 × 1 = 1 and add: 0 + 1 = 1.'
    because: Top number plus 1 times the bottom number before it.
  - do: 'Multiply 1 × 1 = 1 and add: 2 + 1 = 3.'
    because: Same move, next column.
  - do: 'Multiply 3 × 1 = 3 and add: −3 + 3 = 0. The bottom row is 1, 1, 3, 0.'
    because: The remainder is 0, so x − 1 is a factor.
  - do: Write x³ + 2x − 3 = (x − 1)(x² + x + 3).
    because: Remainder 0 gives dividend = divisor × quotient.
  - do: Try to factor x² + x + 3. You need two integers that multiply to 3 and add to 1. The only pairs that multiply to 3 are 1 and 3, which add to 4, and −1 and −3, which add to −4.
    because: Neither pair adds to 1, so no integers work.
  - do: Stop. The answer is (x − 1)(x² + x + 3).
    because: A quotient that does not factor is left as it is. The zero remainder still gave one true factor.
  a: |-
    x − 1 is a factor, because the remainder is 0.
    x³ + 2x − 3 = (x − 1)(x² + x + 3), and x² + x + 3 does not factor with integers.
  check: 'Multiply back: (x − 1)(x² + x + 3) = x³ + x² + 3x − x² − x − 3 = x³ + 2x − 3. Number test at x = 2: the original is 8 + 4 − 3 = 9, and the factored form is (1)(4 + 2 + 3) = 9.'
  visual:
    kind: note
    params:
      lines:
      - 'Dividing by x − 1: use c = 1'
      - 'Top row: 1   0   2   −3'
      - 'Middle row: 1   1   3'
      - 'Bottom row: 1   1   3   0'
      - 'Quotient: x² + x + 3'
      - 'Remainder: 0'
    caption: Notice that the remainder is 0 even though the quotient x² + x + 3 cannot be split again.
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/rung-5-the-quotient-does-not-factor-again
  asks: Confirm the proposed factor and factor as far as integers allow.
  plan: Use 1 in the box. Check whether any integer factor pair gives the quadratic quotient.
- title: 'Rung 6: a divisor of degree two'
  q: Show that x² + 1 is a factor of x^{4} + 2x³ − 2x² + 2x − 3. Then factor x^{4} + 2x³ − 2x² + 2x − 3 completely.
  steps:
  - do: 'Say what the question asks: divide by x² + 1, get remainder 0, then split the quotient as far as it goes.'
    because: The zero remainder test works for any divisor, not only x − c.
  - do: Choose long division, and write the divisor as x² + 0x + 1.
    because: This synthetic table handles linear divisors; a quadratic needs long division. The 0x keeps the columns lined up.
  - do: 'Match leading terms: x^{4} ÷ x² = x². Multiply x²(x² + 0x + 1) = x^{4} + 0x³ + x². Subtract from x^{4} + 2x³ − 2x² to get 2x³ − 3x². Bring down 2x: 2x³ − 3x² + 2x.'
    because: x² is the piece of the quotient that removes the x^{4} term. Note −2x² − x² = −3x².
  - do: 'Match leading terms: 2x³ ÷ x² = 2x. Multiply 2x(x² + 0x + 1) = 2x³ + 0x² + 2x. Subtract to get −3x² + 0x. Bring down −3: −3x² + 0x − 3.'
    because: "2x removes the x³ term, and 2x − 2x = 0x."
  - do: 'Match leading terms: −3x² ÷ x² = −3. Multiply −3(x² + 0x + 1) = −3x² + 0x − 3. Subtract to get 0.'
    because: Nothing is left, so the remainder is 0 and x² + 1 is a factor.
  - do: Write x^{4} + 2x³ − 2x² + 2x − 3 = (x² + 1)(x² + 2x − 3).
    because: The quotient is x² + 2x − 3 and the remainder is 0, so dividend = divisor × quotient.
  - do: Factor x² + 2x − 3. Two numbers that multiply to −3 and add to 2 are 3 and −1. So x² + 2x − 3 = (x + 3)(x − 1).
    because: "3 × (−1) = −3 and 3 + (−1) = 2."
  - do: Test x² + 1 the same way. It is x² + 0x + 1, so you need two integers that multiply to 1 and add to 0. The integer pairs are 1 and 1, which add to 2, and −1 and −1, which add to −2. Neither works, so x² + 1 does not factor with integers and stays.
    because: Factor completely means checking every piece, including the divisor.
  - do: 'Write every factor: (x² + 1)(x + 3)(x − 1).'
    because: No piece can be split again.
  a: |-
    x² + 1 is a factor, because the remainder is 0.
    x^{4} + 2x³ − 2x² + 2x − 3 = (x² + 1)(x + 3)(x − 1)
  check: 'Multiply back: (x + 3)(x − 1) = x² − x + 3x − 3 = x² + 2x − 3. Then (x² + 1)(x² + 2x − 3) = x^{4} + 2x³ − 3x² + x² + 2x − 3 = x^{4} + 2x³ − 2x² + 2x − 3. Number test at x = 2: the original is 16 + 16 − 8 + 4 − 3 = 25, and the factored form is (5)(5)(1) = 25.'
  visual:
    kind: area
    params:
      rows:
      - x² + 1
      cols:
      - x² + 2x − 3
      cells:
      - - x^{4} + 2x³ − 2x² + 2x − 3
    caption: Notice that the divisor x² + 1 and the quotient x² + 2x − 3 are the two sides, and the dividend fills the rectangle exactly.
  id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/rung-6-a-divisor-of-degree-two
  asks: Confirm the proposed factor and factor completely.
  plan: Use long division by the quadratic. If the remainder is zero, factor the quotient and keep the divisor.
- id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/graph-negative
  title: 'Graph practice: negative intercept'
  q: The graph shows a cubic with leading coefficient 1. One factor is x² − 5x + 25. Use the marked x-intercept to write the cubic in factored form.
  hints:
  - At an x-intercept the output is zero. An input c gives the factor x − c.
  - The leading coefficients of the factors must multiply to the given leading coefficient.
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      b: 1
      h: 0
      k: 125
      xr:
      - -7
      - 2
      yr:
      - -250
      - 250
      points:
      - - -5
        - 0
        - (-5, 0)
      marks:
      - intercepts
    caption: The marked point lies on the horizontal axis, where the output is zero.
  steps:
  - do: Read the marked point (-5, 0). The input is -5, so x − (-5) is a factor.
    because: On the horizontal axis the output is zero. In P(c) = (c − c)Q(c) + R, only R remains, so R = 0.
  - do: The given quadratic x² − 5x + 25 has leading coefficient 1. Use multiplier 1.
    because: The degrees 2 and 1 add to 3. The leading coefficients must multiply to the given cubic coefficient.
  - do: Write (x + 5)(x² − 5x + 25).
    because: Keep the given quadratic and the linear factor together, with the required multiplier.
  a: |-
    (x + 5)(x² − 5x + 25)
    Expanded check: x³ + 125
    The factors may be written in any order.
  check: Expansion cancels both middle terms and gives x³ + 125. At −5 this is −125 + 125 = 0. Synthetic division with −5 gives 1, −5, 25, 0, so the given quadratic is the quotient.
  asks: Use the marked intercept and given factor to write the cubic as a product.
  plan: The marked intercept is negative. Subtracting a negative number adds, so the factor x − c has a plus sign. Keep the given quadratic.
- id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/ladder/graph-scale
  title: 'Graph practice: match the scale'
  q: The graph shows a cubic with leading coefficient 3. One factor is x² + 2x + 4. Use the marked x-intercept to write the cubic in factored form.
  hints:
  - At an x-intercept the output is zero. An input c gives the factor x − c.
  - The leading coefficients of the factors must multiply to the given leading coefficient.
  visual:
    kind: graph
    params:
      fn: cube
      a: 3
      b: 1
      h: 0
      k: -24
      xr:
      - -2
      - 4
      yr:
      - -48
      - 48
      points:
      - - 2
        - 0
        - (2, 0)
      marks:
      - intercepts
    caption: The marked point lies on the horizontal axis, where the output is zero.
  steps:
  - do: Read the marked point (2, 0). The input is 2, so x − (2) is a factor.
    because: On the horizontal axis the output is zero. In P(c) = (c − c)Q(c) + R, only R remains, so R = 0.
  - do: The given quadratic x² + 2x + 4 has leading coefficient 1. Use multiplier 3.
    because: The degrees 2 and 1 add to 3. The leading coefficients must multiply to the given cubic coefficient.
  - do: Write 3(x − 2)(x² + 2x + 4).
    because: Keep the given quadratic and the linear factor together, with the required multiplier.
  a: "3(x − 2)(x² + 2x + 4)\nExpanded check: 3x³ − 24\nThe factors may be written in any order."
  check: The product inside the multiplier is x³ − 8; multiplying by 3 gives 3x³ − 24. At 2 this is 24 − 24 = 0. Synthetic division with 2 gives 3, 6, 12, 0, so the quotient is 3(x² + 2x + 4).
  asks: Use the marked intercept and given factor to write the cubic as a product.
  plan: Read the x-intercept, form x − c, and match the cubic's leading coefficient with an outside multiplier.
```

## Flash cards

```quarry-flash
- id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/flash/you-divide-a-polynomial-by-x
  q: You divide a polynomial by x − c and the remainder is 0. What does that tell you?
  a: 'x − c is a **factor** of the dividend, and dividend = (x − c) × quotient. It is like packing eggs into cartons with no egg left on the table: the fit is exact.'
- id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/flash/a-division-leaves-a-remainder-that
  q: A division leaves a remainder that is not 0. Is the divisor a factor, and what do you write?
  a: |-
    No, the divisor is not a factor. The remainder is the amount that spoils the exact fit, like 2 eggs left on the table.
    Write dividend = divisor × quotient + remainder and stop.
- id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/flash/why-does-a-remainder-of-0
  q: Why does a remainder of 0 make the divisor a factor?
  a: 'Every division gives dividend = divisor × quotient + remainder. Put 0 in for the remainder and the last piece disappears: dividend = divisor × quotient. The divisor is now one of the multiplied pieces, which is what the word factor means.'
- id: college-algebra/dividing-polynomials/what-a-zero-remainder-means/flash/dividing-x3-3x2-18x
  q: Dividing x³ + 3x² − 18x − 40 by x − 4 gives remainder 0, and the quotient factors into (x + 2)(x + 5). What is the complete factored form, and how do you check that no factor is missing?
  a: |-
    (x − 4)(x + 2)(x + 5). The divisor is one of the factors, so it must be in the answer.
    Check by counting degrees: 1 + 1 + 1 = 3, which matches the degree of the dividend.
```

## What to keep

- For a test, use a zero remainder to factor completely. Given a cubic graph and a quadratic factor, read the missing linear factor from an x-intercept and match the leading coefficient.
