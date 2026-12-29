---
id: "6b3f6f62-b1e3-5457-b626-9c528b8a240c"
slug: dividing-by-a-divisor-of-degree-two
title: Dividing by a divisor of degree two
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Dividing by a divisor of degree two

## In plain words

**The big picture.** Divide by a quadratic expression using long division. The remainder must have lower degree than the divisor, so it can contain x. After the synthetic shortcut, return to the full terms here; next, use a zero remainder to identify factors.

A remainder is what cannot fill another group. With a quadratic divisor, its degree must be below two. That means an x term can belong in the remainder. Use long division: divide the leading terms, multiply the whole divisor, subtract and bring down. A quadratic divisor needs more information than the one-number synthetic box holds.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - (2x³ + 5x² + x + 4) ÷ (x² + x − 2)
  - 'Round 1: 2x³ ÷ x² = 2x'
  - "2x(x² + x − 2) = 2x³ + 2x² − 4x"
  - 'Subtract, bring down: 3x² + 5x + 4'
  - 'Round 2: 3x² ÷ x² = 3'
  - "3(x² + x − 2) = 3x² + 3x − 6"
  - 'Subtract: 2x + 10, degree 1 < 2, stop'
  - Quotient 2x + 3, remainder 2x + 10
caption: Notice that the loop runs twice and stops as soon as what is left has degree below 2, even though an x term remains.
```

## Why it works

Each subtraction cancels the leading term. An x² or higher term allows another round because its leading term can be divided by x². When all terms are down and only a linear expression remains, x ÷ x² would put x in the denominator. Stop there: the quotient must be a polynomial.

## The rule

Use long division for a quadratic divisor. Stop when all terms are down and the remainder is zero or has degree below two. The remainder may be mx + n, a constant or zero.

## How to do it

1. Use the quadratic-divisor rule to choose long division for (2x³ + 5x² + x + 4) ÷ (x² + x − 2). Both polynomials have every power in descending order, so no zero placeholders are needed.
2. Use the leading-term division rule: 2x³ ÷ x² = 2x. Write 2x in the quotient because its product with x² cancels the cubic term.
3. Use the distributive rule to multiply the whole divisor: 2x(x² + x − 2) = 2x³ + 2x² − 4x. Every divisor term must be included.
4. Use the subtraction rule on the whole row: (2x³ + 5x² + x) − (2x³ + 2x² − 4x) = 3x² + 5x. In particular, x − (−4x) = 5x. Bring down +4 to include the last dividend term.
5. Apply the degree rule: 3x² + 5x + 4 has the same degree as the divisor, so divide again. Use 3x² ÷ x² = 3 and multiply 3(x² + x − 2) = 3x² + 3x − 6 to cancel the next highest power.
6. Use whole-row subtraction: (3x² + 5x + 4) − (3x² + 3x − 6) = 2x + 10. Subtracting −6 adds 6, so the constant is 10.
7. Use the stopping rule: all terms are down and 2x + 10 has degree 1, below 2. The quotient is 2x + 3 and the remainder is 2x + 10; a remainder can contain x when the divisor is quadratic.
8. Check with P = D × Q + R: (x² + x − 2)(2x + 3) = 2x³ + 5x² − x − 6. Add 2x + 10 to get 2x³ + 5x² + x + 4. Every term matches the dividend.

## Table

```quarry-table
head:
- Divisor
- Method that works
- Form of the remainder
rows:
- - x − c (degree one)
  - synthetic division, or long division
  - a plain number
- - degree two, such as x² + x − 2 or x² + 4
  - long division (the x − c table does not apply)
  - mx + n (an x term plus a number)
```

## Worked example

```quarry-example
title: A third degree dividend and a divisor with three terms
q: Divide 2x³ + 5x² + x + 4 by x² + x − 2. Give the quotient and the remainder.
steps:
- do: 'Say what is asked: find how many times x² + x − 2 goes into 2x³ + 5x² + x + 4 (the quotient) and what is left over (the remainder).'
  because: Naming the two things you are looking for tells you when you are done.
