---
id: "89ccae8a-7da7-51e5-a952-59fc6a467bdb"
slug: building-a-polynomial-from-its-zeros
title: Building a polynomial from its zeros
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros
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
    claim: 'The Linear Factorization Theorem: a polynomial of degree n has n factors of the form x − c, c a complex number, times its leading coefficient.'
---

# Building a polynomial from its zeros

## In plain words

**The big picture:** Build a polynomial by turning each zero into a factor. Use the conjugate pairs from the previous lesson, then use a given point to find the multiplier. The final lesson checks possible positive and negative zero counts from the coefficient signs.

Think of zeros as tent stakes. They fix where the graph meets the ground, but leave its height free. Each zero gives a factor. A nonzero multiplier sets the height, and a point away from the zeros determines that multiplier.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: -2
  b: 1
  h: -1
  k: 8
  xr:
  - -5
  - 3
  yr:
  - -6
  - 10
  compare:
    fn: square
    a: 1
    b: 1
    h: -1
    k: -4
  points:
  - - -3
    - 0
    - −3
  - - 1
    - 0
    - "1"
  - - 0
    - 6
    - (0, 6)
  - - 0
    - -3
    - (0, −3)
caption: Both curves cross the x axis at −3 and 1, but only the solid one, −2(x − 1)(x + 3), passes through (0, 6).
```

![The graph of y = −2(x + 1)² + 8 for x from −5 to 3, solid, beside y = (x + 1)² − 4, dashed.](./assets/diagrams/building-a-polynomial-from-its-zeros-picture-1.svg)

## Why it works

The Factor Theorem turns each zero c into a factor x − c. Multiplying by a nonzero constant preserves those zeros. Substituting a point gives an equation for that constant. Conjugate factors multiply to (x − p)² + q², so their imaginary terms cancel and leave real coefficients.

## The rule

A polynomial of degree n whose zeros are exactly c_{1}, c_{2}, ..., c_{n}, each listed as often as its multiplicity, has the form f(x) = a(x − c_{1})(x − c_{2}) ... (x − c_{n}), where a is any nonzero number. [src:openstax] With real coefficients, a complex conjugate pair p + qi and p − qi contributes the factor (x − p)² + q². A point (x_{0}, y_{0}) on the graph that is not a zero fixes a: solve y_{0} = a(x_{0} − c_{1})(x_{0} − c_{2}) ... (x_{0} − c_{n}).

## How to do it

1. Build the degree 3 polynomial with real coefficients, zeros 3 and 1 + 2i, and point (0, −30). The complex conjugate pairs rule adds 1 − 2i; the three zeros fill the required degree.
2. Use the Factor Theorem to turn zero 3 into x − 3. For the pair, use the conjugate-factor rule: (x − 1)² + 2² = x² − 2x + 5. Multiplying conjugates removes i because i² = −1.
3. Write f(x) = a(x − 3)(x² − 2x + 5), with a nonzero. The linear factorization rule allows this multiplier because multiplying by a nonzero number preserves the zeros.
4. Use the given point to substitute x = 0 and f(x) = −30: −30 = a(−3)(5) = −15a. Divide both sides by −15 to get a = 2. The point fixes the multiplier left open by the zeros.
5. Give the factored form 2(x − 3)(x² − 2x + 5). The question also asks for standard form, so distribute and collect like powers: f(x) = 2x³ − 10x² + 22x − 30.
6. Check every condition. The degree is 3 and the coefficients are real. Synthetic division with input 3 gives remainder 0 and quotient 2x² − 4x + 10; the quadratic formula gives its zeros 1 ± 2i. Finally f(0) = −30, so the zeros and point agree with the question.

## Table

```quarry-table
head:
- Given zero or zeros
- Factor to write
- Plug the zero in
rows:
- - "4"
  - (x − 4)
  - "4 − 4 = 0"
- - −3
  - (x + 3)
  - −3 + 3 = 0
- - "0"
  - x
  - "0"
- - '[[1|2]]'
  - (x − [[1|2]]), or (2x − 1) with the 2 absorbed into a
  - "2 · [[1|2]] − 1 = 0"
- - "5 with multiplicity 2"
  - (x − 5)²
  - (5 − 5)² = 0
- - "3i and −3i"
  - x² + 9
  - (3i)² + 9 = −9 + 9 = 0
- - "1 + 2i and 1 − 2i"
  - (x − 1)² + 4
  - (2i)² + 4 = −4 + 4 = 0
```

## Worked example

```quarry-example
title: A cubic from a real zero, a complex zero and a point
q: Find the polynomial f(x) of degree 3 with real coefficients that has zeros 3 and 1 + 2i and whose graph passes through (0, −30). Give it in factored form and in standard form.
steps:
- do: Say what is asked. Two zeros are given, the degree must be 3, the coefficients must be real numbers, and the input 0 must give the output −30. Find the one polynomial that does all of that.
  because: 'Knowing the target tells you when you are finished: three zeros, no i left in the answer, and f(0) = −30.'
