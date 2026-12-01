---
id: "95e7cd69-ee87-50a4-9f76-16f08b791662"
slug: synthetic-division-by-x-c
title: Synthetic division by x - c
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.5 Dividing Polynomials"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-5-dividing-polynomials
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: Synthetic division is a shortcut for a divisor of the form x − k that uses the coefficients alone.
---

# Synthetic division by x - c

## In plain words

**The big picture.** Divide faster when the divisor has the form x − c. The coefficient table keeps the same cancellations as long division. Check it with the previous lesson’s multiplication identity; the next lesson returns to long division for quadratic divisors.

Synthetic division compresses long division into a row of numbers. Like the digits in a number, each position stands for one power of x. Write the coefficients, including zeros for missing powers. Bring down the first number, then multiply and add across the row. The final number is the remainder. This table divides by x − c; a fractional c works too. For ax + b, adjust the quotient after the table.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'Box: c, the number that makes x − c equal 0'
  - 'Top row: coefficients, with 0 for each missing power'
  - 'First move: bring the first coefficient straight down'
  - 'Slant move: bottom number × c, one column to the right'
  - 'Down move: add the column'
  - 'Last bottom number: the remainder'
  - 'The rest: the quotient, one degree lower (dividend degree ≥ 1)'
caption: 'Notice that the table has only two moves: multiply by c on the slant and add straight down.'
```

## Why it works

For x − c, dividing a leading term by x leaves its coefficient unchanged. That is why the first number drops down. Long division then multiplies by −c and subtracts. Subtracting −c times a number is the same as adding c times that number. Put c in the box once, then multiply and add across the row.

## The rule

This short table works for a divisor of the form x − c. [src:openstax] Write c in a box and the coefficients of the dividend in a row, in descending powers, with 0 for every missing power. Bring down the first coefficient. Then repeat: multiply the newest bottom number by c, write the product under the next coefficient, and add the column. The last bottom number is the remainder. The numbers before it are the coefficients of the quotient, whose degree is one less than the degree of the dividend when the dividend has degree 1 or more.

## How to do it

1. Use the x − c rule: the divisor x − 3 has c = 3. Put 3 in the box: x = 3 makes the divisor zero, since 3 − 3 = 0. Its x coefficient is 1, so the quotient needs no scaling.
2. Use the coefficient-order rule: write 2, −7, 4, 5 for 2x³ − 7x² + 4x + 5. Every power is present, so no zero is needed; each column keeps its power of x.
3. Use the bring-down rule: put 2 below the first coefficient. The leading coefficient stays 2 because the divisor starts with 1x.
4. Use multiply, then add: 2 × 3 = 6; write 6 under −7 and add −7 + 6 = −1. This produces the next quotient coefficient by the table’s rule.
5. Repeat multiply, then add with the newest bottom number: (−1) × 3 = −3; write −3 under 4 and add 4 − 3 = 1. Advancing one column gives the next quotient coefficient.
6. Repeat once more: 1 × 3 = 3; write 3 under 5 and add 5 + 3 = 8. The last-number rule makes 8 the remainder because this is the constant column.
7. Use the quotient-degree rule to read the bottom row 2, −1, 1, 8. Start one power below the cubic dividend: the quotient is 2x² − x + 1. Keep the remainder 8 separate.
8. Check with P = D × Q + R: (x − 3)(2x² − x + 1) + 8 = 2x³ − 7x² + 4x − 3 + 8 = 2x³ − 7x² + 4x + 5. Rebuilding the dividend checks every coefficient.

## Table

```quarry-table
head:
- c = 3
- x³ column
- x² column
- x column
- constant column
rows:
- - 'Top row: coefficients of the dividend 2x³ − 7x² + 4x + 5'
  - "2"
  - −7
  - "4"
  - "5"
- - 'Middle row: the bottom number one column to the left, times 3'
  - empty
  - "6"
  - −3
  - "3"
- - 'Bottom row: add each column'
  - "2"
  - −1
  - "1"
  - "8"
- - How to read the bottom row
  - "2x²"
  - −x
  - + 1
  - remainder 8
```

## Worked example

```quarry-example
title: A cubic divided by x − 3
q: Use synthetic division to divide 2x³ − 7x² + 4x + 5 by x − 3. State the quotient and the remainder.
steps:
- do: Say what the question asks. The dividend is 2x³ − 7x² + 4x + 5 and the divisor is x − 3. Find the quotient and the remainder.
  because: Every division question asks for these two results, so name the pieces before you start.
- do: 'Read c from the divisor. x − 3 has the form x − c with c = 3. Test it: 3 − 3 = 0.'
  because: c is the number subtracted from x. It is also the one number that makes the divisor 0, and plugging it back in confirms you read it correctly.
- do: 'Check the dividend. The powers 3, 2, 1 and 0 are all there, in descending order. Top row: 2, −7, 4, 5.'
  because: Each column stands for one power of x, so no power may be skipped. A dividend of degree 3 needs 4 numbers.
- do: Bring the 2 straight down to the bottom row.
  because: The divisor starts with 1x, so the first coefficient of the quotient equals the first coefficient of the dividend.
- do: 'Multiply 2 × 3 = 6. Write 6 under the −7. Add the column: −7 + 6 = −1.'
  because: Multiply by c, then add. This replaces the multiply and subtract step of long division.
- do: 'Multiply −1 × 3 = −3. Write −3 under the 4. Add the column: 4 + (−3) = 1.'
  because: The same two moves, applied to the newest bottom number.
- do: 'Multiply 1 × 3 = 3. Write 3 under the 5. Add the column: 5 + 3 = 8.'
  because: This is the last column, so the sum is the remainder.
- do: 'Read the bottom row 2, −1, 1, 8. The last number, 8, is the remainder. The numbers 2, −1, 1 are the coefficients of the quotient, starting at x²: 2x² − x + 1.'
  because: Dividing a polynomial of degree 3 by a divisor of degree 1 leaves a quotient of degree 2.
a: |-
  Quotient: 2x² − x + 1
  Remainder: 8
  In full: 2x³ − 7x² + 4x + 5 = (x − 3)(2x² − x + 1) + 8
