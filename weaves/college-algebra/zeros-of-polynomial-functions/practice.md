---
id: d8b5ce54-193a-558e-8674-0506600ecb9f
slug: practice
title: 'Zeros of polynomial functions: practice'
version: "1.0.0"
contentType: exercise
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
---

# Zeros of polynomial functions: practice

## Worked examples

```quarry-examples
- title: Find a missing coefficient, then factor completely
  q: The polynomial f(x) = x³ + kx² − 4x + 8 has x − 2 as a factor. Find k, then find every zero of f with its multiplicity.
  steps:
  - do: 'Say what the question asks: x − 2 divides f(x) with nothing left over. Find the number k that makes that true, then find every input that makes f(x) equal 0.'
    because: 'Restating the question in plain words shows there are two jobs: first k, then the zeros.'
  - do: 'Turn the factor into a fact about a value: since x − 2 is a factor, f(2) = 0.'
    because: The Factor Theorem says x − c is a factor exactly when f(c) = 0. Here c = 2.
  - do: 'Plug 2 into f: f(2) = 2³ + k × 2² − 4 × 2 + 8 = 8 + 4k − 8 + 8 = 4k + 8.'
    because: Evaluating at 2 leaves an expression with only k in it.
  - do: 'Set 4k + 8 = 0 and solve: 4k = −8, so k = −2.'
    because: This finds the one value of k that makes f(2) equal 0. Subtract 8 from both sides, then divide both sides by 4.
  - do: 'Write the polynomial with k filled in: f(x) = x³ − 2x² − 4x + 8.'
    because: Every later step needs actual numbers for the coefficients.
  - do: 'Divide by x − 2 with synthetic division, c = 2. Top row: 1, −2, −4, 8. Bottom row: 1, 0, −4, 0.'
    because: Bring down 1. Then 1 × 2 = 2 and −2 + 2 = 0. Then 0 × 2 = 0 and −4 + 0 = −4. Then −4 × 2 = −8 and 8 + (−8) = 0. The remainder 0 confirms that x − 2 is a factor.
  - do: 'Read the quotient: x² + 0x − 4, which is x² − 4. So f(x) = (x − 2)(x² − 4).'
    because: The bottom row without its last number holds the quotient's coefficients, starting one power lower.
  - do: 'Solve x² − 4 = 0: x² = 4, so x = 2 or x = −2. That means x² − 4 = (x − 2)(x + 2).'
    because: This finds the inputs that make the leftover quadratic equal 0. Both 2 and −2 square to 4, and each zero gives a factor by the Factor Theorem.
  - do: 'Collect the factors: f(x) = (x − 2)(x − 2)(x + 2) = (x − 2)²(x + 2).'
    because: The factor x − 2 shows up twice, once from the division and once from the quadratic. A zero whose factor appears twice has multiplicity 2.
  a: |-
    k = −2
    f(x) = (x − 2)²(x + 2)
    Zeros: x = 2 with multiplicity 2, and x = −2 with multiplicity 1
  check: 'Count: the degree is 3, and the zeros 2, 2, −2 make three, as the Fundamental Theorem of Algebra requires. Plug in the other zero: f(−2) = (−2)³ − 2(−2)² − 4(−2) + 8 = −8 − 8 + 8 + 8 = 0.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = x³ − 2x² − 4x + 8, c = 2
      - 'Top row: 1, −2, −4, 8'
      - 'Middle row: 2, 0, −8'
      - 'Bottom row: 1, 0, −4, 0'
      - 'Quotient: x² − 4, remainder 0'
    caption: 'Notice the 0 at the end of the bottom row: it is the remainder, and it confirms that x − 2 is a factor.'
  id: college-algebra/zeros-of-polynomial-functions/example/find-a-missing-coefficient-then-factor-completely
- title: Every zero when the leading coefficient is not 1
  q: Find every zero of f(x) = 2x³ + x² − 13x + 6.
  steps:
  - do: 'Say what the question asks: find every x that makes f(x) equal 0. The degree is 3, so expect three zeros counted with multiplicity.'
    because: The Fundamental Theorem of Algebra tells you how many zeros to look for, so you know when to stop.
  - do: 'List the factors of the constant term 6: p is ±1, ±2, ±3, ±6. List the factors of the leading coefficient 2: q is ±1, ±2.'
    because: The Rational Zero Theorem builds every candidate from these two lists.
  - do: 'Write every fraction [[p|q]]: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]].'
    because: Dividing by 1 gives ±1, ±2, ±3, ±6. Dividing by 2 gives ±[[1|2]], ±1, ±[[3|2]], ±3, and the repeats are written once.
  - do: 'Get a forecast. The signs of f(x) are +, +, −, +, with two changes: 2 or 0 positive real zeros. f(−x) = −2x³ + x² + 13x + 6 has signs −, +, +, +, with one change: exactly 1 negative real zero.'
    because: Descartes' Rule of Signs says the count of sign changes is the number of zeros of that kind, or less by an even number. In f(−x) only the odd powers change sign.
  - do: 'Test the candidate 1 with synthetic division. Top row: 2, 1, −13, 6. Bottom row: 2, 3, −10, −4.'
    because: Bring down 2. Then 2 × 1 = 2 and 1 + 2 = 3. Then 3 × 1 = 3 and −13 + 3 = −10. Then −10 × 1 = −10 and 6 + (−10) = −4. By the Remainder Theorem f(1) = −4, which is not 0, so 1 is not a zero.
  - do: 'Test the candidate 2. Top row: 2, 1, −13, 6. Bottom row: 2, 5, −3, 0.'
    because: Bring down 2. Then 2 × 2 = 4 and 1 + 4 = 5. Then 5 × 2 = 10 and −13 + 10 = −3. Then −3 × 2 = −6 and 6 + (−6) = 0. The remainder is 0, so 2 is a zero and x − 2 is a factor.
  - do: 'Read the quotient: f(x) = (x − 2)(2x² + 5x − 3).'
    because: The bottom row 2, 5, −3 holds the quotient's coefficients, one power lower than f.
  - do: 'Solve 2x² + 5x − 3 = 0 with the quadratic formula: a = 2, b = 5, c = −3. The discriminant is 5² − 4 × 2 × (−3) = 25 + 24 = 49, and √{49} = 7. So x = [[−5 ± 7|4]].'
    because: This finds the inputs that make the leftover quadratic equal 0. Those are the remaining zeros of f.
  - do: 'Split the ±: x = [[−5 + 7|4]] = [[2|4]] = [[1|2]], and x = [[−5 − 7|4]] = [[−12|4]] = −3.'
    because: The plus sign gives one zero and the minus sign gives the other.
  a: |-
    x = −3
    x = [[1|2]]
    x = 2
  check: 'Plug each one in. f(−3) = 2(−27) + 9 + 39 + 6 = −54 + 54 = 0. f([[1|2]]) = [[1|4]] + [[1|4]] − [[13|2]] + 6 = [[1|2]] − [[13|2]] + 6 = −6 + 6 = 0. f(2) = 16 + 4 − 26 + 6 = 0. The count also matches the forecast: two positive zeros and one negative zero.'
  visual:
    kind: note
    params:
      lines:
      - 'Candidates: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]]'
      - 'Test 1 on 2, 1, −13, 6: bottom row 2, 3, −10, −4'
      - 'Remainder −4: 1 is not a zero'
      - 'Test 2 on 2, 1, −13, 6: bottom row 2, 5, −3, 0'
      - 'Remainder 0: 2 is a zero'
      - 'Left over: 2x² + 5x − 3'
    caption: 'Notice that the last number of each bottom row decides the test: −4 rejects the candidate 1, and 0 accepts the candidate 2.'
  id: college-algebra/zeros-of-polynomial-functions/example/every-zero-when-the-leading-coefficient-is-not-1
- title: One real zero and a complex conjugate pair
  q: Find every zero of f(x) = x³ − x² − 4x − 6, and write f(x) as a product of linear factors.
  steps:
  - do: 'Say what the question asks: find every x that makes f(x) equal 0, then write f(x) as a product of factors of the form (x − c). The degree is 3, so expect three zeros.'
    because: The Fundamental Theorem of Algebra gives the count, and the Linear Factorization Theorem says the factored form exists.
  - do: 'List the candidates. Factors of the constant −6: ±1, ±2, ±3, ±6. Factors of the leading coefficient 1: ±1. Candidates: ±1, ±2, ±3, ±6.'
    because: 'The Rational Zero Theorem: a factor of the constant term over a factor of the leading coefficient. Dividing by 1 changes nothing.'
  - do: 'Get a forecast. The signs of f(x) are +, −, −, −, with one change: exactly 1 positive real zero. f(−x) = −x³ − x² + 4x − 6 has signs −, −, +, −, with two changes: 2 or 0 negative real zeros.'
    because: Descartes' Rule of Signs. A positive zero is guaranteed, so the positive candidates are the place to start.
  - do: 'Test 1 and 2 by plugging in: f(1) = 1 − 1 − 4 − 6 = −10 and f(2) = 8 − 4 − 8 − 6 = −10.'
    because: Neither value is 0, so neither candidate is a zero.
  - do: 'Test 3 with synthetic division. Top row: 1, −1, −4, −6. Bottom row: 1, 2, 2, 0.'
    because: Bring down 1. Then 1 × 3 = 3 and −1 + 3 = 2. Then 2 × 3 = 6 and −4 + 6 = 2. Then 2 × 3 = 6 and −6 + 6 = 0. The remainder is 0, so 3 is a zero. Division also hands you the quotient, which plugging in does not.
  - do: 'Read the quotient: f(x) = (x − 3)(x² + 2x + 2).'
    because: The bottom row 1, 2, 2 holds the quotient's coefficients, one power lower than f.
  - do: 'Solve x² + 2x + 2 = 0 with the quadratic formula: a = 1, b = 2, c = 2. The discriminant is 2² − 4 × 1 × 2 = 4 − 8 = −4, and √{−4} = 2i. So x = [[−2 ± 2i|2]] = −1 ± i.'
    because: This finds the two inputs that make the leftover quadratic equal 0. The discriminant is negative, so they are nonreal, and they differ only in the sign of the i part.
  - do: 'Write one factor for each zero: f(x) = (x − 3)(x − (−1 + i))(x − (−1 − i)) = (x − 3)(x + 1 − i)(x + 1 + i).'
    because: By the Factor Theorem each zero c gives the factor x − c. Subtracting −1 + i means adding 1 and subtracting i.
  a: |-
    Zeros: x = 3, x = −1 + i, x = −1 − i
    f(x) = (x − 3)(x + 1 − i)(x + 1 + i)
  check: 'Multiply the last two factors: (x + 1 − i)(x + 1 + i) = (x + 1)² − i² = x² + 2x + 1 + 1 = x² + 2x + 2. Then (x − 3)(x² + 2x + 2) = x³ + 2x² + 2x − 3x² − 6x − 6 = x³ − x² − 4x − 6, the original. The count is right too: degree 3, three zeros, the two nonreal zeros form a complex conjugate pair, and the forecast of 2 or 0 negative real zeros came out as 0.'
  id: college-algebra/zeros-of-polynomial-functions/example/one-real-zero-and-a-complex-conjugate-pair
- title: A degree 4 polynomial with zeros that are not on the candidate list
  q: Find every zero of f(x) = x^{4} − x³ − 7x² + 5x + 10.
  steps:
  - do: 'Say what the question asks: find every x that makes f(x) equal 0. The degree is 4, so expect four zeros counted with multiplicity.'
    because: The Fundamental Theorem of Algebra sets the target count.
  - do: 'List the candidates. Factors of the constant 10: ±1, ±2, ±5, ±10. Factors of the leading coefficient 1: ±1. Candidates: ±1, ±2, ±5, ±10.'
    because: 'The Rational Zero Theorem: a factor of the constant term over a factor of the leading coefficient.'
  - do: 'Test 1 by plugging in: f(1) = 1 − 1 − 7 + 5 + 10 = 8.'
    because: The value is not 0, so 1 is not a zero.
  - do: 'Test −1 with synthetic division. Top row: 1, −1, −7, 5, 10. Bottom row: 1, −2, −5, 10, 0.'
    because: Bring down 1. Then 1 × (−1) = −1 and −1 + (−1) = −2. Then −2 × (−1) = 2 and −7 + 2 = −5. Then −5 × (−1) = 5 and 5 + 5 = 10. Then 10 × (−1) = −10 and 10 + (−10) = 0. The remainder is 0, so −1 is a zero and x + 1 is a factor.
  - do: 'Read the quotient: f(x) = (x + 1)(x³ − 2x² − 5x + 10). From here on, test candidates on the quotient x³ − 2x² − 5x + 10.'
    because: Every remaining zero of f is a zero of the quotient, and the quotient is smaller, so each test is shorter.
  - do: 'Test 2 on the quotient. Top row: 1, −2, −5, 10. Bottom row: 1, 0, −5, 0.'
    because: Bring down 1. Then 1 × 2 = 2 and −2 + 2 = 0. Then 0 × 2 = 0 and −5 + 0 = −5. Then −5 × 2 = −10 and 10 + (−10) = 0. The remainder is 0, so 2 is a zero and x − 2 is a factor.
  - do: 'Read the new quotient: x² + 0x − 5 = x² − 5. So f(x) = (x + 1)(x − 2)(x² − 5).'
    because: The bottom row 1, 0, −5 holds the coefficients, and the 0 means there is no x term.
  - do: 'Solve x² − 5 = 0: x² = 5, so x = √{5} or x = −√{5}.'
    because: This finds the inputs that make the leftover quadratic equal 0. Two numbers square to 5, one positive and one negative. They are not fractions, which is why no candidate on the list could have found them.
  a: |-
    x = −1
    x = 2
    x = √{5}
    x = −√{5}
  check: 'Multiply back: (x + 1)(x − 2) = x² − x − 2, and (x² − x − 2)(x² − 5) = x^{4} − x³ − 2x² − 5x² + 5x + 10 = x^{4} − x³ − 7x² + 5x + 10, the original. Descartes'' Rule of Signs agrees: f(x) has signs +, −, −, +, + with two changes, and there are two positive zeros, 2 and √{5}. f(−x) = x^{4} + x³ − 7x² − 5x + 10 has signs +, +, −, −, + with two changes, and there are two negative zeros, −1 and −√{5}.'
  visual:
    kind: note
    params:
      lines:
      - Test −1 on 1, −1, −7, 5, 10
      - 'Bottom row: 1, −2, −5, 10, 0'
      - Test 2 on 1, −2, −5, 10
      - 'Bottom row: 1, 0, −5, 0'
      - 'Left over: x² − 5, so x = ±√{5}'
    caption: Notice that the second test runs on the bottom row of the first, so the polynomial shrinks by one power with each zero found.
  id: college-algebra/zeros-of-polynomial-functions/example/a-degree-4-polynomial-with-zeros-that-are-not-on-the-candidate-list
- title: Build a cubic from a real zero, a complex zero and one point
  q: Find the polynomial f of degree 3 with real coefficients that has the zeros −1 and 3 − i and satisfies f(2) = −12. Give it in standard form.
  steps:
  - do: 'Say what the question asks: write the formula of a polynomial whose outputs are 0 at −1 and at 3 − i, and whose output at the input 2 is −12. Degree 3 means it needs three zeros, and only two are given.'
    because: Counting the zeros against the degree shows that one zero is missing.
  - do: 'Name the third zero: 3 + i.'
    because: The coefficients are real, so the nonreal zero 3 − i must come with its partner. Together they form a complex conjugate pair.
  - do: 'Write the factored form with an unknown leading coefficient a: f(x) = a(x + 1)(x − (3 − i))(x − (3 + i)).'
    because: By the Linear Factorization Theorem each zero c gives a factor x − c, and x − (−1) = x + 1. The zeros alone do not fix a, so it stays a letter for now.
  - do: 'Multiply the two conjugate factors: (x − 3 + i)(x − 3 − i) = (x − 3)² − i² = x² − 6x + 9 + 1 = x² − 6x + 10.'
    because: This is the pattern (A + B)(A − B) = A² − B² with A = x − 3 and B = i. Since i² = −1, subtracting i² adds 1, and every i disappears.
  - do: 'Rewrite: f(x) = a(x + 1)(x² − 6x + 10).'
    because: The polynomial now shows only real numbers, as the question requires.
  - do: 'Plug in the point: f(2) = a(2 + 1)(2² − 6 × 2 + 10) = a × 3 × 2 = 6a.'
    because: The input is 2. The second bracket is 4 − 12 + 10 = 2.
  - do: 'Set 6a = −12 and solve: a = −2.'
    because: This finds the one leading coefficient that makes the output at 2 equal −12. Divide both sides by 6.
  - do: 'Expand: (x + 1)(x² − 6x + 10) = x³ − 6x² + 10x + x² − 6x + 10 = x³ − 5x² + 4x + 10. Multiply by −2: f(x) = −2x³ + 10x² − 8x − 20.'
    because: Standard form lists the powers from highest to lowest. Multiplying by −2 changes every sign and doubles every coefficient.
  a: f(x) = −2(x + 1)(x² − 6x + 10) = −2x³ + 10x² − 8x − 20
  check: f(2) = −2(8) + 10(4) − 8(2) − 20 = −16 + 40 − 16 − 20 = −12, as required. f(−1) = 2 + 10 + 8 − 20 = 0, so −1 is a zero. The quadratic formula on x² − 6x + 10 gives x = [[6 ± √{36 − 40}|2]] = [[6 ± 2i|2]] = 3 ± i, the conjugate pair.
  id: college-algebra/zeros-of-polynomial-functions/example/build-a-cubic-from-a-real-zero-a-complex-zero-and-one-point
```

