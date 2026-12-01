---
id: "389451e5-8e84-5d01-b1ad-b4acf6608124"
slug: the-factor-theorem
title: The Factor Theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem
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
    section: "3.6 Zeros of Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-6-zeros-of-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: 'The Factor Theorem: k is a zero of f(x) if and only if x − k is a factor of f(x).'
---

# The Factor Theorem

## In plain words

**The big picture:** Use a zero remainder to confirm a factor and reduce the polynomial. The Remainder Theorem gave the output; the Factor Theorem explains what an output of zero means. Next, learn which inputs are worth testing.

A factor divides with nothing left over, like boxes that hold an exact number of muffins. For a polynomial, x − c is a factor exactly when f(c) = 0. Substitution tests the factor. Synthetic division also gives the smaller polynomial that remains.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - '**Factor Theorem**'
  - f(c) = 0
  - exactly when
  - x − c is a factor of f(x)
  - Zero 5 gives the factor x − 5
  - Zero −4 gives the factor x + 4
caption: A zero and a factor are the same piece of information, written with opposite signs.
```

## Why it works

Division gives f(x) = (x − c)q(x) + f(c). If f(c) = 0, this is a product with x − c as a factor. In reverse, substituting c into (x − c)q(x) gives zero. The test works in both directions.

## The rule

**Factor Theorem.** For a polynomial f(x) and a number c: x − c is a factor of f(x) exactly when f(c) = 0. [src:openstax] When that happens, f(x) = (x − c)·q(x), where q(x) is the quotient from dividing f(x) by x − c.

## How to do it

1. For f(x) = x³ − 2x² − 19x + 20, test x − 5. Set x − 5 = 0 to get c = 5, the input the Factor Theorem requires.
2. Use coefficients 1, −2, −19, 20. Synthetic division keeps one entry per power. Bring down 1, then multiply by 5 and add: −2 + 5 = 3, −19 + 15 = −4, and 20 − 20 = 0.
3. The Remainder Theorem gives f(5) = 0. The Factor Theorem therefore confirms x − 5 as a factor. Read the other entries one degree lower to get f(x) = (x − 5)(x² + 3x − 4).
4. Factor the quadratic using two numbers with product −4 and sum 3: 4 and −1. The product-and-sum rule gives x² + 3x − 4 = (x + 4)(x − 1), so keep all factors: f(x) = (x − 5)(x + 4)(x − 1).
5. Check by expanding the factors to recover x³ − 2x² − 19x + 20; the distributive rule verifies the whole polynomial. Also substitute x = 2: both forms give −18, as the worked example shows.

## Table

```quarry-table
head:
- Zero c
- Factor x − c
- Put the zero into the factor
rows:
- - "5"
  - x − 5
  - "5 − 5 = 0"
- - −4
  - x + 4
  - −4 + 4 = 0
- - "0"
  - x
  - the factor x − 0 is x, and x is 0 at x = 0
- - '[[1|2]]'
  - x − [[1|2]]
  - '[[1|2]] − [[1|2]] = 0'
```

## Worked example

```quarry-example
title: Confirm a factor, then factor a cubic completely
q: Show that x − 5 is a factor of f(x) = x³ − 2x² − 19x + 20. Then factor f(x) completely.
steps:
- do: 'Say what the question asks. To show that x − 5 is a factor means: put 5 in and show the output is 0. To factor completely means: write f(x) as a product of pieces that cannot be split any further.'
  because: 'Knowing the target tells you when you are done: first a remainder of 0, then a product of the simplest factors.'
- do: 'Read c from the factor: x − 5 has c = 5.'
  because: The Factor Theorem is stated for x − c. Matching x − 5 to x − c gives c = 5.
- do: Set up synthetic division with 5 outside and the coefficients 1, −2, −19, 20 in the top row.
  because: The powers x³, x², x and the constant are all present, so no 0 placeholder is needed.
- do: Bring down the 1. Then multiply by 5 and add, column by column. 5 × 1 = 5 and −2 + 5 = 3. 5 × 3 = 15 and −19 + 15 = −4. 5 × (−4) = −20 and 20 + (−20) = 0. The bottom row is 1, 3, −4, 0.
  because: This is the synthetic division routine. Each new bottom number is the top number plus 5 times the bottom number before it.
