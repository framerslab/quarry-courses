---
id: "210b2162-9ab5-5b87-8391-e3a3f5420007"
slug: end-behavior-of-a-power-function
title: End behavior of a power function
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# End behavior of a power function

## In plain words

**The big picture.** Predict both ends of a power function f(x) = kx^{p} when p is a positive whole number. The sign of k sets the right end, and whether p is even or odd decides whether the left end matches the right end or points the opposite way. Next, you add power functions together to make polynomials.

Think of the graph as a person seen from a long way off. You cannot see the details near the middle. You only see where the two arms point. The **end behavior** of a function is that distant view: what the outputs do when the input x is very far to the right, and what they do when x is very far to the left. For a **power function** f(x) = kx^{p} with p a whole number 1 or more there are only four poses: both arms up, both arms down, left down with right up, or left up with right down. Two facts choose the pose. Is the power p even or odd? Is the number k in front positive or negative?

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  xr:
  - -4
  - 4
  yr:
  - -10
  - 10
  compare:
    fn: square
    a: -1
caption: The solid cup y = x² has both arms up, and the dashed y = −x² is the same curve turned upside down by a negative k, so both of its arms point down.
```

![The graph of y = x² for x from −4 to 4, solid, beside y = −x², dashed.](./assets/diagrams/end-behavior-of-a-power-function-picture-1.svg)

## Why it works

A power x^{p} is x multiplied by itself, p factors in all. Far from zero that product is huge, so the only open question is its sign. On the right, x is positive and so is x^{p}. On the left, x is negative. If p is even, the negative factors pair off and each pair multiplies to a positive, so x^{p} is positive there too. If p is odd, one negative factor is left without a partner, so x^{p} is negative. Last, k multiplies the result. A positive k keeps each sign. A negative k reverses both, which turns the whole graph upside down.

## The rule

For f(x) = kx^{p} with p = 1, 2, 3, ... and k ≠ 0:
Right arm: k > 0 gives f(x) → ∞ as x → ∞; k < 0 gives f(x) → −∞ as x → ∞.
Left arm: if p is even it matches the right arm; if p is odd it points the opposite way.

## How to do it

1. For f(x) = −2x^{5}, match f(x) = kx^{p}: k = −2 and p = 5. The end-behavior rule applies because p is a positive whole number and k is not 0.
2. Apply the right-arm rule first. k = −2 is negative, so as x → ∞, f(x) → −∞. The reason: a large positive input has a large positive fifth power, and multiplying by −2 makes it negative.
3. Apply the left-arm rule. p = 5 is odd, so the left arm points the opposite way from the right arm: as x → −∞, f(x) → ∞. The reason: a large negative input has a large negative fifth power, and multiplying by −2 makes it positive.
4. Write the answer in arrow notation, one line for each direction of x. In arrow notation, x → ∞ means the input moves far to the right without stopping, and f(x) → −∞ means the outputs drop without stopping. So: as x → −∞, f(x) → ∞ (left arm up), and as x → ∞, f(x) → −∞ (right arm down).
5. Check by substitution: f(10) = −2 · 100,000 = −200,000 and f(−10) = −2 · (−100,000) = 200,000. Their signs agree with the two end rules. These values check the arithmetic; the rules describe what happens as inputs grow without bound.

## Table

```quarry-table
head:
- Power p (1, 2, 3, ...)
- Sign of k
- Left arm (x → −∞)
- Right arm (x → ∞)
- Picture to keep
rows:
- - even
  - k > 0
  - f(x) → ∞, up
  - f(x) → ∞, up
  - y = x², a cup
- - even
  - k < 0
  - f(x) → −∞, down
  - f(x) → −∞, down
  - y = −x², a cup turned over
- - odd
  - k > 0
  - f(x) → −∞, down
  - f(x) → ∞, up
  - y = x³, rising from left to right
- - odd
  - k < 0
  - f(x) → ∞, up
  - f(x) → −∞, down
  - y = −x³, falling from left to right
