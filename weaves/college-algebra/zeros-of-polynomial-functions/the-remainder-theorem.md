---
id: "4d18f87a-5ed0-52e9-bbf4-fbaacf93192b"
slug: the-remainder-theorem
title: The Remainder Theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem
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
    section: "3.6 Zeros of Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-6-zeros-of-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: 'The Remainder Theorem: dividing a polynomial f(x) by x − k leaves the remainder f(k).'
---

# The Remainder Theorem

## In plain words

**The big picture:** Find a polynomial’s output by reading a division remainder. The input that makes the divisor zero gives that remainder. This builds on polynomial division and leads to the Factor Theorem’s test for a factor.

A remainder is the leftover after division, like eggs left after filling cartons. Dividing a polynomial f(x) by x − c leaves the number f(c). You can get it by substituting c or by running synthetic division and reading the last bottom entry.

## Picture

```quarry-visual
kind: graph
params:
  fn: cube
  a: 1
  b: 1
  h: 1
  k: 2
  xr:
  - -1.5
  - 3.5
  yr:
  - -8
  - 12
  points:
  - - -1
    - -6
    - (−1, −6)
  - - 0
    - 1
    - (0, 1)
  - - 1
    - 2
    - (1, 2)
  - - 2
    - 3
    - (2, 3)
  - - 3
    - 10
    - (3, 10)
caption: 'Each remainder from dividing f(x) = x³ − 3x² + 3x + 1 by x − c is the height of its graph at x = c: dividing by x − 2 leaves 3, and the curve passes through (2, 3).'
```

![The graph of y = (x − 1)³ + 2 for x from −1.5 to 3.5.](./assets/diagrams/the-remainder-theorem-picture-1.svg)

## Why it works

Division means f(x) = (x − c)q(x) + r. Put c in for x. The product becomes zero because c − c = 0, leaving f(c) = r. This proves why substitution and the last entry of synthetic division agree.

## The rule

**Remainder Theorem**: if a polynomial f(x) is divided by x − c, the remainder is f(c). [src:openstax]
In symbols, for any number c: f(x) = (x − c) · q(x) + r, and r = f(c).

## How to do it

1. For f(x) = 2x³ − 5x² + x − 4, find f(3). By the Remainder Theorem, use the divisor x − 3 and c = 3: the output equals the remainder.
2. Write 2, −5, 1, −4 in descending powers. Synthetic division needs a place for every power so the columns line up; here none is missing.
3. Bring down 2. Follow the synthetic division rule, multiply by 3 then add: −5 + 6 = 1, then 1 + 3 = 4, then −4 + 12 = 8. Each new bottom entry supplies the next multiplication.
4. Read the last entry as the remainder. The Remainder Theorem gives f(3) = 8; the other entries give the quotient 2x² + x + 4.
5. Check by substitution into the original: 2·3³ − 5·3² + 3 − 4 = 54 − 45 + 3 − 4 = 8. Substitution and division must agree because both compute f(3).

## Table

```quarry-table
head:
- Divisor
- Set it equal to 0
- c
- The remainder equals
rows:
- - x − 4
  - x − 4 = 0 gives x = 4
  - "4"
  - f(4)
- - x + 4
  - x + 4 = 0 gives x = −4
  - −4
  - f(−4)
- - x − 10
  - x − 10 = 0 gives x = 10
  - "10"
  - f(10)
- - x + 1
  - x + 1 = 0 gives x = −1
  - −1
  - f(−1)
- - x
  - x = 0, since x is x − 0
  - "0"
  - f(0)
- - x − [[1|2]]
  - x − [[1|2]] = 0 gives x = [[1|2]]
  - '[[1|2]]'
  - f([[1|2]])
```

## Worked example