## Traps

```quarry-traps
- Wrong sign on c. Dividing by x + 2 uses c = −2, not 2, because the table needs the number that makes the divisor zero. In the same way, a zero at −3 gives the factor x + 3.
- Skipping a missing power. x³ − 7x + 5 has no x² term, so its row is 1, 0, −7, 5. Leave out the 0 and every later number lands in the wrong column.
- Reading the remainder as part of the quotient. The last number in the bottom row is the remainder. The quotient uses the numbers before it and starts one power lower than the original.
- Turning the Rational Zero Theorem upside down. The candidates are factors of the constant term over factors of the leading coefficient, with both signs. For 2x³ + x² − 13x + 6, [[3|2]] is a candidate and [[2|3]] is not.
- Treating the candidate list as the answer. The list only says where a rational zero could be. Each candidate must be tested, and irrational zeros such as √{5} and complex zeros such as −1 + i never appear on it.
- 'Stopping one zero short. A polynomial of degree n has n zeros counted with multiplicity. If you have fewer, keep going: test the same zero again on the quotient, or solve the leftover quadratic with the quadratic formula.'
- 'Leaving out the conjugate partner or the leading coefficient when building a polynomial. With real coefficients, the zero 3 − i forces 3 + i as well. The zeros alone do not fix the polynomial: write a in front and use the given point to find it.'
- Misusing Descartes' Rule of Signs. The count of sign changes is a maximum, and the true number can be lower by 2, 4, and so on. When writing f(−x), only the odd powers change sign.
```

