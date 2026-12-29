---
id: "2f9bc755-10a2-561d-8737-3ec74513402d"
slug: descartes-rule-of-signs
title: Descartes' Rule of Signs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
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
    claim: Descartes' Rule of Signs for the positive and the negative real zeros.
---

# Descartes' Rule of Signs

## In plain words

**The big picture:** Use coefficient signs to limit the possible positive and negative zero counts. The counts include repeats and can differ from the number of sign changes. Earlier lessons found zeros and built polynomials; use this rule to guide and check those searches.

Read a polynomial’s coefficient signs like deposits and withdrawals. When x is positive, terms with the same sign cannot cancel. Sign changes limit how many positive zeros there can be. Apply the same rule to f of negative x to count possible negative zeros. The rule gives counts to investigate.

## Picture

```quarry-visual
kind: number_line
params:
  pieces:
  - - null
    - 0
    - false
    - false
  - - 0
    - null
    - false
    - false
  notation: false
  marks:
  - - -1
    - −1
  - - 2
    - "2"
  - - 3
    - "3"
caption: 'Notice the split at 0: the zeros 2 and 3 of x³ − 4x² + x + 6 sit on the positive side, where f(x) allowed 2 or 0, and −1 sits on the negative side, where f(−x) allowed exactly 1.'
```

![A number line with the intervals (−∞, 0) and (0, ∞) marked, and a tick at −1, 2 and 3.](./assets/diagrams/descartes-rule-of-signs-picture-1.svg)

## Why it works

When x is positive, every power of x is positive, so each term carries the sign of its coefficient. If all the signs match, the terms pile up in one direction and can never cancel to 0, so there is no positive zero. Canceling needs a switch between plus and minus, and each positive zero uses up at least one switch. The count can fall short only by 2, 4, and so on, because the sign changes and the positive zeros are always both odd or both even. Swapping x for −x flips the graph left to right, so the negative zeros of f(x) become the positive zeros of f(−x).

## The rule

**Descartes' Rule of Signs.** Let f(x) be a polynomial with real coefficients, written from the highest power down, with missing terms skipped. (1) The number of positive real zeros equals the number of sign changes in f(x), or is less than that by an even number. (2) The number of negative real zeros equals the number of sign changes in f(−x), or is less than that by an even number. [src:openstax] Zeros are counted with multiplicity, and a zero at x = 0 belongs to neither group.

## How to do it

1. For f(x) = x³ − 4x² + x + 6, keep the terms in descending powers, as Descartes’ Rule of Signs requires. The constant 6 is nonzero, so 0 is not a zero to count separately.
2. Read the signs +, −, +, +. There are 2 changes between neighbors. Descartes’ rule gives 2 or 0 positive real zeros, counting repeats, because the count can drop by an even number.
3. Substitute −x for x to study negative zeros. The rule for powers of a negative flips only odd-power terms: f(−x) = −x³ − 4x² − x + 6. The even-power term and constant keep their signs.
4. Read −, −, −, +: one change. Apply Descartes’ rule to f(−x), giving exactly 1 negative real zero. Subtracting 2 would give a negative count, which is impossible.
5. Use the Fundamental Theorem’s degree count of 3. The possibilities are 2 positive, 1 negative, 0 nonreal; or 0 positive, 1 negative, 2 nonreal. The complex conjugate pairs rule requires an even nonreal count.
6. Check against the worked example’s factorization f(x) = (x + 1)(x² − 5x + 6) = (x + 1)(x − 2)(x − 3). The Factor Theorem gives zeros −1, 2 and 3: one negative and two positive, matching the first possibility. This separate check finds the actual count; the sign rule alone gave the possibilities.

## Table

```quarry-table
head:
- Possible positive real zeros of x³ − 4x² + x + 6
- Possible negative real zeros
- Possible nonreal zeros
- Total (the degree)
rows:
- - "2"
  - "1"
  - "0"
  - "3"
- - "0"
  - "1"
  - "2"
  - "3"
```

## Worked example

