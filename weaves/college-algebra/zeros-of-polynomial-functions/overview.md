---
id: "574662b9-9953-50d5-bb0b-34faf76210c4"
slug: overview
title: Zeros of polynomial functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - the-remainder-theorem
  - the-factor-theorem
  - the-rational-zero-theorem
  - finding-every-zero-step-by-step
  - the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs
  - building-a-polynomial-from-its-zeros
  - descartes-rule-of-signs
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
---

# Zeros of polynomial functions

## The story

**The big picture:** Find the inputs that make a polynomial equal zero, and build a polynomial from given zeros. A zero gives a factor; dividing out that factor reduces the problem. This unit builds on polynomial division and prepares you to factor the polynomials in rational functions.

**The Remainder Theorem:** find an output or a missing coefficient from a division remainder.

**The Factor Theorem:** confirm a factor and factor the polynomial completely.

**The Rational Zero Theorem:** list rational candidates and use division to bound real zeros.

**Finding every zero:** combine candidate tests, division and quadratic solving, including repeated zeros and volume problems.

**The Fundamental Theorem and conjugate pairs:** count all zeros and recover missing complex partners.

**Building a polynomial:** turn zeros into factors and use a point or leading coefficient to set the multiplier.

**Descartes’ Rule of Signs:** list possible positive and negative zero counts, then confirm them with algebra and a graph.

## In picture-book words

```quarry-eli5
text: |-
  Picture a very long street where every house has a number, like a number line. A polynomial is a rule: give it a house number and it hands back an output. At a few special houses the output is 0. Those house numbers are the zeros, and this unit is a hunt for every one of them. Take f(x) = x³ − 2x² − 5x + 6. Its highest power is 3, so the Fundamental Theorem of Algebra says it has exactly 3 zeros, where a repeated zero counts once for each repeat. You know when the hunt is over.

  You cannot knock on every door, so the unit hands you tools. The Rational Zero Theorem writes the list of doors worth trying: a factor of the last number, 6, over a factor of the first number, 1. That gives ±1, ±2, ±3 and ±6, eight doors, and every zero that is a whole number or a fraction is behind one of them. Descartes' Rule of Signs reads the plus and minus signs and says to expect 2 or 0 zeros to the right of 0 and exactly 1 to the left. To knock, put the house number into f. At door 1: 1 − 2 − 5 + 6 = 0. The Factor Theorem says an output of 0 means x − 1 is a factor, and the Remainder Theorem says dividing by x − 1 leaves that same 0 as its leftover.

  Each zero you find shrinks the hunt. Dividing f(x) by x − 1 leaves x² − x − 6, and the quadratic formula gives its two zeros, −2 and 3. All 3 zeros are found: −2, 1 and 3. In other polynomials some zeros are not on the street at all. They are numbers built with i, where i² = −1, and when every number in the polynomial is real they come as a complex conjugate pair, such as 2 + i and 2 − i. The hunt also runs backward: from the zeros and one more point on the graph, you can write the polynomial.
visual:
  kind: number_line
  params:
    lo: null
    hi: null
    notation: false
    marks:
    - - -6
      - −6
    - - -3
      - −3
    - - -2
      - zero
    - - -1
      - −1
    - - 1
      - zero
    - - 2
      - "2"
    - - 3
      - zero
    - - 6
      - "6"
  caption: The street runs on in both directions, the list picks out eight doors, and only the three marked zero, at −2, 1 and 3, give an output of 0.
```

## The plan