## Quick checks

```quarry-quick
- q: What is the remainder when f(x) = x³ − 2x + 5 is divided by x − 2?
  a: "9. By the Remainder Theorem the remainder is f(2) = 8 − 4 + 5 = 9."
  id: college-algebra/zeros-of-polynomial-functions/quick/what-is-the-remainder-when-f-x
- q: Is x + 3 a factor of f(x) = x³ + x² − 4x + 6?
  a: Yes. x + 3 means c = −3, and f(−3) = −27 + 9 + 12 + 6 = 0, so the Factor Theorem says x + 3 is a factor.
  id: college-algebra/zeros-of-polynomial-functions/quick/is-x-3-a-factor
- q: List every possible rational zero of f(x) = 3x³ − 4x² + 2x − 5.
  a: ±1, ±5, ±[[1|3]], ±[[5|3]]. Factors of the constant 5 go on top, and factors of the leading coefficient 3 go on the bottom.
  id: college-algebra/zeros-of-polynomial-functions/quick/list-every-possible-rational-zero-of
- q: How many zeros does f(x) = 4x^{5} − x² + 7 have in the complex numbers, counted with multiplicity?
  a: "5. The Fundamental Theorem of Algebra gives a polynomial of degree n exactly n zeros, and the degree here is 5."
  id: college-algebra/zeros-of-polynomial-functions/quick/how-many-zeros-does-f-x
- q: A polynomial with real coefficients has the zero 4 − 7i. Name another zero it must have.
  a: "4 + 7i. Nonreal zeros of a polynomial with real coefficients come as a complex conjugate pair."
  id: college-algebra/zeros-of-polynomial-functions/quick/a-polynomial-with-real-coefficients-has
- q: How many positive real zeros can f(x) = x³ + 3x² − x − 3 have?
  a: Exactly 1. The signs are +, +, −, −, with one change, and by Descartes' Rule of Signs the count 1 cannot drop by 2 without going below zero.
  id: college-algebra/zeros-of-polynomial-functions/quick/how-many-positive-real-zeros-can
- q: Write the polynomial of degree 2 with leading coefficient 1 whose zeros are 3 and −5, in standard form.
  a: x² + 2x − 15. The factors are (x − 3) and (x + 5), and (x − 3)(x + 5) = x² + 5x − 3x − 15.
  id: college-algebra/zeros-of-polynomial-functions/quick/write-the-polynomial-with-leading-coefficient
- q: You divide a cubic by x − 2 and the bottom row of the synthetic division reads 1, −3, −10, 0. What are the other two zeros?
  a: "5 and −2. The quotient is x² − 3x − 10, and the quadratic formula gives x = [[3 ± √{49}|2]] = [[3 ± 7|2]]."
  id: college-algebra/zeros-of-polynomial-functions/quick/you-divide-a-cubic-by-x
```
