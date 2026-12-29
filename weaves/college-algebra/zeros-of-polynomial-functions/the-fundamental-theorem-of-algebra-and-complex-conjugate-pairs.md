---
id: "794207ee-344b-5dfb-b918-774707de7110"
slug: the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs
title: The Fundamental Theorem of Algebra and complex conjugate pairs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs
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
    claim: The Fundamental Theorem of Algebra, the Linear Factorization Theorem and the Complex Conjugate Theorem.
---

# The Fundamental Theorem of Algebra and complex conjugate pairs

## In plain words

**The big picture:** Use the degree to count all zeros, including repeats. With real coefficients, each nonreal zero has a partner with the opposite imaginary sign. This completes the search from the previous lesson and prepares you to build a polynomial from its zeros.

The degree counts seats for zeros. Real zeros appear on the graph at the x-axis. Nonreal zeros use i, where i² = −1. A repeated zero fills several seats. For real coefficients, nonreal zeros come in conjugate pairs: the real part stays the same and the imaginary sign reverses.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  b: 1
  h: 2
  k: 1
  xr:
  - -1
  - 5
  yr:
  - -2
  - 10
  marks:
  - vertex
caption: y = x² − 4x + 5, which is (x − 2)² + 1, never reaches the x-axis, yet this degree 2 polynomial still has 2 zeros, the complex conjugate pair 2 + i and 2 − i that a graph cannot show.
```

![The graph of y = (x − 2)² + 1 for x from −1 to 5, with the vertex marked.](./assets/diagrams/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs-picture-1.svg)

## Why it works

Every nonconstant polynomial has a complex zero; its proof needs more advanced mathematics. Dividing out a zero lowers the degree by one. Repeating gives n linear factors for degree n. With real coefficients, conjugating every calculation leaves the coefficients unchanged, so the conjugate of a zero also gives zero.

## The rule

**Fundamental Theorem of Algebra:** every polynomial of degree n ≥ 1 has at least one zero among the complex numbers, so it has exactly n zeros counted with multiplicity; written as a product, f(x) = a_{n}(x − c_{1})(x − c_{2}) ··· (x − c_{n}), where a_{n} is the leading coefficient (the Linear Factorization Theorem). [src:openstax]
**Complex conjugate pairs:** if every coefficient of f is real and a + bi with b ≠ 0 is a zero, then its conjugate a − bi is also a zero. [src:openstax]

## How to do it

1. For f(x) = 2x³ − 3x² + 8x + 5 with given zero 1 + 2i, read degree 3. The Fundamental Theorem of Algebra gives 3 zeros counted with repeats, so it sets the target count.
2. All coefficients are real. Apply the complex conjugate pairs rule to add 1 − 2i. These two zeros leave one place; that zero must be real because a nonreal zero would need another partner.
3. Use the Rational Zero Theorem to list ±1, ±5, ±[[1|2]], ±[[5|2]]. The numerators divide 5 and the denominators divide 2. Test small candidates: f(1) = 12, f(−1) = −8, and f([[1|2]]) = [[17|2]]; none gives zero.
4. Test −[[1|2]] by synthetic division with 2, −3, 8, 5. Bring down 2, then multiply and add: −3 − 1 = −4, 8 + 2 = 10, and 5 − 5 = 0. The Remainder Theorem identifies the final 0 as f(−[[1|2]]). The other bottom entries give the quotient 2x² − 4x + 10, and the Factor Theorem gives f(x) = (x + [[1|2]])(2x² − 4x + 10).
5. Collect −[[1|2]], 1 + 2i and 1 − 2i. The Fundamental Theorem’s count is met and the nonreal pair is complete, so the search is finished.
6. Check the quotient with the quadratic formula: x = [[4 ± √{−64}|4]] = [[4 ± 8i|4]] = 1 ± 2i. Also substitute −[[1|2]] into f to get −[[1|4]] − [[3|4]] − 4 + 5 = 0. These checks recover the pair and verify the real zero.

## Table

```quarry-table
head:
- Degree n
- Zeros in all, counting repeats
- Real + nonreal, when the coefficients are real
rows:
- - "1"
  - "1"
  - "1 + 0"
- - "2"
  - "2"
  - "2 + 0 or 0 + 2"
- - "3"
  - "3"
  - "3 + 0 or 1 + 2"
- - "4"
  - "4"
  - "4 + 0, 2 + 2 or 0 + 4"
- - "5"
  - "5"
  - "5 + 0, 3 + 2 or 1 + 4"
```

## Worked example

```quarry-example
title: Every zero of a cubic, starting from one complex zero
q: The number 1 + 2i is a zero of f(x) = 2x³ − 3x² + 8x + 5. Find every zero of f.
steps:
- do: 'Say what the question asks: find every input x that makes the output f(x) equal 0. One of them, 1 + 2i, is handed to you.'
  because: A zero is an input whose output is 0, so the job is to name all of them, not only the given one.
- do: 'Read the degree: the biggest exponent on x is 3, so f has exactly 3 zeros, counting repeats.'
  because: 'The Fundamental Theorem of Algebra: a polynomial of degree n has exactly n zeros among the complex numbers.'
- do: Look at the coefficients 2, −3, 8 and 5. All are real, so the conjugate of 1 + 2i, which is 1 − 2i, is a zero too.
  because: Nonreal zeros of a polynomial with real coefficients come in complex conjugate pairs. The conjugate keeps the real part 1 and flips the sign of the i part.
- do: 'Count: 1 + 2i and 1 − 2i make 2 zeros, so 3 − 2 = 1 zero is missing, and it must be real.'
  because: If the missing zero were nonreal, its own partner would be a zero too, making 4 zeros, more than degree 3 allows.
- do: List the rational candidates. The factors of the constant term 5 are 1 and 5, and the factors of the leading coefficient 2 are 1 and 2, so the candidates are ±1, ±5, ±[[1|2]] and ±[[5|2]].
  because: 'The Rational Zero Theorem: any rational zero is ± a factor of the constant term over a factor of the leading coefficient.'
- do: 'Test the small ones first by plugging in: f(1) = 2 − 3 + 8 + 5 = 12, f(−1) = −2 − 3 − 8 + 5 = −8, and f([[1|2]]) = 2 · [[1|8]] − 3 · [[1|4]] + 8 · [[1|2]] + 5 = [[1|4]] − [[3|4]] + 4 + 5 = [[17|2]].'
  because: A zero must give the output 0, and 12, −8 and [[17|2]] are not 0. Small candidates keep the arithmetic small; any order would work.
