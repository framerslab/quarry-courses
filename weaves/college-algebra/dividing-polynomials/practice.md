---
id: "0a5e0647-4f61-5024-be4e-b31aed0111fd"
slug: practice
title: 'Dividing polynomials: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Dividing polynomials: practice

## Worked examples

```quarry-examples
- title: Long division by 2x − 3 with a missing term
  q: 'Divide 6x³ − 5x² + 4 by 2x − 3. In plain words: find how many times 2x − 3 fits into 6x³ − 5x² + 4 (the quotient) and what is left over (the remainder).'
  steps:
  - do: Choose long division.
    because: Long division works directly with the original divisor 2x − 3. Synthetic division is another choice if you use c = 3/2 and divide the table quotient by 2, as taught in the synthetic lesson.
  - do: Rewrite the dividend as 6x³ − 5x² + 0x + 4.
    because: There is no x term. The 0x holds that column so like terms stay lined up.
  - do: 'Divide the leading terms: 6x³ ÷ 2x = 3x². Write 3x² as the first term of the quotient.'
    because: "6 ÷ 2 = 3 and x³ ÷ x = x². Matching the leading terms is what removes the highest power."
  - do: 'Multiply and subtract: 3x²(2x − 3) = 6x³ − 9x². Subtracting from 6x³ − 5x² leaves 4x².'
    because: The x³ terms cancel, and −5x² − (−9x²) = −5x² + 9x² = 4x². Subtracting a negative is adding.
  - do: 'Bring down 0x to get 4x² + 0x. Divide the leading terms: 4x² ÷ 2x = 2x. Write + 2x in the quotient.'
    because: The leftover still has degree 2, which is not lower than the degree of the divisor, so the loop repeats.
  - do: 'Multiply and subtract: 2x(2x − 3) = 4x² − 6x. Subtracting from 4x² + 0x leaves 6x.'
    because: The x² terms cancel, and 0x − (−6x) = 6x. The 0x placeholder gave the −6x a column to sit in.
  - do: 'Bring down 4 to get 6x + 4. Divide the leading terms: 6x ÷ 2x = 3. Write + 3 in the quotient.'
    because: The leftover has degree 1, the same as the divisor, so one more round fits.
  - do: 'Multiply and subtract: 3(2x − 3) = 6x − 9. Subtracting from 6x + 4 leaves 13.'
    because: The x terms cancel, and 4 − (−9) = 4 + 9 = 13.
  - do: Stop. The quotient is 3x² + 2x + 3 and the remainder is 13.
    because: "13 has degree 0, which is lower than the degree 1 of the divisor, so 2x − 3 does not fit again."
  - do: 'Write the result with the division algorithm: 6x³ − 5x² + 4 = (2x − 3)(3x² + 2x + 3) + 13.'
    because: Dividend = divisor × quotient + remainder is the form that can be checked by multiplying.
  a: |-
    Quotient: 3x² + 2x + 3
    Remainder: 13
    6x³ − 5x² + 4 = (2x − 3)(3x² + 2x + 3) + 13
  check: 'Multiply back: (2x − 3)(3x² + 2x + 3) = 6x³ + 4x² + 6x − 9x² − 6x − 9 = 6x³ − 5x² − 9. Adding the remainder 13 gives 6x³ − 5x² + 4, the dividend. A number test with x = 1 agrees: the dividend is 6 − 5 + 4 = 5, and (2 − 3)(3 + 2 + 3) + 13 = −8 + 13 = 5.'
  id: college-algebra/dividing-polynomials/example/long-division-by-2x-3-with-a-missing-term
- title: Synthetic division by x + 6, then finish the factoring
  q: 'Show that x + 6 is a factor of x³ − 28x + 48, then factor the polynomial completely. In plain words: divide by x + 6 and see whether the remainder is 0. If it is, break the quotient into factors too.'
  steps:
  - do: Choose synthetic division and find c. Write x + 6 as x − (−6), so c = −6.
    because: 'Synthetic division works for a divisor x − c. The value c is the number that makes the divisor zero: −6 + 6 = 0.'
  - do: 'List the coefficients of the dividend with a zero for the missing term: 1, 0, −28, 48.'
    because: x³ − 28x + 48 has no x² term. Without the 0, every later number would sit in the wrong column.
  - do: Bring down the first coefficient, 1, to the bottom row.
    because: The leading coefficient of the quotient is the leading coefficient of the dividend when the divisor starts with a plain x.
  - do: 'Multiply 1 × (−6) = −6, write it under the 0, and add: 0 + (−6) = −6.'
    because: Each round is multiply by c, then add the column. Adding replaces the subtracting of long division because c already carries the opposite sign.
  - do: 'Multiply −6 × (−6) = 36, write it under −28, and add: −28 + 36 = 8.'
    because: A negative times a negative is positive.
  - do: 'Multiply 8 × (−6) = −48, write it under 48, and add: 48 + (−48) = 0.'
    because: This last column gives the remainder.
  - do: Read the bottom row 1, −6, 8, 0. The quotient is x² − 6x + 8 and the remainder is 0.
    because: The quotient has degree one less than the dividend, so the first three numbers go with x², x and the plain number. The last number is the remainder.
  - do: Write x³ − 28x + 48 = (x + 6)(x² − 6x + 8).
    because: With a remainder of 0, the division algorithm says dividend = divisor × quotient, so the divisor is a factor.
  - do: 'Factor the quotient: x² − 6x + 8 = (x − 2)(x − 4).'
    because: You need two numbers that multiply to 8 and add to −6. Those are −2 and −4.
  a: |-
    The remainder is 0, so x + 6 is a factor.
    x³ − 28x + 48 = (x + 6)(x − 2)(x − 4)
  check: 'Multiply back the first two pieces: (x + 6)(x² − 6x + 8) = x³ − 6x² + 8x + 6x² − 36x + 48 = x³ − 28x + 48. A number test with x = 1 agrees: the polynomial gives 1 − 28 + 48 = 21, and the factors give (7)(−1)(−3) = 21.'
  visual:
    kind: note
    params:
      lines:
      - divide by x + 6, so c = −6
      - 'coefficients: 1, 0, −28, 48'
      - 'products: −6, 36, −48'
      - 'sums: 1, −6, 8, 0'
      - quotient x² − 6x + 8, remainder 0
    caption: Notice the 0 in the coefficient row for the missing x² term, and the 0 at the end of the sums that marks a factor.
  id: college-algebra/dividing-polynomials/example/synthetic-division-by-x-6-then-finish-the-factoring
- title: Dividing by x² + x − 1 when the dividend has a missing term
  q: 'Divide x^{4} − 3x² + 5x − 2 by x² + x − 1. In plain words: find the quotient and the remainder when the divisor has degree two.'
  steps:
  - do: Choose long division.
    because: The divisor has degree two. This synthetic table handles linear divisors; a quadratic needs long division.
  - do: Rewrite the dividend as x^{4} + 0x³ − 3x² + 5x − 2.
    because: There is no x³ term, and the work will produce x³ terms that need a column.
  - do: 'Divide the leading terms: x^{4} ÷ x² = x². Write x² in the quotient.'
    because: 'When you divide powers of x you subtract the exponents: 4 − 2 = 2.'
  - do: 'Multiply and subtract: x²(x² + x − 1) = x^{4} + x³ − x². Subtracting from x^{4} + 0x³ − 3x² leaves −x³ − 2x².'
    because: "0x³ − x³ = −x³, and −3x² − (−x²) = −3x² + x² = −2x². Every term of the product is subtracted, not only the first."
  - do: 'Bring down 5x to get −x³ − 2x² + 5x. Divide the leading terms: −x³ ÷ x² = −x. Write − x in the quotient.'
    because: The leftover has degree 3, still not lower than 2, so the loop repeats.
  - do: 'Multiply and subtract: −x(x² + x − 1) = −x³ − x² + x. Subtracting leaves −x² + 4x.'
    because: −2x² − (−x²) = −x², and 5x − x = 4x.
  - do: 'Bring down −2 to get −x² + 4x − 2. Divide the leading terms: −x² ÷ x² = −1. Write − 1 in the quotient.'
    because: The leftover has degree 2, equal to the degree of the divisor, so one more round fits.
  - do: 'Multiply and subtract: −1(x² + x − 1) = −x² − x + 1. Subtracting leaves 5x − 3.'
    because: "4x − (−x) = 5x, and −2 − 1 = −3."
  - do: Stop. The quotient is x² − x − 1 and the remainder is 5x − 3.
    because: "5x − 3 has degree 1, which is lower than the degree 2 of the divisor. A remainder may contain x when the divisor has degree two."
  - do: 'Write the result: x^{4} − 3x² + 5x − 2 = (x² + x − 1)(x² − x − 1) + 5x − 3.'
    because: This is the division algorithm form, ready to check.
  a: |-
    Quotient: x² − x − 1
    Remainder: 5x − 3
    x^{4} − 3x² + 5x − 2 = (x² + x − 1)(x² − x − 1) + 5x − 3
  check: 'Multiply back, one row for each term of the divisor: x²(x² − x − 1) = x^{4} − x³ − x², then x(x² − x − 1) = x³ − x² − x, then −1(x² − x − 1) = −x² + x + 1. The rows add to x^{4} − 3x² + 1. Adding the remainder 5x − 3 gives x^{4} − 3x² + 5x − 2, the dividend. A number test with x = 2 agrees: the dividend is 16 − 12 + 10 − 2 = 12, and (5)(1) + 7 = 12.'
  id: college-algebra/dividing-polynomials/example/dividing-by-x2-x-1-when-the-dividend-has-a-missing-term
- title: Rebuilding the dividend, then confirming with synthetic division
  q: 'A polynomial is divided by x − 2. The quotient is x² + 3x − 1 and the remainder is 4. Find the polynomial. In plain words: you know the divisor, the quotient and the leftover. Find what was divided.'
  steps:
  - do: 'Write the division algorithm: dividend = divisor × quotient + remainder.'
    because: 'It ties the four parts together: the divisor, the quotient and the remainder build the dividend, and dividing the dividend by the divisor gives the other two.'
  - do: 'Fill in the known parts: dividend = (x − 2)(x² + 3x − 1) + 4.'
    because: The divisor is x − 2, the quotient is x² + 3x − 1 and the remainder is 4.
  - do: 'Multiply x by each term of the quotient: x³ + 3x² − x.'
    because: Every term of the binomial multiplies every term of the other bracket.
  - do: 'Multiply −2 by each term of the quotient: −2x² − 6x + 2.'
    because: The second term of x − 2 is −2, and −2 × (−1) = 2.
  - do: 'Collect like terms: x³ + 3x² − 2x² − x − 6x + 2 = x³ + x² − 7x + 2.'
    because: "3x² − 2x² = x² and −x − 6x = −7x."
  - do: 'Add the remainder: x³ + x² − 7x + 2 + 4 = x³ + x² − 7x + 6.'
    because: The remainder is added after the multiplication. It is the part that the divisor did not cover.
  a: x³ + x² − 7x + 6
  check: Divide the answer by x − 2 with synthetic division, using c = 2 and the coefficients 1, 1, −7, 6. Bring down 1. Then 1 × 2 = 2 and 1 + 2 = 3. Then 3 × 2 = 6 and −7 + 6 = −1. Then −1 × 2 = −2 and 6 + (−2) = 4. The sums are 1, 3, −1, 4, which read as quotient x² + 3x − 1 and remainder 4, the values the question gave.
  visual:
    kind: note
    params:
      lines:
      - divide by x − 2, so c = 2
      - 'coefficients: 1, 1, −7, 6'
      - 'products: 2, 6, −2'
      - 'sums: 1, 3, −1, 4'
      - quotient x² + 3x − 1, remainder 4
    caption: Notice that the sums return the quotient and the remainder the question started with.
  id: college-algebra/dividing-polynomials/example/rebuilding-the-dividend-then-confirming-with-synthetic-division
- title: A factor of degree two found by long division
  q: 'Is x² + 1 a factor of x^{4} + 2x³ − 2x² + 2x − 3? If it is, factor the polynomial as far as real numbers allow. In plain words: divide by x² + 1 and see whether the remainder is 0. If it is, try to factor the quotient as well.'
  steps:
  - do: Choose long division, and write the divisor as x² + 0x + 1.
    because: The divisor has degree two, so synthetic division does not apply. The 0x keeps the x column of each product in line.
  - do: 'Divide the leading terms: x^{4} ÷ x² = x². Write x² in the quotient.'
    because: Matching the leading terms removes the highest power.
  - do: 'Multiply and subtract: x²(x² + 0x + 1) = x^{4} + 0x³ + x². Subtracting from x^{4} + 2x³ − 2x² leaves 2x³ − 3x².'
    because: "2x³ − 0x³ = 2x³, and −2x² − x² = −3x²."
  - do: 'Bring down 2x to get 2x³ − 3x² + 2x. Divide the leading terms: 2x³ ÷ x² = 2x. Write + 2x in the quotient.'
    because: The leftover has degree 3, not yet lower than 2.
  - do: 'Multiply and subtract: 2x(x² + 0x + 1) = 2x³ + 0x² + 2x. Subtracting leaves −3x² + 0x.'
    because: −3x² − 0x² = −3x², and 2x − 2x = 0x.
  - do: 'Bring down −3 to get −3x² + 0x − 3. Divide the leading terms: −3x² ÷ x² = −3. Write − 3 in the quotient.'
    because: The leftover has degree 2, equal to the degree of the divisor, so one more round fits.
  - do: 'Multiply and subtract: −3(x² + 0x + 1) = −3x² + 0x − 3. Subtracting leaves 0.'
    because: Each term matches the leftover exactly, so nothing remains.
  - do: Write x^{4} + 2x³ − 2x² + 2x − 3 = (x² + 1)(x² + 2x − 3).
    because: The remainder is 0, so dividend = divisor × quotient and x² + 1 is a factor.
  - do: 'Factor the quotient: x² + 2x − 3 = (x + 3)(x − 1). Leave x² + 1 as it is.'
    because: "3 and −1 multiply to −3 and add to 2. For x² + 1 you would need two real numbers that multiply to 1 and add to 0, and there are none."
  a: |-
    Yes, x² + 1 is a factor, because the remainder is 0.
    x^{4} + 2x³ − 2x² + 2x − 3 = (x² + 1)(x + 3)(x − 1)
  check: 'Multiply back the first two pieces: (x² + 1)(x² + 2x − 3) = x^{4} + 2x³ − 3x² + x² + 2x − 3 = x^{4} + 2x³ − 2x² + 2x − 3. A number test with x = 2 agrees: the polynomial gives 16 + 16 − 8 + 4 − 3 = 25, and the factors give (5)(5)(1) = 25.'
  id: college-algebra/dividing-polynomials/example/a-factor-of-degree-two-found-by-long-division
```