```

## Worked example

```quarry-example
title: Both arms of f(x) = −2x^{5}
q: Describe the end behavior of f(x) = −2x^{5}. Write it in arrow notation.
steps:
- do: 'Say what the question asks: when the input x is very far to the right, do the outputs climb or drop? When x is very far to the left, do they climb or drop?'
  because: End behavior means the far ends of the graph only. Nothing near the middle matters here.
- do: 'Match the function to f(x) = kx^{p}: k = −2 and p = 5.'
  because: k is the number multiplying the power, with its sign. p is the exponent on x.
- do: Right arm first. k = −2 is negative, so as x → ∞, f(x) → −∞.
  because: For a large positive x, x^{5} is a large positive number. Multiplying it by −2 gives a large negative number, since negative × positive = negative.
- do: 'Left arm next. p = 5 is odd, so the left arm does the opposite of the right arm: as x → −∞, f(x) → ∞.'
  because: For a large negative x, x^{5} has five negative factors. Four of them pair off into positives and one is left over, so x^{5} is a large negative number. Then negative × negative = positive.
- do: 'Put the two lines together. In words: left arm up, right arm down.'
  because: A full end behavior answer always has two statements, one for each direction of x.
a: |-
  As x → −∞, f(x) → ∞ (left arm up).
  As x → ∞, f(x) → −∞ (right arm down).
check: Test one large input on each side, the two marked columns of the table. f(10) = −2 · 10^{5} = −2 · 100,000 = −200,000, far below the x-axis, so the right arm is down. f(−10) = −2 · (−10)^{5} = −2 · (−100,000) = 200,000, far above the x-axis, so the left arm is up. Both match.
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -10
    - -1
    - 0
    - 1
    - 10
    "y":
    - 200000
    - 2
    - 0
    - -2
    - -200000
    eval:
    - -10
    - 10
  caption: 'The column under −10 holds a large positive output and the column under 10 holds a large negative one: left arm up, right arm down.'
id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/example
```

## The trap

Reading −x^{4} as (−x)^{4}. The power touches only x. The minus sign in front is k = −1 and is applied last. So −x^{4} has both arms down, while (−x)^{4} = x^{4} has both arms up. Before deciding anything, write k out with its sign: k = −1, k = −2, and so on.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Keep two graphs in your head. The cup y = x² has both arms up. The curve y = x³ rises from left to right: left arm down, right arm up. Every kx^{p} with p = 2, 4, 6, ... and a positive k has the arms of the cup. Every kx^{p} with p = 1, 3, 5, ... and a positive k has the arms of y = x³. A negative k turns either picture upside down, as the dashed curve shows.'
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      xr:
      - -3
      - 3
      yr:
      - -10
      - 10
      compare:
        fn: cube
        a: -1
    caption: The solid y = x³ has its left arm down and right arm up, and the dashed y = −x³ is the same curve turned upside down by a negative k.
- label: With numbers
  text: 'The table cubes six inputs. Look at the output row: negative under the negative inputs, positive under the positive inputs, and growing fast in both directions. That is left arm down, right arm up. A positive even power such as x² would erase the minus signs: (−10)² = 100 and 10² = 100, so both ends of the row would be positive and both arms would point up.'
  visual:
    kind: fntable
    params:
      in: x
      out: x³
      x:
      - -100
      - -10
      - -1
      - 1
      - 10
      - 100
      "y":
      - -1000000
      - -1000
      - -1
      - 1
      - 1000
      - 1000000
    caption: An odd power keeps the sign of the input, so the outputs are hugely negative on the left and hugely positive on the right.
- label: As a story
  text: 'Picture two machines in a row. The first raises x to the power p, a whole number 1 or more. The second multiplies by k. Feed in a far left input such as −10. If p is even, the first machine strips the minus sign and hands on a large positive number. If p is odd, the minus sign survives. The second machine has the last word: a positive k passes the sign along, and a negative k reverses it. With p = 4 and k = −3, the input −10 becomes 10,000 and then −30,000. The left arm is down.'
  visual:
    kind: compose
    params:
      x: −10
      inner: raise to the power 4
      mid: "10,000"
      outer: multiply by −3
      out: −30,000
    caption: The power acts first and the number in front acts last, so k has the final say on the sign.
- label: As a rule of thumb
  text: '**k points the right arm. Even copies, odd opposes.** Take p to be a whole number 1 or more. On the right side x is positive and x^{p} grows past every bound as x grows, so the output heads off with the sign of k. On the left side an even power gives the same outputs as on the right, so the left arm copies. An odd power gives the same sizes with the signs reversed, so the left arm does the opposite.'
  visual:
    kind: note
    params:
      lines:
      - 'k > 0: right arm up'
      - 'k < 0: right arm down'
      - 'p even: left arm copies the right arm'
      - 'p odd: left arm does the opposite'
    caption: For a power p of 1 or more, two questions, asked in this order, settle all four cases.
- label: Why it must be true
  text: Count the negative factors. In (−10)^{4} there are four of them. They make two pairs, and each pair multiplies to +100, so the answer is 100 · 100 = 10,000, a positive number. In (−10)^{5} there is one more factor of −10 with no partner, so the answer is 10,000 · (−10) = −100,000, a negative number. Every even power pairs off completely. Every odd power has one factor left over.
  visual:
    kind: note
    params:
      lines:
      - (−10)^{4} = (−10)(−10) · (−10)(−10)
      - = 100 · 100 = 10,000
      - (−10)^{5} = 10,000 · (−10)
      - = −100,000
    caption: Negative factors cancel in pairs, so an even count leaves a positive result and an odd count leaves a negative one.
```