- do: 'Look at the divisor: x² + x − 2 has degree 2. Choose long division.'
  because: The synthetic table fits a linear divisor, with quotient scaling for ax + b. A divisor of degree two needs long division.
- do: Check the order and the powers. The dividend has x³, x², x and a number. The divisor has x², x and a number. No placeholders are needed.
  because: Every power needs its own column so that like terms line up when you subtract.
- do: 'Predict: the quotient will have degree 3 − 2 = 1.'
  because: 'Dividing by x² lowers the degree by 2. This tells you to expect two rounds: an x term and a number.'
- do: 'Round 1, divide the leading terms: 2x³ ÷ x² = 2x. Write 2x in the quotient.'
  because: "2 ÷ 1 = 2, and x³ ÷ x² = x. Matching the leading terms is what makes them cancel."
- do: 'Multiply the whole divisor by 2x: 2x(x² + x − 2) = 2x³ + 2x² − 4x.'
  because: The 2x counts copies of the entire divisor, so all three terms are multiplied.
- do: 'Subtract the whole row: (2x³ + 5x² + x) − (2x³ + 2x² − 4x) = 3x² + 5x.'
  because: "2x³ − 2x³ = 0. 5x² − 2x² = 3x². x − (−4x) = x + 4x = 5x."
- do: Bring down the + 4. What is left is 3x² + 5x + 4.
  because: The 4 has not been used yet. The degree of what is left is 2, which is not less than 2, so another round is needed.
- do: 'Round 2, divide the leading terms: 3x² ÷ x² = 3. Write + 3 in the quotient.'
  because: x² goes into 3x² three times.
- do: 'Multiply the whole divisor by 3: 3(x² + x − 2) = 3x² + 3x − 6.'
  because: Again, all three terms of the divisor are multiplied.
- do: 'Subtract the whole row: (3x² + 5x + 4) − (3x² + 3x − 6) = 2x + 10.'
  because: "3x² − 3x² = 0. 5x − 3x = 2x. 4 − (−6) = 4 + 6 = 10."
- do: Stop. The remainder is 2x + 10.
  because: Its degree is 1, and 1 < 2. There is nothing left to bring down, and x² does not go into 2x.
a: |-
  Quotient: 2x + 3
  Remainder: 2x + 10
  In the division algorithm form: 2x³ + 5x² + x + 4 = (x² + x − 2)(2x + 3) + (2x + 10)
check: 'Multiply back: (x² + x − 2)(2x + 3) = 2x³ + 3x² + 2x² + 3x − 4x − 6 = 2x³ + 5x² − x − 6. Add the remainder 2x + 10 to get 2x³ + 5x² + x + 4, which is the dividend. A second check with a number: at x = 2 the dividend is 16 + 20 + 2 + 4 = 42, the divisor is 4, the quotient is 7 and the remainder is 14, and 4 × 7 + 14 = 42.'
visual:
  kind: balance
  params:
    left: P
    right: D × Q + R
  caption: P is the dividend, D the divisor, Q the quotient and R the remainder. The scale shows P = D × Q + R.
id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/example
asks: Find the quotient and the remainder, which may contain x.
plan: Use long division. Cancel the cubic term, then the quadratic term; check by multiplying back.
```

## The trap

Wrong: subtract only two terms of a three-term product. Right: change all three signs, then add.

## Other ways to see it

```quarry-ways
- label: With whole numbers
  text: 'Divide 47 by 5: it goes in 9 times (45) with 2 left over. The remainder 2 is smaller than 5. Now divide 47 by 12: it goes in 3 times (36) with 11 left over. The remainder 11 has two digits, and that is correct, because 11 is still smaller than 12. A bigger divisor leaves room for a bigger remainder. In the same way, a divisor of degree one leaves a plain number, and a divisor of degree two can leave an x term plus a number.'
