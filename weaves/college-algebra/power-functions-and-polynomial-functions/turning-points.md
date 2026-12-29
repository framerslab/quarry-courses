---
id: "7e5810e2-3b64-56b3-9e8b-bfcd4f1cb617"
slug: turning-points
title: Turning points
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions/turning-points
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
    section: "3.3 Power Functions and Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-3-power-functions-and-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: A turning point is where a graph changes from increasing to decreasing or from decreasing to increasing; a polynomial of degree n has at most n − 1 turning points.
---

# Turning points

## In plain words

**The big picture.** Use a graph’s changes of direction to put a lower bound on its degree. The degree limits how many turns are possible. Combine this with intercepts and end behavior from earlier lessons to prepare for sketching polynomial graphs in the next unit.

Picture the graph as a hiking trail that you walk from left to right. Sometimes you climb and sometimes you go down. A hilltop is a spot where climbing switches to going down. The bottom of a dip is a spot where going down switches to climbing. Each of those spots is a **turning point**: a place where the graph turns around. A polynomial cannot have as many hilltops and dips as it likes. Its degree sets a limit. A polynomial of degree n, where n is 1 or more, has at most n − 1 turning points. Degree 2 allows 1. Degree 5 allows 4. Read backward, a graph with 3 turning points needs a degree of 4 or more.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  xr:
  - -3
  - 3
  yr:
  - -1
  - 9
  points:
  - - 0
    - 0
    - turning point (0, 0)
caption: 'The graph of y = x² falls, bottoms out at (0, 0) and rises: one turning point, which is all that degree 2 allows.'
```

![The graph of y = x² for x from −3 to 3.](./assets/diagrams/turning-points-picture-1.svg)

## Why it works

At a turning point the graph is level for an instant: at a peak it has stopped climbing and has not started down yet, and at a valley it has stopped falling and has not started up yet. Calculus proves that, for a polynomial of degree n of 1 or more, the steepness is described by a polynomial of degree n − 1. Take that one fact on trust here. A polynomial of degree n − 1 has at most n − 1 x-intercepts, because each x-intercept c uses up one factor (x − c). So the steepness can be zero in at most n − 1 places, and every turning point needs one. Some level spots do not turn, which is why the rule says at most.

## The rule

A **turning point** is a point where the graph changes from rising to falling (a peak) or from falling to rising (a valley), read left to right. [src:openstax]
A polynomial of degree n, where n is 1 or more, has at most n − 1 turning points. [src:openstax]
Backward: a polynomial that is not constant and whose graph has t turning points has degree at least t + 1.

## How to do it

1. Use the turning-point definition on the graph described in the example. Read left to right: falling changes to rising at (−2, −13), rising changes to falling at (0, 3), and falling changes to rising at (2, −13). Count these direction changes, not the ends or a flat spot that keeps rising.
2. Count t = 3 turns. Apply the bound t <= n − 1: 3 <= n − 1 gives n >= 4 after adding 1 to both sides. This is a lower bound, because a degree can allow more turns than a graph actually has.
3. Use the end-behavior rule from the earlier lesson. Both ends point up, so the degree is even and the leading coefficient is positive. The smallest even degree allowed by the turn count is 4.
4. Check that degree 4 can fit the stated shape with the example’s formula f(x) = x^{4} − 8x² + 3. Its degree is 4 and its leading coefficient 1 is positive, so it allows at most 3 turns and both arms point up. Multiplying out (x² − 4)² − 13 gives x^{4} − 8x² + 16 − 13 = x^{4} − 8x² + 3, so f(x) = (x² − 4)² − 13. A square is never negative and is 0 only where x² − 4 = 0, at x = −2 and x = 2, so the lowest outputs are −13 there. Between them, x² − 4 runs from 0 down to −4 at x = 0 and back to 0, so its square climbs from 0 to 16 and falls back: the graph rises to (0, 3) and falls again. Outside −2 and 2 the square only grows, so both arms rise.
5. Finish the check by substitution: f(−2) = 16 − 32 + 3 = −13, f(0) = 3 and f(2) = 16 − 32 + 3 = −13. This degree-4 polynomial has the three stated turns and both arms up, so degree 4 is possible as well as being the lower bound.

## Table

```quarry-table
head:
- Degree n
- 'Limit: n − 1 turning points'
- Counts that can happen
- Examples
rows:
- - "1"
  - "0"
  - "0"
  - 'y = 2x + 1 has 0: a line never turns'
- - "2"
  - "1"
  - "1"
  - 'y = x² has 1: one valley'
- - "3"
  - "2"
  - "0 or 2"
  - |-
    y = x³ has 0
    y = x³ − 3x has 2
- - "4"
  - "3"
  - "1 or 3"
  - |-
    y = x^{4} has 1
    y = x^{4} − 8x² + 3 has 3
