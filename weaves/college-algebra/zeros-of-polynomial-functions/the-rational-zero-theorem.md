---
id: f77ed41d-6a67-5423-9cf1-cf05d7a0a69e
slug: the-rational-zero-theorem
title: The Rational Zero Theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem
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
    claim: 'The Rational Zero Theorem: with integer coefficients, every rational zero, a fraction p over q, has p a factor of the constant term and q a factor of the leading coefficient.'
---

# The Rational Zero Theorem

## In plain words

**The big picture:** Make a complete list of possible rational zeros, which are whole numbers or fractions. The Factor Theorem tests a candidate; this theorem supplies the candidates. The next lesson turns that list into a search for actual zeros.

The Rational Zero Theorem gives a guest list for rational zeros. Every rational zero must be on it, but some guests never arrive. With integer coefficients, put a factor of the constant term (the number with no x) over a factor of the leading coefficient (the number in front of the highest power). Reduce and include both signs.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - f(x) = 2x³ + 3x² − 8x + 3
  - 'constant term 3: tops p = 1, 3'
  - 'leading coefficient 2: bottoms q = 1, 2'
  - 'candidates: ± [[p|q]]'
  - ±1, ±3, ±[[1|2]], ±[[3|2]]
caption: Only the last number and the first number of the polynomial are used to build the list.
```

## Why it works

Suppose a fraction [[p|q]], in lowest terms, is a zero of 2x³ + 3x² − 8x + 3. Plug it in and multiply every term by q³ to clear the bottoms: 2p³ + 3p²q − 8pq² + 3q³ = 0. Every term except 3q³ is a multiple of p, and the total is 0, so 3q³ is a multiple of p too. Since p and q share no factor, p divides 3, the constant term. Likewise every term except 2p³ is a multiple of q, so q divides 2, the leading coefficient. The middle numbers never mattered, so the argument works for all integer coefficients.

## The rule

Let f(x) = a_{n}x^{n} + ... + a_{1}x + a_{0}, where every coefficient is an integer, a_{n} ≠ 0 and a_{0} ≠ 0. If [[p|q]] is a rational zero of f written in lowest terms, then p is a factor of the constant term a_{0} and q is a factor of the leading coefficient a_{n}. [src:openstax] So every rational zero is on the list ± [[factor of a_{0}|factor of a_{n}]].

## How to do it

1. For f(x) = 2x³ + 3x² − 8x + 3, check the Rational Zero Theorem’s conditions: the coefficients are integers and the constant 3 is nonzero. These conditions let us list every rational candidate.
2. List the positive factors of the constant 3: 1 and 3. The Rational Zero Theorem puts these in the numerator because a reduced rational zero’s numerator divides the constant.
3. List the positive factors of the leading coefficient 2: 1 and 2. The same theorem puts these in the denominator because a reduced rational zero’s denominator divides the leading coefficient.
4. Pair every numerator with every denominator: [[1|1]], [[3|1]], [[1|2]], [[3|2]]. Reduce fractions and remove duplicates, because different fractions can name the same input. Here the distinct values are 1, 3, [[1|2]], [[3|2]].
5. Include both signs: ±1, ±3, ±[[1|2]], ±[[3|2]]. The theorem allows positive and negative rational zeros. Report these as candidates, since the Factor Theorem requires an output of zero before any candidate becomes a zero.
6. Check completeness: 2 numerators times 2 denominators give 4 distinct values and both signs give 8 candidates. To check the distinction, substitution gives f(1) = 0 but f(3) = 60. The list includes actual zeros and unsuccessful candidates.

## Table

```quarry-table
head:
- '[[p|q]]'
- p = 1
- p = 3
rows:
- - q = 1
  - '[[1|1]] = 1'
  - '[[3|1]] = 3'
- - q = 2
  - '[[1|2]]'
  - '[[3|2]]'
```

## Worked example

```quarry-example
title: List the possible rational zeros of a cubic
q: 'List every possible rational zero of f(x) = 2x³ + 3x² − 8x + 3. In plain words: write down every whole number or fraction that could make f(x) equal 0. You are not asked which ones actually do.'
steps:
- do: Check the setup. The powers run 3, 2, 1, 0 in descending order. The coefficients 2, 3, −8 and 3 are all integers, and the constant term 3 is not 0.
  because: The Rational Zero Theorem only speaks about polynomials with integer coefficients and a nonzero constant term.
- do: 'Read the constant term: 3. Its positive factors are 1 and 3. These are the tops, p.'
  because: The top of any rational zero must divide the constant term. 3 = 1 × 3, and no other positive whole number divides 3 evenly.
- do: 'Read the leading coefficient: 2. Its positive factors are 1 and 2. These are the bottoms, q.'
  because: The bottom of any rational zero must divide the leading coefficient. 2 = 1 × 2, and nothing else divides 2 evenly.
- do: 'Write every top over every bottom: [[1|1]], [[3|1]], [[1|2]], [[3|2]]. This is the grid in the table: the row q = 1, then the row q = 2.'
  because: "2 tops and 2 bottoms make 2 × 2 = 4 fractions. Going row by row means none is skipped."