```quarry-plan
know:
- '**Remainder Theorem**: divide f(x) by x − c and the remainder is f(c). Plugging in c gives the same number as the remainder from dividing by x − c.'
- '**Factor Theorem**: x − c is a factor of f(x) exactly when f(c) = 0. It runs both ways.'
- 'The sign inside a factor: the zero c goes with the factor x − c. The zero 3 gives x − 3, and the zero −2 gives x + 2.'
- '**Rational Zero Theorem**, the list: every rational zero looks like ± [[factor of the constant term|factor of the leading coefficient]]. The list holds candidates, not zeros, so test each one.'
- '**Fundamental Theorem of Algebra**: a polynomial of degree n has exactly n zeros, counted with multiplicity. A zero that repeats counts once for each repeat.'
- 'Complex conjugate pairs: when every coefficient is real and a + bi, with b ≠ 0, is a zero, then a − bi is a zero too.'
rebuild:
- Why the remainder is f(c). Do not memorize a proof. Write f(x) = (x − c) · q(x) + r and put c in for x. The first part becomes 0 · q(c) = 0, so f(c) = r.
- Why the Factor Theorem follows. The remainder is f(c), so f(c) = 0 means nothing is left over, and f(x) = (x − c) · q(x).
- 'Two ways to get f(c): plug c into every power, or run synthetic division by c and read the last number in the bottom row. They must agree, so one checks the other.'
- 'The whole search for zeros. Do not memorize it as a script. Rebuild it from the picture of a box inside a box: list the candidates, test one, divide out the zero that works, repeat on the smaller quotient, and use the quadratic formula once the top power is x². If no candidate works while the top power is 3 or more, the search needs another method.'
- 'f(−x) for Descartes'' Rule of Signs. Do not memorize a second polynomial. Put −x in for x: each term with an odd power changes sign, and each term with an even power, and the constant term, keeps its sign.'
- A polynomial from its zeros. One factor x − c for each zero, a number a in front, then put the known point in for x and y and solve for a.
- The factor from a complex conjugate pair. Multiply (x − (p + qi))(x − (p − qi)) and use i² = −1 to get (x − p)² + q². It takes a few lines, so the result also goes on the cheat sheet.
sheet:
- 'Division form: f(x) = (x − c) · q(x) + r, with r = f(c).'
- 'Rational Zero Theorem, the fine print: every coefficient is an integer, the constant term is not 0, and [[p|q]] is in lowest terms. The list is ± [[factor of a_{0}|factor of a_{n}]].'
- 'Descartes'' Rule of Signs. Positive real zeros: the number of sign changes in f(x), or less than that by an even number. Negative real zeros: the same count for f(−x). Skip missing terms. Count zeros with multiplicity. A zero at x = 0 belongs to neither group. Look this up; do not memorize the wording.'
- 'Factored form: f(x) = a_{n}(x − c_{1})(x − c_{2}) ··· (x − c_{n}), where a_{n} is the leading coefficient.'
- A complex conjugate pair p + qi and p − qi gives the factor (x − p)² + q².
- 'Finding a from a point (x_{0}, y_{0}) that is not a zero: solve y_{0} = a(x_{0} − c_{1})(x_{0} − c_{2}) ··· (x_{0} − c_{n}).'
- 'The search in order: candidates, test, divide, repeat. It finishes once the quotient has degree 2 or less: the quadratic formula, a linear equation, or a nonzero constant with no zeros.'
devices:
- 'Remainder Theorem: **the leftover is the plug-in**. The remainder from dividing by x − c and the value from plugging in c are the same number.'
- 'Factor Theorem: **nothing left over, factor found**. Remainder 0, f(c) = 0 and x − c is a factor are three ways to say one thing.'
- 'The sign inside a factor: **the factor shows the opposite sign**. x − 3 holds the zero 3, and x + 2 holds the zero −2. To check, set the factor equal to 0 and solve.'
- 'Rational Zero Theorem: **last over first, plus or minus**. Factors of the last number go on top, and factors of the first number go on the bottom.'
- 'Fundamental Theorem of Algebra: **the degree is the head count**. Degree 3 means 3 zeros, like a bus with 3 seats that are always all filled.'
- 'Complex conjugate pairs: **nonreal zeros come as twins**. Same two numbers, opposite sign in front of the i part: 2 + i and 2 − i.'
```

## Refreshers