- label: As a picture
  text: 'Think of divisor × quotient as a multiplication grid, laid out like a rectangle, where a part may be negative. With divisor x² + 4 and quotient 2x − 3, the four parts of the grid are 2x³, 8x, −3x² and −12, which add up to 2x³ − 3x² + 8x − 12. The dividend 2x³ − 3x² + 5x + 1 is the grid''s total plus a leftover piece, −3x + 13. The leftover is the remainder: the part of the dividend the grid does not account for.'
  visual:
    kind: area
    params:
      rows:
      - "2x"
      - −3
      cols:
      - x²
      - "4"
      cells:
      - - "2x³"
        - "8x"
      - - −3x²
        - −12
    caption: Notice that the four signed parts add up to the divisor times the quotient, and whatever the dividend has beyond them is the remainder.
- label: Put x = 10
  text: 'Take the worked example below and replace x with 10. The dividend 2x³ + 5x² + x + 4 becomes 2,514. The divisor x² + x − 2 becomes 108. The quotient 2x + 3 becomes 23, and the remainder 2x + 10 becomes 30. Now it is whole number division: 108 × 23 = 2,484, and 2,484 + 30 = 2,514. The remainder 30 has two digits, and that is fine, because 30 is smaller than 108.'
- label: Rule of thumb
  text: Look at the divisor first. If it is x − c, the shortcut table works. If it has an x² in it, use long division. Then keep going while a term is still waiting to come down or you can still see an x² or a higher power in what is left. When every term is down and the highest power left is x, or only a number is left, stop. What you are holding is the remainder.
```

## Ways to say and write it

```quarry-forms
words: 'Say: divide by a degree two divisor with long division, and stop when the leftover is 0 or has degree below 2.'
sentence: When a polynomial is divided by a divisor of degree two, the quotient has degree two less than the dividend (for a dividend of degree 2 or more), and the remainder is at most an x term plus a number.
math:
- divisor ax² + bx + c, with a ≠ 0
- dividend = (ax² + bx + c) × quotient + (mx + n)
- remainder = 0, or degree of remainder < 2
- degree of quotient = degree of dividend − 2, when the dividend has degree ≥ 2
analogy: 'Packing eggs into cartons of 12: the leftover can be as many as 11 eggs, as long as it is less than one full carton.'
visual:
  kind: note
  params:
    lines:
    - dividend = divisor × quotient + remainder
    - 'divisor: degree 2, such as x² + x − 2'
    - 'quotient: degree of dividend − 2 (dividend degree ≥ 2)'
    - 'remainder: mx + n, 0 or degree < 2'
    - m or n may be 0
  caption: Notice that the remainder is allowed to keep an x term, because it only has to be 0 or have a lower degree than the divisor.
```

## Strategy

```quarry-strategy
title: 'What it asks: divide by a quadratic polynomial'
steps:
- Choose long division and align every power in both polynomials.
- Divide the leading terms. If the dividend has degree at least two, its degree minus two is the quotient's degree.
- Multiply the quotient term by the whole divisor and subtract the whole row.
- Bring down the next term. Keep zero quotient places when a power is skipped.
- Stop when all terms are down and no x² or higher power remains.
- Check both the identity and the remainder's degree.
```

## Common mistakes

```quarry-counter
- wrong: Dividing x³ + 2x² − x + 3 by x² − 4 with a synthetic division table, using 4 as the number in the corner. The table gives 1, 6, 23 and 95, read as quotient x² + 6x + 23 and remainder 95.
  why: 'Synthetic division is built for a divisor of the form x − c. That table divided by x − 4, not by x² − 4. A warning sign: the quotient should have degree 3 − 2 = 1, and x² + 6x + 23 has degree 2.'
  right: 'Use long division with the divisor written as x² + 0x − 4. Round 1 gives x, round 2 gives 2. Quotient: x + 2. Remainder: 3x + 11. Check: (x² − 4)(x + 2) = x³ + 2x² − 4x − 8, and adding 3x + 11 gives x³ + 2x² − x + 3.'