- - "5"
  - "4"
  - "0, 2 or 4"
  - |-
    y = x^{5} has 0
    y = x^{5} − 5x³ + 4x has 4
```

## Worked example

```quarry-example
title: Bound the degree from a graph with three turning points
q: 'A polynomial f has this graph, read left to right: it comes down from the upper left to a valley at (−2, −13), climbs to a peak at (0, 3), drops to a valley at (2, −13), and then climbs to the upper right forever. The table lists seven points on the graph. How many turning points does the graph have? What is the least possible degree of f? Is the leading coefficient positive or negative?'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -3
    - -2
    - -1
    - 0
    - 1
    - 2
    - 3
    "y":
    - 12
    - -13
    - -4
    - 3
    - -4
    - -13
    - 12
    eval:
    - -2
    - 0
    - 2
  caption: 'The outputs fall, rise, fall and rise again: the three marked columns are where the direction switches.'
steps:
- do: Say what is asked. Count the places where the graph turns around, use that count to find the smallest degree the polynomial could have, then read the sign of the leading coefficient from the arms.
  because: The rule connects the number of turning points to the degree, so the count comes first.
- do: 'Trace left to right. In the table the outputs fall from 12 (the column under −3) to −13 (the column under −2), then rise to −4 and 3. The graph switches from falling to rising at (−2, −13). Mark it: a valley.'
  because: A turning point is a place where falling changes to rising, or rising changes to falling.
- do: 'Keep tracing. The outputs rise to 3 (the column under 0), then fall to −4 and −13. The graph switches from rising to falling at (0, 3). Mark it: a peak.'
  because: Rising, then falling, is the other kind of turning point.
- do: 'Keep tracing. The outputs fall to −13 (the column under 2), then rise to 12 (the column under 3) and keep rising. The graph switches from falling to rising at (2, −13). Mark it: a valley.'
  because: Every switch counts, including a second valley at the same height as the first.
- do: 'Count the marks: t = 3 turning points.'
  because: There are three switches of direction and no others. The two arms are not turning points, because the graph does not turn around there.
- do: 'Use the rule backward. A degree n allows at most n − 1 turning points, so 3 <= n − 1. Add 1 to both sides: 4 <= n. This step finds the smallest degree that has room for 3 turning points: the degree is at least 4.'
  because: Adding the same number to both sides of an inequality keeps it true.
- do: Read the arms. The left arm points up and the right arm points up. Arms pointing the same way mean an even degree, and a right arm pointing up means a positive leading coefficient.
  because: 'End behavior comes from the leading term: an even power with a positive coefficient is large and positive at both ends.'
- do: Put the two facts together. The degree is at least 4 and it is even, so the least possible degree is 4, and it cannot be 5.
  because: The graph shows how many turning points the formula must allow, and 4 is the smallest even degree with room for three.
a: |-
  Turning points: 3, at (−2, −13), (0, 3) and (2, −13).
  Least possible degree: 4 (the degree is even and at least 4).
  Leading coefficient: positive.