```quarry-refresh
title: Synthetic division
plain: 'Synthetic division is a shorter way to divide a polynomial by x − c. You leave the letters out and work only with the numbers in front of them, called coefficients. It runs like a running total on a receipt: bring down the first number, multiply it by c, add the result to the next number, and repeat. The last number you write is the remainder, the part left over. The numbers before it are the coefficients of the quotient, which is the answer to the division. The quotient always starts one power lower than the polynomial you divided.'
steps:
- 'The problem: divide x³ − 4x² + x + 10 by x − 3. In plain words, find what x − 3 must be multiplied by to rebuild the polynomial, and what is left over.'
- Find c. The divisor is x − 3, so c = 3. The table uses the number that makes the divisor zero, and 3 − 3 = 0.
- 'Write the coefficients in a row: 1, −4, 1, 10. Every power from x³ down to the constant needs a seat, in order. A missing power gets a 0.'
- Bring down the first coefficient, 1, to the bottom row. Nothing sits above it to add yet.
- 'Multiply that 1 by c: 1 × 3 = 3. Write the 3 under the −4 and add: −4 + 3 = −1. Multiply, then add, is the whole pattern.'
- 'Multiply the −1 by 3: −1 × 3 = −3. Write it under the 1 and add: 1 + (−3) = −2.'
- 'Multiply the −2 by 3: −2 × 3 = −6. Write it under the 10 and add: 10 + (−6) = 4.'
- 'Read the bottom row: 1, −1, −2, 4. The last number, 4, is the remainder. The others are the quotient''s coefficients, starting one power lower: x² − x − 2.'
- 'Write the result: x³ − 4x² + x + 10 = (x − 3)(x² − x − 2) + 4. Check by multiplying back: (x − 3)(x² − x − 2) = x³ − x² − 2x − 3x² + 3x + 6 = x³ − 4x² + x + 6, and adding the remainder 4 gives x³ − 4x² + x + 10.'
why: 'Synthetic division is long division with the letters erased. In long division by x − 3, each round multiplies the newest quotient term by −3 and subtracts. Subtracting a multiple of −3 is the same as adding a multiple of 3, so the table uses c = 3 and adds. The powers of x never change the arithmetic. They only hold places, so the table drops them and lets each column hold the place. That is also why a missing power needs a 0: without it, every later number slides into the wrong column.'
tryit:
- q: Divide x³ + 2x² − 5x − 6 by x − 2. Give the quotient and the remainder.
  a: |-
    c = 2. Top row: 1, 2, −5, −6. Bottom row: 1, 4, 3, 0.
    Quotient: x² + 4x + 3
    Remainder: 0
  id: college-algebra/zeros-of-polynomial-functions/refresh/synthetic-division/try/divide-x3-2x2-5x
- q: Divide x³ − 7x + 5 by x + 2. Watch for the missing power and the sign of c.
  a: |-
    x + 2 is x − (−2), so c = −2. There is no x² term, so the top row is 1, 0, −7, 5. Bottom row: 1, −2, −3, 11.
    Quotient: x² − 2x − 3
    Remainder: 11
  id: college-algebra/zeros-of-polynomial-functions/refresh/synthetic-division/try/divide-x3-7x-5
- q: Divide 2x³ − 3x² − 5x + 4 by x − 2. Give the quotient and the remainder.
  a: |-
    c = 2. Top row: 2, −3, −5, 4. Bottom row: 2, 1, −3, −2.
    Quotient: 2x² + x − 3
    Remainder: −2
  id: college-algebra/zeros-of-polynomial-functions/refresh/synthetic-division/try/divide-2x3-3x2-5x
visual:
  kind: note
  params:
    lines:
    - Divide x³ − 4x² + x + 10 by x − 3, so c = 3
    - 'Top row: 1, −4, 1, 10'
    - 'Middle row (multiply by 3): 3, −3, −6'
    - 'Bottom row (add down): 1, −1, −2, 4'
    - 'Quotient: x² − x − 2'
    - 'Remainder: 4'
  caption: Notice that the last number of the bottom row stands apart as the remainder, and the numbers before it are the quotient.
counter:
- wrong: Dividing by x + 2 with c = 2 in the corner of the table.
  why: The table needs the number that makes the divisor zero, and 2 + 2 is 4, not 0.
  right: x + 2 = x − (−2), so c = −2.
- wrong: Writing x³ − 7x + 5 as the row 1, −7, 5.
  why: The x² seat is missing, so −7 lands in the x² column and every later sum is wrong.
  right: Write 1, 0, −7, 5, with a 0 holding the x² seat.
tips:
- Multiply along the diagonal, add down the column.
- 'Count the seats before you start: a polynomial of degree 3 needs 4 numbers in the top row.'
- To check any division, multiply the quotient by the divisor and add the remainder. You must get the original polynomial back.
remind:
- skill: Adding signed numbers
  text: 'Adding a negative moves left on the number line: 1 + (−3) = −2.'
- skill: Multiplying signed numbers
  text: 'Unlike signs give a negative, like signs give a positive: −2 × 3 = −6 and (−2) × (−1) = 2.'
id: college-algebra/zeros-of-polynomial-functions/refresh/synthetic-division
```