- do: Add the missing zero 1 − 2i. The full list is 3, 1 + 2i, 1 − 2i.
  because: Nonreal zeros of a polynomial with real coefficients come as a complex conjugate pair, so 1 + 2i brings 1 − 2i with it. That makes three zeros, which matches degree 3.
- do: 'Turn the real zero into a factor: 3 gives (x − 3).'
  because: 'By the Factor Theorem, 3 is a zero exactly when (x − 3) is a factor. Plug 3 in to see it: 3 − 3 = 0.'
- do: Turn the pair into one factor. Here p = 1 and q = 2, so the factor is (x − 1)² + 2² = (x − 1)² + 4.
  because: (x − (1 + 2i))(x − (1 − 2i)) = ((x − 1) − 2i)((x − 1) + 2i) = (x − 1)² − (2i)² = (x − 1)² − 4i² = (x − 1)² + 4, since i² = −1.
- do: 'Expand it: (x − 1)² + 4 = x² − 2x + 1 + 4 = x² − 2x + 5.'
  because: (x − 1)² means (x − 1)(x − 1) = x² − x − x + 1 = x² − 2x + 1. Then add the 4.
- do: 'Put an unknown number a in front: f(x) = a(x − 3)(x² − 2x + 5).'
  because: The zeros do not fix the height of the graph. Multiplying by any nonzero a keeps every zero, so a stays unknown until the point is used.
- do: 'Use the point (0, −30): replace x with 0 and f(x) with −30. This gives −30 = a(0 − 3)(0² − 2 · 0 + 5) = a(−3)(5) = −15a.'
  because: The point says the input 0 gives the output −30. This step turns that fact into an equation whose only unknown is a.
- do: 'Solve −15a = −30 by dividing both sides by −15: a = 2.'
  because: 'Dividing undoes multiplying, and a negative divided by a negative is positive. Plug back to confirm: −15 · 2 = −30, which matches.'
- do: 'Write the factored form: f(x) = 2(x − 3)(x² − 2x + 5).'
  because: 'Every piece is now known: the factor from the real zero, the factor from the pair, and the number in front.'
- do: 'Multiply the brackets: (x − 3)(x² − 2x + 5) = x³ − 2x² + 5x − 3x² + 6x − 15 = x³ − 5x² + 11x − 15.'
  because: 'Multiply x by each of the three terms, then −3 by each of the three terms, then combine like terms: −2x² − 3x² = −5x² and 5x + 6x = 11x.'
- do: 'Multiply by a = 2: f(x) = 2x³ − 10x² + 22x − 30.'
  because: Saving a for last keeps the numbers small while the brackets are multiplied.
a: |-
  Factored form: f(x) = 2(x − 3)(x² − 2x + 5)
  Standard form: f(x) = 2x³ − 10x² + 22x − 30
check: Run the search forward on the answer. Synthetic division of 2, −10, 22, −30 by 3 gives the bottom row 2, −4, 10, 0. The remainder is 0, so 3 is a zero. The quotient is 2x² − 4x + 10 = 2(x² − 2x + 5), and the quadratic formula on x² − 2x + 5 gives x = [[2 ± √{4 − 20}|2]] = [[2 ± √{−16}|2]] = [[2 ± 4i|2]] = 1 ± 2i. The constant term −30 is f(0), so the graph passes through (0, −30).
visual:
  kind: machine
  params:
    input: "0"
    rule: "2(x − 3)(x² − 2x + 5)"
    output: −30
  caption: The finished polynomial must turn the input 0 into the output −30, and it does.
id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/example
asks: Build a polynomial from zeros and a point.
plan: Build the factors, use the point to find the multiplier, and expand if asked.
```

## The trap

Wrong: assume the multiplier is one. Right: use the given point to find it.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Two parabolas both cross the x axis at −1 and 3. The dashed one is (x + 1)(x − 3). The solid one is −1 times that, the same curve flipped over. Same stakes, different tents. Now suppose you are told the graph passes through (1, 4). At x = 1 the dashed curve sits at (2)(−2) = −4, and the solid one sits at 4. Only the solid curve qualifies, so a = −1.
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      b: 1
      h: 1
      k: 4
      xr:
      - -3
      - 5
      yr:
      - -6
      - 6
      compare:
        fn: square
        a: 1
        b: 1
        h: 1
        k: -4
      points:
      - - -1
        - 0
        - −1
      - - 3
        - 0
        - "3"
      - - 1
        - 4
        - (1, 4)
      - - 1
        - -4
        - (1, −4)
    caption: The zeros −1 and 3 are shared, and the point (1, 4) picks the solid curve with a = −1.
- label: As a story
  text: Put a drawing in an editor and stretch it to double height, measured up from the bottom edge, while every left-to-right position stays put. Every height doubles. The places where the drawing touches the bottom edge do not move, because double of zero is still zero. The number a is the zoom setting. The zeros tell you where the drawing touches the edge. One measured height that is not zero tells you the zoom.
- label: With small numbers
  text: Take zeros 2 and 5. The product is (x − 2)(x − 5). At x = 2 it is (0)(−3) = 0. At x = 5 it is (3)(0) = 0. Now put 7 in front. At x = 2 you get 7 · 0 = 0, and at x = 5 you get 7 · 0 = 0. The zeros did not move. At x = 3 the bare product is (1)(−2) = −2, and with the 7 it is −14. So a changes every height except the heights at the zeros.
- label: Why the pair loses its i
  text: 'Take the pair 2 + i and 2 − i. Their factors are (x − 2 − i) and (x − 2 + i). Call the shared part A = x − 2. The product is (A − i)(A + i) = A² − i² = A² − (−1) = A² + 1. Put A back: (x − 2)² + 1 = x² − 4x + 5. The i went in twice with opposite signs and came out as a plain + 1.'
```