check: 'Second way: try the small degrees one at a time. Degree 1 allows 0 turning points, degree 2 allows 1, degree 3 allows 2. None has room for 3. Degree 4 allows 3, so 4 is the smallest that works. To see that degree 4 really can do it, test f(x) = x^{4} − 8x² + 3 against the table: f(−2) = 16 − 32 + 3 = −13, f(0) = 3, f(3) = 81 − 72 + 3 = 12. All three match.'
id: college-algebra/power-functions-and-polynomial-functions/turning-points/example
```

## The trap

Reading 'at most' as 'exactly'. A degree 3 polynomial does not have to have 2 turning points: y = x³ has none. A graph with 3 turning points does not have to come from degree 4: it could come from degree 6. Going from a formula of degree 1 or more, say 'at most n − 1 turning points'. Going from a graph that is not a flat line, say 'degree at least t + 1'.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'Take f(x) = x³ − 3x and read the output row of the table left to right: −18, −2, 2, 0, −2, 2, 18. The outputs climb to 2 (the column under −1), drop through 0 to −2 (the column under 1), then climb again. Two switches of direction, so two turning points: a peak at (−1, 2) and a valley at (1, −2). The degree is 3 and 3 − 1 = 2, so this graph uses its full allowance. A table can miss a turn that sits between two columns, so a graph is the safer place to count. Here the graph agrees with the table.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -3
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - -18
      - -2
      - 2
      - 0
      - -2
      - 2
      - 18
      eval:
      - -1
      - 1
    caption: 'The outputs rise to 2 under −1, fall to −2 under 1, then rise again: the two marked columns hold the two turning points.'
- label: As a story
  text: Think of the temperature over one day. It climbs through the morning, tops out in the middle of the afternoon, and drops through the night until dawn, when it starts climbing again. The afternoon high and the dawn low are the turning points of the day's temperature graph. Nothing special happens at noon, when the temperature is still climbing, even if it passes a round number like 70 degrees on the way up. Passing a level is not turning around. In the same way, a graph crossing the x-axis is not a turning point unless the graph also switches direction there.
- label: The rule is a limit, not a count
  text: Look at y = x³. Its degree is 3, so it is allowed up to 3 − 1 = 2 turning points. It uses none. The graph climbs, levels off for an instant at (0, 0), and keeps climbing. It never comes back down, so nothing turned around. The degree tells you the most turning points a graph can have. The graph is free to have fewer.
  visual:
    kind: graph
    params:
      fn: cube
      xr:
      - -2
      - 2
      yr:
      - -8
      - 8
      points:
      - - 0
        - 0
        - level, but no turn
    caption: The graph of y = x³ flattens at (0, 0) and keeps rising, so a degree 3 graph can have zero turning points.
- label: Rule of thumb
  text: 'Forward, subtract. Backward, add for a lower bound. For a nonconstant polynomial, degree minus 1 is the most turns. Turns plus 1 is the degree bound from that count alone. Look at the whole picture too: a curved graph with a level crossing cannot be a line, even when it has zero turns. The parabola y = x² anchors the count: degree 2, one turn.'
  visual:
    kind: note
    params:
      lines:
      - 'Degree n >= 1: at most n − 1 turning points'
      - 'Not constant, t turning points: degree at least t + 1'
      - 'Anchor: y = x² has degree 2 and 1 turn'
    caption: The same rule read in both directions, with the parabola as the anchor to rebuild it from.
- label: Why the count matches the arms
  text: 'Suppose both arms point up. Reading left to right, the graph starts out falling, because it is coming down from the upper left, and it ends up rising. To start falling and end rising, it must switch direction an odd number of times: 1, 3, 5 and so on. For a polynomial that is not constant, arms pointing the same way mean an even degree, so an even degree goes with an odd number of turning points. Now suppose the arms point opposite ways. Then the graph starts and ends going the same direction, so it switches an even number of times: 0, 2, 4 and so on. That is an odd degree. This gives a free check on every count.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: ''the graph turns around here.'' For the rule, say: ''a polynomial of degree n, with n at least 1, has at most n minus 1 turning points.'''
sentence: A turning point is a point on a graph where the graph changes from rising to falling or from falling to rising. For a polynomial of degree 1 or more, the number of turning points is at most one less than its degree.
math:
- 'degree n >= 1: number of turning points <= n − 1'
- n >= t + 1 for a polynomial that is not constant, where t is the number of turning points
- 'degree 2: at most 1. degree 3: at most 2. degree 4: at most 3'
- 'graph words: a peak (rising, then falling) or a valley (falling, then rising)'
analogy: 'A hilltop or the bottom of a dip on a trail: the spot where uphill becomes downhill, or downhill becomes uphill.'
visual:
  kind: graph
  params:
    fn: square
    a: -1
    k: 4
    xr:
    - -3
    - 3
    yr:
    - -5
    - 5
    points:
    - - 0
      - 4
      - peak (0, 4)
  caption: 'The graph of y = −x² + 4 rises to (0, 4) and then falls: the peak is its one turning point.'
```

## Strategy

```quarry-strategy
title: Bounding the degree from a graph
steps:
- Trace the graph left to right with a finger or a pencil tip.
- Mark every peak (rising, then falling) and every valley (falling, then rising).
- Count the marks. Call the count t.
- 'Add 1 to t for a lower bound. Check the whole graph before naming the least degree: curvature or a level crossing can rule out a line.'
- Use the end behavior to check the degree parity. If the question gives only turns and end directions, report the least degree those clues allow.
- 'Read the right arm: up means a positive leading coefficient, down means a negative one.'
flow:
- ask: Do you have the formula?
  "yes": Find the degree n. If n is 1 or more, the graph has at most n − 1 turning points; a constant has none. You are done.
  "no": You have a graph. Go on.
- ask: At this spot, does the graph switch between rising and falling?
  "yes": Count it as a turning point.
  "no": Do not count it. A level spot that keeps going the same way is not a turning point, and neither is a crossing of the x-axis where the graph keeps rising or keeps falling.
- ask: Have you traced the whole graph and counted t turning points?
  "yes": The degree is at least t + 1, unless the graph is a flat line.
  "no": Keep tracing to the right.
- ask: Do both arms point the same way?
  "yes": The degree is even, so t should be odd. If it is not, recount, and look for turns outside the picture.
  "no": The degree is odd, so t should be even (zero counts as even). If it is not, recount, and look for turns outside the picture.
```

## Going further

