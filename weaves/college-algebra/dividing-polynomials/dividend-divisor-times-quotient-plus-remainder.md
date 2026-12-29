---
id: "2c7fcff4-e3f5-5ee0-b779-b08941da81b6"
slug: dividend-divisor-times-quotient-plus-remainder
title: Dividend = divisor times quotient plus remainder
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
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
    claim: 'The Division Algorithm: a dividend and a non-zero divisor give unique polynomials q(x) and r(x) with f(x) = d(x)q(x) + r(x).'
---

# Dividend = divisor times quotient plus remainder

## In plain words

**The big picture.** Check a division by rebuilding the original polynomial. Multiply divisor by quotient, then add the remainder. This checks the long division you learned before and the synthetic shortcut you learn next.

Division separates a total into equal groups and a leftover. To rebuild the total, multiply the group size by the number of groups, then add the leftover. Polynomials follow the same rule: **dividend = divisor × quotient + remainder**. This checks a division or finds a missing dividend.

## Picture

```quarry-visual
kind: balance
params:
  left: dividend
  right: divisor × quotient + remainder
caption: The scale balances only when the remainder sits on the right pan beside the product.
```

![The scale balances only when the remainder sits on the right pan beside the product.](./assets/diagrams/dividend-divisor-times-quotient-plus-remainder-picture-1.svg)

## Why it works

Every long-division round removes a multiple of the divisor. The quotient records those multiples; the remainder records what is left. Adding them rebuilds the dividend. The remainder must be zero or have lower degree than the divisor. Otherwise another polynomial share can be removed.

## The rule

The division algorithm: for a dividend P(x) and a divisor D(x) that is not 0, there is exactly one quotient Q(x) and exactly one remainder R(x) with P(x) = D(x) · Q(x) + R(x), where R(x) is 0 or has a lower degree than D(x). [src:openstax] Dividing both sides by D(x) gives the fraction form: [[P(x)|D(x)]] = Q(x) + [[R(x)|D(x)]], wherever D(x) ≠ 0.

## How to do it

1. Label the pieces in P = D × Q + R: P = 2x³ − 3x² − 8x + 7, D = x − 3, Q = 2x² + 3x + 1, R = 10. These are the reported dividend, divisor, quotient and remainder to check.
2. Use the remainder-degree rule: 10 has degree 0, below the degree 1 of x − 3. This makes 10 an allowed remainder, though the multiplication must also agree.
3. Use the distributive rule to multiply the entire divisor and quotient: (x − 3)(2x² + 3x + 1) = 2x³ + 3x² + x − 6x² − 9x − 3 = 2x³ − 3x² − 8x − 3. Combine like powers so each coefficient can be compared.
4. Use P = D × Q + R to add the remainder: 2x³ − 3x² − 8x − 3 + 10 = 2x³ − 3x² − 8x + 7. Every coefficient matches P, proving the reported division. Write P = (x − 3)(2x² + 3x + 1) + 10.
5. Use the fraction form of the rule by dividing both sides of P = D × Q + R by D: [[2x³ − 3x² − 8x + 7|x − 3]] = 2x² + 3x + 1 + [[10|x − 3]]. Require x ≠ 3 because division by zero is undefined.
6. Check both forms at the allowed input x = 2. The dividend is 16 − 12 − 16 + 7 = −5; D × Q + R is (−1)(15) + 10 = −5. The fraction form gives [[−5|−1]] = 15 + [[10|−1]] = 5. This spot check supports the coefficient check above.

## Table

```quarry-table
head:
- Piece
- With cookies
- With polynomials
rows:
- - Dividend (what you start with)
  - "47"
  - x² + 5x + 9
- - Divisor (what you divide by)
  - "5"
  - x + 2
- - Quotient (the answer)
  - "9"
  - x + 3
- - Remainder (what is left)
  - "2"
  - "3"
- - Put back together
  - "47 = 5 × 9 + 2"
  - x² + 5x + 9 = (x + 2)(x + 3) + 3
- - Size test on the remainder
  - "2 < 5"
  - degree 0 < degree 1
```

## Worked example