## Traps

```quarry-traps
- 'Leaving out the zero for a missing term. Dividing x³ − 28x + 48 with the coefficients 1, −28, 48 treats it as x² − 28x + 48. Write 1, 0, −28, 48, and count the slots: degree 3 needs 4 numbers.'
- 'Subtracting only the first term in long division. The whole product is subtracted, so every sign in it changes: −5x² − (−9x²) is 4x², not −14x².'
- Using the wrong sign for c in synthetic division. Dividing by x + 6 uses c = −6, because x + 6 = x − (−6). The value c is the number that makes the divisor zero.
- Subtracting in synthetic division. In the shortcut table you multiply by c and then add. The sign change is already built into c.
- Reading an unscaled synthetic quotient as the quotient for ax + b. Use c = −b/a, divide the table quotient by a, and keep the remainder. For a divisor of degree two, use long division.
- Stopping at the wrong time. Stop only when every term has been brought down and the leftover is 0 or has a degree lower than the degree of the divisor. With a divisor of degree two, a leftover such as 5x − 3 is a finished remainder, and a leftover such as −x² + 4x − 2 is not.
- Reading the bottom row of synthetic division with the wrong powers. The quotient has degree one less than the dividend (for a dividend of degree 1 or more), and the last number is the remainder, not part of the quotient.
- Calling the divisor a factor when the remainder is not zero. Only a remainder of exactly 0 means the divisor is a factor. Any other remainder must be kept and written in the answer.
```