- do: 'Read the last number: 0. So f(5) = 0, and x − 5 is a factor.'
  because: The Remainder Theorem says the last number is f(5). The Factor Theorem says a remainder of 0 means x − 5 divides f(x) with nothing left over.
- do: 'Read the quotient from the rest of the bottom row: 1, 3, −4 means x² + 3x − 4. So f(x) = (x − 5)(x² + 3x − 4).'
  because: Dividing a cubic by x − 5 lowers the degree by one, so the three numbers stand for x², x and the constant.
- do: Factor the quotient x² + 3x − 4. Two numbers that multiply to −4 and add to 3 are 4 and −1, so x² + 3x − 4 = (x + 4)(x − 1).
  because: "4 × (−1) = −4 and 4 + (−1) = 3. A quadratic with leading coefficient 1 factors from such a pair."
- do: 'Write the full answer: f(x) = (x − 5)(x + 4)(x − 1). Then plug the two new zeros back into the original. f(−4) = −64 − 32 + 76 + 20 = 0 and f(1) = 1 − 2 − 19 + 20 = 0.'
  because: 'Each factor promises a zero: x + 4 promises −4 and x − 1 promises 1. Putting them into the original polynomial shows that both promises hold.'
a: |-
  x − 5 is a factor, because f(5) = 0.
  f(x) = (x − 5)(x + 4)(x − 1)
check: 'Put x = 2 into both forms. Original: 2³ − 2·2² − 19·2 + 20 = 8 − 8 − 38 + 20 = −18. Factored: (2 − 5)(2 + 4)(2 − 1) = (−3)(6)(1) = −18. The two outputs match. At x = 0 the original gives 20 and the factored form gives (−5)(4)(−1) = 20, which also matches.'
visuals:
- kind: note
  params:
    lines:
    - c = 5
    - 'Top row: 1, −2, −19, 20'
    - 'Numbers added: 5, 15, −20'
    - 'Bottom row: 1, 3, −4, 0'
    - 'Last number 0: x − 5 is a factor'
    - 'Quotient: x² + 3x − 4'
  caption: The last number of the bottom row tests the factor, and the numbers before it are the quotient.
- kind: number_line
  params:
    lo: null
    hi: null
    notation: false
    marks:
    - - -4
      - x + 4
    - - 1
      - x − 1
    - - 5
      - x − 5
  caption: The ticks sit at the zeros −4, 1 and 5, and each one carries the factor that is 0 there.
id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/example
asks: Test a factor and factor the polynomial.
plan: Confirm a zero remainder, factor the quotient, and check with a test value.
```

## The trap

Wrong: turn the zero c into x + c. Right: use x − c and substitute c to check.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'The graph of f(x) = x² − 2x − 3 meets the x-axis at x = −1 and at x = 3. On the x-axis the height is 0, so f(−1) = 0 and f(3) = 0. Each meeting point hands you a factor: the zero −1 gives x + 1 and the zero 3 gives x − 3. Multiply them and the polynomial comes back: (x + 1)(x − 3) = x² − 3x + x − 3 = x² − 2x − 3.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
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
    caption: Each point where the curve meets the x-axis is a zero, and each zero gives one factor.
- label: With small numbers
  text: 'Start with whole numbers: 12 ÷ 3 = 4 with remainder 0, so 3 is a factor and 12 = 3 × 4. Now a small polynomial, f(x) = x² + x − 6. Put in 2: f(2) = 4 + 2 − 6 = 0. So x − 2 is a factor, and x² + x − 6 = (x − 2)(x + 3). Put in 1: f(1) = 1 + 1 − 6 = −4. That is not 0, so x − 1 is not a factor. Dividing by x − 1 leaves −4 behind: x² + x − 6 = (x − 1)(x + 2) − 4.'
  visual:
    kind: area
    params:
      rows:
      - x
      - −2
      cols:
      - x
      - "3"
      cells:
      - - x²
        - "3x"
      - - −2x
        - −6
    caption: A rectangle with sides x − 2 and x + 3 has parts that add up to x² + x − 6, with nothing left over.
- label: As a story
  text: 'Think of each factor as a light switch on one wire. The factor x − 5 switches off at exactly one input, x = 5, because 5 − 5 = 0. Factors are multiplied together, and 0 times anything is 0, so one switch that is off turns the whole polynomial to 0. That is why a factor x − 5 forces f(5) = 0. The Factor Theorem adds the reverse: if the output is 0 at the input 5, there must be a switch x − 5 somewhere inside the polynomial.'
- label: Why it must be true
  text: Any polynomial can be written as f(x) = (x − c)·q(x) + f(c). That one line is the Remainder Theorem. The number f(c) at the end is the only thing standing between f(x) and a clean product. When f(c) = 0 it disappears, and f(x) = (x − c)·q(x). When f(c) is any other number it stays, and x − c does not divide evenly.
- label: Rule of thumb
  text: 'A 0 at the end of the synthetic division row means factor. Any other number at the end means not a factor. Then flip the sign to go between a zero and its factor: the zero 5 goes with x − 5, and the zero −4 goes with x + 4.'
```