```quarry-example
title: Checking a cubic divided by x − 3 and writing the answer two ways
q: Long division of 2x³ − 3x² − 8x + 7 by x − 3 gave quotient 2x² + 3x + 1 and remainder 10. Check the division, then write the result in both forms.
steps:
- do: 'Name the pieces. Dividend: 2x³ − 3x² − 8x + 7. Divisor: x − 3. Quotient: 2x² + 3x + 1. Remainder: 10.'
  because: The division algorithm puts each piece in a fixed place, so you need to know which is which before you start.
- do: Test the remainder. The remainder 10 is a plain number, so its degree is 0. The divisor x − 3 has degree 1. Since 0 < 1, the remainder is small enough.
  because: A remainder with degree 1 or more could still be divided by x − 3, which would mean the division was not finished.
- do: 'Multiply the x of the divisor by every term of the quotient: x · (2x² + 3x + 1) = 2x³ + 3x² + x.'
  because: Multiplying a polynomial by a binomial starts with the first term of the binomial times each term of the polynomial.
- do: 'Multiply the −3 of the divisor by every term of the quotient: −3 · (2x² + 3x + 1) = −6x² − 9x − 3.'
  because: The second term of the binomial also multiplies each term, and a negative number times a positive term gives a negative term.
- do: 'Add the two rows and collect like terms: 2x³ + (3x² − 6x²) + (x − 9x) − 3 = 2x³ − 3x² − 8x − 3.'
  because: 'Only terms with the same power of x combine: 3 − 6 = −3 and 1 − 9 = −8.'
- do: 'Add the remainder: 2x³ − 3x² − 8x − 3 + 10 = 2x³ − 3x² − 8x + 7.'
  because: The remainder is a plain number, so it combines with the plain number −3, and −3 + 10 = 7.
- do: Compare with the dividend 2x³ − 3x² − 8x + 7. The coefficients are 2, −3, −8 and 7 on both sides.
  because: Two polynomials are the same only when every coefficient matches, so you compare one power at a time.
- do: 'Write the multiplication form: 2x³ − 3x² − 8x + 7 = (x − 3)(2x² + 3x + 1) + 10.'
  because: This is the division algorithm with the four pieces put in their places.
- do: 'Write the fraction form: [[2x³ − 3x² − 8x + 7|x − 3]] = 2x² + 3x + 1 + [[10|x − 3]], for x ≠ 3.'
  because: 'Dividing both sides by x − 3 turns the product into the quotient alone and leaves the remainder over the divisor. Setting x − 3 = 0 gives x = 3. This finds the one input that would make the bottom zero, so it is ruled out. Plug it in to see: 3 − 3 = 0.'
a: |-
  The division is correct.
  2x³ − 3x² − 8x + 7 = (x − 3)(2x² + 3x + 1) + 10
  [[2x³ − 3x² − 8x + 7|x − 3]] = 2x² + 3x + 1 + [[10|x − 3]], for x ≠ 3
check: 'Put x = 2 into both sides of the multiplication form. Left: 2(8) − 3(4) − 8(2) + 7 = 16 − 12 − 16 + 7 = −5. Right: (2 − 3)(2 · 4 + 3 · 2 + 1) + 10 = (−1)(15) + 10 = −5. Both sides give −5. The fraction form agrees too: the left is [[−5|−1]] = 5 and the right is 15 + [[10|−1]] = 15 − 10 = 5.'
visual:
  kind: note
  params:
    lines:
    - x · (2x² + 3x + 1) = 2x³ + 3x² + x
    - −3 · (2x² + 3x + 1) = −6x² − 9x − 3
    - 'Sum: 2x³ − 3x² − 8x − 3'
    - 'Add the remainder 10: 2x³ − 3x² − 8x + 7'
  caption: 'Two rows from distributing, their sum, then the remainder added: the last line is the dividend.'
id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/example
asks: Verify the result and write the multiplication identity and fraction form.
plan: Check the remainder's degree, multiply back and add 10. Divide the identity by x − 3, with x ≠ 3.
```

## The trap