```quarry-refresh
title: Solving a quadratic with the quadratic formula
plain: 'A quadratic equation has x² as its highest power, such as x² − 4x + 13 = 0. The quadratic formula is a recipe that solves every one of them. You read off three numbers, a, b and c, drop them into the formula, and do the arithmetic. It works like a vending machine: put in the three numbers and the solutions come out. The part under the square root, b² − 4ac, is called the discriminant. When it is negative, no real number is its square root, so the answers use i, the number whose square is −1. Those answers are called complex solutions.'
steps:
- 'The problem: solve x² − 4x + 13 = 0. In plain words, find every x that makes x² − 4x + 13 equal 0.'
- 'Read off a, b and c by matching with ax² + bx + c = 0: a = 1, b = −4, c = 13. Keep each sign with its number.'
- 'Compute the discriminant: b² − 4ac = (−4)² − 4 × 1 × 13 = 16 − 52 = −36. Squaring −4 gives positive 16, because a negative times a negative is positive.'
- 'Take the square root of the discriminant: √{−36} = √{36} × √{−1} = 6i. The letter i stands for √{−1}, which lets you write the root of a negative number.'
- 'Fill in the formula: x = [[−b ± √{b² − 4ac}|2a]] = [[4 ± 6i|2]]. Here −b is −(−4) = 4, and 2a is 2 × 1 = 2.'
- 'Divide both parts of the top by 2: x = 2 ± 3i. Both the 4 and the 6i sit over the 2, so both get divided.'
- 'Write the two solutions: x = 2 + 3i and x = 2 − 3i. The sign ± is read plus or minus and gives one solution for each sign.'
- Check x = 2 + 3i by plugging it in. (2 + 3i)² = 4 + 12i + 9i² = 4 + 12i − 9 = −5 + 12i, because i² = −1. Then −5 + 12i − 4(2 + 3i) + 13 = −5 + 12i − 8 − 12i + 13 = 0.
why: 'The formula comes from completing the square on ax² + bx + c = 0 once, with letters in place of numbers, so nobody has to redo that work for each equation. The ± appears because two different numbers have the same square: both 6 and −6 square to 36. When the discriminant is negative, no real number squares to it, since a real number times itself is never negative. The number i was invented to fill that gap, with i² = −1 by definition. So a negative discriminant always gives two solutions that differ only in the sign in front of the i part.'
tryit:
- q: Solve x² + 2x + 5 = 0.
  a: |-
    a = 1, b = 2, c = 5. Discriminant: 2² − 4 × 1 × 5 = 4 − 20 = −16, and √{−16} = 4i.
    x = [[−2 ± 4i|2]] = −1 ± 2i
    Solutions: x = −1 + 2i and x = −1 − 2i
  id: college-algebra/zeros-of-polynomial-functions/refresh/solving-a-quadratic-with-the-quadratic-formula/try/solve-x2-2x-5
- q: Solve 2x² − 3x − 2 = 0.
  a: |-
    a = 2, b = −3, c = −2. Discriminant: (−3)² − 4 × 2 × (−2) = 9 + 16 = 25, and √{25} = 5.
    x = [[3 ± 5|4]]
    Solutions: x = 2 and x = −[[1|2]]
  id: college-algebra/zeros-of-polynomial-functions/refresh/solving-a-quadratic-with-the-quadratic-formula/try/solve-2x2-3x-2
- q: Solve x² − 6x + 7 = 0. Give exact answers.
  a: |-
    a = 1, b = −6, c = 7. Discriminant: 36 − 28 = 8, and √{8} = √{4 × 2} = 2√{2}.
    x = [[6 ± 2√{2}|2]] = 3 ± √{2}
    Solutions: x = 3 + √{2} and x = 3 − √{2}
  id: college-algebra/zeros-of-polynomial-functions/refresh/solving-a-quadratic-with-the-quadratic-formula/try/solve-x2-6x-7
visual:
  kind: note
  params:
    lines:
    - ax² + bx + c = 0
    - x = [[−b ± √{b² − 4ac}|2a]]
    - 'b² − 4ac > 0: two real solutions'
    - 'b² − 4ac = 0: one real solution'
    - 'b² − 4ac < 0: two complex solutions with i'
  caption: Notice that the sign of b² − 4ac alone tells you what kind of solutions to expect.
counter:
- wrong: Computing the discriminant of x² − 4x + 13 as −16 − 52 = −68.
  why: (−4)² means −4 times −4, which is positive 16. The square covers the sign.
  right: (−4)² − 4 × 1 × 13 = 16 − 52 = −36.
- wrong: Simplifying [[4 ± 6i|2]] to 2 ± 6i.
  why: The 2 on the bottom divides the whole top, not only the first number.
  right: '[[4|2]] ± [[6i|2]] = 2 ± 3i.'
tips:
- Compute the discriminant first, on its own line. Its sign tells you what kind of answers to expect before you finish.
- 'Write b in parentheses when it is negative: (−4)², never −4².'
- A negative discriminant always gives two answers that match except for the sign in front of the i part.
remind:
- skill: The number i
  text: i is defined by i² = −1, so √{−9} = √{9} × √{−1} = 3i.
- skill: Pulling a square out of a root
  text: 'Split off the largest perfect square: √{8} = √{4 × 2} = 2√{2}.'
id: college-algebra/zeros-of-polynomial-functions/refresh/solving-a-quadratic-with-the-quadratic-formula
```