```quarry-parts
- title: Could this be a polynomial graph?
  plain: Before counting hills, check whether the road is the right kind of road. A polynomial graph is smooth and unbroken for every real input. You can reject a corner, a hole, a jump or a vertical asymptote. An asymptote is a line the graph approaches; a vertical one can have heights grow without bound near one input.
  facts:
  - 'Why: a finite sum of whole-number powers is defined and continuous for every real x. Its slope is a polynomial too, so it has no sharp corner.'
  - 'Rule: any missing real input, jump, corner or vertical asymptote rules out a polynomial.'
  - A nonconstant polynomial also grows without bound at both far ends. A nonconstant curve that approaches a fixed height at an end is not a polynomial.
  - 'Method: check the domain and joins, check the ends, then count turns only if a polynomial is possible.'
  - A smooth unbroken picture can be consistent with a polynomial. Those features alone do not prove that its formula is a polynomial.
  visual:
    kind: graph
    params:
      fn: abs
      h: 4
      k: 6
      xr:
      - 0
      - 8
      yr:
      - 4
      - 11
      points:
      - - 4
        - 6
        - corner
    caption: A sharp V is a corner, even though the graph has no gap.
  example:
    id: college-algebra/power-functions-and-polynomial-functions/turning-points/extension/graph-screen-example
    title: A corner rules a polynomial out
    q: The graph shown has a sharp corner at (4, 6). Could it be a polynomial graph? Explain.
    asks: The graph shown has a sharp corner at (4, 6). Could it be a polynomial graph? Explain.
    plan: Inspect the joins in the curve before counting its turns.
    hints:
    - Inspect the joins in the curve before counting its turns.
    steps:
    - do: The curve has no gap, but it has a sharp corner.
      because: Its two straight sides meet with different directions at one point.
    - do: It cannot be a polynomial graph.
      because: A polynomial has a smooth graph at every real input; its direction cannot jump at a corner.
    a: No. The sharp corner rules out a polynomial.
    check: The drawing is y = |x − 4| + 6. For x < 4 the slope is −1, and for x > 4 it is 1. Those slopes jump at 4, which a polynomial cannot do.
    visual:
      kind: graph
      params:
        fn: abs
        h: 4
        k: 6
        xr:
        - 0
        - 8
        yr:
        - 4
        - 11
        points:
        - - 4
          - 6
          - corner
      caption: A sharp V is a corner, even though the graph has no gap.
  counter:
  - wrong: Any unbroken graph must be a polynomial.
    why: An absolute-value graph is unbroken but has a corner; smooth nonpolynomial graphs exist too.
    right: Use these features to reject impossible graphs. Give a polynomial formula when you need proof of possibility.
  tips:
  - For an exam, practice this method with the answer folded. Check each step against the reason beside it.
- title: Reading the whole graph
  plain: 'Turn counts are like a minimum ticket price: they give a starting bound, and extra requirements can raise it. First count each change of direction. Then read the ends and any clear shape information. A straight line and a curved flat crossing can both have zero turns, but only the line can have degree 1.'
  facts:
  - 'Rule: t turns imply n ≥ t + 1 for a nonconstant polynomial. That statement is a lower bound, not a formula for every visible graph.'
  - 'Method: count turns, add 1, check even or odd degree from the ends, then rule out degrees that cannot show the remaining features.'
  - 'Why: a line has constant slope. A curved graph with an isolated level spot cannot be linear. A cubic can rise or fall through a level spot without turning.'
  - If the question gives only the turn count, t + 1 is the least degree allowed by that count alone. A flat horizontal graph is the separate constant case.
  visual:
    kind: graph
    params:
      fn: cube
      h: 4
      k: 6
      xr:
      - 1
      - 7
      yr:
      - -4
      - 16
      points:
      - - 4
        - 6
        - level crossing
    caption: The curve levels at (4, 6) and continues rising; leveling does not create a turn.
  example:
    id: college-algebra/power-functions-and-polynomial-functions/turning-points/extension/graph-degree-example
    title: A curved crossing with no turn
    q: The graph shown is smooth, rises throughout, has a level crossing at (4, 6), and has opposite ends. Find the number of turning points and the least polynomial degree consistent with these features.
    asks: The graph shown is smooth, rises throughout, has a level crossing at (4, 6), and has opposite ends. Find the number of turning points and the least polynomial degree consistent with these features.
    plan: Count direction changes first. Then ask whether a line could have the visible shape.
    hints:
    - Count direction changes first. Then ask whether a line could have the visible shape.
    steps:
    - do: There are 0 turning points.
      because: The graph rises before and after its level spot, so it never switches direction.
    - do: The turn count gives n ≥ 0 + 1 = 1.
      because: This is a lower bound from turns alone.
    - do: Degree 1 is impossible because the graph is curved and has a level spot.
      because: A nonconstant degree-1 polynomial is a straight line with the same nonzero slope everywhere.
    - do: Opposite ends require odd degree. The least remaining choice is 3.
      because: Degree 2 has matching ends. The cubic (x − 4)³ + 6 has all the stated features.
    a: |-
      Turning points: 0
      Least possible degree: 3
    check: For (x − 4)³ + 6, inputs 3, 4 and 5 give 5, 6 and 7. The cube increases through 4 without turning. Its leading term x³ gives the opposite ends.
    visual:
      kind: graph
      params:
        fn: cube
        h: 4
        k: 6
        xr:
        - 1
        - 7
        yr:
        - -4
        - 16
        points:
        - - 4
          - 6
          - level crossing
      caption: The curve levels at (4, 6) and continues rising; leveling does not create a turn.
  counter:
  - wrong: Zero turning points mean the graph has degree 1.
    why: A monotone cubic has no turns but is curved.
    right: Zero turns give a lower bound of 1. The visible shape may require a higher degree.
  tips:
  - For an exam, practice this method with the answer folded. Check each step against the reason beside it.
```

