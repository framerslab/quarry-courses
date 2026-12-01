---
id: a51ba747-22f6-5b0f-8347-72e3bc05ea9c
slug: practice
title: 'Trigonometric equations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Trigonometric equations: practice

## Worked examples

```quarry-examples
- title: 'A multiple angle with tangent: tan 2t = −1'
  q: Solve tan 2t = −1 on [0, 2π), then write every solution.
  steps:
  - do: 'Say what is asked: find each angle t on one turn for which the tangent of twice t is −1, then one formula for all such t.'
    because: 'Naming the goal shows two jobs: a list on one turn first, then the general solution.'
  - do: Call the doubled angle u = 2t. As t runs from 0 up to 2π, u runs from 0 up to 4π.
    because: Doubling both ends of [0, 2π) gives [0, 4π), so u makes two full turns and has room for twice as many solutions.
  - do: Solve tan u = −1 on the first turn. The reference angle is [[π|4]], since tan [[π|4]] = 1. Tangent is negative in quadrants II and IV, so u = π − [[π|4]] = [[3π|4]] and u = 2π − [[π|4]] = [[7π|4]].
    because: 'Tangent is sine divided by cosine, so it is negative where those two have opposite signs: quadrants II and IV.'
  - do: 'Add one full turn to each for the second turn: [[3π|4]] + [[8π|4]] = [[11π|4]] and [[7π|4]] + [[8π|4]] = [[15π|4]].'
    because: A full turn is 2π = [[8π|4]], and adding it lands on the same spots one turn later. Both results are below 4π = [[16π|4]], so both count.
  - do: 'Divide every value of u by 2: t = [[3π|8]], [[7π|8]], [[11π|8]] and [[15π|8]].'
    because: t is half of u, and halving a fraction doubles its bottom.
  - do: Write every solution. Tangent repeats every π, so tan u = −1 means u = [[3π|4]] + kπ, and halving gives t = [[3π|8]] + [[kπ|2]], with k any integer.
    because: '[[3π|4]] and [[7π|4]] are exactly π apart, so one family with + kπ reaches both; halving the step π gives a step of [[π|2]] between neighboring answers for t.'
  a: |-
    t = [[3π|8]]
    t = [[7π|8]]
    t = [[11π|8]]
    t = [[15π|8]]
    Every solution: t = [[3π|8]] + [[kπ|2]], k any integer
  check: 'A second way: put k = 0, 1, 2, 3 into t = [[3π|8]] + [[kπ|2]] = [[3π|8]] + [[4kπ|8]]. That gives [[3π|8]], [[7π|8]], [[11π|8]] and [[15π|8]], and k = 4 gives [[19π|8]], past 2π = [[16π|8]]: the same four, and no more. Spot check one: tan(2 · [[7π|8]]) = tan [[7π|4]] = −1, because [[7π|4]] is in quadrant IV with reference angle [[π|4]].'
  visual:
    kind: graph
    params:
      fn: tan
      A: 1
      w: 2
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -3
      - 3
      hlines:
      - -1
      marks:
      - asymptotes
      points:
      - - 1.1780972450961724
        - -1
        - '[[3π|8]]'
      - - 2.748893571891069
        - -1
        - '[[7π|8]]'
      - - 4.319689898685966
        - -1
        - '[[11π|8]]'
      - - 5.8904862254808625
        - -1
        - '[[15π|8]]'
    caption: y = tan 2t repeats every [[π|2]], so the line y = −1 meets it four times on one turn.
  id: trigonometry/trigonometric-equations/example/a-multiple-angle-with-tangent-tan-2t-1
- title: 'An identity, then a quadratic: 2 sin² t = 3 cos t'
  q: Solve 2 sin² t = 3 cos t on [0, 2π).
  steps:
  - do: 'Say what is asked: find every angle on one turn where twice the square of the sine equals three times the cosine.'
    because: Two different functions appear, so the first job is to get down to one.
  - do: 'Replace sin² t with 1 − cos² t: 2(1 − cos² t) = 3 cos t, which is 2 − 2 cos² t = 3 cos t.'
    because: sin² t + cos² t = 1 is true for every t, so sin² t = 1 − cos² t can always be swapped in, and then only cosine is left.
  - do: 'Bring every term to one side: add 2 cos² t to both sides and subtract 2 from both sides, which gives 0 = 2 cos² t + 3 cos t − 2.'
    because: The zero-product rule needs a 0 on one side, and keeping the squared term positive makes the factoring tidier.
  - do: 'Call u = cos t, so the equation reads 2u² + 3u − 2 = 0. Here a · c = 2 · (−2) = −4, and 4 and −1 multiply to −4 and add to 3. Split and group: 2u² + 4u − u − 2 = 2u(u + 2) − 1(u + 2) = (2u − 1)(u + 2) = 0.'
    because: Renaming cos t as u shows an ordinary quadratic, and the factoring steps are the ones used for any quadratic.
  - do: 'Set each factor to 0. 2u − 1 = 0 gives u = [[1|2]]; plug back: 2 · [[1|2]] − 1 = 0. u + 2 = 0 gives u = −2; plug back: −2 + 2 = 0.'
    because: Each small equation finds the value of cos t that makes one factor 0, which makes the whole product 0.
  - do: Throw out cos t = −2.
    because: Cosine is the x coordinate of a point on the unit circle, so it is never below −1, and no angle has cosine −2.
  - do: 'Solve cos t = [[1|2]]: the reference angle is [[π|3]], and cosine is positive in quadrants I and IV, so t = [[π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
    because: A positive x coordinate means right of the center, which is quadrants I and IV.
  a: |-
    t = [[π|3]]
    t = [[5π|3]]
  check: 'A second way: put each answer into the original equation. At [[π|3]], sin t = [[√{3}|2]], so 2 sin² t = 2 · [[3|4]] = [[3|2]], and 3 cos t = 3 · [[1|2]] = [[3|2]]. At [[5π|3]], sin t = −[[√{3}|2]], whose square is also [[3|4]], so the left side is [[3|2]] again, and cos t = [[1|2]] makes the right side [[3|2]]. Both sides match at both angles.'
  visual:
    kind: area
    params:
      rows:
      - "2u"
      - −1
      cols:
      - u
      - "2"
      cells:
      - - "2u²"
        - "4u"
      - - −u
        - −2
    caption: The four pieces add up to 2u² + 4u − u − 2 = 2u² + 3u − 2, so (2u − 1)(u + 2) is its factored form.
  id: trigonometry/trigonometric-equations/example/an-identity-then-a-quadratic-2-sin2-t-3-cos-t
- title: 'A shared factor, then a calculator: 3 sin² t = sin t'
  q: Solve 3 sin² t = sin t on [0, 2π). Give exact answers where you can, and round the others to three decimal places.
  steps:
  - do: 'Say what is asked: find every angle on one turn where three times the square of the sine equals the sine itself.'
    because: 'Seeing sin t on both sides is a warning: dividing by it is tempting and would lose answers.'
  - do: 'Bring every term to one side: subtract sin t from both sides to get 3 sin² t − sin t = 0.'
    because: The zero-product rule needs a 0 on one side. Dividing both sides by sin t instead would throw away every angle where sin t = 0.
  - do: 'Both terms contain sin t, so pull it out: sin t (3 sin t − 1) = 0. Multiply back to check: sin t · 3 sin t − sin t · 1 = 3 sin² t − sin t.'
    because: Pulling out a shared factor writes the left side as a product, which the zero-product rule can split.
  - do: 'Set the first factor to 0: sin t = 0 at t = 0 and t = π. Plug back at t = 0: 3 · 0² = 0 and sin 0 = 0, so both sides are 0.'
    because: This finds the angles whose point has height 0, the two points on the x-axis, (1, 0) and (−1, 0). 2π is left out because it is the same spot as 0.
  - do: 'Set the second factor to 0: 3 sin t − 1 = 0, so sin t = [[1|3]]. Plug back: 3 · [[1|3]] − 1 = 0.'
    because: This finds the height that makes the second factor 0. [[1|3]] is not one of the special values, so a calculator must finish it.
  - do: With the calculator in radian mode, arcsin([[1|3]]) ≈ 0.339837. Keep these digits; do not round to three places yet.
    because: The key returns the principal value, the one angle between −[[π|2]] and [[π|2]] with sine [[1|3]]; it lands in quadrant I because [[1|3]] is positive.
  - do: 'Find the second angle: sine is also positive in quadrant II, where t = π − arcsin([[1|3]]) ≈ 3.141593 − 0.339837 = 2.801756.'
    because: In quadrant II the angle with reference angle α is π − α, and the calculator never shows this one.
  - do: 'Round to three decimal places at the end: t ≈ 0.340 and t ≈ 2.802.'
    because: Carrying extra decimals until the last step keeps rounding errors from piling up.
  a: |-
    t = 0
    t ≈ 0.340
    t ≈ 2.802
    t = π
    The two decimals are rounded to three places.
  check: 'A second way: test a rounded answer in the original equation. sin 2.802 ≈ 0.3331, and 3 · 0.3331² ≈ 3 · 0.1110 ≈ 0.333, which matches sin t to three places; the tiny gap comes from rounding. At t = π both sides are 0, since sin π = 0. Counting agrees too: on one turn the wave reaches height 0 twice and height [[1|3]] twice, so four answers is right.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      hlines:
      - 0.3333333333333333
      points:
      - - 0
        - 0
        - "0"
      - - 0.3398369094541219
        - 0.3333333333333333
        - "0.340"
      - - 2.8017557441356713
        - 0.3333333333333333
        - "2.802"
      - - 3.141592653589793
        - 0
        - π
    caption: On one turn the wave meets the height [[1|3]] twice and the height 0 twice; 2π is left out because it is the same spot as 0.
  id: trigonometry/trigonometric-equations/example/a-shared-factor-then-a-calculator-3-sin2-t-sin-t
- title: 'Squaring, then checking: cos t − sin t = 1'
  q: Solve cos t − sin t = 1 on [0, 2π).
  steps:
  - do: 'Say what is asked: find every angle on one turn where the cosine minus the sine is exactly 1.'
    because: 'The word exactly matters: an angle where the difference is −1 is not an answer.'
  - do: 'Square both sides: (cos t − sin t)² = 1², which expands to cos² t − 2 sin t cos t + sin² t = 1.'
    because: Squaring produces cos² t + sin² t, which the identity can replace. The expansion follows (a − b)² = a² − 2ab + b².
  - do: 'Replace cos² t + sin² t with 1: 1 − 2 sin t cos t = 1.'
    because: sin² t + cos² t = 1 for every t.
  - do: 'Subtract 1 from both sides, then divide both sides by −2: sin t cos t = 0.'
    because: This leaves a product equal to 0, ready for the zero-product rule. Dividing by the number −2 is safe; dividing by sin t or cos t, which can be 0, is what loses answers.
  - do: Set each factor to 0. sin t = 0 gives t = 0 and t = π; cos t = 0 gives t = [[π|2]] and t = [[3π|2]].
    because: Height 0 happens at the two points on the x-axis, and x coordinate 0 at the top and bottom of the circle. These four are only candidates, because squaring came first.
  - do: 'Test every candidate in the original cos t − sin t = 1. t = 0: 1 − 0 = 1, keep. t = [[π|2]]: 0 − 1 = −1, throw out. t = π: −1 − 0 = −1, throw out. t = [[3π|2]]: 0 − (−1) = 1, keep.'
    because: Each angle where the left side is −1 slipped in as an extraneous solution, because squaring turned −1 into 1. Only the original equation can tell them apart.
  a: |-
    t = 0
    t = [[3π|2]]
  check: 'A second way, from the unit circle: the point at angle t is (x, y) = (cos t, sin t), so the equation says x − y = 1. The circle''s points (1, 0) and (0, −1) fit, since 1 − 0 = 1 and 0 − (−1) = 1, and they sit at t = 0 and t = [[3π|2]]. The points with x − y = 1 lie on one straight line, and a straight line crosses a circle at most twice, so there is no third answer.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1.4142135623730951
      w: 1
      phi: -0.7853981633974483
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -2
      - 2
      hlines:
      - 1
      - -1
      points:
      - - 0
        - 1
        - "0"
      - - 1.5707963267948966
        - -1
        - '[[π|2]]'
      - - 3.141592653589793
        - -1
        - π
      - - 4.71238898038469
        - 1
        - '[[3π|2]]'
    caption: On the curve y = cos t − sin t, only 0 and [[3π|2]] sit on the line y = 1; [[π|2]] and π sit on y = −1, and squaring cannot tell −1 from 1.
  id: trigonometry/trigonometric-equations/example/squaring-then-checking-cos-t-sin-t-1
- title: 'An identity and a square root: every solution of sin² t = 3 cos² t'
  q: Find every solution of sin² t = 3 cos² t.
  steps:
  - do: 'Say what is asked: find all angles, on every turn, where the square of the sine is three times the square of the cosine.'
    because: Every solution means the answer is a general solution, not only a list on one turn.
  - do: 'Replace sin² t with 1 − cos² t: 1 − cos² t = 3 cos² t.'
    because: sin² t + cos² t = 1 for every t, and swapping leaves only cosine.
  - do: 'Add cos² t to both sides: 1 = 4 cos² t. Divide both sides by 4: cos² t = [[1|4]].'
    because: Gathering the cosine terms on one side isolates cos² t.
  - do: 'Undo the square: cos t = [[1|2]] or cos t = −[[1|2]].'
    because: Both [[1|2]] and −[[1|2]] square to [[1|4]]; keeping only the positive one would lose half the answers.
  - do: 'Solve cos t = [[1|2]] on one turn: the reference angle is [[π|3]], and cosine is positive in quadrants I and IV, so t = [[π|3]] and t = 2π − [[π|3]] = [[5π|3]].'
    because: Positive x coordinates are right of the center.
  - do: 'Solve cos t = −[[1|2]] on one turn: cosine is negative in quadrants II and III, so t = π − [[π|3]] = [[2π|3]] and t = π + [[π|3]] = [[4π|3]].'
    because: Negative x coordinates are left of the center.
  - do: List the four in order, [[π|3]], [[2π|3]], [[4π|3]], [[5π|3]], and notice [[4π|3]] = [[π|3]] + π and [[5π|3]] = [[2π|3]] + π. So every solution is t = [[π|3]] + kπ or t = [[2π|3]] + kπ.
    because: The answers come in pairs half a turn apart, so adding π, rather than 2π, reaches all of them with two families. Writing + 2kπ after each of the four would also be correct, only longer.
  a: |-
    t = [[π|3]] + kπ
    t = [[2π|3]] + kπ
    k any integer
  check: 'A second way: divide the original by cos² t to get tan² t = 3, since [[sin² t|cos² t]] = tan² t. Dividing is safe here: where cos t = 0, sin² t = 1, so the left side would be 1 and the right side 0, and no answer has cos t = 0. Then tan t = √{3} gives t = [[π|3]] + kπ, and tan t = −√{3} gives t = [[2π|3]] + kπ: the same two families.'
  visual:
    kind: unit_circle
    params:
      deg: 60
    caption: At [[π|3]], sin² t = [[3|4]] is three times cos² t = [[1|4]], so [[π|3]] is one of the solutions.
  id: trigonometry/trigonometric-equations/example/an-identity-and-a-square-root-every-solution-of-sin2-t-3-cos2-t
```