```quarry-refresh
title: Factors of a positive whole number
plain: 'A factor of a positive whole number is an integer, positive or negative, that divides it with nothing left over. The factors of 12 are the pile sizes you can use to split 12 cookies into equal piles with no cookie left out. Factors come in pairs: if 3 piles of 4 work, then 4 piles of 3 work too, so 3 and 4 are both factors. Negative numbers count as well, because a negative times a negative is positive: (−3) × (−4) = 12. In this unit you will list the factors of a number often, positive and negative, and the list has to be complete.'
steps:
- 'The problem: list every positive and negative factor of 12. In plain words, find every integer that divides 12 with a leftover of 0.'
- 'Start at 1 and ask: does 1 divide 12? Yes, 12 ÷ 1 = 12. Write the pair 1 and 12. Every division that works hands you two factors at once.'
- 'Try 2: 12 ÷ 2 = 6, no leftover. Write the pair 2 and 6.'
- 'Try 3: 12 ÷ 3 = 4, no leftover. Write the pair 3 and 4.'
- 'Try 4: it is already on the list, as the partner of 3. Once the number you are testing has shown up as a partner, the pairs start repeating, so stop.'
- 'Put the positive factors in order: 1, 2, 3, 4, 6, 12.'
- 'Add the negatives: −1, −2, −3, −4, −6, −12. Each one works because two negatives multiply to a positive, for example (−2) × (−6) = 12.'
- 'Write the full list in short form: ±1, ±2, ±3, ±4, ±6, ±12. The sign ± is read plus or minus and means both versions. That is 12 factors in all.'
why: 'Factors pair up because division undoes multiplication: if 12 ÷ 3 = 4 exactly, then 3 × 4 = 12, and both numbers divide 12. Testing in order from 1 and writing both partners each time means nothing gets skipped. You can stop once the test number has already appeared as a partner, because any larger factor has a smaller partner that you already tested. The negatives belong on the list because the sign rule gives the same product: (−3) × (−4) = 12.'
tryit:
- q: List every positive and negative factor of 18.
  a: |-
    Pairs: 1 × 18, 2 × 9, 3 × 6. Both 4 and 5 leave a leftover, and 6 is already listed, so stop.
    ±1, ±2, ±3, ±6, ±9, ±18
  id: college-algebra/zeros-of-polynomial-functions/refresh/factors-of-a-whole-number/try/list-every-positive-and-negative-factor
- q: List every positive and negative factor of 7.
  a: |-
    Only 1 × 7 works. Nothing between 1 and 7 divides 7 without a leftover.
    ±1, ±7
  id: college-algebra/zeros-of-polynomial-functions/refresh/factors-of-a-whole-number/try/list-every-positive-and-negative-factor-2
- q: List every positive and negative factor of 20.
  a: |-
    Pairs: 1 × 20, 2 × 10, 4 × 5. Dividing by 3 leaves a leftover.
    ±1, ±2, ±4, ±5, ±10, ±20
  id: college-algebra/zeros-of-polynomial-functions/refresh/factors-of-a-whole-number/try/list-every-positive-and-negative-factor-3
visual:
  kind: note
  params:
    lines:
    - "1 × 12 = 12"
    - "2 × 6 = 12"
    - "3 × 4 = 12"
    - (−1) × (−12) = 12, and the same for each pair
    - 'Factors of 12: ±1, ±2, ±3, ±4, ±6, ±12'
  caption: Notice that the factors come in pairs, small with large, and that every pair has a negative twin.
counter:
- wrong: Listing the factors of 12 as 2, 3, 4, 6.
  why: "1 and 12 are factors too, since 1 × 12 = 12, and every negative factor is missing."
  right: ±1, ±2, ±3, ±4, ±6, ±12.
- wrong: Counting 5 or 8 as a factor of 12.
  why: "12 ÷ 5 leaves 2 left over, and 12 ÷ 8 leaves 4 left over."
  right: A factor must divide with a leftover of 0.
tips:
- Write factors as pairs, small with large, and you will not skip one.
- "1 and the number itself are always on the list."
- 'Count your list at the end: positive factors come in pairs, so the count is even unless the number is a perfect square such as 9 or 16.'
remind:
- skill: Sign rule for multiplying
  text: 'Negative times negative is positive: (−2) × (−6) = 12.'
id: college-algebra/zeros-of-polynomial-functions/refresh/factors-of-a-whole-number
```