- do: 'Reduce: [[1|1]] = 1 and [[3|1]] = 3. The fractions [[1|2]] and [[3|2]] are already in lowest terms. No value appears twice.'
  because: A fraction over 1 is a whole number, and repeats would be crossed out here if there were any.
- do: 'Put ± in front of each value: ±1, ±3, ±[[1|2]], ±[[3|2]].'
  because: A zero can sit on either side of 0 on the number line, so each candidate comes with its opposite.
a: |-
  ±1, ±3, ±[[1|2]], ±[[3|2]]
  Written out, that is 8 candidates: 1, −1, 3, −3, [[1|2]], −[[1|2]], [[3|2]], −[[3|2]].
check: 'Count: 2 tops × 2 bottoms = 4 fractions, no repeats, doubled for the signs gives 8, which matches. Then compare the list with real zeros by plugging in, which by the Remainder Theorem gives the same number as the remainder from synthetic division. f(1) = 2 + 3 − 8 + 3 = 0. f(−3) = −54 + 27 + 24 + 3 = 0. f([[1|2]]) = [[1|4]] + [[3|4]] − 4 + 3 = 0. The zeros 1, −3 and [[1|2]] are all on the list. Also f(3) = 54 + 27 − 24 + 3 = 60, so 3 is on the list without being a zero.'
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
  caption: The eight marked spots are the only places where a rational zero of 2x³ + 3x² − 8x + 3 can sit.
id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/example
asks: List every possible rational zero.
plan: Put constant factors over leading factors, reduce, remove repeats, and use both signs.
```

## The trap

Wrong: leading factors over constant factors. Right: constant factors over leading factors.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the number line. Before the theorem, a zero of 2x³ + 3x² − 8x + 3 could be hiding at any point on it. After the theorem, only eight spots are left for a whole-number or fraction zero: −3, −[[3|2]], −1, −[[1|2]], [[1|2]], 1, [[3|2]] and 3. An endless line has turned into eight dots to check.'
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
    caption: Out of the whole line, only these eight marks can hold a rational zero of 2x³ + 3x² − 8x + 3.
- label: As a story
  text: 'You are a locksmith facing a safe with endless possible codes. Then you read the maker''s plate: every fraction code is built from the factors of two numbers stamped on the door. Now you have a short list of codes to try. Some will fail, and the safe may even open only with a code of another kind, but you are no longer trying at random. The constant term and the leading coefficient are the two stamped numbers. The plate can be trusted when every coefficient is an integer, and its list is finite when the constant term is not 0 as well.'
- label: With small numbers
  text: 'Start with one bracket: 2x − 3 = 0 gives x = [[3|2]]. The top, 3, is the bracket''s last number, −3, with its sign dropped. The bottom, 2, is its first number. Now multiply by a second bracket: (2x − 3)(x + 5) = 2x² + 7x − 15. The zeros are [[3|2]] and −5. The new last number, 15 with its sign ignored, is 3 × 5, so both tops (3 and 5) are factors of it. The new first number, 2, is 2 × 1, so both bottoms (2 and 1) are factors of it. Multiplying brackets hides the zeros inside the first and last numbers. Factoring those two numbers brings the possibilities back.'
  visual:
    kind: area
    params:
      rows:
      - "2x"
      - −3
      cols:
      - x
      - "5"
      cells:
      - - "2x²"
        - "10x"
      - - −3x
        - −15
    caption: The first terms of the brackets multiply to make 2x² and the last terms multiply to make −15, the two numbers the list is built from.
- label: As a rule of thumb
  text: Last over first, both signs, for a polynomial whose coefficients are all integers and whose last number is not 0. Factors of the last number go on top, factors of the first number go underneath, and every candidate gets a plus and a minus. If the first number is 1, every bottom is 1, so the candidates are the factors of the last number and nothing more.
- label: Why it must be true
  text: 'Try a fraction that breaks the rule, such as [[1|3]] in 2x³ + 3x² − 8x + 3. The bottom, 3, is not a factor of the leading coefficient 2. Plugging in gives [[2|27]] + [[3|9]] − [[8|3]] + 3. Multiply everything by 27 to clear the bottoms: 2 + 9 − 72 + 81 = 20. The last three numbers are multiples of 3, and the first, 2, is not, so the total can never be 0. A bottom of 3 could only work if 3 divided the leading coefficient.'
```

## Ways to say and write it

```quarry-forms
words: Every rational zero is plus or minus a factor of the last number over a factor of the first number.
sentence: If a polynomial with integer coefficients has a zero that is a fraction in lowest terms, then the top of that fraction is a factor of the constant term and the bottom is a factor of the leading coefficient.
math:
- possible rational zeros = ± [[factors of a_{0}|factors of a_{n}]]
- x = ± [[p|q]], where p is a factor of a_{0} and q is a factor of a_{n}
- 'for 2x³ + 3x² − 8x + 3: ±1, ±3, ±[[1|2]], ±[[3|2]]'
analogy: 'A doorman''s guest list: being on the list does not mean you came to the party, but nobody who is off the list can be inside.'
visual:
  kind: note
  params:
    lines:
    - possible rational zeros
    - ± [[factor of the constant term|factor of the leading coefficient]]
    - last number on top
    - first number on the bottom
    - both signs
  caption: The constant term feeds the top of every candidate and the leading coefficient feeds the bottom.
```

