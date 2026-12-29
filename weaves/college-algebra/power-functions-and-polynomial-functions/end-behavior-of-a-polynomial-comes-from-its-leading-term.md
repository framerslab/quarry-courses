---
id: "63ce6f24-939f-5307-8877-3ad4c08fcb49"
slug: end-behavior-of-a-polynomial-comes-from-its-leading-term
title: End behavior of a polynomial comes from its leading term
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term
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
    section: "3.3 Power Functions and Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-3-power-functions-and-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: A polynomial's end behavior is the end behavior of its leading term, an even or an odd power function.
---

# End behavior of a polynomial comes from its leading term

## In plain words

**The big picture.** Predict a polynomial’s far-left and far-right directions without drawing the whole graph. The leading term controls both ends. Use the vocabulary from the previous lesson and the power-function end rules; next, find where the graph meets the axes.

Picture a footrace. One runner is slow but gets a huge head start. The other starts far behind but runs faster. Early in the race the head start is all you see. Wait long enough and the fast runner passes, and after that the gap only grows. A polynomial is a race between its terms. The leading term, the one with the highest power of x, is the fast runner. Close to x = 0 the other terms can be ahead. Far to the right or far to the left, the leading term is so much larger in size than the rest that it alone decides whether the graph heads up or down. The end behavior of a polynomial is the end behavior of its leading term.

## Picture

```quarry-visual
kind: graph
params:
  fn: cube
  a: 1
  b: 1
  h: 2
  k: 3
  xr:
  - -30
  - 30
  yr:
  - -27000
  - 27000
  compare:
    fn: cube
    a: 1
    b: 1
    h: 0
    k: 0
caption: 'Solid is y = x³ − 6x² + 12x − 5, which is (x − 2)³ + 3 multiplied out, and dashed is its leading term y = x³: from this far away the two curves are hard to tell apart and both arms point the same way.'
```

![The graph of y = (x − 2)³ + 3 for x from −30 to 30, solid, beside y = x³, dashed.](./assets/diagrams/end-behavior-of-a-polynomial-comes-from-its-leading-term-picture-1.svg)

## Why it works

Compare the sizes of two terms by dividing. Take f(x) = x³ − 10x² − 100 and a positive x. The size of the leading term divided by the size of the next term is x³ ÷ 10x² = [[x|10]]. At x = 10 that is 1: the two terms are tied. At x = 1,000 it is 100: the leading term is 100 times as big. A higher power carries at least one more factor of x than a lower one, and x has no ceiling, so no fixed coefficient can keep up. Far out, the other terms are pocket change, and the total takes the leading term's sign.

## The rule

If f(x) = a_{n}x^{n} + (terms with lower powers of x), where a_{n} ≠ 0 is the leading coefficient and the degree n is 1 or more, then f has the same end behavior as the power function y = a_{n}x^{n}. [src:openstax]
n even, a_{n} > 0: as x → −∞, f(x) → ∞, and as x → ∞, f(x) → ∞ (both arms up).
n even, a_{n} < 0: as x → −∞, f(x) → −∞, and as x → ∞, f(x) → −∞ (both arms down).
n odd, a_{n} > 0: as x → −∞, f(x) → −∞, and as x → ∞, f(x) → ∞ (left arm down, right arm up).
n odd, a_{n} < 0: as x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞ (left arm up, right arm down).

## How to do it

1. For f(x) = 50x² − x³ + 100, use the degree rule to find the highest power, 3. The leading term is −x³ and its coefficient is −1, even though it is written in the middle.
2. Apply the leading-term rule for end behavior. Use −x³ to predict the two ends, because the lower-power terms become small compared with it far enough from zero. Keep those terms when calculating actual outputs.
3. Apply the power-function rules to −x³. The negative coefficient sends the right end down: as x → ∞, f(x) → −∞. The odd degree makes the left end opposite: as x → −∞, f(x) → ∞.
4. Check by substituting into the whole polynomial: f(100) = 500,000 − 1,000,000 + 100 = −499,900, and f(−100) = 500,000 + 1,000,000 + 100 = 1,500,100. The signs match the predicted ends. Here the leading term outweighs the other terms together; f(10) = 4,100 shows why a small input can mislead.

## Table

```quarry-table
head:
- x
- leading term x³
- 'all the rest: −10x² − 100'
- f(x) = x³ − 10x² − 100
- f(x) ÷ x³
rows:
- - "1"
  - "1"
  - −110
  - −109
  - −109
- - "10"
  - "1,000"
  - −1,100
  - −100
  - −0.1
- - "100"
  - "1,000,000"
  - −100,100
  - "899,900"
  - ≈ 0.90
- - "1,000"
  - "1,000,000,000"
  - −10,000,100
  - "989,999,900"
  - ≈ 0.99
- - "10,000"
  - "1,000,000,000,000"
  - −1,000,000,100
  - "998,999,999,900"
  - ≈ 0.999
- - −1,000
  - −1,000,000,000
  - −10,000,100
  - −1,010,000,100
  - ≈ 1.01
```