## Ways to say and write it

```quarry-forms
words: 'Say it as: as x goes to infinity, f of x goes to negative infinity. In arm language: the right arm goes down.'
sentence: As the inputs move farther and farther to the right, the outputs drop lower and lower without stopping.
math:
- as x → ∞, f(x) → ∞ (right arm up)
- as x → ∞, f(x) → −∞ (right arm down)
- as x → −∞, f(x) → ∞ (left arm up)
- as x → −∞, f(x) → −∞ (left arm down)
analogy: 'Like looking at a road from an airplane: the bumps disappear, and you only see whether each end heads uphill or downhill.'
visual:
  kind: graph
  params:
    fn: cube
    a: -1
    xr:
    - -3
    - 3
    yr:
    - -10
    - 10
    points:
    - - -2
      - 8
      - x → −∞, f(x) → ∞
    - - 2
      - -8
      - x → ∞, f(x) → −∞
  caption: On y = −x³ the left arm climbs while the right arm drops, and each arm gets its own line of arrow notation.
```

## Strategy

```quarry-strategy
title: Finding the end behavior of f(x) = kx^{p}
steps:
- Rewrite the function as one number times one power of x, and name k and p.
- 'Use the sign of k to set the right arm: positive is up, negative is down.'
- 'Use p to set the left arm: even copies the right arm, odd does the opposite.'
- Write one line for x → −∞ and one line for x → ∞.
- Test x = 10 and x = −10 and compare the signs of the outputs with your arms.
flow:
- ask: Is the function written as f(x) = kx^{p}, one number times one power of x, with p = 1, 2, 3, ...?
  "yes": Read off k and p, with the sign of k. Go on.
  "no": Rewrite it first, for example (−2x)^{4} = 16x^{4}. If p is 0 the graph is a flat line and this rule does not apply.
- ask: Is k positive?
  "yes": 'The right arm goes up: as x → ∞, f(x) → ∞. Go on.'
  "no": 'k is negative, so the right arm goes down: as x → ∞, f(x) → −∞. Go on.'
- ask: Is p even?
  "yes": 'The left arm copies the right arm: both up or both down.'
  "no": p is odd, so the left arm does the opposite of the right arm.
```

## Going further