## Ways to say and write it

```quarry-forms
words: f of x equals a, times x minus c one, times x minus c two, and so on, one bracket for each zero, and a repeated zero gets one bracket each time it repeats.
sentence: A polynomial whose zeros are exactly the given ones, each counted as often as its multiplicity, is a nonzero number a times one factor, x minus the zero, for each of them, and one point on the graph that is not a zero tells you a.
math:
- f(x) = a(x − c_{1})(x − c_{2}) ... (x − c_{n})
- zero c gives the factor (x − c)
- zeros p + qi and p − qi give the factor (x − p)² + q²
- 'point (x_{0}, y_{0}): y_{0} = a(x_{0} − c_{1})(x_{0} − c_{2}) ... (x_{0} − c_{n})'
analogy: The zeros are tent stakes that fix where the graph meets the ground. The point is one measured height that fixes how tall the tent stands.
visual:
  kind: note
  params:
    lines:
    - zero c gives the factor (x − c)
    - zeros p + qi and p − qi give (x − p)² + q²
    - f(x) = a · (all the factors)
    - plug in the point, solve for a
    - 'check: zeros give 0, the point gives its y'
  caption: 'The whole method fits on five lines: factors from zeros, a in front, a from the point, then check.'
```

## Strategy

```quarry-strategy
title: 'What it asks: Build a polynomial from zeros and a point.'
steps:
- List every zero with its multiplicity. Add conjugate partners when coefficients must be real.
- Write a factor x minus c for each zero; use a power for repeats.
- Multiply conjugate factors together and put an unknown nonzero multiplier in front.
- Substitute the given point and solve for the multiplier. Without a point or specified leading coefficient, choose a nonzero multiplier.
- Expand only if standard form is requested.
- Check each zero, the degree, and the given point.
flow:
- ask: Is a point given away from the zeros?
  "yes": Use it to find the multiplier.
  "no": Use the specified leading coefficient, or choose a nonzero multiplier if one is not specified.
```

## Going further

```quarry-parts
- title: Fractional zeros and a point
  plain: Zeros fix the places where the graph meets the axis. A point away from the axis fixes its height. Fractions in the zeros are easier to manage by clearing the denominators in the factors and keeping a separate multiplier.
  facts:
  - The zero p/q gives x − p/q, or qx − p with its extra scale absorbed into a.
  - A zero at 0 gives a factor x. A multiplicity of m gives m copies of its factor.
  - Least degree uses only the required factors. Use the point to find a after choosing those factors.
  visual:
    kind: note
    params:
      lines:
      - zeros −2/3, 0, 2/3
      - f(x) = ax(3x + 2)(3x − 2)
      - f(1) = 5a = 15 → a = 3
      - f(x) = 27x³ − 12x
    caption: Read the method from top to bottom.
  example:
    id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/parts/fractional-zeros-and-a-point/example
    title: Fractional zeros, zero, and a point
    q: Find a polynomial of least degree with zeros −2/3, 0 and 2/3 and passing through (1, 15). Give standard form.
    steps:
    - do: Write f(x) = ax(3x + 2)(3x − 2).
      because: Each zero contributes a factor. Clearing a denominator changes the numerical scale, so keep an unknown multiplier a.
    - do: At x = 1, the product of the factors is 5. Thus 15 = 5a.
      because: The point supplies both the input and the required output. Substitute into every factor before multiplying.
    - do: a = 3, so f(x) = 3x(3x + 2)(3x − 2).
      because: Divide both sides by the nonzero factor product to determine the multiplier.
    - do: '(3x + 2)(3x − 2) = 9x² − 4. Multiply by 3x: f(x) = 27x³ − 12x.'
      because: Multiply each term in one factor by each term in the next, combine equal powers, then apply the multiplier.
    - do: The least degree is 3.
      because: The required multiplicities total three; adding another factor would increase the degree.
    a: f(x) = 27x³ − 12x
    check: Putting x = 1 into the expanded answer gives 15. Each named zero makes its factor 0. The leading coefficient also equals a times the product of the factors’ leading coefficients.
    hints:
    - Use x for a zero at 0. Replace a zero p/q by the factor qx − p, keeping an unknown multiplier.
    asks: Build a polynomial from fractional zeros and a point.
    plan: Clear factor denominators, solve for the multiplier using the point, then expand.
  counter:
  - wrong: After clearing denominators, call a the leading coefficient.
    why: The factors may begin with 3x, 4x or 5x. Their coefficients multiply the value of a.
    right: Find a using the point, then multiply all leading coefficients to get the final leading coefficient.
  tips:
  - 'Trick: clear denominators in the factors first, then use the point to find the new multiplier.'
  strategy:
    title: 'What it asks: Build a polynomial from fractional zeros and a point.'
    steps:
    - 'For a zero [[p|q]], write the factor (qx − p): the zero [[4|7]] gives (7x − 4). Use powers for repeats.'
    - Multiply the factors and put an unknown multiplier in front.
    - Substitute the given point and solve for the multiplier.
    - Expand the expression into descending powers if requested.
    - Check the point and all zeros. The leading coefficient includes the factors’ leading numbers.
```

