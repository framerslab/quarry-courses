---
id: "8cb36332-8821-5c8f-b893-796be7277c4c"
slug: practice
title: 'Graphs of polynomial functions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/graphs-of-polynomial-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Graphs of polynomial functions: practice

## Worked examples

```quarry-examples
- title: Factor first, then sketch
  q: 'Sketch the graph of f(x) = −x³ + 4x² − 4x. In plain words: find where the graph meets the x-axis, what it does at each of those places, which way its two arms point, and whether it is above or below the axis in between.'
  steps:
  - do: 'Pull out the common factor −x: f(x) = −x(x² − 4x + 4).'
    because: 'Every term contains x, and taking the minus sign out too leaves a positive x² inside, which is simpler to factor. Multiply back to confirm: −x · x² = −x³, −x · (−4x) = 4x², −x · 4 = −4x.'
  - do: 'Factor the trinomial: x² − 4x + 4 = (x − 2)². So f(x) = −x(x − 2)².'
    because: 'It is a perfect square trinomial: the ends are x² and 2², and the middle is 2 · x · 2 = 4x with a minus sign.'
  - do: Set each factor equal to 0. −x = 0 gives x = 0, and x − 2 = 0 gives x = 2. The zeros are 0 and 2.
    because: 'A product is 0 only when one of its factors is 0, so this finds every place where the graph meets the x-axis. Plug back: f(0) = −0 · (−2)² = 0 and f(2) = −2 · 0² = 0.'
  - do: Read each multiplicity. The factor x appears once, so the zero 0 has multiplicity 1 and the graph crosses there. The factor (x − 2) appears twice, so the zero 2 has multiplicity 2 and the graph touches the axis and turns back.
    because: An odd multiplicity lets the factor change sign, so the graph changes sides. An even multiplicity makes a square, which cannot change sign, so the graph stays on the same side.
  - do: 'Find the end behavior. The leading term is −x³: odd degree, negative leading coefficient. The left arm goes up and the right arm goes down.'
    because: Far from 0 the leading term outweighs the others. At x = 10, −x³ = −1000, a large negative. At x = −10, −x³ = 1000, a large positive.
  - do: Test one input inside each interval, using the factored form. f(−1) = −(−1)(−3)² = 1 · 9 = 9. f(1) = −(1)(−1)² = −1. f(3) = −(3)(1)² = −3. These are the columns under −1, 1 and 3 in the table.
    because: 'The zeros cut the x-axis into x < 0, 0 < x < 2 and x > 2. The graph can change sides only at a zero, so one test point gives the sign for its whole interval: above, below, below.'
  - do: Draw it. Start high on the left, come down and cross the axis at (0, 0), dip below the axis through (1, −1), rise to touch the axis at (2, 0), then turn and fall away to the right through (3, −3).
    because: 'This path agrees with every feature found: the two zeros, crossing at 0, touching at 2, the three signs, and the two arms.'
  a: |-
    f(x) = −x(x − 2)²
    Zeros: x = 0 (multiplicity 1, crosses) and x = 2 (multiplicity 2, touches and turns).
    Arms: left up, right down.
    Above the axis for x < 0. Below it for 0 < x < 2 and for x > 2.
    y-intercept: (0, 0).
  check: 'Use the original formula in place of the factored one. f(−1) = −(−1)³ + 4(−1)² − 4(−1) = 1 + 4 + 4 = 9 and f(3) = −27 + 36 − 12 = −3. Both match the factored values, and both match the arms: positive on the far left, negative on the far right.'
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - -1
      - 0
      - 1
      - 2
      - 3
      "y":
      - 9
      - 0
      - -1
      - 0
      - -3
    caption: The outputs are 0 under the zeros 0 and 2, positive to the left of 0, and negative on both sides of 2.
  id: college-algebra/graphs-of-polynomial-functions/example/factor-first-then-sketch
- title: Trapping zeros that factoring does not find
  q: 'f(x) = x³ − 4x + 1 does not factor over the integers. Use a table of values to say between which consecutive integers each zero of the polynomial lies. Then narrow the zero between 0 and 1 to a window of width 0.25. In plain words: the output is 0 at inputs that factoring does not find, so you trap each one between two inputs you can check.'
  steps:
  - do: 'Fill in the table by plugging in each input: f(−3) = −27 + 12 + 1 = −14, f(−2) = −8 + 8 + 1 = 1, f(−1) = −1 + 4 + 1 = 4, f(0) = 1, f(1) = 1 − 4 + 1 = −2, f(2) = 8 − 8 + 1 = 1.'
    because: The sign of each output says whether the graph is below the x-axis (negative) or above it (positive) at that input.
  - do: 'Look along the output row for sign changes: −14 to 1 between x = −3 and x = −2, 1 to −2 between x = 0 and x = 1, and −2 to 1 between x = 1 and x = 2.'
    because: 'The Intermediate Value Theorem: a polynomial''s graph has no breaks, so to get from one side of the x-axis to the other it must pass through the axis.'
  - do: Conclude that there is a zero in each of −3 < x < −2, 0 < x < 1 and 1 < x < 2. From x = −2 to x = 0 the outputs 1, 4, 1 stay positive, so the table shows no sign change there.
    because: Each sign change guarantees a zero in that gap. Where there is no sign change, the theorem promises nothing.
  - do: 'Narrow the middle zero. Try the halfway input 0.5: f(0.5) = 0.125 − 2 + 1 = −0.875.'
    because: f(0) = 1 is positive and f(0.5) is negative, so the sign change, and the zero with it, is now trapped between 0 and 0.5.
  - do: 'Try halfway again, at 0.25: f(0.25) = 0.015625 − 1 + 1 = 0.015625.'
    because: f(0.25) is positive and f(0.5) is negative, so the zero is trapped between 0.25 and 0.5, a window of width 0.25.
  a: |-
    The zeros lie in −3 < x < −2, 0 < x < 1 and 1 < x < 2.
    The middle zero lies in 0.25 < x < 0.5.
  check: 'Test an input inside the final window: f(0.3) = 0.027 − 1.2 + 1 = −0.173, which is negative. Since f(0.25) is positive and f(0.3) is negative, the zero sits between 0.25 and 0.3, inside the window found. The arms agree with the table too: the leading term x³ sends the left arm down, and f(−3) is negative. It sends the right arm up, and f(2) is positive.'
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
      "y":
      - -14
      - 1
      - 4
      - 1
      - -2
      - 1
    caption: 'The output row changes sign three times: between −3 and −2, between 0 and 1, and between 1 and 2.'
  id: college-algebra/graphs-of-polynomial-functions/example/trapping-zeros-that-will-not-factor
- title: A formula from what the graph shows
  q: 'The graph of a polynomial crosses the x-axis at x = −1, touches the x-axis and turns back at x = 3, and meets the axis nowhere else. Its left arm goes up and its right arm goes down. It passes through the point (1, −4). Find the formula of lowest degree. In plain words: build the factors from the zeros, then use the extra point to find the one number still missing.'
  steps:
  - do: Turn each zero into a factor. The zero −1 gives (x + 1). The zero 3 gives (x − 3).
    because: A factor (x − c) is 0 exactly when x = c. For c = −1 the factor is x − (−1) = x + 1.
  - do: Choose each multiplicity. The graph crosses at −1, so use the power 1. It touches and turns at 3, so use the power 2.
    because: Crossing means an odd multiplicity and touching means an even one. Lowest degree means the smallest such powers, 1 and 2.
  - do: 'Write the formula with an unknown number a in front: f(x) = a(x + 1)(x − 3)².'
    because: Multiplying by a number stretches or flips the graph but does not move its zeros, so the zeros alone cannot tell you a. One more point can.
  - do: 'Plug in the point (1, −4): −4 = a(1 + 1)(1 − 3)² = a · 2 · 4 = 8a.'
    because: The point (1, −4) is on the graph, so the input 1 must give the output −4. Note that (1 − 3)² = (−2)² = 4, a positive number.
  - do: 'Solve 8a = −4. Divide both sides by 8: a = −[[4|8]] = −[[1|2]].'
    because: This finds the one value of a that makes the graph pass through the given point. The next line plugs it back in to show it.
  a: f(x) = −[[1|2]](x + 1)(x − 3)²
  check: 'Plug the point back in: −[[1|2]] · (1 + 1) · (1 − 3)² = −[[1|2]] · 2 · 4 = −4, as required. Second check, the arms: the leading term is −[[1|2]] · x · x² = −[[1|2]]x³, an odd degree with a negative leading coefficient, so the left arm goes up and the right arm goes down, exactly as described.'
  visual:
    kind: note
    params:
      lines:
      - crosses at x = −1
      - touches and turns at x = 3
      - left arm up, right arm down
      - passes through (1, −4)
    caption: 'Each line of the description becomes one piece of the formula: two factors, their powers, and the number in front.'
  id: college-algebra/graphs-of-polynomial-functions/example/a-formula-from-what-the-graph-shows
- title: An open box from a sheet of cardboard
  q: 'A sheet of cardboard is 24 cm long and 9 cm wide. You cut a square of side x cm from each corner and fold the four flaps up to make an open box. Write the volume V(x), state which x make sense, and use a table of values to find the cut that gives the largest volume. In plain words: build a formula for the box, then look for its highest output.'
  steps:
  - do: 'Find the three measurements of the box. Height: x. Length: 24 − 2x. Width: 9 − 2x.'
    because: Folding up a flap of width x makes the height x. Each side of the sheet loses a square at both of its ends, so each side loses 2x.
  - do: 'Multiply them: V(x) = x(24 − 2x)(9 − 2x).'
    because: The volume of a box is length × width × height.
  - do: Find the zeros of V. x = 0. 24 − 2x = 0 gives x = 12. 9 − 2x = 0 gives x = [[9|2]] = 4.5.
    because: 'The zeros 0 and 4.5 are the cuts that leave no box: no height at x = 0, no width at x = 4.5. The zero 12 is a zero of the formula only, since a cut that large does not fit the 9 cm side. Plug back: 9 − 2(4.5) = 9 − 9 = 0.'
  - do: 'State the inputs that make sense: 0 < x < 4.5.'
    because: All three measurements must be positive. The width 9 − 2x turns negative past 4.5, so the model stops there and the zero at 12 is never reached.
  - do: 'Fill in the table: V(1) = 1 · 22 · 7 = 154, V(2) = 2 · 20 · 5 = 200, V(3) = 3 · 18 · 3 = 162, V(4) = 4 · 16 · 1 = 64.'
    because: The inputs 1, 2, 3 and 4 spread across the interval 0 < x < 4.5, so the outputs show the shape of the graph there.
  - do: 'Read the largest output: 200, in the column under x = 2.'
    because: The outputs rise from 154 to 200 and then fall to 162 and 64, so the graph has a hilltop, a local maximum, near x = 2. A graphing tool shows that this is the only hilltop on the interval, so it is also the global maximum there.
  a: |-
    V(x) = x(24 − 2x)(9 − 2x), for 0 < x < 4.5.
    The largest volume is 200 cm³, from a cut of 2 cm.
    The box is then 20 cm long, 5 cm wide and 2 cm high.
  check: 'Test cuts a little to each side of 2. V(1.9) = 1.9 · 20.2 · 5.2 = 199.576 and V(2.1) = 2.1 · 19.8 · 4.8 = 199.584. Both are under 200, as a hilltop at x = 2 needs. To be sure: 200 − V(x) = (x − 2)²(50 − 4x), and for 0 < x < 4.5 neither factor is negative, so no cut beats 200 and only x = 2 reaches it. The units agree as well: cm · cm · cm = cm³.'
  visual:
    kind: fntable
    params:
      in: x
      out: V(x)
      x:
      - 1
      - 2
      - 3
      - 4
      "y":
      - 154
      - 200
      - 162
      - 64
      solve: 200
    caption: The outputs climb to 200 under x = 2 and then fall, which points to the 2 cm cut; the check proves it.
  id: college-algebra/graphs-of-polynomial-functions/example/an-open-box-from-a-sheet-of-cardboard
- title: Hilltops, valleys and the extremes on an interval
  q: 'f(x) = (x + 2)²(x − 1). (a) Where does the graph have a local maximum and a local minimum? (b) On the interval −3 <= x <= 2, what are the global maximum and the global minimum? In plain words: find the top of each hill and the bottom of each valley, then find the single highest and single lowest output on the stated stretch.'
  steps:
  - do: 'Read the zeros and each multiplicity. (x + 2)² gives the zero −2 with multiplicity 2: the graph touches and turns. (x − 1) gives the zero 1 with multiplicity 1: the graph crosses.'
    because: Each factor is 0 at its zero, and the exponent on the factor is the multiplicity.
  - do: Find the end behavior. The leading term is x² · x = x³, so the left arm goes down and the right arm goes up.
    because: 'Odd degree with a positive leading coefficient: the right arm follows the positive sign, and the left arm is the opposite.'
  - do: 'Fill in the table from x = −3 to x = 2: f(−3) = (−1)²(−4) = −4, f(−2) = 0, f(−1) = (1)²(−2) = −2, f(0) = (2)²(−1) = −4, f(1) = 0, f(2) = (4)²(1) = 16.'
    because: The table shows the heights between and around the zeros, including both endpoints of the interval.
  - do: Find the local maximum. The outputs rise from −4 to 0 at x = −2 and then fall to −2. The point (−2, 0) is a local maximum.
    because: 'On both sides of −2 the outputs are negative: (x + 2)² is positive and (x − 1) is negative there, one negative factor. So 0 is higher than everything nearby. A zero that the graph touches from below is a hilltop.'
  - do: Find the local minimum. After the hilltop the outputs fall to −4 at x = 0 and then rise to 0 at x = 1. The point (0, −4) is a local minimum.
    because: The graph must turn around somewhere between the zeros −2 and 1 in order to come back up and cross at 1. The table and a graphing tool place the bottom of that valley at x = 0.
  - do: Find the global maximum on −3 <= x <= 2. The largest output in the table is 16, at the right endpoint x = 2.
    because: The graph climbs all the way from the valley at x = 0 to the end of the interval, so the endpoint beats the hilltop value 0. Always compare the hilltops with the endpoints.
  - do: 'Find the global minimum on −3 <= x <= 2. The smallest output is −4, and it appears twice: at the left endpoint x = −3 and at the valley x = 0.'
    because: A global minimum is one output value, but more than one input can reach it.
  a: |-
    (a) Local maximum 0, at x = −2. Local minimum −4, at x = 0.
    (b) Global maximum 16, at x = 2. Global minimum −4, reached at x = −3 and at x = 0.
    On the whole number line there is no global maximum and no global minimum, because the left arm falls without end and the right arm rises without end.
  check: 'Check the valley with inputs on each side of 0: f(−0.5) = (1.5)² · (−1.5) = −3.375 and f(0.5) = (2.5)² · (−0.5) = −3.125. Both are higher than −4, as a valley at 0 needs. Exactly: f(x) + 4 = x²(x + 3), never negative for x > −3, so near 0 no output is below −4. Check the hilltop the same way: f(−2.5) = (−0.5)² · (−3.5) = −0.875 and f(−1.5) = (0.5)² · (−2.5) = −0.625. Both are below 0, as a hilltop at −2 needs. Exactly: for x < 1 the factor x − 1 is negative and (x + 2)² is never negative, so f(x) <= 0 there, with 0 only at x = −2.'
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
      "y":
      - -4
      - 0
      - -2
      - -4
      - 0
      - 16
    caption: The output −4 appears under both −3 and 0, and the largest output, 16, sits under the right endpoint 2.
  id: college-algebra/graphs-of-polynomial-functions/example/hilltops-valleys-and-the-extremes-on-an-interval
```