- wrong: In the worked example, stopping after the first round and reporting quotient 2x with remainder 3x² + 5x + 4.
  why: The degree of 3x² + 5x + 4 is 2, which is not less than the degree of the divisor. The x² of the divisor still goes into 3x² three times, so the division is not finished.
  right: Run one more round. The quotient becomes 2x + 3 and the remainder becomes 2x + 10, which has degree 1.
- wrong: Carrying on after the remainder 2x + 10 by dividing 2x by x² and writing [[2|x]] in the quotient.
  why: A quotient must be a polynomial, and [[2|x]] has x in the bottom of a fraction. Once the degree of what is left is less than 2, the loop is over.
  right: Stop at 2x + 10 and call it the remainder. A remainder with an x in it is a complete, correct answer here.
- wrong: Dividing 2x³ − 3x² + 5x + 1 by x² + 4, writing 2x(x² + 4) = 2x³ + 8x, placing the 8x under −3x², and subtracting to get −11x².
  why: "8x and −3x² are not like terms, so they cannot be subtracted from each other. The divisor has no x term, and without a placeholder the 8x slid into the wrong column."
  right: Write the divisor as x² + 0x + 4. The product is 2x³ + 0x² + 8x, so 8x sits under 5x, and 5x − 8x = −3x. The x² column gives −3x² − 0x² = −3x².
```

## Tips

- Trick: keep the multiplication rows. Add them and the remainder to check the dividend.
- A degree-three dividend gives a linear quotient; a degree-four dividend gives a quadratic quotient.
- Use zero placeholders in the divisor too: x² + 4 becomes x² + 0x + 4.
- An x term in the remainder is allowed. Its degree is below the divisor's degree two.
- A numerical substitution is a spot check. Multiplication and the degree test give the full check.

## Reminders

```quarry-remind
- skill: Degree
  text: The degree is the highest power of x. The degree of 3x² + 5x + 4 is 2, the degree of 2x + 10 is 1, and the degree of a plain number such as 7 is 0.
- skill: Dividing leading terms
  text: 'Divide the numbers and subtract the exponents: 6x^{4} ÷ 2x² = 3x², and 2x³ ÷ x² = 2x.'
- skill: Subtracting a negative
  text: 'Subtracting a negative is the same as adding: 4 − (−6) = 4 + 6 = 10, and x − (−4x) = 5x.'
- skill: Zero placeholders
  text: 'Write a missing power with a 0 in front so it keeps its column: x³ − 4 is x³ + 0x² + 0x − 4.'
- skill: Multiplying polynomials
  text: 'Multiply every term of one by every term of the other, then collect like terms: (x² + 4)(2x − 3) = 2x³ − 3x² + 8x − 12.'
- skill: The division algorithm
  text: 'dividend = divisor × quotient + remainder. With whole numbers: 47 = 12 × 3 + 11.'
- skill: Where synthetic division fits
  text: The shortcut table needs a divisor of the form x − c, such as x − 3 (c = 3) or x + 2 (c = −2). It does not fit x² + x − 2.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one subtraction'
  q: Divide x² + 5x + 7 by x² + 2x + 1.
  steps:
  - do: 'Say what is asked: how many times does x² + 2x + 1 go into x² + 5x + 7, and what is left over?'
    because: Those two answers are the quotient and the remainder.
  - do: 'Divide the leading terms: x² ÷ x² = 1. Write 1 in the quotient.'
    because: The dividend and the divisor have the same degree, so the quotient is a plain number. Both leading coefficients are 1, so that number is 1.
  - do: 'Multiply: 1 × (x² + 2x + 1) = x² + 2x + 1.'
    because: One copy of the divisor is the divisor itself.
  - do: 'Subtract the whole row: (x² + 5x + 7) − (x² + 2x + 1) = 3x + 6.'
    because: x² − x² = 0. 5x − 2x = 3x. 7 − 1 = 6.
  - do: Stop. The remainder is 3x + 6.
    because: Its degree is 1, and 1 < 2.
  a: |-
    Quotient: 1
    Remainder: 3x + 6
  check: 'Multiply back: (x² + 2x + 1) × 1 + (3x + 6) = x² + 5x + 7, the dividend. With a number: at x = 1 the dividend is 13, the divisor is 4, the remainder is 9, and 4 × 1 + 9 = 13.'
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/ladder/rung-1-one-round-almost-trivial
  asks: Find a polynomial quotient and a remainder of degree below two.
  plan: Divide the leading terms once, subtract the whole divisor and check the leftover degree.