## Worked example

```quarry-example
title: A leading term hiding in the middle
q: 'Find the end behavior of f(x) = 50x² − x³ + 100. In plain words: say where the graph goes far to the right and far to the left.'
steps:
- do: Restate the question. As x → ∞ (far right), does f(x) go to ∞ or to −∞? Then answer the same for x → −∞ (far left).
  because: End behavior is only about the two arms of the graph. It says nothing about the middle.
- do: 'List each term with its power of x: 50x² has power 2, −x³ has power 3, and 100 has no x at all.'
  because: The leading term is the term with the highest power, so every power has to be in view before choosing.
- do: 'Choose the leading term: −x³. The degree is 3 and the leading coefficient is −1.'
  because: "3 is the highest power present. A bare minus sign in front of x³ means the coefficient is −1."
- do: Set 50x² and 100 aside for this question.
  because: 'Dividing shows who is bigger: 50x² ÷ x³ = [[50|x]]. Once x passes 50 this is less than 1, and it keeps shrinking, so far out 50x² is small beside x³. The 100 never grows at all.'
- do: 'Right arm: the leading coefficient −1 is negative, so as x → ∞, f(x) → −∞.'
  because: 'A large positive number cubed is a large positive number, and multiplying by −1 makes it a large negative: −(100³) = −1,000,000.'
- do: 'Left arm: the degree 3 is odd, so the left arm does the opposite of the right arm. As x → −∞, f(x) → ∞.'
  because: 'A negative number cubed stays negative, and −1 times a negative is positive: −(−100)³ = −(−1,000,000) = 1,000,000.'
a: |-
  As x → −∞, f(x) → ∞ (left arm up).
  As x → ∞, f(x) → −∞ (right arm down).
check: 'Second way: put large inputs into the whole formula, as in the table. Under 100: f(100) = 50 · 10,000 − 1,000,000 + 100 = −499,900, a large negative, so the right arm is heading down. Under −100: f(−100) = 500,000 + 1,000,000 + 100 = 1,500,100, a large positive, so the left arm is heading up. Both agree with the answer. Now look at the column under 10: f(10) = 5,000 − 1,000 + 100 = 4,100, which is positive. Close to 0 the term 50x² is still ahead, so a small test input would have pointed the right arm the wrong way.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -100
    - -10
    - 10
    - 100
    "y":
    - 1500100
    - 6100
    - 4100
    - -499900
    eval:
    - -100
    - 100
  caption: The outputs under −100 and 100 have the signs the leading term −x³ predicts, while the output under 10 is still positive because 50x² is ahead near 0.
id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/example
```

## The trap

Taking the first term on the page as the leading term. In f(x) = 6 + 2x − x^{4} the first term is 6, but the leading term is −x^{4}, the one with the highest power. Before reading any sign, scan every term for its power of x and circle the highest one. Then read the sign directly in front of that term, including a bare minus sign, which means −1.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'This picture shows the same two curves as the lesson''s main picture, but up close. Solid is y = x³ − 6x² + 12x − 5. Dashed is its leading term alone, y = x³. Up close they are clearly different: the smaller terms −6x² + 12x − 5 have moved the solid curve. Now look at the main picture again, where the window is thousands of units tall. The difference has shrunk to almost nothing and both left arms go down and both right arms go up. Zooming out shrinks everything the smaller terms do. Only the leading term survives the zoom.'
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      b: 1
      h: 2
      k: 3
      xr:
      - -3
      - 7
      yr:
      - -40
      - 60
      compare:
        fn: cube
        a: 1
        b: 1
        h: 0
        k: 0
    caption: Up close, the solid polynomial and its dashed leading term y = x³ are two different curves, so the leading term does not describe the middle of the graph.
- label: As a story
  text: A chain of shops earns x³ dollars and spends 10x² + 100 dollars, where x is the number of shops. Its profit is x³ − 10x² − 100. With 5 shops it earns 125 and spends 350, a loss of 225. With 10 shops it earns 1,000 and spends 1,100, a loss of 100. With 100 shops it earns 1,000,000 and spends 100,100, a profit of 899,900. The costs never went away. They grew too. But the earnings grew faster, and from then on the earnings decide the story. The costs change the amount a little. They never again change the direction.
- label: With numbers
  text: 'Read the table in this lesson one row at a time. At x = 1 the leading term is 1 and the rest is −110, so the rest wins and f(1) = −109. At x = 10 the rest still wins, barely: f(10) = −100. At x = 100 the leading term is 1,000,000 and the rest is only −100,100. At x = 1,000 the rest is about one hundredth of the leading term. The last column divides f(x) by x³. It closes in on 1, which says f(x) and x³ are becoming almost the same size. The row for x = −1,000 shows the same thing on the left side.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x) ÷ x³
      x:
      - 1
      - 10
      - 100
      - 1000
      - -1000
      "y":
      - -109
      - -0.1
      - 0.8999
      - 0.9899999
      - 1.0100001
    caption: The bottom row closes in on 1 as x grows, and it is near 1 again at x = −1,000, so f(x) = x³ − 10x² − 100 and its leading term x³ become nearly the same size far out on both sides.
