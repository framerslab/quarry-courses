---
id: "827d22d6-32d7-5b5e-b0fd-c511a85c6d10"
slug: intercepts-of-a-rational-function
title: Intercepts of a rational function
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions/intercepts-of-a-rational-function
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Intercepts of a rational function

## In plain words

Picture a map with two straight roads. One runs left to right: the x-axis. One runs up and down: the y-axis. The graph of a function is a hiking trail drawn on that map. An intercept is a spot where the trail meets a road, crossing it or touching it. The y-intercept is where the trail meets the up and down road. Every spot on that road has x equal to 0, so you find it by putting 0 in for x. An x-intercept is where the trail meets the left to right road. Every spot on that road has height 0, so you ask which inputs make the fraction equal 0. Those are the inputs that make the top 0, as long as the bottom is not 0 there too.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip
  a: -3
  b: 1
  h: -1
  k: 1
  xr:
  - -7
  - 7
  yr:
  - -6
  - 8
  marks:
  - asymptotes
  points:
  - - 0
    - -2
    - (0, −2)
  - - 2
    - 0
    - (2, 0)
caption: The graph of f(x) = [[x − 2|x + 1]] crosses the y-axis at (0, −2), where x is 0, and the x-axis at (2, 0), where the top is 0.
```

![The graph of y = −3/(x + 1) + 1 for x from −7 to 7, with the asymptotes marked.](./assets/diagrams/intercepts-of-a-rational-function-picture-1.svg)

## Why it works

A fraction is a division: top ÷ bottom. Zero divided by any nonzero number is 0, and no other division gives 0. If the top is 5, no bottom can turn it into 0. So the output is 0 only where the top is 0. But if the bottom is 0 at that same input, the division has no answer, the input is not in the domain, and the graph has no point there. So the top finds the candidates and the bottom can strike them out. The y-intercept uses x = 0 because every point on the y-axis has x-coordinate 0.

## The rule

Let f(x) = [[p(x)|q(x)]] be a rational function, where p(x) is the top and q(x) is the bottom.
**y-intercept:** the point (0, f(0)), when q(0) ≠ 0. When q(0) = 0 there is no y-intercept.
**x-intercepts:** every point (a, 0) where p(a) = 0 and q(a) ≠ 0. A zero of the top that also makes the bottom 0 is never an x-intercept.

## How to do it

1. Factor the top and the bottom. Use the original bottom to list the domain: every x except the ones that make the bottom 0.
2. For the y-intercept, ask whether 0 is in the domain. If it is, compute f(0) and write the point (0, f(0)). If it is not, write: no y-intercept.
3. For the x-intercepts, set the top equal to 0 and solve. These answers are the candidates.
4. Test each candidate in the original bottom. Cross out any candidate that makes the bottom 0.
5. Write each surviving candidate a as the point (a, 0).
6. Check: put each surviving candidate into the original formula. You should get 0 over a number that is not 0.

## Table

```quarry-table
head:
- Top at x = a
- Bottom at x = a
- f(a)
- What the graph does at x = a
rows:
- - "0"
  - not 0
  - "0"
  - x-intercept at (a, 0)
- - not 0
  - "0"
  - undefined
  - vertical asymptote x = a
- - "0"
  - "0"
  - undefined
  - a hole or a vertical asymptote, never an intercept
- - not 0
  - not 0
  - a number that is not 0
  - an ordinary point, off the x-axis
```

## Worked example

```quarry-example
title: Both intercepts when a factor cancels
q: 'Find the y-intercept and every x-intercept of f(x) = [[x² − x − 6|x² − 4]]. In plain words: first, the input is 0, find the output. Second, the output is 0, find every input that gives it.'
steps:
- do: 'Factor the top: x² − x − 6 = (x − 3)(x + 2).'
  because: 'Two numbers that multiply to −6 and add to −1 are −3 and 2. Multiply back to be sure: x² + 2x − 3x − 6 = x² − x − 6.'
- do: 'Factor the bottom: x² − 4 = (x − 2)(x + 2).'
  because: 'It is a difference of squares: x² − 2² = (x − 2)(x + 2).'
