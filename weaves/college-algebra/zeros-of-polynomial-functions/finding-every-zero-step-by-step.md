---
id: "88884dad-b78a-51c0-97bf-54cb5578dab5"
slug: finding-every-zero-step-by-step
title: Finding every zero, step by step
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Finding every zero, step by step

## In plain words

**The big picture:** Find zeros by testing candidates and solving the smaller polynomial left after division. Keep each zero you find. This combines the candidate list with the Factor Theorem; the next lesson explains how to count all zeros, including complex ones.

Think of a zero as a key that opens one box and leaves a smaller box inside. Each successful synthetic division removes one linear factor. Keep the zero and work on the quotient. A quadratic can be finished with factoring or the quadratic formula. A higher-degree quotient with no rational zero needs another method.

## Picture

```quarry-visual
kind: fntable
params:
  in: x
  out: f(x)
  x:
  - -8
  - -4
  - -2
  - -1
  - 1
  - 2
  - 4
  - 8
  "y":
  - -440
  - -24
  - 16
  - 15
  - 1
  - 0
  - 40
  - 456
  solve: 0
caption: 'The eight candidates of x³ − 8x + 8 and their outputs: only the column under 2 holds a 0, and the outputs under −4 and −2 have opposite signs, so another zero hides between them for the formula to find.'
```

![A table of the inputs x and the outputs f(x): −8 gives −440, −4 gives −24, −2 gives 16, −1 gives 15, 1 gives 1, 2 gives 0, 4 gives 40 and 8 gives 456.](./assets/diagrams/finding-every-zero-step-by-step-picture-1.svg)

## Why it works

A zero remainder proves f(x) = (x − c)q(x). A product is zero when at least one factor is zero, so its zeros are c and the zeros of q. Dividing lowers the degree by one. Solving each quotient keeps every zero and makes the next search smaller.

## The rule

If c is a zero of f, then f(x) = (x − c)·q(x), and the zeros of f are c together with the zeros of the quotient q(x). Take f with integer coefficients and a nonzero constant term (if the constant term is 0, factor out x and work with what is left). Every rational zero of a quotient is also a rational zero of f, so keep testing the same candidates ±[[factor of the constant term|factor of the leading coefficient]] of f on each quotient. When the quotient is a quadratic, the quadratic formula gives its last two zeros. If no candidate is a zero of a quotient of degree 3 or more, that quotient has no rational zero, and its zeros need another method.

## How to do it

1. For f(x) = x³ − 8x + 8, write coefficients 1, 0, −8, 8. Synthetic division needs the zero placeholder for x². The nonzero constant 8 means x is not a factor.
2. Use the Rational Zero Theorem to list ±1, ±2, ±4, ±8: factors of the constant 8 over factors of the leading coefficient 1. Every rational zero must be on this list.
3. Test by substitution: f(1) = 1 and f(−1) = 15. Neither output is 0, so neither input is a zero. By the Factor Theorem, neither x − 1 nor x + 1 is a factor.
4. Test 2 by synthetic division. Bring down 1; multiply by 2 and add to get 0 + 2 = 2, −8 + 4 = −4, and 8 − 8 = 0. The Remainder Theorem gives f(2) = 0, and the Factor Theorem gives f(x) = (x − 2)(x² + 2x − 4).
5. Set the quadratic factor equal to zero. The zero-product rule says each factor can supply zeros. Use the quadratic formula with a = 1, b = 2, c = −4: x = [[−2 ± √{20}|2]] = −1 ± √{5}. It solves the remaining factor without more candidate tests.
6. Keep 2 from division and both values −1 + √{5} and −1 − √{5} from the formula. The zero-product rule makes this the full list because every factor has been solved.
7. Check by expansion: (x − 2)(x² + 2x − 4) = x³ − 8x + 8. Substituting either −1 ± √{5} into x² + 2x − 4 gives 0, and substituting 2 into x − 2 gives 0. Thus every listed input makes the original product zero.

## Worked example

```quarry-example
title: Every zero of x³ − 8x + 8
q: 'Find every zero of f(x) = x³ − 8x + 8, real or complex. In plain words: find every input x that makes the output 0, and stop only when none is left.'
steps:
- do: 'Write f(x) with every power, top power first: x³ + 0x² − 8x + 8. The coefficients are 1, 0, −8, 8.'
  because: There is no x² term, so its slot holds a 0. Synthetic division lines the numbers up by power, and an empty slot would push every number into the wrong column.
- do: 'The constant term is 8, not 0, so there is no x to pull out. List the candidates: the factors of 8 are 1, 2, 4, 8, and the leading coefficient 1 has only the factor 1. Candidates: ±1, ±2, ±4, ±8.'
  because: 'The Rational Zero Theorem: every rational zero is ±[[factor of 8|factor of 1]], and dividing by 1 changes nothing. No rational zero can be off this list.'
- do: 'Test 1 by plugging in: f(1) = 1 − 8 + 8 = 1.'
  because: "1 is the quickest candidate to test. The output is 1, not 0, so 1 is not a zero: cross it off."
- do: 'Test −1: f(−1) = (−1)³ − 8(−1) + 8 = −1 + 8 + 8 = 15.'
  because: (−1)³ = −1, and −8 times −1 is +8. The output is 15, not 0, so −1 is not a zero.
- do: 'Test 2 with synthetic division. Top row 1, 0, −8, 8. Bring down the 1. 1 × 2 = 2, and 0 + 2 = 2. 2 × 2 = 4, and −8 + 4 = −4. −4 × 2 = −8, and 8 + (−8) = 0. Bottom row: 1, 2, −4, 0.'
  because: By the Remainder Theorem the last number in the bottom row is f(2). It is 0, so 2 is a zero. Testing with synthetic division in place of plugging in hands us the quotient at the same time.
- do: 'Read the bottom row as a factorization: x³ − 8x + 8 = (x − 2)(x² + 2x − 4).'
  because: 'The Factor Theorem: remainder 0 means x − 2 is a factor. The numbers 1, 2, −4 are the quotient, one power lower than x³, so they mean x² + 2x − 4.'
- do: The quotient is a quadratic, so stop testing. Set x² + 2x − 4 = 0, with a = 1, b = 2, c = −4.
  because: This finds the inputs that make the second factor 0, and any input that makes one factor 0 makes the whole product 0. The formula finishes any quadratic, so the rest of the list (−2, ±4, ±8) never needs testing. Here c is the quadratic's constant term, not a tested number.
- do: 'Find the discriminant: b² − 4ac = 2² − 4(1)(−4) = 4 + 16 = 20.'
  because: Subtracting −16 is adding 16. The result is positive but not a perfect square, so both zeros are real and carry a square root.
- do: 'Use the formula: x = [[−2 ± √{20}|2]] = [[−2 ± 2√{5}|2]] = −1 ± √{5}.'
  because: '√{20} = √{4·5} = 2√{5}. Then divide each term on top by the 2 underneath: −2 ÷ 2 = −1 and 2√{5} ÷ 2 = √{5}.'
- do: 'Gather the zeros: 2 from testing, then −1 + √{5} and −1 − √{5} from the formula.'
  because: The product (x − 2)(x² + 2x − 4) is 0 only when one of its pieces is 0, so these three numbers are every zero.
a: |-
  x = 2
  x = −1 + √{5} (≈ 1.24, rounded)
  x = −1 − √{5} (≈ −3.24, rounded)
check: 'Multiply the pieces back: (x − 2)(x² + 2x − 4) = x³ + 2x² − 4x − 2x² − 4x + 8 = x³ − 8x + 8, the polynomial we started with. Then plug −1 + √{5} into the quadratic: (−1 + √{5})² = 1 − 2√{5} + 5 = 6 − 2√{5}, and 6 − 2√{5} + 2(−1 + √{5}) − 4 = 6 − 2√{5} − 2 + 2√{5} − 4 = 0.'
visual:
  kind: note
  params:
    lines:
    - 'Test 2: divide x³ + 0x² − 8x + 8 by x − 2'
    - 'Top row: 1, 0, −8, 8'
    - 'Added in: 2, 4, −8'
    - 'Bottom row: 1, 2, −4, 0'
    - Remainder 0, so 2 is a zero
    - 'Quotient: x² + 2x − 4'
  caption: Each bottom number is the top number plus the one added in; the last bottom number, 0, is f(2).
id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/example
asks: Find every zero, counting repeats.
plan: Find one zero by testing, divide it out, and solve the quadratic that is left; keep all three zeros.
```