check: 'Multiply back. (x − 3)(2x² − x + 1) = 2x³ − x² + x − 6x² + 3x − 3 = 2x³ − 7x² + 4x − 3. Add the remainder 8 to get 2x³ − 7x² + 4x + 5, which is the dividend. Second look: put x = 3 into the dividend. 2(27) − 7(9) + 4(3) + 5 = 54 − 63 + 12 + 5 = 8, the remainder. These must match because at x = 3 the divisor x − 3 is 0, so divisor × quotient is 0 and only the remainder is left.'
visual:
  kind: note
  params:
    lines:
    - 'Box: 3'
    - 'Top row: 2   −7   4   5'
    - 'Middle row: empty   6   −3   3'
    - 'Bottom row: 2   −1   1   8'
    - 'Quotient: 2x² − x + 1'
    - 'Remainder: 8'
  caption: Notice that each middle number is 3 times the bottom number one column to its left.
id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/example
asks: Find the quotient and remainder using synthetic division.
plan: Use 3 in the box. Bring down once, then multiply and add; read the last number as the remainder.
```

## The trap

Wrong: omit a missing power from the coefficient row. Right: write a zero in that place before starting.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'See the table as three rows. The top row holds the coefficients of the dividend. A move straight down means add the column. A move that slants up to the right means multiply by c and place the result in the next column. The pattern is down, slant, down, slant, until the last column. The last number in the bottom row sits apart from the others: it is the remainder.'
  visual:
    kind: note
    params:
      lines:
      - Divide x² + 3x + 1 by x − 2
      - 'Box: 2'
      - 'Top row: 1   3   1'
      - 'Middle row: empty   2   10'
      - 'Bottom row: 1   5   11'
      - 'Quotient: x + 5, remainder: 11'
    caption: Notice that 2 and 10 in the middle row are the bottom numbers 1 and 5 multiplied by the 2 in the box.
- label: Side by side with long division
  text: 'Divide x² + 3x + 1 by x − 2 both ways. Long division: x² ÷ x = x. Multiply: x(x − 2) = x² − 2x. Subtract: 3x − (−2x) = 5x. Bring down the 1. Then 5x ÷ x = 5. Multiply: 5(x − 2) = 5x − 10. Subtract: 1 − (−10) = 11. The quotient is x + 5 and the remainder is 11. Synthetic division: c = 2 and the top row is 1, 3, 1. Bring down 1. Then 1 × 2 = 2 and 3 + 2 = 5. Then 5 × 2 = 10 and 1 + 10 = 11. The bottom row is 1, 5, 11. The same three numbers appear in both methods. Synthetic division drops the letters and turns each subtraction of a negative into an addition.'
- label: As a story
  text: 'Picture a snowball rolling along a row of boxes, one box for each coefficient. It starts as the first coefficient. Before it reaches each new box it is multiplied by c, and then it picks up the number in that box. For 2x³ − 7x² + 4x + 5 with c = 3: start at 2. Times 3 is 6, pick up −7, now −1. Times 3 is −3, pick up 4, now 1. Times 3 is 3, pick up 5, now 8. The sizes along the way, 2, −1 and 1, are the coefficients of the quotient. The final size, 8, is the remainder.'
- label: As a rule of thumb
  text: 'Three short sayings cover the whole method. Flip the sign for the box: x − 3 gives 3, and x + 3 gives −3. Zero for every gap: a missing power still gets a column, filled with 0. Down is add, slant is multiply: there is no subtraction anywhere in the table. When the row is finished, the last number is the remainder and the quotient starts one power lower than the dividend (for a dividend with at least one x in it).'
- label: Why it must be true
  text: 'Take one step of long division by x − c. Say the current leading term is a·x³ and the next term is b·x². Dividing a·x³ by x gives a·x², so a goes into the quotient unchanged. Multiplying a·x² by x − c gives a·x³ − c·a·x². Subtracting removes a·x³ and changes b into b − (−c·a) = b + c·a. That is exactly the synthetic step: multiply a by c and add the result to b. Every later step repeats this with the new leading number, so the two methods must give the same quotient and the same remainder.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: synthetic division of two x cubed minus seven x squared plus four x plus five by x minus three. For the moves, say: bring down, multiply, add, repeat.'
sentence: 'Synthetic division is a shortcut that divides a polynomial by x − c using only the coefficients: bring down the first one, then multiply by c and add, column by column, until the row ends with the remainder.'
math:
- (2x³ − 7x² + 4x + 5) ÷ (x − 3)
- '[[2x³ − 7x² + 4x + 5|x − 3]], where the fraction bar means divided by'
- 'As a table: 3 in the box, top row 2  −7  4  5, bottom row 2  −1  1  8'
- 'As a result: 2x³ − 7x² + 4x + 5 = (x − 3)(2x² − x + 1) + 8'
analogy: 'Like writing 1,734 with digits only: the position of each digit says which place it holds, so the words thousand, hundred and ten are never written.'
visual:
  kind: machine
  params:
    input: c = 3 and the coefficients 2, −7, 4, 5
    rule: bring down the first, then multiply by c and add, column by column
    output: "2, −1, 1 and remainder 8"
  caption: 'Notice that only numbers go in and only numbers come out: the powers of x are put back when you read the bottom row.'
```

## Strategy

```quarry-strategy
title: 'What it asks: divide by x − c using coefficients'
steps:
- Find the number that makes the divisor zero. Put it in the box.
- List every coefficient in descending powers; zeros hold missing places.
- Bring down the first coefficient.
- Multiply the newest bottom number by the box value and add the next coefficient. Repeat to the end.
- Read the last number as remainder and the others as quotient coefficients, one power lower.
- Multiply back and add the remainder. For ax + b, use the adjustment in the part above.
```

## Going further