- do: 'Set the bottom equal to 0: (x − 2)(x + 2) = 0, so x = 2 or x = −2. The domain is every real number except −2 and 2.'
  because: 'This finds the inputs that would make the bottom zero, so we can throw them out. Plug back: 2² − 4 = 0 and (−2)² − 4 = 0.'
- do: 'y-intercept: 0 is in the domain, so compute f(0) = [[0² − 0 − 6|0² − 4]] = [[−6|−4]] = [[3|2]]. The point is (0, [[3|2]]).'
  because: Every point on the y-axis has x = 0. A negative divided by a negative is positive, and [[6|4]] reduces to [[3|2]] when top and bottom are both divided by 2.
- do: 'x-intercept candidates: set the top equal to 0. (x − 3)(x + 2) = 0, so x = 3 or x = −2.'
  because: A fraction is 0 only when its top is 0. This step finds the only inputs that could give an output of 0.
- do: 'Test x = 3 in the original bottom: 3² − 4 = 5. Keep x = 3.'
  because: "5 ≠ 0, so 3 is in the domain and f(3) = [[0|5]] = 0."
- do: 'Test x = −2 in the original bottom: (−2)² − 4 = 0. Throw out x = −2.'
  because: The bottom is 0, so −2 is not in the domain. f(−2) would be 0 ÷ 0, which is undefined.
- do: 'See what the graph does at x = −2. Cancel the common factor: f(x) = [[x − 3|x − 2]] for x ≠ −2. Put −2 into this shorter form: [[−2 − 3|−2 − 2]] = [[−5|−4]] = [[5|4]]. The graph has a hole at (−2, [[5|4]]).'
  because: This factor cancels with no copy of it left in the bottom, so it gives a hole, also called a removable discontinuity. The hole sits at height [[5|4]], above the x-axis, so the graph does not meet the x-axis there.
- do: 'Write the x-intercept: (3, 0).'
  because: "3 is the only candidate that survived the test."
a: |-
  y-intercept: (0, [[3|2]])
  x-intercept: (3, 0)
  Not an intercept: x = −2, where the graph has a hole at (−2, [[5|4]])
check: 'Second way for the y-intercept: use the shorter form [[x − 3|x − 2]] at x = 0. It gives [[−3|−2]] = [[3|2]], the same value. For the x-intercept, put 3 into the original formula: [[9 − 3 − 6|9 − 4]] = [[0|5]] = 0. For x = −2, the original formula gives [[4 + 2 − 6|4 − 4]] = [[0|0]], which is undefined, so there is no point there.'
visual:
  kind: graph
  params:
    fn: recip
    a: -1
    b: 1
    h: 2
    k: 1
    xr:
    - -5
    - 7
    yr:
    - -4
    - 6
    marks:
    - asymptotes
    points:
    - - 0
      - 1.5
      - (0, 1.5)
    - - 3
      - 0
      - (3, 0)
    holes:
    - - -2
      - 1.25
      - hole (−2, 5/4)
  caption: The curve crosses the y-axis at (0, [[3|2]]) and the x-axis at (3, 0), and the open circle at (−2, [[5|4]]) is the hole, one missing point above the x-axis.
id: college-algebra/rational-functions/intercepts-of-a-rational-function/example
```

## The trap

Keeping a zero of the top that also makes the bottom zero. For f(x) = [[x² − 1|x − 1]], the top is 0 at x = 1 and at x = −1. But x = 1 makes the bottom 0 too, so f(1) is 0 ÷ 0, which is undefined. The graph has a hole at (1, 2) there, and the only x-intercept is (−1, 0). Test every candidate in the original bottom before you call it an intercept.

## Other ways to see it

```quarry-ways
- label: In a table of values
  text: 'Here is f(x) = [[x − 2|x + 1]] at four inputs. Look at the column under the input 0: the output is −2, so the y-intercept is (0, −2). Now look along the output row for a 0. It sits under the input 2, so the x-intercept is (2, 0). The input −1 is missing from the table on purpose: it makes the bottom 0, so f(−1) is undefined.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -4
      - -2
      - 0
      - 2
      "y":
      - 2
      - 4
      - -2
      - 0
      eval:
      - 0
      solve: 0
    caption: The column under input 0 gives the y-intercept, and the 0 in the output row points up to the x-intercept.