## Ways to say and write it

```quarry-forms
words: x minus c is a factor of f exactly when f of c equals zero.
sentence: The number c is a zero of the polynomial f(x) exactly when x − c divides f(x) with no remainder. The words exactly when mean the statement works in both directions.
math:
- f(c) = 0
- f(x) = (x − c)·q(x)
- f(x) ÷ (x − c) leaves remainder 0
- for a real zero c, the graph of f meets the x-axis at x = c
analogy: "12 muffins fill boxes of 3 with none left over, so 3 is a factor of 12. Boxes of 5 leave 2 behind, so 5 is not."
visual:
  kind: machine
  params:
    input: "2"
    rule: x² + x − 6
    output: "0"
  caption: The input 2 comes out as 0, so x − 2 is a factor of x² + x − 6.
```

## Strategy

```quarry-strategy
title: 'What it asks: Test a factor and factor the polynomial.'
steps:
- Set the proposed factor equal to zero to find c.
- Write every coefficient, including zeros for missing powers.
- Run synthetic division with c. A zero remainder confirms the factor.
- Read the quotient from the other bottom entries, starting one degree lower.
- Factor the quotient if possible. Keep the original factor in the answer.
- 'Check: plug one test value into the original and into the factored form.'
flow:
- ask: Is the remainder zero?
  "yes": Keep the factor and solve or factor the quotient.
  "no": The proposed expression is not a factor.
- ask: Does the quadratic quotient factor over the requested numbers?
  "yes": Write its factors.
  "no": Use the quadratic formula, or keep it intact when it has no real zero and real factors are requested.
```

## Going further

```quarry-parts
- title: A given linear factor
  plain: A factor is one piece of a product. Its zero opens the first lock. The remaining factor may hide square roots, or may never reach zero for a real input. A number before x changes which input opens the lock.
  facts:
  - For ax + b with a ≠ 0, the zero is −b/a. Ordinary synthetic division uses that zero and divides by x − c.
  - Its quotient is a times the quotient for ax + b. Keep that scale when writing the factorization.
  - For all real zeros, solve the leftover quadratic and keep only its real solutions.
  visual:
    kind: note
    params:
      lines:
      - "3x + 4 = 0 → x = −4/3"
      - 'Synthetic quotient: 3x² − 21'
      - f(x) = (3x + 4)(x² − 7)
      - 'Real zeros: −4/3, √{7}, −√{7}'
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/parts/a-given-linear-factor/example
    title: A given factor with a number before x
    q: Given that 3x + 4 is a factor of f(x) = 3x³ + 4x² − 21x − 28, find all real zeros. Give exact values.
    steps:
    - do: 'Solve 3x + 4 = 0: x = −[[4|3]].'
      because: A factor contributes the input that makes it zero. Divide by the coefficient of x after moving the constant.
    - do: Use c = −[[4|3]] in synthetic division on 3, 4, −21, −28. Bring down 3. Then 4 + 3(−[[4|3]]) = 4 − 4 = 0. Then −21 + 0(−[[4|3]]) = −21. Then −28 + (−21)(−[[4|3]]) = −28 + 28 = 0. The bottom row is 3, 0, −21, 0.
      because: The table divides by x − c. Each entry is the coefficient above it plus c times the entry to its left. The row gives quotient 3x² − 21 and remainder 0.
    - do: f(x) = (x + [[4|3]])(3x² − 21) = (3x + 4)(x² − 7).
      because: The quotient 3x² − 21 equals 3(x² − 7). Moving that 3 into x + [[4|3]] gives back the given factor 3x + 4.
    - do: x² − 7 = 0 gives x = ±√{7}.
      because: Set the other factor equal to 0 to find the remaining real zeros. A positive square has two opposite square roots.
    - do: The real zeros are −[[4|3]], √{7} and −√{7}.
      because: All three are real numbers, so all three are listed. Keep the square roots exact.
    a: |-
      x = −[[4|3]]
      x = √{7}
      x = −√{7}
    check: Multiply (3x + 4)(x² − 7) to recover 3x³ + 4x² − 21x − 28. Substitution into each factor gives 0 at its stated real zeros.
    hints:
    - Set the given factor equal to 0 before choosing the number for synthetic division.
    asks: Find all real zeros from a given linear factor.
    plan: Find the given factor’s zero, divide it out, and solve the quotient over the reals.
  counter:
  - wrong: Use c = −4 for the factor 3x + 4.
    why: "3(−4) + 4 = −8, so that input does not make the factor zero."
    right: Use c = −4/3.
  tips:
  - Try the two matching practice problems in the ladder after the main worked example.
  strategy:
    title: 'What it asks: Find all real zeros from a given linear factor.'
    steps:
    - Set the given factor equal to zero, even if its x coefficient is not one.
    - Use that zero in synthetic division, with placeholders for missing powers.
    - Solve the quotient by factoring or the quadratic formula.
    - Keep the real solutions and the zero used in division. State any multiplicity.
    - Check by substitution or by expanding the factors.
```