- label: Why it must be true
  text: 'For any x other than 0, pull the leading term out in front: x³ − 10x² − 100 = x³ · (1 − [[10|x]] − [[100|x³]]). Multiply it back to see that nothing changed: x³ · 1 = x³, x³ · [[10|x]] = 10x², and x³ · [[100|x³]] = 100. Now let x grow. A fraction with a fixed top and a growing bottom shrinks toward 0, so the bracket is squeezed toward 1. At x = 1,000 the bracket is 1 − 0.01 − 0.0000001 = 0.9899999, the same number as in the table. So f(x) is x³ times a number close to 1. It has the sign of x³, and it is huge whenever x³ is huge.'
- label: As a rule of thumb
  text: 'For a polynomial of degree 1 or more, two questions settle everything. First: what is the sign of the leading coefficient? That sign is the direction of the right arm, plus for up and minus for down. Second: is the degree even or odd? Even means the left arm copies the right arm. Odd means the left arm does the opposite. Say it as: even, twins. Odd, opposites.'
  visual:
    kind: note
    params:
      lines:
      - 'Right arm: the sign of the leading coefficient'
      - positive → right arm up
      - negative → right arm down
      - 'Left arm: look at the degree'
      - even → same as the right arm
      - odd → opposite of the right arm
    caption: Two readings from the leading term, its sign and its degree, give both arms.
```

## Ways to say and write it

```quarry-forms
words: Far from zero, a polynomial acts like its leading term.
sentence: The end behavior of a polynomial is the same as the end behavior of its leading term, so for degree 1 or more the degree and the leading coefficient tell where both arms of the graph point.
math:
- f(x) = a_{n}x^{n} + ... + a_{1}x + a_{0}, with a_{n} ≠ 0 and degree n >= 1
- end behavior of f = end behavior of y = a_{n}x^{n}
- 'for n >= 1: as x → ∞, f(x) → ∞ or f(x) → −∞'
- 'for n >= 1: as x → −∞, f(x) → ∞ or f(x) → −∞'
- 'example: f(x) = −2x³ + 7x − 1 has as x → −∞, f(x) → ∞ and as x → ∞, f(x) → −∞'
analogy: 'A mountain seen from an airplane: the boulders and gullies vanish, and only the one big slope still shows.'
visual:
  kind: note
  params:
    lines:
    - 'even degree (2, 4, ...), positive leading coefficient: up on the left, up on the right'
    - 'even degree (2, 4, ...), negative leading coefficient: down on the left, down on the right'
    - 'odd degree (1, 3, ...), positive leading coefficient: down on the left, up on the right'
    - 'odd degree (1, 3, ...), negative leading coefficient: up on the left, down on the right'
  caption: The four possible pairs of arms, each fixed by the degree and the sign of the leading coefficient.
```

## Strategy

```quarry-strategy
title: Finding the end behavior of a polynomial
steps:
- 'Say what is asked: where does the graph go far to the right (x → ∞) and far to the left (x → −∞)?'
- Find the leading term, the term with the highest power of x. If the polynomial is a product of brackets, multiply the highest-power piece of each bracket to get it.
- 'Read the leading coefficient, including a hidden 1 or −1, and read the degree. If the degree is 0, the polynomial is a constant c and both ends stay at height c: stop there.'
- 'Sign of the leading coefficient gives the right arm: positive up, negative down.'
- 'Even degree: the left arm matches the right arm. Odd degree: the left arm is the opposite.'
- Write the two arrow statements.
- Check by putting 100 and −100 (or 10 and −10 when the coefficients are small) into the whole polynomial and looking at the signs; they agree with the arms wherever the leading term outweighs all the other terms together.
flow:
- ask: Is the polynomial written as a product of brackets?
  "yes": Multiply the highest-power piece of each bracket. That product is the leading term.
  "no": Go on. If the polynomial is a constant c, both ends stay at height c, so stop here.
- ask: Is the term with the highest power written first?
  "yes": That first term is the leading term.
  "no": Search every term for the highest power. That term is the leading term, wherever it sits.
- ask: Is the leading coefficient positive?
  "yes": 'Right arm up: as x → ∞, f(x) → ∞.'
  "no": 'Right arm down: as x → ∞, f(x) → −∞.'
- ask: Is the degree even?
  "yes": The left arm does the same as the right arm.
  "no": The degree is odd, so the left arm does the opposite of the right arm.
