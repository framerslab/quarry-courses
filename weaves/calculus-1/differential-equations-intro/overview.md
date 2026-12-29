---
id: fc739546-05fe-52fa-ae4b-cfa489ed3bfa
slug: overview
title: Introductory differential equations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/differential-equations-intro
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - slope-fields-and-separable-differential-equations
---

# Introductory differential equations

## The story

Many laws of physics, chemistry, and biology never hand you an explicit formula for temperature, population, or drug level. Instead, they state how fast a quantity changes based on its current state. This unit introduces differential equations, verifies solutions by direct substitution, reads slope fields and constant equilibrium lines, and solves separable initial value problems including exponential growth, radioactive decay, and Newton's Law of Cooling.

## In picture-book words

```quarry-eli5
text: |-
  Imagine looking down at a wide canal whose current flows steadily left to right as x increases, with tiny vanes pinned across a grid that tilt up or down to show the local slope [[dy|dx]] at each spot (never straight vertical or pointing backward in x). That grid of short dashes is a slope field. Pick a starting location (an initial condition) and trace a curve tangent to the dashes as x increases; for well-behaved rate laws that pins down a single solution curve, though some initial value problems admit zero or multiple solutions.

  When a rate equation splits into a product y' = f(x) h(y) of an x-factor and a y-factor, separation of variables divides by h(y) on intervals where h(y) ≠ 0 to put its reciprocal with dy and the x-factor with dx, writing [[dy|h(y)]] = f(x) dx and producing an integral relation (which may lack elementary antiderivatives or define y only implicitly).
visual:
  kind: vector_plane
  params:
    arrows:
    - - -3
      - 2
      - -1
      - 0
      - m = −1
    - - -1
      - 1
      - 1
      - 1
      - m = 0
    - - 1
      - 1
      - 3
      - 3
      - m = 1
    - - 3.5
      - 2
      - 4.5
      - 4
      - m = 2
    guides:
    - - 0
      - 0
      - 0
      - 4
    angle: []
  caption: Short slope arrows for [[dy|dx]] = [[1|2]]x flatten at x = 0 and tilt steeper away from it; each arrow is centered at its sampled midpoint x = −2, 0, 2, 4 with slope [[1|2]]x = −1, 0, 1, 2.
```

## The plan

```quarry-plan
know:
- A differential equation links an unknown function y(x) to one or more of its derivatives; verify a candidate by substituting y and every derivative of y that appears in the equation into both sides, and check any initial conditions separately.
- A slope field plots short tangent segments of slope [[dy|dx]] at sample points (x, y); a row of horizontal dashes is a visual hint, and confirming a constant equilibrium y = c requires verifying that the rate equation evaluates to 0 identically along the entire line y = c (not only at sampled grid points, since y' = sin(πx) has horizontal dashes at every integer x with no constant solution).
- A separable ordinary differential equation (ODE) [[dy|dx]] = f(x) h(y) splits into [[1|h(y)]] dy = f(x) dx on intervals where h(y) ≠ 0; check constant equilibrium solutions y = c separately wherever the rate is defined and f(x) h(c) = 0 throughout the interval (roots of h(c) = 0, or any constant c if f is identically 0), and note that where uniqueness fails at h(c) = 0, solutions can also join an equilibrium segment to a nonzero-factor branch (as the piecewise solution y = 0 for x ≤ 0 and y = x²/4 for x > 0 does at x = 0 for y' = √{|y|}).
- An initial value problem pairs a differential equation with a condition at one starting point, such as y(x₀) = y₀ for a first-order ODE; in standard well-behaved problems this fixes C to select a particular solution, though in general an initial value problem can have zero, one, or multiple solutions.
- Exponential growth/decay [[dy|dt]] = ky with y(t₀) = y₀ solves to y(t) = y₀ e^{k(t − t₀)} (or y₀ e^{kt} when t₀ = 0), and Newton's Law of Cooling [[dT|dt]] = −k(T − T_{env}) with T(t₀) = T₀ solves to T(t) = T_{env} + (T₀ − T_{env}) e^{−k(t − t₀)} (or T_{env} + (T₀ − T_{env}) e^{−kt} when t₀ = 0).
rebuild:
- Insert + C immediately after integrating, before exponentiating or taking roots.
- 'Evaluate the signed expression being resolved at the initial point (x₀, y₀): match the sign of the quantity inside |...| when resolving ±e^{C₁}, and match the sign of the expression being squared when choosing a unique local + or − square-root branch, provided that expression is nonzero at (x₀, y₀) (for example, (y − 3)² = x + 4 with y(0) = 1 has y(0) − 3 = −2 < 0, requiring y = 3 − √{x + 4} even though y(0) > 0; when the squared expression equals 0 at (x₀, y₀), as in y² = x² with y(0) = 0, multiple branches such as y = x and y = −x can pass through the initial point).'
sheet:
- 'Separable ODE: [[dy|dx]] = f(x) h(y) ⇒ ∫ [[1|h(y)]] dy = ∫ f(x) dx + C on intervals where h(y) ≠ 0, plus constant equilibrium solutions y = c where the rate is defined and f(x) h(c) = 0 across the interval (roots of h(c) = 0, or any constant c if f is identically 0); where uniqueness fails at h(c) = 0, solutions can also join that equilibrium to a nonzero-factor branch (as y = 0 for x ≤ 0 and y = x²/4 for x > 0 does at x = 0 for y'' = √{|y|}).'
- For a nonzero amount, doubling time (growth [[dy|dt]] = ky) and half-life (decay [[dy|dt]] = −ky) both equal [[ln 2|k]] for k > 0 (a zero amount stays at 0).
- 'Newton''s Law of Cooling: [[dT|dt]] = −k(T − T_{env}) with T(t₀) = T₀ ⇒ T(t) = T_{env} + (T₀ − T_{env}) e^{−k(t − t₀)} (T_{env} + (T₀ − T_{env}) e^{−kt} when t₀ = 0).'
devices:
- Horizontal slope-field dashes mean [[dy|dx]] = 0, not necessarily y = 0.
- Identical slopes across each row on a finite grid suggest [[dy|dx]] depends only on y (and down each column suggest dependence only on x), though confirming requires checking the equation itself (for example, y' = y + sin(πx) matches at integer x yet depends on x).
- Direct separation in (x, y) applies only to products or quotients f(x) h(y), not to sums like x + y in the original variables (though a substitution such as u = x + y converts y' = x + y into the separable equation u' = 1 + u).
```