Wrong: check with divisor × quotient alone. Right: add the remainder too, including its sign.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Think of the dividend as a pile of tiles. Dividing by x + 2 asks: if one side of a rectangle must be x + 2, how long can the other side be? That other side is the quotient, x + 3. The rectangle uses x² + 3x + 2x + 6 = x² + 5x + 6 tiles. The dividend x² + 5x + 9 has 3 tiles more. Those 3 loose tiles are the remainder. Rectangle plus loose tiles equals the whole pile.'
  visual:
    kind: area
    params:
      rows:
      - x
      - "2"
      cols:
      - x
      - "3"
      cells:
      - - x²
        - "3x"
      - - "2x"
        - "6"
    caption: 'The rectangle with sides x + 2 and x + 3 holds x² + 5x + 6. The dividend x² + 5x + 9 has 3 more that do not fit: the remainder.'
- label: As a story
  text: 'You pack 47 cookies in boxes of 5. Nine boxes hold 45. Two cookies are loose. A tenth box would need 50 cookies, and you do not have them, so the loose pile has to be smaller than one box. Count back: 5 × 9 + 2 = 47. If the count came back as 45, you would know the loose cookies were forgotten. If it came back as anything else, something was counted wrong: the boxes, the loose cookies or the sum.'
  visual:
    kind: number_line
    params:
      lo: 45
      hi: 47
      lo_closed: true
      hi_closed: true
      notation: false
      marks:
      - - 40
        - "5 × 8"
      - - 45
        - "5 × 9"
      - - 47
        - "47"
      - - 50
        - "5 × 10"
    caption: Nine boxes reach 45. The short stretch from 45 to 47 is the remainder, 2, and it is shorter than one more box.
- label: With small numbers
  text: "17 divided by 5 is 3 with remainder 2, and 17 = 5 × 3 + 2 because 15 + 2 = 17. The refresher divided 1,734 by 12 and got 144 with remainder 6, and 1,734 = 12 × 144 + 6 because 1,728 + 6 = 1,734. With polynomials only the kind of object changes: x² + 5x + 9 = (x + 2)(x + 3) + 3 because x² + 5x + 6 plus 3 is x² + 5x + 9."
- label: Why it must be true
  text: 'Every round of long division takes away the divisor times one term of the quotient. Nothing else is ever removed from the dividend. So when the rounds are over, the dividend has been split into two parts: all the pieces that were taken away, which together are divisor × quotient, and the piece that was never taken away, which is the remainder. Two parts of one whole add back to the whole.'
- label: As a rule of thumb
  text: Multiply back, add the leftover, and you should be home. Home is the dividend. If you are not home, the division has a mistake, and the first power of x where the two sides disagree tells you where to look.
  visual:
    kind: machine
    params:
      input: divisor, quotient, remainder
      rule: multiply the first two, then add the third
      output: dividend
    caption: 'The check runs the division backward: three pieces go in, and the dividend must come out.'
```

## Ways to say and write it

```quarry-forms
words: Dividend equals divisor times quotient, plus remainder.
sentence: If you multiply the divisor by the quotient and then add the remainder, you get the dividend back, and the remainder is 0 or has a lower degree than the divisor.
math:
- P(x) = D(x) · Q(x) + R(x)
- '[[P(x)|D(x)]] = Q(x) + [[R(x)|D(x)]], where D(x) ≠ 0'
- R(x) = 0, or degree of R(x) < degree of D(x)
- "47 = 5 × 9 + 2"
analogy: Boxes times cookies per box, plus the loose cookies on the tray, equals the cookies you baked.
visual:
  kind: note
  params:
    lines:
    - Dividend = Divisor × Quotient + Remainder
    - "47 = 5 × 9 + 2"
    - x² + 5x + 9 = (x + 2)(x + 3) + 3
    - 'Remainder: 0, or lower degree than the divisor'
  caption: 'The same sentence three times: in words, with whole numbers, and with polynomials.'