```

## Going further

```quarry-parts
- title: Build a table for both ends
  plain: A table is a set of snapshots along a road. One nearby snapshot cannot show where the road goes. Choose inputs far from 0 on each side. Compute the whole formula, then compare those outputs with the leading term. The table checks your arithmetic and supports the rule; finitely many samples do not prove what happens forever.
  facts:
  - 'Method: choose two negative inputs and two positive inputs, with larger distances from 0. Substitute into every term or factor.'
  - Read the left end by moving toward more negative inputs. Read the right end by moving toward more positive inputs.
  - 'Why: dividing lower powers by the leading power produces fractions that shrink toward 0. This proves the end behavior beyond any finite table.'
  - If nearby outputs disagree with the leading term, choose farther inputs. Do not change the leading-term prediction to match a small window.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -12
      - -4
      - 4
      - 12
      "y":
      - 19728
      - 144
      - 144
      - 19728
    caption: Compare outputs farther from 0 on each side. A finite table supports the leading-term rule.
  example:
    id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/extension/table-example
    title: A table on both sides
    q: For f(x) = x⁴ − 7x², make a table at x = −12, −4, 4, 12. Use the table and the leading term to describe both ends.
    asks: For f(x) = x⁴ − 7x², make a table at x = −12, −4, 4, 12. Use the table and the leading term to describe both ends.
    plan: Keep negative inputs in parentheses. Evaluate every term. Read the left columns from 0 outward, not toward 0.
    hints:
    - Keep negative inputs in parentheses. Evaluate every term. Read the left columns from 0 outward, not toward 0.
    steps:
    - do: 'At x = 4: f(4) = 256 − 112 = 144.'
      because: 'Powers come first: 4² = 16 and 4⁴ = 256.'
    - do: 'At x = 12: f(12) = 20,736 − 1,008 = 19,728.'
      because: "12² = 144, then square 144 to get 20,736."
    - do: f(−4) = 144 and f(−12) = 19,728.
      because: Only even powers occur, so opposite inputs give equal outputs.
    - do: 'Both ends rise: as x → −∞, f(x) → ∞; as x → ∞, f(x) → ∞.'
      because: The leading term x⁴ has even degree and positive coefficient. It decides the trend beyond the table.
    a: |-
      As x → −∞, f(x) → ∞.
      As x → ∞, f(x) → ∞.
    check: 'Factor to check the arithmetic: x²(x² − 7). At ±4: 16 · 9 = 144. At ±12: 144 · 137 = 19,728.'
    visual:
      kind: fntable
      params:
        in: x
        out: f(x)
        x:
        - -12
        - -4
        - 4
        - 12
        "y":
        - 19728
        - 144
        - 144
        - 19728
      caption: Compare outputs farther from 0 on each side. A finite table supports the leading-term rule.
  counter:
  - wrong: Positive outputs at two small inputs prove the right end rises.
    why: A lower power with a large coefficient can dominate those inputs.
    right: Use the leading term for the conclusion and farther inputs for support.
  tips:
  - For an exam, practice this method with the answer folded. Check each step against the reason beside it.
```

## Common mistakes

```quarry-counter
- wrong: 'For f(x) = 6 + 2x − x^{4}: the first term is 6, which is positive, so both arms go up.'
  why: The leading term is the term with the highest power, not the term written first. Here the highest power is 4, and its term is −x^{4}.
  right: 'Leading term −x^{4}: even degree, negative leading coefficient, so both arms go down. Numbers agree: f(10) = 6 + 20 − 10,000 = −9,974 and f(−10) = 6 − 20 − 10,000 = −10,014.'
- wrong: 'For f(x) = x³ − 900x²: the coefficient 900 is far bigger than 1, so −900x² controls the ends and both arms go down.'
  why: 'A coefficient is a fixed number. A higher power keeps gaining: x³ ÷ (900x²) = [[x|900]], which passes 1 once x > 900 and never stops growing. Size of coefficient delays the leading term. It does not replace it.'
  right: 'Leading term x³: left arm down, right arm up. f(100) = 1,000,000 − 9,000,000 = −8,000,000 is misleading, but f(1,000) = 1,000,000,000 − 900,000,000 = 100,000,000 is positive, and f(−1,000) = −1,000,000,000 − 900,000,000 = −1,900,000,000 is negative.'
- wrong: Since f(x) = x³ − 10x² − 100 acts like x³, f(2) is about 2³ = 8.
  why: The leading term wins only far from 0. Near 0 the other terms can be larger. The true value is f(2) = 8 − 40 − 100 = −132, which does not even have the same sign.
  right: Use the leading term for the direction of the arms and nothing else. For an actual output, put the input into every term.
- wrong: 'For f(x) = 50x² − x³ + 100: I tried x = 10 and got 4,100, a positive number, so the right arm goes up.'
  why: "10 is not far enough out. At x = 10 the term 50x² = 5,000 is still larger than x³ = 1,000."
  right: 'Decide from the leading term −x³: the right arm goes down. If you test with a number, go far past the point where the top two terms tie (here x = 50): f(100) = −499,900.'
- wrong: 'For f(x) = −x² + 1,000,000: the million is so large that it holds the graph up, so the arms go up.'
  why: 'A constant term does not grow. However large it is, x² passes it: at x = 1,000 they tie, and after that x² is bigger.'
  right: 'Leading term −x²: both arms go down. f(10,000) = −100,000,000 + 1,000,000 = −99,000,000.'
