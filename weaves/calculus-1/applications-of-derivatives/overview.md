---
id: "81b8842c-6374-50db-9257-5bd1ce8e188c"
slug: overview
title: Applications of derivatives
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/applications-of-derivatives
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - related-rates-and-motion
  - linear-approximation-newtons-method-and-lhopital
  - extrema-mean-value-theorem-and-concavity
  - applied-optimization-problems
---

# Applications of derivatives

## The story

Once you can differentiate standard formulas, derivatives turn into a problem-solving toolkit for motion, geometry, approximation, and design. This unit links changing quantities through related rates, uses tangent lines for linear approximation, Newton's method, and L'Hopital's Rule, analyzes peaks, valleys, and bends of a graph with the Mean Value Theorem and derivative tests (and direct comparisons when derivative tests are inconclusive), and solves applied optimization problems.

## In picture-book words

```quarry-eli5
text: |-
  Knowing how steep a trail is at every footstep lets you do far more than draw arrows on a map. If the trail stops climbing and starts dropping, you have found a hilltop. If two ropes pull a pulley at linked lengths, the speed of one rope determines the speed of the other. If a curve bends gently, a short straight ruler pressed against it gives a remarkably close height estimate.

  This unit puts derivatives to work in four practical ways: tracking linked speeds, approximating curves and roots with tangent lines, classifying every rise, fall, peak, and bend of a function, and finding the largest area or smallest cost allowed by a constraint.
visual:
  kind: graph
  params:
    fn: square
    a: -1
    h: 2
    k: 5
    xr:
    - -1
    - 5
    yr:
    - -4
    - 7
    marks:
    - vertex
    points:
    - - 2
      - 5
      - flat top f'(2) = 0
  caption: At the peak (2, 5), the curve stops rising and starts falling, forcing its tangent slope to be 0.
```

## The plan

```quarry-plan
know:
- 'For rectilinear motion, velocity is v(t) = s''(t), speed is |v(t)|, and acceleration is a(t) = v''(t): the object speeds up when v(t) · a(t) > 0 (strictly same nonzero sign, so [[d|dt]]|v(t)| > 0) and slows down when v(t) · a(t) < 0 (opposite nonzero signs, so [[d|dt]]|v(t)| < 0); when v(t) ≠ 0 and a(t) = 0, the instantaneous rate of change of speed is 0, and when v(t) = 0, the sign test does not apply.'
- In related rates, write the general geometric equation first, differentiate implicitly with respect to time t, and substitute snapshot values last.
- Tangent linearization L(x) = f(a) + f'(a)(x − a) approximates f(x) near x = a; L'Hopital's Rule applies to [[0|0]] or [[∞|∞]] indeterminate forms when f and g are differentiable with g' ≠ 0 on the relevant punctured interval and lim [[f'(x)|g'(x)]] exists as a finite number or ±∞.
- Critical numbers occur at interior points c of the domain of f where f'(c) = 0 or f'(c) is undefined; interior local extrema can occur only at critical numbers, while included domain endpoints are checked separately as boundary candidates.
- On an interval, f' > 0 means increasing and f' < 0 means decreasing; f'' > 0 means concave up and f'' < 0 means concave down; inflection points occur on a continuous curve where concavity changes sign.
rebuild:
- Newton's method x_{n + 1} = x_{n} − [[f(x_{n})|f'(x_{n})]] by setting the tangent line y = f(x_{n}) + f'(x_{n})(x − x_{n}) equal to 0 and dividing by f'(x_{n}) when f'(x_{n}) ≠ 0 to solve for x (a horizontal tangent where f'(x_{n}) = 0 and f(x_{n}) ≠ 0 has no x-intercept, making the update undefined).
- 'The closed-interval method for absolute extrema of a function continuous on [a, b]: test every critical number in (a, b) alongside both endpoints a and b.'
sheet:
- 'Mean Value Theorem: if a < b and f is continuous on [a, b] and differentiable on (a, b), then f''(c) = [[f(b) − f(a)|b − a]] for some c in (a, b).'
- 'Second Derivative Test: if f''(c) = 0 and f''''(c) > 0, local minimum; if f''(c) = 0 and f''''(c) < 0, local maximum.'
- 'Optimization steps: objective, constraint, one variable, feasible domain, critical points, global verification.'
devices:
- 'Related rates: differentiate first, plug in snapshot numbers last.'
- 'L''Hopital check: verify [[0|0]] or [[∞|∞]] before taking top and bottom derivatives separately.'
- f'' positive holds water (concave up); f'' negative spills water (concave down).
```