```quarry-example
title: Counting the possible positive and negative zeros of a cubic
q: 'Use Descartes'' Rule of Signs on f(x) = x³ − 4x² + x + 6. In plain words: without solving anything, say how many zeros could sit to the right of 0 and how many could sit to the left of 0.'
steps:
- do: 'Check the order: the powers run 3, 2, 1, then the constant.'
  because: The rule reads the signs in order of the powers. Here the order is already right and no term is missing.
- do: 'Write the sign of each term: +x³, −4x², +x, +6 gives the row + − + +.'
  because: Only the signs matter. The sizes 1, 4, 1 and 6 play no part in the count. The first term has no sign written, so it is +.
- do: 'Count the changes, one neighbor pair at a time: + to − is change 1, − to + is change 2, + to + is no change. Total: 2 sign changes.'
  because: A sign change is a place where two terms side by side have opposite signs.
- do: 'Positive real zeros: 2 or 0.'
  because: Descartes' Rule of Signs says the count is the number of sign changes, or less by an even number. 2 − 2 = 0, and a count cannot go below 0, so the list stops there.
- do: 'Build f(−x). Flip the sign of the odd power terms x³ and x, and keep −4x² and +6: f(−x) = −x³ − 4x² − x + 6.'
  because: (−x)³ = −x³ and (−x) = −x, so those two terms flip. (−x)² = x², so the x² term keeps its sign. The constant has no x in it, so it cannot change.
- do: 'Write the signs of f(−x): − − − +. Count: − to − is no change, − to − is no change, − to + is change 1. Total: 1 sign change.'
  because: The same left to right reading, done on f(−x), reports on the left side of 0.
- do: 'Negative real zeros: exactly 1.'
  because: The options are 1, then 1 − 2 = −1. A count cannot be negative, so 1 is the only option. One sign change always means exactly one zero on that side.
- do: List the full picture. The degree is 3, so there are 3 zeros in all. Either 2 positive + 1 negative + 0 nonreal, or 0 positive + 1 negative + 2 nonreal.
  because: The Fundamental Theorem of Algebra gives 3 zeros counted with multiplicity, and nonreal zeros come as a complex conjugate pair, so the leftover count must be 0 or 2. The table in this lesson shows both rows.
a: |-
  Positive real zeros: 2 or 0
  Negative real zeros: exactly 1
  The three zeros are either 2 positive and 1 negative, or 1 negative and 2 nonreal.
check: 'Find the zeros a second way and compare. The rule promises one negative zero, so test the negative candidates from the Rational Zero Theorem first. Synthetic division by x + 1 (so c = −1) on the coefficients 1, −4, 1, 6: bring down 1; −4 + (−1) = −5; 1 + 5 = 6; 6 + (−6) = 0. The remainder is 0, so −1 is a zero and the quotient is x² − 5x + 6. Setting x² − 5x + 6 = 0 finds the two zeros that are left: x = [[5 ± √{25 − 24}|2]] = [[5 ± 1|2]], so x = 3 or x = 2. The zeros are −1, 2 and 3: two positive and one negative. That is the first row of the table, so the counts agree.'
visual:
  kind: note
  params:
    lines:
    - f(x) = x³ − 4x² + x + 6
    - 'signs: +  −  +  +'
    - 'changes: + to − (1), − to + (2)'
    - 'positive real zeros: 2 or 0'
    - f(−x) = −x³ − 4x² − x + 6
    - 'signs: −  −  −  +'
    - 'changes: − to + (1)'
    - 'negative real zeros: exactly 1'
  caption: Notice that each row of signs is read left to right, and every switch between + and − counts once.
id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/example
asks: List possible positive and negative zero counts.
plan: Count sign changes before and after replacing x with negative x; list options two apart.
```

## The trap

Wrong: call the sign-change count exact. Right: list that count, then 2 less, then 4 less, stopping at 0 or 1.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the number line and stand at 0. Everything to your right is positive, everything to your left is negative. The row of signs of f(x) is a report about the right side only: it caps how many zeros can sit there. The row of signs of f(−x) is the report about the left side. The point 0 belongs to neither report.'
  visual:
    kind: number_line
    params:
      lo: 0
      hi: null
      lo_closed: false
    caption: 'Notice that the shaded part starts after 0: this is the only stretch of the line that the signs of f(x) speak about.'
- label: As a story
  text: Take x positive, write the terms from the highest power down, and read them like lines on a bank statement, with + for money in and − for money out. If every line is money in, the balance never returns to zero. Each time the statement switches between money in and money out, the balance gets one chance to pass through zero. It may waste chances, but it can never have more zero moments than switches.
- label: With small numbers
  text: 'f(x) = x − 3 has signs + −, one sign change, and one positive zero: 3. f(x) = x + 3 has signs + +, no sign change, and no positive zero. Its f(−x) is −x + 3, with signs − +, one sign change, and so one negative zero: −3. Multiply two positive zero factors, (x − 1)(x − 2) = x² − 3x + 2, and the signs + − + show two sign changes for the two positive zeros 1 and 2.'
- label: Why zero changes means zero zeros
  text: 'Take f(x) = x³ + 4x² + 5x + 2, where every sign is +. Put in any positive x, say x = 2: 8 + 16 + 10 + 2 = 36. Every piece is positive, so the total is positive. Try x = 1: 1 + 4 + 5 + 2 = 12. No positive input can ever give 0, because there is nothing negative to cancel against.'