- title: 'Rung 2: two rounds, all plus signs'
  q: Divide x³ + 4x² + 7x + 8 by x² + x + 2.
  steps:
  - do: 'Say what is asked: find the quotient and the remainder. Both polynomials are in descending powers with no power missing.'
    because: No placeholders are needed, so the columns already line up.
  - do: 'Round 1: x³ ÷ x² = x. Write x in the quotient.'
    because: Match the leading terms.
  - do: 'Multiply: x(x² + x + 2) = x³ + x² + 2x.'
    because: Multiply every term of the divisor by x.
  - do: 'Subtract: (x³ + 4x² + 7x) − (x³ + x² + 2x) = 3x² + 5x. Bring down + 8 to get 3x² + 5x + 8.'
    because: x³ cancels. 4x² − x² = 3x². 7x − 2x = 5x. The degree is still 2, so go again.
  - do: 'Round 2: 3x² ÷ x² = 3. Write + 3 in the quotient.'
    because: Match the leading terms again.
  - do: 'Multiply: 3(x² + x + 2) = 3x² + 3x + 6.'
    because: Multiply every term of the divisor by 3.
  - do: 'Subtract: (3x² + 5x + 8) − (3x² + 3x + 6) = 2x + 2. Stop.'
    because: "3x² cancels. 5x − 3x = 2x. 8 − 6 = 2. The degree of 2x + 2 is 1, and 1 < 2."
  a: |-
    Quotient: x + 3
    Remainder: 2x + 2
  check: 'Multiply back: (x² + x + 2)(x + 3) = x³ + 3x² + x² + 3x + 2x + 6 = x³ + 4x² + 5x + 6. Add 2x + 2 to get x³ + 4x² + 7x + 8, the dividend. With a number: at x = 2 the dividend is 8 + 16 + 14 + 8 = 46, the divisor is 8, the quotient is 5, the remainder is 6, and 8 × 5 + 6 = 46.'
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/ladder/rung-2-two-rounds-all-plus-signs
  asks: Find a polynomial quotient and a remainder of degree below two.
  plan: Cancel the cubic term, bring down the constant, then cancel the quadratic term.
- title: 'Rung 3: minus signs in the divisor'
  q: Divide 3x³ − 4x² + 7x − 5 by x² − 2x + 3.
  steps:
  - do: 'Say what is asked: find the quotient and the remainder. No power is missing in either polynomial.'
    because: The setup is the same as before. The new difficulty is subtracting negative terms.
  - do: 'Round 1: 3x³ ÷ x² = 3x. Write 3x in the quotient.'
    because: "3 ÷ 1 = 3 and x³ ÷ x² = x."
  - do: 'Multiply: 3x(x² − 2x + 3) = 3x³ − 6x² + 9x.'
    because: "3x × (−2x) = −6x², and 3x × 3 = 9x."
  - do: 'Subtract: (3x³ − 4x² + 7x) − (3x³ − 6x² + 9x) = 2x² − 2x. Bring down − 5 to get 2x² − 2x − 5.'
    because: "3x³ cancels. −4x² − (−6x²) = −4x² + 6x² = 2x². 7x − 9x = −2x."
  - do: 'Round 2: 2x² ÷ x² = 2. Write + 2 in the quotient.'
    because: The degree of what is left is 2, so one more round is needed.
  - do: 'Multiply: 2(x² − 2x + 3) = 2x² − 4x + 6.'
    because: Multiply every term of the divisor by 2.
  - do: 'Subtract: (2x² − 2x − 5) − (2x² − 4x + 6) = 2x − 11. Stop.'
    because: "2x² cancels. −2x − (−4x) = −2x + 4x = 2x. −5 − 6 = −11. The degree is 1, and 1 < 2."
  a: |-
    Quotient: 3x + 2
    Remainder: 2x − 11
  check: 'Multiply back: (x² − 2x + 3)(3x + 2) = 3x³ + 2x² − 6x² − 4x + 9x + 6 = 3x³ − 4x² + 5x + 6. Add 2x − 11 to get 3x³ − 4x² + 7x − 5, the dividend. With a number: at x = 1 the dividend is 3 − 4 + 7 − 5 = 1, the divisor is 2, the quotient is 5, the remainder is −9, and 2 × 5 + (−9) = 1.'
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/ladder/rung-3-minus-signs-in-the-divisor
  asks: Find a polynomial quotient and a remainder of degree below two.
  plan: Change every sign when subtracting each product, including negative terms.