## Refreshers

```quarry-refresh
id: calculus-1/differential-equations-intro/refresh/natural-log-and-exponential-inverses
title: Natural logarithms and exponential rules
plain: 'Separating exponential differential equations produces ln|y| on the left side, and separating Newton''s Law of Cooling produces ln|T − T_{env}| (which takes the form ln|y| when y = T − T_{env} represents the temperature difference). Exponentiating both sides with base e undoes the natural logarithm, and exponent rules turn e^{kt + C₁} into e^{C₁} · e^{kt}, giving y = A e^{kt} with A = ±e^{C₁}. Think of the resulting factor A out front like a starting savings deposit or an initial recipe batch size: adding + C₁ in the exponent sets that starting scale, which scales every later amount proportionally as the growth factor e^{kt} multiplies it.'
why: Converting additive constants inside exponents into multiplicative factors is the key algebra step for non-equilibrium trajectories of exponential growth and cooling models (y ≠ 0 or T ≠ T_{env}), while the constant equilibrium solutions y = 0 and T = T_{env} are checked directly because their logarithms are undefined.
steps:
- 'The problem: solve ln|y| = 3t + C₁ for y in terms of a single constant A, and evaluate e^{8k} when e^{4k} = 3.'
- 'Exponentiate both sides: e^{ln|y|} = e^{3t + C₁}, which simplifies to |y| = e^{C₁} · e^{3t}.'
- Drop the absolute value by letting A = ±e^{C₁} (a nonzero constant), yielding y(t) = A e^{3t}.
- 'Use the power-of-a-power rule on e^{8k}: e^{8k} = (e^{4k})² = 3² = 9.'
- 'Check both parts: with |A| = e^{C₁}, substituting y = A e^{3t} into the original logarithmic equation gives ln|A e^{3t}| = ln|A| + 3t = 3t + C₁; for the exponential power, taking the positive square root of e^{8k} = 9 recovers e^{4k} = √{9} = 3.'
tryit:
- id: calculus-1/differential-equations-intro/refresh/natural-log-and-exponential-inverses/try/solve-ln-y
  q: Rewrite ln|y| = −2t + C₁ in the form y = A e^{−2t}.
  a: '|y| = e^{C₁} e^{−2t}, so y = A e^{−2t} where A = ±e^{C₁}.'
- id: calculus-1/differential-equations-intro/refresh/natural-log-and-exponential-inverses/try/exact-exp-power
  q: If e^{−5k} = [[1|2]], find the exact value of e^{−15k}.
  a: (e^{−5k})³ = ([[1|2]])³ = [[1|8]].
counter:
- wrong: Exponentiating ln|y| = 3t + C₁ gives y = e^{3t} + e^{C₁}.
  why: Adding in the exponent corresponds to multiplying powers (e^{a + b} = e^{a} · e^{b}), not adding them.
  right: '|y| = e^{3t + C₁} = e^{C₁} · e^{3t}, so resolving the absolute value gives y = A e^{3t} with A = ±e^{C₁}.'
tips:
- Keep exact ratios like e^{4k} = 3 instead of rounding k to decimals early.
- Remember e^{ln u} = u for u > 0 and ln(e^{u}) = u for every real u.
visual:
  kind: machine
  params:
    input: ln|y| = kt + C₁
    rule: apply e^{...}
    output: '|y| = e^{kt + C₁} = e^{C₁} e^{kt}'
  caption: Exponentiating gives |y| = e^{kt + C₁} = e^{C₁} e^{kt}; resolving the absolute value yields y = A e^{kt} with A = ±e^{C₁}.
```