```

## Strategy

```quarry-strategy
title: 'What it asks: check a division, rebuild a dividend or write fraction form'
steps:
- Name the given pieces and the piece to find.
- Check that the remainder is zero or has degree below the divisor.
- Multiply divisor × quotient, then add the remainder.
- For a check, compare with the given dividend. For a missing dividend, the result is your answer.
- For fraction form, put only the remainder over the divisor after the quotient.
- Exclude any input that makes the divisor zero from fraction form; multiply back to check.
```

## Common mistakes

```quarry-counter
- wrong: Checking x² + 5x + 9 ÷ (x + 2) by multiplying (x + 2)(x + 3) and expecting x² + 5x + 9.
  why: 'The product is x² + 5x + 6. The remainder 3 was never added, so the check fails even though the division is right. With cookies: 5 × 9 = 45, not 47.'
  right: (x + 2)(x + 3) + 3 = x² + 5x + 6 + 3 = x² + 5x + 9. Multiply, then add the remainder.
- wrong: Accepting quotient x + 1 and remainder 2x + 7 for x² + 5x + 9 ÷ (x + 2), because (x + 2)(x + 1) + (2x + 7) does equal x² + 5x + 9.
  why: 'The equation is true, but the remainder 2x + 7 has degree 1, the same as the divisor. The division stopped one round early. With cookies: 47 = 5 × 8 + 7 is true, but 7 loose cookies fill one more box.'
  right: 'Divide once more: 2x ÷ x = 2, and 2x + 7 − (2x + 4) = 3. The quotient is x + 3 and the remainder is 3. A true equation is not enough. The remainder must also pass the size test.'
- wrong: Writing the fraction form as [[x² + 5x + 9|x + 2]] = x + 3 + 3.
  why: 'The remainder was not divided. Dividing both sides of the division algorithm by the divisor divides every part, the remainder included. With numbers: [[47|5]] is 9.4, not 9 + 2 = 11.'
  right: '[[x² + 5x + 9|x + 2]] = x + 3 + [[3|x + 2]]. With numbers: [[47|5]] = 9 + [[2|5]].'
- wrong: 'Adding the remainder to the quotient first and then multiplying: 5 × (9 + 2) = 55, or (x + 2)(x + 3 + 3).'
  why: Multiplication comes before addition. Only the quotient is multiplied by the divisor. The remainder is added at the end, by itself.
  right: "5 × 9 + 2 = 45 + 2 = 47, and (x + 2)(x + 3) + 3 = x² + 5x + 9."
```

## Tips

- Trick: if only the remainder is missing, subtract divisor × quotient from the dividend.
- At x = 0, only the constant terms remain. This catches many sign errors.
- One matching input is a spot check. Matching every coefficient proves the identity.
- The multiplication identity holds for every x. Fraction form excludes zeros of the divisor.
- The degree test and the multiplication check together identify the unique quotient and remainder.

## Reminders

```quarry-remind
- skill: Multiplying a polynomial by a binomial
  text: 'Each term of the binomial multiplies every term of the polynomial, then like terms are collected: (x + 2)(x + 3) = x² + 3x + 2x + 6 = x² + 5x + 6.'
- skill: Order of operations
  text: 'Multiply before you add: 5 × 9 + 2 = 45 + 2 = 47, not 5 × 11.'
- skill: Like terms
  text: 'Only terms with the same power of x combine: 3x² − 6x² = −3x², but 3x² and 3x stay apart.'
- skill: Degree
  text: The degree is the highest power of x. 2x + 7 has degree 1. A plain number such as 10 has degree 0.
- skill: Adding a negative number
  text: 'Adding a negative is subtracting: −3 + (−2) = −5.'
- skill: Subtracting a negative number
  text: 'Subtracting a negative is adding: −5 − (−3) = −5 + 3 = −2.'
- skill: Solving a linear equation
  text: 'Undo what is done to x, the same on both sides: 2x − 1 = 0 becomes 2x = 1, then x = [[1|2]].'