## Traps

```quarry-traps
- Stopping at one angle. cos t = −[[√{2}|2]] has two solutions on one turn, [[3π|4]] and [[5π|4]], because two quadrants share the sign of the value. After the first angle, always look for the second quadrant with the same sign.
- 'Dividing both sides by sin t or cos t. In sin t cos t = sin t, dividing by sin t leaves cos t = 1 and loses t = π, where sin t = 0. Bring every term to one side and factor instead: sin t (cos t − 1) = 0.'
- 'Solving an equation in 2t on one turn only. In sin 2t = [[√{3}|2]], as t runs over [0, 2π), 2t runs over [0, 4π), two turns. Find the values of 2t on both turns before dividing by 2, or half the answers go missing: here there are four, [[π|6]], [[π|3]], [[7π|6]] and [[4π|3]].'
- Writing + 2kπ after a single tangent solution. Tangent's period is π, so tan t = √{3} gives t = [[π|3]] + kπ; [[π|3]] + 2kπ alone misses [[4π|3]].
- Chasing an impossible value. If a factor gives sin t = 2 or cos t = −3, there is no angle, because sine and cosine always lie between −1 and 1. Drop that factor and keep the others.
- Skipping the check after squaring. Squaring makes −1 and 1 look alike, so an angle where the two sides of the original have opposite signs slips in as an extraneous solution. Put every candidate into the original equation, not the squared one.
- 'Trusting the calculator''s single answer. The inverse key gives one principal value, and it may be negative: arcsin(−0.4) ≈ −0.4115. On [0, 2π) the answers are −0.4115 + 2π ≈ 5.8717 and the quadrant III angle π + 0.4115 ≈ 3.5531, rounded to four places. Also make sure the calculator is in radian mode.'
```