```

## Tips

- Memory cue: the right arm follows the sign of the leading coefficient. Then even, twins (the left arm copies it). Odd, opposites (the left arm does the reverse).
- Fast check on the leading term alone: put in 10 and −10. For −2x³ that gives −2,000 and 2,000, so right arm down, left arm up.
- Safer check when coefficients are big: go farther out, to 1,000 and −1,000 or beyond. A small input can sit in the zone where lower terms are still ahead; the leading term decides only where it outweighs all of them together.
- To compare the leading term with the next term, divide one by the other. For x^{4} and 100x³ the result is [[x|100]], so x^{4} outweighs 100x³ once x > 100. With more terms, the leading term is in charge only where it outweighs all the others added together.
- A bare x^{n} has leading coefficient 1, and a bare −x^{n} has leading coefficient −1. Write the 1 in if it helps you see the sign.
- For a polynomial of degree 1 or more, the constant term never changes where the arms point. It only slides the whole graph up or down by a fixed amount.
- The leading term tells you about the two arms only. What the graph does in the middle depends on all the terms.

## Reminders

```quarry-remind
- skill: Leading term, leading coefficient and degree
  text: The leading term is the term with the highest power of x. In 4 + 2x − 5x³ it is −5x³, so the leading coefficient is −5 and the degree is 3.
- skill: Powers of negative numbers
  text: 'An even power of a negative number is positive and an odd power is negative: (−10)² = 100, but (−10)³ = −1,000.'
- skill: Arrow notation
  text: 'The line as x → ∞, f(x) → −∞ is read: as x moves farther and farther right, the outputs drop lower and lower without stopping. The symbol x → −∞ means moving farther and farther left.'
- skill: End behavior of a power function
  text: 'For y = kx^{p}, the sign of k gives the right arm, and an even p makes the left arm match while an odd p makes it opposite: y = −x² has both arms down, y = x³ has left arm down and right arm up.'
- skill: Dividing and multiplying powers of x
  text: 'Count the factors of x. x³ ÷ x² = x, because three x''s over two x''s leaves one. x³ · x² = x^{5}, because three x''s times two x''s is five. With numbers: 1,000 ÷ 100 = 10.'
- skill: Multiplying two brackets
  text: 'Multiply each term of the first bracket by each term of the second, then combine: (x − 3)(x + 4) = x² + 4x − 3x − 12 = x² + x − 12.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: leading term first, everything positive in front'
  q: 'Find the end behavior of f(x) = 3x² + 5x − 7. In plain words: where do the two arms of the graph point?'
  steps:
  - do: 'Find the leading term: 3x².'
    because: The powers of x are 2, 1 and 0. The highest is 2.
  - do: 'Read it: leading coefficient 3 (positive), degree 2 (even).'
    because: These two facts are all that end behavior needs.
  - do: 'Right arm up: as x → ∞, f(x) → ∞.'
    because: The leading coefficient is positive, and a large number squared times 3 is large and positive.
  - do: 'Left arm up as well: as x → −∞, f(x) → ∞.'
    because: The degree is even, and an even power of a negative number is positive, so the left arm copies the right arm.
  a: |-
    As x → −∞, f(x) → ∞.
    As x → ∞, f(x) → ∞.
    Both arms point up.
  check: Use the whole polynomial. f(100) = 3 · 10,000 + 500 − 7 = 30,493. f(−100) = 30,000 − 500 − 7 = 29,493. Both are large and positive, which agrees with both arms heading up.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-1-leading-term-first-everything-positive-in-front
- title: 'Rung 2: odd degree, positive leading coefficient'
  q: Find the end behavior of g(x) = 2x^{5} − 9x^{4} + x − 6.
  steps:
  - do: 'Find the leading term: 2x^{5}.'
    because: The powers are 5, 4, 1 and 0. The highest is 5. The coefficient −9 is larger in size than 2, but its power is lower, so it is not the leading term.
  - do: 'Read it: leading coefficient 2 (positive), degree 5 (odd).'
    because: Sign and even-or-odd are the two facts needed.
  - do: 'Right arm up: as x → ∞, g(x) → ∞.'
    because: The leading coefficient is positive.
  - do: 'Left arm down: as x → −∞, g(x) → −∞.'
    because: The degree is odd, and an odd power of a negative number is negative, so the left arm does the opposite of the right arm.
  a: |-
    As x → −∞, g(x) → −∞.
    As x → ∞, g(x) → ∞.
    Left arm down, right arm up.
  check: g(10) = 2 · 100,000 − 9 · 10,000 + 10 − 6 = 200,000 − 90,000 + 4 = 110,004, positive. g(−10) = −200,000 − 90,000 − 10 − 6 = −290,016, negative. The signs match the arrows.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-2-odd-degree-positive-leading-coefficient