## The trap

Wrong: keep testing the original polynomial. Right: test the quotient and keep every zero already found.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Think of stairs. Each zero found takes the top power down one step: x³ − 8x + 8 divided by x − 2 steps down to x² + 2x − 4. At x² the stairs end, and the quadratic formula carries you the rest of the way, to −1 + √{5} and −1 − √{5}.'
  visual:
    kind: note
    params:
      lines:
      - x³ − 8x + 8 (top power 3)
      - 'divide by x − 2: zero 2'
      - x² + 2x − 4 (top power 2)
      - 'formula: −1 + √{5} and −1 − √{5}'
      - 'all zeros: 2, −1 + √{5}, −1 − √{5}'
    caption: Each zero found takes the top power down by one; at power 2 the formula finishes the job.
- label: As a story
  text: 'A detective has a list of suspects, and more than one of them may be guilty. Each interview either clears a suspect (a remainder that is not 0) or catches one (remainder 0). Every catch shrinks the case: the quotient is a smaller mystery with fewer people left to explain. A cleared suspect stays cleared, but a caught one is questioned again, since one person can be behind two of the crimes. When the case is down to a quadratic, the formula names the last two at once.'
- label: As a rule of thumb
  text: 'Test, divide, shrink, repeat; at x², use the formula. To see the work ahead, count the steps down: a polynomial whose top power is n needs n − 2 successes (pulling out x counts as one) before the formula can take over. A cubic needs 1; a polynomial with top power 4 needs 2.'
- label: Why nothing is missed
  text: 'After one success, x³ − 8x + 8 = (x − 2)(x² + 2x − 4). A product is 0 only when one of its pieces is 0. The piece x − 2 is 0 only at x = 2. The piece x² + 2x − 4 is a quadratic, and the formula finds every x that makes it 0. So 2 and the formula''s two answers are all the zeros: no other input can make the product 0.'
```

## Ways to say and write it

```quarry-forms
words: Find all the numbers that make the polynomial come out to 0, and miss none.
sentence: The zeros of f are all the inputs x, real or complex, for which f(x) = 0; finding every zero means listing all of them.
math:
- f(x) = 0
- '{x | f(x) = 0}'
- 'f(x) = (x − c)·q(x): the zeros of f are c and the zeros of q(x)'
- 'graph words: the real zeros are the x-intercepts of y = f(x)'
analogy: 'Like opening nested boxes: each key that turns opens one box and leaves a smaller one, and the last box opens with a master key.'
visual:
  kind: machine
  params:
    input: "2"
    rule: x³ − 8x + 8
    output: "0"
  caption: 'A zero is an input the polynomial turns into 0: 2 goes in and 0 comes out.'
```

## Strategy

```quarry-strategy
title: 'What it asks: Find every zero, counting repeats.'
steps:
- Factor out any common power of x and record zero with its multiplicity.
- List rational candidates from constant factors over leading factors, with both signs.
- Test candidates by synthetic division. A zero remainder finds a zero.
- Record the zero and work on the quotient. Test a successful zero again for repeats.
- Finish a quadratic by factoring or the formula; solve a linear quotient directly. If no candidate works at higher degree, use another method.
- Combine all zeros and check the factors by expansion.
flow:
- ask: Does a rational candidate give remainder zero?
  "yes": Record it and divide it out.
  "no": Try the next candidate; if none works, use another method.
- ask: Is the quotient quadratic?
  "yes": Factor or use the formula.
  "no": Solve a linear quotient directly, or continue reducing higher degrees.
```

## Going further

```quarry-parts
- title: Repeated zeros in a quartic
  plain: A repeated zero is like a key that opens two locks in a row. Finding it once removes one factor. Testing it on the smaller polynomial tells you whether another copy remains.
  facts:
  - Multiplicity counts copies of x − c. Divide the quotient again by the same factor to detect a repeat.
  - A quartic has four complex zeros counting repeats. A repeated real zero counts toward those four.
  visual:
    kind: note
    params:
      lines:
      - degree 4 → divide by x − 4
      - degree 3 → try x − 4 again
      - degree 2 → solve x² − 6 = 0
      - "2 + 1 + 1 = 4 zeros counted with repeats"
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/parts/repeated-zeros-in-a-quartic/example
    title: Find a repeated zero before using the formula
    q: Find all real zeros of f(x) = x^{4} − 8x³ + 10x² + 48x − 96. State each multiplicity.
    steps:
    - do: Test c = 4. The first bottom row is 1, −4, −6, 24, 0.
      because: This candidate comes from factors of the constant over factors of the leading coefficient. Remainder 0 proves it is a zero.
    - do: Test 4 on the quotient. The next bottom row is 1, 0, −6, 0.
      because: Use the shorter row without its last remainder. A second remainder of 0 means the same factor occurs again.
    - do: After two divisions, f(x) = (x − 4)²(x² − 6).
      because: Keep both copies of the known factor. With a fractional zero, move the numerical scale into those factors.
    - do: 'Solve x² − 6 = 0: x = √{6} or x = −√{6}.'
      because: Both opposite numbers square to the same positive value.
    - do: The zero 4 counts twice. Each square root counts once.
      because: The last quadratic is nonzero at the repeated zero. The total 2 + 1 + 1 matches degree 4.
    a: |-
      x = 4, multiplicity 2
      x = √{6}
      x = −√{6}
    check: 'Expanding (x − 4)²(x² − 6) returns x^{4} − 8x³ + 10x² + 48x − 96. The factor for each listed zero vanishes; the two successive divisions also confirm the repeated factor. Equivalent exact forms count: list the zeros in any order, or use ± for a pair. For a repeated zero, give its multiplicity or list it twice. Write sqrt(2) for √{2} if typing; i√{2} and √{2}i mean the same number.'
    hints:
    - After a successful division, try the same number on the quotient before crossing it off.
    asks: Find repeated zeros and their multiplicities.
    plan: Test each successful zero again on the quotient, then solve what remains.
  counter:
  - wrong: Remove a successful candidate from the list forever.
    why: That skips any repeated copy of its factor.
    right: Test it on the quotient; stop repeating only when the remainder is nonzero.
  tips:
  - 'Trick: test a successful zero on the next quotient before trying a new candidate.'
  strategy:
    title: 'What it asks: Find repeated zeros and their multiplicities.'
    steps:
    - List rational candidates and test until a remainder is zero.
    - Record that zero and replace the polynomial with the quotient.
    - Test the same zero on the quotient. Each successful division adds one to its multiplicity.
    - Finish the remaining quadratic or linear equation.
    - Add the multiplicities to check the degree, then expand the factors.