- label: As a story
  text: 'Think of the top as a pot of money and the bottom as the number of people sharing it. Each share is 0 dollars only when the pot is empty. A pot of 5 dollars never gives shares of 0, no matter how many people share. And if 0 people show up, there is no share to talk about at all, even when the pot is empty too. Empty pot with people present: an x-intercept. Nobody present: no point on the graph.'
- label: With small numbers
  text: "0 ÷ 5 = 0. That is the only kind of division that gives 0. 5 ÷ 2 = 2.5, not 0. 5 ÷ 0 is undefined. 0 ÷ 0 is undefined. Now use f(x) = [[x − 2|x + 1]]. At x = 2 you get [[0|3]] = 0, so the graph is on the x-axis. At x = 5 you get [[3|6]] = [[1|2]], not 0. At x = −1 you get [[−3|0]], which is undefined."
- label: Why it must be true
  text: Suppose [[p|q]] = 0 and q is not 0. Multiply both sides by q. The left side becomes p and the right side becomes 0 · q = 0. So p = 0. Going the other way, if p = 0 and q is not 0, then [[0|q]] = 0. So a fraction equals 0 exactly when its top is 0 and its bottom is not.
```

## Ways to say and write it

```quarry-forms
words: 'Say: the y-intercept is f of zero. The x-intercepts are where the top is zero and the bottom is not.'
sentence: The graph crosses the y-axis at the point whose input is 0, if 0 is in the domain. The graph meets the x-axis at each input in the domain that makes the top equal to 0.
math:
- 'y-intercept: (0, f(0)), when q(0) ≠ 0'
- 'x-intercepts: (a, 0), where p(a) = 0 and q(a) ≠ 0'
- '[[p(x)|q(x)]] = 0 exactly when p(x) = 0 and q(x) ≠ 0'
analogy: A trail on a map with two roads. The y-intercept is where the trail meets the up and down road. The x-intercepts are where it meets the left to right road.
visual:
  kind: note
  params:
    lines:
    - 'y-intercept: put x = 0'
    - the point is (0, f(0))
    - 'x-intercepts: set the top = 0'
    - keep a only if the bottom ≠ 0 at a
    - the point is (a, 0)
    - 'top 0 and bottom 0: no intercept'
  caption: The top finds the candidates for x-intercepts, and the bottom decides which ones stay.
```

## Strategy

```quarry-strategy
title: Finding the intercepts of a rational function
steps:
- Factor the top and the bottom.
- Set the original bottom equal to 0 and solve. Those inputs are out of the domain. Keep the list beside you.
- 'y-intercept: if 0 is not on that list, compute f(0) and write (0, f(0)). If 0 is on the list, there is no y-intercept.'
- 'x-intercepts: set the top equal to 0 and solve to get the candidates.'
- Cross out every candidate that is on the list from step 2.
- Write each survivor a as (a, 0), then check it in the original formula.
flow:
- ask: Does x = 0 make the bottom 0?
  "yes": There is no y-intercept. The graph never touches the y-axis.
  "no": Compute f(0). The y-intercept is (0, f(0)).
- ask: Does the top equal 0 for any real number x?
  "yes": List every such x as a candidate and go on.
  "no": There are no x-intercepts. Stop.
- ask: Does this candidate also make the original bottom 0?
  "yes": Throw it out. The input is not in the domain, so the graph has a hole or a vertical asymptote there, not an intercept.
  "no": Keep it. The point (candidate, 0) is an x-intercept.