- do: Test −[[1|2]] with synthetic division on the coefficients 2, −3, 8, 5. Bring down 2. Then 2 × (−[[1|2]]) = −1 and −3 + (−1) = −4. Then −4 × (−[[1|2]]) = 2 and 8 + 2 = 10. Then 10 × (−[[1|2]]) = −5 and 5 + (−5) = 0.
  because: The last number is the remainder, which is f(−[[1|2]]) by the Remainder Theorem. It is 0, so −[[1|2]] is a zero, and the other numbers 2, −4 and 10 give the quotient 2x² − 4x + 10.
- do: 'Plug −[[1|2]] back in to see it: f(−[[1|2]]) = 2 · (−[[1|8]]) − 3 · [[1|4]] + 8 · (−[[1|2]]) + 5 = −[[1|4]] − [[3|4]] − 4 + 5 = 0.'
  because: This confirms that the step found an input whose output is 0. Here (−[[1|2]])³ = −[[1|8]] and (−[[1|2]])² = [[1|4]].
- do: 'Collect the zeros: −[[1|2]], 1 + 2i and 1 − 2i. That makes 3, the degree, so the search is over.'
  because: The Fundamental Theorem of Algebra promised exactly 3, and the one nonreal pair is complete.
a: |-
  −[[1|2]]
  1 + 2i
  1 − 2i
check: 'Solve the leftover quadratic 2x² − 4x + 10 = 0 with the quadratic formula: a = 2, b = −4 and c = 10, so b² − 4ac = 16 − 80 = −64 and √{−64} = 8i. Then x = [[4 ± 8i|4]] = 1 ± 2i. The given zero and its partner come back, so all three zeros agree.'
visuals:
- kind: note
  params:
    lines:
    - degree 3 → 3 zeros
    - 'given: 1 + 2i'
    - 'partner: 1 − 2i (real coefficients)'
    - one missing, so it is real
    - 'found by testing: −[[1|2]]'
  caption: 'Count to the degree: the given zero, its free partner, and one real zero found by testing.'
- kind: number_line
  params:
    lo: null
    hi: null
    notation: false
    marks:
    - - -0.5
      - −[[1|2]]
  caption: The whole line is the real numbers, and only −[[1|2]] lands on it; 1 + 2i and 1 − 2i are not on the line at all.
id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/example
asks: Complete the zeros of a polynomial with real coefficients.
plan: Add the conjugate partner, count what is missing, and test rational candidates for the real zero.
```

## The trap

Wrong: count only distinct intercepts. Right: count real and nonreal zeros with multiplicity to the degree.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Put two degree 2 graphs side by side. y = x² − 4 crosses the x-axis at −2 and 2: two zeros you can see. y = x² + 4 floats above the axis and never touches it, yet it has two zeros as well, 2i and −2i, because x² + 4 = 0 means x² = −4, and (2i)² + 4 = −4 + 4 = 0. A graph is drawn over real x values only, so it can show the real zeros and nothing else. The degree, not the picture, tells you how many zeros there are.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 0
      k: -4
      xr:
      - -3.5
      - 3.5
      yr:
      - -5
      - 10
      compare:
        fn: square
        a: 1
        b: 1
        h: 0
        k: 4
      points:
      - - -2
        - 0
        - −2
      - - 2
        - 0
        - "2"
    caption: 'Solid y = x² − 4 meets the x-axis at −2 and 2, while dashed y = x² + 4 never does, yet both have 2 zeros: −2 and 2 for the first, 2i and −2i for the second.'
- label: As a story
  text: 'Gloves are sold in pairs: a left and a right, mirror images of each other. Nonreal zeros of a polynomial with real coefficients arrive the same way. 3 + 2i is a left glove, its mirror image 3 − 2i is the right one, and you never find one in the box without the other. A real zero is more like a ball: its mirror image is itself, so it needs no partner. And the box always holds exactly as many items as the degree, with a repeated zero counted once for each copy of its factor.'
- label: With small numbers
  text: 'Take f(x) = x³ − 2x² + x − 2. Its degree is 3, so expect 3 zeros. Try 2: f(2) = 8 − 8 + 2 − 2 = 0, so 2 is a zero. Synthetic division by 2 on 1, −2, 1, −2 gives the quotient numbers 1, 0, 1 and the remainder 0, so the quotient is x² + 1. Setting x² + 1 = 0 gives x² = −1, so x = i or x = −i. The zeros are 2, i and −i: three, as promised, and the two nonreal ones are the complex conjugate pair 0 + i and 0 − i.'
- label: Why it must be true
  text: 'Two facts do all the work. The count: the Factor Theorem turns each zero c into a factor x − c, and dividing it out leaves a quotient of degree one less. The Fundamental Theorem of Algebra promises that quotient a zero while its degree is 1 or more, so you peel off one factor at a time, n times, until only the leading coefficient is left. What remains is f(x) = a_{n}(x − c_{1}) ··· (x − c_{n}), the Linear Factorization Theorem: n factors, n zeros. The pairs: i and −i both square to −1, so arithmetic with real numbers cannot tell them apart. Plug 2 + i and 2 − i into x² − 4x + 5 side by side: every line matches except the sign of each i term, and both lines end at 0.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = x² − 4x + 5
      - (2 + i)² = 3 + 4i, (2 − i)² = 3 − 4i
      - f(2 + i) = (3 + 4i) − (8 + 4i) + 5 = 0
      - f(2 − i) = (3 − 4i) − (8 − 4i) + 5 = 0
      - same steps, each i term's sign flipped
    caption: Plugging in 2 − i repeats the work for 2 + i line for line, with the sign of each i term flipped, so both end at 0.
- label: As a rule of thumb
  text: Count to the degree. With real coefficients, the real zeros you can see on the graph, each counted as often as it repeats, plus the nonreal zeros in twin pairs, always add up to the degree. So degree 3 means 3 real zeros, or 1 real zero and one pair; degree 4 means 4 real zeros, 2 real zeros and one pair, or two pairs. An odd degree always leaves at least one real zero.
```

## Ways to say and write it