- title: A quartic that is quadratic in x squared
  plain: Some quartics have no rational zero to start synthetic division. If only x⁴, x² and a constant appear, treat x² as one package. Calling that package u turns the equation into a familiar quadratic.
  facts:
  - Write u = x², so x⁴ = u². Solve the quadratic in u, then replace u by x².
  - For a positive value d, x² = d gives ±√{d}. For a negative value −d, it gives ±i√{d}.
  - All real zeros excludes the nonreal pair. All complex zeros includes real numbers too.
  visual:
    kind: note
    params:
      lines:
      - x⁴ − 3x² − 10 = 0
      - u = x² → u² − 3u − 10 = 0
      - u = 5 or u = −2
      - x = ±√{5} or x = ±i√{2}
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/parts/a-quartic-that-is-quadratic-in-x-squared/example
    title: A quartic with no rational zero
    q: Find every complex zero, including the real zeros, of f(x) = x^{4} − 3x² − 10.
    steps:
    - do: Set u = x². Then x^{4} = u², so solve u² − 3u − 10 = 0.
      because: The powers 4, 2 and 0 have the same pattern as a quadratic. Renaming x² makes that pattern visible.
    - do: (u − 5)(u + 2) = 0. Thus u − 5 = 0 or u + 2 = 0, giving u = 5 or u = −2.
      because: The factors multiply to the quadratic. A product equals zero when at least one factor equals zero. These are values of u; solve for x next.
    - do: x² = 5 gives ±√{5}; x² = −2 gives ±i√{2}.
      because: Replace u with x². Both signs are needed when taking square roots. A negative squared value uses i² = −1.
    - do: The factorization over real coefficients is (x² − 5)(x² + 2).
      because: It shows both squared equations together. Their four zeros account for degree 4.
    a: |-
      x = √{5}
      x = −√{5}
      x = i√{2}
      x = −i√{2}
    check: 'Expand (x² − 5)(x² + 2) to recover x^{4} − 3x² − 10. Squaring each listed zero gives one of the two solved u values, so substitution makes a factor 0. Equivalent exact forms count: list the zeros in any order, or use ± for a pair. For a repeated zero, give its multiplicity or list it twice. Write sqrt(2) for √{2} if typing; i√{2} and √{2}i mean the same number.'
    hints:
    - Rename x² as u, solve the quadratic in u, then solve each equation x² = u.
    asks: Solve a quartic made of x to the fourth, x squared, and a constant.
    plan: Solve for x squared first, then take both square roots of each value.
  counter:
  - wrong: Report 5 and −2 as the zeros of x⁴ − 3x² − 10.
    why: Those are values of x², not values of x.
    right: Solve x² = 5 and x² = −2 to get four zeros.
  tips:
  - 'Trick: when only even powers appear, try u = x² before listing rational candidates.'
  strategy:
    title: 'What it asks: Solve a quartic made of x to the fourth, x squared, and a constant.'
    steps:
    - Set u equal to x squared.
    - Solve the resulting quadratic for every value of u.
    - Replace each u with x squared.
    - Take both square roots in each equation. Negative values give imaginary roots.
    - Substitute the roots into the original quartic and count four with multiplicity.
- title: A volume equation
  plain: 'A box turns a picture into an equation: one layer holds width times length square units, and the height counts the layers. Multiplying all three lengths gives volume. If the lengths share a variable, the result can be cubic.'
  facts:
  - Name one length with a letter. Write the other two lengths from the words of the problem.
  - Volume = width × length × height. Set that product equal to the given volume, then move every term to one side so the other side is 0.
  - Solve for the zeros. Keep only a real, positive value, then report all three lengths and check their product.
  visual:
    kind: note
    params:
      lines:
      - 'One layer: width × length'
      - 'Box: width × length × height'
      - w(w + 3)(2w) = 224
      - w = 4 → dimensions 4, 7, 8
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/parts/a-volume-equation/example
    title: A volume problem becomes a zero search
    q: A rectangular box has a volume of 224 cubic units. Its length is 3 units more than its width. Its height is twice its width. Find the width, the length and the height.
    steps:
    - do: Let w be the width. Then the length is w + 3 and the height is 2w, with w > 0.
      because: Both other lengths are described from one length, so one letter covers all three. A length must be positive.
    - do: The three lengths multiply to the volume, so w(w + 3)(2w) = 224.
      because: The volume of a box is width × length × height. The order of the three does not change the product.
    - do: w · 2w = 2w², and 2w²(w + 3) = 2w³ + 6w². So 2w³ + 6w² = 224, which gives 2w³ + 6w² − 224 = 0.
      because: Multiply out the left side, then subtract the volume from both sides so one side is 0. Now the unknown length is a zero of a polynomial.
    - do: 'Divide every term by 2: w³ + 3w² − 112 = 0. Test whole numbers that divide 112. w = 1 gives 1 + 3 − 112 = −108. w = 2 gives 8 + 12 − 112 = −92. w = 4 gives 64 + 48 − 112 = 0.'
      because: Dividing an equation by 2 keeps its solutions and makes the numbers smaller. By the Rational Zero Theorem, a whole-number zero must divide the constant 112.
    - do: Synthetic division at 4 on 1, 3, 0, −112 gives the bottom row 1, 7, 28, 0. The other factor is w² + 7w + 28.
      because: Remainder 0 confirms the zero. The quotient holds any other solutions.
    - do: For w² + 7w + 28 the discriminant is 7² − 4(1)(28) = 49 − 112 = −63. So w = 4 is the only real solution.
      because: A negative discriminant means the quadratic has no real zeros. A length must be a real positive number.
    - do: Width 4. Length 4 + 3 = 7. Height 2 · 4 = 8.
      because: The question asks for all three lengths, not only the letter.
    a: |-
      Width: 4
      Length: 7
      Height: 8
    check: "4 × 7 × 8 = 224, the given volume. The length 7 is 3 more than the width 4, and the height 8 is twice 4."
    hints:
    - Call the width w. Write the length and the height from the words, multiply the three, and set the product equal to the volume.
    asks: Find the dimensions from a volume.
    plan: Write a product of three lengths, solve the volume equation, and keep physical dimensions.
  counter:
  - wrong: Report every algebraic zero as a possible length.
    why: A length must be real and positive.
    right: Keep only values that make every dimension positive and satisfy the original volume equation.
  tips:
  - Check the dimensions in the original volume equation; the product must match the given volume.
  strategy:
    title: 'What it asks: Find the dimensions from a volume.'
    steps:
    - Name the unknown length and express the other two lengths using it.
    - Multiply width, length, and height, then set the product equal to the volume.
    - Move every term to one side and find the polynomial zeros.
    - Keep only real values that make every length positive.
    - Find all requested dimensions and multiply them to check the volume.
```

## Common mistakes

```quarry-counter
- wrong: Writing the top row of x³ − 8x + 8 as 1, −8, 8 and dividing by x − 2. The bottom row comes out 1, −6, −4, so 2 looks like it fails.
  why: With no 0 in the empty x² slot, every number slides one column over, and the table divides x² − 8x + 8 instead. Its value at 2 is 4 − 16 + 8 = −4, not 0.
  right: 'Top row 1, 0, −8, 8. The bottom row is 1, 2, −4, 0: remainder 0, so 2 is a zero.'
- wrong: Answering x = 2 for x³ − 8x + 8 because 2 passed the test.
  why: 'One success only splits the polynomial: x³ − 8x + 8 = (x − 2)(x² + 2x − 4), and the quotient x² + 2x − 4 has zeros of its own.'
  right: Keep going until a quadratic is solved. The zeros are 2, −1 + √{5} and −1 − √{5}.
- wrong: Crossing 1 off for good after it works on x^{4} − 2x³ + 2x² − 2x + 1. The quotient is x³ − x² + x − 1, the only other candidate, −1, gives −1 − 1 − 1 − 1 = −4, and you decide you are stuck.
  why: A zero of f can be a zero of the quotient too. Here 1 − 1 + 1 − 1 = 0, so 1 works a second time.
  right: Test each zero again on the new quotient. Dividing x³ − x² + x − 1 by x − 1 leaves x² + 1, and the formula gives i and −i. The zeros are 1 (found twice), i and −i.
- wrong: 'Feeding the cubic''s numbers to the quadratic formula: for x³ − 8x + 8, taking a = 1, b = −8, c = 8 and getting x = 4 ± 2√{2}.'
  why: The formula is built only for ax² + bx + c. Those two numbers solve x² − 8x + 8 = 0, a different polynomial, and f(4 + 2√{2}) is not 0.
  right: Divide out a zero first, then use the formula on the quotient x² + 2x − 4, which gives −1 ± √{5}.