## Common mistakes

```quarry-counter
- wrong: f(x) = x³ has degree 3, so its graph has 2 turning points.
  why: The rule gives a limit, not a count. The graph of y = x³ climbs the whole way. It levels off for an instant at (0, 0) and keeps climbing, so it never turns around.
  right: A degree 3 polynomial has at most 2 turning points. y = x³ has 0, and y = x³ − 3x has 2.
- wrong: The graph has 3 turning points, so the degree is 3 − 1 = 2.
  why: Subtracting 1 goes from the degree to the turning points. Going the other way, from turning points to the degree, you add 1. A degree 2 graph is a parabola and turns only once.
  right: "3 turning points mean the degree is at least 3 + 1 = 4."
- wrong: The graph crosses the x-axis 3 times, so it has 3 turning points.
  why: x-intercepts and turning points are different things. y = x² + 1 never touches the x-axis and still has one turning point at (0, 1). y = x³ crosses the x-axis once and has no turning point.
  right: Count the places where the graph switches between rising and falling. Ignore where it crosses the x-axis.
- wrong: The graph has 3 turning points, so the degree is exactly 4.
  why: A higher degree can draw the same number of turns. y = x^{6} − 3x² has degree 6 and exactly 3 turning points, at x = −1, x = 0 and x = 1.
  right: Say 'the degree is at least 4', or 'the least possible degree is 4'.
```

## Tips

- Anchor on the parabola. Degree 2, one turning point. If you forget whether the rule is n − 1 or n + 1, picture y = x²: it turns once, and 2 − 1 = 1. This rule can be rebuilt in ten seconds, so there is no need to memorize it as a formula.
- Forward, subtract for the maximum turns. Backward, add for a degree lower bound. Then use any extra graph features before naming the least degree.
- Even and odd check, for a polynomial that is not constant: an even degree has an odd number of turning points, and an odd degree has an even number (zero counts as even). If the turns you see and the arms disagree, recount, and look for turns outside the picture.
- Trace with a finger, left to right, and say 'up' or 'down' as you go. Each time the word changes, you passed a turning point.
- A graph shows one window. Turning points can hide outside it, so a graph gives the least possible degree, never the exact degree.
- Other names you will see: a peak is called a local maximum and a valley is called a local minimum. 'Local' means highest or lowest compared with the points right around it, not on the whole graph.

## Reminders