- title: 'Rung 4: a divisor with a missing x term'
  q: Divide 2x³ − 3x² + 5x + 1 by x² + 4.
  steps:
  - do: 'Say what is asked: find the quotient and the remainder. The divisor x² + 4 has no x term, so write it as x² + 0x + 4.'
    because: The 0x holds the x column open. Without it, the products slide into the wrong columns.
  - do: 'Round 1: 2x³ ÷ x² = 2x. Write 2x in the quotient.'
    because: Match the leading terms.
  - do: 'Multiply: 2x(x² + 0x + 4) = 2x³ + 0x² + 8x.'
    because: The 8x is an x term. It belongs under 5x, not under −3x².
  - do: 'Subtract: (2x³ − 3x² + 5x) − (2x³ + 0x² + 8x) = −3x² − 3x. Bring down + 1 to get −3x² − 3x + 1.'
    because: "2x³ cancels. −3x² − 0x² = −3x². 5x − 8x = −3x."
  - do: 'Round 2: −3x² ÷ x² = −3. Write − 3 in the quotient.'
    because: The leading term left is negative, so this piece of the quotient is negative.
  - do: 'Multiply: −3(x² + 0x + 4) = −3x² + 0x − 12.'
    because: −3 × 4 = −12.
  - do: 'Subtract: (−3x² − 3x + 1) − (−3x² + 0x − 12) = −3x + 13. Stop.'
    because: −3x² cancels. −3x − 0x = −3x. 1 − (−12) = 1 + 12 = 13. The degree is 1, and 1 < 2.
  a: |-
    Quotient: 2x − 3
    Remainder: −3x + 13
  check: 'Multiply back, using the four parts in the picture: (x² + 4)(2x − 3) = 2x³ − 3x² + 8x − 12. Add −3x + 13 to get 2x³ − 3x² + 5x + 1, the dividend. With a number: at x = 1 the dividend is 2 − 3 + 5 + 1 = 5, the divisor is 5, the quotient is −1, the remainder is 10, and 5 × (−1) + 10 = 5.'
  visual:
    kind: area
    params:
      rows:
      - "2x"
      - −3
      cols:
      - x²
      - "4"
      cells:
      - - "2x³"
        - "8x"
      - - −3x²
        - −12
    caption: Notice that the four signed parts add up to divisor × quotient, which is the first half of the check.
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/ladder/rung-4-a-divisor-with-a-missing-x-term
  asks: Find a polynomial quotient and a remainder of degree below two.
  plan: Write the divisor as x² + 0x + 4 so all three columns line up.