```quarry-example
title: Finding f(3) with the table
q: Let f(x) = 2x³ − 5x² + x − 4. Use synthetic division and the Remainder Theorem to find f(3).
steps:
- do: 'Say what the question asks: the input is 3, so find the output f(3). The Remainder Theorem lets us get it as the remainder when f(x) is divided by x − 3.'
  because: f(3) and that remainder are the same number, so we may take the table road instead of cubing 3.
- do: 'Find c: set the divisor equal to 0. x − 3 = 0 gives x = 3, so c = 3. Plug back: 3 − 3 = 0.'
  because: This finds the one input that makes the divisor zero, and that input is the number the table runs on.
- do: 'Write the coefficients from the highest power down: 2, −5, 1, −4.'
  because: Every power from x³ down to the constant is present, so no 0 is needed. The x term has an invisible 1 in front, and −5 and −4 keep their minus signs.
- do: Bring down the 2.
  because: The first bottom number is always the leading coefficient; nothing has been added to it yet.
- do: 'Multiply 2 · 3 = 6, write 6 under −5, and add: −5 + 6 = 1.'
  because: Each round multiplies the newest bottom number by c and adds the product to the next coefficient.
- do: 'Multiply 1 · 3 = 3, write 3 under 1, and add: 1 + 3 = 4.'
  because: The same round, one column to the right.
- do: 'Multiply 4 · 3 = 12, write 12 under −4, and add: −4 + 12 = 8.'
  because: This last column holds the constant term, so its sum is the leftover of the whole division.
- do: 'Read the bottom row: 2, 1, 4, 8. The remainder is 8, so f(3) = 8.'
  because: The Remainder Theorem says the remainder from dividing by x − 3 is f(3). The numbers before it, 2, 1, 4, are the quotient 2x² + x + 4.
a: |-
  The remainder is 8.
  f(3) = 8.
check: 'Plug 3 in directly: 2 · 3³ − 5 · 3² + 3 − 4 = 2 · 27 − 5 · 9 + 3 − 4 = 54 − 45 + 3 − 4 = 8. Both roads give 8. Multiplying back agrees too: (x − 3)(2x² + x + 4) + 8 = 2x³ − 5x² + x − 4.'
visual:
  kind: note
  params:
    lines:
    - 'divide 2x³ − 5x² + x − 4 by x − 3: c = 3'
    - 'top row: 2, −5, 1, −4'
    - 'products (bottom number · 3): 6, 3, 12'
    - 'bottom row: 2, 1, 4, 8'
    - 'remainder: 8 = f(3)'
  caption: Each bottom number times 3 goes under the next coefficient and is added; the last sum is f(3).
id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/example
asks: Find a function value or a remainder.
plan: Find c, run the multiply-and-add row, then check by substitution.
```

## The trap

Wrong: divide by x + 6 with c = 6. Right: set x + 6 = 0, so c = −6.

## Other ways to see it