```quarry-forms
words: 'Degree n means n zeros, counting repeats. With real coefficients, the nonreal zeros come as twins: a plus b i and a minus b i.'
sentence: A polynomial of degree n, with n at least 1, has exactly n zeros among the complex numbers when each zero is counted as many times as its factor repeats; if every coefficient is real and a + bi with b ≠ 0 is a zero, then its conjugate a − bi is a zero too.
math:
- degree n ≥ 1 → exactly n zeros c_{1}, c_{2}, …, c_{n}, repeats allowed
- f(x) = a_{n}(x − c_{1})(x − c_{2}) ··· (x − c_{n}), with a_{n} the leading coefficient
- real coefficients and f(a + bi) = 0 → f(a − bi) = 0
- real zeros + nonreal zeros = n, counting repeats, and the nonreal count is even
analogy: 'A bus with n seats that never leaves until every seat is filled: the riders by the window are the real zeros you see on the graph, the riders out of view are the nonreal zeros, one rider may hold two seats (a repeated zero), and the riders out of view always board as twins.'
visual:
  kind: graph
  params:
    fn: cube
    a: 1
    b: 1
    h: 0
    k: 1
    xr:
    - -2.5
    - 2.5
    yr:
    - -8
    - 10
    points:
    - - -1
      - 0
      - (−1, 0)
  caption: 'y = x³ + 1 crosses the x-axis only at −1, so the other two of its 3 zeros are off the picture: the complex conjugate pair [[1|2]] + [[√{3}|2]]i and [[1|2]] − [[√{3}|2]]i.'
```

## Strategy

```quarry-strategy
title: 'What it asks: Complete the zeros of a polynomial with real coefficients.'
steps:
- Read the degree n. List the known zeros, each as many times as its multiplicity.
- 'With real coefficients, add the conjugate of each nonreal zero: keep the real part and reverse the sign of the imaginary part.'
- Subtract your count from n. If one zero is missing, it is real.
- 'Find the missing zeros: test rational candidates with synthetic division, then solve a leftover quadratic with the formula.'
- 'Check: n zeros in all, and each nonreal zero beside its conjugate.'
flow:
- ask: Are all coefficients real?
  "yes": Include a conjugate for each nonreal zero.
  "no": A conjugate partner is not guaranteed.
- ask: Does the multiplicity total equal the degree?
  "yes": Check the factors by expansion.
  "no": Find the missing roots or repeated factors.
```

## Going further