```quarry-refresh
id: calculus-1/differential-equations-intro/refresh/indefinite-integrals-and-u-substitution
title: Indefinite integrals and linear u-substitution
plain: Separating a differential equation into g(y) dy = f(x) dx on an interval where any divided factor h(y) is nonzero (after checking constant equilibrium solutions separately) works like sorting mixed coins into two labeled bowls (all y-pieces in one bowl and all x-pieces in the other) before tallying each bowl independently with an ordinary indefinite integral. Integrating power terms and linear reciprocals like [[1|T − 20]] with a quick u-substitution handles many first-order differential equations.
why: After checking constant equilibria where the divided factor vanishes, a separable ODE splits where h(y) ≠ 0 into one integral in y and one integral in x, sharing a single combined + C.
steps:
- 'The problem: integrate both sides of [[1|T − 20]] dT = −k dt.'
- On the left, let u = T − 20 so du = dT; on an interval where T ≠ 20, ∫ [[1|u]] du = ln|u| + C = ln|T − 20| + C, so ln|T − 20| serves as one antiderivative before combining constants on the t-side.
- 'On the right, treat −k as a constant: ∫ (−k) dt = −kt + C₁.'
- 'Combine both sides with one arbitrary constant on the t-side: ln|T − 20| = −kt + C₁.'
- 'Check: differentiating the left antiderivative ln|T − 20| with respect to T returns [[1|T − 20]] and differentiating the right antiderivative −kt + C₁ with respect to t returns −k (equivalently, differentiating the full relation with respect to t recovers [[T''|T − 20]] = −k).'
tryit:
- id: calculus-1/differential-equations-intro/refresh/indefinite-integrals-and-u-substitution/try/int-reciprocal-shift
  q: Evaluate ∫ [[1|y + 5]] dy.
  a: ln|y + 5| + C on any interval avoiding y = −5.
- id: calculus-1/differential-equations-intro/refresh/indefinite-integrals-and-u-substitution/try/int-y-squared
  q: Evaluate ∫ y² dy.
  a: '[[y³|3]] + C.'
counter:
- wrong: You must keep two separate arbitrary constants C₁ on the y-side and C₂ on the x-side.
  why: Subtracting C₁ to the x-side produces one arbitrary constant C = C₂ − C₁, so carrying two constants adds redundant clutter.
  right: Place one combined constant + C on the x-side right after integrating both sides.
tips:
- Watch for minus signs inside linear substitutions such as u = 50 − y, where du = −dy.
- Differentiate each antiderivative quickly before solving for y.
visual:
  kind: compose
  params:
    x: T
    inner: u = T − 20
    mid: u
    outer: '[[1|u]]'
    out: '[[1|T − 20]]'
  caption: Substituting u = T − 20 reduces ∫ [[1|T − 20]] dT immediately to ln|T − 20| + C.
```

## Vocabulary