## Strategy

```quarry-strategy
title: 'What it asks: List every possible rational zero.'
steps:
- Write integer coefficients in descending order. If the constant is zero, factor out x first.
- List the positive factors of the nonzero constant and of the leading coefficient.
- Put each constant factor over each leading factor.
- Reduce the fractions, remove repeats, and include both signs.
- Report candidates. Test them only when the question asks for actual zeros.
flow:
- ask: Is the constant zero?
  "yes": Factor out a power of x and record zero before listing other candidates.
  "no": Start with factors of the constant.
- ask: Are actual zeros requested?
  "yes": Test the candidates.
  "no": Stop after reducing the list and including both signs.
```

## Going further

```quarry-parts
- title: Upper and lower bounds
  plain: A bound is a fence beyond which a real zero cannot sit. A short synthetic division can prove such a fence works without finding every zero. This shrinks a long candidate list.
  facts:
  - Use a polynomial with real coefficients and a positive leading coefficient; multiply by −1 first if needed.
  - 'If c > 0 and every bottom-row entry is positive or 0, c is an upper bound: no real zero is greater than c.'
  - 'If c < 0 and the bottom-row signs alternate, c is a lower bound: no real zero is less than c. A 0 entry may count as either sign.'
  - To find bounds, test 1, 2, 3 and so on until a row passes the upper test. Then test −1, −2, −3 and so on until a row passes the lower test.
  - A failed test proves nothing. Any number above an upper bound is an upper bound too, so the first whole number that passes is the usual answer.
  visual:
    kind: note
    params:
      lines:
      - 'Positive c: all bottom entries ≥ 0 → upper fence'
      - 'Negative c: signs alternate → lower fence'
      - Include the remainder. A 0 fits either sign.
      - Test 1, 2, 3, … then −1, −2, −3, … and stop at the first pass.
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/parts/upper-and-lower-bounds/example
    title: Find the fences for the real zeros
    q: Find an upper bound and a lower bound for the real zeros of f(x) = x³ − 5x² − 2x + 24. Test whole numbers in order with synthetic division, and give the first one that passes on each side.
    steps:
    - do: The leading coefficient 1 is positive, so the test applies. The coefficients are 1, −5, −2, 24.
      because: The bounds test needs a positive leading coefficient. If it were negative, multiply the polynomial by −1 first; its zeros stay the same.
    - do: 'Upper bound: test c = 1, 2, 3, 4 and 5. The bottom rows are 1, −4, −6, 18; then 1, −3, −8, 8; then 1, −2, −8, 0; then 1, −1, −6, 0; then 1, 0, −2, 14.'
      because: Each of these rows has a negative entry, so none passes the upper test. A failed test proves nothing, so keep going.
    - do: Test c = 6. Bring down 1. Then −5 + 6(1) = 1. Then −2 + 6(1) = 4. Then 24 + 6(4) = 48. The bottom row is 1, 1, 4, 48.
      because: 'Each entry is the coefficient above it plus 6 times the entry to its left. No entry is negative, so 6 is an upper bound: no real zero is greater than 6.'
    - do: 'Lower bound: test c = −1. The bottom row is 1, −6, 4, 20.'
      because: The signs run +, −, +, +. The last two are the same, so the signs do not alternate and −1 does not pass.
    - do: Test c = −2. Bring down 1. Then −5 + (−2)(1) = −7. Then −2 + (−2)(−7) = 12. Then 24 + (−2)(12) = 0. The bottom row is 1, −7, 12, 0.
      because: 'The signs run +, −, +, and the final 0 may count as −. The signs alternate, so −2 is a lower bound: no real zero is less than −2.'
    - do: Every real zero lies from −2 to 6.
      because: The two bounds fence the zeros in. The candidate list ±1, ±2, ±3, ±4, ±6, ±8, ±12, ±24 shrinks to −2, −1, 1, 2, 3, 4 and 6.
    a: |-
      Lower bound: −2
      Upper bound: 6
    check: 'The remainders already show the zeros: the rows for 3, 4 and −2 end in 0, so f(x) = (x + 2)(x − 3)(x − 4). The zeros −2, 3 and 4 all lie from −2 to 6. A bound may itself be a zero, as −2 is here. Larger numbers such as 7 are upper bounds too; 6 is the first whole number that passes the test.'
    hints:
    - Look at every bottom-row entry, including the remainder. The upper test wants no negative entry. The lower test wants alternating signs.
    asks: Find whole-number bounds for the real zeros.
    plan: Test integers outward from zero; look for nonnegative or alternating bottom rows.
    visual:
      kind: number_line
      params:
        lo: -2
        hi: 6
        lo_closed: true
        hi_closed: true
        marks:
        - - -2
          - −2
        - - 3
          - "3"
        - - 4
          - "4"
        notation: true
      caption: The zeros −2, 3 and 4 lie inside the proven bounds −2 and 6.
  counter:
  - wrong: A row with mixed signs proves the tested number is not an upper bound.
    why: For x² − 2x + 2, the row at c = 1 is 1, −1, 1, so the upper test fails. But (x − 1)² + 1 has no real zeros at all, so none lies above 1.
    right: A row that passes proves a bound. A row that fails proves nothing; test the next number.
  tips:
  - 'Trick: once a bound passes, stop testing candidates beyond it. A failed bound test does not rule a number out.'
  strategy:
    title: 'What it asks: Find whole-number bounds for the real zeros.'
    steps:
    - Make the leading coefficient positive by multiplying by negative one if needed.
    - Use every coefficient, including missing-power zeros, in synthetic division.
    - Try positive integers in order. Stop when the entire bottom row is nonnegative.
    - Try negative integers from negative one downward. Stop when the bottom row alternates signs; a zero may take either sign.
    - Report the first passing value on each side. Include the remainder in each test.
```