- title: 'Rung 5: a fourth degree dividend with a missing term'
  q: Divide x^{4} − 3x² + 2x + 5 by x² + x − 1.
  steps:
  - do: 'Say what is asked: find the quotient and the remainder. The dividend has no x³ term, so write it as x^{4} + 0x³ − 3x² + 2x + 5.'
    because: The 0x³ keeps the x³ column open. The first subtraction needs it.
  - do: 'Predict: the quotient has degree 4 − 2 = 2, so expect three rounds.'
    because: A quotient of degree 2 has a slot for an x² term, an x term and a number, one slot a round. The x term or the number may turn out to be 0.
  - do: 'Round 1: x^{4} ÷ x² = x². Write x² in the quotient.'
    because: 'Subtract the exponents: 4 − 2 = 2.'
  - do: 'Multiply: x²(x² + x − 1) = x^{4} + x³ − x².'
    because: Multiply every term of the divisor by x².
  - do: 'Subtract: (x^{4} + 0x³ − 3x²) − (x^{4} + x³ − x²) = −x³ − 2x². Bring down + 2x to get −x³ − 2x² + 2x.'
    because: x^{4} cancels. 0x³ − x³ = −x³. −3x² − (−x²) = −3x² + x² = −2x².
  - do: 'Round 2: −x³ ÷ x² = −x. Write − x in the quotient.'
    because: The leading term left is negative.
  - do: 'Multiply: −x(x² + x − 1) = −x³ − x² + x.'
    because: −x × (−1) = +x.
  - do: 'Subtract: (−x³ − 2x² + 2x) − (−x³ − x² + x) = −x² + x. Bring down + 5 to get −x² + x + 5.'
    because: −x³ cancels. −2x² − (−x²) = −x². 2x − x = x.
  - do: 'Round 3: −x² ÷ x² = −1. Write − 1 in the quotient.'
    because: The degree of what is left is 2, so one more round is needed.
  - do: 'Multiply: −1(x² + x − 1) = −x² − x + 1.'
    because: Multiplying by −1 changes every sign.
  - do: 'Subtract: (−x² + x + 5) − (−x² − x + 1) = 2x + 4. Stop.'
    because: −x² cancels. x − (−x) = 2x. 5 − 1 = 4. The degree is 1, and 1 < 2.
  a: |-
    Quotient: x² − x − 1
    Remainder: 2x + 4
  check: 'Multiply back by taking each term of the quotient times the whole divisor: x²(x² + x − 1) = x^{4} + x³ − x². Then −x(x² + x − 1) = −x³ − x² + x. Then −1(x² + x − 1) = −x² − x + 1. Collect like terms: x^{4} + 0x³ − 3x² + 0x + 1. Add 2x + 4 to get x^{4} − 3x² + 2x + 5, the dividend. With a number: at x = 2 the dividend is 16 − 12 + 4 + 5 = 13, the divisor is 5, the quotient is 1, the remainder is 8, and 5 × 1 + 8 = 13.'
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/ladder/rung-5-a-fourth-degree-dividend-with-a-missing-term
  asks: Find a polynomial quotient and a remainder of degree below two.
  plan: Insert the missing cubic coefficient. Continue until the remainder has degree below two.