- skill: Plugging a number in for x
  text: 'Replace every x with the number, in parentheses: at x = 2, x² − x + 3 is (2)² − (2) + 3 = 5.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: whole numbers first'
  q: You divided 100 by 7 and got 14 with remainder 2. Check the division.
  steps:
  - do: 'Name the pieces. Dividend: 100. Divisor: 7. Quotient: 14. Remainder: 2.'
    because: Each piece has its own place in dividend = divisor × quotient + remainder.
  - do: 'Test the remainder: 2 < 7.'
    because: A leftover of 7 or more would make one more full group, so the quotient would be too small.
  - do: 'Multiply: 7 × 14 = 98.'
    because: Fourteen groups of 7 use up 98.
  - do: 'Add the remainder: 98 + 2 = 100.'
    because: The leftover was part of the original amount, so it has to be counted back in.
  - do: 'Compare: 100 is the dividend.'
    because: Landing on the dividend is what a correct division must do.
  a: 'Correct: 100 = 7 × 14 + 2.'
  check: 'Try one more group: 7 × 15 = 105, which is more than 100. So 14 is the most groups that fit, and 100 − 98 = 2 is what stays.'
  id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/ladder/rung-1-whole-numbers-first
  asks: Check a whole-number division.
  plan: Multiply the divisor by the quotient and add the remainder. Check that the remainder is smaller than the divisor.
- title: 'Rung 2: a quadratic divided by x + 2'
  q: Long division of x² + 5x + 9 by x + 2 gave the quotient x + 3 and the remainder 3. Check the division.
  steps:
  - do: 'Name the pieces. Dividend: x² + 5x + 9. Divisor: x + 2. Quotient: x + 3. Remainder: 3.'
    because: You need to know which piece goes where before multiplying.
  - do: 'Test the remainder: 3 has degree 0 and x + 2 has degree 1, and 0 < 1.'
    because: The remainder must have a lower degree than the divisor.
  - do: 'Multiply: (x + 2)(x + 3) = x² + 3x + 2x + 6.'
    because: Each term of the first bracket multiplies each term of the second.
  - do: 'Collect like terms: x² + 5x + 6.'
    because: "3x and 2x have the same power of x, so they add to 5x."
  - do: 'Add the remainder: x² + 5x + 6 + 3 = x² + 5x + 9.'
    because: 'The plain numbers combine: 6 + 3 = 9.'
  - do: Compare with the dividend x² + 5x + 9. The coefficients 1, 5 and 9 match.
    because: Every coefficient has to agree.
  a: 'Correct: x² + 5x + 9 = (x + 2)(x + 3) + 3.'
  check: 'Put x = 1 into both sides. Left: 1 + 5 + 9 = 15. Right: (1 + 2)(1 + 3) + 3 = 12 + 3 = 15. Both sides give 15.'
  id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/ladder/rung-2-a-quadratic-divided-by-x-2
  asks: Check the reported quotient and remainder.
  plan: Multiply the two factors, collect like powers, then add the remainder.
- title: 'Rung 3: catching a wrong remainder'
  q: A friend divides x³ − 2x² + 4x − 5 by x − 1 and reports the quotient x² − x + 3 and the remainder 2. Check the result and correct the remainder if needed.
  steps:
  - do: 'Test the remainder: 2 has degree 0, the divisor x − 1 has degree 1, and 0 < 1.'
    because: The size test passes, so any mistake is in the numbers, not in stopping early.
  - do: 'Multiply x by the quotient: x · (x² − x + 3) = x³ − x² + 3x.'
    because: The first term of the divisor multiplies every term of the quotient.
  - do: 'Multiply −1 by the quotient: −1 · (x² − x + 3) = −x² + x − 3.'
    because: Multiplying by −1 flips the sign of every term.
  - do: 'Add the rows: x³ + (−x² − x²) + (3x + x) − 3 = x³ − 2x² + 4x − 3.'
    because: 'Like terms combine: −1 − 1 = −2 and 3 + 1 = 4.'
  - do: 'Add the reported remainder: x³ − 2x² + 4x − 3 + 2 = x³ − 2x² + 4x − 1.'
    because: This is what the reported answer claims the dividend is.
  - do: 'Compare with the dividend x³ − 2x² + 4x − 5. The x³, x² and x terms match. The plain numbers do not: −1 is not −5.'
    because: One mismatch is enough to show the reported answer is wrong. The matching higher terms show the quotient is fine and the error is in the remainder.
  - do: 'Find the true remainder: remainder = dividend − divisor × quotient = (x³ − 2x² + 4x − 5) − (x³ − 2x² + 4x − 3) = −5 + 3 = −2.'
    because: Moving divisor × quotient to the other side of the division algorithm leaves the remainder alone. This finds the one leftover that makes the two sides balance.
  - do: 'Plug it back in: x³ − 2x² + 4x − 3 + (−2) = x³ − 2x² + 4x − 5.'
    because: Adding −2 is the same as subtracting 2, and −3 − 2 = −5, which is the dividend.
  a: |-
    The reported remainder is wrong.
    The quotient x² − x + 3 is right, and the remainder is −2.
    x³ − 2x² + 4x − 5 = (x − 1)(x² − x + 3) + (−2)
  check: 'Put x = 2 into both sides. Dividend: 8 − 8 + 8 − 5 = 3. With remainder −2: (2 − 1)(4 − 2 + 3) − 2 = 5 − 2 = 3, which matches. With the reported remainder 2: 5 + 2 = 7, which does not.'
  visual:
    kind: balance
    params:
      left: x³ − 2x² + 4x − 5
      right: (x − 1)(x² − x + 3) + (−2)
    caption: The scale balances with −2 on the right. With + 2 the right side would be 4 too heavy.
  id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/ladder/rung-3-catching-a-wrong-remainder
  asks: Find and correct the reported remainder.
  plan: Multiply the divisor by the reported quotient. Subtract that product from the dividend to find the remainder.