```quarry-ways
- label: As a story
  text: 'You pack 23 eggs into cartons of 6: 3 full cartons and 5 eggs left over, and 6 · 3 + 5 = 23 puts every egg back. Dividing f(x) by x − c packs the polynomial the same way: f(x) = (x − c) · q(x) + r, with r the leftover. The Remainder Theorem says this leftover is no random scrap: it is exactly the output f(c).'
  visual:
    kind: note
    params:
      lines:
      - "23 ÷ 6 = 3, remainder 5"
      - 'check: 6 · 3 + 5 = 23'
      - f(x) ÷ (x − c) = q(x), remainder r
      - 'check: f(x) = (x − c) · q(x) + r'
      - the leftover r is f(c)
    caption: 'Whole numbers and polynomials divide the same way: divisor times quotient plus remainder rebuilds what you started with.'
- label: As a table of values
  text: Divide f(x) = x³ − 3x² + 3x + 1 by x − c five times, once for each c in the picture, and write each remainder under its c. Now compare with plugging in. The column under 2 holds 3, and f(2) = 8 − 12 + 6 + 1 = 3. The column under −1 holds −6, and f(−1) = −1 − 3 − 3 + 1 = −6. The remainders are the outputs of f, the same heights the graph beside this lesson shows.
  visual:
    kind: fntable
    params:
      in: c
      out: remainder
      x:
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - -6
      - 1
      - 2
      - 3
      - 10
      eval:
      - 2
    caption: Under each c sits the remainder from dividing x³ − 3x² + 3x + 1 by x − c; the column under 2 holds 3, which is f(2).
- label: Why it must be true
  text: 'The line f(x) = (x − c) · q(x) + r holds for every x, so it holds at x = c. There the divisor becomes c − c = 0, and 0 times q(c) is 0 no matter what q(c) is. The whole first piece vanishes and only the remainder is left: f(c) = r. That is why the theorem divides by x − c: it is a divisor that turns into 0 at the input c.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = (x − c) · q(x) + r
      - 'put in x = c:'
      - f(c) = (c − c) · q(c) + r
      - f(c) = 0 · q(c) + r
      - f(c) = r
    caption: At x = c the divisor becomes 0 and wipes out the first piece, so only the remainder is left.
- label: 'With numbers: the table is plugging in'
  text: 'Pull x out again and again: 2x³ − 5x² + x − 4 = ((2x − 5)x + 1)x − 4. Multiply back to see it is the same polynomial: (2x − 5) · x = 2x² − 5x, and (2x² − 5x + 1) · x = 2x³ − 5x² + x. Now put in x = 3 and work from the inside out: 2 · 3 − 5 = 1, then 1 · 3 + 1 = 4, then 4 · 3 − 4 = 8. After the leading 2, those are the numbers 1, 4, 8 in the bottom row of the synthetic division table for c = 3. The table is plugging in, done with one multiplication and one addition per column.'
  visual:
    kind: note
    params:
      lines:
      - "2x³ − 5x² + x − 4 = ((2x − 5)x + 1)x − 4"
      - 'at x = 3, from the inside out:'
      - "2 · 3 − 5 = 1"
      - "1 · 3 + 1 = 4"
      - "4 · 3 − 4 = 8"
      - 'table bottom row: 2, 1, 4, 8'
    caption: Working the nested form from the inside out produces the bottom row of the table, number for number.
- label: As a rule of thumb
  text: 'Divide by x − c, and the last number down is f(c). Two habits keep the rule honest: find c by setting the divisor equal to 0, so x + 4 means c = −4, and give every missing power a 0 before you start.'
```

## Ways to say and write it

```quarry-forms
words: The remainder when f of x is divided by x minus c is f of c.
sentence: If a polynomial f(x) is divided by x − c, then the remainder equals f(c), the output of f at the input c.
math:
- f(x) = (x − c) · q(x) + r, with r = f(c)
- '[[f(x)|x − c]] = q(x) + [[f(c)|x − c]], for x ≠ c'
- the last number in the bottom row of the table for c = f(c)
- 'graph words: the remainder is the height of y = f(x) above x = c'
analogy: 'Two roads to one town: plugging c in climbs over every power, the synthetic division table takes the flat road of multiplying and adding, and both arrive at f(c).'
visual:
  kind: machine
  params:
    input: c = 2
    rule: divide x³ − 3x² + 3x + 1 by x − 2 and keep the remainder
    output: "3, which is f(2)"
  caption: Put c in, divide by x − c, and the leftover that comes out is the output f(c).
```

## Strategy

```quarry-strategy
title: 'What it asks: Find a function value or a remainder.'
steps:
- Set the divisor equal to zero to find c. For a value f(c), use that input.
- Write the coefficients in descending order. Put zero in every missing place.
- Bring down the first coefficient. Multiply by c, then add to the next coefficient. Repeat.
- Read the last bottom number as both the remainder and f(c).
- Check by substituting c into the original polynomial.
flow:
- ask: Is a coefficient unknown?
  "yes": Set f(c) equal to the given remainder.
  "no": Evaluate f(c) with substitution or synthetic division.
```

## Going further

```quarry-parts
- title: A missing coefficient from a remainder
  plain: Here the remainder is given and one coefficient is a letter. Substitute c, set the result equal to the remainder, and solve for the letter. The last practice rung works one through.
  strategy:
    title: 'What it asks: Find a missing coefficient from a remainder.'
    steps:
    - Set the divisor equal to zero to find c.
    - Substitute c into the polynomial, keeping the unknown coefficient as a letter.
    - Set that expression equal to the stated remainder and solve for the letter.
    - Put the coefficient back into the polynomial and check the remainder.
  counter:
  - wrong: Set the value equal to zero for every remainder question.
    why: A remainder can be nonzero.
    right: Set f(c) equal to the stated remainder.
  tips:
  - 'Trick: substitution gives one equation directly; a full division table is optional.'
```