```quarry-parts
- title: 'Even power, positive k: both arms up'
  plain: This is the pose of the cup y = x². An even power turns every input other than 0 into a positive number, on the left side as well as on the right. A positive k keeps those outputs positive. So the outputs climb without stopping in both directions.
  facts:
  - 'Pattern: f(x) = kx^{p} with p = 2, 4, 6, ... and k > 0'
  - 'Left arm: as x → −∞, f(x) → ∞'
  - 'Right arm: as x → ∞, f(x) → ∞'
  - 'Picture to keep: y = x²'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      xr:
      - -4
      - 4
      yr:
      - -2
      - 10
      points:
      - - -3
        - 9
        - up
      - - 3
        - 9
        - up
    caption: On y = x² the inputs −3 and 3 give the same output 9, so both arms point up.
  example:
    title: f(x) = 3x^{4}
    q: Describe the end behavior of f(x) = 3x^{4}.
    steps:
    - do: 'Say what is asked: where do the outputs go when x is far to the right, and where do they go when x is far to the left?'
      because: End behavior is about the two far ends of the graph and nothing else.
    - do: 'Name the parts: k = 3 and p = 4.'
      because: k is the number multiplying the power, and p is the exponent on x.
    - do: 'k = 3 is positive, so the right arm goes up: as x → ∞, f(x) → ∞.'
      because: A large positive x gives a large positive x^{4}, and 3 times that is still large and positive.
    - do: 'p = 4 is even, so the left arm copies the right arm: as x → −∞, f(x) → ∞.'
      because: Four negative factors make two pairs, and each pair multiplies to a positive.
    a: |-
      As x → −∞, f(x) → ∞.
      As x → ∞, f(x) → ∞.
      Both arms up.
    check: f(10) = 3 · 10^{4} = 3 · 10,000 = 30,000 and f(−10) = 3 · (−10)^{4} = 3 · 10,000 = 30,000. Both outputs are large and positive, so both arms are up.
    id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/parts/even-power-positive-k-both-arms-up/example
- title: 'Even power, negative k: both arms down'
  plain: Start from the cup and turn it over. The even power still makes every input other than 0 positive. Then the negative k multiplies each of those positive numbers and makes it negative. So the outputs drop without stopping in both directions, like an umbrella.
  facts:
  - 'Pattern: f(x) = kx^{p} with p = 2, 4, 6, ... and k < 0'
  - 'Left arm: as x → −∞, f(x) → −∞'
  - 'Right arm: as x → ∞, f(x) → −∞'
  - 'Picture to keep: y = −x²'
  visual:
    kind: graph
    params:
      fn: square
      a: -1
      xr:
      - -4
      - 4
      yr:
      - -10
      - 2
      points:
      - - -3
        - -9
        - down
      - - 3
        - -9
        - down
    caption: On y = −x² the inputs −3 and 3 both give −9, so both arms point down.
  example:
    title: f(x) = −5x²
    q: Describe the end behavior of f(x) = −5x².
    steps:
    - do: 'Say what is asked: do the outputs climb or drop far to the right, and do they climb or drop far to the left?'
      because: That pair of answers is the end behavior.
    - do: 'Name the parts: k = −5 and p = 2.'
      because: The minus sign belongs to k. The power 2 touches only x.
    - do: 'k = −5 is negative, so the right arm goes down: as x → ∞, f(x) → −∞.'
      because: A large positive x gives a large positive x², and negative × positive = negative.
    - do: 'p = 2 is even, so the left arm copies the right arm: as x → −∞, f(x) → −∞.'
      because: Squaring a negative input gives a positive number, the same as on the right, and −5 times it is negative again.
    a: |-
      As x → −∞, f(x) → −∞.
      As x → ∞, f(x) → −∞.
      Both arms down.
    check: f(10) = −5 · 10² = −5 · 100 = −500 and f(−10) = −5 · (−10)² = −5 · 100 = −500. Both outputs are negative, so both arms are down.
    id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/parts/even-power-negative-k-both-arms-down/example
- title: 'Odd power, positive k: left arm down, right arm up'
  plain: 'This is the pose of y = x³. An odd power keeps the sign of the input: negative inputs give negative results and positive inputs give positive results. A positive k leaves those signs alone. So the graph comes up from far below on the left and climbs far above on the right.'
  facts:
  - 'Pattern: f(x) = kx^{p} with p = 1, 3, 5, ... and k > 0'
  - 'Left arm: as x → −∞, f(x) → −∞'
  - 'Right arm: as x → ∞, f(x) → ∞'
  - 'Picture to keep: y = x³'
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      xr:
      - -3
      - 3
      yr:
      - -10
      - 10
      points:
      - - -2
        - -8
        - down
      - - 2
        - 8
        - up
    caption: On y = x³ the input −2 gives −8 and the input 2 gives 8, so the arms point opposite ways.
  example:
    title: f(x) = 2x³
    q: Describe the end behavior of f(x) = 2x³.
    steps:
    - do: 'Say what is asked: where do the outputs go far to the right, and where do they go far to the left?'
      because: The question is about the two arms only.
    - do: 'Name the parts: k = 2 and p = 3.'
      because: k is the number in front and p is the exponent.
    - do: 'k = 2 is positive, so the right arm goes up: as x → ∞, f(x) → ∞.'
      because: A large positive x gives a large positive x³, and 2 times it stays positive.
    - do: 'p = 3 is odd, so the left arm does the opposite: as x → −∞, f(x) → −∞.'
      because: Three negative factors leave one without a partner, so x³ is negative for negative x, and 2 times a negative is negative.
    a: |-
      As x → −∞, f(x) → −∞.
      As x → ∞, f(x) → ∞.
      Left arm down, right arm up.
    check: f(10) = 2 · 10³ = 2 · 1,000 = 2,000 and f(−10) = 2 · (−10)³ = 2 · (−1,000) = −2,000. Positive on the right and negative on the left, as claimed.
    id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/parts/odd-power-positive-k-left-arm-down-right-arm-up/example
- title: 'Odd power, negative k: left arm up, right arm down'
  plain: Start from y = x³ and turn it upside down. The odd power keeps the sign of the input, and then the negative k reverses it. Negative inputs end with positive outputs, and positive inputs end with negative outputs. So the graph starts high on the left and ends low on the right.
  facts:
  - 'Pattern: f(x) = kx^{p} with p = 1, 3, 5, ... and k < 0'
  - 'Left arm: as x → −∞, f(x) → ∞'
  - 'Right arm: as x → ∞, f(x) → −∞'
  - 'Picture to keep: y = −x³'
  visual:
    kind: graph
    params:
      fn: cube
      a: -1
      xr:
      - -3
      - 3
      yr:
      - -10
      - 10
      points:
      - - -2
        - 8
        - up
      - - 2
        - -8
        - down
    caption: On y = −x³ the input −2 gives 8 and the input 2 gives −8, so the left arm is up and the right arm is down.
  example:
    title: f(x) = −3x³
    q: Describe the end behavior of f(x) = −3x³.
    steps:
    - do: 'Say what is asked: do the outputs climb or drop far to the right, and far to the left?'
      because: End behavior needs one answer for each direction.
    - do: 'Name the parts: k = −3 and p = 3.'
      because: The minus sign is part of k.
    - do: 'k = −3 is negative, so the right arm goes down: as x → ∞, f(x) → −∞.'
      because: A large positive x gives a large positive x³, and negative × positive = negative.
    - do: 'p = 3 is odd, so the left arm does the opposite: as x → −∞, f(x) → ∞.'
      because: For a negative x, x³ is negative, and negative × negative = positive.
    a: |-
      As x → −∞, f(x) → ∞.
      As x → ∞, f(x) → −∞.
      Left arm up, right arm down.
    check: f(10) = −3 · 10³ = −3 · 1,000 = −3,000 and f(−10) = −3 · (−10)³ = −3 · (−1,000) = 3,000. Negative on the right and positive on the left, as claimed.
    id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/parts/odd-power-negative-k-left-arm-up-right-arm-down/example
```