## Quick checks

```quarry-quick
- q: How many solutions does sin t = −[[√{3}|2]] have on [0, 2π), and what are they?
  a: |-
    Two
    t = [[4π|3]]
    t = [[5π|3]]
    Sine is negative in quadrants III and IV, and the reference angle is [[π|3]].
  id: trigonometry/trigonometric-equations/quick/how-many-solutions-does-sin-t
- q: Solve cos t = 1 on [0, 2π).
  a: |-
    t = 0
    Only the right point of the circle, (1, 0), has x = 1, so there is one solution, not two; the angle 2π reaches the same point but lies outside the interval.
  id: trigonometry/trigonometric-equations/quick/solve-sin-t-1-on
- q: Write every solution of tan t = −√{3}.
  a: |-
    t = [[2π|3]] + kπ, k any integer
    Tangent repeats every π, so this one family also covers [[5π|3]], the quadrant IV answer.
  id: trigonometry/trigonometric-equations/quick/write-every-solution-of-tan-t
- q: How many solutions does sin 3t = 0 have on [0, 2π)?
  a: |-
    Six: 0, [[π|3]], [[2π|3]], π, [[4π|3]] and [[5π|3]]
    As t covers one turn, 3t covers three turns, and sine is 0 twice on each turn, at the start and at the half; so 3t = 0, π, 2π, 3π, 4π, 5π and t is each of those divided by 3.
  id: trigonometry/trigonometric-equations/quick/how-many-solutions-does-cos-2t
- q: Solve (sin t + 3)(2 sin t − 1) = 0 on [0, 2π).
  a: |-
    t = [[π|6]]
    t = [[5π|6]]
    sin t + 3 = 0 asks for sin t = −3, below −1, so only 2 sin t − 1 = 0, that is sin t = [[1|2]], gives angles.
  id: trigonometry/trigonometric-equations/quick/solve-sin-t-3-2-sin
- q: To solve sin t = −cos t you divide both sides by cos t. What must you check first, and what are the solutions on [0, 2π)?
  a: |-
    Check that no solution has cos t = 0: there sin t is 1 or −1 while −cos t is 0, so the equation fails and dividing loses nothing.
    t = [[3π|4]]
    t = [[7π|4]]
    Dividing gives tan t = −1, which is negative in quadrants II and IV with reference angle [[π|4]].
  id: trigonometry/trigonometric-equations/quick/to-solve-sin-t-cos
- q: In radian mode a calculator gives arcsin 0.35 ≈ 0.357571. Find both solutions of sin t = 0.35 on [0, 2π), to three decimal places.
  a: |-
    t ≈ 0.358
    t ≈ 2.784
    Sine is also positive in quadrant II, where t = π − 0.357571 ≈ 2.784022.
  id: trigonometry/trigonometric-equations/quick/in-radian-mode-a-calculator-gives
- q: Squaring sin t + cos t = −1 gives the candidates 0, [[π|2]], π and [[3π|2]]. Which are real solutions?
  a: |-
    t = π
    t = [[3π|2]]
    At 0 the left side is 0 + 1 = 1, and at [[π|2]] it is 1 + 0 = 1, not −1, so each of those two is an extraneous solution.
  id: trigonometry/trigonometric-equations/quick/squaring-sin-t-cos-t
```