```

## Going further

```quarry-parts
- title: The y-intercept
  plain: The y-intercept is the one spot where the graph crosses the y-axis. On the y-axis you have not moved left or right at all, so x is 0. Put 0 in for every x and work out the fraction. The answer is the height of the crossing.
  facts:
  - 'How to find it: compute f(0).'
  - 'How to write it: the point (0, f(0)).'
  - 'How many: one at most, because the input 0 can give only one output.'
  - 'When there is none: when x = 0 makes the bottom 0.'
  - 'Shortcut: with top and bottom multiplied out, f(0) is the constant term of the top over the constant term of the bottom.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 2
      b: 1
      h: -2
      k: 2
      xr:
      - -8
      - 6
      yr:
      - -6
      - 10
      marks:
      - asymptotes
      points:
      - - 0
        - 3
        - (0, 3)
    caption: The graph of f(x) = [[2x + 6|x + 2]] crosses the y-axis at the one point (0, 3).
  example:
    title: A y-intercept from one substitution
    q: 'Find the y-intercept of f(x) = [[2x + 6|x + 2]]. In plain words: the input is 0. Find the output and write the point.'
    steps:
    - do: Check that 0 is allowed. The bottom at x = 0 is 0 + 2 = 2.
      because: A y-intercept exists only when 0 is in the domain. The bottom is 2, and 2 ≠ 0, so 0 is in the domain.
    - do: 'Put 0 in for every x: f(0) = [[2 · 0 + 6|0 + 2]] = [[6|2]].'
      because: Every point on the y-axis has x = 0, and 2 · 0 = 0.
    - do: 'Divide: [[6|2]] = 3.'
      because: "6 ÷ 2 = 3."
    - do: 'Write the point: (0, 3).'
      because: An intercept is a point. The input 0 goes first and the output 3 goes second.
    a: 'y-intercept: (0, 3)'
    check: 'Second way: factor the top first. 2x + 6 = 2(x + 3), so f(0) = [[2(0 + 3)|0 + 2]] = [[6|2]] = 3. The picture agrees: the curve crosses the y-axis at height 3.'
    id: college-algebra/rational-functions/intercepts-of-a-rational-function/parts/the-y-intercept/example
  tips:
  - If the bottom has no constant term, as in x² − x, then x = 0 makes the bottom 0 and there is no y-intercept.
- title: The x-intercepts
  plain: An x-intercept is a spot where the graph touches or crosses the x-axis. On the x-axis the height is 0, so the output of the function is 0. A fraction has the value 0 only when its top is 0. So you solve top = 0, then make sure the bottom is not 0 at each answer.
  facts:
  - 'How to find them: set the top equal to 0 and solve, then test each answer in the original bottom.'
  - 'How to write one: the point (a, 0).'
  - 'How many: when the top is not the constant 0, none, one, or several, and never more than the degree of the top. A top that is the constant 0 puts an x-intercept at every input in the domain.'
  - 'When there are none: when the top is never 0, or when every zero of the top also makes the bottom 0.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 6
      b: 1
      h: -1
      k: 2
      xr:
      - -9
      - 7
      yr:
      - -8
      - 12
      marks:
      - asymptotes
      points:
      - - -4
        - 0
        - (−4, 0)
    caption: The graph of g(x) = [[2x + 8|x + 1]] crosses the x-axis at (−4, 0), the input where the top is 0.
  example:
    title: An x-intercept from the top
    q: 'Find every x-intercept of g(x) = [[2x + 8|x + 1]]. In plain words: the output is 0. Find every input that gives it.'
    steps:
    - do: 'Set the top equal to 0: 2x + 8 = 0.'
      because: A fraction is 0 only when its top is 0. This step finds the only inputs that could give an output of 0.
    - do: 'Subtract 8 from both sides: 2x = −8. Then divide both sides by 2: x = −4.'
      because: 'Undo the + 8 first, then undo the multiplying by 2. Plug back: 2(−4) + 8 = −8 + 8 = 0, so the top is 0 at x = −4.'
    - do: 'Test the bottom at x = −4: −4 + 1 = −3.'
      because: A candidate counts only when the bottom is not 0 there. The bottom is −3, and −3 ≠ 0, so x = −4 stays.
    - do: 'Write the point: (−4, 0).'
      because: The input −4 goes first and the output 0 goes second.
    a: 'x-intercept: (−4, 0)'
    check: 'Put −4 into the whole formula: g(−4) = [[2(−4) + 8|−4 + 1]] = [[0|−3]] = 0. The output is 0, so the point is on the x-axis.'
    id: college-algebra/rational-functions/intercepts-of-a-rational-function/parts/the-x-intercepts/example
  tips:
  - The bottom never creates an x-intercept. It can only remove one.
```

## Common mistakes

```quarry-counter
- wrong: For g(x) = [[x² − 9|x − 3]], the top is 0 at x = 3 and x = −3, so the x-intercepts are (3, 0) and (−3, 0).
  why: x = 3 makes the bottom 0, so g(3) is undefined. After canceling, g(x) = x + 3 for x ≠ 3, and the graph has a hole at (3, 6).
  right: 'The only x-intercept is (−3, 0). Check: g(−3) = [[9 − 9|−3 − 3]] = [[0|−6]] = 0.'