- label: Why the count drops by 2, never by 1
  text: If the constant term is 0, factor out the power of x first. Then look at the two ends of the right side. At x = 0 the value of f is the constant term. Far to the right, the value has the sign of the leading term. If those two signs differ, the graph starts on one side of the x-axis and ends on the other, so it has an odd number of positive zeros counted with multiplicity (a double zero touches the axis without crossing and counts as two). The row of signs also starts and ends on different signs, so it switches an odd number of times. If the two signs match, both counts are even. Odd minus odd and even minus even are both even. The rule's bound says the gap is never negative, so it is 0, 2, 4, and so on.
```

## Ways to say and write it

```quarry-forms
words: 'Say: day-KART''s rule of signs. Out loud: the number of positive real zeros is the number of sign changes, or that number minus 2, or minus 4, and so on.'
sentence: The number of positive real zeros of f equals the number of sign changes in f(x) or is less than it by an even number, and the number of negative real zeros does the same with f(−x).
math:
- 'P = number of sign changes in f(x): positive real zeros = P, P − 2, P − 4, ... (never below 0)'
- 'N = number of sign changes in f(−x): negative real zeros = N, N − 2, N − 4, ... (never below 0)'
- positive + negative + nonreal = degree, when the constant term is not 0
- the row + − + + has 2 sign changes
analogy: 'A bank statement: the balance can return to zero only if the list switches between deposits and withdrawals, and it can do so at most once per switch.'
visual:
  kind: note
  params:
    lines:
    - +  −  +  +
    - '+ to −: change 1'
    - '− to +: change 2'
    - '+ to +: no change'
    - "2 sign changes: 2 or 0 positive real zeros"
  caption: Notice that a sign change is counted between neighbors only, and a pair of matching signs adds nothing.
```

## Strategy

```quarry-strategy
title: 'What it asks: List possible positive and negative zero counts.'
steps:
- Write terms in descending powers. Factor out any power of x first and count its zero separately.
- Skip zero coefficients and count sign changes in f(x).
- List that count, then subtract two repeatedly without going below zero.
- Form f of negative x by reversing only odd-power terms. Repeat the count.
- Subtract each positive and negative count from the remaining degree to count nonreal zeros.
- Report possibilities; solving or other evidence decides the actual counts.
flow:
- ask: Is an actual count required?
  "yes": Solve or use exact factors to confirm what the graph shows.
  "no": Report every count obtained by subtracting two.
```

## Going further

```quarry-parts
- title: Confirming the count on a graph
  plain: Descartes’ rule gives a menu of counts. The graph helps choose which count occurs. Think of the sign count as a maximum number of seats; the intercepts tell you which seats are occupied. Count multiplicity separately from distinct intercepts.
  facts:
  - First list the possible counts. Then locate zeros exactly, mark the y-intercept, and use the leading term for the ends.
  - Odd multiplicity crosses the axis. Even multiplicity touches and turns. Count a repeated zero as many times as its multiplicity.
  - A graph window alone cannot prove every zero has been found. Use factorization or an algebraic bound to finish the check.
  visual:
    kind: note
    params:
      lines:
      - Signs + − + → 2 or 0 positive
      - f(−x) = f(x) → 2 or 0 negative
      - Find the exact intercepts; sketch the curve
      - Count repeated zeros by multiplicity
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/parts/confirming-the-count-on-a-graph/example
    title: Choose the actual count from the graph
    q: For f(x) = x^{4} − 13x² + 36, use Descartes’ rule to list the possible positive and negative zero counts. Sketch the graph to select the actual counts, with multiplicity.
    steps:
    - do: 'The nonzero coefficient signs are +, −, +: two changes.'
      because: Missing odd powers contribute no signs. Positive zeros can number 2 or 0.
    - do: Every power is even, so f(−x) = f(x). Negative zeros can also number 2 or 0.
      because: An even power removes the negative input sign. Both sides have the same sign-change count.
    - do: The factorization (x² − 4)(x² − 9) gives the four real zeros −3, −2, 2, 3.
      because: Algebra fixes the exact intercepts. A coarse graph can hide two close roots or a touching root.
    - do: Plot the sample dots, then draw a smooth curve. Both ends rise. The graph mirrors across the y-axis.
      because: The leading term x⁴ is positive far in either direction, and f(−x) = f(x) gives the symmetry.
    - do: The actual counts are 2 positive and 2 negative.
      because: Count each real zero with its multiplicity. A touching zero can count twice while making only one intercept.
    a: |-
      Positive real zeros: 2
      Negative real zeros: 2
    check: The four simple linear factors exhaust degree 4. Substitution confirms every plotted intercept.
    hints:
    - The signs give possibilities. Find the exact roots, then use intercepts, symmetry and sample points to draw the graph.
    visual:
      kind: graph
      params:
        fn: line
        m: 0
        c: 0
        xr:
        - -4.3
        - 4.3
        yr:
        - -11.1875
        - 89
        points:
        - - -4
          - 84
          - ""
        - - -3
          - 0
          - ""
        - - -2.5
          - -6.1875
          - ""
        - - -2
          - 0
          - ""
        - - -1
          - 24
          - ""
        - - 0
          - 36
          - ""
        - - 1
          - 24
          - ""
        - - 2
          - 0
          - ""
        - - 2.5
          - -6.1875
          - ""
        - - 3
          - 0
          - ""
        - - 4
          - 84
          - ""
      caption: Sketch the curve through the sample dots; the horizontal line marks y = 0.
    asks: Use algebra and a graph to confirm actual zero counts.
    plan: List possible counts, find exact zeros, and use them to draw and read the graph.
  counter:
  - wrong: Two sign changes proves there are two positive zeros.
    why: For x⁴ − 8x² + 20, the signs change twice, but (x² − 4)² + 4 is always positive.
    right: The choices are 2 or 0. Algebra and the graph select 0 here.
  tips:
  - A graph suggests intercepts. Exact factors confirm zeros and their multiplicities, including touches that are hard to see.
  strategy:
    title: 'What it asks: Use algebra and a graph to confirm actual zero counts.'
    steps:
    - List the possibilities from sign changes in f(x) and f of negative x.
    - Factor or solve to locate the real zeros exactly.
    - Count each root with its multiplicity; check whether the graph crosses or touches there.
    - Use points between the zeros and end behavior to sketch the curve.
    - Compare actual positive and negative counts with the possibilities.