- title: 'Rung 4: a dividend with a missing term'
  q: Long division of x³ − 5x + 1 by x + 2 gave the quotient x² − 2x − 1 and the remainder 3. The dividend has no x² term. Check the division.
  steps:
  - do: 'Rewrite the dividend with a zero in the empty place: x³ + 0x² − 5x + 1.'
    because: You compare power by power, so every power needs a visible coefficient, even when it is 0.
  - do: 'Test the remainder: 3 has degree 0, the divisor x + 2 has degree 1, and 0 < 1.'
    because: The remainder must have a lower degree than the divisor.
  - do: 'Multiply x by the quotient: x · (x² − 2x − 1) = x³ − 2x² − x.'
    because: The first term of the divisor multiplies every term of the quotient.
  - do: 'Multiply 2 by the quotient: 2 · (x² − 2x − 1) = 2x² − 4x − 2.'
    because: The second term of the divisor multiplies every term too.
  - do: 'Add the rows: x³ + (−2x² + 2x²) + (−x − 4x) − 2 = x³ + 0x² − 5x − 2.'
    because: 'The x² terms cancel: −2 + 2 = 0. That is the missing term showing up as a zero.'
  - do: 'Add the remainder: −2 + 3 = 1, giving x³ + 0x² − 5x + 1.'
    because: The plain numbers combine.
  - do: Compare with x³ + 0x² − 5x + 1. The coefficients 1, 0, −5 and 1 match.
    because: The 0 in the x² place has to match as well.
  a: 'Correct: x³ − 5x + 1 = (x + 2)(x² − 2x − 1) + 3.'
  check: 'Put x = 1 into both sides. Left: 1 − 5 + 1 = −3. Right: (1 + 2)(1 − 2 − 1) + 3 = (3)(−2) + 3 = −3. Both sides give −3.'
  visual:
    kind: note
    params:
      lines:
      - x · (x² − 2x − 1) = x³ − 2x² − x
      - "2 · (x² − 2x − 1) = 2x² − 4x − 2"
      - '−2x² + 2x² = 0x²: the missing term'
      - 'Sum + 3: x³ + 0x² − 5x + 1'
    caption: The two x² terms cancel, which is why the dividend shows no x² term.
  id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/ladder/rung-4-a-dividend-with-a-missing-term
  asks: Check the division, including the missing x² term.
  plan: Multiply back and collect every power. The x² coefficient must be zero.