- title: 'Rung 3: the leading term is written last, with a hidden coefficient'
  q: Find the end behavior of h(x) = 8x + 12x³ − x^{4}.
  steps:
  - do: 'List the powers: 8x has power 1, 12x³ has power 3, −x^{4} has power 4.'
    because: The terms are written from lowest power to highest, so the first term is not the leading term.
  - do: 'Leading term: −x^{4}. Leading coefficient −1, degree 4.'
    because: "4 is the highest power, and a bare minus sign means −1."
  - do: 'Right arm down: as x → ∞, h(x) → −∞.'
    because: The leading coefficient is negative.
  - do: 'Left arm down: as x → −∞, h(x) → −∞.'
    because: The degree is even, so the left arm copies the right arm.
  a: |-
    As x → −∞, h(x) → −∞.
    As x → ∞, h(x) → −∞.
    Both arms point down.
  check: 'h(100) = 800 + 12 · 1,000,000 − 100,000,000 = −87,999,200. h(−100) = −800 − 12,000,000 − 100,000,000 = −112,000,800. Both are large and negative. Gotcha: h(10) = 80 + 12,000 − 10,000 = 2,080 is positive, because at x = 10 the term 12x³ is still ahead of x^{4}.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-3-the-leading-term-is-written-last-with-a-hidden-coefficient
- title: 'Rung 4: a large coefficient delays the leading term but cannot stop it'
  q: Find the end behavior of p(x) = x^{4} − 100x³ + 5. Then say roughly how far out the leading term takes over on the right side.
  steps:
  - do: 'Leading term: x^{4}. Leading coefficient 1 (positive), degree 4 (even).'
    because: "4 is the highest power. The coefficient 100 belongs to a lower power."
  - do: 'Both arms up: as x → −∞, p(x) → ∞, and as x → ∞, p(x) → ∞.'
    because: Positive leading coefficient sends the right arm up, and even degree makes the left arm copy it.
  - do: 'Compare the top two terms by dividing: x^{4} ÷ (100x³) = [[x|100]].'
    because: This fraction tells how many times bigger the leading term is than the next term.
  - do: '[[x|100]] is more than 1 when x > 100, so the leading term is ahead once x passes 100.'
    because: Before 100 the term 100x³ is the bigger one. At 100 they tie. After 100 the leading term wins by more and more.
  a: |-
    As x → −∞, p(x) → ∞.
    As x → ∞, p(x) → ∞.
    Both arms point up. On the right side the leading term takes over once x passes 100.
  check: 'Read the table. Under 10: p(10) = 10,000 − 100,000 + 5 = −89,995, still negative. Under 100: p(100) = 100,000,000 − 100,000,000 + 5 = 5, the tie. Under 1,000: p(1,000) = 1,000,000,000,000 − 100,000,000,000 + 5 = 900,000,000,005, large and positive. Under −10: p(−10) = 10,000 + 100,000 + 5 = 110,005, positive. Far out on both sides the outputs are positive, as the leading term said.'
  visual:
    kind: fntable
    params:
      in: x
      out: p(x)
      x:
      - -10
      - 10
      - 100
      - 1000
      "y":
      - 110005
      - -89995
      - 5
      - 900000000005
      eval:
      - 1000
    caption: 'The output is negative under 10, nearly zero under 100, and enormous under 1,000: the leading term x^{4} wins late, but it wins.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-4-a-large-coefficient-delays-the-leading-term-but-cannot-stop-it
- title: 'Rung 5: a product of brackets, multiplied out in full'
  q: Find the end behavior of q(x) = −2x(x − 3)(x + 4).
  steps:
  - do: 'Multiply the two brackets: (x − 3)(x + 4) = x² + 4x − 3x − 12 = x² + x − 12.'
    because: Multiplying out puts every term in view, which makes the leading term easy to read. The area picture shows the four products.
  - do: 'Multiply by −2x: −2x · x² = −2x³, −2x · x = −2x², and −2x · (−12) = 24x. So q(x) = −2x³ − 2x² + 24x.'
    because: −2x multiplies every term inside, and a negative times a negative gives the positive 24x.
  - do: 'Leading term: −2x³. Leading coefficient −2 (negative), degree 3 (odd).'
    because: "3 is the highest power in the multiplied-out form."
  - do: 'Right arm down: as x → ∞, q(x) → −∞. Left arm up: as x → −∞, q(x) → ∞.'
    because: Negative leading coefficient sends the right arm down, and odd degree makes the left arm do the opposite.
  a: |-
    As x → −∞, q(x) → ∞.
    As x → ∞, q(x) → −∞.
    Left arm up, right arm down.
  check: 'Use the original bracket form, which never passed through the expansion. q(10) = −20 · 7 · 14 = −1,960, negative. q(−10) = 20 · (−13) · (−6) = 20 · 78 = 1,560, positive. The expanded form agrees: −2,000 − 200 + 240 = −1,960 and 2,000 − 200 − 240 = 1,560.'
  visual:
    kind: area
    params:
      rows:
      - x
      - −3
      cols:
      - x
      - "+4"
      cells:
      - - x²
        - "4x"
      - - −3x
        - −12
    caption: 'The four products of (x − 3)(x + 4): only the top-left cell, x times x, makes the highest power.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-5-a-product-of-brackets-multiplied-out-in-full