```quarry-parts
- title: 'The Fundamental Theorem of Algebra: degree n, n zeros'
  plain: Degree n gives n complex zeros counted with multiplicity. Think of a puzzle box that tells you the piece count before you start. Finding one zero lets you divide out a factor and continue on the smaller polynomial.
  facts:
  - 'Statement: every polynomial of degree n ≥ 1 has at least one zero among the complex numbers.'
  - 'Count: it has exactly n zeros, each counted as many times as its factor repeats.'
  - 'Real zeros count too: a real number such as 5 is the complex number 5 + 0i.'
  - A graph shows only the real zeros; the theorem counts all of them.
  - A nonzero constant such as f(x) = 7 has degree 0 and no zeros, which fits n = 0.
  visual:
    kind: note
    params:
      lines:
      - degree 1 → 1 zero
      - degree 2 → 2 zeros
      - degree 3 → 3 zeros
      - degree n → n zeros, counting repeats
      - real or nonreal, every zero counts
    caption: 'The degree is the head count: a polynomial of degree n has n zeros, never more and never fewer.'
  example:
    title: Count and find the zeros of x^{4} − 1
    q: How many zeros does f(x) = x^{4} − 1 have? Find them all.
    steps:
    - do: 'Say what it asks: how many inputs give the output 0, and which ones they are.'
      because: A zero is an input x with f(x) = 0.
    - do: 'Read the degree: 4. Expect exactly 4 zeros.'
      because: 'The Fundamental Theorem of Algebra: degree n means n zeros, counting repeats.'
    - do: 'Factor as a difference of squares: x^{4} − 1 = (x²)² − 1² = (x² − 1)(x² + 1).'
      because: A² − B² = (A − B)(A + B), here with A = x² and B = 1.
    - do: 'Set the first factor equal to 0: x² − 1 = 0 gives x² = 1, so x = 1 or x = −1.'
      because: A product is 0 only when one of its factors is 0, so this finds the inputs that make the first factor 0.
    - do: 'Set the second factor equal to 0: x² + 1 = 0 gives x² = −1, so x = i or x = −i.'
      because: i² = −1, and (−i)² = −1 as well.
    - do: 'Plug the nonreal ones back in: i^{4} − 1 = (i²)² − 1 = (−1)² − 1 = 0, and (−i)^{4} − 1 = ((−i)²)² − 1 = (−1)² − 1 = 0.'
      because: This shows they really give the output 0.
    a: "4 zeros\n1, −1, i and −i"
    check: 'Plug in the real ones: 1^{4} − 1 = 0 and (−1)^{4} − 1 = 1 − 1 = 0. That makes four different inputs with output 0, the 4 the degree promised. A graph of y = x^{4} − 1 meets the x-axis only at −1 and 1, because i and −i are not real.'
    id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/parts/the-fundamental-theorem-of-algebra-degree-n-n-zeros/example
    asks: Count zeros and account for every repeat.
    plan: Read the degree, solve each factor, and count each zero with its multiplicity.
  counter:
  - wrong: The theorem promises that a degree 3 polynomial has 3 different real zeros.
    why: It promises 3 zeros among the complex numbers, counting repeats. They need not be different, and they need not be real.
    right: x³ has the zero 0 three times, and x³ + x = x(x² + 1) has the zeros 0, i and −i. Both have degree 3 and 3 zeros.
  tips:
  - 'The theorem tells you how many zeros to look for, not where they are: you still find them with candidates, synthetic division and the quadratic formula.'
  - If your count comes out below the degree, look for a repeated zero or a missing nonreal pair before anything else.
  remind:
  - skill: Difference of squares
    text: 'A² − B² = (A − B)(A + B): x² − 9 = (x − 3)(x + 3), because multiplying out gives x² + 3x − 3x − 9 and the middle terms cancel.'
  strategy:
    title: 'What it asks: Count zeros and account for every repeat.'
    steps:
    - Read the degree of the nonzero polynomial.
    - List known zeros and their multiplicities.
    - Include nonreal zeros when solving the remaining factors.
    - Add the multiplicities. Their total must equal the degree.
- title: 'The Linear Factorization Theorem: the polynomial in pieces'
  plain: A linear factor has degree one. The Linear Factorization Theorem writes a degree-n polynomial as its leading coefficient times n such factors. Repeated zeros produce repeated factors.
  facts:
  - 'Formula: f(x) = a_{n}(x − c_{1})(x − c_{2}) ··· (x − c_{n}).'
  - a_{n} is the leading coefficient, the number in front of the biggest power of x.
  - c_{1}, c_{2}, …, c_{n} are the zeros; some may be equal and some may be nonreal.
  - Each factor x − c holds the zero c, by the Factor Theorem; the factor x + 3i is x − (−3i), so its zero is −3i.
  visual:
    kind: note
    params:
      lines:
      - "2x³ − 2x² + 18x − 18"
      - = 2(x − 1)(x − 3i)(x + 3i)
      - "2: the leading coefficient"
      - x − 1 holds the zero 1
      - x − 3i holds the zero 3i
      - x + 3i holds the zero −3i
    caption: The leading coefficient stands in front, and each linear factor x − c holds one zero c.
  example:
    title: A cubic as a product of linear factors
    q: Write f(x) = 2x³ − 2x² + 18x − 18 as its leading coefficient times linear factors, and list its zeros.
    steps:
    - do: 'Say what it asks: break f into 2 times three factors of the form x − c, one for each zero.'
      because: 'The Linear Factorization Theorem: degree 3 and leading coefficient 2 give f(x) = 2(x − c_{1})(x − c_{2})(x − c_{3}).'
    - do: 'List the rational candidates: the factors of 18 are 1, 2, 3, 6, 9 and 18, and the factors of 2 are 1 and 2, so the candidates are ±1, ±2, ±3, ±6, ±9, ±18, ±[[1|2]], ±[[3|2]] and ±[[9|2]].'
      because: 'The Rational Zero Theorem: ± a factor of the constant term −18 over a factor of the leading coefficient 2.'
    - do: 'Test 1: f(1) = 2 − 2 + 18 − 18 = 0.'
      because: The output is 0, so 1 is a zero, and x − 1 is a factor by the Factor Theorem.
    - do: Divide by x − 1 with synthetic division on 2, −2, 18, −18. Bring down 2. Then 2 × 1 = 2 and −2 + 2 = 0. Then 0 × 1 = 0 and 18 + 0 = 18. Then 18 × 1 = 18 and −18 + 18 = 0.
      because: The remainder 0 confirms it, and the quotient is 2x² + 0x + 18, which is 2x² + 18.
    - do: 'Solve 2x² + 18 = 0: 2x² = −18, x² = −9, so x = 3i or x = −3i. Plug back in: 2(3i)² + 18 = 2(−9) + 18 = 0, and the same for −3i.'
      because: This finds the inputs that make the quotient 0, which are zeros of f too; √{−9} = 3i.
    - do: 'Turn each zero c into the factor x − c: x − 1, x − 3i and x − (−3i) = x + 3i. Put the leading coefficient 2 in front.'
      because: 'The Linear Factorization Theorem: f(x) = a_{n}(x − c_{1})(x − c_{2})(x − c_{3}) with a_{n} = 2.'
    a: |-
      f(x) = 2(x − 1)(x − 3i)(x + 3i)
      zeros: 1, 3i and −3i
    check: 'Multiply back: (x − 3i)(x + 3i) = x² − 9i² = x² + 9, then (x − 1)(x² + 9) = x³ − x² + 9x − 9, and 2 times that is 2x³ − 2x² + 18x − 18, the original.'
    id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/parts/the-linear-factorization-theorem-the-polynomial-in-pieces/example
    asks: Write the polynomial as a product of linear factors.
    plan: Find all zeros and write one linear factor per zero, keeping the leading coefficient.
  counter:
  - wrong: "2x³ − 2x² + 18x − 18 = (x − 1)(x − 3i)(x + 3i)"
    why: 'Multiplied out, the right side is x³ − x² + 9x − 9, half of the left side: the leading coefficient 2 was dropped.'
    right: "2x³ − 2x² + 18x − 18 = 2(x − 1)(x − 3i)(x + 3i). The zeros are the same either way, but only the version with the 2 in front is equal to f."
  tips:
  - 'To check a factorization, multiply it back out, conjugate factors first: (x − 3i)(x + 3i) = x² + 9 has no i left.'
  - 'Write each zero c as the factor x − c, even when c is negative or nonreal: the zero −3i becomes x − (−3i) = x + 3i.'
  strategy:
    title: 'What it asks: Write the polynomial as a product of linear factors.'
    steps:
    - Keep the leading coefficient in front.
    - Find every zero, including nonreal zeros and repeats.
    - Write one factor x minus c for each zero c, repeating factors as required.
    - Expand the product and compare every coefficient.
- title: 'Multiplicity: a zero that counts more than once'
  plain: Multiplicity counts copies of a zero’s factor. Think of one name reserving several seats. Set the factor equal to zero to find the zero; read its exponent to count the seats.
  facts:
  - 'Multiplicity of a zero c: the number of times the factor x − c appears.'
  - (x − 4)³ means 4 has multiplicity 3; x² means 0 has multiplicity 2, since x = x − 0.
  - Adding the multiplicities of all the zeros gives the degree.
  - On a graph, y = (x − 3)² meets the x-axis only at 3, yet 3 counts twice.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 3
      k: 0
      xr:
      - 0
      - 6
      yr:
      - -2
      - 9
      points:
      - - 3
        - 0
        - (3, 0)
    caption: y = (x − 3)² meets the x-axis at the single point 3, but the factor x − 3 appears twice, so the zero 3 counts twice.
  example:
    title: Zeros and multiplicities of a factored polynomial
    q: List the zeros of f(x) = x²(x + 5)³(x − 1) with their multiplicities, and check the total against the degree.
    steps:
    - do: 'Say what it asks: each input that makes f(x) = 0, and how many times it counts.'
      because: Multiplicity is how the Fundamental Theorem of Algebra counts repeats.
    - do: x² is x · x, and x = x − 0, so 0 is a zero of multiplicity 2.
      because: The factor x − 0 appears twice.
    - do: (x + 5)³ holds three copies of x + 5, which is x − (−5), so −5 is a zero of multiplicity 3.
      because: x + 5 = 0 when x = −5, and the exponent 3 counts the copies.
    - do: (x − 1) appears once, so 1 is a zero of multiplicity 1.
      because: No exponent means an exponent of 1.
    - do: 'Add: 2 + 3 + 1 = 6. The degree is also 6, since x² · x³ · x = x^{6}.'
      because: Multiplying the leading x terms of the factors gives the biggest power, and exponents add when powers of x multiply.
    a: "0, multiplicity 2\n−5, multiplicity 3\n1, multiplicity 1\n6 zeros in all, matching degree 6"
    check: 'Plug in each zero: f(0) = 0 · 125 · (−1) = 0, f(−5) = 25 · 0 · (−6) = 0 and f(1) = 1 · 216 · 0 = 0. Writing the factors one at a time, x · x · (x + 5)(x + 5)(x + 5) · (x − 1), gives six factors, each with one x.'
    id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/parts/multiplicity-a-zero-that-counts-more-than-once/example
    asks: Read zeros and multiplicities from factors.
    plan: Set each factor to zero and read its exponent; add the counts.
  counter:
  - wrong: In (x + 2)³ the zero is 2, counted three times.
    why: The zero is the input that makes the factor 0, and x + 2 = 0 when x = −2, not 2.
    right: '(x + 2)³ has the zero −2 with multiplicity 3: (−2 + 2)³ = 0³ = 0, while (2 + 2)³ = 64.'
  tips:
  - Read the multiplicity off the exponent on the factor, then add the exponents of all the factors and compare with the degree.
  strategy:
    title: 'What it asks: Read zeros and multiplicities from factors.'
    steps:
    - Set each distinct linear factor equal to zero.
    - Read the exponent on that factor as the multiplicity; an unwritten exponent is one.
    - List each zero with its multiplicity.
    - Add the multiplicities and compare with the degree.
- title: 'Complex conjugate pairs: nonreal zeros come as twins'
  plain: 'Conjugates are mirror partners: keep the real part and reverse the sign of the imaginary part, so 4 − 5i pairs with 4 + 5i. When a polynomial has real coefficients, each nonreal zero brings its conjugate. Real zeros are their own conjugates.'
  facts:
  - 'Conjugate of a + bi: a − bi. Same real part, opposite i part.'
  - 'Rule: if every coefficient of f is real and a + bi with b ≠ 0 is a zero, then a − bi is a zero.'
  - 'Repeats match: if 2 + i counts twice, so does 2 − i.'
  - So, counted with repeats, a polynomial with real coefficients has an even number of nonreal zeros, and an odd degree leaves at least one real zero.
  - 'The rule needs real coefficients: x − 3i has the zero 3i and no partner.'
  visual:
    kind: machine
    params:
      input: "2 − i"
      rule: x² − 4x + 5
      output: "0"
    caption: Its twin 2 + i gives 0, and so does 2 − i, because the coefficients 1, −4 and 5 are all real.
  example:
    title: The partner of a zero of a quadratic
    q: The number 3 + 2i is a zero of f(x) = x² − 6x + 13. Find the other zero.
    steps:
    - do: 'Say what it asks: the output is 0 at 3 + 2i; find the other input that gives 0.'
      because: A zero is an input x with f(x) = 0.
    - do: 'Read the coefficients 1, −6 and 13: all real.'
      because: The pairing rule works only when every coefficient is real.
    - do: 'Write the conjugate: 3 − 2i.'
      because: Keep the real part 3 and flip the sign of the i part; nonreal zeros come in complex conjugate pairs.
    - do: 'Stop: degree 2 means exactly 2 zeros, and both are found.'
      because: 'The Fundamental Theorem of Algebra: degree 2 allows no third zero.'
    a: "3 − 2i"
    check: 'Use the quadratic formula with a = 1, b = −6 and c = 13: b² − 4ac = 36 − 52 = −16 and √{−16} = 4i, so x = [[6 ± 4i|2]] = 3 ± 2i. Both zeros appear, 3 + 2i and 3 − 2i.'
    id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/parts/complex-conjugate-pairs-nonreal-zeros-come-as-twins/example
    asks: Find the conjugate partner of a nonreal zero.
    plan: Keep the real part and reverse only the imaginary sign.
  counter:
  - wrong: The conjugate of −1 − 4i is 1 + 4i.
    why: That flips both signs, which gives the negative of the number, not its conjugate.
    right: 'Keep the real part −1 and flip only the i part: the conjugate of −1 − 4i is −1 + 4i.'
  tips:
  - Flip only the sign directly in front of the i; the real part never changes.
  - 'The ± in the quadratic formula hands you the pair at once: 3 ± 2i means 3 + 2i and 3 − 2i.'
  strategy:
    title: 'What it asks: Find the conjugate partner of a nonreal zero.'
    steps:
    - Check that all polynomial coefficients are real.
    - Keep the real part of the given zero.
    - Reverse only the sign of the imaginary part.
    - Count the pair toward the degree and substitute to check if a formula is given.
```