```

## Common mistakes

```quarry-counter
- wrong: f(x) = x² − 2x + 5 has signs + − +, which is 2 sign changes, so it has 2 positive real zeros.
  why: The number of sign changes is the most there can be, not a promise. The quadratic formula gives x = [[2 ± √{4 − 20}|2]] = [[2 ± √{−16}|2]] = 1 ± 2i. Both zeros are nonreal, so there are 0 positive real zeros.
  right: "2 sign changes means 2 or 0 positive real zeros. Here the true count is 0, and the two zeros are the complex conjugate pair 1 + 2i and 1 − 2i."
- wrong: f(x) = x³ − 6x² + 11x − 6 has signs + − + −, which is 3 sign changes, so the positive real zeros number 3, 2, 1 or 0.
  why: The count drops only by an even number. Sign changes and positive zeros are always both odd or both even, so 2 and 0 are impossible when there are 3 sign changes.
  right: "3 or 1 positive real zeros. Here it is 3: f(1) = 1 − 6 + 11 − 6 = 0, f(2) = 8 − 24 + 22 − 6 = 0 and f(3) = 27 − 54 + 33 − 6 = 0."
- wrong: 'To get f(−x) for f(x) = x³ − 4x² + x + 6, flip every sign: −x³ + 4x² − x − 6. Its signs − + − − show 2 changes, so 2 or 0 negative real zeros.'
  why: Flipping every sign gives −f(x), not f(−x). The row of signs for −f(x) has the same switches as f(x), so you counted the positive side twice and never looked at the negative side.
  right: 'Flip only the odd power terms: f(−x) = −x³ − 4x² − x + 6, with signs − − − + and 1 sign change. There is exactly 1 negative real zero, and it is −1.'
- wrong: f(x) = 4 − x² + 3x, read as written, has signs + − +, so it has 2 or 0 positive real zeros.
  why: 'The terms are scrambled: the powers run 0, 2, 1. The rule needs the powers in order, or the neighbors in the row are not true neighbors.'
  right: 'Reorder to −x² + 3x + 4, with signs − + + and 1 sign change: exactly 1 positive real zero. The quadratic formula on x² − 3x − 4 = 0 gives x = [[3 ± √{9 + 16}|2]] = [[3 ± 5|2]], so the zeros are 4 and −1. One is positive, as the rule said.'
- wrong: f(x) = x³ − 4x has 1 sign change, and f(−x) = −x³ + 4x has 1 sign change. That is 1 positive and 1 negative zero, so the third zero must be nonreal.
  why: Nonreal zeros of a real polynomial come as a complex conjugate pair, never one alone. The constant term is 0, so f(0) = 0, and 0 is neither positive nor negative. The rule does not count it.
  right: 'Factor out x first: x³ − 4x = x(x² − 4). The zeros are 0, 2 and −2: one at 0, one positive, one negative, and none nonreal.'
- wrong: f(x) = x³ + 8 has degree 3, so Descartes' Rule of Signs should find 3 zeros. It shows 0 positive and 1 negative, so the rule must have failed.
  why: The rule counts real zeros only. The Fundamental Theorem of Algebra counts all zeros, real and nonreal together.
  right: "0 positive, 1 negative (it is −2, since (−2)³ + 8 = 0), and 3 − 0 − 1 = 2 nonreal zeros. Nothing is missing."