## Common mistakes

```quarry-counter
- wrong: f(x) = −x^{4} has an even power, and an even power makes everything positive, so both arms go up.
  why: The even power makes x^{4} positive, but the minus sign in front is k = −1 and it multiplies after the power. Positive × negative = negative.
  right: Both arms go down. f(10) = −10,000 and f(−10) = −10,000.
- wrong: f(x) = −2x³ has a negative k, so f(x) → −∞ on both sides.
  why: On the left, x³ is already negative because the power is odd. Multiplying by the negative k gives negative × negative = positive.
  right: As x → −∞, f(x) → ∞, and as x → ∞, f(x) → −∞. Left arm up, right arm down. f(−10) = 2,000 and f(10) = −2,000.
- wrong: f(x) = 0.001x³ has such a small k that the arms flatten out and stop rising.
  why: The size of k changes how fast the outputs grow, not where they end up. f(1,000) = 0.001 · 1,000,000,000 = 1,000,000.
  right: 'Same arms as y = x³: left arm down, right arm up.'
- wrong: For f(x) = x², as x → −∞ the outputs must go to −∞ as well, because x is negative there.
  why: x → −∞ says where you are standing, far to the left. It says nothing yet about the height of the graph there. (−100)² = 10,000, a large positive output.
  right: As x → −∞, f(x) → ∞. The arrow on x and the arrow on f(x) are two separate statements.
- wrong: f(x) = 5x^{0} has an even power (0 is even) and a positive k, so both arms go up.
  why: This is a case where the rule does not apply. Any number other than 0 raised to the power 0 is 1, so f(x) = 5 for those inputs. The graph is a flat line at height 5 and its ends go neither up nor down.
  right: The rule needs p = 1, 2, 3, ... With p = 0 the outputs stay at k.
```