## Common mistakes

```quarry-counter
- wrong: The graph of f(x) = x² + 9 never touches the x-axis, so f has no zeros.
  why: A graph is drawn over real x values, so it shows only the real zeros. The Fundamental Theorem of Algebra counts zeros among all the complex numbers.
  right: 'Solve x² + 9 = 0: x² = −9, so x = 3i or x = −3i, and (3i)² + 9 = −9 + 9 = 0. f has no real zeros but 2 zeros in all, a complex conjugate pair.'
- wrong: f(x) = x²(x − 5) has only the zeros 0 and 5, so degree 3 breaks the theorem.
  why: x² is x · x, so the factor x appears twice and the zero 0 has multiplicity 2.
  right: 'Counted with multiplicity, the zeros are 0, 0 and 5: three of them, matching degree 3.'
- wrong: g(x) = x − 3i has the zero 3i, so −3i must be a zero too.
  why: 'The pairing rule needs every coefficient to be real, and the constant term −3i is not. Test it: g(−3i) = −3i − 3i = −6i, not 0.'
  right: g has degree 1, so it has exactly 1 zero, 3i, with no partner. Only polynomials whose coefficients are all real force complex conjugate pairs.
- wrong: A degree 3 polynomial with real coefficients has the zeros 1 + i, 1 − i and 2 + i.
  why: "2 + i would bring its partner 2 − i, making 4 zeros, one more than degree 3 allows."
  right: With real coefficients and the pair 1 + i, 1 − i, the third zero of a degree 3 polynomial must be a real number.
- wrong: 'Real zeros need partners too: if 4 is a zero, then −4 is a zero.'
  why: The conjugate flips only the sign of the i part, and 4 = 4 + 0i has an i part of 0, so its conjugate is 4 itself. −4 is the negative of 4, a different idea.
  right: 'A real zero needs no partner: (x − 4)(x² + 1) has the zeros 4, i and −i, and at −4 it gives (−8)(17) = −136, not 0.'
```