```quarry-remind
- skill: Degree
  text: 'The degree is the highest power of x once the polynomial is multiplied out: 4x² − x^{5} + 1 has degree 5, even though x^{5} is not written first.'
- skill: End behavior
  text: 'Even degree: both arms point the same way. Odd degree: the arms point opposite ways. The right arm points up when the leading coefficient is positive: y = −x² has both arms down.'
- skill: Rising and falling
  text: 'Read a graph left to right, like a line of text. Rising means the outputs get larger as x gets larger: y = x² falls until x = 0 and rises after.'
- skill: At most and at least
  text: 'At most 3 means 3 or fewer: 0, 1, 2 or 3. At least 4 means 4 or more: 4, 5, 6 and so on.'
- skill: Adding to both sides of an inequality
  text: 'Adding the same number to both sides keeps an inequality true: 3 <= n − 1 becomes 4 <= n.'
- skill: A minus sign in front of a power
  text: 'Do the power first, then the minus sign: for −x^{4} at x = −2, (−2)^{4} = 16, so the value is −16.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the limit from a formula'
  q: At most how many turning points can the graph of g(x) = 7x^{5} − 2x³ + x − 9 have?
  steps:
  - do: 'Say what is asked: find the degree, then subtract 1 to get the largest number of turning points the graph could have.'
    because: The rule goes from the degree to a limit on turning points.
  - do: Find the degree. The powers of x are 5, 3 and 1, and the constant −9 has no x. The highest power is 5, so n = 5.
    because: The degree is the highest power of x in the polynomial.
  - do: 'Subtract 1: n − 1 = 5 − 1 = 4.'
    because: A polynomial of degree n has at most n − 1 turning points.
  a: At most 4 turning points.
  check: 'Count up from the parabola: degree 2 allows 1, degree 3 allows 2, degree 4 allows 3, degree 5 allows 4. Same answer. The graph may have fewer than 4, but never more.'
  id: college-algebra/power-functions-and-polynomial-functions/turning-points/ladder/rung-1-the-limit-from-a-formula
- title: 'Rung 2: the degree is hidden in factors'
  q: At most how many turning points can the graph of h(x) = −2x(x − 3)(x + 1)² have?
  steps:
  - do: 'Say what is asked: find the degree of h, then subtract 1.'
    because: The limit on turning points is the degree minus 1, so the degree is needed first.
  - do: 'Find the highest power each factor contributes: −2x contributes x, (x − 3) contributes x, and (x + 1)² contributes x².'
    because: When the factors are multiplied out, the highest power comes from multiplying the highest power in each factor.
  - do: 'Multiply them: x · x · x² = x^{4}. The leading term is −2x^{4}, so the degree is 4.'
    because: 'Multiplying powers of x adds the exponents: 1 + 1 + 2 = 4.'
  - do: 'Subtract 1: 4 − 1 = 3.'
    because: A polynomial of degree 4 has at most 4 − 1 turning points.
  a: At most 3 turning points.
  check: 'Multiply it out. (x + 1)² = x² + 2x + 1, and x(x − 3) = x² − 3x. Then (x² − 3x)(x² + 2x + 1) = x^{4} + 2x³ + x² − 3x³ − 6x² − 3x = x^{4} − x³ − 5x² − 3x. Times −2: h(x) = −2x^{4} + 2x³ + 10x² + 6x. The highest power is 4, so the degree is 4 and the limit is 3. A spot check at x = 1: the factored form gives −2 · 1 · (−2) · 4 = 16, and the expanded form gives −2 + 2 + 10 + 6 = 16.'
  id: college-algebra/power-functions-and-polynomial-functions/turning-points/ladder/rung-2-the-degree-is-hidden-in-factors
- title: 'Rung 3: two turning points on a graph'
  q: A polynomial's graph, read left to right, comes up from the lower left to a peak at (−1, 7), falls to a valley at (2, −20), and then rises to the upper right forever. The table lists seven points on it. What is the least possible degree?
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -2
      - -1
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - -4
      - 7
      - 0
      - -13
      - -20
      - -9
      - 32
      eval:
      - -1
      - 2
    caption: 'The outputs rise to 7, fall to −20, then rise again: the two marked columns are the two turning points.'
  steps:
  - do: 'Say what is asked: count the turning points, then find the smallest degree that allows that many.'
    because: A graph gives the count, and the count gives the least degree.
  - do: Trace left to right. The outputs rise from −4 (the column under −2) to 7 (the column under −1), then fall. The switch from rising to falling at (−1, 7) is a peak. Mark it.
    because: Rising, then falling, is a turning point.
  - do: Keep tracing. The outputs fall through 0 and −13 to −20 (the column under 2), then rise to −9 and 32. The switch from falling to rising at (2, −20) is a valley. Mark it.
    because: Falling, then rising, is a turning point. Passing through 0 on the way down is a crossing of the x-axis, not a turn.
  - do: 'Count: t = 2. Add 1: the degree is at least 2 + 1 = 3.'
    because: A graph with t turning points has degree at least t + 1.
  a: 'Least possible degree: 3.'
  check: 'Use the arms. The left arm points down and the right arm points up. Arms pointing opposite ways mean an odd degree, and 3 is odd, so the two readings agree. A real degree 3 polynomial fits the table: f(x) = 2x³ − 3x² − 12x gives f(−1) = −2 − 3 + 12 = 7 and f(2) = 16 − 12 − 24 = −20.'
  id: college-algebra/power-functions-and-polynomial-functions/turning-points/ladder/rung-3-two-turning-points-on-a-graph
- title: 'Rung 4: can this degree draw this graph?'
  q: A polynomial graph has 4 turning points. Someone says the polynomial has degree 4. Can that be right?
  steps:
  - do: 'Say what is asked: decide whether a degree of 4 has room for 4 turning points.'
    because: The degree sets a limit, so compare the count with the limit.
  - do: 'Find the limit for degree 4: 4 − 1 = 3 turning points.'
    because: A polynomial of degree n has at most n − 1 turning points.
  - do: Compare. The graph has 4 turning points, and 4 is more than 3. Degree 4 cannot draw this graph.
    because: At most 3 means 3 or fewer.
  - do: 'Find the smallest degree that can: t + 1 = 4 + 1 = 5.'
    because: A graph with t turning points has degree at least t + 1.
  a: |-
    No. Degree 4 allows at most 3 turning points.
    The degree is at least 5.
  check: 'Use the arms. With 4 switches of direction the graph ends going the same direction it started: rising, falling, rising, falling, rising. Starting and ending in the same direction means the arms point opposite ways, which means an odd degree. 4 is even, so it is ruled out a second way, and 5 is odd.'
  id: college-algebra/power-functions-and-polynomial-functions/turning-points/ladder/rung-4-can-this-degree-draw-this-graph
- title: 'Rung 5: turning points and x-intercepts disagree'
  q: A polynomial's graph rises from the lower left to a peak at (−1, 4), dips to a valley at (0, 3), rises to a second peak at (1, 4), and then falls to the lower right forever. It crosses the x-axis only twice. The table lists five points on it. Find the least possible degree, say whether the degree is even or odd, and give the sign of the leading coefficient.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -2
      - -1
      - 0
      - 1
      - 2
      "y":
      - -5
      - 4
      - 3
      - 4
      - -5
      eval:
      - -1
      - 0
      - 1
    caption: 'The outputs go up, down, up, down: three switches of direction, even though the graph crosses the x-axis only twice.'
  steps:
  - do: 'Say what is asked: count the turning points to get the least degree, then use the arms to decide even or odd and the sign of the leading coefficient.'
    because: Turning points bound the degree, and end behavior gives the rest.
  - do: 'Trace and mark. Rising to (−1, 4), then falling: a peak. Falling to (0, 3), then rising: a valley. Rising to (1, 4), then falling: a peak. In the output row of the table: −5, 4, 3, 4, −5.'
    because: Each switch between rising and falling is a turning point.
  - do: 'Count: t = 3. The valley at (0, 3) counts even though it is shallow and sits above the x-axis.'
    because: A turning point is about the direction changing, not about how deep the dip is or whether it reaches the x-axis.
  - do: 'Add 1: the degree is at least 3 + 1 = 4.'
    because: A graph with t turning points has degree at least t + 1.
  - do: Set aside the tempting count. Two x-intercepts might suggest degree 2, but a degree 2 polynomial allows only 2 − 1 = 1 turning point, and this graph has 3.
    because: The number of x-intercepts can be smaller than the degree, so it cannot be used to pin the degree down here.
  - do: Read the arms. Both arms point down. Arms pointing the same way mean an even degree, and a right arm pointing down means a negative leading coefficient.
    because: An even power with a negative coefficient is large and negative at both ends.
  a: |-
    Least possible degree: 4.
    The degree is even.
    The leading coefficient is negative.
  check: 'The polynomial f(x) = −x^{4} + 2x² + 3 fits every column of the table: f(−2) = −16 + 8 + 3 = −5, f(−1) = −1 + 2 + 3 = 4, f(0) = 3, f(1) = −1 + 2 + 3 = 4, f(2) = −16 + 8 + 3 = −5. Its degree is 4 and its leading coefficient is −1, as predicted. Also, both arms down means the graph starts rising and ends falling, which takes an odd number of switches, and 3 is odd.'
  id: college-algebra/power-functions-and-polynomial-functions/turning-points/ladder/rung-5-turning-points-and-x-intercepts-disagree
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/extension/graph-screen-practice-hole
  title: 'Rung 6: check a graph with a missing input'
  q: The graph shown follows y = 7x − 13 except that the open circle at (3, 8) is missing. Could it be a polynomial graph? Explain.
  asks: The graph shown follows y = 7x − 13 except that the open circle at (3, 8) is missing. Could it be a polynomial graph? Explain.
  plan: A straight shape alone is not enough. Check whether any input is missing.
  hints:
  - A straight shape alone is not enough. Check whether any input is missing.
  steps:
  - do: There is no output at x = 3.
    because: An open circle marks a point left out of the graph.
  - do: It cannot be a polynomial function on its stated domain.
    because: A polynomial is defined and continuous at every real input; the hole violates that requirement.
  a: No. The missing input rules out a polynomial function.
  check: 'The complete line gives 7 · 3 − 13 = 8. A second check uses the neighboring points (2, 1) and (4, 15): their midpoint is (3, 8). The function in the question omits that point.'
  visual:
    kind: graph
    params:
      fn: line
      m: 7
      c: -13
      xr:
      - 0
      - 6
      yr:
      - -14
      - 29
      holes:
      - - 3
        - 8
        - missing point
    caption: The open circle removes one input from an otherwise straight graph.
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/extension/graph-screen-practice-gap
  title: 'Rung 7: check a graph with separated branches'
  q: The graph shown has two branches, with no output at x = 3. The heights grow without bound beside that line. Could it be a polynomial graph? Explain.
  asks: The graph shown has two branches, with no output at x = 3. The heights grow without bound beside that line. Could it be a polynomial graph? Explain.
  plan: Check whether the branches join at every input. A polynomial cannot shoot to infinity at a finite input.
  hints:
  - Check whether the branches join at every input. A polynomial cannot shoot to infinity at a finite input.
  steps:
  - do: The branches do not join at x = 3.
    because: The graph has no finite value at that input.
  - do: It cannot be a polynomial graph.
    because: Polynomials have a finite value at every finite real input and have no gaps or vertical asymptotes.
  a: No. The missing input and vertical asymptote rule out a polynomial.
  check: The drawing is y = 2/(x − 3) + 1. At x = 2.9 the output is −19; at x = 3.1 it is 21. At x = 3 division by zero is undefined.
  visual:
    kind: graph
    params:
      fn: recip
      a: 2
      h: 3
      k: 1
      xr:
      - -1
      - 7
      yr:
      - -10
      - 12
      marks:
      - asymptotes
    caption: The branches approach x = 3 without giving that input an output.
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/extension/graph-degree-practice-line
  title: 'Rung 8: read a line from its graph'
  q: The graph shown is a nonconstant straight line that falls throughout. Find its turning points and least possible polynomial degree.
  asks: The graph shown is a nonconstant straight line that falls throughout. Find its turning points and least possible polynomial degree.
  plan: Unlike a curved flat crossing, a straight nonhorizontal line fits degree 1.
  hints:
  - Unlike a curved flat crossing, a straight nonhorizontal line fits degree 1.
  steps:
  - do: It has 0 turning points.
    because: It never switches from falling to rising.
  - do: The least possible degree is 1.
    because: A nonconstant line has the form mx + b with m ≠ 0, which has degree 1. A constant would be horizontal.
  a: |-
    Turning points: 0
    Least possible degree: 1
  check: The drawing is y = −3x + 2. The points (0, 2) and (1, −1) give slope (−1 − 2)/(1 − 0) = −3; the same slope applies everywhere.
  visual:
    kind: graph
    params:
      fn: line
      m: -3
      c: 2
      xr:
      - -3
      - 3
      yr:
      - -8
      - 12
      points:
      - - 0
        - 2
        - (0, 2)
      - - 1
        - -1
        - (1, −1)
    caption: This graph falls at a constant rate and has no turning point.
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/extension/graph-degree-practice-curve
  title: 'Rung 9: read a falling curve from its graph'
  q: The graph shown is smooth, curved and falling throughout. It levels at (−3, 2) without turning, and its ends point opposite ways. Find its turning points and least possible polynomial degree.
  asks: The graph shown is smooth, curved and falling throughout. It levels at (−3, 2) without turning, and its ends point opposite ways. Find its turning points and least possible polynomial degree.
  plan: Do not count a flat spot as a turn. Do use it to rule out a straight line.
  hints:
  - Do not count a flat spot as a turn. Do use it to rule out a straight line.
  steps:
  - do: It has 0 turning points.
    because: Falling continues on both sides of the level spot.
  - do: The count gives degree at least 1, but the curved shape excludes degree 1.
    because: A degree-1 graph has constant slope and cannot flatten at one isolated point.
  - do: The least possible degree is 3.
    because: The opposite ends need odd degree, and degree 3 is the smallest odd choice after 1.
  a: |-
    Turning points: 0
    Least possible degree: 3
  check: The polynomial −2(x + 3)³ + 2 fits. At x = −4, −3 and −2 it gives 4, 2 and 0. Its leading term −2x³ gives left end up and right end down.
  visual:
    kind: graph
    params:
      fn: cube
      a: -2
      h: -3
      k: 2
      xr:
      - -5
      - -1
      yr:
      - -8
      - 12
      points:
      - - -3
        - 2
        - level crossing
    caption: The graph flattens at (−3, 2) and keeps falling.
```