- wrong: For h(x) = [[x + 4|x − 5]], setting the bottom equal to 0 gives x = 5, so the x-intercept is (5, 0).
  why: A zero of the bottom is where the function is undefined. Here it marks the vertical asymptote x = 5, the opposite of a point on the graph.
  right: 'Set the top equal to 0: x + 4 = 0, so x = −4. The bottom there is −9, not 0. The x-intercept is (−4, 0).'
- wrong: For k(x) = [[x + 2|x]], k(0) = [[2|0]] = 0, so the y-intercept is (0, 0).
  why: "2 ÷ 0 is not 0. It is undefined. The input 0 is not in the domain, and the y-axis is the vertical asymptote x = 0."
  right: k has no y-intercept. It does have an x-intercept at (−2, 0), because k(−2) = [[0|−2]] = 0.
- wrong: Every rational function has an x-intercept, so m(x) = [[5|x² + 1]] must cross the x-axis somewhere.
  why: The rule does not produce an intercept when the top is never 0. The top here is 5 for every input.
  right: m has no x-intercepts. It has a y-intercept at (0, 5), because m(0) = [[5|0 + 1]] = 5.
- wrong: For f(x) = [[x − 4|x + 2]], the top is 0 at x = 4, so the x-intercept is (0, 4).
  why: The numbers are in the wrong slots. (0, 4) is a point on the y-axis.
  right: 'The input goes first: the x-intercept is (4, 0).'
```

## Tips

- Memory device: zero the other letter. For the y-intercept, make x zero. For the x-intercepts, make y zero, and y is zero only where the top is zero.
- Memory device: the top proposes, the bottom vetoes. The top gives the candidates. The bottom can only remove them.
- Shortcut for f(0): with top and bottom multiplied out, every term with x becomes 0, so f(0) is the constant term of the top over the constant term of the bottom. For [[x² − x − 6|x² − 4]] that is [[−6|−4]] = [[3|2]].
- Write every intercept as a point. An x-intercept looks like (a, 0). A y-intercept looks like (0, b). The 0 sits in the slot of the other letter.
- Check an x-intercept in the original formula, not the canceled one. You should see 0 over a nonzero number.
- A rational function has at most one y-intercept, but it can have several x-intercepts or none.
- You do not need to memorize this rule. Rebuild it from one fact: 0 ÷ 5 = 0, and nothing divided by 0 has an answer.

## Reminders

```quarry-remind
- skill: Dividing with zero
  text: "0 ÷ 5 = 0, because 0 shared among 5 is 0 each. 5 ÷ 0 and 0 ÷ 0 are undefined: there is no answer."
- skill: Zero product property
  text: If two things multiply to 0, at least one of them is 0. From (x − 3)(x + 2) = 0 you get x − 3 = 0 or x + 2 = 0, so x = 3 or x = −2.
- skill: The domain of a rational function
  text: Every real number except the inputs that make the bottom 0. For [[1|x − 4]] the domain is every x except 4.
- skill: Holes and vertical asymptotes
  text: A factor (x − a) that cancels from top and bottom with no copy of it left in the bottom leaves a hole at x = a, also called a removable discontinuity. A real zero of the bottom that remains after canceling gives a vertical asymptote.
- skill: Factoring x² + bx + c
  text: Find two numbers that multiply to c and add to b. For x² − x − 6 they are −3 and 2, so x² − x − 6 = (x − 3)(x + 2).
- skill: Difference of squares
  text: a² − b² = (a − b)(a + b). So x² − 4 = (x − 2)(x + 2).
- skill: Signs when dividing
  text: 'A negative divided by a negative is positive: [[−6|−4]] = [[6|4]] = [[3|2]]. A positive divided by a negative is negative: [[8|−2]] = −4.'