- wrong: For 2x³ + x² − 2x − 6, testing only ±1, ±2, ±3, ±6, seeing all of them fail, and deciding there is no rational zero.
  why: The leading coefficient is 2, so the list also holds the halves ±[[1|2]] and ±[[3|2]]. Skipping them skips the actual zero.
  right: 'Test the fractions too: [[3|2]] gives remainder 0.'
```

## Tips

- Memory cue: test, divide, shrink, repeat; at x², use the formula.
- For f(1), add coefficients: 1 − 3 − 13 + 15 = 0 confirms the zero 1 of x³ − 3x² − 13x + 15.
- Substitution is quick for 1 and −1. Synthetic division also gives the quotient.
- Reject a failed candidate permanently: every quotient zero would also be an original zero. Test a successful candidate again for repeats.
- For 2x³ + x² − 2x − 6, f(1) = −5 and f(2) = 10. Opposite signs and a graph with no breaks guarantee a zero between 1 and 2.
- Before the formula, divide out common coefficients: 2x² + 4x + 4 = 0 becomes x² + 2x + 2 = 0.
- Name your c: x − c uses the tested zero; ax² + bx + c uses the constant term.
- Write i before the radical, as in −1 + i√{2}.
- Expand the factors to check every original coefficient.

## Reminders

```quarry-remind
- skill: Synthetic division
  text: 'Write every coefficient, top power first, with 0 for a missing power; bring the first down, multiply by the number in the box, add, repeat. For x³ − 8x + 8 divided by x − 2: top row 1, 0, −8, 8 gives bottom row 1, 2, −4, 0.'
- skill: The Remainder Theorem
  text: 'The last number in the bottom row is f(c): dividing x³ − 8x + 8 by x − 1 leaves 1, and f(1) = 1 − 8 + 8 = 1.'
- skill: The Factor Theorem
  text: 'Remainder 0 means x − c is a factor, and the rest of the bottom row is the other factor: x³ − 8x + 8 = (x − 2)(x² + 2x − 4).'
- skill: The Rational Zero Theorem
  text: 'Every rational zero is ±[[factor of the constant term|factor of the leading coefficient]]: for 2x³ + x² − 2x − 6 the list is ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]].'
- skill: Factors of a whole number
  text: 'List them in pairs that multiply to the number: 12 = 1 × 12 = 2 × 6 = 3 × 4, so the factors are 1, 2, 3, 4, 6, 12, and with signs ±1, ±2, ±3, ±4, ±6, ±12.'
- skill: The quadratic formula
  text: 'ax² + bx + c = 0 has x = [[−b ± √{b² − 4ac}|2a]]: for x² − 2x − 15 = 0, x = [[2 ± √{64}|2]], so x = 5 or x = −3.'
- skill: Subtracting a negative
  text: 'Subtracting a negative adds: 4 − (−16) = 4 + 16 = 20.'
- skill: Simplifying a square root
  text: 'Pull out the largest square factor: √{20} = √{4·5} = 2√{5}.'
- skill: Square roots of negative numbers
  text: i = √{−1} and i² = −1, so √{−16} = √{16}·√{−1} = 4i.
- skill: Dividing a ± fraction
  text: 'Divide every term on top by the bottom: [[−2 ± 2√{5}|2]] = −1 ± √{5}.'
- skill: Zero product property
  text: 'If A·B = 0, then A = 0 or B = 0: (x − 2)(x² + 2x − 4) = 0 means x − 2 = 0 or x² + 2x − 4 = 0.'
- skill: Powers of −1
  text: 'An even power of −1 is 1 and an odd power is −1: (−1)^{4} = 1 and (−1)³ = −1.'
- skill: Factoring out x
  text: 'When every term has an x, pull one out front: x^{4} − x² − 6x = x(x³ − x − 6). Multiply back to check.'
- skill: A whole number times a fraction
  text: 'Multiply by the top, then divide by the bottom: 4 × [[3|2]] = [[12|2]] = 6.'
- skill: Multiplying polynomials
  text: 'Multiply every term of one piece by every term of the other, then combine like terms: (x − 2)(x² + 2x − 4) = x³ + 2x² − 4x − 2x² − 4x + 8 = x³ − 8x + 8.'
- skill: Squaring a sum
  text: '(a + b)² = a² + 2ab + b²: (1 + 2i)² = 1 + 4i + 4i² = 1 + 4i − 4 = −3 + 4i.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the first test works'
  q: 'Find every zero of f(x) = x³ − 3x² − 13x + 15, real or complex: every input that makes the output 0.'
  steps:
  - do: 'List the candidates. The factors of 15 are 1, 3, 5, 15, and the leading coefficient is 1. Candidates: ±1, ±3, ±5, ±15.'
    because: 'The Rational Zero Theorem: with leading coefficient 1, the candidates are ± the factors of the constant term.'
  - do: 'Test 1 by adding the coefficients: 1 − 3 − 13 + 15 = 0.'
    because: Every power of 1 is 1, so f(1) is the sum of the coefficients. The sum is 0, so 1 is a zero.
  - do: 'Divide by x − 1. Top row 1, −3, −13, 15. Bring down 1. 1 × 1 = 1, and −3 + 1 = −2. −2 × 1 = −2, and −13 + (−2) = −15. −15 × 1 = −15, and 15 + (−15) = 0. Bottom row: 1, −2, −15, 0.'
    because: The remainder 0 confirms the zero, and 1, −2, −15 is the quotient x² − 2x − 15. So f(x) = (x − 1)(x² − 2x − 15).
  - do: 'Set x² − 2x − 15 = 0, with a = 1, b = −2, c = −15. Discriminant: (−2)² − 4(1)(−15) = 4 + 60 = 64.'
    because: This finds the inputs that make the second factor 0, and the formula finishes any quadratic. 64 = 8², a perfect square, so these zeros are whole numbers.
  - do: x = [[2 ± 8|2]], so x = [[10|2]] = 5 or x = [[−6|2]] = −3.
    because: −b is 2 and √{64} = 8. Take the + for one answer and the − for the other.
  - do: 'Gather: 1, 5, −3.'
    because: One zero from testing and two from the formula.
  a: |-
    x = 1
    x = 5
    x = −3
  check: 'Plug the formula''s answers into f: f(5) = 125 − 75 − 65 + 15 = 0 and f(−3) = −27 − 27 + 39 + 15 = 0.'
  visual:
    kind: note
    params:
      lines:
      - 'Test 1: divide by x − 1'
      - 'Top row: 1, −3, −13, 15'
      - 'Added in: 1, −2, −15'
      - 'Bottom row: 1, −2, −15, 0'
      - 'Quotient: x² − 2x − 15'
    caption: The 0 at the end confirms the zero 1, and the rest of the bottom row is the quadratic still to solve.
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-1-the-first-test-works
  asks: Find every zero, counting repeats.
  plan: Find one zero by testing, divide it out, and solve the quadratic that is left; keep all three zeros.