## Common mistakes

```quarry-counter
- wrong: 'Dividing f(x) = x² + 2x + 5 by x + 3 with c = 3: the bottom row is 1, 5, 20, so the remainder looks like 20.'
  why: x + 3 is x − (−3), so the input that makes the divisor zero is −3, not 3. The table with 3 computes f(3) = 9 + 6 + 5 = 20, which is the remainder for x − 3, a different divisor.
  right: 'Use c = −3: bring down 1; 1 · (−3) + 2 = −1; −1 · (−3) + 5 = 8. The remainder is 8 = f(−3), and 9 − 6 + 5 = 8 agrees.'
- wrong: 'Dividing f(x) = x³ − 4x + 2 by x − 2 with the coefficients 1, −4, 2: the bottom row is 1, −2, −2, so the remainder looks like −2.'
  why: 'The table gives each power of x its own column. With no 0 for the missing x² term, the three numbers fill only three columns: 1 becomes the x² coefficient, −4 the x coefficient and 2 the constant. So the table works on x² − 4x + 2 instead, whose value at 2 is 4 − 8 + 2 = −2.'
  right: Use 1, 0, −4, 2. The bottom row is 1, 2, 0, 2, so the remainder is 2, and f(2) = 8 − 8 + 2 = 2 agrees.
- wrong: Getting a remainder of −11 and deciding it must be a mistake, because a remainder cannot be negative.
  why: 'With whole numbers the leftover is never negative and is smaller than the divisor. A polynomial remainder is an output f(c), and an output can be any number: negative, zero or large.'
  right: Keep −11 when plugging in agrees. Dividing f(x) = x² − 3x − 9 by x − 1 gives the bottom row 1, −2, −11, and f(1) = 1 − 3 − 9 = −11.
- wrong: Reading the first number of the bottom row, or the whole row, as the value f(c).
  why: Only the last number is the remainder. The numbers before it are the coefficients of the quotient q(x), a polynomial, not a value of f.
  right: 'Dividing 2x³ − 5x² + x − 4 by x − 3 gives 2, 1, 4, 8: f(3) is 8, and 2, 1, 4 belong to the quotient 2x² + x + 4.'
```

## Tips

- Memory cue: R for Remainder, R for Result. The remainder from dividing by x − c is the result of putting c into f.
- Fast checks: f(0) is the constant term, and f(1) is the sum of the coefficients, because every power of 1 is 1. For 2x³ − 5x² + x − 4, a table run with c = 1 must end in 2 − 5 + 1 − 4 = −6.
- The theorem runs both ways. Asked for a remainder, you may plug in; asked for f(c), you may divide. Choose the road with the smaller arithmetic.
- The table pays off most when c is big or f has high powers: it never raises a number to a power; it only multiplies by c and adds.
- Picture the graph: the remainder is how high the curve sits above x = c, so a negative remainder means the curve is below the x-axis there.
- Where it goes wrong: the sign of c and missing powers cause most wrong remainders. Set the divisor equal to 0 before you start, and count one column per power.

## Reminders