## Tips

- Memory device: **degree n, n zeros; the nonreal ones come in twos**. The degree is the head count, and a nonreal zero never travels alone.
- Conjugate in one move, **flip the i, keep the rest**: 3 + 2i becomes 3 − 2i, −5i becomes 5i, and 7 stays 7.
- Count check: real zeros with their repeats, plus nonreal zeros, must equal the degree, and with real coefficients the nonreal count is always even.
- An odd degree with real coefficients always has at least one real zero, because an odd count cannot be made of pairs alone; its graph meets the x-axis somewhere.
- When a problem hands you a nonreal zero, write its partner down first: it is a free zero you never have to search for.
- The quadratic formula builds the pair for you: when the number under the root is negative, the ± gives a + bi and a − bi at once, as in 2 ± i.
- Before adding a partner, check that every coefficient is real; one nonreal coefficient switches the pairing rule off.

## Reminders

```quarry-remind
- skill: What i is
  text: i is the number with i² = −1, so √{−25} = √{25} · √{−1} = 5i, and (−5i)² = 25i² = −25 as well.
- skill: Complex numbers
  text: 'A complex number is a + bi with a and b real: in 3 − 2i the real part is 3 and the i part is −2. When b = 0 it is an ordinary real number (5 = 5 + 0i); when b ≠ 0 it is nonreal.'
- skill: The degree
  text: 'The degree is the biggest exponent on x once the polynomial is multiplied out: 2x³ − 3x² + 8x + 5 has degree 3.'
- skill: Exponents count repeats
  text: (x − 4)³ means (x − 4)(x − 4)(x − 4), three copies of one factor, the way 2³ = 2 · 2 · 2.
- skill: The Factor Theorem
  text: 'f(c) = 0 exactly when x − c is a factor: x² − 9 has the zero 3, and x² − 9 = (x − 3)(x + 3).'
- skill: Synthetic division
  text: 'Bring down the first coefficient, multiply it by c, add the result to the next coefficient, and repeat; the last number is the remainder, which equals f(c). For x² − 5x + 6 and c = 2: bring down 1, then 1 × 2 = 2 and −5 + 2 = −3, then −3 × 2 = −6 and 6 + (−6) = 0, so the quotient is x − 3 and the remainder is 0.'
- skill: The Rational Zero Theorem
  text: 'Any rational zero is ± a factor of the constant term over a factor of the leading coefficient: for 2x² + x − 3 the candidates are ±1, ±3, ±[[1|2]] and ±[[3|2]].'
- skill: The quadratic formula
  text: 'ax² + bx + c = 0 has x = [[−b ± √{b² − 4ac}|2a]]. For x² − 4x + 5 = 0: x = [[4 ± √{16 − 20}|2]] = [[4 ± 2i|2]] = 2 ± i.'
- skill: Multiplying with i
  text: 'Multiply as with any two binomials, then replace i² by −1: (2 + i)² = 4 + 4i + i² = 4 + 4i − 1 = 3 + 4i.'
- skill: Multiplying signed fractions
  text: 'A negative times a negative is positive: −4 × (−[[1|2]]) = 2, while 10 × (−[[1|2]]) = −5.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: almost trivial, count and find the zeros of x² + 16'
  q: How many zeros does f(x) = x² + 16 have? Find them.
  steps:
  - do: 'Say what it asks: how many inputs give the output 0, and which ones they are.'
    because: A zero is an input x with f(x) = 0.
  - do: 'Read the degree: 2. Expect exactly 2 zeros.'
    because: The biggest exponent on x is 2, and the Fundamental Theorem of Algebra says degree n means n zeros, counting repeats.
  - do: 'Set f(x) = 0 and solve: x² + 16 = 0, so x² = −16.'
    because: This step finds every input that makes the output 0. Subtracting 16 from both sides keeps the equation balanced.
  - do: 'Take both square roots: x = 4i or x = −4i.'
    because: √{−16} = √{16} · √{−1} = 4i, and −4i squares to the same thing, since (−4i)² = 16i² = −16.
  - do: 'Plug both back in: (4i)² + 16 = 16i² + 16 = −16 + 16 = 0, and (−4i)² + 16 = 16i² + 16 = 0.'
    because: This shows each input really gives the output 0, using i² = −1.
  a: "2 zeros\n4i and −4i"
  check: 'Use the quadratic formula with a = 1, b = 0 and c = 16: b² − 4ac = 0 − 64 = −64 and √{−64} = 8i, so x = [[0 ± 8i|2]] = ±4i. Same two zeros, and they are a complex conjugate pair, 0 + 4i and 0 − 4i.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 0
      k: 16
      xr:
      - -6
      - 6
      yr:
      - -4
      - 40
    caption: y = x² + 16 never comes lower than 16, so the graph shows no zero, and both zeros, 4i and −4i, are nonreal.
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-1-almost-trivial-count-and-find-the-zeros-of-x2-16
  asks: Count zeros and account for every repeat.
  plan: Read the degree, solve the equation, and check that the number of zeros matches the degree.
- title: 'rung 2: count the repeats'
  q: List the zeros of f(x) = (x − 3)²(x + 1)³ with their multiplicities, and check the count against the degree.
  steps:
  - do: 'Say what it asks: name each input that makes f(x) = 0 and how many times it counts.'
    because: The Fundamental Theorem of Algebra counts a zero once for each copy of its factor.
  - do: The factor x − 3 appears 2 times, so 3 is a zero of multiplicity 2.
    because: The exponent 2 means (x − 3)(x − 3), and x − 3 = 0 when x = 3.
  - do: The factor x + 1 appears 3 times, so −1 is a zero of multiplicity 3.
    because: x + 1 is x − (−1), so it is 0 when x = −1, and the exponent 3 means three copies.
  - do: 'Add the multiplicities: 2 + 3 = 5 zeros in all.'
    because: Each copy of a factor holds one zero.
  - do: 'Find the degree: the biggest power is x² · x³ = x^{5}, so the degree is 5.'
    because: Multiplied out, (x − 3)² starts with x² and (x + 1)³ starts with x³, and exponents add when powers of x multiply.
  a: "3, multiplicity 2\n−1, multiplicity 3\n5 zeros in all, matching degree 5"
  check: 'Plug in: f(3) = 0² · 4³ = 0 and f(−1) = (−4)² · 0³ = 0, so both are zeros. Then write the factors one at a time, (x − 3)(x − 3)(x + 1)(x + 1)(x + 1): five factors, each with one x, so degree 5 and five zeros.'
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      notation: false
      marks:
      - - -1
        - −1, three times
      - - 3
        - "3, two times"
    caption: 'Only two points on the line, but they hold 5 zeros between them: −1 counts three times and 3 counts twice.'
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-2-count-the-repeats
  asks: Read zeros and multiplicities from factors.
  plan: Set each factor to zero and read its exponent; add the counts.
- title: 'rung 3: name the partners'
  q: A polynomial f has real coefficients and degree 4. Two of its zeros are 2 − 5i and 3i. Find all of its zeros.
  steps:
  - do: 'Say what it asks: list every input that makes f(x) = 0. Two are given, and the rest must come from the facts.'
    because: No formula for f is given, so the degree and the pairing rule must do the work.
  - do: The partner of 2 − 5i is 2 + 5i.
    because: 'The coefficients are real, so nonreal zeros come in complex conjugate pairs: keep the real part 2 and flip the sign of the i part.'
  - do: The partner of 3i is −3i.
    because: "3i is 0 + 3i, and its conjugate is 0 − 3i, which is −3i."
  - do: 'Count: 2 − 5i, 2 + 5i, 3i and −3i are 4 zeros.'
    because: Two pairs of two.
  - do: 'Stop: these are all of them.'
    because: The Fundamental Theorem of Algebra says degree 4 means exactly 4 zeros, so there is no room for a fifth, and none of the four can repeat.
  a: "2 − 5i\n2 + 5i\n3i\n−3i"
  check: 'Count a second way, with the splits for degree 4: 4 real, 2 real and one pair, or two pairs. Two complete pairs, (2 − 5i, 2 + 5i) and (3i, −3i), fill all 4 places, so f has no real zeros and nothing is missing.'
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-3-name-the-partners
  asks: Complete the four zeros using conjugate partners.
  plan: Keep the real part and reverse only the imaginary sign.
- title: 'rung 4: which mixes are possible'
  q: A polynomial has real coefficients and degree 5. How many of its zeros, counted with multiplicity, can be real?
  steps:
  - do: 'Say what it asks: list every possible number of real zeros that the degree and the pairing rule allow.'
    because: No formula is given, so the answer is a list of possibilities, not one number.
  - do: 'Total: exactly 5 zeros.'
    because: The Fundamental Theorem of Algebra, degree 5.
  - do: The nonreal zeros come two at a time, so there are 0, 2 or 4 of them.
    because: Each nonreal zero brings its conjugate, so the nonreal count is even, and it cannot pass 5.
  - do: 'The real zeros fill the rest: 5 − 0 = 5, 5 − 2 = 3 or 5 − 4 = 1.'
    because: Real zeros plus nonreal zeros must make 5.
  a: "5, 3 or 1 real zeros\nnever 0, 2 or 4, so always at least one"
  check: Each answer really happens. (x − 1)^{5} has 5 real zeros, 1 counted five times. (x − 1)³(x² + 1) has 3 real zeros and the pair i, −i. (x − 1)(x² + 1)(x² + 4) has 1 real zero and the pairs i, −i and 2i, −2i. And 0, 2 or 4 real zeros would leave 5, 3 or 1 nonreal zeros, an odd number that cannot be split into pairs.
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-4-which-mixes-are-possible
  asks: Decide which real and nonreal zero counts are possible.
  plan: Check the degree total and require nonreal zeros to come in pairs.
- title: 'rung 5: one zero given, the third found by testing'
  q: The number −3 + i is a zero of f(x) = x³ + 5x² + 4x − 10. Find every zero.
  steps:
  - do: 'Say what it asks: find every input with output 0. One of them, −3 + i, is given.'
    because: A zero is an input x with f(x) = 0.
  - do: 'Partner: −3 − i is a zero too.'
    because: The coefficients 1, 5, 4 and −10 are real; keep the real part −3 and flip the sign of the i part.
  - do: Degree 3 means 3 zeros. Two are known, so one is missing, and it is real.
    because: A nonreal third zero would bring its own partner, making 4.
  - do: 'Candidates: ±1, ±2, ±5 and ±10.'
    because: 'The Rational Zero Theorem: the factors of the constant term −10 are 1, 2, 5 and 10, over the factors of the leading coefficient 1.'
  - do: Test 1 with synthetic division on 1, 5, 4, −10. Bring down 1. Then 1 × 1 = 1 and 5 + 1 = 6. Then 6 × 1 = 6 and 4 + 6 = 10. Then 10 × 1 = 10 and −10 + 10 = 0.
    because: The remainder is 0, so 1 is a zero, and the quotient is x² + 6x + 10.
  - do: 'Plug 1 back in: f(1) = 1 + 5 + 4 − 10 = 0.'
    because: This shows the input 1 gives the output 0.
  a: "1\n−3 + i\n−3 − i"
  check: 'Solve the quotient x² + 6x + 10 = 0 with the quadratic formula: b² − 4ac = 36 − 40 = −4 and √{−4} = 2i, so x = [[−6 ± 2i|2]] = −3 ± i. The given zero and its partner come back.'
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-5-one-zero-given-the-third-found-by-testing
  asks: Complete the zeros of a polynomial with real coefficients.
  plan: Add the conjugate partner, count what is missing, and test rational candidates for the real zero.
- title: 'rung 6: degree 4, two rounds of testing'
  q: The number 2i is a zero of f(x) = x^{4} + 2x³ + x² + 8x − 12. Find every zero.
  steps:
  - do: 'Say what it asks: find every input with output 0. One of them, 2i, is given.'
    because: A zero is an input x with f(x) = 0.
  - do: 'Partner: −2i is a zero too.'
    because: The coefficients 1, 2, 1, 8 and −12 are real, and the conjugate of 0 + 2i is 0 − 2i.
  - do: Degree 4 means 4 zeros. Two are known, so two are missing. They could be two real zeros or another pair, so test.
    because: Two missing zeros fit either way; the count alone cannot decide.
  - do: 'Candidates: ±1, ±2, ±3, ±4, ±6 and ±12.'
    because: 'The Rational Zero Theorem: the factors of the constant term −12 over the factors of the leading coefficient 1.'
  - do: Test 1 with synthetic division on 1, 2, 1, 8, −12. Bring down 1. Then 1 × 1 = 1 and 2 + 1 = 3. Then 3 × 1 = 3 and 1 + 3 = 4. Then 4 × 1 = 4 and 8 + 4 = 12. Then 12 × 1 = 12 and −12 + 12 = 0.
    because: The remainder is 0, so 1 is a zero, and the quotient is q(x) = x³ + 3x² + 4x + 12.
  - do: Now three zeros are known, 2i, −2i and 1, so one is missing, and it is real.
    because: A nonreal last zero would bring a partner, making 5.
  - do: 'Test candidates on q by plugging in: q(1) = 1 + 3 + 4 + 12 = 20, q(−1) = −1 + 3 − 4 + 12 = 10, q(2) = 8 + 12 + 8 + 12 = 40, q(−2) = −8 + 12 − 8 + 12 = 8, and q(−3) = −27 + 27 − 12 + 12 = 0.'
    because: Every zero of the quotient is a zero of f, and the candidates for q are the same list. Only −3 gives the output 0.
  - do: 'Plug −3 into f to see it: f(−3) = 81 − 54 + 9 − 24 − 12 = 0.'
    because: (−3)^{4} = 81, 2(−3)³ = −54, (−3)² = 9 and 8(−3) = −24, and these with −12 add to 0.
  a: "1\n−3\n2i\n−2i"
  check: 'Divide q by x + 3, which is x − (−3), with synthetic division on 1, 3, 4, 12 and c = −3. Bring down 1. Then 1 × (−3) = −3 and 3 + (−3) = 0. Then 0 × (−3) = 0 and 4 + 0 = 4. Then 4 × (−3) = −12 and 12 + (−12) = 0. The quotient is x² + 4, and x² + 4 = 0 gives x² = −4, so x = 2i or x = −2i: the given pair comes back.'
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      notation: false
      marks:
      - - -3
        - −3
      - - 1
        - "1"
    caption: The two real zeros, −3 and 1, sit on the number line, while 2i and −2i do not.
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-6-degree-4-two-rounds-of-testing
  asks: Complete the zeros of a polynomial with real coefficients.
  plan: Add the conjugate partner, then test rational candidates on f and on each quotient until four zeros are found.
- title: 'rung 7: genuinely hard, show that a complex number is a zero'
  q: Show that 1 + i is a zero of f(x) = x³ − 4x² + 6x − 4, then find every zero.
  steps:
  - do: 'Say what it asks: first, plug in 1 + i and get the output 0; second, list all the zeros.'
    because: Showing that a number is a zero means showing its output is 0.
  - do: 'Square: (1 + i)² = 1 + 2i + i² = 1 + 2i − 1 = 2i.'
    because: (A + B)² = A² + 2AB + B², and i² = −1.
  - do: 'Cube: (1 + i)³ = (1 + i)² · (1 + i) = 2i(1 + i) = 2i + 2i² = −2 + 2i.'
    because: Reuse the square, then 2i · i = 2i² = −2.
  - do: 'Plug in: f(1 + i) = (−2 + 2i) − 4(2i) + 6(1 + i) − 4 = −2 + 2i − 8i + 6 + 6i − 4.'
    because: Each power of 1 + i is replaced by the value found, and 6 multiplies both parts of 1 + i.
  - do: 'Collect: the real parts give −2 + 6 − 4 = 0 and the i parts give 2i − 8i + 6i = 0. So f(1 + i) = 0.'
    because: Real parts add to real parts and i parts to i parts, like collecting like terms.
  - do: 'Partner: 1 − i is a zero too.'
    because: The coefficients 1, −4, 6 and −4 are real.
  - do: 'Degree 3 leaves one zero, and it is real. Candidates: ±1, ±2, ±4. Test: f(1) = 1 − 4 + 6 − 4 = −1, not 0; f(2) = 8 − 16 + 12 − 4 = 0.'
    because: The Rational Zero Theorem gives the candidates (factors of −4 over factors of 1), and only an output of 0 marks a zero.
  a: |-
    f(1 + i) = 0, so 1 + i is a zero
    all zeros: 2, 1 + i, 1 − i
  check: 'Divide f by x − 2 with synthetic division on 1, −4, 6, −4. Bring down 1. Then 1 × 2 = 2 and −4 + 2 = −2. Then −2 × 2 = −4 and 6 + (−4) = 2. Then 2 × 2 = 4 and −4 + 4 = 0. The quotient x² − 2x + 2 = 0 has b² − 4ac = 4 − 8 = −4, so x = [[2 ± 2i|2]] = 1 ± i: the zero you tested and its partner.'
  id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/ladder/rung-7-genuinely-hard-show-that-a-complex-number-is-a-zero
  asks: Check a complex zero and find the remaining zeros.
  plan: Substitute to verify, add the conjugate, and test rational candidates for the last zero.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/flash/a-polynomial-has-degree-5-how
  q: A polynomial has degree 5. How many zeros does it have?
  a: |-
    Exactly 5, counting repeats and counting nonreal zeros.
    The degree is the number of seats on the bus, and every seat is filled.
- id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/flash/every-coefficient-of-a-polynomial-is
  q: Every coefficient of a polynomial is a real number, and −1 + 4i is a zero. What other zero must it have?
  a: |-
    −1 − 4i.
    With real coefficients, nonreal zeros board as twins: a + bi always rides with its conjugate a − bi.
- id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/flash/a-degree-4-polynomial-with-real
  q: A degree 4 polynomial with real coefficients has the zeros 1 and 2 + i. How many zeros are still missing after you add the partner, and what kind must they be?
  a: |-
    The partner 2 − i joins the list, so you have 3 zeros: 1, 2 + i and 2 − i.
    4 − 3 = 1 zero is missing.
    It must be real, because nonreal zeros can only be missing two at a time.
- id: college-algebra/zeros-of-polynomial-functions/the-fundamental-theorem-of-algebra-and-complex-conjugate-pairs/flash/the-graph-of-a-degree-3
  q: The graph of a degree 3 polynomial with real coefficients meets the x-axis at only one point. Does the polynomial have only one zero?
  a: |-
    No. It has exactly 3 zeros, counted with multiplicity.
    The graph shows only the real zeros, the riders by the window.
    The other two seats are filled by repeats of that real zero or by a nonreal pair.
```

## What to keep

- Test tasks: count zeros with multiplicity, supply conjugate partners, and write all linear factors over the complex numbers.