## Common mistakes

```quarry-counter
- wrong: The zero is −3, so the factor is (x − 3).
  why: Plug −3 into (x − 3) and you get −6, not 0. That bracket belongs to the zero 3.
  right: The factor is (x − (−3)) = (x + 3). Plug −3 in and you get 0.
- wrong: Zeros 1 and −3 and the point (0, 6) are given, and the answer written is f(x) = (x − 1)(x + 3).
  why: At x = 0 this gives (−1)(3) = −3, not 6. The zeros are right but the height is wrong.
  right: Write f(x) = a(x − 1)(x + 3), solve −3a = 6 to get a = −2, and answer f(x) = −2(x − 1)(x + 3).
- wrong: A polynomial with real coefficients has the zero 2 + i, so f(x) = x − (2 + i) = x − 2 − i.
  why: The constant term −2 − i contains i, so the coefficients are not real. The conjugate zero was left out.
  right: Include 2 − i as well. The pair gives (x − 2)² + 1 = x² − 4x + 5.
- wrong: For the pair 1 + 2i and 1 − 2i, the factor is (x − 1)² − 4.
  why: (x − 1)² − 4 = x² − 2x − 3 = (x − 3)(x + 1), whose zeros are the real numbers 3 and −1. The sign of q² is wrong.
  right: The factor is (x − 1)² + 4 = x² − 2x + 5. The minus from the pattern meets i² = −1 and becomes a plus.
- wrong: Zeros 1 and −3 are given, and the point used to find a is (1, 0).
  why: The equation becomes 0 = a(0)(4), which is 0 = 0 for every a. A zero carries no information about height. This is a case where the rule does not apply.
  right: Use a point that is not on the x axis, such as (0, 6), which gives −3a = 6 and a = −2.
- wrong: −2(x − 1)(x + 3) = (−2x + 2)(−2x − 6).
  why: The −2 was multiplied into both brackets, which multiplies the product by (−2)(−2) = 4. Indeed (−2x + 2)(−2x − 6) = 4x² + 8x − 12.
  right: 'Multiply the brackets first, then by −2 once: −2(x² + 2x − 3) = −2x² − 4x + 6.'
```

## Tips

- Memory cue for signs: the bracket shows the opposite sign of the zero. Zero 4 gives (x − 4). Zero −4 gives (x + 4).
- Write a in front before doing anything else with the factors, even if you expect it to turn out to be 1.
- Find a while the polynomial is still factored. Plugging a point into brackets takes far less arithmetic than plugging into the multiplied out form.
- If the point has x = 0, every bracket collapses to its constant, so the equation for a is one multiplication.
- Shortcut for a pair p + qi and p − qi: the quadratic is x² − 2px + (p² + q²). For 1 + 2i and 1 − 2i that is x² − 2x + 5. The last number is always positive.
- Count the zeros, with multiplicity and with both members of each pair. The count must equal the degree.
- The phrase lowest degree means: use only the zeros you are forced to use. Without it, extra factors could be tacked on and the given zeros would still be zeros.
- When every bracket starts with a plain x or x², the number a ends up as the leading coefficient of the multiplied out polynomial. A bracket such as (2x − 1) multiplies that coefficient by 2.
- Two checks finish every problem: each zero gives 0, and the point gives its y value.

## Reminders