## Refreshers

```quarry-refresh
id: calculus-1/applications-of-derivatives/refresh/geometry-formulas-for-related-rates-and-optimization
title: Pythagorean, area, and volume formulas
plain: 'Related rates and optimization translate physical stories into geometry equations before a single derivative is taken. Keep the core shapes ready: right triangles follow x² + y² = z², circles follow A = πr² and C = 2πr, cylinders follow V = πr²h, cones follow V = [[1|3]]πr²h, and spheres follow V = [[4|3]]πr³. For a vertical vertex-down conical tank with water depth h measured from the bottom vertex, slicing through the central axis produces two nested similar right triangles (the water cross-section of legs r and h inside the full tank of legs R and H), so [[r|h]] = [[R|H]] for h > 0 and r = ([[R|H]])h holds for all 0 ≤ h ≤ H (including h = 0). Think of each formula as the blueprint linking the measurements that move together.'
why: Every geometry formula holds at every instant of motion, which allows differentiating both sides with respect to time t or eliminating an extra variable in an optimization constraint.
steps:
- 'The problem: a rectangle has perimeter 40 m and width w. Express its length L and area A purely in terms of w.'
- 'Write the perimeter equation: 2w + 2L = 40.'
- 'Divide by 2 and isolate L: w + L = 20, so L = 20 − w.'
- 'Substitute into area A = wL: A(w) = w(20 − w) = 20w − w².'
- 'Check for general w: substituting L = 20 − w gives perimeter 2w + 2(20 − w) = 40 and area wL = w(20 − w) = 20w − w² (for instance at w = 6, L = 14 and A = 84).'
tryit:
- id: calculus-1/applications-of-derivatives/refresh/geometry-formulas-for-related-rates-and-optimization/try/right-triangle-leg
  q: In a right triangle with hypotenuse 13 and base 5, what is the height?
  a: √{13² − 5²} = √{169 − 25} = √{144} = 12.
- id: calculus-1/applications-of-derivatives/refresh/geometry-formulas-for-related-rates-and-optimization/try/similar-triangles-cone
  q: A vertex-down conical tank has top radius 4 m and height 12 m. Express the water radius r in terms of the water depth h measured from the vertex.
  a: 'A vertical slice through the tank''s axis forms an isosceles triangle of base 8 m and height 12 m; taking half of that axial slice (from the axis out to the slanted wall) gives a right triangle with horizontal leg 4 m and vertical leg 12 m. The water surface cuts across it parallel to the top, forming a smaller right triangle with horizontal leg r and vertical leg h that shares the half-vertex angle and the right angle along the axis. Because the two right triangles are similar for 0 < h ≤ 12, their legs are proportional: [[r|h]] = [[4|12]] = [[1|3]], giving r = [[h|3]]; at the empty-tank endpoint h = 0 we also have r = 0, so r = [[h|3]] holds for all 0 ≤ h ≤ 12.'
counter:
- wrong: A cone's volume is V = πr²h.
  why: πr²h is the volume of a cylinder; a cone with the same base and height holds exactly one third as much.
  right: V = [[1|3]]πr²h.
tips:
- Sketch and label every problem before writing equations; mark fixed dimensions with numbers and changing dimensions with letters.
- Use similar triangles to eliminate r in conical tanks before differentiating.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    - hyp
    labels:
      opp: "12"
      adj: "5"
      hyp: "13"
  caption: Right-triangle snapshots such as 5-12-13 appear throughout related rates problems.
```