## Flash cards

```quarry-flash
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/flash/on-the-hiking-trail-picture-what
  q: On the hiking trail picture, what is a **turning point**?
  a: |-
    A spot where the graph turns around, read left to right.
    A hilltop: climbing switches to going down.
    The bottom of a dip: going down switches to climbing.
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/flash/a-polynomial-has-degree-6-how
  q: A polynomial has degree 6. How many turning points can its graph have?
  a: |-
    At most 5, because the limit is n − 1 and 6 − 1 = 5.
    It can have fewer. The rule says at most, not exactly.
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/flash/you-trace-a-polynomial-graph-and
  q: You trace a polynomial graph and count 4 turning points. What does that say about the degree?
  a: |-
    The degree is at least 5, because t + 1 = 4 + 1 = 5.
    5 is the least possible degree. The real degree could be higher.
- id: college-algebra/power-functions-and-polynomial-functions/turning-points/flash/when-you-count-turning-points-on
  q: When you count turning points on a graph, which spots do you leave out?
  a: |-
    The two arms.
    Any level spot where the graph keeps going the same way, like the flat spot on y = x³, which has no turning points.
```

## What to keep

- Exam skills: rule out graphs with corners, gaps or vertical asymptotes; count turns on graphs that can be polynomials.
- Use turns for a lower bound on degree. Then check the ends and visible shape before naming the least degree.