## Common mistakes

```quarry-counter
- wrong: For 2x³ + 3x² − 8x + 3, writing factors of 2 over factors of 3 and getting ±1, ±2, ±[[1|3]], ±[[2|3]].
  why: The fraction is upside down. The real zeros −3 and [[1|2]] are missing from that list, so a search through it would never find them.
  right: 'Constant over leading: factors of 3 over factors of 2, which gives ±1, ±3, ±[[1|2]], ±[[3|2]].'
- wrong: 'Reading the list as the answer: saying the zeros of 2x³ + 3x² − 8x + 3 are ±1, ±3, ±[[1|2]], ±[[3|2]].'
  why: The theorem says where a rational zero could be, not where one is. f(3) = 54 + 27 − 24 + 3 = 60, so 3 is on the list and is not a zero.
  right: The list holds candidates only. A candidate c becomes a zero only after you plug it in and get f(c) = 0.
- wrong: Believing every zero must be on the list. For f(x) = x² − 2 the candidates are ±1 and ±2, so someone concludes that f has no zeros when none of them works.
  why: f(1) = −1, f(−1) = −1, f(2) = 2 and f(−2) = 2, so no candidate is a zero. But (√{2})² − 2 = 2 − 2 = 0. The zeros are √{2} and −√{2}, which cannot be written as fractions. The theorem is silent about zeros that are not rational.
  right: If no candidate works, the polynomial has no rational zeros. It may still have zeros of another kind.
- wrong: 'Using the theorem on f(x) = x² − [[5|2]]x + 1 as it stands: leading coefficient 1, constant term 1, so the only candidates are ±1.'
  why: The coefficient −[[5|2]] is not an integer, so the theorem does not apply yet. f(1) = −[[1|2]] and f(−1) = [[9|2]], so neither candidate works, and the real zeros 2 and [[1|2]] are missed.
  right: 'Multiply the whole polynomial by 2 first: 2x² − 5x + 2. Multiplying by 2 does not move the zeros, because 2 × 0 is still 0. Now the candidates are ±1, ±2, ±[[1|2]], and 2(2)² − 5(2) + 2 = 0 and 2([[1|4]]) − [[5|2]] + 2 = 0.'
- wrong: Listing only the positive values 1, 2, 3, 6 for f(x) = x³ − 4x² + x + 6.
  why: Half the list is missing. f(−1) = −1 − 4 − 1 + 6 = 0, so −1 is a zero, and it is not among the positive values.
  right: 'Every candidate gets both signs: ±1, ±2, ±3, ±6.'
```

## Tips

- Memory cue: Constant over Leading. C comes before L in the alphabet, and the top is written before the bottom.
- Second cue: last over first, both signs. The last number of the polynomial goes on top.
- Count check: tops × bottoms, minus the repeats, times 2. If your count does not match your list, a fraction or a sign is missing.
- When the leading coefficient is 1 or −1, every bottom is 1, so every rational zero is an integer and is a factor of the constant term.
- The middle coefficients never enter the list. 2x³ + 3x² − 8x + 3 and 2x³ − 50x² + 7x + 3 have exactly the same candidates.
- Size check: no candidate can be larger in size than the constant term with its sign ignored. A bigger number on your list signals a mistake.
- A minus sign on the constant term or the leading coefficient changes nothing, because the ± already covers both signs. List positive factors only, then attach ±.

## Reminders