- skill: Writing a point
  text: 'A point is (x, y): input first, output second. (3, 0) is on the x-axis. (0, 3) is on the y-axis.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one of each, nothing to cancel'
  q: 'Find the intercepts of f(x) = [[x − 4|x + 2]]. In plain words: find the output when the input is 0, then find every input whose output is 0.'
  steps:
  - do: 'Set the bottom equal to 0: x + 2 = 0, so x = −2. The domain is every x except −2.'
    because: 'This finds the one input that would make the bottom zero, so we can throw it out. Plug back: −2 + 2 = 0.'
  - do: 'y-intercept: f(0) = [[0 − 4|0 + 2]] = [[−4|2]] = −2. The point is (0, −2).'
    because: "0 is in the domain, and every point on the y-axis has x = 0."
  - do: 'Set the top equal to 0: x − 4 = 0, so x = 4.'
    because: 'The output is 0 only where the top is 0. Plug back: 4 − 4 = 0.'
  - do: 'Test the bottom at x = 4: 4 + 2 = 6. Keep x = 4. The point is (4, 0).'
    because: "6 ≠ 0, so 4 is in the domain."
  a: |-
    y-intercept: (0, −2)
    x-intercept: (4, 0)
  check: 'Put 4 into the whole formula: [[4 − 4|4 + 2]] = [[0|6]] = 0. The picture shows the same two crossings.'
  visual:
    kind: graph
    params:
      fn: recip
      a: -6
      b: 1
      h: -2
      k: 1
      xr:
      - -10
      - 8
      yr:
      - -8
      - 10
      marks:
      - asymptotes
      points:
      - - 0
        - -2
        - (0, −2)
      - - 4
        - 0
        - (4, 0)
    caption: The graph of f(x) = [[x − 4|x + 2]] crosses the y-axis at (0, −2) and the x-axis at (4, 0).
  id: college-algebra/rational-functions/intercepts-of-a-rational-function/ladder/rung-1-one-of-each-nothing-to-cancel
- title: 'Rung 2: a top that is never zero'
  q: 'Find the intercepts of f(x) = [[8|x − 2]]. In plain words: find the output when the input is 0, then find every input whose output is 0.'
  steps:
  - do: 'Set the bottom equal to 0: x − 2 = 0, so x = 2. The domain is every x except 2.'
    because: 'This finds the input to throw out. Plug back: 2 − 2 = 0.'
  - do: 'y-intercept: f(0) = [[8|0 − 2]] = [[8|−2]] = −4. The point is (0, −4).'
    because: "0 is in the domain. A positive divided by a negative is negative."
  - do: Look at the top. It is the number 8. It has no x in it, so it is never 0.
    because: The output can be 0 only where the top is 0, and 8 is never 0.
  - do: 'Write: no x-intercepts.'
    because: There are no candidates to test.
  a: |-
    y-intercept: (0, −4)
    x-intercepts: none
  check: 'Second way: try to solve [[8|x − 2]] = 0. Multiply both sides by (x − 2). You get 8 = 0, which is false, so no input works. This fits the horizontal asymptote y = 0: the curve gets close to the x-axis but never reaches it.'
  visual:
    kind: graph
    params:
      fn: recip
      a: 8
      b: 1
      h: 2
      k: 0
      xr:
      - -6
      - 10
      yr:
      - -10
      - 10
      marks:
      - asymptotes
      points:
      - - 0
        - -4
        - (0, −4)
    caption: The graph of f(x) = [[8|x − 2]] crosses the y-axis at (0, −4) and never touches the x-axis.
  id: college-algebra/rational-functions/intercepts-of-a-rational-function/ladder/rung-2-a-top-that-is-never-zero
- title: 'Rung 3: two x-intercepts'
  q: 'Find the intercepts of f(x) = [[x² − 4x + 3|x + 3]]. In plain words: find the output when the input is 0, then find every input whose output is 0.'
  steps:
  - do: 'Set the bottom equal to 0: x + 3 = 0, so x = −3. The domain is every x except −3.'
    because: 'This finds the input to throw out. Plug back: −3 + 3 = 0.'
  - do: 'y-intercept: f(0) = [[0 − 0 + 3|0 + 3]] = [[3|3]] = 1. The point is (0, 1).'
    because: "0 is in the domain, and every term with x becomes 0."
  - do: 'Factor the top: x² − 4x + 3 = (x − 1)(x − 3).'
    because: Two numbers that multiply to 3 and add to −4 are −1 and −3.
  - do: 'Set the top equal to 0: (x − 1)(x − 3) = 0, so x = 1 or x = 3.'
    because: If a product is 0, one of its factors is 0. These are the candidates.
  - do: 'Test the bottom. At x = 1: 1 + 3 = 4. At x = 3: 3 + 3 = 6. Keep both.'
    because: Neither bottom is 0, so both inputs are in the domain.
  a: |-
    y-intercept: (0, 1)
    x-intercepts: (1, 0) and (3, 0)
  check: f(1) = [[1 − 4 + 3|1 + 3]] = [[0|4]] = 0. f(3) = [[9 − 12 + 3|3 + 3]] = [[0|6]] = 0. Both outputs are 0.
  id: college-algebra/rational-functions/intercepts-of-a-rational-function/ladder/rung-3-two-x-intercepts