## Common mistakes

```quarry-counter
- wrong: f(3) = 0 for f(x) = x² − 5x + 6, so x + 3 is a factor.
  why: The factor carries the zero with its sign flipped. The zero 3 goes with x − 3, because 3 − 3 = 0. The factor x + 3 goes with the zero −3, and f(−3) = 9 + 15 + 6 = 30, which is not 0.
  right: 'x − 3 is a factor: x² − 5x + 6 = (x − 3)(x − 2).'
- wrong: Testing x − 2 on f(x) = x³ − 7x + 6 with the top row 1, −7, 6. The bottom row comes out 1, −5, −4, so x − 2 looks like it is not a factor.
  why: 'The x² term is missing and its column was skipped, so the three numbers were read as a quadratic: 1 as the x² coefficient, −7 as the x coefficient and 6 as the constant. The division was done on x² − 7x + 6, which is a different polynomial.'
  right: Use the top row 1, 0, −7, 6. The bottom row is 1, 2, −3, 0. The remainder is 0, so x − 2 is a factor, and f(x) = (x − 2)(x² + 2x − 3) = (x − 2)(x + 3)(x − 1).
- wrong: Reading the bottom row 1, 3, −4, 0 of a cubic as the quotient x³ + 3x² − 4x.
  why: The last number is the remainder, not a coefficient. Dividing by x − c also lowers the degree by one, so a cubic cannot leave a cubic quotient.
  right: 'Set the remainder aside and start one power lower: 1, 3, −4 means x² + 3x − 4.'
- wrong: f(2) = 1 for f(x) = x² − 3. That is close to 0, so x − 2 is treated as a factor.
  why: A factor needs a remainder of exactly 0. Any other output, however small, is a leftover that stays in the division.
  right: x − 2 is not a factor of x² − 3. The division gives x² − 3 = (x − 2)(x + 2) + 1, with the 1 left over.
```

## Tips

- Memory cue: no leftover, it is a factor. A 0 at the end of the synthetic division row is the whole test.
- A zero and its factor carry opposite signs: the zero 5 goes with x − 5, and the zero −4 goes with x + 4. Put the zero into the factor to confirm it gives 0.
- Synthetic division does two jobs at once. The last number tests the factor, and the numbers before it are the quotient. Do not throw the bottom row away after the test.
- The quotient is always one degree lower than f(x). A cubic leaves a quadratic, and a degree 4 polynomial leaves a cubic.
- Check any factoring by putting one small number, such as x = 0 or x = 2, into the original and into the factored form. If the outputs differ, something went wrong.

## Reminders