```quarry-remind
- skill: Factor Theorem
  text: c is a zero exactly when (x − c) is a factor. For f(x) = (x − 4)(x + 1), f(4) = (0)(5) = 0.
- skill: Linear Factorization Theorem
  text: A polynomial of degree n factors as a(x − c_{1})(x − c_{2}) ... (x − c_{n}) over the complex numbers. This lesson writes that same factorization starting from the zeros.
- skill: Complex conjugate pair
  text: Flip the sign of the i part only. The conjugate of 1 + 2i is 1 − 2i, and the conjugate of 3i is −3i.
- skill: Multiplicity
  text: A zero with multiplicity 2 appears as a factor twice. (x − 5)² has the zero 5 counted two times.
- skill: i squared
  text: i² = −1, so (3i)² = 9i² = −9.
- skill: Difference of squares
  text: (A − B)(A + B) = A² − B². For example (x − 5)(x + 5) = x² − 25.
- skill: Expanding a square
  text: (x − 1)² = (x − 1)(x − 1) = x² − 2x + 1. It is not x² + 1 and not x² − 1.
- skill: Subtracting a negative
  text: x − (−3) = x + 3. Two minus signs side by side make a plus.
- skill: Solving a one step equation
  text: 'To undo a multiplication, divide both sides by the same number: −15a = −30 becomes a = 2. A negative divided by a negative is positive.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: two whole number zeros, number in front is 1'
  q: Write the polynomial of degree 2 with leading coefficient 1 whose zeros are 2 and −3.
  steps:
  - do: Say what is asked. The inputs 2 and −3 must both give the output 0, and the number in front is 1.
    because: A zero is an input whose output is 0.
  - do: 'Write the factors: 2 gives (x − 2), and −3 gives (x − (−3)) = (x + 3).'
    because: 'The Factor Theorem turns a zero c into the factor (x − c), and subtracting a negative is adding. Plug in to see it: 2 − 2 = 0 and −3 + 3 = 0.'
  - do: Write f(x) = (x − 2)(x + 3).
    because: The leading coefficient is given as 1, and 1 times anything changes nothing.
  - do: 'Multiply: x · x = x², x · 3 = 3x, −2 · x = −2x, −2 · 3 = −6. Add them: x² + 3x − 2x − 6 = x² + x − 6.'
    because: Each term of the first bracket multiplies each term of the second, as the four cells of the picture show. Then 3x − 2x = x.
  a: f(x) = (x − 2)(x + 3) = x² + x − 6
  check: f(2) = 4 + 2 − 6 = 0 and f(−3) = 9 − 3 − 6 = 0. Both zeros work, and the x² term has coefficient 1.
  visual:
    kind: area
    params:
      rows:
      - x
      - −2
      cols:
      - x
      - "+3"
      cells:
      - - x²
        - "3x"
      - - −2x
        - −6
    caption: The four cells are the four products, and the two middle cells combine to x.
  id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/rung-1-two-whole-number-zeros-number-in-front-is-1
  asks: Build the requested polynomial with the given leading coefficient.
  plan: Use the zeros, repeats and required conjugates to build factors; apply the leading coefficient and expand.
- title: 'Rung 2: two zeros and a point'
  q: Find the polynomial of degree 2 with zeros 1 and −3 whose graph passes through (0, 6).
  steps:
  - do: Say what is asked. The inputs 1 and −3 give the output 0, and the input 0 gives the output 6.
    because: The zeros give the factors, and the point will give the number in front.
  - do: 'Write the factors: (x − 1) and (x + 3).'
    because: 'Zero c gives (x − c). Plug in: 1 − 1 = 0 and −3 + 3 = 0.'
  - do: Write f(x) = a(x − 1)(x + 3).
    because: The number in front is not given, so it stays as the unknown a.
  - do: 'Use the point (0, 6): 6 = a(0 − 1)(0 + 3) = a(−1)(3) = −3a.'
    because: Replacing x with 0 and f(x) with 6 makes an equation with a as the only unknown.
  - do: 'Divide both sides by −3: a = −2.'
    because: 'A positive divided by a negative is negative. Plug back to confirm: −3 · (−2) = 6.'
  - do: 'Write f(x) = −2(x − 1)(x + 3). Multiply out: (x − 1)(x + 3) = x² + 3x − x − 3 = x² + 2x − 3, then −2(x² + 2x − 3) = −2x² − 4x + 6.'
    because: Brackets first, then a. The −2 multiplies all three terms once each.
  a: f(x) = −2(x − 1)(x + 3) = −2x² − 4x + 6
  check: f(1) = −2 − 4 + 6 = 0, f(−3) = −18 + 12 + 6 = 0, and f(0) = 6. Both zeros and the point work.
  visual:
    kind: balance
    params:
      left: −3a
      right: "6"
    caption: Dividing both sides by −3 keeps the scale level and leaves a = −2.
  id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/rung-2-two-zeros-and-a-point
  asks: Build a polynomial from zeros and a point.
  plan: Build the factors, use the point to find the multiplier, and expand if asked.
- title: 'Rung 3: a zero that counts twice'
  q: Find the polynomial of degree 3 whose zeros are −1 with multiplicity 2 and 2, and whose graph passes through (1, −12).
  steps:
  - do: Say what is asked. The zero −1 is counted two times, the zero 2 once, and the input 1 gives the output −12.
    because: Two plus one makes three zeros, which matches degree 3.
  - do: 'Write the factors: −1 with multiplicity 2 gives (x + 1)², and 2 gives (x − 2).'
    because: Multiplicity 2 means the factor appears twice, and (x + 1)(x + 1) is written (x + 1)².
  - do: Write f(x) = a(x + 1)²(x − 2).
    because: The number in front is unknown until the point is used.
  - do: 'Use the point (1, −12): −12 = a(1 + 1)²(1 − 2) = a(4)(−1) = −4a.'
    because: (1 + 1)² = 2² = 4 and 1 − 2 = −1. The point becomes an equation for a.
  - do: 'Divide both sides by −4: a = 3.'
    because: 'A negative divided by a negative is positive. Plug back to confirm: −4 · 3 = −12.'
  - do: 'Write f(x) = 3(x + 1)²(x − 2). Multiply out: (x + 1)² = x² + 2x + 1, then (x² + 2x + 1)(x − 2) = x³ − 2x² + 2x² − 4x + x − 2 = x³ − 3x − 2, then times 3 gives 3x³ − 9x − 6.'
    because: 'The x² terms cancel: −2x² + 2x² = 0. And −4x + x = −3x.'
  a: f(x) = 3(x + 1)²(x − 2) = 3x³ − 9x − 6
  check: f(1) = 3 − 9 − 6 = −12, so the point works. Synthetic division of 3, 0, −9, −6 by −1 gives the bottom row 3, −3, −6, 0. Dividing 3, −3, −6 by −1 again gives 3, −6, 0. Two remainders of 0 confirm that −1 counts twice, and the last quotient 3x − 6 is zero at x = 2.
  id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/rung-3-a-zero-that-counts-twice
  asks: Build a polynomial from zeros and a point.
  plan: Build the factors, use the point to find the multiplier, and expand if asked.
- title: 'Rung 4: one complex zero, real coefficients'
  q: Find the polynomial of lowest degree with real coefficients and leading coefficient 1 that has 2 + i as a zero.
  steps:
  - do: Say what is asked. The input 2 + i must give the output 0, no i may appear in the coefficients, and no extra zeros should be added beyond what is forced.
    because: Lowest degree means using only the zeros you must use.
  - do: Add the conjugate 2 − i to the list.
    because: With real coefficients, a nonreal zero always arrives as a complex conjugate pair.
  - do: 'Write the pair as one factor with p = 2 and q = 1: (x − 2)² + 1² = (x − 2)² + 1.'
    because: (x − 2 − i)(x − 2 + i) = (x − 2)² − i² = (x − 2)² + 1, since i² = −1.
  - do: 'Expand: (x − 2)² + 1 = x² − 4x + 4 + 1 = x² − 4x + 5.'
    because: (x − 2)(x − 2) = x² − 2x − 2x + 4 = x² − 4x + 4.
  - do: Write f(x) = x² − 4x + 5.
    because: The leading coefficient is given as 1, so a = 1.
  a: f(x) = x² − 4x + 5
  check: 'Solve x² − 4x + 5 = 0 with the quadratic formula: x = [[4 ± √{16 − 20}|2]] = [[4 ± √{−4}|2]] = [[4 ± 2i|2]] = 2 ± i. The zeros are 2 + i and 2 − i, as required.'
  id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/rung-4-one-complex-zero-real-coefficients
  asks: Build the requested polynomial with the given leading coefficient.
  plan: Use the zeros, repeats and required conjugates to build factors; apply the leading coefficient and expand.
- title: 'Rung 5: degree 4, a pair, and a fraction in front'
  q: Find the polynomial f(x) of degree 4 with real coefficients that has zeros −1, 2 and 3i and satisfies f(1) = 10.
  steps:
  - do: Say what is asked. Three zeros are given, the coefficients are real, and f(1) = 10 means the input 1 gives the output 10, which is the point (1, 10).
    because: A statement like f(1) = 10 is a point on the graph written another way.
  - do: Add the conjugate −3i. The list is −1, 2, 3i, −3i.
    because: "3i is 0 + 3i, so its conjugate is 0 − 3i. Four zeros match degree 4."
  - do: 'Write the factors: (x + 1), (x − 2), and for the pair with p = 0 and q = 3, (x − 0)² + 3² = x² + 9.'
    because: Each real zero c gives (x − c), and the pair gives (x − p)² + q².
  - do: Write f(x) = a(x + 1)(x − 2)(x² + 9).
    because: The number in front is unknown until the point is used.
  - do: 'Use the point (1, 10): 10 = a(1 + 1)(1 − 2)(1² + 9) = a(2)(−1)(10) = −20a.'
    because: Replace x with 1 in every bracket and f(x) with 10. Then 2 · (−1) · 10 = −20.
  - do: 'Divide both sides by −20: a = [[10|−20]] = −[[1|2]].'
    because: 'Divide top and bottom by 10 to reduce the fraction. Plug back to confirm: −20 · (−[[1|2]]) = 10.'
  - do: Write f(x) = −[[1|2]](x + 1)(x − 2)(x² + 9).
    because: This is the factored form with every piece known.
  - do: 'Multiply the brackets: (x + 1)(x − 2) = x² − x − 2, then (x² − x − 2)(x² + 9) = x^{4} + 9x² − x³ − 9x − 2x² − 18 = x^{4} − x³ + 7x² − 9x − 18.'
    because: Multiply each of the three terms by x² and by 9, then combine 9x² − 2x² = 7x².
  - do: 'Multiply every term by −[[1|2]]: f(x) = −[[1|2]]x^{4} + [[1|2]]x³ − [[7|2]]x² + [[9|2]]x + 9.'
    because: Half of each coefficient, with every sign flipped. Half of −18 with the sign flipped is 9.
  a: |-
    Factored form: f(x) = −[[1|2]](x + 1)(x − 2)(x² + 9)
    Standard form: f(x) = −[[1|2]]x^{4} + [[1|2]]x³ − [[7|2]]x² + [[9|2]]x + 9
  check: From the standard form, f(1) = −[[1|2]] + [[1|2]] − [[7|2]] + [[9|2]] + 9 = 0 + 1 + 9 = 10. The bracket product x^{4} − x³ + 7x² − 9x − 18 gives 1 + 1 + 7 + 9 − 18 = 0 at x = −1 and 16 − 8 + 28 − 18 − 18 = 0 at x = 2. At x = 3i the factor x² + 9 is (3i)² + 9 = −9 + 9 = 0, so f(3i) = 0, and the same holds at −3i.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -1
      - 1
      - 2
      "y":
      - 0
      - 10
      - 0
      solve: 0
    caption: The two 0s in the output row sit under the real zeros −1 and 2, and the 10 sits under the input 1.
  id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/rung-5-degree-4-a-pair-and-a-fraction-in-front
  asks: Build a polynomial from zeros and a point.
  plan: Build the factors, use the point to find the multiplier, and expand if asked.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/fractional-zeros-point
  title: 'Practice: clear the denominators in the factors'
  q: Find a polynomial of least degree with zeros −3/4, 0 and 3/4 and passing through (1, 14). Give standard form.
  steps:
  - do: Write f(x) = ax(4x + 3)(4x − 3).
    because: Each zero contributes a factor. Clearing a denominator changes the numerical scale, so keep an unknown multiplier a.
  - do: At x = 1, the product of the factors is 7. Thus 14 = 7a.
    because: The point supplies both the input and the required output. Substitute into every factor before multiplying.
  - do: a = 2, so f(x) = 2x(4x + 3)(4x − 3).
    because: Divide both sides by the nonzero factor product to determine the multiplier.
  - do: '(4x + 3)(4x − 3) = 16x² − 9. Multiply by 2x: f(x) = 32x³ − 18x.'
    because: Multiply each term in one factor by each term in the next, combine equal powers, then apply the multiplier.
  - do: The least degree is 3.
    because: The required multiplicities total three; adding another factor would increase the degree.
  a: f(x) = 32x³ − 18x
  check: Putting x = 1 into the expanded answer gives 14. Each named zero makes its factor 0. The leading coefficient also equals a times the product of the factors’ leading coefficients.
  hints:
  - Use x for a zero at 0. Replace a zero p/q by the factor qx − p, keeping an unknown multiplier.
  asks: Build a polynomial from fractional zeros and a point.
  plan: Clear factor denominators, solve for the multiplier using the point, then expand.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/fractional-repeated-zero-point
  title: 'Practice: a fractional zero counted twice'
  q: Find a polynomial of least degree with zeros −2/5 with multiplicity 2, and 1 and passing through (0, −12). Give standard form.
  steps:
  - do: Write f(x) = a(5x + 2)²(x − 1).
    because: Each zero contributes a factor. Clearing a denominator changes the numerical scale, so keep an unknown multiplier a.
  - do: At x = 0, the product of the factors is −4. Thus −12 = −4a.
    because: The point supplies both the input and the required output. Substitute into every factor before multiplying.
  - do: a = 3, so f(x) = 3(5x + 2)²(x − 1).
    because: Divide both sides by the nonzero factor product to determine the multiplier.
  - do: '(5x + 2)² = 25x² + 20x + 4. Multiply by x − 1: 25x³ − 5x² − 16x − 4. Multiply by 3: f(x) = 75x³ − 15x² − 48x − 12.'
    because: Multiply each term in one factor by each term in the next, combine equal powers, then apply the multiplier.
  - do: The least degree is 3.
    because: The required multiplicities total three; adding another factor would increase the degree.
  a: f(x) = 75x³ − 15x² − 48x − 12
  check: Putting x = 0 into the expanded answer gives −12. Each named zero makes its factor 0. The leading coefficient also equals a times the product of the factors’ leading coefficients.
  hints:
  - Use x for a zero at 0. Replace a zero p/q by the factor qx − p, keeping an unknown multiplier.
  asks: Build a polynomial from fractional zeros and a point.
  plan: Clear factor denominators, solve for the multiplier using the point, then expand.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/fractional-zeros-negative-multiplier
  title: 'Practice: a point left of 0 and a fraction in front'
  q: Find a polynomial of least degree with zeros −3/2, 0 and 3/2 and passing through (−2, 7). Give standard form.
  steps:
  - do: Write f(x) = ax(2x + 3)(2x − 3).
    because: The zero 0 gives the factor x. The zero −3/2 gives 2x + 3 and the zero 3/2 gives 2x − 3, since each bracket is 0 at its zero. The multiplier a is unknown.
  - do: 'Use the point (−2, 7): 7 = a(−2)(2(−2) + 3)(2(−2) − 3) = a(−2)(−1)(−7) = −14a.'
    because: Replace x with −2 in every factor and f(x) with 7. Then (−2)(−1) = 2 and 2(−7) = −14.
  - do: 'Divide both sides by −14: a = −[[1|2]].'
    because: "7 ÷ (−14) = −[[1|2]]. The multiplier can be a negative fraction."
  - do: (2x + 3)(2x − 3) = 4x² − 9, so x(2x + 3)(2x − 3) = 4x³ − 9x.
    because: The middle terms −6x and +6x cancel. Then multiply each term by x.
  - do: f(x) = −[[1|2]](4x³ − 9x) = −2x³ + [[9|2]]x.
    because: 'Multiply each term by −[[1|2]]: 4 times −[[1|2]] is −2, and −9 times −[[1|2]] is [[9|2]].'
  a: f(x) = −2x³ + [[9|2]]x
  check: f(−2) = −2(−8) + [[9|2]](−2) = 16 − 9 = 7, so the point works. Each zero makes one factor of −[[1|2]]x(2x + 3)(2x − 3) equal 0. The forms −[[1|2]]x(2x + 3)(2x − 3) and −[[1|2]](4x³ − 9x) name the same polynomial.
  hints:
  - Substitute the point while the polynomial is factored. Keep the sign of every bracket.
  asks: Build a polynomial from fractional zeros and a point.
  plan: Clear factor denominators, solve for the multiplier using the point, then expand.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/ladder/triple-zero-and-a-nonreal-zero
  title: 'Practice: degree 5 from a triple zero and one nonreal zero'
  q: Find the polynomial of degree 5 with real coefficients and leading coefficient 1 whose zeros are −2 with multiplicity 3 and 1 + 2i.
  steps:
  - do: Add the conjugate 1 − 2i to the list of zeros.
    because: With real coefficients, nonreal zeros come in conjugate pairs. The count is now 3 + 1 + 1 = 5, which matches degree 5.
  - do: The zero −2 with multiplicity 3 gives (x + 2)³.
    because: The factor for −2 is x + 2, and multiplicity 3 means three copies of it.
  - do: The pair 1 + 2i and 1 − 2i gives (x − 1)² + 2² = x² − 2x + 5.
    because: For a pair p + qi and p − qi the quadratic is (x − p)² + q². Here (x − 1)² = x² − 2x + 1, and 1 + 4 = 5.
  - do: f(x) = (x + 2)³(x² − 2x + 5).
    because: The leading coefficient is 1, so no extra number goes in front.
  - do: (x + 2)² = x² + 4x + 4, and (x² + 4x + 4)(x + 2) = x³ + 6x² + 12x + 8.
    because: 'Multiply two copies first, then the third: x³ + 2x² + 4x² + 8x + 4x + 8.'
  - do: (x³ + 6x² + 12x + 8)(x² − 2x + 5) = x^{5} + 4x^{4} + 5x³ + 14x² + 44x + 40.
    because: 'Collect each power. For x^{4}: −2 + 6 = 4. For x³: 5 − 12 + 12 = 5. For x²: 30 − 24 + 8 = 14. For x: 60 − 16 = 44. The constant is 8 · 5 = 40.'
  a: |-
    Factored form: f(x) = (x + 2)³(x² − 2x + 5)
    Standard form: f(x) = x^{5} + 4x^{4} + 5x³ + 14x² + 44x + 40
  check: At x = −2 the factor (x + 2)³ is 0. The quadratic formula on x² − 2x + 5 gives x = [[2 ± √{4 − 20}|2]] = [[2 ± 4i|2]] = 1 ± 2i. From the standard form, f(−2) = −32 + 64 − 40 + 56 − 88 + 40 = 0.
  hints:
  - A nonreal zero brings its conjugate. Count the zeros with multiplicity until the count equals the degree.
  asks: Build the requested polynomial with the given leading coefficient.
  plan: Use the zeros, repeats and required conjugates to build factors; apply the leading coefficient and expand.
```