- title: 'Rung 6: a product of brackets, using the shortcut'
  q: Find the end behavior of k(x) = (5 − x²)(3x² + 1) without multiplying everything out.
  steps:
  - do: 'Pick the highest-power piece in each bracket: −x² in the first, 3x² in the second.'
    because: When two brackets are multiplied, the highest power in the result can only come from the highest power in each bracket. Every other product has fewer factors of x.
  - do: 'Multiply those two pieces: (−x²)(3x²) = −3x^{4}. This is the leading term.'
    because: −1 · 3 = −3, and x² · x² is four factors of x, which is x^{4}.
  - do: 'Read it: leading coefficient −3 (negative), degree 4 (even).'
    because: The numbers 5 and 3 that catch the eye first are both positive, but the leading coefficient is negative.
  - do: 'Both arms down: as x → −∞, k(x) → −∞, and as x → ∞, k(x) → −∞.'
    because: Negative leading coefficient sends the right arm down, and even degree makes the left arm copy it.
  a: |-
    As x → −∞, k(x) → −∞.
    As x → ∞, k(x) → −∞.
    Both arms point down.
  check: 'Multiply everything out as a second way: 5 · 3x² + 5 · 1 − x² · 3x² − x² · 1 = 15x² + 5 − 3x^{4} − x² = −3x^{4} + 14x² + 5. The leading term is −3x^{4}, the same as the shortcut gave. With numbers: k(10) = (5 − 100)(300 + 1) = (−95)(301) = −28,595, and k(−10) is the same because every power of x here is even. Both are negative.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-6-a-product-of-brackets-using-the-shortcut
- title: 'Rung 7: working backward from one arm'
  q: A polynomial has degree 6. Far to the right its graph goes down. What is the sign of its leading coefficient, and where does the graph go far to the left?
  steps:
  - do: 'Restate what is known: the degree is 6, and as x → ∞, f(x) → −∞.'
    because: The question gives the degree and one arm, and asks for the other two facts.
  - do: The leading coefficient is negative.
    because: The right arm follows the sign of the leading coefficient. For a large positive x, x^{6} is positive, so the leading term can only be negative if its coefficient is negative.
  - do: 'The left arm also goes down: as x → −∞, f(x) → −∞.'
    because: "6 is even, and an even power of a negative number is positive, so the leading term has the same sign on the left as on the right."
  a: |-
    The leading coefficient is negative.
    As x → −∞, f(x) → −∞ (the left arm points down too).
  check: 'Test the simplest polynomial that fits, y = −x^{6}. At x = 2 it gives −64 and at x = −2 it gives −64: both down. Try the other sign, y = x^{6}: at x = 2 it gives 64, which goes up on the right and contradicts what was given. So a negative leading coefficient is the only choice.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-7-working-backward-from-one-arm