- title: 'rung 2: several candidates fail first'
  q: 'Find every zero of f(x) = x³ + x² − 7x − 3, real or complex: every input that makes the output 0.'
  steps:
  - do: 'List: the factors of 3 are 1 and 3, and the leading coefficient is 1. Candidates: ±1, ±3.'
    because: 'The Rational Zero Theorem: ± the factors of the constant term over the factors of 1.'
  - do: 'Test 1: 1 + 1 − 7 − 3 = −8. Test −1: −1 + 1 + 7 − 3 = 4. Test 3: 27 + 9 − 21 − 3 = 12.'
    because: In the table, the columns under 1, −1 and 3 hold −8, 4 and 12, none of them 0. Cross all three off.
  - do: 'Test −3 with synthetic division. Top row 1, 1, −7, −3. Bring down 1. 1 × (−3) = −3, and 1 + (−3) = −2. −2 × (−3) = 6, and −7 + 6 = −1. −1 × (−3) = 3, and −3 + 3 = 0. Bottom row: 1, −2, −1, 0.'
    because: Dividing by x + 3 is dividing by x − (−3), so −3 goes in the box. The remainder is 0, so −3 is a zero, and the quotient is x² − 2x − 1.
  - do: 'Set x² − 2x − 1 = 0, with a = 1, b = −2, c = −1. Discriminant: (−2)² − 4(1)(−1) = 4 + 4 = 8.'
    because: This finds the inputs that make the quotient 0. It is a quadratic, so the formula finishes the search.
  - do: x = [[2 ± √{8}|2]] = [[2 ± 2√{2}|2]] = 1 ± √{2}.
    because: √{8} = √{4·2} = 2√{2}; then divide each term on top by 2.
  - do: 'Gather: −3, 1 + √{2}, 1 − √{2}.'
    because: One zero from testing and two from the formula.
  a: |-
    x = −3
    x = 1 + √{2} (≈ 2.41, rounded)
    x = 1 − √{2} (≈ −0.41, rounded)
  check: 'Multiply back: (x + 3)(x² − 2x − 1) = x³ − 2x² − x + 3x² − 6x − 3 = x³ + x² − 7x − 3, the starting polynomial.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -3
      - -1
      - 1
      - 3
      "y":
      - 0
      - 4
      - -8
      - 12
      solve: 0
    caption: 'Only the column under −3 holds a 0: −3 is the one candidate that is a zero.'
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-2-several-candidates-fail-first
  asks: Find every zero, counting repeats.
  plan: Find one zero by testing, divide it out, and solve the quadratic that is left; keep all three zeros.
- title: 'rung 3: the formula gives complex zeros'
  q: 'Find every zero of f(x) = x³ − 4x² + 9x − 10, real or complex: every input that makes the output 0.'
  steps:
  - do: 'List: the factors of 10 are 1, 2, 5, 10, and the leading coefficient is 1. Candidates: ±1, ±2, ±5, ±10.'
    because: The Rational Zero Theorem.
  - do: 'Test 1: 1 − 4 + 9 − 10 = −4. Test −1: −1 − 4 − 9 − 10 = −24.'
    because: Neither output is 0, so cross off 1 and −1.
  - do: 'Test 2. Top row 1, −4, 9, −10. Bring down 1. 1 × 2 = 2, and −4 + 2 = −2. −2 × 2 = −4, and 9 + (−4) = 5. 5 × 2 = 10, and −10 + 10 = 0. Bottom row: 1, −2, 5, 0.'
    because: 'Remainder 0: 2 is a zero, and the quotient is x² − 2x + 5.'
  - do: 'Set x² − 2x + 5 = 0, with a = 1, b = −2, c = 5. Discriminant: (−2)² − 4(1)(5) = 4 − 20 = −16.'
    because: This finds the inputs that make the quotient 0. A negative discriminant means no real number does it; the last two zeros are complex.
  - do: √{−16} = √{16}·√{−1} = 4i, so x = [[2 ± 4i|2]] = 1 ± 2i.
    because: 'i stands for √{−1}. Divide each term on top by 2: 2 ÷ 2 = 1 and 4i ÷ 2 = 2i.'
  - do: 'Gather: 2, 1 + 2i, 1 − 2i.'
    because: One real zero from testing and two complex zeros from the formula.
  a: |-
    x = 2
    x = 1 + 2i
    x = 1 − 2i
  check: 'Plug 1 + 2i into the quadratic: (1 + 2i)² = 1 + 4i + 4i² = 1 + 4i − 4 = −3 + 4i, and −3 + 4i − 2(1 + 2i) + 5 = −3 + 4i − 2 − 4i + 5 = 0.'
  visual:
    kind: note
    params:
      lines:
      - 'x² − 2x + 5 = 0: a = 1, b = −2, c = 5'
      - b² − 4ac = 4 − 20 = −16
      - √{−16} = 4i
      - x = [[2 ± 4i|2]] = 1 ± 2i
    caption: 'A negative discriminant means the last two zeros are complex: i takes the place of √{−1}.'
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-3-the-formula-gives-complex-zeros
  asks: Find every zero, counting repeats.
  plan: Find one zero by testing, divide it out, and solve the quadratic that is left; keep all three zeros.
- title: 'rung 4: no constant term, so pull out x first'
  q: 'Find every zero of f(x) = x^{4} − x² − 6x, real or complex: every input that makes the output 0.'
  steps:
  - do: 'The constant term is 0, so factor out x: f(x) = x(x³ − x − 6).'
    because: 'Every term has an x. A constant term of 0 would wreck the candidate list: every nonzero integer divides 0 (0 = 5 × 0, for example), so the list would never end.'
  - do: Record the zero 0.
    because: 'The factor x is 0 when x = 0, and then the whole product is 0. Plug in to see it: f(0) = 0 − 0 − 0 = 0.'
  - do: 'Work on x³ − x − 6, written x³ + 0x² − x − 6. Candidates: ±1, ±2, ±3, ±6.'
    because: A 0 holds the missing x² slot, and the factors of 6 over the factors of 1 give the list.
  - do: 'Test 1: 1 − 1 − 6 = −6. Test −1: −1 + 1 − 6 = −6.'
    because: Neither output is 0, so cross off 1 and −1.
  - do: 'Test 2. Top row 1, 0, −1, −6. Bring down 1. 1 × 2 = 2, and 0 + 2 = 2. 2 × 2 = 4, and −1 + 4 = 3. 3 × 2 = 6, and −6 + 6 = 0. Bottom row: 1, 2, 3, 0.'
    because: 'Remainder 0: 2 is a zero, and the quotient is x² + 2x + 3.'
  - do: 'Set x² + 2x + 3 = 0, with a = 1, b = 2, c = 3. Discriminant: 4 − 12 = −8.'
    because: This finds the inputs that make the quotient 0. The discriminant is negative, so the last two zeros are complex.
  - do: √{−8} = √{4·2}·√{−1} = 2i√{2}, so x = [[−2 ± 2i√{2}|2]] = −1 ± i√{2}.
    because: Pull the square 4 out of 8 and write i for √{−1}; then divide each term on top by 2.
  - do: 'Gather: 0, 2, −1 + i√{2}, −1 − i√{2}.'
    because: "0 from pulling out x, 2 from testing, and two from the formula."
  a: |-
    x = 0
    x = 2
    x = −1 + i√{2}
    x = −1 − i√{2}
  check: 'Multiply back: (x − 2)(x² + 2x + 3) = x³ + 2x² + 3x − 2x² − 4x − 6 = x³ − x − 6, and x(x³ − x − 6) = x^{4} − x² − 6x, the starting polynomial.'
  visual:
    kind: machine
    params:
      input: "0"
      rule: x^{4} − x² − 6x
      output: "0"
    caption: 'With no constant term, 0 goes in and 0 comes out: that is the zero you record when you pull out x.'
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-4-no-constant-term-so-pull-out-x-first
  asks: Find every zero, counting repeats.
  plan: Factor out x, find one zero of the cubic by testing, divide it out, and solve the quadratic that is left.