```quarry-parts
- title: A fraction works in the box
  plain: A half-size scoop follows the same counting pattern as a whole scoop. The box can hold a fraction. Keep exact fractions through each multiply-and-add step. Multiplying by 1/2 means taking half; to add a whole number and a fraction, write the whole number with the same denominator.
  visual:
    kind: note
    params:
      lines:
      - 'Box: [[1|2]]'
      - 'Top: 4, 2, −3, 6'
      - 'Products after the first column: 2, 2, −[[1|2]]'
      - 'Bottom: 4, 4, −1, [[11|2]]'
      - 'Quotient: 4x² + 4x − 1'
      - 'Remainder: [[11|2]]'
    caption: The last bottom number stays separate from the quotient coefficients.
  facts:
  - 'Why: multiplication and addition work with fractional box values too.'
  - 'Rule: x − c allows any real c.'
  example:
    id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/parts/fractional-box/example
    title: A fraction in the box
    q: Use synthetic division to divide 4x³ + 2x² − 3x + 6 by x − [[1|2]]. State the quotient and remainder.
    hints:
    - Solve the divisor equal to zero for the box value. Keep a place for every power.
    - The last bottom number is the remainder. Read the earlier numbers as the quotient coefficients, starting at x².
    steps:
    - do: Solve x − [[1|2]] = 0. The box holds [[1|2]].
      because: This is the input that makes the linear divisor zero.
    - do: 'Write the top row: 4, 2, −3, 6.'
      because: The coefficients go from the highest power to the constant.
    - do: Bring down 4. Multiply 4 × [[1|2]] = 2, then add 2 + 2 = 4.
      because: Multiplying by one half means dividing by two.
    - do: Multiply 4 × [[1|2]] = 2, then add −3 + 2 = −1.
      because: Use the newest bottom number each time.
    - do: Multiply −1 × [[1|2]] = −[[1|2]], then add 6 − [[1|2]] = [[12|2]] − [[1|2]] = [[11|2]].
      because: Equal denominators let us subtract the numerators. This final sum is the remainder.
    - do: Read the bottom row. The quotient is 4x² + 4x − 1; the remainder is [[11|2]].
      because: The divisor starts with 1x, so the bottom row already gives the quotient coefficients. The last number is the remainder.
    a: |-
      Quotient: 4x² + 4x − 1
      Remainder: [[11|2]]
      Equivalent identity: 4x³ + 2x² − 3x + 6 = (x − [[1|2]])(4x² + 4x − 1) + ([[11|2]])
    check: 'Multiply back: (x − [[1|2]])(4x² + 4x − 1) = 4x³ + 2x² − 3x + [[1|2]]. Adding [[11|2]] gives the dividend. Substitution at x = [[1|2]] gives [[1|2]] + [[1|2]] − [[3|2]] + 6 = [[11|2]], the remainder.'
    visual:
      kind: note
      params:
        lines:
        - 'Box: [[1|2]]'
        - 'Top: 4, 2, −3, 6'
        - 'Products after the first column: 2, 2, −[[1|2]]'
        - 'Bottom: 4, 4, −1, [[11|2]]'
        - 'Quotient: 4x² + 4x − 1'
        - 'Remainder: [[11|2]]'
      caption: The last bottom number stays separate from the quotient coefficients.
    asks: Divide by a linear divisor with a fraction in the box.
    plan: Use one half in the box. Multiply and add exactly, then separate the remainder.
  strategy:
    title: 'What it asks: divide with a fractional box value'
    steps:
    - Solve the divisor equal to zero for the box value.
    - List every coefficient, including zeros for gaps.
    - Bring down once, then multiply and add across the row using exact fractions.
    - Separate the remainder from the quotient coefficients.
    - Multiply back. Substitute the box value to check the remainder.
  counter:
  - wrong: Divide the remainder by the box denominator.
    why: The table has already computed the remainder.
    right: Keep the last bottom value unchanged.
  tips:
  - 'Trick: reduce fractions after each move. A shared denominator makes the next addition easier.'
- title: When the divisor starts with ax
  plain: Doubling a box size halves the number of boxes that fit. A divisor such as 3x − 1 is three times x − 1/3. First use the familiar table for the smaller divisor. Then divide the quotient by three. The loose amount, the remainder, stays unchanged.
  visual:
    kind: note
    params:
      lines:
      - "3x − 1 = 3(x − 1/3)"
      - P = (x − 1/3)S + R
      - P = (3x − 1)(S/3) + R
    caption: The factor 3 changes the quotient, not the remainder.
  facts:
  - 'Why: ax + b = a(x − c), so its quotient is the table quotient divided by a.'
  - 'Rule: a ≠ 0; scale the quotient only. A quadratic divisor uses long division.'
  example:
    id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/parts/scaled-divisor/example
    title: A divisor that starts with 3x
    q: Use synthetic division to divide 6x³ + 7x² − 5x + 9 by 3x − 1. State the quotient and remainder.
    hints:
    - Solve the divisor equal to zero for the box value. Keep a place for every power.
    - The last bottom number is the remainder. Divide the other numbers by the coefficient of x in the divisor.
    steps:
    - do: Solve 3x − 1 = 0. The box holds [[1|3]].
      because: This is the input that makes the linear divisor zero.
    - do: 'Write the top row: 6, 7, −5, 9.'
      because: The coefficients go from the highest power to the constant.
    - do: Bring down 6. Multiply 6 × [[1|3]] = 2; add 7 + 2 = 9.
      because: The table divides by x − [[1|3]], so the first coefficient drops unchanged.
    - do: Multiply 9 × [[1|3]] = 3; add −5 + 3 = −2.
      because: Multiply the newest bottom number, then add the next top number.
    - do: Multiply −2 × [[1|3]] = −[[2|3]]; add 9 − [[2|3]] = [[27|3]] − [[2|3]] = [[25|3]].
      because: The last sum is the remainder. It is not a quotient coefficient.
    - do: The table divides by x − ([[1|3]]). Divide its quotient coefficients by 3 to get 2x² + 3x − [[2|3]]. Keep remainder [[25|3]].
      because: Writing the original divisor as a(x − c) makes the table quotient a times the required quotient. The remainder is outside that product.
    a: |-
      Quotient: 2x² + 3x − [[2|3]]
      Remainder: [[25|3]]
      Equivalent identity: 6x³ + 7x² − 5x + 9 = (3x − 1)(2x² + 3x − [[2|3]]) + ([[25|3]])
    check: 'Multiply back: (3x − 1)(2x² + 3x − [[2|3]]) = 6x³ + 7x² − 5x + [[2|3]]. Adding [[25|3]] gives constant 9. At x = [[1|3]], the dividend is [[2|9]] + [[7|9]] − [[5|3]] + 9 = [[25|3]], the same remainder.'
    visual:
      kind: note
      params:
        lines:
        - 'Box: [[1|3]]'
        - 'Top: 6, 7, −5, 9'
        - 'Products after the first column: 2, 3, −[[2|3]]'
        - 'Bottom: 6, 9, −2, [[25|3]]'
        - 'Quotient: 2x² + 3x − [[2|3]]'
        - 'Remainder: [[25|3]]'
      caption: The last bottom number stays separate from the quotient coefficients.
    asks: Find the quotient and remainder for the original divisor 3x − 1.
    plan: Use one third in the box, then divide the quotient coefficients by three. Keep the remainder.
  strategy:
    title: 'What it asks: divide by ax + b'
    steps:
    - Solve ax + b = 0 for the box value c = −b/a.
    - List every dividend coefficient, including zeros for gaps.
    - Bring down once, then multiply and add across the row.
    - Divide the quotient coefficients by a. Leave the last bottom number, the remainder, unchanged.
    - Multiply the adjusted quotient by the original divisor and add the remainder.
  counter:
  - wrong: Divide the entire bottom row by a.
    why: The remainder is outside the product divisor × quotient.
    right: Divide only the quotient coefficients by a; keep the remainder.
  tips:
  - 'Trick: draw a divider before the last bottom number. Scale only the numbers to its left.'
```