- title: 'Rung 4: no y-intercept'
  q: 'Find the intercepts of f(x) = [[x² − 16|2x]]. In plain words: find the output when the input is 0, if there is one, then find every input whose output is 0.'
  steps:
  - do: 'Set the bottom equal to 0: 2x = 0, so x = 0. The domain is every x except 0.'
    because: 'This finds the input to throw out. Plug back: 2 · 0 = 0.'
  - do: 'y-intercept: 0 is not in the domain, so there is none.'
    because: f(0) would be [[−16|0]], and dividing by 0 has no answer. The top is not 0 there, so the y-axis itself is a vertical asymptote, x = 0.
  - do: 'Factor the top: x² − 16 = (x − 4)(x + 4).'
    because: 'It is a difference of squares: x² − 4².'
  - do: 'Set the top equal to 0: (x − 4)(x + 4) = 0, so x = 4 or x = −4.'
    because: These are the only inputs that could give an output of 0.
  - do: 'Test the bottom. At x = 4: 2 · 4 = 8. At x = −4: 2 · (−4) = −8. Keep both.'
    because: Neither bottom is 0.
  a: |-
    y-intercept: none
    x-intercepts: (4, 0) and (−4, 0)
  check: f(4) = [[16 − 16|8]] = [[0|8]] = 0. f(−4) = [[16 − 16|−8]] = [[0|−8]] = 0. Both outputs are 0.
  id: college-algebra/rational-functions/intercepts-of-a-rational-function/ladder/rung-4-no-y-intercept
- title: 'Rung 5: a hole on the y-axis'
  q: 'Find the intercepts of f(x) = [[x² + 2x|x² − x]]. In plain words: find the output when the input is 0, if there is one, then find every input whose output is 0.'
  steps:
  - do: 'Factor the top: x² + 2x = x(x + 2). Factor the bottom: x² − x = x(x − 1).'
    because: Each term on top has a factor of x, and so does each term on the bottom.
  - do: 'Set the bottom equal to 0: x(x − 1) = 0, so x = 0 or x = 1. The domain is every x except 0 and 1.'
    because: 'This finds the inputs to throw out. Plug back: 0² − 0 = 0 and 1² − 1 = 0.'
  - do: 'y-intercept: 0 is not in the domain, so there is none.'
    because: f(0) would be [[0|0]], which is undefined.
  - do: 'See what happens at x = 0. Cancel the common factor x: f(x) = [[x + 2|x − 1]] for x ≠ 0. Put 0 into this shorter form: [[0 + 2|0 − 1]] = [[2|−1]] = −2. The graph has a hole at (0, −2).'
    because: The factor cancels with no copy of it left in the bottom, so it gives a hole. The hole sits on the y-axis, so the curve is missing the exact point where it would have crossed.
  - do: 'Set the top equal to 0: x(x + 2) = 0, so x = 0 or x = −2.'
    because: These are the candidates for x-intercepts.
  - do: Test the original bottom. At x = 0 it is 0, so throw out 0. At x = −2 it is (−2)² − (−2) = 4 + 2 = 6, so keep −2.
    because: Only candidates in the domain count.
  a: |-
    y-intercept: none (the graph has a hole at (0, −2))
    x-intercept: (−2, 0)
  check: f(−2) = [[4 − 4|4 + 2]] = [[0|6]] = 0, so (−2, 0) is on the graph. At x = 0 the original formula gives [[0 + 0|0 − 0]] = [[0|0]], undefined, so there is no point on the y-axis.
  id: college-algebra/rational-functions/intercepts-of-a-rational-function/ladder/rung-5-a-hole-on-the-y-axis