```quarry-remind
- skill: Zero of a function
  text: A zero is an input whose output is 0. For f(x) = x − 7 the zero is 7, because 7 − 7 = 0.
- skill: Remainder Theorem
  text: Dividing f(x) by x − c leaves the remainder f(c). For f(x) = x² + 1 and c = 2, the remainder is f(2) = 5.
- skill: Synthetic division
  text: 'Bring down the first number, then multiply by c and add, column by column. For x² + 5x + 6 with c = −2: bring down 1, then 5 + (−2) = 3, then 6 + (−6) = 0.'
- skill: Factoring x² + bx + c
  text: Find two numbers that multiply to c and add to b. For x² + 3x − 4 they are 4 and −1, so x² + 3x − 4 = (x + 4)(x − 1).
- skill: Subtracting a negative
  text: 'Subtracting a negative number is adding: x − (−3) = x + 3.'
- skill: Zero times anything
  text: 'A product is 0 as soon as one piece is 0: 0 × 17 = 0.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: test a factor by plugging in'
  q: Is x − 2 a factor of f(x) = x² − 7x + 10?
  steps:
  - do: 'Say what the question asks: when the input is 2, is the output 0?'
    because: By the Factor Theorem, x − 2 is a factor exactly when f(2) = 0.
  - do: 'Substitute 2: f(2) = 2² − 7·2 + 10 = 4 − 14 + 10 = 0.'
    because: Square first, then multiply, then add and subtract from left to right.
  - do: Conclude that x − 2 is a factor.
    because: The output is 0, so nothing is left over when f(x) is divided by x − 2.
  a: Yes. f(2) = 0, so x − 2 is a factor.
  check: 'Synthetic division with 2 on the row 1, −7, 10 gives the bottom row 1, −5, 0. The remainder is 0 and the quotient is x − 5. Multiply back: (x − 2)(x − 5) = x² − 5x − 2x + 10 = x² − 7x + 10.'
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/rung-1-test-a-factor-by-plugging-in
  asks: Decide whether a given linear expression is a factor.
  plan: Find the divisor’s zero and evaluate the polynomial there.
- title: 'Rung 2: a factor that fails the test'
  q: Is x + 2 a factor of f(x) = x³ + 3x² − 7?
  steps:
  - do: Say what the question asks. x + 2 is x − (−2), so the question is whether the input −2 gives the output 0.
    because: The theorem is written for x − c. Subtracting a negative is adding, so x + 2 hides c = −2.
  - do: 'Substitute −2: f(−2) = (−2)³ + 3(−2)² − 7 = −8 + 12 − 7 = −3.'
    because: (−2)³ = −8, since three negatives multiplied stay negative, and (−2)² = 4, so 3(−2)² = 12.
  - do: Conclude that x + 2 is not a factor. The remainder is −3.
    because: The output is not 0. By the Remainder Theorem, −3 is what is left over after dividing by x + 2.
  a: No. f(−2) = −3, which is not 0, so x + 2 is not a factor.
  check: Use synthetic division with −2. The x term is missing, so the top row is 1, 3, 0, −7. The bottom row comes out 1, 1, −2, −3. The last number is −3, the same as f(−2).
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/rung-2-a-factor-that-fails-the-test
  asks: Decide whether a given linear expression is a factor.
  plan: Find the divisor’s zero and evaluate the polynomial there.
- title: 'Rung 3: factor a cubic from a negative zero'
  q: The number −3 is a zero of f(x) = x³ − 3x² − 10x + 24. Factor f(x) completely.
  steps:
  - do: Say what the question asks. You are told that f(−3) = 0. Write f(x) as a product of the simplest factors.
    because: A known zero hands you one factor for free. The work is to find what that factor multiplies.
  - do: 'Turn the zero into a factor: c = −3 gives x − (−3) = x + 3.'
    because: The factor is x − c, and subtracting −3 is the same as adding 3.
  - do: 'Run synthetic division with −3 on the row 1, −3, −10, 24. Bring down 1. −3 × 1 = −3 and −3 + (−3) = −6. −3 × (−6) = 18 and −10 + 18 = 8. −3 × 8 = −24 and 24 + (−24) = 0. Bottom row: 1, −6, 8, 0.'
    because: The last number is 0, which confirms that −3 is a zero. The other three numbers are the quotient.
  - do: 'Read the quotient: x² − 6x + 8. So f(x) = (x + 3)(x² − 6x + 8).'
    because: A cubic divided by a degree 1 factor leaves a quadratic.
  - do: Factor x² − 6x + 8. The numbers −2 and −4 multiply to 8 and add to −6, so it is (x − 2)(x − 4).
    because: (−2)(−4) = 8 and −2 + (−4) = −6.
  - do: Write f(x) = (x + 3)(x − 2)(x − 4).
    because: Every piece is now a degree 1 factor, so nothing can be split further.
  a: f(x) = (x + 3)(x − 2)(x − 4)
  check: 'At x = 1 the original gives 1 − 3 − 10 + 24 = 12. The factored form gives (1 + 3)(1 − 2)(1 − 4) = (4)(−1)(−3) = 12. They match. The new zeros also work in the original: f(2) = 8 − 12 − 20 + 24 = 0 and f(4) = 64 − 48 − 40 + 24 = 0.'
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/rung-3-factor-a-cubic-from-a-negative-zero
  asks: Factor the polynomial completely from a known zero.
  plan: Divide out the known zero, factor the quotient, and check with a test value.
- title: 'Rung 4: a missing power needs a 0 placeholder'
  q: The number 4 is a zero of f(x) = x³ − 21x + 20. Factor f(x) completely.
  steps:
  - do: Say what the question asks. You are told that f(4) = 0. Write f(x) as a product of the simplest factors.
    because: The zero 4 gives the factor x − 4 by the Factor Theorem. Division finds the rest.
  - do: 'Write the top row with a 0 for the missing x² term: 1, 0, −21, 20.'
    because: Synthetic division keeps one column for each power. Skipping the x² column would push every later number into the wrong power.
  - do: 'Divide with 4. Bring down 1. 4 × 1 = 4 and 0 + 4 = 4. 4 × 4 = 16 and −21 + 16 = −5. 4 × (−5) = −20 and 20 + (−20) = 0. Bottom row: 1, 4, −5, 0.'
    because: The last number is 0, which confirms that 4 is a zero.
  - do: 'Read the quotient: x² + 4x − 5. So f(x) = (x − 4)(x² + 4x − 5).'
    because: The numbers 1, 4, −5 stand for x², x and the constant, one degree below the cubic.
  - do: Factor x² + 4x − 5. The numbers 5 and −1 multiply to −5 and add to 4, so it is (x + 5)(x − 1).
    because: "5 × (−1) = −5 and 5 + (−1) = 4."
  a: f(x) = (x − 4)(x + 5)(x − 1)
  check: At x = 2 the original gives 8 − 42 + 20 = −14. The factored form gives (2 − 4)(2 + 5)(2 − 1) = (−2)(7)(1) = −14. They match. Also f(1) = 1 − 21 + 20 = 0, as the factor x − 1 promises.
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/rung-4-a-missing-power-needs-a-0-placeholder
  asks: Factor the polynomial completely from a known zero.
  plan: Divide out the known zero, factor the quotient, and check with a test value.
- title: 'Rung 5: two known zeros, divide twice'
  q: The numbers 2 and −1 are zeros of f(x) = x^{4} + 4x³ − x² − 16x − 12. Factor f(x) completely.
  steps:
  - do: 'Say what the question asks. Two zeros are given, so two factors are known: x − 2 and x + 1. Find what is left after both are divided out.'
    because: Each zero gives one factor by the Factor Theorem. Dividing them out one at a time shrinks the polynomial from degree 4 to degree 2.
  - do: 'Divide by x − 2. Run synthetic division with 2 on the row 1, 4, −1, −16, −12. Bring down 1. 2 × 1 = 2 and 4 + 2 = 6. 2 × 6 = 12 and −1 + 12 = 11. 2 × 11 = 22 and −16 + 22 = 6. 2 × 6 = 12 and −12 + 12 = 0. Bottom row: 1, 6, 11, 6, 0.'
    because: The remainder 0 confirms the zero 2. The quotient is x³ + 6x² + 11x + 6, so f(x) = (x − 2)(x³ + 6x² + 11x + 6).
  - do: 'Divide the quotient, not the original, by x + 1. Run synthetic division with −1 on the row 1, 6, 11, 6. Bring down 1. −1 × 1 = −1 and 6 + (−1) = 5. −1 × 5 = −5 and 11 + (−5) = 6. −1 × 6 = −6 and 6 + (−6) = 0. Bottom row: 1, 5, 6, 0.'
    because: At x = −1 the factor x − 2 equals −3, which is not 0, so the zero −1 must come from the cubic quotient. Working on the quotient keeps the factor x − 2 that was already found.
  - do: 'Read the new quotient: x² + 5x + 6. So f(x) = (x − 2)(x + 1)(x² + 5x + 6).'
    because: Two divisions took out two degree 1 factors, leaving a quadratic.
  - do: Factor x² + 5x + 6. The numbers 2 and 3 multiply to 6 and add to 5, so it is (x + 2)(x + 3).
    because: "2 × 3 = 6 and 2 + 3 = 5."
  a: f(x) = (x − 2)(x + 1)(x + 2)(x + 3)
  check: At x = 1 the original gives 1 + 4 − 1 − 16 − 12 = −24. The factored form gives (1 − 2)(1 + 1)(1 + 2)(1 + 3) = (−1)(2)(3)(4) = −24. At x = 0 the original gives −12 and the factored form gives (−2)(1)(2)(3) = −12. Both match.
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/rung-5-two-known-zeros-divide-twice
  asks: Factor the polynomial completely from two known zeros.
  plan: Divide out one known zero, then the other from the quotient, factor what is left, and check with a test value.
- title: 'Rung 6: a fraction zero and a leading coefficient of 2'
  q: The number [[1|2]] is a zero of f(x) = 2x³ − x² + 8x − 4. Factor f(x) as far as real numbers allow.
  steps:
  - do: Say what the question asks. You are told that f([[1|2]]) = 0. Write f(x) as a product, and keep splitting until every piece is linear or a quadratic with no real zero.
    because: The Factor Theorem works for any number c, including a fraction. The zero [[1|2]] gives the factor x − [[1|2]].
  - do: 'Run synthetic division with [[1|2]] on the row 2, −1, 8, −4. Bring down 2. [[1|2]] × 2 = 1 and −1 + 1 = 0. [[1|2]] × 0 = 0 and 8 + 0 = 8. [[1|2]] × 8 = 4 and −4 + 4 = 0. Bottom row: 2, 0, 8, 0.'
    because: Multiplying by [[1|2]] means taking half. The last number is 0, which confirms that [[1|2]] is a zero.
  - do: 'Read the quotient: 2x² + 0x + 8, which is 2x² + 8. So f(x) = (x − [[1|2]])(2x² + 8).'
    because: The numbers 2, 0, 8 stand for x², x and the constant. The 0 means there is no x term.
  - do: Pull the common 2 out of the quotient and give it to the first factor. 2x² + 8 = 2(x² + 4), and 2·(x − [[1|2]]) = 2x − 1. So f(x) = (2x − 1)(x² + 4).
    because: 'Numbers being multiplied can be regrouped in any order. Moving the 2 clears the fraction: 2 × x = 2x and 2 × [[1|2]] = 1.'
  - do: Stop at x² + 4.
    because: x² is never negative, so x² + 4 is always 4 or more and is never 0. With no real zero, the Factor Theorem says it has no factor x − c for any real number c.
  a: f(x) = (2x − 1)(x² + 4)
  check: 'At x = 1 the original gives 2 − 1 + 8 − 4 = 5. The factored form gives (2 − 1)(1 + 4) = 5. At x = 0 the original gives −4 and the factored form gives (−1)(4) = −4. Both match. Multiplying back also returns the original: (2x − 1)(x² + 4) = 2x³ + 8x − x² − 4.'
  visual:
    kind: squares
    params: {}
    caption: x² never drops below 0, so x² + 4 never drops below 4 and has no real zero.
  id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/rung-6-a-fraction-zero-and-a-leading-coefficient-of-2
  asks: Factor as far as real numbers allow, from a known zero.
  plan: Divide out the known zero, factor the quotient, and check with a test value.
- id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/given-factor-irrational-zeros
  title: 'Practice: a fractional zero and two irrational zeros'
  q: Given that 4x − 5 is a factor of f(x) = 4x³ − 5x² − 44x + 55, find all real zeros. Give exact values.
  steps:
  - do: 'Solve 4x − 5 = 0: x = [[5|4]].'
    because: A factor contributes the input that makes it zero. Divide by the coefficient of x after moving the constant.
  - do: Use c = [[5|4]] in synthetic division on 4, −5, −44, 55. Bring down 4. Then −5 + 4([[5|4]]) = −5 + 5 = 0. Then −44 + 0([[5|4]]) = −44. Then 55 + (−44)([[5|4]]) = 55 − 55 = 0. The bottom row is 4, 0, −44, 0.
    because: The table divides by x − c. Each entry is the coefficient above it plus c times the entry to its left. The row gives quotient 4x² − 44 and remainder 0.
  - do: f(x) = (x − [[5|4]])(4x² − 44) = (4x − 5)(x² − 11).
    because: The quotient 4x² − 44 equals 4(x² − 11). Moving that 4 into x − [[5|4]] gives back the given factor 4x − 5.
  - do: x² − 11 = 0 gives x = ±√{11}.
    because: Set the other factor equal to 0 to find the remaining real zeros. A positive square has two opposite square roots.
  - do: The real zeros are [[5|4]], √{11} and −√{11}.
    because: All three are real numbers, so all three are listed. Keep the square roots exact.
  a: |-
    x = [[5|4]]
    x = √{11}
    x = −√{11}
  check: Multiply (4x − 5)(x² − 11) to recover 4x³ − 5x² − 44x + 55. Substitution into each factor gives 0 at its stated real zeros.
  hints:
  - Set the given factor equal to 0 before choosing the number for synthetic division.
  asks: Find all real zeros from a given linear factor.
  plan: Find the given factor’s zero, divide it out, and solve the quotient over the reals.
- id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/ladder/given-factor-real-only
  title: 'Practice: report only the real zeros'
  q: Given that 5x + 2 is a factor of f(x) = 5x³ + 2x² + 30x + 12, find all real zeros. Give exact values.
  steps:
  - do: 'Solve 5x + 2 = 0: x = −[[2|5]].'
    because: A factor contributes the input that makes it zero. Divide by the coefficient of x after moving the constant.
  - do: Use c = −[[2|5]] in synthetic division on 5, 2, 30, 12. Bring down 5. Then 2 + 5(−[[2|5]]) = 2 − 2 = 0. Then 30 + 0(−[[2|5]]) = 30. Then 12 + 30(−[[2|5]]) = 12 − 12 = 0. The bottom row is 5, 0, 30, 0.
    because: The table divides by x − c. Each entry is the coefficient above it plus c times the entry to its left. The row gives quotient 5x² + 30 and remainder 0.
  - do: f(x) = (x + [[2|5]])(5x² + 30) = (5x + 2)(x² + 6).
    because: The quotient 5x² + 30 equals 5(x² + 6). Moving that 5 into x + [[2|5]] gives back the given factor 5x + 2.
  - do: x² + 6 = 0 means x² = −6. No real number works.
    because: Set the other factor equal to 0. A real number squared is never negative, so this factor adds no real zero.
  - do: The only real zero is −[[2|5]].
    because: The question asks for real zeros. The other two zeros, i√{6} and −i√{6}, are nonreal and are left out.
  a: x = −[[2|5]]
  check: Multiply (5x + 2)(x² + 6) to recover 5x³ + 2x² + 30x + 12. At x = −[[2|5]] the factor 5x + 2 is 0. The factor x² + 6 is at least 6 for every real x.
  hints:
  - Set the given factor equal to 0 before choosing the number for synthetic division.
  asks: Find all real zeros from a given linear factor.
  plan: Find the given factor’s zero, divide it out, and solve the quotient over the reals.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/flash/what-does-the-factor-theorem-say
  q: What does the Factor Theorem say about x − c and f(c)?
  a: 'x − c is a factor of f(x) exactly when f(c) = 0. It is like packing muffins into boxes: nothing left over means the box size is a factor.'
- id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/flash/which-zero-goes-with-the-factor
  q: Which zero goes with the factor x + 4, and how do you check the sign?
  a: 'The zero is −4, because x + 4 is x − (−4). Check: put the zero into the factor. −4 + 4 = 0, so it works.'
- id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/flash/you-put-c-into-f-x-and
  q: You put c into f(x) and get a number that is not 0. What does that tell you?
  a: x − c is not a factor of f(x). The number you got is the remainder, the leftover from dividing f(x) by x − c.
- id: college-algebra/zeros-of-polynomial-functions/the-factor-theorem/flash/synthetic-division-with-c-ends-in
  q: Synthetic division with c ends in 0. What do the other numbers in the bottom row give you?
  a: They are the coefficients of the quotient q(x), which is one degree lower than f(x). Then f(x) = (x − c)·q(x).
```

## What to keep

- Test tasks: turn a given linear factor into all real zeros, including fractional and irrational zeros. State when the other zeros are nonreal.