## Common mistakes

```quarry-counter
- wrong: Dividing 3x³ + 5x² − 6x + 2 by x + 2 with 2 in the box. The bottom row comes out 3, 11, 16, 34.
  why: The box holds c from x − c. Since x + 2 = x − (−2), c is −2. Putting 2 in the box divides by x − 2, which is a different problem.
  right: 'Put −2 in the box. The bottom row is 3, −1, −4, 10: quotient 3x² − x − 4, remainder 10.'
- wrong: Dividing x³ − 4x + 7 by x − 2 with the top row 1, −4, 7. The bottom row comes out 1, −2, 3.
  why: The x² term is missing, and the row has no column for it. The table now holds the coefficients of x² − 4x + 7, so it answers a different question.
  right: 'Write x³ + 0x² − 4x + 7 and use the top row 1, 0, −4, 7. The bottom row is 1, 2, 0, 7: quotient x² + 2x, remainder 7.'
- wrong: 'Subtracting in the columns, as in long division: in the worked example, writing −7 − 6 = −13 in the second column.'
  why: The sign change is already built in when c goes in the box. Subtracting changes the sign a second time.
  right: 'Always add the column: −7 + 6 = −1.'
- wrong: Reading the bottom row 2, −1, 1, 8 as the quotient 2x³ − x² + x + 8.
  why: The bottom row has as many numbers as the dividend, but the last one is the remainder, not a term of the quotient. Dividing by x − c lowers the degree by one.
  right: Quotient 2x² − x + 1, remainder 8.
- wrong: Use 1 in the box for 3x − 1, or divide the remainder by 3.
  why: The divisor is zero at 1/3, not 1. Factoring 3 out of the divisor changes the quotient scale only.
  right: Use 1/3 in the box and divide the quotient coefficients by 3. Keep the remainder. Use long division for a divisor of degree two.
```

## Tips

- Trick: solve the divisor equal to zero to choose the box value with the right sign.
- A degree n dividend needs n + 1 coefficients. Count them before starting.
- Bring down once, then multiply and add. Keep fractions exact.
- Mark off the final bottom number so it cannot become a quotient coefficient.
- A zero inside the quotient row holds a missing power. A zero at the end means exact division.
- Substituting the box value in the dividend checks the remainder. Multiplying back checks the whole result.

## Reminders