- title: 'Rung 6: one point that is both intercepts, and a zero that is thrown out'
  q: 'Find the intercepts of f(x) = [[2x² − 6x|x² − 9]]. In plain words: find the output when the input is 0, then find every input whose output is 0.'
  steps:
  - do: 'Factor the top: 2x² − 6x = 2x(x − 3). Factor the bottom: x² − 9 = (x − 3)(x + 3).'
    because: Both top terms share the factor 2x. The bottom is a difference of squares, x² − 3².
  - do: 'Set the bottom equal to 0: (x − 3)(x + 3) = 0, so x = 3 or x = −3. The domain is every x except −3 and 3.'
    because: 'This finds the inputs to throw out. Plug back: 3² − 9 = 0 and (−3)² − 9 = 0.'
  - do: 'y-intercept: f(0) = [[0 − 0|0 − 9]] = [[0|−9]] = 0. The point is (0, 0).'
    because: "0 is in the domain, and 0 divided by a nonzero number is 0."
  - do: 'Set the top equal to 0: 2x(x − 3) = 0, so 2x = 0 or x − 3 = 0. That gives x = 0 or x = 3.'
    because: If a product is 0, one of its factors is 0. These are the candidates.
  - do: Test the original bottom. At x = 0 it is −9, so keep 0. At x = 3 it is 0, so throw out 3.
    because: "3 is not in the domain."
  - do: 'See what happens at x = 3. Cancel (x − 3): f(x) = [[2x|x + 3]] for x ≠ 3. Put 3 into this shorter form: [[6|6]] = 1. The graph has a hole at (3, 1).'
    because: The factor cancels with no copy of it left in the bottom, so it gives a hole. It sits at height 1, not on the x-axis.
  a: |-
    y-intercept: (0, 0)
    x-intercept: (0, 0), the same point
    Not an intercept: x = 3, where the graph has a hole at (3, 1)
  check: The shorter form at x = 0 gives [[0|3]] = 0, matching the original. The original at x = 3 gives [[18 − 18|9 − 9]] = [[0|0]], undefined. A graph that passes through the origin meets both axes there, so one point can be both intercepts.
  id: college-algebra/rational-functions/intercepts-of-a-rational-function/ladder/rung-6-one-point-that-is-both-intercepts-and-a-zero-that-is-thrown-out
```

## Flash cards

```quarry-flash
- id: college-algebra/rational-functions/intercepts-of-a-rational-function/flash/on-the-map-picture-the-y-intercept
  q: On the map picture, the y-intercept is where the trail crosses the up and down road. How do you find it for a rational function?
  a: |-
    Put 0 in for x, because every spot on the y-axis has x equal to 0.
    If the bottom is not 0 there, the y-intercept is the point (0, f(0)).
    If the bottom is 0 at x = 0, then 0 is not in the domain and there is no y-intercept.
- id: college-algebra/rational-functions/intercepts-of-a-rational-function/flash/why-do-you-look-only-at
  q: Why do you look only at the top of the fraction to find the candidates for x-intercepts?
  a: A fraction is top ÷ bottom. Zero divided by a nonzero number is 0, and no other division gives 0. So the output can be 0 only where the top is 0.
- id: college-algebra/rational-functions/intercepts-of-a-rational-function/flash/the-top-of-a-rational-function
  q: The top of a rational function is 0 at x = 4, and the bottom is also 0 at x = 4. Is (4, 0) an x-intercept?
  a: No. At x = 4 the function is 0 ÷ 0, which is undefined. So 4 is not in the domain and the graph has no point there. A zero of the top counts only when the bottom is not 0 at that same input.
- id: college-algebra/rational-functions/intercepts-of-a-rational-function/flash/find-the-intercepts-of-f-x
  q: Find the intercepts of f(x) = [[x − 3|x + 2]].
  a: |-
    y-intercept: f(0) = [[0 − 3|0 + 2]] = −[[3|2]], so the point is (0, −[[3|2]]).
    x-intercept: the top is 0 at x = 3. The bottom there is 3 + 2 = 5, which is not 0, so the point is (3, 0).
    Check: f(3) = [[0|5]] = 0.
```