## Vocabulary

```quarry-vocab
- term: Remainder Theorem
  plain: When you divide a polynomial f(x) by x − c, the remainder equals f(c), the value you get by plugging c into f.
  like: 'Two roads to one number: divide and read the leftover, or plug in.'
  example: f(x) = x³ − 4x² + x + 10 divided by x − 3 leaves remainder 4, and f(3) = 27 − 36 + 3 + 10 = 4.
  visual:
    kind: machine
    params:
      input: x = 3
      rule: f(x) = x³ − 4x² + x + 10
      output: "4, the remainder after dividing by x − 3"
    caption: Notice that the output of the machine at 3 is the same number as the remainder when f(x) is divided by x − 3.
  id: college-algebra/zeros-of-polynomial-functions/term/remainder-theorem
- term: Factor Theorem
  plain: x − c is a factor of f(x) exactly when f(c) = 0. Finding a zero and finding a factor are the same discovery.
  like: 'A key and a lock: if c turns f into 0, then x − c fits f.'
  example: 'f(x) = x² − 2x − 3 has f(3) = 9 − 6 − 3 = 0, so x − 3 is a factor: x² − 2x − 3 = (x − 3)(x + 1).'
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
      points:
      - - -1
        - 0
        - zero −1, factor x + 1
      - - 3
        - 0
        - zero 3, factor x − 3
    caption: Notice that each point where y = x² − 2x − 3 crosses the x-axis is a zero, and each zero gives one factor.
  id: college-algebra/zeros-of-polynomial-functions/term/factor-theorem
- term: Rational Zero Theorem
  plain: With integer coefficients, every zero that is a fraction has the form ±[[p|q]], where p is a factor of the constant term and q is a factor of the leading coefficient.
  like: 'A short list of suspects: no fraction off the list can be a zero.'
  example: 'f(x) = 2x³ − 3x² − 8x − 3: p is ±1, ±3 and q is ±1, ±2, so the candidates are ±1, ±3, ±[[1|2]], ±[[3|2]].'
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      notation: false
      marks:
      - - -3
        - −3
      - - -1.5
        - −[[3|2]]
      - - -1
        - −1
      - - -0.5
        - −[[1|2]]
      - - 0.5
        - '[[1|2]]'
      - - 1
        - "1"
      - - 1.5
        - '[[3|2]]'
      - - 3
        - "3"
    caption: Notice that the eight candidates for 2x³ − 3x² − 8x − 3 are the only spots where a rational zero can sit, and its zeros −1, −[[1|2]] and 3 are three of them.
  id: college-algebra/zeros-of-polynomial-functions/term/rational-zero-theorem
- term: Fundamental Theorem of Algebra
  plain: Every polynomial of degree 1 or more has at least one zero in the complex numbers. As a result, a polynomial of degree n has exactly n zeros, counted with multiplicity.
  like: A parking lot with n spaces where every space is taken.
  example: 'f(x) = x³ − 3x² + 4 = (x + 1)(x − 2)² has degree 3 and zeros −1, 2, 2: three zeros, with 2 counted twice.'
  visual:
    kind: note
    params:
      lines:
      - degree n gives n zeros, counted with multiplicity
      - x³ − 3x² + 4 = (x + 1)(x − 2)²
      - 'zeros: −1, 2, 2'
      - degree 3, three zeros
    caption: Notice that the zero 2 is counted twice because its factor appears twice, which brings the count up to the degree.
  id: college-algebra/zeros-of-polynomial-functions/term/fundamental-theorem-of-algebra
- term: Linear Factorization Theorem
  plain: Every polynomial of degree n breaks into exactly n factors of the form (x − c), times its leading coefficient. The numbers c are its zeros and may be complex.
  like: Any tower of n bricks comes apart into n single bricks.
  example: "2x² − 2x − 12 = 2(x − 3)(x + 2), and x² + 4 = (x − 2i)(x + 2i)."
  visual:
    kind: area
    params:
      rows:
      - x
      - −3
      cols:
      - x
      - "+2"
      cells:
      - - x²
        - "2x"
      - - −3x
        - −6
    caption: Notice that the two linear factors x − 3 and x + 2 are the sides of the rectangle, and the four parts add up to x² − x − 6.
  id: college-algebra/zeros-of-polynomial-functions/term/linear-factorization-theorem
- term: complex conjugate pair
  plain: 'Two complex numbers a + bi and a − bi: the same real part, opposite signs on the i part. Nonreal zeros of a polynomial with real coefficients always arrive together as such a pair.'
  like: 'Twins who always show up together: if one is a zero, so is the other.'
  example: x² − 4x + 13 has the zeros 2 + 3i and 2 − 3i.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 2
      k: 9
      xr:
      - -2
      - 6
      yr:
      - -2
      - 20
      points:
      - - 2
        - 9
        - lowest point (2, 9)
    caption: Notice that y = x² − 4x + 13 never touches the x-axis, so it has no real zeros, and its two zeros are the complex conjugate pair 2 + 3i and 2 − 3i.
  id: college-algebra/zeros-of-polynomial-functions/term/complex-conjugate-pair
- term: Descartes' Rule of Signs
  plain: 'Said day-KART. Count the sign changes in f(x): the number of positive real zeros, counted with multiplicity, is that count, or less by an even number. Use f(−x) for negative real zeros.'
  like: 'A weather forecast for zeros: it says how many to expect, not where they are.'
  example: 'f(x) = x³ − 2x² − 5x + 6 has signs +, −, −, +: two changes, so 2 or 0 positive real zeros.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = x³ − 2x² − 5x + 6
      - 'signs: +, −, −, +'
      - "2 changes: 2 or 0 positive real zeros"
      - f(−x) = −x³ − 2x² + 5x + 6
      - 'signs: −, −, +, +'
      - "1 change: exactly 1 negative real zero"
      - 'actual zeros: −2, 1, 3'
    caption: Notice that the forecast of 2 or 0 positive zeros and exactly 1 negative zero matches the actual zeros −2, 1 and 3.
  id: college-algebra/zeros-of-polynomial-functions/term/descartes-rule-of-signs
```