```quarry-remind
- skill: Coefficient
  text: The coefficient is the number in front of a power of x, with its sign. In 2x³ − 7x² + 4x + 5 the coefficients are 2, −7, 4 and 5. A bare x³ has coefficient 1, and −x² has coefficient −1.
- skill: Zeros for missing terms
  text: 'Write every power from the highest down to the constant, with 0 for any that is absent: x³ − 4x + 7 = x³ + 0x² − 4x + 7.'
- skill: Adding signed numbers
  text: 'Different signs: subtract the sizes and keep the sign of the larger size. −7 + 6 = −1 and −5 + 4 = −1. Same signs: add the sizes and keep the sign. −6 + (−2) = −8.'
- skill: Multiplying signed numbers
  text: 'Different signs give a negative: 3 × (−2) = −6. Same signs give a positive: (−4) × (−2) = 8.'
- skill: Subtracting a negative
  text: 'Subtracting a negative number is the same as adding its positive: 3 − (−2) = 3 + 2 = 5.'
- skill: Solving x + 2 = 0
  text: 'Subtract 2 from both sides: x = −2. This finds the one number that makes x + 2 equal 0. Plug it back in: −2 + 2 = 0.'
- skill: Degree
  text: The degree of a polynomial is its highest power of x. 2x³ − 7x² + 4x + 5 has degree 3.
- skill: Division algorithm
  text: 'dividend = divisor × quotient + remainder. With whole numbers: 17 = 5 × 3 + 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: two multiply-and-add steps, c = 1'
  q: Use synthetic division to divide x² + 5x + 7 by x − 1.
  steps:
  - do: Say what is asked. The dividend is x² + 5x + 7 and the divisor is x − 1. Find the quotient and the remainder.
    because: Naming the pieces first tells you which numbers go in the row and which number goes in the box.
  - do: 'Read c. The divisor is x − 1, so c = 1. Test: 1 − 1 = 0.'
    because: c is the number subtracted from x, and it makes the divisor 0.
  - do: 'Write the top row: 1, 5, 7.'
    because: x² with no number in front means 1x², so its coefficient is 1. The powers 2, 1 and 0 are all present.
  - do: Bring down the 1.
    because: The first coefficient always drops straight to the bottom row.
  - do: 'Multiply 1 × 1 = 1. Write it under the 5. Add: 5 + 1 = 6.'
    because: Multiply the newest bottom number by c, then add the column.
  - do: 'Multiply 6 × 1 = 6. Write it under the 7. Add: 7 + 6 = 13.'
    because: Last column, so 13 is the remainder.
  - do: 'Read the bottom row 1, 6, 13. Quotient: x + 6. Remainder: 13.'
    because: The dividend has degree 2, so the quotient starts at x to the first power.
  a: |-
    Quotient: x + 6
    Remainder: 13
  check: Multiply back. (x − 1)(x + 6) = x² + 6x − x − 6 = x² + 5x − 6. Add the remainder 13 to get x² + 5x + 7, the dividend.
  visual:
    kind: note
    params:
      lines:
      - 'Box: 1'
      - 'Top row: 1   5   7'
      - 'Middle row: empty   1   6'
      - 'Bottom row: 1   6   13'
      - 'Quotient: x + 6, remainder: 13'
    caption: Notice that with c = 1 each middle number is a copy of the bottom number to its left.
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/rung-1-two-short-columns-c-1
  asks: Find the quotient and remainder for the given divisor.
  plan: Use 1 in the box, bring down once, then multiply and add.
- title: 'Rung 2: a plus sign in the divisor'
  q: Use synthetic division to divide x² + 3x − 5 by x + 4.
  steps:
  - do: Say what is asked. The dividend is x² + 3x − 5 and the divisor is x + 4. Find the quotient and the remainder.
    because: The divisor has a plus sign, so the box needs extra care.
  - do: 'Rewrite the divisor as x − c. x + 4 = x − (−4), so c = −4. Test: −4 + 4 = 0.'
    because: The method needs the number subtracted from x. A plus sign in the divisor always means a negative number in the box.
  - do: 'Write the top row: 1, 3, −5.'
    because: Each coefficient keeps its own sign. The powers 2, 1 and 0 are all present.
  - do: Bring down the 1.
    because: The first coefficient drops straight down.
  - do: 'Multiply 1 × (−4) = −4. Write it under the 3. Add: 3 + (−4) = −1.'
    because: Multiply by c, then add. A positive times a negative is negative.
  - do: 'Multiply −1 × (−4) = 4. Write it under the −5. Add: −5 + 4 = −1.'
    because: A negative times a negative is positive. This is the last column, so −1 is the remainder.
  - do: 'Read the bottom row 1, −1, −1. Quotient: x − 1. Remainder: −1.'
    because: The first two numbers are the coefficients of the quotient. The last number is the remainder, and a remainder can be negative.
  a: |-
    Quotient: x − 1
    Remainder: −1
    In full: x² + 3x − 5 = (x + 4)(x − 1) + (−1)
  check: 'Multiply back. (x + 4)(x − 1) = x² − x + 4x − 4 = x² + 3x − 4. Add the remainder −1 to get x² + 3x − 5, the dividend. Second look: put x = −4 into the dividend. 16 − 12 − 5 = −1, the remainder.'
  visual:
    kind: note
    params:
      lines:
      - Divisor x + 4, so the box holds −4
      - 'Top row: 1   3   −5'
      - 'Middle row: empty   −4   4'
      - 'Bottom row: 1   −1   −1'
      - 'Quotient: x − 1, remainder: −1'
    caption: Notice that the box holds −4 even though the divisor shows + 4.
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/rung-2-a-plus-sign-in-the-divisor
  asks: Find the quotient and remainder for the given divisor.
  plan: Solve x + 4 = 0 for the box value. Multiply and add, keeping negative signs.
- title: 'Rung 3: a cubic with a leading coefficient that is not 1'
  q: Use synthetic division to divide 3x³ + 5x² − 6x + 2 by x + 2.
  steps:
  - do: Say what is asked. The dividend is 3x³ + 5x² − 6x + 2 and the divisor is x + 2. Find the quotient and the remainder.
    because: Naming the pieces keeps the row and the box straight.
  - do: 'Read c. x + 2 = x − (−2), so c = −2. Test: −2 + 2 = 0.'
    because: Plus in the divisor means a negative number in the box.
  - do: 'Write the top row: 3, 5, −6, 2.'
    because: The powers 3, 2, 1 and 0 are all present, so four numbers and no zeros are needed.
  - do: Bring down the 3.
    because: The first coefficient drops straight down, whatever its size. The dividend may start with any number. The table quotient is for a divisor starting with 1x; the scaled-divisor part explains the adjustment for ax + b.
  - do: 'Multiply 3 × (−2) = −6. Write it under the 5. Add: 5 + (−6) = −1.'
    because: Multiply by c, then add.
  - do: 'Multiply −1 × (−2) = 2. Write it under the −6. Add: −6 + 2 = −4.'
    because: A negative times a negative is positive.
  - do: 'Multiply −4 × (−2) = 8. Write it under the 2. Add: 2 + 8 = 10.'
    because: Last column, so 10 is the remainder.
  - do: 'Read the bottom row 3, −1, −4, 10. Quotient: 3x² − x − 4. Remainder: 10.'
    because: A dividend of degree 3 gives a quotient of degree 2.
  a: |-
    Quotient: 3x² − x − 4
    Remainder: 10
  check: 'Multiply back. (x + 2)(3x² − x − 4) = 3x³ − x² − 4x + 6x² − 2x − 8 = 3x³ + 5x² − 6x − 8. Add the remainder 10 to get 3x³ + 5x² − 6x + 2, the dividend. Second look: put x = −2 into the dividend. 3(−8) + 5(4) − 6(−2) + 2 = −24 + 20 + 12 + 2 = 10, the remainder.'
  visual:
    kind: note
    params:
      lines:
      - 'Box: −2'
      - 'Top row: 3   5   −6   2'
      - 'Middle row: empty   −6   2   8'
      - 'Bottom row: 3   −1   −4   10'
      - 'Quotient: 3x² − x − 4, remainder: 10'
    caption: Notice how the signs in the middle row switch each time a negative bottom number meets the negative box.
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/rung-3-a-cubic-with-a-leading-coefficient-that-is-not-1
  asks: Find the quotient and remainder for the given divisor.
  plan: Use −2 in the box. Bring down the leading coefficient 3 unchanged.
- title: 'Rung 4: one missing term'
  q: Use synthetic division to divide x³ − 4x + 7 by x − 2.
  steps:
  - do: Say what is asked. The dividend is x³ − 4x + 7 and the divisor is x − 2. Find the quotient and the remainder.
    because: Naming the dividend lets you inspect it for gaps before you build the row.
  - do: 'Read c. The divisor is x − 2, so c = 2. Test: 2 − 2 = 0.'
    because: c is the number subtracted from x.
  - do: 'List the powers from 3 down to 0. There is no x² term. Rewrite the dividend as x³ + 0x² − 4x + 7. Top row: 1, 0, −4, 7.'
    because: Each column stands for one power of x. Without the 0, the −4 would sit in the x² column and every later number would be wrong. Degree 3 needs 4 numbers.
  - do: Bring down the 1.
    because: The first coefficient drops straight down.
  - do: 'Multiply 1 × 2 = 2. Write it under the 0. Add: 0 + 2 = 2.'
    because: The 0 holds the column open, and adding to 0 gives the product itself.
  - do: 'Multiply 2 × 2 = 4. Write it under the −4. Add: −4 + 4 = 0.'
    because: A sum of 0 is a normal result. Write the 0 in the bottom row and keep going.
  - do: 'Multiply 0 × 2 = 0. Write it under the 7. Add: 7 + 0 = 7.'
    because: Last column, so 7 is the remainder.
  - do: 'Read the bottom row 1, 2, 0, 7. Quotient: x² + 2x + 0, which is x² + 2x. Remainder: 7.'
    because: The 0 in the third spot is the constant term of the quotient. It is not the remainder. The remainder is always the last number.
  a: |-
    Quotient: x² + 2x
    Remainder: 7
  check: 'Multiply back. (x − 2)(x² + 2x) = x³ + 2x² − 2x² − 4x = x³ − 4x. Add the remainder 7 to get x³ − 4x + 7, the dividend. Second look: put x = 2 into the dividend. 8 − 8 + 7 = 7, the remainder.'
  visual:
    kind: note
    params:
      lines:
      - x³ − 4x + 7 = x³ + 0x² − 4x + 7
      - 'Box: 2'
      - 'Top row: 1   0   −4   7'
      - 'Middle row: empty   2   4   0'
      - 'Bottom row: 1   2   0   7'
      - 'Quotient: x² + 2x, remainder: 7'
    caption: Notice the 0 in the top row holding the place of the missing x² term.
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/rung-4-one-missing-term
  asks: Find the quotient and remainder for the given divisor.
  plan: Include the missing x² coefficient. Keep any zero in the quotient row.
- title: 'Rung 5: out of order, with two missing terms'
  q: Use synthetic division to divide 5 − 3x² + 2x^{4} by x + 1.
  steps:
  - do: Say what is asked. The dividend is 5 − 3x² + 2x^{4} and the divisor is x + 1. Find the quotient and the remainder.
    because: The dividend is written from the lowest power up, so it must be reordered before any numbers go in the row.
  - do: 'Read c. x + 1 = x − (−1), so c = −1. Test: −1 + 1 = 0.'
    because: Plus in the divisor means a negative number in the box.
  - do: 'Reorder to descending powers: 2x^{4} − 3x² + 5. List the powers 4, 3, 2, 1, 0. The x³ term and the x term are missing. Rewrite as 2x^{4} + 0x³ − 3x² + 0x + 5. Top row: 2, 0, −3, 0, 5.'
    because: The row must run from the highest power to the constant with one number for every power. Degree 4 needs 5 numbers.
  - do: Bring down the 2.
    because: The first coefficient drops straight down.
  - do: 'Multiply 2 × (−1) = −2. Write it under the first 0. Add: 0 + (−2) = −2.'
    because: Multiply by c, then add.
  - do: 'Multiply −2 × (−1) = 2. Write it under the −3. Add: −3 + 2 = −1.'
    because: A negative times a negative is positive.
  - do: 'Multiply −1 × (−1) = 1. Write it under the second 0. Add: 0 + 1 = 1.'
    because: The same two moves again.
  - do: 'Multiply 1 × (−1) = −1. Write it under the 5. Add: 5 + (−1) = 4.'
    because: Last column, so 4 is the remainder.
  - do: 'Read the bottom row 2, −2, −1, 1, 4. Quotient: 2x³ − 2x² − x + 1. Remainder: 4.'
    because: A dividend of degree 4 gives a quotient of degree 3, so the first number goes with x³.
  a: |-
    Quotient: 2x³ − 2x² − x + 1
    Remainder: 4
  check: 'Multiply back. (x + 1)(2x³ − 2x² − x + 1) = 2x^{4} − 2x³ − x² + x + 2x³ − 2x² − x + 1 = 2x^{4} − 3x² + 1. Add the remainder 4 to get 2x^{4} − 3x² + 5, the dividend. Second look: put x = −1 into the dividend. 5 − 3(1) + 2(1) = 4, the remainder.'
  visual:
    kind: note
    params:
      lines:
      - "2x^{4} + 0x³ − 3x² + 0x + 5"
      - 'Box: −1'
      - 'Top row: 2   0   −3   0   5'
      - 'Middle row: empty   −2   2   1   −1'
      - 'Bottom row: 2   −2   −1   1   4'
      - 'Quotient: 2x³ − 2x² − x + 1, remainder: 4'
    caption: Notice the two zeros in the top row, one for the missing x³ term and one for the missing x term.
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/rung-5-out-of-order-with-two-missing-terms
  asks: Find the quotient and remainder for the given divisor.
  plan: Order the powers first and insert zeros for gaps. Then use −1 in the box.
- title: 'Rung 6: four missing terms in a row'
  q: Use synthetic division to divide x^{5} − 30 by x − 2. Write the result in the form dividend = divisor × quotient + remainder.
  steps:
  - do: Say what is asked. The dividend is x^{5} − 30 and the divisor is x − 2. Find the quotient and the remainder, then write the full statement of the division algorithm.
    because: The dividend shows only two terms, but it has degree 5, so the row will be much longer than it looks.
  - do: 'Read c. The divisor is x − 2, so c = 2. Test: 2 − 2 = 0.'
    because: c is the number subtracted from x.
  - do: 'List the powers 5, 4, 3, 2, 1, 0. Only the first and the last are present. Rewrite as x^{5} + 0x^{4} + 0x³ + 0x² + 0x − 30. Top row: 1, 0, 0, 0, 0, −30.'
    because: Degree 5 needs 6 numbers. Four powers are missing, so four zeros are needed.
  - do: Bring down the 1.
    because: The first coefficient drops straight down.
  - do: 'Multiply 1 × 2 = 2. Add: 0 + 2 = 2.'
    because: Multiply by c, then add.
  - do: 'Multiply 2 × 2 = 4. Add: 0 + 4 = 4.'
    because: The same two moves.
  - do: 'Multiply 4 × 2 = 8. Add: 0 + 8 = 8.'
    because: The same two moves.
  - do: 'Multiply 8 × 2 = 16. Add: 0 + 16 = 16.'
    because: The same two moves.
  - do: 'Multiply 16 × 2 = 32. Add: −30 + 32 = 2.'
    because: Last column, so 2 is the remainder.
  - do: 'Read the bottom row 1, 2, 4, 8, 16, 2. Quotient: x^{4} + 2x³ + 4x² + 8x + 16. Remainder: 2.'
    because: A dividend of degree 5 gives a quotient of degree 4. Five numbers form the quotient and the sixth is the remainder.
  a: |-
    Quotient: x^{4} + 2x³ + 4x² + 8x + 16
    Remainder: 2
    In full: x^{5} − 30 = (x − 2)(x^{4} + 2x³ + 4x² + 8x + 16) + 2
  check: 'Multiply back. x times the quotient is x^{5} + 2x^{4} + 4x³ + 8x² + 16x. −2 times the quotient is −2x^{4} − 4x³ − 8x² − 16x − 32. Added together, the middle terms cancel in pairs and leave x^{5} − 32. Add the remainder 2 to get x^{5} − 30, the dividend. Second look: put x = 2 into the dividend. 32 − 30 = 2, the remainder.'
  visual:
    kind: note
    params:
      lines:
      - x^{5} + 0x^{4} + 0x³ + 0x² + 0x − 30
      - 'Box: 2'
      - 'Top row: 1   0   0   0   0   −30'
      - 'Middle row: empty   2   4   8   16   32'
      - 'Bottom row: 1   2   4   8   16   2'
      - 'Remainder: 2'
    caption: Notice that a dividend with two visible terms still needs six numbers in the top row.
  id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/rung-6-four-missing-terms-in-a-row
  asks: Find the quotient and remainder for the given divisor.
  plan: Write all six coefficients before starting. Use 2 in the box, then write the full division identity.
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/fraction-negative
  title: 'Fraction practice: a negative half'
  q: Use synthetic division to divide 8x³ − 2x² + 5x − 4 by x + [[1|2]]. State the quotient and remainder.
  hints:
  - Solve the divisor equal to zero for the box value. Keep a place for every power.
  - The last bottom number is the remainder. Read the earlier numbers as the quotient coefficients, starting at x².
  steps:
  - do: Solve x + [[1|2]] = 0. The box holds −[[1|2]].
    because: This is the input that makes the linear divisor zero.
  - do: 'Write the top row: 8, −2, 5, −4.'
    because: The coefficients go from the highest power to the constant.
  - do: Bring down the first coefficient. The successive products are −4, 3, −4. Add each product to the next top number to get 8, −6, 8, −8.
    because: Each new bottom number comes from multiplying the previous one by the box value and adding the next coefficient.
  - do: Read the bottom row. The quotient is 8x² − 6x + 8; the remainder is −8.
    because: The divisor starts with 1x, so the bottom row already gives the quotient coefficients. The last number is the remainder.
  a: |-
    Quotient: 8x² − 6x + 8
    Remainder: −8
    Equivalent identity: 8x³ − 2x² + 5x − 4 = (x + [[1|2]])(8x² − 6x + 8) + (−8)
  check: Multiplication gives (x + [[1|2]])(8x² − 6x + 8) = 8x³ − 2x² + 5x + 4. Subtract 8. At x = −[[1|2]], the dividend is −1 − [[1|2]] − [[5|2]] − 4 = −8.
  visual:
    kind: note
    params:
      lines:
      - 'Box: −[[1|2]]'
      - 'Top: 8, −2, 5, −4'
      - 'Products after the first column: −4, 3, −4'
      - 'Bottom: 8, −6, 8, −8'
      - 'Quotient: 8x² − 6x + 8'
      - 'Remainder: −8'
    caption: The last bottom number stays separate from the quotient coefficients.
  asks: Find the quotient and remainder for the given divisor.
  plan: Use negative one half in the box and keep fractions exact.
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/fraction-thirds
  title: 'Fraction practice: two thirds'
  q: Use synthetic division to divide 9x³ + 3x² − 4x + 7 by x − [[2|3]]. State the quotient and remainder.
  hints:
  - Solve the divisor equal to zero for the box value. Keep a place for every power.
  - The last bottom number is the remainder. Read the earlier numbers as the quotient coefficients, starting at x².
  steps:
  - do: Solve x − [[2|3]] = 0. The box holds [[2|3]].
    because: This is the input that makes the linear divisor zero.
  - do: 'Write the top row: 9, 3, −4, 7.'
    because: The coefficients go from the highest power to the constant.
  - do: Bring down the first coefficient. The successive products are 6, 6, [[4|3]]. Add each product to the next top number to get 9, 9, 2, [[25|3]].
    because: Each new bottom number comes from multiplying the previous one by the box value and adding the next coefficient.
  - do: Read the bottom row. The quotient is 9x² + 9x + 2; the remainder is [[25|3]].
    because: The divisor starts with 1x, so the bottom row already gives the quotient coefficients. The last number is the remainder.
  a: |-
    Quotient: 9x² + 9x + 2
    Remainder: [[25|3]]
    Equivalent identity: 9x³ + 3x² − 4x + 7 = (x − [[2|3]])(9x² + 9x + 2) + ([[25|3]])
  check: Multiplication gives (x − [[2|3]])(9x² + 9x + 2) = 9x³ + 3x² − 4x − [[4|3]]. Add [[25|3]] to get constant 7. At x = [[2|3]], the dividend is [[8|3]] + [[4|3]] − [[8|3]] + 7 = [[25|3]].
  visual:
    kind: note
    params:
      lines:
      - 'Box: [[2|3]]'
      - 'Top: 9, 3, −4, 7'
      - 'Products after the first column: 6, 6, [[4|3]]'
      - 'Bottom: 9, 9, 2, [[25|3]]'
      - 'Quotient: 9x² + 9x + 2'
      - 'Remainder: [[25|3]]'
    caption: The last bottom number stays separate from the quotient coefficients.
  asks: Find the quotient and remainder for the given divisor.
  plan: Use two thirds in the box. Add with common denominators and keep the final fraction.
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/scaled-plus
  title: 'Scaled divisor practice: 4x plus 2'
  q: Use synthetic division to divide 12x³ − 8x² + 7x − 3 by 4x + 2. State the quotient and remainder.
  hints:
  - Solve the divisor equal to zero for the box value. Keep a place for every power.
  - The last bottom number is the remainder. Divide the other numbers by the coefficient of x in the divisor.
  steps:
  - do: Solve 4x + 2 = 0. The box holds −[[1|2]].
    because: This is the input that makes the linear divisor zero.
  - do: 'Write the top row: 12, −8, 7, −3.'
    because: The coefficients go from the highest power to the constant.
  - do: Bring down the first coefficient. The successive products are −6, 7, −7. Add each product to the next top number to get 12, −14, 14, −10.
    because: Each new bottom number comes from multiplying the previous one by the box value and adding the next coefficient.
  - do: The table divides by x − (−[[1|2]]). Divide its quotient coefficients by 4 to get 3x² − [[7|2]]x + [[7|2]]. Keep remainder −10.
    because: Writing the original divisor as a(x − c) makes the table quotient a times the required quotient. The remainder is outside that product.
  a: |-
    Quotient: 3x² − [[7|2]]x + [[7|2]]
    Remainder: −10
    Equivalent identity: 12x³ − 8x² + 7x − 3 = (4x + 2)(3x² − [[7|2]]x + [[7|2]]) + (−10)
  check: Multiplication gives (4x + 2)(3x² − [[7|2]]x + [[7|2]]) = 12x³ − 8x² + 7x + 7. Subtract 10. At x = −[[1|2]], the dividend is −[[3|2]] − 2 − [[7|2]] − 3 = −10.
  visual:
    kind: note
    params:
      lines:
      - 'Box: −[[1|2]]'
      - 'Top: 12, −8, 7, −3'
      - 'Products after the first column: −6, 7, −7'
      - 'Bottom: 12, −14, 14, −10'
      - 'Quotient: 3x² − [[7|2]]x + [[7|2]]'
      - 'Remainder: −10'
    caption: The last bottom number stays separate from the quotient coefficients.
  asks: Find the quotient and remainder for the given divisor.
  plan: Use negative one half in the box. Divide the quotient coefficients by four; keep the remainder.
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/ladder/scaled-minus
  title: 'Scaled divisor practice: 5x minus 3'
  q: Use synthetic division to divide 10x³ + 3x² − 6x + 8 by 5x − 3. State the quotient and remainder.
  hints:
  - Solve the divisor equal to zero for the box value. Keep a place for every power.
  - The last bottom number is the remainder. Divide the other numbers by the coefficient of x in the divisor.
  steps:
  - do: 'Solve 5x − 3 = 0. Add 3, then divide by 5: the box holds [[3|5]].'
    because: This is the input that makes the linear divisor zero.
  - do: 'Write the top row: 10, 3, −6, 8.'
    because: The coefficients go from the highest power to the constant.
  - do: Bring down 10. Multiply 10 × [[3|5]] = 6; add 3 + 6 = 9. Multiply 9 × [[3|5]] = [[27|5]]; add −6 + [[27|5]] = −[[3|5]]. Multiply −[[3|5]] × [[3|5]] = −[[9|25]]; add 8 − [[9|25]] = [[191|25]].
    because: Each new bottom number comes from multiplying the previous one by the box value and adding the next coefficient.
  - do: The table divides by x − [[3|5]]. Divide its quotient coefficients by 5 to get 2x² + [[9|5]]x − [[3|25]]. Keep remainder [[191|25]].
    because: Writing the original divisor as a(x − c) makes the table quotient a times the required quotient. The remainder is outside that product.
  a: |-
    Quotient: 2x² + [[9|5]]x − [[3|25]]
    Remainder: [[191|25]]
    Equivalent identity: 10x³ + 3x² − 6x + 8 = (5x − 3)(2x² + [[9|5]]x − [[3|25]]) + ([[191|25]])
  check: 'Multiply back: (5x − 3)(2x² + [[9|5]]x − [[3|25]]) = 10x³ + 3x² − 6x + [[9|25]]. Adding [[191|25]] gives constant 8. At x = [[3|5]], the dividend is [[54|25]] + [[27|25]] − [[90|25]] + [[200|25]] = [[191|25]], the remainder.'
  visual:
    kind: note
    params:
      lines:
      - 'Box: [[3|5]]'
      - 'Top: 10, 3, −6, 8'
      - 'Products: 6, [[27|5]], −[[9|25]]'
      - 'Bottom: 10, 9, −[[3|5]], [[191|25]]'
      - 'Quotient: 2x² + [[9|5]]x − [[3|25]]'
      - 'Remainder: [[191|25]]'
    caption: The last bottom number stays separate from the quotient coefficients.
  asks: Find the quotient and remainder for the given divisor.
  plan: Use three fifths in the box. Divide the quotient coefficients by five; keep the remainder.
```