- title: 'Rung 8: brackets raised to powers'
  q: Find the end behavior of f(x) = (2 − x)³(x + 1)².
  steps:
  - do: 'Highest-power piece of (2 − x)³: the piece with x inside the bracket is −x, and (−x)³ = −x³.'
    because: 'Cubing means three copies of the bracket multiplied together. The highest power comes from taking −x out of each copy: (−x)(−x)(−x) = −x³, negative because three minus signs are multiplied.'
  - do: 'Highest-power piece of (x + 1)²: x · x = x².'
    because: Two copies of the bracket, taking x from each.
  - do: 'Multiply the pieces: (−x³)(x²) = −x^{5}. This is the leading term.'
    because: Three factors of x times two factors of x is five factors of x.
  - do: 'Read it: leading coefficient −1 (negative), degree 5 (odd).'
    because: The degree is the sum of the bracket powers, 3 + 2 = 5.
  - do: 'Right arm down: as x → ∞, f(x) → −∞. Left arm up: as x → −∞, f(x) → ∞.'
    because: Negative leading coefficient sends the right arm down, and odd degree makes the left arm do the opposite.
  a: |-
    As x → −∞, f(x) → ∞.
    As x → ∞, f(x) → −∞.
    Left arm up, right arm down.
  check: Put numbers into the original form. f(10) = (2 − 10)³(10 + 1)² = (−8)³ · 11² = −512 · 121 = −61,952, negative. f(−10) = (2 + 10)³(−10 + 1)² = 12³ · (−9)² = 1,728 · 81 = 139,968, positive. The signs match the arrows.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/ladder/rung-8-brackets-raised-to-powers
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/extension/table-practice-even
  title: 'Rung 9: make an even-degree table'
  q: For f(x) = 2x⁴ − 18x², make a table at x = −10, −4, 4, 10. Use the table and the leading term to describe both ends.
  asks: For f(x) = 2x⁴ − 18x², make a table at x = −10, −4, 4, 10. Use the table and the leading term to describe both ends.
  plan: Keep negative inputs in parentheses. Evaluate every term. Read the left columns from 0 outward, not toward 0.
  hints:
  - Keep negative inputs in parentheses. Evaluate every term. Read the left columns from 0 outward, not toward 0.
  steps:
  - do: f(4) = 2 · 256 − 18 · 16 = 512 − 288 = 224.
    because: Apply both coefficients after evaluating the powers.
  - do: f(10) = 20,000 − 1,800 = 18,200.
    because: "10⁴ = 10,000 and 10² = 100."
  - do: The negative inputs give the same values.
    because: Both exponents are even.
  - do: As x → −∞, f(x) → ∞; as x → ∞, f(x) → ∞.
    because: The leading term 2x⁴ sends both ends up.
  a: |-
    As x → −∞, f(x) → ∞.
    As x → ∞, f(x) → ∞.
  check: 'Use 2x²(x² − 9): at ±4 it is 32 · 7 = 224; at ±10 it is 200 · 91 = 18,200. Both forms agree.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -10
      - -4
      - 4
      - 10
      "y":
      - 18200
      - 224
      - 224
      - 18200
    caption: Compare outputs farther from 0 on each side. A finite table supports the leading-term rule.
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/extension/table-practice-factors
  title: 'Rung 10: make a table from factors'
  q: For f(x) = (x + 4)(x − 6)(1 − x), make a table at x = −20, −10, 10, 20. Use the table and the leading term to describe both ends.
  asks: For f(x) = (x + 4)(x − 6)(1 − x), make a table at x = −20, −10, 10, 20. Use the table and the leading term to describe both ends.
  plan: Keep negative inputs in parentheses. Evaluate every term. Read the left columns from 0 outward, not toward 0.
  hints:
  - Keep negative inputs in parentheses. Evaluate every term. Read the left columns from 0 outward, not toward 0.
  steps:
  - do: f(−20) = (−16)(−26)(21) = 8736. f(−10) = (−6)(−16)(11) = 1056.
    because: Substitute into each bracket, then multiply. Two negative factors give a positive product.
  - do: f(10) = (14)(4)(−9) = −504. f(20) = (24)(14)(−19) = −6384.
    because: One negative factor gives a negative product.
  - do: The leading term is x · x · (−x) = −x³.
    because: The highest power comes from the variable part of every bracket.
  - do: As x → −∞, f(x) → ∞; as x → ∞, f(x) → −∞.
    because: Odd degree makes the ends opposite; the negative leading coefficient puts the right end down.
  a: |-
    As x → −∞, f(x) → ∞.
    As x → ∞, f(x) → −∞.
  check: 'Expansion gives −x³ + 3x² + 22x − 24. At x = 10: −1000 + 300 + 220 − 24 = −504. At x = −20: 8000 + 1200 − 440 − 24 = 8736. At x = −10: 1000 + 300 − 220 − 24 = 1056, also (−6)(−16)(11) = 96 · 11 = 1056.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -20
      - -10
      - 10
      - 20
      "y":
      - 8736
      - 1056
      - -504
      - -6384
    caption: Compare outputs farther from 0 on each side. A finite table supports the leading-term rule.
```

## Flash cards

```quarry-flash
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/flash/which-one-term-of-a-polynomial
  q: Which one term of a polynomial decides its end behavior, and why?
  a: 'The leading term, the term with the highest power of x. It is the fast runner in a footrace: far to the right or far to the left it is so much larger in size than the other terms that it alone decides whether the graph heads up or down.'
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/flash/what-does-the-sign-of-the
  q: What does the sign of the leading coefficient tell you, and what does the degree tell you?
  a: |-
    For a polynomial of degree 1 or more, the sign gives the right arm. Positive: the right arm goes up. Negative: the right arm goes down.
    The degree gives the left arm. Even: the left arm does the same as the right arm. Odd: the left arm does the opposite.
    A constant f(x) = c has both ends level at height c.
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/flash/find-the-end-behavior-of-f-x
  q: Find the end behavior of f(x) = 5 + 3x² − 2x³.
  a: |-
    The leading term is −2x³, the term with the highest power, not the 5 written first.
    The leading coefficient is −2, which is negative, so the right arm goes down.
    The degree is 3, which is odd, so the left arm does the opposite and goes up.
    As x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞.
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-polynomial-comes-from-its-leading-term/flash/how-do-you-check-your-end
  q: How do you check your end behavior arrows with numbers?
  a: |-
    Put one large positive input and one large negative input into the whole polynomial, far enough out that the leading term outweighs all the other terms together; 100 and −100 do for this one. The signs of the two outputs then show where the arms point.
    For f(x) = 5 + 3x² − 2x³: at x = 100 the leading term is −2,000,000 and the rest is only 30,005. f(100) = −1,969,995, which is negative, so the right arm goes down. f(−100) = 2,030,005, which is positive, so the left arm goes up.
```

## What to keep

- Exam skills: read both ends from the leading term, even when factors or term order hide it.
- Build a two-sided table of the whole formula and explain why it supports the prediction.