## Tips

- Memory device: **k points the right arm. Even copies, odd opposes.** Positive k, right arm up. Negative k, right arm down. Then an even p makes the left arm copy the right arm, and an odd p makes it do the opposite.
- Two pictures cover everything: the cup y = x² for even powers and the rising curve y = x³ for odd powers. If k is negative, turn the picture upside down.
- Check any answer with x = 10 and x = −10. You only need the signs of the two outputs: positive means that arm is up, negative means it is down.
- The size of k and the size of p never change the direction of an arm. Only the sign of k and whether p is even or odd matter.
- Write the hidden numbers before you decide: x^{6} is 1x^{6}, −x^{4} is −1x^{4}, and 7x is 7x^{1}.
- Do not memorize the four rows of the table. Rebuild them from the memory device or from the two pictures whenever you need them.

## Reminders

```quarry-remind
- skill: Arrow notation
  text: x → ∞ means the inputs keep growing, far to the right. x → −∞ means far to the left. f(x) → ∞ means the graph climbs without stopping, and f(x) → −∞ means it drops without stopping.
- skill: Powers of negative numbers
  text: 'An even count of negative factors gives a positive result, and an odd count gives a negative one: (−2)^{4} = 16 and (−2)³ = −8.'
- skill: Signs when multiplying
  text: 'Same signs give a positive, different signs give a negative: (−3) · (−1,000) = 3,000 and (−3) · 1,000 = −3,000.'
- skill: Powers come before multiplying
  text: In kx^{p} the power is done first and k multiplies afterward. At x = 3, −x² is −(3²) = −9, not 9.
- skill: Even and odd numbers
  text: 'Even numbers split into pairs with nothing left over: 2, 4, 6, 8. Odd numbers leave one over: 1, 3, 5, 7.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the hidden 1 in front'
  q: Describe the end behavior of f(x) = x^{6}.
  steps:
  - do: 'Say what is asked: where the outputs go far to the right and far to the left.'
    because: That is the meaning of end behavior.
  - do: 'Write the hidden number: x^{6} = 1x^{6}, so k = 1 and p = 6.'
    because: When no number is written in front, the power is multiplied by 1.
  - do: k = 1 is positive, so the right arm goes up.
    because: The sign of k sets the right arm.
  - do: p = 6 is even, so the left arm copies the right arm and goes up too.
    because: Six negative factors make three pairs, and every pair is positive.
  a: |-
    As x → −∞, f(x) → ∞.
    As x → ∞, f(x) → ∞.
    Both arms up.
  check: f(10) = 10^{6} = 1,000,000 and f(−10) = (−10)^{6} = 1,000,000. Both are large and positive.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-1-the-hidden-1-in-front
- title: 'Rung 2: the hidden power 1'
  q: Describe the end behavior of f(x) = 7x.
  steps:
  - do: 'Say what is asked: do the outputs climb or drop at each far end?'
    because: Even a straight line has two ends that go somewhere.
  - do: 'Write the hidden power: 7x = 7x^{1}, so k = 7 and p = 1.'
    because: A bare x means x to the power 1.
  - do: k = 7 is positive, so the right arm goes up.
    because: The sign of k sets the right arm.
  - do: p = 1 is odd, so the left arm does the opposite and goes down.
    because: An odd power keeps the sign of x, so negative inputs give negative outputs.
  a: |-
    As x → −∞, f(x) → −∞.
    As x → ∞, f(x) → ∞.
    Left arm down, right arm up.
  check: f(100) = 7 · 100 = 700 and f(−100) = 7 · (−100) = −700. This is a straight line that rises from left to right, which agrees.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-2-the-hidden-power-1
- title: 'Rung 3: a lone minus sign'
  q: Describe the end behavior of f(x) = −x^{4}.
  steps:
  - do: 'Say what is asked: where the outputs go far to the right and far to the left.'
    because: Two answers are needed, one for each arm.
  - do: 'Write the hidden number: −x^{4} = −1x^{4}, so k = −1 and p = 4.'
    because: The power 4 touches only x. The minus sign is a multiplication by −1 that happens after the power.
  - do: k = −1 is negative, so the right arm goes down.
    because: A large positive x^{4} times −1 is a large negative number.
  - do: p = 4 is even, so the left arm copies the right arm and goes down too.
    because: x^{4} is positive for negative x as well, and −1 times it is negative.
  a: |-
    As x → −∞, f(x) → −∞.
    As x → ∞, f(x) → −∞.
    Both arms down.
  check: f(10) = −(10^{4}) = −10,000. f(−10) = −((−10)^{4}) = −(10,000) = −10,000. Both are negative, so both arms are down.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-3-a-lone-minus-sign
- title: 'Rung 4: a fraction in front'
  q: Describe the end behavior of f(x) = [[1|2]]x^{5}.
  steps:
  - do: 'Say what is asked: do the outputs climb or drop at each far end?'
    because: That is the end behavior.
  - do: 'Name the parts: k = [[1|2]] and p = 5.'
    because: A fraction in front is still the number k.
  - do: k = [[1|2]] is positive, so the right arm goes up.
    because: Only the sign of k matters. Half of a huge positive number is still a huge positive number.
  - do: p = 5 is odd, so the left arm does the opposite and goes down.
    because: An odd power of a negative input is negative, and half of a negative number is negative.
  a: |-
    As x → −∞, f(x) → −∞.
    As x → ∞, f(x) → ∞.
    Left arm down, right arm up.
  check: f(10) = [[1|2]] · 100,000 = 50,000 and f(−10) = [[1|2]] · (−100,000) = −50,000. Positive on the right, negative on the left.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-4-a-fraction-in-front
- title: 'Rung 5: a tiny negative k'
  q: Describe the end behavior of f(x) = −0.01x^{6}.
  steps:
  - do: 'Say what is asked: where the outputs go far to the right and far to the left.'
    because: The question is about the arms, not about how flat the graph looks near 0.
  - do: 'Name the parts: k = −0.01 and p = 6.'
    because: The decimal with its minus sign is k.
  - do: k = −0.01 is negative, so the right arm goes down.
    because: The size of k changes how fast the outputs drop, not whether they drop. Only the sign decides the direction.
  - do: p = 6 is even, so the left arm copies the right arm and goes down too.
    because: x^{6} is positive on both sides, and a negative k makes both sides negative.
  a: |-
    As x → −∞, f(x) → −∞.
    As x → ∞, f(x) → −∞.
    Both arms down.
  check: f(10) = −0.01 · 1,000,000 = −10,000 and f(−10) = −0.01 · 1,000,000 = −10,000. Near the middle the graph is almost flat, since f(1) = −0.01, but farther out f(100) = −0.01 · 1,000,000,000,000 = −10,000,000,000. The tiny k delays the drop and cannot stop it.
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-5-a-tiny-negative-k
- title: 'Rung 6: backward, from the arms to the formula'
  q: The graph of a power function f(x) = kx^{p} has its left arm going up and its right arm going down. What can you say about k and p?
  steps:
  - do: 'Say what is asked: the arms are given and the formula is the unknown. Find the sign of k and whether p is even or odd.'
    because: This is the usual question run backward, so the same two facts are used in reverse.
  - do: The right arm goes down, so k is negative.
    because: The right arm always follows the sign of k.
  - do: The two arms point opposite ways, so p is odd.
    because: An even power would make the left arm copy the right arm.
  - do: Give one function that fits, such as f(x) = −x³.
    because: A concrete example lets you test the conclusion.
  a: |-
    k is negative.
    p is odd.
    One function that fits: f(x) = −x³.
  check: 'For f(x) = −x³: f(10) = −1,000, so the right arm is down, and f(−10) = −(−1,000) = 1,000, so the left arm is up. The arms cannot tell you the exact values of k and p, only the sign of k and whether p is even or odd.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-6-backward-from-the-arms-to-the-formula
- title: 'Rung 7: a minus sign inside the parentheses'
  q: Describe the end behavior of f(x) = (−2x)^{4}.
  steps:
  - do: 'Say what is asked: where the outputs go far to the right and far to the left.'
    because: Same question as before. The new part is the way the formula is written.
  - do: 'Notice that the power 4 sits on the whole parentheses. Write it out: (−2x)^{4} = (−2x)(−2x)(−2x)(−2x).'
    because: A power on parentheses repeats everything inside, the −2 included.
  - do: 'Gather the numbers and gather the x''s: (−2)(−2)(−2)(−2) = 16 and x · x · x · x = x^{4}. So f(x) = 16x^{4}.'
    because: Multiplication can be done in any order. Four factors of −2 make two pairs, each equal to 4, and 4 · 4 = 16.
  - do: Now k = 16 and p = 4. k is positive, so the right arm goes up. p is even, so the left arm copies it.
    because: The rule reads k and p from the form kx^{p}, which is why the rewriting came first.
  a: |-
    As x → −∞, f(x) → ∞.
    As x → ∞, f(x) → ∞.
    Both arms up.
  check: 'Use the original form. f(10) = (−2 · 10)^{4} = (−20)^{4} = 160,000. f(−10) = (−2 · (−10))^{4} = 20^{4} = 160,000. Both are large and positive. Compare with −2x^{4}, where the minus sign is outside the power: there f(10) = −20,000 and both arms go down.'
  id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/ladder/rung-7-a-minus-sign-inside-the-parentheses
```