## Flash cards

```quarry-flash
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/flash/you-divide-by-x-5
  q: You divide by x + 5 using synthetic division. What number goes in the box?
  a: −5. The divisor must be read as x − c, and x + 5 is x − (−5), so c = −5. The number in the box always has the opposite sign from the one you see in the divisor.
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/flash/what-row-of-coefficients-do-you
  q: What row of coefficients do you write for x³ − 4x + 7, and why?
  a: "1, 0, −4, 7. There is no x² term, so a 0 holds its spot, the same way the 0 in 1,074 holds the hundreds place. Without it, every later number lands in the wrong column."
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/flash/a-dividend-of-degree-3-gives
  q: A dividend of degree 3 gives the bottom row 2, −1, 5, 9. What are the quotient and the remainder?
  a: |-
    Quotient: 2x² − x + 5
    Remainder: 9
    The last number is the remainder. The numbers before it are the coefficients of the quotient, which starts one power lower than the dividend.
- id: college-algebra/dividing-polynomials/synthetic-division-by-x-c/flash/long-division-subtracts-at-every-step
  q: Long division subtracts at every step. Why does synthetic division add instead?
  a: Long division multiplies by −c and then subtracts, which is the same as adding c times the number. Putting c in the box flips the sign once, at the start, so every step after that is multiply by c, then add.
```

## What to keep

- For a test, be ready to divide by x − c with a fractional c and by ax + b. State Q and R, then verify P = DQ + R.