- title: 'rung 5: the zero is a fraction'
  q: 'Find every zero of f(x) = 2x³ + x² − 2x − 6, real or complex: every input that makes the output 0.'
  steps:
  - do: 'List: the factors of 6 are 1, 2, 3, 6, and the factors of the leading coefficient 2 are 1 and 2. Candidates: ±1, ±2, ±3, ±6, ±[[1|2]], ±[[3|2]].'
    because: Each candidate is ±[[factor of 6|factor of 2]]. [[2|2]] = 1 and [[6|2]] = 3 are already on the list, so they are not written twice.
  - do: 'Test the whole numbers nearest 0: f(1) = 2 + 1 − 2 − 6 = −5, f(−1) = −2 + 1 + 2 − 6 = −5, f(2) = 16 + 4 − 4 − 6 = 10, f(−2) = −16 + 4 + 4 − 6 = −14.'
    because: No output in the table is 0, so 1, −1, 2 and −2 are not zeros.
  - do: 'Look at the outputs under 1 and 2 in the table: −5 and 10.'
    because: A polynomial's graph is one unbroken curve, so to get from below the x-axis (−5) to above it (10), it must cross the axis between 1 and 2. The only candidate in that gap is [[3|2]], so test it next. The crossing could still sit at a number off the list; the test settles it.
  - do: 'Test [[3|2]]. Top row 2, 1, −2, −6. Bring down 2. 2 × [[3|2]] = 3, and 1 + 3 = 4. 4 × [[3|2]] = 6, and −2 + 6 = 4. 4 × [[3|2]] = 6, and −6 + 6 = 0. Bottom row: 2, 4, 4, 0.'
    because: 'Remainder 0: [[3|2]] is a zero, and the quotient is 2x² + 4x + 4. The rest of the list (±3, ±6, ±[[1|2]], −[[3|2]]) never needs testing, because the formula covers what is left.'
  - do: 'Divide the quotient by 2: solve x² + 2x + 2 = 0 in place of 2x² + 4x + 4 = 0.'
    because: Dividing both sides of an equation by 2 does not change which x make it true, and smaller numbers mean fewer slips.
  - do: 'a = 1, b = 2, c = 2. Discriminant: 4 − 8 = −4, and √{−4} = 2i. So x = [[−2 ± 2i|2]] = −1 ± i.'
    because: This finds the inputs that make the quotient 0; divide each term on top by 2.
  - do: 'Gather: [[3|2]], −1 + i, −1 − i.'
    because: One zero from testing and two from the formula.
  a: |-
    x = [[3|2]]
    x = −1 + i
    x = −1 − i
  check: 'Plug [[3|2]] into f the long way: 2 × [[27|8]] + [[9|4]] − 3 − 6 = [[27|4]] + [[9|4]] − 9 = [[36|4]] − 9 = 9 − 9 = 0. And multiply back: (x − [[3|2]])(2x² + 4x + 4) = 2x³ + 4x² + 4x − 3x² − 6x − 6 = 2x³ + x² − 2x − 6.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -2
      - -1
      - 1
      - 2
      "y":
      - -14
      - -5
      - -5
      - 10
      eval:
      - 1
      - 2
    caption: 'No output is 0, but the outputs under 1 and 2 have opposite signs: the graph crosses the x-axis between 1 and 2, where [[3|2]] sits.'
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-5-the-zero-is-a-fraction
  asks: Find every zero, counting repeats.
  plan: Find one zero by testing, divide it out, and solve the quadratic that is left; keep all three zeros.
- title: 'rung 6: two zeros to find before the formula'
  q: 'Find every zero of f(x) = x^{4} − 2x³ + x² − 8x − 12, real or complex: every input that makes the output 0.'
  steps:
  - do: 'List: the factors of 12 are 1, 2, 3, 4, 6, 12, and the leading coefficient is 1. Candidates: ±1, ±2, ±3, ±4, ±6, ±12.'
    because: The Rational Zero Theorem.
  - do: 'Test 1: 1 − 2 + 1 − 8 − 12 = −20. Test −1: 1 + 2 + 1 + 8 − 12 = 0.'
    because: "1 fails. For −1, even powers give 1 and odd powers give −1, so the terms are 1, +2, +1, +8 and −12, which add to 0: −1 is a zero."
  - do: 'Divide by x + 1, so −1 goes in the box. Top row 1, −2, 1, −8, −12. Bring down 1. 1 × (−1) = −1, and −2 + (−1) = −3. −3 × (−1) = 3, and 1 + 3 = 4. 4 × (−1) = −4, and −8 + (−4) = −12. −12 × (−1) = 12, and −12 + 12 = 0. Bottom row: 1, −3, 4, −12, 0.'
    because: Remainder 0 confirms −1. The quotient x³ − 3x² + 4x − 12 is still a cubic, so testing goes on.
  - do: 'Test −1 again on the quotient: −1 − 3 − 4 − 12 = −20. Skip 1.'
    because: A zero can work twice, so it gets one more test; here it fails. 1 failed on f, and every zero of the quotient is a zero of f, so 1 cannot work now.
  - do: 'Test 2: 8 − 12 + 8 − 12 = −8. Test −2: −8 − 12 − 8 − 12 = −40. Test 3: 27 − 27 + 12 − 12 = 0.'
    because: "2 and −2 fail; 3 gives 0, so 3 is a zero."
  - do: 'Divide x³ − 3x² + 4x − 12 by x − 3. Top row 1, −3, 4, −12. Bring down 1. 1 × 3 = 3, and −3 + 3 = 0. 0 × 3 = 0, and 4 + 0 = 4. 4 × 3 = 12, and −12 + 12 = 0. Bottom row: 1, 0, 4, 0.'
    because: Remainder 0 again. The quotient is x² + 0x + 4, that is, x² + 4.
  - do: 'Set x² + 4 = 0, with a = 1, b = 0, c = 4. Discriminant: 0 − 16 = −16, and √{−16} = 4i. So x = [[0 ± 4i|2]] = ±2i.'
    because: This finds the inputs that make the last quotient 0. The formula works when b = 0 too; 4i ÷ 2 = 2i.
  - do: 'Gather: −1, 3, 2i, −2i.'
    because: Two zeros from testing and two from the formula.
  a: |-
    x = −1
    x = 3
    x = 2i
    x = −2i
  check: 'Multiply back the pieces we found: (x + 1)(x − 3) = x² − 2x − 3, and (x² − 2x − 3)(x² + 4) = x^{4} + 4x² − 2x³ − 8x − 3x² − 12 = x^{4} − 2x³ + x² − 8x − 12, the starting polynomial. Also (2i)² + 4 = −4 + 4 = 0.'
  visual:
    kind: note
    params:
      lines:
      - x^{4} − 2x³ + x² − 8x − 12
      - 'divide by x + 1: bottom row 1, −3, 4, −12, 0'
      - x³ − 3x² + 4x − 12
      - 'divide by x − 3: bottom row 1, 0, 4, 0'
      - x² + 4
      - 'formula: x = 2i or x = −2i'
    caption: Two successful tests take the top power from 4 down to 2, and the formula finishes.
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-6-two-zeros-to-find-before-the-formula
  asks: Find every zero, counting repeats.
  plan: Find a zero, divide it out, and repeat; finish the quadratic and keep all roots.