```

## Tips

- Say it day-KART. The final s in the name is silent.
- Memory cue: f(x) speaks for the positive side, f(−x) speaks for the negative side. The minus sign inside the parentheses matches the minus side of the number line.
- Shortcut for f(−x): flip the sign of every term whose power is odd (x, x³, x^{5}). Leave the even powers and the constant alone.
- Zero sign changes means zero zeros on that side. One sign change means exactly one. Only 2 or more sign changes give a list of options.
- Quick check on your count: if the first and last signs in the row match, the number of sign changes is even. If they differ, it is odd.
- Table check: positive + negative + nonreal must equal the degree (after setting aside any zero at 0), and the nonreal count must be even.
- Use the rule early. If f(x) has no sign changes, cross every positive candidate off the Rational Zero Theorem list before testing anything.
- The rule counts with multiplicity. A zero that repeats twice uses up two of the count.

## Reminders

```quarry-remind
- skill: Powers of a negative
  text: 'An even power erases the minus sign, an odd power keeps it: (−2)² = 4 and (−2)³ = −8. In the same way (−x)² = x² and (−x)³ = −x³.'
- skill: The sign belongs to the term after it
  text: In x³ − 4x² + x + 6 the terms are +x³, −4x², +x and +6. A first term with nothing written in front is positive.
- skill: Descending order
  text: 'Write the highest power first and the constant last: 4 − x² + 3x becomes −x² + 3x + 4. Each term carries its own sign with it when it moves.'
- skill: Even numbers
  text: 'The even numbers a count can drop by are 0, 2, 4, 6, and so on. Less by an even number means subtract 2, or 4, or 6: from 5 you get 5, 3 or 1.'
- skill: Counting with multiplicity
  text: 'A repeated zero counts once for each repeat: (x − 1)²(x + 2) has the zeros 1, 1 and −2, which is three zeros.'
- skill: Complex conjugate pair
  text: Nonreal zeros of a polynomial with real coefficients come two at a time, such as 1 + 2i with 1 − 2i. So the number of nonreal zeros is always even.
- skill: Fundamental Theorem of Algebra
  text: A polynomial of degree n has n zeros in the complex numbers, counted with multiplicity. A cubic has 3, a degree 4 polynomial has 4.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a quadratic with every term present'
  q: 'f(x) = x² − 6x + 8. How many positive real zeros and how many negative real zeros can it have? In plain words: count the sign changes in f(x), then in f(−x).'
  steps:
  - do: 'Write the signs of f(x): + − +.'
    because: The terms are +x², −6x and +8.
  - do: 'Count: + to − is change 1, − to + is change 2. Two sign changes, so 2 or 0 positive real zeros.'
    because: 'Descartes'' Rule of Signs: the count is the number of sign changes, or less by an even number, and 2 − 2 = 0.'
  - do: Build f(−x) = x² + 6x + 8.
    because: (−x)² = x², so the x² term keeps its sign. The x term has an odd power, so −6x flips to +6x. The constant stays.
  - do: 'Write the signs of f(−x): + + +. No sign changes, so 0 negative real zeros.'
    because: With no switch there is nothing to count, and 0 cannot drop any lower.
  a: |-
    Positive real zeros: 2 or 0
    Negative real zeros: 0
  check: 'Solve x² − 6x + 8 = 0 with the quadratic formula to see the actual zeros: x = [[6 ± √{36 − 32}|2]] = [[6 ± 2|2]], so x = 4 or x = 2. Both are positive and none is negative, which matches the option 2 positive and 0 negative.'
  id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/rung-1-a-quadratic-with-every-term-present
  asks: List possible positive and negative zero counts.
  plan: Count sign changes before and after replacing x with negative x; list options two apart.