## Traps

```quarry-traps
- Reading a zero with the wrong sign. The factor (x + 3) gives the zero x = −3, not 3, because x + 3 = 0 when x = −3. Set each factor equal to 0 and solve it. Do not copy the number you see in the bracket.
- Treating every zero as a crossing. At a zero with even multiplicity, such as x = 2 in (x − 2)², the graph touches the x-axis and turns back. It crosses only at a zero with odd multiplicity.
- 'Using the Intermediate Value Theorem backward. A sign change guarantees a zero. No sign change guarantees nothing: f(x) = (x − 2)² is positive at x = 1 and at x = 3, yet it has a zero at x = 2 between them.'
- Leaving out the leading coefficient when writing a formula from a graph. The zeros give only the factors. Write f(x) = a(...)(...) and use one more point to find a. Assuming a = 1 gives a graph with the right zeros and the wrong heights.
- Reading the end behavior from the wrong term. Use the term with the highest power. In factored form, multiply the leading piece of every factor, including a minus sign in front. For −(x − 1)(x + 2)² the leading term is −x³, so the right arm goes down.
- Mixing up a maximum with the place where it happens. The maximum is an output, a y value. The place is an input, an x value. For a hilltop at (2, 200), the maximum is 200 and it occurs at x = 2.
- Forgetting the ends of the interval and the limits of a model. On a closed interval, compare every hilltop and valley with the outputs at the two endpoints. In a box problem, keep only the cuts that leave every side of the box positive.
- Testing a sign at a zero. A test point must sit strictly between two neighboring zeros, to the left of the smallest zero, or to the right of the largest. At a zero the output is 0, which says nothing about the sign on either side.
```