```quarry-refresh
id: calculus-1/applications-of-derivatives/refresh/sign-charts-for-factored-polynomials
title: Reading sign charts of factored expressions
plain: 'Derivative tests depend on where f''(x) or f''''(x) is positive or negative. Factor the expression, mark its zeros, undefined points, and any discontinuities where it is defined on a number line, and test one convenient input on each open interval where the expression is continuous and zero-free. Think of the marked numbers as border checkpoints: a continuous expression can switch from positive to negative only when it passes through a checkpoint.'
why: By the Intermediate Value Theorem, a continuous expression keeps one constant sign across any open interval containing no zeros.
steps:
- 'The problem: determine where 3(x − 1)(x − 3) is positive and where it is negative.'
- Mark the zeros x = 1 and x = 3 on the number line, splitting it into (−∞, 1), (1, 3), and (3, ∞).
- 'Test x = 0 in (−∞, 1): 3(−1)(−3) = +9 > 0 (positive).'
- 'Test x = 2 in (1, 3): 3(+1)(−1) = −3 < 0 (negative).'
- 'Test x = 4 in (3, ∞): 3(+3)(+1) = +9 > 0 (positive).'
- 'Check by factor signs across all three intervals (since 3 > 0): on (−∞, 1), both (x − 1) < 0 and (x − 3) < 0 so the product is positive (+); on (1, 3), (x − 1) > 0 and (x − 3) < 0 so the product is negative (−); on (3, ∞), both (x − 1) > 0 and (x − 3) > 0 so the product is positive (+), matching all three sample tests.'
tryit:
- id: calculus-1/applications-of-derivatives/refresh/sign-charts-for-factored-polynomials/try/sign-of-quadratic
  q: Where is f'(x) = (x + 2)(x − 5) negative?
  a: 'On (−2, 5): at x = 0 we get (2)(−5) = −10 < 0, while both factors are negative for x < −2 (product > 0) and both are positive for x > 5 (product > 0), confirming (−2, 5) is the full interval.'
- id: calculus-1/applications-of-derivatives/refresh/sign-charts-for-factored-polynomials/try/sign-with-even-power
  q: Does (x − 2)² change sign across x = 2?
  a: No; a squared factor is positive on both sides of x = 2.
counter:
- wrong: Every zero of f'(x) switches the sign of f'(x).
  why: 'An even-multiplicity zero touches 0 and keeps the same sign on both sides: +(x − 2)² is positive on both sides of x = 2, while −(x − 2)² is negative on both sides of x = 2.'
  right: Test a point in every interval on both sides of each critical number.
tips:
- Test only the signs (+ or −) of each factor rather than multiplying out large numbers.
- Include domain breaks as checkpoints on your sign chart alongside zeros.
visual:
  kind: number_line
  params:
    pieces:
    - - null
      - 1
      - false
      - false
    - - 3
      - null
      - false
      - false
    marks:
    - - 1
      - "1"
    - - 3
      - "3"
    notation: true
  caption: "3(x − 1)(x − 3) is positive on (−∞, 1) and (3, ∞), and negative on (1, 3)."
```

## Vocabulary