- title: 'Rung 2: a missing term'
  q: 'f(x) = x³ − 7x + 6. Bound the positive and negative real zeros. In plain words: there is no x² term, so decide what to do with the gap, then count.'
  steps:
  - do: 'Skip the missing x² term and write the signs of the terms that exist: +x³, −7x, +6 gives + − +.'
    because: A missing term has coefficient 0, and 0 has no sign. It cannot take part in a sign change.
  - do: 'Count: + to − is change 1, − to + is change 2. So 2 or 0 positive real zeros.'
    because: Two sign changes allow 2, or 2 − 2 = 0.
  - do: Build f(−x) = −x³ + 7x + 6.
    because: Both x³ and x are odd powers, so both terms flip. The constant stays.
  - do: 'Write the signs of f(−x): − + +. Count: − to + is change 1, + to + is no change. One sign change, so exactly 1 negative real zero.'
    because: From 1 the next option would be 1 − 2 = −1, which is not a count.
  - do: The degree is 3, so the options are 2 positive + 1 negative + 0 nonreal, or 0 positive + 1 negative + 2 nonreal.
    because: The three zeros promised by the Fundamental Theorem of Algebra must all be accounted for.
  a: |-
    Positive real zeros: 2 or 0
    Negative real zeros: exactly 1
  check: 'Plug in to find the actual zeros (f(c) = 0 means c is a zero). f(1) = 1 − 7 + 6 = 0. f(2) = 8 − 14 + 6 = 0. f(−3) = −27 + 21 + 6 = 0. A cubic has 3 zeros, so these are all of them: 1 and 2 are positive and −3 is negative. Two positive and one negative, as the rule allowed.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = x³ − 7x + 6
      - 'no x² term: nothing to write for it'
      - 'signs: +  −  +'
      - "2 sign changes: 2 or 0 positive real zeros"
    caption: Notice that the gap where x² would be adds no sign and no sign change.
  id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/rung-2-a-missing-term
  asks: List possible positive and negative zero counts.
  plan: Count sign changes before and after replacing x with negative x; list options two apart.
- title: 'Rung 3: when the count drops by 2'
  q: 'f(x) = x³ − x² + x − 1. Bound the real zeros, then find out which option is the true one. In plain words: the rule gives a short list, and a zero search picks from it.'
  steps:
  - do: 'Write the signs of f(x): + − + −. Count: + to − is change 1, − to + is change 2, + to − is change 3. So 3 or 1 positive real zeros.'
    because: Three sign changes allow 3, or 3 − 2 = 1. The next step down would be −1, which is not a count.
  - do: Build f(−x) = −x³ − x² − x − 1.
    because: 'The odd power terms flip: +x³ becomes −x³ and +x becomes −x. The terms −x² and −1 stay.'
  - do: 'Write the signs of f(−x): − − − −. No sign changes, so 0 negative real zeros.'
    because: All four signs match.
  - do: 'List the options for degree 3: 3 positive + 0 negative + 0 nonreal, or 1 positive + 0 negative + 2 nonreal.'
    because: The parts must add to 3, the degree.
  - do: 'Test the candidate 1. The Rational Zero Theorem gives the candidates 1 and −1, and the rule has already ruled out −1. Synthetic division by x − 1 on 1, −1, 1, −1: bring down 1; −1 + 1 = 0; 1 + 0 = 1; −1 + 1 = 0. The remainder is 0 and the quotient is x² + 1.'
    because: A remainder of 0 means 1 is a zero, by the Factor Theorem, and the quotient holds the zeros that are left.
  - do: 'Set x² + 1 = 0 to find the last two zeros: x² = −1, so x = i or x = −i.'
    because: No real number squares to −1, so these two zeros are nonreal. They form a complex conjugate pair.
  a: |-
    Positive real zeros: 3 or 1 by the rule, and the true count is 1 (the zero 1)
    Negative real zeros: 0
    Nonreal zeros: 2 (i and −i)
  check: 'Multiply back: (x − 1)(x² + 1) = x³ + x − x² − 1 = x³ − x² + x − 1, the original polynomial. The zeros 1, i and −i give 1 positive, 0 negative and 2 nonreal, which is one of the two options the rule listed.'
  id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/rung-3-when-the-count-drops-by-2
  asks: Use sign counts to narrow the search, then find the actual zeros.
  plan: Count signs, test candidates on the allowed side, divide out zeros, and solve the quotient.
- title: 'Rung 4: degree 4 with a full table of options'
  q: 'List every possible split of the zeros of f(x) = x^{4} + x³ − x² + x − 2 into positive real, negative real and nonreal. In plain words: count both rows of signs, then make the options add up to 4.'
  steps:
  - do: 'Write the signs of f(x): + + − + −. Count: + to + is no change, + to − is change 1, − to + is change 2, + to − is change 3. So 3 or 1 positive real zeros.'
    because: Three sign changes allow 3 or 1.
  - do: Build f(−x) = x^{4} − x³ − x² − x − 2.
    because: 'The odd power terms flip: +x³ becomes −x³ and +x becomes −x. The terms x^{4}, −x² and −2 stay.'
  - do: 'Write the signs of f(−x): + − − − −. Count: + to − is change 1, then three pairs with no change. So exactly 1 negative real zero.'
    because: One sign change is always exact.
  - do: 'Fill the table. The degree is 4. Split A: 3 positive + 1 negative + 0 nonreal. Split B: 1 positive + 1 negative + 2 nonreal.'
    because: Nonreal = 4 − positive − negative. Both rows give an even number, 0 or 2, as a complex conjugate pair requires.
  a: |-
    Positive real zeros: 3 or 1
    Negative real zeros: exactly 1
    Split A: 3 positive, 1 negative, 0 nonreal
    Split B: 1 positive, 1 negative, 2 nonreal
  check: 'Find the zeros and see which split is true. Synthetic division by x − 1 on 1, 1, −1, 1, −2: bring down 1; 1 + 1 = 2; −1 + 2 = 1; 1 + 1 = 2; −2 + 2 = 0. The remainder is 0, so 1 is a zero, with quotient x³ + 2x² + x + 2. Then divide that by x + 2 (so c = −2) on 1, 2, 1, 2: bring down 1; 2 + (−2) = 0; 1 + 0 = 1; 2 + (−2) = 0. The remainder is 0, so −2 is a zero, with quotient x² + 1, whose zeros are i and −i. The zeros 1, −2, i and −i are split B, one of the two rows the rule listed.'
  visual:
    kind: note
    params:
      lines:
      - 'degree 4: four zeros in all'
      - 'Split A: 3 positive + 1 negative + 0 nonreal = 4'
      - 'Split B: 1 positive + 1 negative + 2 nonreal = 4'
      - 'the true one here: Split B (1, −2, i, −i)'
    caption: Notice that every row adds to the degree and the nonreal count is even in each row.
  id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/rung-4-degree-4-with-a-full-table-of-options
  asks: List possible positive and negative zero counts.
  plan: Count sign changes before and after replacing x with negative x; list options two apart.