```quarry-remind
- skill: Evaluating a function
  text: 'f(c) means put c in place of every x: for f(x) = x² + 1, f(3) = 3² + 1 = 9 + 1 = 10.'
- skill: Reading c from the divisor
  text: 'Set the divisor equal to 0: x − 6 = 0 gives c = 6, and x + 6 = 0 gives c = −6 (check: −6 + 6 = 0).'
- skill: Synthetic division
  text: 'Bring down the first coefficient, then multiply the newest bottom number by c and add it to the next coefficient: for x² + 5x + 2 and c = 1, the bottom row is 1, then 1 · 1 + 5 = 6, then 6 · 1 + 2 = 8.'
- skill: Placeholder zeros
  text: 'Every power from the highest down to the constant needs its own column: x³ − 7 has the coefficients 1, 0, 0, −7.'
- skill: Adding signed numbers
  text: 'Start at the first number and walk: −5 + 6 = 1 walks right; 3 + (−4) = −1 walks left.'
- skill: Multiplying signed numbers
  text: 'Two negatives make a positive; a negative and a positive make a negative: (−1) · (−2) = 2 and 4 · (−2) = −8.'
- skill: Powers of a negative number
  text: 'An even power of a negative number is positive, an odd power is negative: (−2)² = 4 and (−2)³ = −8.'
- skill: Order of operations
  text: 'Do powers before multiplying: 5 · 3² = 5 · 9 = 45, not 15² = 225.'
- skill: Checking a division
  text: 'Divisor times quotient plus remainder gives back what you divided: 23 ÷ 6 is 3 remainder 5, and 6 · 3 + 5 = 23.'
- skill: Multiplying by a fraction
  text: A whole number times [[1|2]] is half of it, 6 · [[1|2]] = 3; and ([[1|2]])³ = [[1|8]], because 1 · 1 · 1 = 1 and 2 · 2 · 2 = 8.
- skill: Solving a linear equation
  text: 'Undo the adding, then the multiplying: 4k + 1 = 9 becomes 4k = 8, then k = 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a quadratic and c = 1'
  q: Find the remainder when f(x) = x² + 4x − 3 is divided by x − 1.
  steps:
  - do: 'Say what it asks: divide by x − 1 and find the number left over. By the Remainder Theorem, that number is also f(1).'
    because: Naming the target first tells you which c to use and what the last bottom number will mean.
  - do: 'Find c: x − 1 = 0 gives x = 1, so c = 1. Plug back: 1 − 1 = 0.'
    because: The table runs on the input that makes the divisor zero.
  - do: Write the coefficients 1, 4, −3.
    because: x² has an invisible 1 in front, 4x gives 4, and the constant −3 keeps its sign.
  - do: 'Bring down 1. Multiply 1 · 1 = 1 and add to 4: 4 + 1 = 5.'
    because: Each round multiplies the newest bottom number by c and adds the product to the next coefficient.
  - do: 'Multiply 5 · 1 = 5 and add to −3: −3 + 5 = 2.'
    because: The last column holds the constant, so this sum is the remainder.
  - do: The bottom row is 1, 5, 2, so the remainder is 2.
    because: Only the last number is the remainder; 1 and 5 are the quotient x + 5.
  a: |-
    The remainder is 2.
    So f(1) = 2.
  check: 'Plug in 1: 1² + 4 · 1 − 3 = 1 + 4 − 3 = 2. Same number. Since every power of 1 is 1, f(1) is the sum of the coefficients, 1 + 4 − 3 = 2, a check that works for any polynomial.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: -2
      k: -7
      xr:
      - -6
      - 2
      yr:
      - -8
      - 10
      points:
      - - 1
        - 2
        - (1, 2)
    caption: The graph of f(x) = x² + 4x − 3 is 2 high at x = 1, the same 2 the table leaves over.
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/ladder/rung-1-a-quadratic-and-c-1
  asks: Find a function value or a remainder.
  plan: Find c, run the multiply-and-add row, then check by substitution.
- title: 'Rung 2: a plus sign in the divisor (gotcha: c is negative)'
  q: Find the remainder when f(x) = x³ + 2x² − x + 5 is divided by x + 2. Which value of f is it?
  steps:
  - do: 'Say what it asks: divide by x + 2, find the number left over, and name the input of f that gives the same number.'
    because: The Remainder Theorem says this remainder is a value of f; part of the job is finding at which input.
  - do: 'Find c: set x + 2 = 0, so x = −2 and c = −2. Plug back: −2 + 2 = 0.'
    because: x + 2 is the same as x − (−2). This step finds the input that makes the divisor zero; using 2 instead would compute f(2), a different number.
  - do: Write the coefficients 1, 2, −1, 5.
    because: x³ has an invisible 1, the term −x has coefficient −1, and every power from x³ down to the constant is present.
  - do: 'Bring down 1. Multiply 1 · (−2) = −2 and add to 2: 2 + (−2) = 0.'
    because: Multiply the newest bottom number by c, then add the product to the next coefficient.
  - do: 'Multiply 0 · (−2) = 0 and add to −1: −1 + 0 = −1.'
    because: A 0 in the bottom row is allowed; zero times anything is zero, so this column passes −1 straight down.
  - do: 'Multiply −1 · (−2) = 2 and add to 5: 5 + 2 = 7.'
    because: A negative times a negative is positive.
  - do: The bottom row is 1, 0, −1, 7. The remainder is 7, and it equals f(−2).
    because: The last bottom number is the remainder, and the theorem says it is f(c) with c = −2.
  a: |-
    The remainder is 7.
    It is f(−2), so f(−2) = 7.
  check: 'Plug in −2: (−2)³ + 2 · (−2)² − (−2) + 5 = −8 + 2 · 4 + 2 + 5 = −8 + 8 + 2 + 5 = 7. Same number.'
  visual:
    kind: walk
    params:
      lo: -4
      hi: 2
      start: -2
      moves:
      - 2
    caption: 'Start at −2 and add 2: you land on 0, so x = −2 is the input that makes x + 2 zero.'
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/ladder/rung-2-a-plus-sign-in-the-divisor-gotcha-c-is-negative
  asks: Find a function value or a remainder.
  plan: Find c, run the multiply-and-add row, then check by substitution.
- title: 'Rung 3: missing powers (gotcha: write a 0 for each one)'
  q: Let f(x) = x^{4} − 5x² + 3. Use synthetic division to find f(2).
  steps:
  - do: 'Say what it asks: the input is 2, so find the output f(2). By the Remainder Theorem it is the remainder when f(x) is divided by x − 2.'
    because: The question names f(2), so the divisor to use is x − 2.
  - do: 'c = 2: x − 2 = 0 gives x = 2. Plug back: 2 − 2 = 0.'
    because: The table runs on the input that makes the divisor zero.
  - do: 'Write the coefficients with placeholders: 1, 0, −5, 0, 3.'
    because: The powers run x^{4}, x³, x², x, constant. There is no x³ term and no x term, so each gets a 0. Without them, −5 would land in the x³ column and the table would work on a different polynomial.
  - do: 'Bring down 1. Multiply 1 · 2 = 2 and add to 0: 0 + 2 = 2.'
    because: A placeholder 0 takes part like any other coefficient.
  - do: 'Multiply 2 · 2 = 4 and add to −5: −5 + 4 = −1.'
    because: Newest bottom number times c, added to the next coefficient.
  - do: 'Multiply −1 · 2 = −2 and add to 0: 0 + (−2) = −2.'
    because: A negative times a positive is negative.
  - do: 'Multiply −2 · 2 = −4 and add to 3: 3 + (−4) = −1.'
    because: This last column holds the constant, so this sum is the remainder.
  - do: The bottom row is 1, 2, −1, −2, −1. The remainder is −1, so f(2) = −1.
    because: 'A remainder here can be negative: it is an output of f, and outputs can be any number.'
  a: f(2) = −1.
  check: 'Plug in 2: 2^{4} − 5 · 2² + 3 = 16 − 5 · 4 + 3 = 16 − 20 + 3 = −1. Same number.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = x^{4} − 5x² + 3
      - 'powers: x^{4}, x³, x², x, constant'
      - 'coefficients: 1, 0, −5, 0, 3'
      - 'bottom row for c = 2: 1, 2, −1, −2, −1'
    caption: Each missing power gets a 0, so every column keeps its own power of x.
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/ladder/rung-3-missing-powers-gotcha-write-a-0-for-each-one
  asks: Find a function value or a remainder.
  plan: Find c, run the multiply-and-add row, then check by substitution.
- title: 'Rung 4: a big input, where the table saves work'
  q: Let f(x) = x^{4} − 6x³ + 7x² + 5x − 20. Find f(5).
  steps:
  - do: 'Say what it asks: the input is 5, so find the output f(5).'
    because: Plugging in would mean working out 5^{4} = 625 and 5³ = 125. The Remainder Theorem lets us divide by x − 5 instead, and the table only multiplies by 5 and adds.
  - do: c = 5, since x − 5 = 0 gives x = 5. The coefficients are 1, −6, 7, 5, −20.
    because: Every power from x^{4} down to the constant is present, so no 0 is needed.
  - do: 'Bring down 1. Multiply 1 · 5 = 5 and add to −6: −6 + 5 = −1.'
    because: Newest bottom number times c, added to the next coefficient.
  - do: 'Multiply −1 · 5 = −5 and add to 7: 7 + (−5) = 2.'
    because: A negative times a positive is negative.
  - do: 'Multiply 2 · 5 = 10 and add to 5: 5 + 10 = 15.'
    because: The same round, next column.
  - do: 'Multiply 15 · 5 = 75 and add to −20: −20 + 75 = 55.'
    because: This last column holds the constant, so this sum is the remainder.
  - do: The bottom row is 1, −1, 2, 15, 55. The remainder is 55, so f(5) = 55.
    because: By the Remainder Theorem the remainder from dividing by x − 5 is f(5).
  a: f(5) = 55.
  check: 'Plug in 5: 5^{4} − 6 · 5³ + 7 · 5² + 5 · 5 − 20 = 625 − 750 + 175 + 25 − 20 = 55. Same number, by way of much bigger arithmetic.'
  visual:
    kind: note
    params:
      lines:
      - 'plugging in: 5^{4} = 625, 5³ = 125, 5² = 25'
      - "625 − 750 + 175 + 25 − 20 = 55"
      - 'table products: 5, −5, 10, 75'
      - 'bottom row: 1, −1, 2, 15, 55'
    caption: Both roads reach 55, but the table never handles a number bigger than 75.
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/ladder/rung-4-a-big-input-where-the-table-saves-work
  asks: Find a function value or a remainder.
  plan: Find c, run the multiply-and-add row, then check by substitution.
- title: 'Rung 5: a fraction for c'
  q: Find the remainder when f(x) = 4x³ − 2x² + 6x − 1 is divided by x − [[1|2]].
  steps:
  - do: 'Say what it asks: divide by x − [[1|2]] and find the number left over. By the Remainder Theorem it is f([[1|2]]).'
    because: The theorem works for any number c, fractions included.
  - do: 'Find c: x − [[1|2]] = 0 gives x = [[1|2]], so c = [[1|2]]. Plug back: [[1|2]] − [[1|2]] = 0.'
    because: The table runs on the input that makes the divisor zero.
  - do: Write the coefficients 4, −2, 6, −1.
    because: Every power from x³ down to the constant is present.
  - do: 'Bring down 4. Multiply 4 · [[1|2]] = 2 and add to −2: −2 + 2 = 0.'
    because: Multiplying by [[1|2]] takes half, and half of 4 is 2.
  - do: 'Multiply 0 · [[1|2]] = 0 and add to 6: 6 + 0 = 6.'
    because: Zero times anything is zero.
  - do: 'Multiply 6 · [[1|2]] = 3 and add to −1: −1 + 3 = 2.'
    because: Half of 6 is 3, and this last column holds the constant, so the sum is the remainder.
  - do: The bottom row is 4, 0, 6, 2. The remainder is 2.
    because: The last bottom number is the remainder, which is f([[1|2]]).
  a: |-
    The remainder is 2.
    So f([[1|2]]) = 2.
  check: 'Plug in [[1|2]]: ([[1|2]])³ = [[1|8]] and ([[1|2]])² = [[1|4]], so f([[1|2]]) = 4 · [[1|8]] − 2 · [[1|4]] + 6 · [[1|2]] − 1 = [[1|2]] − [[1|2]] + 3 − 1 = 2. Same number.'
  visual:
    kind: note
    params:
      lines:
      - c = [[1|2]]
      - 'top row: 4, −2, 6, −1'
      - "4 · [[1|2]] = 2, then −2 + 2 = 0"
      - "0 · [[1|2]] = 0, then 6 + 0 = 6"
      - "6 · [[1|2]] = 3, then −1 + 3 = 2"
      - 'bottom row: 4, 0, 6, 2'
    caption: Multiplying by [[1|2]] takes half, so every number in this table stays whole.
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/ladder/rung-5-a-fraction-for-c
  asks: Find a function value or a remainder.
  plan: Find c, run the multiply-and-add row, then check by substitution.
- title: 'Rung 6: working backward to a missing coefficient'
  q: When f(x) = x³ + kx² − 4x + 1 is divided by x − 2, the remainder is 9. Find the number k.
  steps:
  - do: 'Say what it asks: k stands for one unknown number inside f. We know the leftover from dividing by x − 2 is 9; find the k that makes this true.'
    because: Here the remainder is given and a coefficient is missing, the reverse of the earlier rungs.
  - do: 'Use the Remainder Theorem: the remainder from dividing by x − 2 is f(2), so f(2) = 9.'
    because: The theorem turns a fact about a division into an equation about f.
  - do: 'Work out f(2) with k still a letter: 2³ + k · 2² − 4 · 2 + 1 = 8 + 4k − 8 + 1 = 4k + 1.'
    because: Plugging in keeps the letter in one tidy term; the 8 and the −8 cancel.
  - do: 'Solve 4k + 1 = 9: subtract 1 from both sides to get 4k = 8, then divide both sides by 4 to get k = 2.'
    because: 'This finds the one k that makes the remainder 9. Plug back: 4 · 2 + 1 = 8 + 1 = 9.'
  - do: 'Write the finished polynomial: f(x) = x³ + 2x² − 4x + 1.'
    because: Putting k back in lets us check the remainder with the table.
  a: k = 2.
  check: 'Run the table on 1, 2, −4, 1 with c = 2: bring down 1; 1 · 2 + 2 = 4; 4 · 2 + (−4) = 4; 4 · 2 + 1 = 9. The remainder is 9, as the question says.'
  visual:
    kind: note
    params:
      lines:
      - remainder from x − 2 = f(2) = 9
      - f(2) = 8 + 4k − 8 + 1 = 4k + 1
      - "4k + 1 = 9"
      - "4k = 8"
      - k = 2
    caption: The Remainder Theorem turns the given remainder into an equation for k.
  id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/ladder/rung-6-working-backward-to-a-missing-coefficient
  asks: Find a missing coefficient from a remainder.
  plan: Substitute the divisor’s zero, set the result equal to the remainder, and solve.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/flash/you-divide-a-polynomial-f-x-by
  q: You divide a polynomial f(x) by x − c. What does the Remainder Theorem say the remainder is?
  a: The remainder is f(c), the output you get when you put c in for x.
- id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/flash/you-divide-f-x-by-x
  q: You divide f(x) by x + 5. Which number runs the synthetic division table, and how do you confirm it?
  a: |-
    Use c = −5, not 5.
    Set the divisor equal to 0: x + 5 = 0 gives x = −5.
    Plug it back in: −5 + 5 = 0.
- id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/flash/packing-23-eggs-into-cartons-of
  q: Packing 23 eggs into cartons of 6 checks as 23 = 6 · 3 + 5. What is the matching line for f(x) divided by x − c, and what does it show at x = c?
  a: |-
    f(x) = (x − c) · q(x) + r.
    At x = c the first piece is 0 · q(c) = 0, because c − c = 0.
    Only r is left, so f(c) = r.
- id: college-algebra/zeros-of-polynomial-functions/the-remainder-theorem/flash/find-the-remainder-when-f-x
  q: Find the remainder when f(x) = x² + 3x + 1 is divided by x − 2.
  a: |-
    c = 2, because 2 − 2 = 0.
    f(2) = 2² + 3 · 2 + 1 = 4 + 6 + 1 = 11.
    The remainder is 11.
```

## What to keep

- Test tasks: find a remainder or a function value, handle missing powers, and solve for a missing coefficient.