```quarry-vocab
- id: calculus-1/applications-of-derivatives/term/related-rates
  term: related rates
  pronunciation: rih-LAY-tid rayts
  plain: Problems that link the time derivatives of two or more changing quantities by differentiating a connecting equation with respect to time t.
  like: Two gears fixed to the same shaft so both turn at the same angular speed, where measuring one gear's rpm reveals the other's.
  example: From A = πr², differentiating with respect to t gives [[dA|dt]] = 2πr [[dr|dt]].
  visual:
    kind: circle
    params:
      deg: 90
      show:
      - radius
      - sector
      labels:
        r: r(t)
        theta: "90°"
    caption: As radius r(t) grows at a fixed 90° angle, the shaded quarter-disk has area (π/4)r² and expands at rate (π/2)r(dr/dt), one quarter of the full disk's rate 2πr(dr/dt).
- id: calculus-1/applications-of-derivatives/term/linearization
  term: linearization
  pronunciation: lin-ee-er-ih-ZAY-shun
  plain: The tangent-line function L(x) = f(a) + f'(a)(x − a) used to approximate f(x) for inputs x close to a.
  like: Using a flat city street map over two blocks even though Earth is curved.
  example: Near x = 4, √{x} ≈ L(x) = 2 + [[1|4]](x − 4).
  visual:
    kind: graph
    params:
      fn: sqrt
      a: 1
      h: 0
      k: 0
      xr:
      - 0
      - 9
      yr:
      - 0
      - 4
      compare:
        fn: line
        m: 0.25
        c: 1
      points:
      - - 4
        - 2
        - a = 4
    caption: Near x = 4, the dashed tangent line stays visually indistinguishable from y = √x.
- id: calculus-1/applications-of-derivatives/term/critical-number
  term: critical number
  pronunciation: KRIT-ih-kul NUM-ber
  plain: An interior point c of the domain of f where either f'(c) = 0 or f'(c) does not exist (included domain endpoints are checked separately as boundary candidates).
  like: Every flat plateau or sharp ridge peak where a trail could reverse direction.
  example: For f(x) = x³ − 3x, f'(x) = 3x² − 3 = 0 gives critical numbers c = −1 and c = 1.
  visual:
    kind: number_line
    params:
      lo: null
      hi: null
      lo_closed: false
      hi_closed: false
      marks:
      - - -1
        - c = −1
      - - 1
        - c = 1
    caption: Critical numbers c = −1 and c = 1 mark the candidate turning points on the x-axis.
- id: calculus-1/applications-of-derivatives/term/concavity
  term: concavity
  pronunciation: kon-KAV-ih-tee
  plain: 'The direction a curve bends on an interval: for a differentiable function, nondecreasing slopes give concave up and nonincreasing slopes give concave down (f''''(x) > 0 is sufficient for concave up and f''''(x) < 0 is sufficient for concave down).'
  like: A bowl facing up to hold water versus an umbrella arched down to shed rain.
  example: y = x² has f''(x) = 2 > 0, so it is concave up everywhere.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -2.5
      - 2.5
      yr:
      - -1
      - 7
      marks:
      - vertex
    caption: Because f''(x) = 2 > 0, the parabola y = x² bends upward across all real numbers.
- id: calculus-1/applications-of-derivatives/term/inflection-point
  term: inflection point
  pronunciation: in-FLEK-shun poynt
  plain: A point on a continuous curve where its strict concavity reverses between strictly concave up and strictly concave down (entering or leaving a straight segment of constant slope alone does not establish an inflection point).
  like: The midpoint of an S-curve where your steering wheel passes straight while switching turns.
  example: y = (x − 1)³ + 2 has an inflection point at (1, 2).
  visual:
    kind: graph
    params:
      fn: cube
      a: 1
      h: 1
      k: 2
      xr:
      - -1
      - 3
      yr:
      - -4
      - 8
      points:
      - - 1
        - 2
        - inflection (1, 2)
    caption: At (1, 2), y = (x − 1)³ + 2 switches from concave down on the left to concave up on the right.
- id: calculus-1/applications-of-derivatives/term/objective-function
  term: objective function
  pronunciation: ub-JEK-tiv FUNK-shun
  plain: The formula representing the quantity (such as area, volume, cost, or distance) to be maximized or minimized; it may depend on one or more variables before constraints reduce it to a single variable.
  like: The scoreboard number a designer tries to push as high or as low as rules permit.
  example: For a rectangular 3-sided fence of total length 120 m (two perpendicular sides of length w and one parallel side of length 120 − 2w against a straight boundary), the objective area function is A(w) = w(120 − 2w) = 120w − 2w².
  visual:
    kind: area
    params:
      rows:
      - w
      cols:
      - "120 − 2w"
      cells:
      - - A = 120w − 2w²
    caption: Eliminating L with the fencing constraint reduces area to one objective function A(w).
```