## Quick checks

```quarry-quick
- q: In (x³ + 2x − 9) ÷ (x − 4), which is the dividend, which is the divisor, and what value of c does synthetic division use?
  a: |-
    Dividend: x³ + 2x − 9
    Divisor: x − 4
    c = 4, because 4 makes the divisor zero: 4 − 4 = 0.
  id: college-algebra/dividing-polynomials/quick/in-x3-2x-9
- q: List the coefficients of 4x^{4} − x² + 6 the way a division needs them.
  a: "4, 0, −1, 0, 6\nReason: the degree is 4, so there are 5 slots, and the x³ and x slots are empty."
  id: college-algebra/dividing-polynomials/quick/list-the-coefficients-of-4x-4
- q: What is the first term of the quotient when 8x³ + x − 1 is divided by 2x + 5?
  a: "4x²\nReason: divide the leading terms, 8x³ ÷ 2x = 4x²."
  id: college-algebra/dividing-polynomials/quick/what-is-the-first-term-of
- q: Use synthetic division to divide x² + 7x + 10 by x + 2.
  a: |-
    Quotient: x + 5
    Remainder: 0
    Reason: c = −2 and the coefficients are 1, 7, 10. Bring down 1. Then 1 × (−2) = −2 and 7 + (−2) = 5. Then 5 × (−2) = −10 and 10 + (−10) = 0. Check: (x + 2)(x + 5) = x² + 7x + 10.
  id: college-algebra/dividing-polynomials/quick/use-synthetic-division-to-divide-x2
- q: A cubic is divided by x − 3 with synthetic division and the bottom row is 2, −1, 5, 0. What are the quotient and the remainder, and what does that say about x − 3?
  a: |-
    Quotient: 2x² − x + 5
    Remainder: 0
    x − 3 is a factor of the cubic, because a remainder of 0 means dividend = divisor × quotient.
  id: college-algebra/dividing-polynomials/quick/a-cubic-is-divided-by-x
- q: A division by x − 2 gives the quotient x + 5 and the remainder 3. What was the dividend?
  a: |-
    x² + 3x − 7
    Reason: dividend = divisor × quotient + remainder = (x − 2)(x + 5) + 3 = x² + 3x − 10 + 3.
  id: college-algebra/dividing-polynomials/quick/a-division-by-x-2
- q: Can synthetic division be used to divide by x² − 4?
  a: |-
    No. Use long division.
    Reason: synthetic division only works for a divisor of the form x − c, and x² − 4 has degree two.
  id: college-algebra/dividing-polynomials/quick/can-synthetic-division-be-used-to
- q: You are dividing by x² + 3x − 1 and the leftover is 7x + 2. Are you finished?
  a: |-
    Yes. The remainder is 7x + 2.
    Reason: 7x + 2 has degree 1, which is lower than the degree 2 of the divisor, so the divisor does not fit again.
  id: college-algebra/dividing-polynomials/quick/you-are-dividing-by-x2
```