- title: 'rung 7: fractions, two divisions and square roots'
  q: 'Find every zero of f(x) = 3x^{4} − 11x³ + 2x² + 14x + 4, real or complex: every input that makes the output 0.'
  steps:
  - do: 'List: the factors of 4 are 1, 2, 4, and the factors of 3 are 1 and 3. Candidates: ±1, ±2, ±4, ±[[1|3]], ±[[2|3]], ±[[4|3]].'
    because: Each candidate is ±[[factor of 4|factor of 3]]; dividing by 3 gives the thirds.
  - do: 'Test 1: 3 − 11 + 2 + 14 + 4 = 12. Test −1: 3 + 11 + 2 − 14 + 4 = 6.'
    because: 'Neither is 0, so cross off 1 and −1. For −1 the odd powers flip sign: −11x³ becomes +11 and 14x becomes −14.'
  - do: 'Test 2. Top row 3, −11, 2, 14, 4. Bring down 3. 3 × 2 = 6, and −11 + 6 = −5. −5 × 2 = −10, and 2 + (−10) = −8. −8 × 2 = −16, and 14 + (−16) = −2. −2 × 2 = −4, and 4 + (−4) = 0. Bottom row: 3, −5, −8, −2, 0.'
    because: 'Remainder 0: 2 is a zero, and the quotient is 3x³ − 5x² − 8x − 2.'
  - do: 'Make a new list from the quotient: the factors of 2 over the factors of 3 give ±1, ±2, ±[[1|3]], ±[[2|3]]. Cross off 1 and −1 at once. Test 2 again: 24 − 20 − 16 − 2 = −14. Test −2: −24 − 20 + 16 − 2 = −30.'
    because: The list shrank because the constant term is now −2. A number that failed on f fails on the quotient too, since every zero of the quotient is a zero of f. 2 gets a second test because a zero can repeat; it fails here, and so does −2.
  - do: 'Test the thirds. [[1|3]] gives the bottom row 3, −4, −[[28|3]], −[[46|9]], so its remainder is not 0. Try −[[1|3]]: top row 3, −5, −8, −2. Bring down 3. 3 × (−[[1|3]]) = −1, and −5 + (−1) = −6. −6 × (−[[1|3]]) = 2, and −8 + 2 = −6. −6 × (−[[1|3]]) = 2, and −2 + 2 = 0. Bottom row: 3, −6, −6, 0.'
    because: 'Remainder 0: −[[1|3]] is a zero, and the quotient is 3x² − 6x − 6.'
  - do: 'Divide by 3: solve x² − 2x − 2 = 0.'
    because: Every coefficient of 3x² − 6x − 6 is a multiple of 3, and dividing both sides by 3 keeps the same solutions.
  - do: 'a = 1, b = −2, c = −2. Discriminant: 4 − 4(1)(−2) = 4 + 8 = 12, and √{12} = √{4·3} = 2√{3}. So x = [[2 ± 2√{3}|2]] = 1 ± √{3}.'
    because: This finds the inputs that make the last quotient 0; divide each term on top by 2.
  - do: 'Gather: 2, −[[1|3]], 1 + √{3}, 1 − √{3}.'
    because: Two zeros from testing and two from the formula.
  a: |-
    x = 2
    x = −[[1|3]]
    x = 1 + √{3} (≈ 2.73, rounded)
    x = 1 − √{3} (≈ −0.73, rounded)
  check: 'The bottom rows say f(x) = (x − 2)(x + [[1|3]])(3x² − 6x − 6). Move the 3 out of the last piece into the middle one: 3 × (x + [[1|3]]) = 3x + 1, so f(x) = (x − 2)(3x + 1)(x² − 2x − 2). Multiply: (x − 2)(3x + 1) = 3x² − 5x − 2, and (3x² − 5x − 2)(x² − 2x − 2) = 3x^{4} − 6x³ − 6x² − 5x³ + 10x² + 10x − 2x² + 4x + 4 = 3x^{4} − 11x³ + 2x² + 14x + 4, the starting polynomial.'
  visual:
    kind: note
    params:
      lines:
      - "3x^{4} − 11x³ + 2x² + 14x + 4"
      - 'divide by x − 2: bottom row 3, −5, −8, −2, 0'
      - "3x³ − 5x² − 8x − 2"
      - 'divide by x + [[1|3]]: bottom row 3, −6, −6, 0'
      - "3x² − 6x − 6, divided by 3: x² − 2x − 2"
      - 'formula: x = 1 ± √{3}'
    caption: Two divisions, one of them by a fraction, bring the top power down to 2; dividing out the 3 keeps the formula's numbers small.
  id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/rung-7-fractions-two-divisions-and-square-roots
  asks: Find every zero, counting repeats.
  plan: Find a zero, divide it out, and repeat; finish the quadratic and keep all roots.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/repeated-negative-zero
  title: 'Practice: a negative zero repeats'
  q: Find all real zeros of f(x) = x^{4} + 6x³ + 2x² − 42x − 63. State each multiplicity.
  steps:
  - do: Test c = −3. The first bottom row is 1, 3, −7, −21, 0.
    because: This candidate comes from factors of the constant over factors of the leading coefficient. Remainder 0 proves it is a zero.
  - do: Test −3 on the quotient. The next bottom row is 1, 0, −7, 0.
    because: Use the shorter row without its last remainder. A second remainder of 0 means the same factor occurs again.
  - do: After two divisions, f(x) = (x + 3)²(x² − 7).
    because: Keep both copies of the known factor. With a fractional zero, move the numerical scale into those factors.
  - do: 'Solve x² − 7 = 0: x = √{7} or x = −√{7}.'
    because: Both opposite numbers square to the same positive value.
  - do: The zero −3 counts twice. Each square root counts once.
    because: The last quadratic is nonzero at the repeated zero. The total 2 + 1 + 1 matches degree 4.
  a: |-
    x = −3, multiplicity 2
    x = √{7}
    x = −√{7}
  check: 'Expanding (x + 3)²(x² − 7) returns x^{4} + 6x³ + 2x² − 42x − 63. The factor for each listed zero vanishes; the two successive divisions also confirm the repeated factor. Equivalent exact forms count: list the zeros in any order, or use ± for a pair. For a repeated zero, give its multiplicity or list it twice. Write sqrt(2) for √{2} if typing; i√{2} and √{2}i mean the same number.'
  hints:
  - After a successful division, try the same number on the quotient before crossing it off.
  asks: Find repeated zeros and their multiplicities.
  plan: Test each successful zero again on the quotient, then solve what remains.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/repeated-fractional-zero
  title: 'Practice: a fractional zero repeats'
  q: Find all real zeros of f(x) = 4x^{4} − 12x³ − 11x² + 60x − 45. State each multiplicity.
  steps:
  - do: Test c = [[3|2]]. The first bottom row is 4, −6, −20, 30, 0.
    because: This candidate comes from factors of the constant over factors of the leading coefficient. Remainder 0 proves it is a zero.
  - do: Test [[3|2]] on the quotient. The next bottom row is 4, 0, −20, 0.
    because: Use the shorter row without its last remainder. A second remainder of 0 means the same factor occurs again.
  - do: After two divisions, f(x) = (2x − 3)²(x² − 5).
    because: Keep both copies of the known factor. With a fractional zero, move the numerical scale into those factors.
  - do: 'Solve x² − 5 = 0: x = √{5} or x = −√{5}.'
    because: Both opposite numbers square to the same positive value.
  - do: The zero [[3|2]] counts twice. Each square root counts once.
    because: The last quadratic is nonzero at the repeated zero. The total 2 + 1 + 1 matches degree 4.
  a: |-
    x = [[3|2]], multiplicity 2
    x = √{5}
    x = −√{5}
  check: 'Expanding (2x − 3)²(x² − 5) returns 4x^{4} − 12x³ − 11x² + 60x − 45. The factor for each listed zero vanishes; the two successive divisions also confirm the repeated factor. Equivalent exact forms count: list the zeros in any order, or use ± for a pair. For a repeated zero, give its multiplicity or list it twice. Write sqrt(2) for √{2} if typing; i√{2} and √{2}i mean the same number.'
  hints:
  - After a successful division, try the same number on the quotient before crossing it off.
  asks: Find repeated zeros and their multiplicities.
  plan: Test each successful zero again on the quotient, then solve what remains.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/even-quartic-real-and-nonreal
  title: 'Practice: finish both squared equations'
  q: Find every complex zero, including the real zeros, of f(x) = x^{4} − 5x² − 14.
  steps:
  - do: Set u = x². Then x^{4} = u², so solve u² − 5u − 14 = 0.
    because: The powers 4, 2 and 0 have the same pattern as a quadratic. Renaming x² makes that pattern visible.
  - do: (u − 7)(u + 2) = 0. Thus u − 7 = 0 or u + 2 = 0, giving u = 7 or u = −2.
    because: The factors multiply to the quadratic. A product equals zero when at least one factor equals zero. These are values of u; solve for x next.
  - do: x² = 7 gives ±√{7}; x² = −2 gives ±i√{2}.
    because: Replace u with x². Both signs are needed when taking square roots. A negative squared value uses i² = −1.
  - do: The factorization over real coefficients is (x² − 7)(x² + 2).
    because: It shows both squared equations together. Their four zeros account for degree 4.
  a: |-
    x = √{7}
    x = −√{7}
    x = i√{2}
    x = −i√{2}
  check: 'Expand (x² − 7)(x² + 2) to recover x^{4} − 5x² − 14. Squaring each listed zero gives one of the two solved u values, so substitution makes a factor 0. Equivalent exact forms count: list the zeros in any order, or use ± for a pair. For a repeated zero, give its multiplicity or list it twice. Write sqrt(2) for √{2} if typing; i√{2} and √{2}i mean the same number.'
  hints:
  - Rename x² as u, solve the quadratic in u, then solve each equation x² = u.
  asks: Solve a quartic made of x to the fourth, x squared, and a constant.
  plan: Solve for x squared first, then take both square roots of each value.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/even-quartic-four-real-zeros
  title: 'Practice: four irrational real zeros'
  q: Find every complex zero, including the real zeros, of f(x) = 2x^{4} − 13x² + 15.
  steps:
  - do: Set u = x². Then x^{4} = u², so solve 2u² − 13u + 15 = 0.
    because: The powers 4, 2 and 0 have the same pattern as a quadratic. Renaming x² makes that pattern visible.
  - do: (u − 5)(2u − 3) = 0. Thus u − 5 = 0 or 2u − 3 = 0, giving u = 5 or u = 3/2.
    because: The factors multiply to the quadratic. A product equals zero when at least one factor equals zero. These are values of u; solve for x next.
  - do: x² = 5 gives ±√{5}; x² = 3/2 gives ±√{3/2} = ±[[√{6}|2]].
    because: Replace u with x². Both signs are needed when taking square roots. A negative squared value uses i² = −1.
  - do: The factorization over real coefficients is (x² − 5)(2x² − 3).
    because: It shows both squared equations together. Their four zeros account for degree 4.
  a: |-
    x = √{5}
    x = −√{5}
    x = [[√{6}|2]]
    x = −[[√{6}|2]]
  check: 'Expand (x² − 5)(2x² − 3) to recover 2x^{4} − 13x² + 15. Squaring each listed zero gives one of the two solved u values, so substitution makes a factor 0. Equivalent exact forms count: list the zeros in any order, or use ± for a pair. For a repeated zero, give its multiplicity or list it twice. Write sqrt(2) for √{2} if typing; i√{2} and √{2}i mean the same number.'
  hints:
  - Rename x² as u, solve the quadratic in u, then solve each equation x² = u.
  asks: Solve a quartic made of x to the fourth, x squared, and a constant.
  plan: Solve for x squared first, then take both square roots of each value.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/volume-width
  title: 'Practice: solve for a width'
  q: A rectangular box has a volume of 189 cubic units. Its length is 4 units more than its width. Its height is three times its width. Find the width, the length and the height.
  steps:
  - do: Let w be the width. Then the length is w + 4 and the height is 3w, with w > 0.
    because: Both other lengths are described from one length, so one letter covers all three. A length must be positive.
  - do: The three lengths multiply to the volume, so w(w + 4)(3w) = 189.
    because: The volume of a box is width × length × height. The order of the three does not change the product.
  - do: w · 3w = 3w², and 3w²(w + 4) = 3w³ + 12w². So 3w³ + 12w² = 189, which gives 3w³ + 12w² − 189 = 0.
    because: Multiply out the left side, then subtract the volume from both sides so one side is 0. Now the unknown length is a zero of a polynomial.
  - do: 'Divide every term by 3: w³ + 4w² − 63 = 0. Test whole numbers that divide 63. w = 1 gives 1 + 4 − 63 = −58. w = 3 gives 27 + 36 − 63 = 0.'
    because: Dividing an equation by 3 keeps its solutions and makes the numbers smaller. By the Rational Zero Theorem, a whole-number zero must divide the constant 63.
  - do: Synthetic division at 3 on 1, 4, 0, −63 gives the bottom row 1, 7, 21, 0. The other factor is w² + 7w + 21.
    because: Remainder 0 confirms the zero. The quotient holds any other solutions.
  - do: For w² + 7w + 21 the discriminant is 7² − 4(1)(21) = 49 − 84 = −35. So w = 3 is the only real solution.
    because: A negative discriminant means the quadratic has no real zeros. A length must be a real positive number.
  - do: Width 3. Length 3 + 4 = 7. Height 3 · 3 = 9.
    because: The question asks for all three lengths, not only the letter.
  a: |-
    Width: 3
    Length: 7
    Height: 9
  check: "3 × 7 × 9 = 189, the given volume. The length 7 is 4 more than the width 3, and the height 9 is three times 3."
  hints:
  - Call the width w. Write the length and the height from the words, multiply the three, and set the product equal to the volume.
  asks: Find the dimensions from a volume.
  plan: Write a product of three lengths, solve the volume equation, and keep physical dimensions.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/ladder/volume-height
  title: 'Practice: solve for a height'
  q: A rectangular box has a volume of 216 cubic units. Its width is 2 units more than its height. Its length is 5 units more than its height. Find the width, the length and the height.
  steps:
  - do: Let h be the height. Then the width is h + 2 and the length is h + 5, with h > 0.
    because: Both other lengths are described from one length, so one letter covers all three. A length must be positive.
  - do: The three lengths multiply to the volume, so h(h + 2)(h + 5) = 216.
    because: The volume of a box is width × length × height. The order of the three does not change the product.
  - do: (h + 2)(h + 5) = h² + 7h + 10, and h(h² + 7h + 10) = h³ + 7h² + 10h. So h³ + 7h² + 10h = 216, which gives h³ + 7h² + 10h − 216 = 0.
    because: Multiply out the left side, then subtract the volume from both sides so one side is 0. Now the unknown length is a zero of a polynomial.
  - do: Test whole numbers that divide 216. h = 1 gives 1 + 7 + 10 − 216 = −198. h = 2 gives 8 + 28 + 20 − 216 = −160. h = 3 gives 27 + 63 + 30 − 216 = −96. h = 4 gives 64 + 112 + 40 − 216 = 0.
    because: By the Rational Zero Theorem, a whole-number zero must divide the constant 216. Test the small ones first.
  - do: Synthetic division at 4 on 1, 7, 10, −216 gives the bottom row 1, 11, 54, 0. The other factor is h² + 11h + 54.
    because: Remainder 0 confirms the zero. The quotient holds any other solutions.
  - do: For h² + 11h + 54 the discriminant is 11² − 4(1)(54) = 121 − 216 = −95. So h = 4 is the only real solution.
    because: A negative discriminant means the quadratic has no real zeros. A length must be a real positive number.
  - do: Height 4. Width 4 + 2 = 6. Length 4 + 5 = 9.
    because: The question asks for all three lengths, not only the letter.
  a: |-
    Width: 6
    Length: 9
    Height: 4
  check: "6 × 9 × 4 = 216, the given volume. The width 6 is 2 more than the height 4, and the length 9 is 5 more than 4."
  hints:
  - Call the height h. Write the width and the length from the words, multiply the three, and set the product equal to the volume.
  asks: Find the dimensions from a volume.
  plan: Write a product of three lengths, solve the volume equation, and keep physical dimensions.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/flash/a-test-on-the-number-c
  q: A test on the number c gives a remainder of 0. What does that tell you, and what do you do next?
  a: |-
    It tells you c is a zero, the same as f(c) = 0. The key turned.
    Record c, then switch to the quotient in the bottom row. That smaller polynomial is the one you work on from then on.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/flash/when-do-you-stop-testing-candidates
  q: When do you stop testing candidates and bring out the quadratic formula?
  a: When the quotient is a quadratic, meaning its top power is x². The box is now small enough for the master key. The quadratic formula gives its last two zeros, real or not.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/flash/how-do-you-build-the-list
  q: How do you build the list of candidates to test?
  a: Write every ±[[factor of the constant term|factor of the leading coefficient]], without repeats. This is the ring of keys. No rational zero sits off this list.
- id: college-algebra/zeros-of-polynomial-functions/finding-every-zero-step-by-step/flash/you-found-one-zero-by-testing
  q: You found one zero by testing, and the quadratic formula gave two more. What goes in the final answer?
  a: 'All three: the zero found by testing plus the formula''s two. The tempting mistake is to write only the formula''s two and leave the first zero behind.'
```

## What to keep

- Test tasks: find every zero of a cubic or quartic, detect repeated factors, solve an equation in x², and turn a volume model into a zero search.