```quarry-vocab
- id: calculus-1/differential-equations-intro/term/differential-equation
  term: differential equation
  pronunciation: dif-uh-REN-shul ih-KWAY-zhun
  plain: An equation that relates an unknown function y(x) to one or more of its derivatives, such as [[dy|dx]] = 2xy.
  like: A rule telling a hiker how steep the path must be at every coordinate instead of handing out a finished altitude formula.
  example: y = 5e^{3x} solves [[dy|dx]] = 3y because [[d|dx]](5e^{3x}) = 15e^{3x} = 3y.
  visual:
    kind: balance
    params:
      left: '[[dy|dx]]'
      right: "2xy"
    caption: A differential equation balances a function's derivative against a rule in x and y.
- id: calculus-1/differential-equations-intro/term/slope-field
  term: slope field
  pronunciation: slohp feeld
  plain: A grid of short tangent segments across the xy-plane where the segment at (x, y) has slope equal to [[dy|dx]] evaluated at (x, y).
  like: A weather map of wind arrows showing which direction a drifting balloon travels from any starting spot.
  example: For [[dy|dx]] = y − 2, dashes slant down when y < 2, lie flat along y = 2, and slant up when y > 2.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - -1
        - 0
        - 0
        - -2
        - y = 0
      - - 0
        - 1
        - 1
        - 0
        - y = 1
      - - 1
        - 2
        - 2
        - 2
        - y = 2
      - - 2
        - 3
        - 3
        - 4
        - y = 3
      guides:
      - - -1
        - 2
        - 3
        - 2
      angle: []
    caption: Slopes of [[dy|dx]] = y − 2, sampled at each arrow's tail (y = 0, 1, 2, 3), point down below y = 2, flat along y = 2, and up above y = 2.
- id: calculus-1/differential-equations-intro/term/equilibrium-solution
  term: equilibrium solution
  pronunciation: ee-kwih-LIB-ree-um suh-LOO-shun
  plain: A constant function y(x) = c that satisfies the differential equation throughout the interval when y = c and y' = 0 are substituted, creating a horizontal line of zero-slope dashes in the slope field.
  like: A mug of coffee that has already reached room temperature and stops cooling completely.
  example: For [[dy|dt]] = y² − 9, setting y² − 9 = 0 gives constant equilibrium solutions y = 3 and y = −3.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 2
      xr:
      - -3
      - 3
      yr:
      - -1
      - 5
      points:
      - - 0
        - 2
        - y = 2 (m = 0)
    caption: Along equilibrium y = 2 of [[dy|dx]] = y − 2, [[dy|dx]] = 0 everywhere, making the horizontal line y = 2 a solution; because uniqueness holds for this equation, any solution starting on y = 2 stays on y = 2.
- id: calculus-1/differential-equations-intro/term/separable-equation
  term: separable equation
  pronunciation: SEP-uh-ruh-bul ih-KWAY-zhun
  plain: A first-order differential equation writable as [[dy|dx]] = f(x) h(y), separating into [[1|h(y)]] dy = f(x) dx on intervals where h(y) ≠ 0 (while constant equilibria y = c are checked separately where the rate is defined and f(x) h(c) = 0 throughout the interval, and where uniqueness fails at h(c) = 0, solutions can also join nonzero-factor branches to an equilibrium).
  like: Sorting mixed laundry into two separate baskets so each basket runs through its own integral.
  example: '[[dy|dx]] = [[2x|y²]] is separable because it rearranges cleanly to y² dy = 2x dx.'
  visual:
    kind: machine
    params:
      input: '[[dy|dx]] = f(x) h(y)'
      rule: '[[1|h(y)]] dy = f(x) dx (h(y) ≠ 0)'
      output: ∫ [[1|h(y)]] dy = ∫ f(x) dx + C
    caption: On intervals where h(y) ≠ 0, separation splits a multiplicative rate law into two one-variable integrals with a combined + C.
- id: calculus-1/differential-equations-intro/term/initial-value-problem
  term: initial value problem
  pronunciation: ih-NISH-ul VAL-yoo PROB-lum
  plain: A differential equation paired with conditions specified at one initial point, such as y(x₀) = y₀ for a first-order ODE (which fixes C to select a particular solution in well-behaved problems, though an IVP can have zero, one, or multiple solutions).
  like: Pinning one specific trail on a topographic map by naming the exact trailhead coordinate.
  example: '[[dy|dx]] = 2x with y(0) = 3 picks y = x² + 3 out of the general family y = x² + C.'
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 3
      xr:
      - -3
      - 3
      yr:
      - -2
      - 10
      compare:
        fn: square
        a: 1
        h: 0
        k: 0
      points:
      - - 0
        - 3
        - (0, 3)
    caption: The initial point (0, 3) selects y = x² + 3 out of the whole family y = x² + C.
- id: calculus-1/differential-equations-intro/term/exponential-growth-and-decay
  term: exponential growth and decay
  pronunciation: ek-spuh-NEN-shul grohth and dih-KAY
  plain: A process obeying [[dy|dt]] = ky where rate of change is proportional to current amount, giving y(t) = y₀ e^{k(t − t₀)} for y(t₀) = y₀ (or y₀ e^{kt} when t₀ = 0). For a positive initial amount y₀ > 0, k > 0 gives exponential growth and k < 0 gives exponential decay; when signed y₀ ≠ 0 is allowed, those labels refer to the magnitude |y(t)| (if y₀ < 0, y(t) decreases further below 0 for k > 0 and increases toward 0 for k < 0).
  like: Compound interest or radioactive half-lives where equal time steps multiply the quantity by the same factor.
  example: A culture doubling every hour follows P(t) = P₀ e^{(ln 2)t} = P₀ · 2^{t}.
  visual:
    kind: graph
    params:
      fn: exp
      base: 2
      xr:
      - -2
      - 3
      yr:
      - 0
      - 8
      compare:
        fn: exp
        base: 0.5
      points:
      - - 0
        - 1
        - (0, 1)
      - - 2
        - 4
        - (2, 4)
    caption: The function 2^{t} (base 2) doubles every unit of t (k > 0), while ([[1|2]])^{t} halves every unit of t (k < 0).
```