- title: 'Rung 5: using the rule to shorten a zero search'
  q: 'Find every zero of f(x) = x³ + 4x² + 5x + 2. Use Descartes'' Rule of Signs first to cut down the list of candidates. In plain words: let the signs say which side of 0 to search, then search only there.'
  steps:
  - do: 'Write the signs of f(x): + + + +. No sign changes, so 0 positive real zeros.'
    because: With every sign matching, no positive input can make the terms cancel.
  - do: 'List the candidates from the Rational Zero Theorem: factors of 2 over factors of 1 give 1, −1, 2, −2. Cross off 1 and 2. Only −1 and −2 are left.'
    because: The rule has shown that no positive number can be a zero, so testing 1 and 2 would be wasted work.
  - do: Build f(−x) = −x³ + 4x² − 5x + 2. Its signs are − + − +, with 3 sign changes. So 3 or 1 negative real zeros.
    because: The odd power terms x³ and 5x flip, and 4x² and 2 stay. Three sign changes allow 3 or 1.
  - do: 'Test −1 by synthetic division on 1, 4, 5, 2: bring down 1; 4 + (−1) = 3; 5 + (−3) = 2; 2 + (−2) = 0. The remainder is 0 and the quotient is x² + 3x + 2.'
    because: A remainder of 0 means −1 is a zero, and the quotient holds the zeros that are left.
  - do: 'Set x² + 3x + 2 = 0 to find the last two zeros: x = [[−3 ± √{9 − 8}|2]] = [[−3 ± 1|2]], so x = −1 or x = −2.'
    because: The quadratic formula finishes any leftover quadratic.
  - do: 'Collect the zeros: −1, −1 and −2. That is 3 negative real zeros counted with multiplicity, and 0 positive.'
    because: The zero −1 appeared twice, so it has multiplicity 2 and counts twice. This is the option 3 from the list 3 or 1.
  a: |-
    Zeros: −1 (multiplicity 2) and −2
    Positive real zeros: 0
    Negative real zeros: 3, counted with multiplicity
  check: Multiply the factors back. (x + 1)(x + 1) = x² + 2x + 1. Then (x² + 2x + 1)(x + 2) = x³ + 2x² + 2x² + 4x + x + 2 = x³ + 4x² + 5x + 2, the original polynomial. Also f(−2) = −8 + 16 − 10 + 2 = 0. The counts 0 positive and 3 negative match what the signs allowed.
  id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/rung-5-using-the-rule-to-shorten-a-zero-search
  asks: Use sign counts to narrow the search, then find the actual zeros.
  plan: Count signs, test candidates on the allowed side, divide out zeros, and solve the quotient.