- title: 'Rung 6: a divisor that starts with 2x²'
  q: Divide 6x^{4} + x³ + 5x² + 11x − 8 by 2x² − x + 3.
  steps:
  - do: 'Say what is asked: find the quotient and the remainder. No power is missing. The quotient will have degree 4 − 2 = 2.'
    because: The new feature is the 2 in front of x². Each division of leading terms now divides the numbers as well.
  - do: 'Round 1: 6x^{4} ÷ 2x² = 3x². Write 3x² in the quotient.'
    because: "6 ÷ 2 = 3, and x^{4} ÷ x² = x²."
  - do: 'Multiply: 3x²(2x² − x + 3) = 6x^{4} − 3x³ + 9x².'
    because: Multiply every term of the divisor by 3x².
  - do: 'Subtract: (6x^{4} + x³ + 5x²) − (6x^{4} − 3x³ + 9x²) = 4x³ − 4x². Bring down + 11x to get 4x³ − 4x² + 11x.'
    because: "6x^{4} cancels. x³ − (−3x³) = 4x³. 5x² − 9x² = −4x²."
  - do: 'Round 2: 4x³ ÷ 2x² = 2x. Write + 2x in the quotient.'
    because: "4 ÷ 2 = 2, and x³ ÷ x² = x."
  - do: 'Multiply: 2x(2x² − x + 3) = 4x³ − 2x² + 6x.'
    because: Multiply every term of the divisor by 2x.
  - do: 'Subtract: (4x³ − 4x² + 11x) − (4x³ − 2x² + 6x) = −2x² + 5x. Bring down − 8 to get −2x² + 5x − 8.'
    because: "4x³ cancels. −4x² − (−2x²) = −2x². 11x − 6x = 5x."
  - do: 'Round 3: −2x² ÷ 2x² = −1. Write − 1 in the quotient.'
    because: −2 ÷ 2 = −1, and x² ÷ x² = 1.
  - do: 'Multiply: −1(2x² − x + 3) = −2x² + x − 3.'
    because: Multiplying by −1 changes every sign.
  - do: 'Subtract: (−2x² + 5x − 8) − (−2x² + x − 3) = 4x − 5. Stop.'
    because: −2x² cancels. 5x − x = 4x. −8 − (−3) = −8 + 3 = −5. The degree is 1, and 1 < 2.
  a: |-
    Quotient: 3x² + 2x − 1
    Remainder: 4x − 5
  check: 'Multiply back by taking each term of the quotient times the whole divisor: 3x²(2x² − x + 3) = 6x^{4} − 3x³ + 9x². Then 2x(2x² − x + 3) = 4x³ − 2x² + 6x. Then −1(2x² − x + 3) = −2x² + x − 3. Collect like terms: 6x^{4} + x³ + 5x² + 7x − 3. Add 4x − 5 to get 6x^{4} + x³ + 5x² + 11x − 8, the dividend. With a number: at x = 1 the dividend is 6 + 1 + 5 + 11 − 8 = 15, the divisor is 4, the quotient is 4, the remainder is −1, and 4 × 4 + (−1) = 15.'
  id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/ladder/rung-6-a-divisor-that-starts-with-2x2
  asks: Find a polynomial quotient and a remainder of degree below two.
  plan: Divide coefficients as well as powers at each round. Check with the original divisor.
```

## Flash cards

```quarry-flash
- id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/flash/your-divisor-is-x2-x
  q: Your divisor is x² + x − 2. Do you use synthetic division or long division, and why?
  a: |-
    Long division.
    The usual synthetic table is set up for a divisor of the form x − c. It carries one number, c, and this divisor has more than one to track.
- id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/flash/when-you-divide-by-a-divisor
  q: When you divide by a divisor of degree two, when does the divide, multiply, subtract, bring down loop stop?
  a: |-
    When every term has been brought down and what is left is 0 or has degree less than 2, meaning no x² or higher power.
    That leftover is the remainder. It has the form mx + n, so it may still contain an x, such as 2x + 10. Like eggs that cannot fill one more carton of 12, it only has to be 0 or of lower degree than the divisor.
- id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/flash/the-dividend-has-degree-5-and
  q: The dividend has degree 5 and the divisor has degree 2. What is the degree of the quotient?
  a: "3.\nThe degree of the quotient is the degree of the dividend minus 2, and 5 − 2 = 3."
- id: college-algebra/dividing-polynomials/dividing-by-a-divisor-of-degree-two/flash/the-last-subtraction-is-3x2
  q: The last subtraction is (3x² + 5x + 4) − (3x² + 3x − 6). What is the remainder, and what is the tempting wrong answer?
  a: |-
    The remainder is 2x + 10.
    Change the sign of every term in the row, then add: 5x − 3x = 2x and 4 − (−6) = 10.
    The tempting slip is 4 + (−6) = −2, which gives the wrong remainder 2x − 2.
```

## More pictures

```quarry-visuals
- kind: balance
  params:
    left: "2x³ + 5x² + x + 4"
    right: (x² + x − 2)(2x + 3) + (2x + 10)
  caption: The linear remainder 2x + 10 completes the dividend.
```

![The linear remainder 2x + 10 completes the dividend.](./assets/diagrams/dividing-by-a-divisor-of-degree-two-picture-1.svg)