## Flash cards

```quarry-flash
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/flash/what-does-the-end-behavior-of
  q: What does the **end behavior** of a function tell you?
  a: It is the view from a long way off, like a person so distant that you only see where the two arms point. It says what the outputs do when x is very far to the right, and what they do when x is very far to the left.
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/flash/for-a-power-function-f-x
  q: For a **power function** f(x) = kx^{p} with p = 1, 2, 3, ..., which fact sets the right arm and which sets the left arm?
  a: |-
    Right arm: the sign of k. Positive k points it up, negative k points it down.
    Left arm: the power p. Even p makes it match the right arm. Odd p makes it point the opposite way.
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/flash/where-do-the-two-arms-of
  q: Where do the two arms of f(x) = −2x³ point?
  a: |-
    Here k = −2 and p = 3.
    Right arm: k is negative, so as x → ∞, f(x) → −∞. The arm points down.
    Left arm: p is odd, so it does the opposite. As x → −∞, f(x) → ∞. The arm points up.
    Check: f(10) = −2000 and f(−10) = 2000.
- id: college-algebra/power-functions-and-polynomial-functions/end-behavior-of-a-power-function/flash/do-x-4-and-x-4-have-the
  q: Do −x^{4} and (−x)^{4} have the same **end behavior**?
  a: |-
    No.
    In −x^{4} the power touches only x, and k = −1 is applied last. Both arms point down.
    In (−x)^{4} the minus sign is inside the power, so it equals x^{4}. Both arms point up.
    Check with x = 10: −x^{4} gives −10000, and (−x)^{4} gives 10000.
```

## What to keep

- Exam skills: write both end-behavior arrows and work backward from the ends to the sign and exponent parity.
- A minus outside an even power flips the outputs. A minus inside that power is raised with the base.