```quarry-remind
- skill: Zero of a function
  text: A zero is an input that makes the output 0. For f(x) = x − 4, the zero is 4 because f(4) = 4 − 4 = 0.
- skill: Integer and rational number
  text: 'Integers are the whole numbers and their negatives: −2, −1, 0, 1, 2 and so on. A rational number is any number that can be written as an integer over a nonzero integer: 3 = [[3|1]] and −0.5 = −[[1|2]] are rational, and √{2} is not.'
- skill: Leading coefficient and constant term
  text: In 2x³ + 3x² − 8x + 3 the leading coefficient is 2, the number in front of the highest power, and the constant term is 3, the number with no x.
- skill: Factors of a whole number
  text: A factor divides the number with nothing left over. The positive factors of 6 are 1, 2, 3 and 6, because 6 = 1 × 6 = 2 × 3.
- skill: Reducing a fraction
  text: 'Divide the top and the bottom by the same number: [[2|4]] = [[1|2]] and [[6|2]] = 3.'
- skill: Powers of a fraction
  text: 'Raise the top and the bottom separately: ([[1|2]])³ = [[1|8]], so 2 × [[1|8]] = [[2|8]] = [[1|4]].'
- skill: The Remainder Theorem
  text: f(c) equals the remainder when f(x) is divided by x − c. Plugging c in and running synthetic division with c give the same number.
- skill: Factoring out a common x
  text: 'When every term has an x, pull one x out front: 3x³ + 5x² − 2x = x(3x² + 5x − 2). Multiply back to check.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: leading coefficient 1'
  q: 'List the possible rational zeros of f(x) = x³ − 4x² + x + 6. In plain words: write every whole number or fraction that could make f(x) equal 0.'
  steps:
  - do: 'Find the constant term: 6. Its positive factors are 1, 2, 3 and 6.'
    because: These are the possible tops. 6 = 1 × 6 = 2 × 3, and no other positive whole number divides 6 evenly.
  - do: Find the leading coefficient. No number is written in front of x³, so it is 1. Its only positive factor is 1.
    because: x³ means 1x³. The possible bottoms are the factors of 1, and there is only one.
  - do: 'Put each top over 1: [[1|1]] = 1, [[2|1]] = 2, [[3|1]] = 3, [[6|1]] = 6.'
    because: Dividing by 1 changes nothing, so the candidates are the factors of 6 themselves.
  - do: 'Attach both signs: ±1, ±2, ±3, ±6.'
    because: A zero can be negative, so every candidate comes with its opposite.
  a: |-
    ±1, ±2, ±3, ±6
    8 candidates, all integers.
  check: 'Count: 4 tops × 1 bottom = 4, doubled for the signs is 8. Then plug in: f(−1) = −1 − 4 − 1 + 6 = 0, f(2) = 8 − 16 + 2 + 6 = 0 and f(3) = 27 − 36 + 3 + 6 = 0. The zeros −1, 2 and 3 are all on the list.'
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
        - −2
      - - -1
        - −1
      - - 1
        - "1"
      - - 2
        - "2"
      - - 3
        - "3"
      - - 6
        - "6"
    caption: With a leading coefficient of 1, every candidate lands on a whole number.
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/rung-1-leading-coefficient-1
  asks: List every possible rational zero.
  plan: Put constant factors over leading factors, reduce, remove repeats, and use both signs.
- title: 'Rung 2: a leading coefficient that is not 1'
  q: 'List the possible rational zeros of f(x) = 3x³ − 5x² + 4x − 2. In plain words: write every whole number or fraction that could make f(x) equal 0.'
  steps:
  - do: 'Find the constant term: −2. Ignore the minus sign and list the positive factors of 2: 1 and 2.'
    because: The ± at the end covers both signs, so the sign of the constant term does not change the list.
  - do: 'Find the leading coefficient: 3. Its positive factors are 1 and 3.'
    because: These are the possible bottoms. 3 = 1 × 3 and nothing else divides 3 evenly.
  - do: 'Write each top over each bottom. Over 1: [[1|1]] = 1 and [[2|1]] = 2. Over 3: [[1|3]] and [[2|3]].'
    because: "2 tops × 2 bottoms = 4 fractions. One row for each bottom keeps the work in order."
  - do: Look for fractions that reduce or repeat. [[1|3]] and [[2|3]] are in lowest terms, and no value appears twice.
    because: "3 does not divide 1 or 2, so nothing reduces."
  - do: 'Attach both signs: ±1, ±2, ±[[1|3]], ±[[2|3]].'
    because: Each candidate could be positive or negative.
  a: |-
    ±1, ±2, ±[[1|3]], ±[[2|3]]
    8 candidates.
  check: 'Count: 2 tops × 2 bottoms = 4, no repeats, doubled is 8. Then plug in: f(1) = 3 − 5 + 4 − 2 = 0, so 1 is a zero and it is on the list. Also f(2) = 24 − 20 + 8 − 2 = 10, so 2 is on the list without being a zero.'
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/rung-2-a-leading-coefficient-that-is-not-1
  asks: List every possible rational zero.
  plan: Put constant factors over leading factors, reduce, remove repeats, and use both signs.
- title: 'Rung 3: fractions that repeat'
  q: 'List the possible rational zeros of f(x) = 2x³ + x² − 13x + 6. In plain words: write every whole number or fraction that could make f(x) equal 0, each one once.'
  steps:
  - do: 'Find the constant term: 6. Positive factors: 1, 2, 3, 6.'
    because: These are the possible tops.
  - do: 'Find the leading coefficient: 2. Positive factors: 1, 2.'
    because: These are the possible bottoms.
  - do: 'Row for bottom 1: [[1|1]] = 1, [[2|1]] = 2, [[3|1]] = 3, [[6|1]] = 6.'
    because: Every top over 1 is the top itself.
  - do: 'Row for bottom 2: [[1|2]], [[2|2]] = 1, [[3|2]], [[6|2]] = 3.'
    because: Reduce each fraction so repeats are visible. 2 divides 2 and 6, so those two fractions turn into whole numbers.
  - do: 'Cross out the repeats. The values 1 and 3 from the second row are already in the first row. What is left: 1, 2, 3, 6, [[1|2]], [[3|2]].'
    because: A candidate only needs to be listed once. Listing it twice would mean testing it twice.
  - do: 'Attach both signs: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]].'
    because: Each candidate could be positive or negative.
  a: |-
    ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]]
    12 candidates.
  check: 'Count: 4 tops × 2 bottoms = 8 fractions, minus 2 repeats leaves 6, doubled is 12. Then plug in: f(2) = 16 + 4 − 26 + 6 = 0, f(−3) = −54 + 9 + 39 + 6 = 0 and f([[1|2]]) = [[1|4]] + [[1|4]] − [[13|2]] + 6 = 0. The zeros 2, −3 and [[1|2]] are all on the list.'
  visual:
    kind: note
    params:
      lines:
      - 'tops p: 1, 2, 3, 6'
      - 'bottoms q: 1, 2'
      - 'over 1: 1, 2, 3, 6'
      - 'over 2: [[1|2]], 1, [[3|2]], 3'
      - 'repeats crossed out: 1 and 3'
      - 'list: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]]'
    caption: The second row repeats 1 and 3 from the first row, so 8 fractions shrink to 6 different values.
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/rung-3-fractions-that-repeat
  asks: List every possible rational zero.
  plan: Put constant factors over leading factors, reduce, remove repeats, and use both signs.
- title: 'Rung 4: three bottoms and four repeats'
  q: 'List the possible rational zeros of f(x) = 4x³ − 12x² + 5x + 6. In plain words: write every whole number or fraction that could make f(x) equal 0, each one once.'
  steps:
  - do: 'Find the constant term: 6. Positive factors: 1, 2, 3, 6.'
    because: These are the possible tops.
  - do: 'Find the leading coefficient: 4. Positive factors: 1, 2, 4.'
    because: These are the possible bottoms. 4 = 1 × 4 = 2 × 2. The number 3 does not divide 4 evenly, so it is not a factor.
  - do: 'Row for bottom 1: 1, 2, 3, 6.'
    because: Every top over 1 is the top itself.
  - do: 'Row for bottom 2: [[1|2]], [[2|2]] = 1, [[3|2]], [[6|2]] = 3.'
    because: Reduce as you go. The values 1 and 3 repeat the first row.
  - do: 'Row for bottom 4: [[1|4]], [[2|4]] = [[1|2]], [[3|4]], [[6|4]] = [[3|2]].'
    because: Divide top and bottom by 2 where you can. The values [[1|2]] and [[3|2]] repeat the second row.
  - do: 'Cross out the four repeats. What is left: 1, 2, 3, 6, [[1|2]], [[3|2]], [[1|4]], [[3|4]].'
    because: Each value is listed once.
  - do: 'Attach both signs: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]], ±[[1|4]], ±[[3|4]].'
    because: Each candidate could be positive or negative.
  a: |-
    ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]], ±[[1|4]], ±[[3|4]]
    16 candidates.
  check: 'Count: 4 tops × 3 bottoms = 12 fractions, minus 4 repeats leaves 8, doubled is 16. Then plug in: f(2) = 32 − 48 + 10 + 6 = 0. f([[3|2]]) = [[27|2]] − 27 + [[15|2]] + 6 = 21 − 27 + 6 = 0. f(−[[1|2]]) = −[[1|2]] − 3 − [[5|2]] + 6 = 0. The zeros 2, [[3|2]] and −[[1|2]] are all on the list.'
  visual:
    kind: note
    params:
      lines:
      - 'tops p: 1, 2, 3, 6'
      - 'bottoms q: 1, 2, 4'
      - 'over 1: 1, 2, 3, 6'
      - 'over 2: [[1|2]], 1, [[3|2]], 3'
      - 'over 4: [[1|4]], [[1|2]], [[3|4]], [[3|2]]'
      - 'new values in each row: 4, then 2, then 2'
    caption: Each new row only adds the values that did not reduce to something already listed.
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/rung-4-three-bottoms-and-four-repeats
  asks: List every possible rational zero.
  plan: Put constant factors over leading factors, reduce, remove repeats, and use both signs.
- title: 'Rung 5: a negative leading coefficient and a missing term'
  q: 'List the possible rational zeros of f(x) = −2x³ + 13x − 15. In plain words: write every whole number or fraction that could make f(x) equal 0. Notice that there is no x² term and that the first number is negative.'
  steps:
  - do: 'Confirm the order: the powers are 3, then 1, then the constant. The x² term is missing, which means its coefficient is 0.'
    because: The theorem uses only the first and last coefficients. A missing middle term changes nothing in the list.
  - do: 'Find the constant term: −15. Ignore the sign and list the positive factors of 15: 1, 3, 5, 15.'
    because: "15 = 1 × 15 = 3 × 5. The ± at the end covers the sign."
  - do: 'Find the leading coefficient: −2. Ignore the sign and list the positive factors of 2: 1, 2.'
    because: The sign of the bottom is also covered by the ± at the end.
  - do: 'Row for bottom 1: 1, 3, 5, 15. Row for bottom 2: [[1|2]], [[3|2]], [[5|2]], [[15|2]].'
    because: "4 tops × 2 bottoms = 8 fractions."
  - do: Look for repeats. Every top is odd, so 2 divides none of them. Nothing reduces and nothing repeats.
    because: A fraction over 2 only reduces when its top is even.
  - do: 'Attach both signs: ±1, ±3, ±5, ±15, ±[[1|2]], ±[[3|2]], ±[[5|2]], ±[[15|2]].'
    because: Each candidate could be positive or negative.
  a: |-
    ±1, ±3, ±5, ±15, ±[[1|2]], ±[[3|2]], ±[[5|2]], ±[[15|2]]
    16 candidates.
  check: 'Count: 4 tops × 2 bottoms = 8, no repeats, doubled is 16. Then plug in −3: f(−3) = −2(−27) + 13(−3) − 15 = 54 − 39 − 15 = 0. So −3 is a zero and it is on the list. The largest candidate, 15, is no bigger than the constant term with its sign ignored, as the size check requires.'
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/rung-5-a-negative-leading-coefficient-and-a-missing-term
  asks: List every possible rational zero.
  plan: Put constant factors over leading factors, reduce, remove repeats, and use both signs.
- title: 'Rung 6: the constant term is 0'
  q: 'List the possible rational zeros of f(x) = 3x³ + 5x² − 2x. In plain words: write every whole number or fraction that could make f(x) equal 0. Notice that no term is a plain number.'
  steps:
  - do: Read the constant term. There is no term without x, so the constant term is 0. The theorem cannot be used yet.
    because: Every nonzero integer divides 0, so the factors of 0 are not a short list. The theorem requires a nonzero constant term.
  - do: 'Plug in 0: f(0) = 0 + 0 − 0 = 0. So 0 is a zero for certain.'
    because: When every term contains x, the input 0 wipes out every term.
  - do: 'Factor out the x that every term shares: f(x) = x(3x² + 5x − 2).'
    because: A product is 0 only when one of its pieces is 0. The piece x gives the zero 0. Any other zero must make 3x² + 5x − 2 equal 0.
  - do: 'Use the theorem on g(x) = 3x² + 5x − 2. Constant term −2: tops 1, 2. Leading coefficient 3: bottoms 1, 3.'
    because: g has integer coefficients and a nonzero constant term, so the theorem applies to it.
  - do: 'Write the fractions: 1, 2, [[1|3]], [[2|3]]. Nothing reduces and nothing repeats.'
    because: "3 does not divide 1 or 2."
  - do: 'Attach both signs: ±1, ±2, ±[[1|3]], ±[[2|3]].'
    because: Each candidate could be positive or negative.
  a: "0 is a zero for certain.\nThe other possible rational zeros: ±1, ±2, ±[[1|3]], ±[[2|3]]."
  check: 'Count for g: 2 tops × 2 bottoms = 4, doubled is 8. Then plug into the original f: f(−2) = 3(−8) + 5(4) − 2(−2) = −24 + 20 + 4 = 0, and f([[1|3]]) = [[1|9]] + [[5|9]] − [[6|9]] = 0. The zeros −2 and [[1|3]] are both on the list, and f(0) = 0 confirms the zero that came from the factored x.'
  id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/rung-6-the-constant-term-is-0
  asks: List every possible rational zero.
  plan: Factor out x to record the zero 0, then put constant factors over leading factors for what is left, with both signs.
- id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/bounds-first
  title: 'Practice: check two given bounds'
  q: Use synthetic division to prove that every real zero of f(x) = x³ − 2x² − 13x − 10 lies between −3 and 6, inclusive.
  steps:
  - do: The leading coefficient is positive. Write every coefficient, inserting 0 for any missing power.
    because: The bounds test is stated with a positive leading coefficient. If it were negative, first multiply the polynomial by −1; its zeros would be unchanged.
  - do: 'Divide synthetically with c = 6: bottom row 1, 4, 11, 56.'
    because: Include the remainder in the sign test. Every entry is nonnegative.
  - do: "6 is an upper bound: no real zero is greater than 6."
    because: For x > c > 0, the quotient has nonnegative coefficients and positive leading coefficient. In f(x) = (x − c)q(x) + r, the product is positive and r ≥ 0.
  - do: 'Divide with c = −3: bottom row 1, −5, 2, −16.'
    because: The entries alternate positive and negative, including the remainder.
  - do: '−3 is a lower bound: no real zero is less than −3.'
    because: Alternating signs at a negative input become the upper-bound test after reflecting x to −x and making the leading coefficient positive.
  a: |-
    Lower bound: −3
    Upper bound: 6
  check: A separate factorization gives real zeros −2, −1, 5. Each is inside [−3, 6]. The bounds need not themselves be zeros.
  hints:
  - Inspect every bottom-row entry, including the remainder. The upper and lower tests use different sign patterns.
  asks: Check whether two numbers give bounds.
  plan: Make both division rows and apply the upper and lower sign tests.
- id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/ladder/bounds-nonmonic
  title: 'Practice: find bounds with leading coefficient 2'
  q: Find an upper bound and a lower bound for the real zeros of f(x) = 2x³ − 7x² − 7x + 12. Test whole numbers in order with synthetic division, and give the first one that passes on each side.
  steps:
  - do: The leading coefficient 2 is positive, so the test applies. The coefficients are 2, −7, −7, 12.
    because: The bounds test needs a positive leading coefficient. If it were negative, multiply the polynomial by −1 first; its zeros stay the same.
  - do: 'Upper bound: test c = 1, 2, 3 and 4. The bottom rows are 2, −5, −12, 0; then 2, −3, −13, −14; then 2, −1, −10, −18; then 2, 1, −3, 0.'
    because: Each of these rows has a negative entry, so none passes the upper test. A failed test proves nothing, so keep going.
  - do: Test c = 5. Bring down 2. Then −7 + 5(2) = 3. Then −7 + 5(3) = 8. Then 12 + 5(8) = 52. The bottom row is 2, 3, 8, 52.
    because: 'Each entry is the coefficient above it plus 5 times the entry to its left. No entry is negative, so 5 is an upper bound: no real zero is greater than 5.'
  - do: 'Lower bound: test c = −1. The bottom row is 2, −9, 2, 10.'
    because: The signs run +, −, +, +. The last two are the same, so the signs do not alternate and −1 does not pass.
  - do: Test c = −2. Bring down 2. Then −7 + (−2)(2) = −11. Then −7 + (−2)(−11) = 15. Then 12 + (−2)(15) = −18. The bottom row is 2, −11, 15, −18.
    because: 'The signs run +, −, +, −. They alternate, so −2 is a lower bound: no real zero is less than −2.'
  - do: Every real zero lies from −2 to 5.
    because: The two bounds fence the zeros in, so only candidates from −2 to 5 need testing.
  a: |-
    Lower bound: −2
    Upper bound: 5
  check: The rows for 1 and 4 end in 0, so 1 and 4 are zeros. The row for 1 leaves 2x² − 5x − 12 = (2x + 3)(x − 4), so the zeros are −[[3|2]], 1 and 4. All three lie from −2 to 5.
  hints:
  - Look at every bottom-row entry, including the remainder. The upper test wants no negative entry. The lower test wants alternating signs.
  asks: Find whole-number bounds for the real zeros.
  plan: Test integers outward from zero; look for nonnegative or alternating bottom rows.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/flash/in-the-rational-zero-theorem-which
  q: In the Rational Zero Theorem, which number's factors go on top of the fraction and which go on the bottom?
  a: |-
    Top: factors of the constant term, the last number, with no x.
    Bottom: factors of the leading coefficient, the number in front of the highest power of x.
    Say **constant over leading** before you write the first fraction.
- id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/flash/think-of-the-doorman-with-his
  q: Think of the doorman with his guest list. Is every value on the list of possible rational zeros a zero of the polynomial?
  a: |-
    No. The list says who may come in, not who will come.
    Every rational zero is on the list, but a value on the list does not have to be a zero.
- id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/flash/what-two-things-must-be-true
  q: What two things must be true of the polynomial before you write the list of possible rational zeros?
  a: |-
    Every coefficient is an integer.
    The constant term is not 0.
    Also write the powers in descending order first, so you read the right first and last numbers.
- id: college-algebra/zeros-of-polynomial-functions/the-rational-zero-theorem/flash/list-the-possible-rational-zeros-of
  q: List the possible rational zeros of 2x³ − 5x + 6.
  a: |-
    Tops, the factors of 6: 1, 2, 3, 6.
    Bottoms, the factors of 2: 1, 2.
    Over 1: 1, 2, 3, 6. Over 2: [[1|2]], 1, [[3|2]], 3. Cross out the repeated 1 and 3.
    List: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]].
    Count check: 4 × 2 = 8, minus 2 repeats is 6, times 2 for the signs is 12.
```

## What to keep

- Test tasks: list all rational candidates without repeats, handle a zero constant term, and find upper and lower bounds with synthetic division.