## Flash cards

```quarry-flash
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/flash/in-the-tent-picture-the-zeros
  q: In the tent picture, the zeros are the stakes. What do the stakes leave undecided, and what settles it?
  a: |-
    The stakes leave the height undecided. That height is the number **a** in front of the factors.
    One point on the graph that is not a zero settles it: plug the point in and solve for a.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/flash/a-polynomial-has-zeros-2-and
  q: A polynomial of degree 2 has zeros 2 and −3 and its graph passes through (0, 12). Find a, then write the polynomial in factored form.
  a: |-
    Start with f(x) = a(x − 2)(x + 3).
    Put in x = 0 and f(x) = 12: 12 = a(−2)(3) = −6a, so a = −2.
    f(x) = −2(x − 2)(x + 3).
    Check: −2 · (−2) · 3 = 12.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/flash/the-coefficients-must-be-real-and
  q: The coefficients must be real and one zero is 1 + 2i. What other zero must be on the list, and what single factor does the pair give?
  a: |-
    The conjugate 1 − 2i must be on the list. Flip the sign of the i part only.
    The pair gives (x − 1)² + 2² = x² − 2x + 5.
- id: college-algebra/zeros-of-polynomial-functions/building-a-polynomial-from-its-zeros/flash/why-can-you-multiply-all-the
  q: Why can you multiply all the factors by a nonzero number a without moving any zero?
  a: |-
    At a zero the factors multiply to 0, and a · 0 = 0, so it is still a zero.
    Everywhere else the factors give a nonzero number, and a times a nonzero number is never 0, so no new zero appears.
    Same stakes, different tent height.
```

## What to keep

- Test tasks: build the least-degree polynomial from zeros, multiplicities and one point. Expect fractional zeros, a negative fraction in front, and a nonreal zero that brings its conjugate.