- title: 'Rung 5: rebuilding a lost dividend'
  q: A polynomial was divided by 2x − 1. The quotient was x² + 3x − 2 and the remainder was 5. Find the dividend, then write the division in fraction form.
  steps:
  - do: 'Write the division algorithm with the known pieces: dividend = (2x − 1)(x² + 3x − 2) + 5.'
    because: Divisor, quotient and remainder are given, so the right side can be worked out completely.
  - do: 'Multiply 2x by the quotient: 2x · (x² + 3x − 2) = 2x³ + 6x² − 4x.'
    because: The first term of the divisor multiplies every term of the quotient.
  - do: 'Multiply −1 by the quotient: −1 · (x² + 3x − 2) = −x² − 3x + 2.'
    because: Multiplying by −1 flips every sign.
  - do: 'Add the rows: 2x³ + (6x² − x²) + (−4x − 3x) + 2 = 2x³ + 5x² − 7x + 2.'
    because: 'Like terms combine: 6 − 1 = 5 and −4 − 3 = −7.'
  - do: 'Add the remainder: 2 + 5 = 7, giving 2x³ + 5x² − 7x + 7.'
    because: Divisor × quotient plus remainder is the dividend.
  - do: 'Write the fraction form: [[2x³ + 5x² − 7x + 7|2x − 1]] = x² + 3x − 2 + [[5|2x − 1]], for x ≠ [[1|2]].'
    because: 'Dividing both sides by 2x − 1 puts the remainder over the divisor. Setting 2x − 1 = 0 gives 2x = 1, so x = [[1|2]]. This finds the one input that would make the bottom zero, so it is ruled out. Plug it in to see: 2 · [[1|2]] − 1 = 0.'
  a: |-
    Dividend: 2x³ + 5x² − 7x + 7
    2x³ + 5x² − 7x + 7 = (2x − 1)(x² + 3x − 2) + 5
    [[2x³ + 5x² − 7x + 7|2x − 1]] = x² + 3x − 2 + [[5|2x − 1]], for x ≠ [[1|2]]
  check: 'Divide to see the pieces come back. 2x³ ÷ 2x = x², and subtracting 2x³ − x² leaves 6x² − 7x. 6x² ÷ 2x = 3x, and subtracting 6x² − 3x leaves −4x + 7. −4x ÷ 2x = −2, and subtracting −4x + 2 leaves 5. Quotient x² + 3x − 2, remainder 5, as given. A number agrees too: at x = 1 the dividend is 2 + 5 − 7 + 7 = 7 and the right side is (1)(2) + 5 = 7.'
  id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/ladder/rung-5-rebuilding-a-lost-dividend
  asks: Find the missing dividend and write fraction form.
  plan: Compute divisor × quotient + remainder. Then divide by the divisor and exclude the input that makes it zero.
```

## Flash cards

```quarry-flash
- id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/flash/you-pack-47-cookies-in-boxes
  q: You pack 47 cookies in boxes of 5 and get 9 boxes with 2 left over. How do you undo the packing to check the count, and what is the same check for a polynomial division?
  a: "5 × 9 + 2 = 47, so every cookie is accounted for.\nFor polynomials: divisor × quotient + remainder must equal the dividend."
- id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/flash/you-finish-a-division-and-look
  q: You finish a division and look at the remainder. What must be true of it, and what does it mean if that is not true?
  a: |-
    The remainder must be 0 or have a lower degree than the divisor.
    If it does not, the division stopped too early: its leading term can still be matched, so the division has more rounds to go.
- id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/flash/for-x2-5x-9
  q: For x² + 5x + 9 divided by x + 2, the quotient is x + 3. The check (x + 2)(x + 3) gives x² + 5x + 6, not the dividend. What went wrong?
  a: |-
    The remainder was left out. The product alone equals the dividend only when the remainder is 0.
    Add the remainder 3: x² + 5x + 6 + 3 = x² + 5x + 9.
    When a remainder is negative, add it with its sign: + (−2) means subtract 2.
- id: college-algebra/dividing-polynomials/dividend-divisor-times-quotient-plus-remainder/flash/what-are-the-two-ways-to
  q: What are the two ways to write the result of a division, using the words dividend, divisor, quotient and remainder?
  a: |-
    dividend = divisor × quotient + remainder
    [[dividend|divisor]] = quotient + [[remainder|divisor]], wherever the divisor ≠ 0
```