## Quick checks

```quarry-quick
- q: What are the zeros of f(x) = (x − 4)(x + 7)?
  a: 'x = 4 and x = −7. Each factor is 0 there: 4 − 4 = 0 and −7 + 7 = 0.'
  id: college-algebra/graphs-of-polynomial-functions/quick/what-are-the-zeros-of-f-x
- q: For f(x) = (x + 1)³(x − 5)², what does the graph do at each zero?
  a: |-
    At x = −1 it crosses the x-axis, flattening as it passes, because the multiplicity 3 is odd and greater than 1.
    At x = 5 it touches the x-axis and turns back, because the multiplicity 2 is even.
  id: college-algebra/graphs-of-polynomial-functions/quick/for-f-x-x-1-3-x
- q: g(x) = x³ + x − 1 has g(0) = −1 and g(1) = 1. What does the Intermediate Value Theorem tell you?
  a: There is a zero between 0 and 1. The output changes sign, and a polynomial's graph has no breaks, so it must pass through 0.
  id: college-algebra/graphs-of-polynomial-functions/quick/g-x-x3-x
- q: A polynomial has f(1) = 3 and f(4) = 7. Does that prove there is no zero between 1 and 4?
  a: No. With no sign change the theorem says nothing. Between 1 and 4 the graph could dip below the axis and come back, or touch the axis and turn.
  id: college-algebra/graphs-of-polynomial-functions/quick/a-polynomial-has-f-1-3
- q: A graph touches the x-axis at x = −2, crosses it at x = 1, and has y-intercept (0, −8). Write the formula of lowest degree.
  a: 'f(x) = 2(x + 2)²(x − 1). Start with a(x + 2)²(x − 1) and plug in (0, −8): a · 4 · (−1) = −8, so −4a = −8 and a = 2.'
  id: college-algebra/graphs-of-polynomial-functions/quick/a-graph-touches-the-x-axis-at
- q: Which way do the arms of f(x) = −3(x − 1)²(x + 2)² point?
  a: 'Both arms point down. The leading term is −3 · x² · x² = −3x^{4}: even degree, negative leading coefficient.'
  id: college-algebra/graphs-of-polynomial-functions/quick/which-way-do-the-arms-of
- q: Squares of side x cm are cut from the corners of a 10 cm by 10 cm sheet, and the flaps are folded up into an open box. Write the volume and the inputs that make sense.
  a: V(x) = x(10 − 2x)², for 0 < x < 5. The height is x, each side of the base is 10 − 2x, and the base must stay positive.
  id: college-algebra/graphs-of-polynomial-functions/quick/squares-of-side-x-cm-are
- q: On the interval −1 <= x <= 3, a graph starts at (−1, 2), has one hilltop at (0, 5) and ends at the point (3, 9). What is the global maximum on the interval?
  a: "9, at x = 3. Of the left end 2, the hilltop 5 and the right end 9, the right end is highest, so the hilltop at (0, 5) is only a local maximum."
  id: college-algebra/graphs-of-polynomial-functions/quick/on-the-interval-1-x
```