- id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/graph-four-real-zeros
  title: 'Practice: confirm four intercepts'
  q: For f(x) = x^{4} − 17x² + 16, use Descartes’ rule to list the possible positive and negative zero counts. Sketch the graph to select the actual counts, with multiplicity.
  steps:
  - do: 'The nonzero coefficient signs are +, −, +: two changes.'
    because: Missing odd powers contribute no signs. Positive zeros can number 2 or 0.
  - do: Every power is even, so f(−x) = f(x). Negative zeros can also number 2 or 0.
    because: An even power removes the negative input sign. Both sides have the same sign-change count.
  - do: The factorization (x² − 1)(x² − 16) gives the four real zeros −4, −1, 1, 4.
    because: Algebra fixes the exact intercepts. A coarse graph can hide two close roots or a touching root.
  - do: Plot the sample dots, then draw a smooth curve. Both ends rise. The graph mirrors across the y-axis.
    because: The leading term x⁴ is positive far in either direction, and f(−x) = f(x) gives the symmetry.
  - do: The actual counts are 2 positive and 2 negative.
    because: Count each real zero with its multiplicity. A touching zero can count twice while making only one intercept.
  a: |-
    Positive real zeros: 2
    Negative real zeros: 2
  check: The four simple linear factors exhaust degree 4. Substitution confirms every plotted intercept.
  hints:
  - The signs give possibilities. Find the exact roots, then use intercepts, symmetry and sample points to draw the graph.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -5.3
      - 5.3
      yr:
      - -61
      - 221
      points:
      - - -5
        - 216
        - ""
      - - -4
        - 0
        - ""
      - - -3
        - -56
        - ""
      - - -2
        - -36
        - ""
      - - -1
        - 0
        - ""
      - - 0
        - 16
        - ""
      - - 1
        - 0
        - ""
      - - 2
        - -36
        - ""
      - - 3
        - -56
        - ""
      - - 4
        - 0
        - ""
      - - 5
        - 216
        - ""
    caption: Sketch the curve through the sample dots; the horizontal line marks y = 0.
  asks: Use algebra and a graph to confirm actual zero counts.
  plan: List possible counts, find exact zeros, and use them to draw and read the graph.
- id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/ladder/graph-no-real-zeros
  title: 'Practice: sign changes without real zeros'
  q: For f(x) = x^{4} − 8x² + 20, use Descartes’ rule to list the possible positive and negative zero counts. Sketch the graph to select the actual counts, with multiplicity.
  steps:
  - do: 'The nonzero coefficient signs are +, −, +: two changes.'
    because: Missing odd powers contribute no signs. Positive zeros can number 2 or 0.
  - do: Every power is even, so f(−x) = f(x). Negative zeros can also number 2 or 0.
    because: An even power removes the negative input sign. Both sides have the same sign-change count.
  - do: 'Complete the square: x^{4} − 8x² + 20 = (x² − 4)² + 4, which is at least 4 for every real x. There are no real zeros.'
    because: x^{4} − 8x² + 16 is (x² − 4)², and 16 + 4 = 20. A square is never negative, so the output never drops below 4.
  - do: Plot the sample dots, then draw a smooth curve. Both ends rise. The graph mirrors across the y-axis.
    because: The leading term x⁴ is positive far in either direction, and f(−x) = f(x) gives the symmetry.
  - do: The actual counts are 0 positive and 0 negative.
    because: The curve never meets the x-axis, so the count on each side is 0. All four zeros are nonreal.
  a: |-
    Positive real zeros: 0
    Negative real zeros: 0
  check: The completed-square lower bound 4 proves the entire curve stays above the axis, beyond the displayed window too.
  hints:
  - The signs give possibilities. Then use algebra, symmetry and sample points to see whether the curve reaches the x-axis.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -3.3
      - 3.3
      yr:
      - -1
      - 34
      points:
      - - -3
        - 29
        - ""
      - - -2
        - 4
        - ""
      - - -1
        - 13
        - ""
      - - 0
        - 20
        - ""
      - - 1
        - 13
        - ""
      - - 2
        - 4
        - ""
      - - 3
        - 29
        - ""
    caption: Sketch the curve through the sample dots; the horizontal line marks y = 0.
  asks: Use algebra and a graph to confirm actual zero counts.
  plan: List possible counts, complete the square to show the graph stays above the axis, and read the actual counts.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/flash/f-x-has-4-sign-changes-how
  q: f(x) has 4 sign changes. How many positive real zeros can it have?
  a: "4, 2, or 0.\nThe count is a ceiling. It can drop by 2 at a time, never by 1."
- id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/flash/every-sign-in-f-x-is
  q: Every sign in f(x) is +. How many positive real zeros does it have?
  a: |-
    None.
    It is like a bank statement with only deposits: when x is positive, every term adds, so the total can never come back to 0.
- id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/flash/how-do-you-build-f-x-from
  q: How do you build f(−x) from f(x) without redoing all the algebra?
  a: |-
    Keep every even power term and the constant as they are.
    Flip the sign of every odd power term.
    Then count the sign changes to get the options for negative real zeros.
- id: college-algebra/zeros-of-polynomial-functions/descartes-rule-of-signs/flash/f-x-x3-4x2
  q: f(x) = x³ − 4x² + x + 6. How many positive real zeros are possible?
  a: |-
    The signs read + − + +.
    Neighbors differ in 2 places, so there are 2 sign changes.
    The number of positive real zeros is 2 or 0.
```

## What to keep

- Test tasks: list positive and negative count possibilities, account for nonreal zeros, then confirm the actual counts with algebra and a graph.
