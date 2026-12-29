---
id: bf5449b6-1b2c-5073-9004-c54155095919
slug: slope-fields-and-separable-differential-equations
title: Slope fields and separable ODEs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Slope fields and separable ODEs

## In plain words

A **differential equation** relates an unknown function y(x) to one or more of its derivatives (this lesson focuses on **first-order** equations involving [[dy|dx]]). An **initial value problem** pairs that rate rule with a starting point y(x₀) = y₀. Visually, a **slope field** draws a short tangent dash at each point (read left to right as x increases) so sketching a solution curve means starting at (x₀, y₀) and following the local slope cues. Even without integrating, you can test any proposed formula by substitution, and you can confirm a constant **equilibrium solution** y = c by checking that the rate is defined and equals 0 for every x along y = c.

In standard well-behaved initial value problems, a general family carries an arbitrary constant C and the starting point pins down one unique curve. In general, however, an initial value problem can have zero, one, or multiple solutions. For example, for [[dy|dx]] = √{|y|} with y(0) = 0, both the constant equilibrium y = 0 and the piecewise curve y = 0 for x ≤ 0, y = x²/4 for x > 0 satisfy the differential equation and the starting condition (the two pieces meet at (0, 0) with continuous first derivative y'(0) = 0, though the second derivative y''(0) does not exist). For a **separable equation** [[dy|dx]] = f(x) h(y), separating variables yields an integral relation on intervals where h(y) ≠ 0, though those integrals may have no elementary antiderivative and the result may define y only implicitly. When the integrals evaluate cleanly, separation of variables produces exact models for **exponential growth and decay** and Newton's Law of Cooling.

## Picture

```quarry-visual
kind: fntable
params:
  in: "y"
  out: '[[dy|dx]] = y − 2'
  x:
  - "0"
  - "1"
  - "2"
  - "3"
  - "4"
  "y":
  - −2
  - −1
  - "0"
  - "1"
  - "2"
  solve: "0"
caption: For [[dy|dx]] = y − 2, slope equals 0 along the equilibrium line y = 2.
```

![A table of the inputs y and the outputs dy/dx = y − 2: 0 gives −2, 1 gives −1, 2 gives 0, 3 gives 1 and 4 gives 2.](./assets/diagrams/slope-fields-and-separable-differential-equations-picture-1.svg)

## Why it works

Dynamic systems in physics, biology, chemistry, and finance start as local rate laws rather than closed-form formulas. A finite slope field can suggest equilibrium stability and long-term behavior visually (while establishing a limit or equilibrium rigorously requires checking the equation itself), and separation of variables turns proportional rate laws into exact forecasts.

## The rule

Separable ODE: [[dy|dx]] = f(x) h(y) ⇒ ∫ [[1|h(y)]] dy = ∫ f(x) dx + C on intervals where h(y) ≠ 0, plus constant equilibrium solutions y = c where the original rate is defined and f(x) h(c) = 0 throughout the interval (roots of h(c) = 0, or any constant c if f is identically 0); where uniqueness fails at h(c) = 0, solutions can also join that equilibrium to a nonzero-factor branch (as y = 0 for x ≤ 0 and y = x²/4 for x > 0 does at x = 0 for y' = √{|y|}). Exponential law: [[dy|dt]] = ky with y(t₀) = y₀ ⇒ y(t) = y₀ e^{k(t − t₀)} (y₀ e^{kt} when t₀ = 0). Newton's Law of Cooling (where T_{env} is the constant temperature of the surroundings): [[dT|dt]] = −k(T − T_{env}) with T(t₀) = T₀ ⇒ T(t) = T_{env} + (T₀ − T_{env}) e^{−k(t − t₀)} (T_{env} + (T₀ − T_{env}) e^{−kt} when t₀ = 0).

## How to do it

1. To verify a candidate solution, differentiate it and check both sides of the ODE plus any initial condition.
2. Check whether [[dy|dx]] factors as f(x) h(y); record all constant equilibrium solutions y = c where the original rate is defined and f(x) h(c) = 0 throughout the interval (roots of h(c) = 0, or every constant c if f is identically 0).
3. On intervals where h(y) ≠ 0, move every y-factor with dy and every x-factor with dx, integrate both sides, and place + C immediately on the x-side.
4. Apply (x₀, y₀) to find the constant and match the correct sign branch when solving for y.

## Worked example

```quarry-example
id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/example
title: Separable initial value problem with negative initial value
q: Solve the initial value problem [[dy|dx]] = 2xy with y(0) = −3, state the equilibrium solution, and verify your answer by substitution.
steps:
- do: Note y(x) = 0 makes both sides 0, so y = 0 is the constant equilibrium solution. Because y(0) = −3 ≠ 0 and any differentiable solution is continuous, y(x) stays nonzero on an interval around x = 0, permitting division by y there (and the final substitution check confirms y(x) = −3e^{x²} satisfies the differential equation on all of ℝ).
  because: Testing h(y) = 0 before dividing keeps every constant solution accounted for, and continuity of y near x = 0 keeps y(x) nonzero on an interval around x = 0 where dividing by y is valid.
- do: 'Separate variables: [[1|y]] dy = 2x dx, and integrate both sides to get ln|y| = x² + C₁.'
  because: On an interval where y(x) ≠ 0, the Chain Rule gives [[d|dx]] ln|y(x)| = [[y'(x)|y(x)]] = 2x, so integrating both sides with respect to x gives ln|y| = x² + C₁ (matching the separated indefinite integrals ∫ [[1|y]] dy = ln|y| + C_{left} on an interval where y ≠ 0 and ∫ 2x dx = x² + C_{right}, with C₁ = C_{right} − C_{left}).
- do: 'Exponentiate: |y| = e^{x² + C₁} = e^{C₁} e^{x²}, so y = A e^{x²} where A = ±e^{C₁}.'
  because: Because e^{x² + C₁} > 0, |y(x)| is never 0 on the interval, and a continuous solution cannot switch between + and − without crossing 0. Therefore one fixed sign holds throughout the interval, so one nonzero constant A = ±e^{C₁} represents whichever sign branch applies.
- do: 'Substitute x = 0, y = −3: −3 = A e^{0} = A, giving particular solution y(x) = −3e^{x²}.'
  because: The negative starting value selects the negative branch A = −3.
a: 'Particular solution: y(x) = −3e^{x²}; equilibrium solution: y = 0.'
check: For the particular solution, differentiating gives [[dy|dx]] = −3e^{x²} · 2x = 2x(−3e^{x²}) = 2xy, and y(0) = −3e^{0} = −3. For the equilibrium y = 0, both y' and 2xy are identically 0; for any constant y = c, requiring 2xc = 0 throughout the interval forces c = 0, so y = 0 is the only equilibrium solution.
```

## The trap

Choosing the positive square root y = √{x² + 16} when solving y² = x² + C with negative initial value y(0) = −4; the sign of a square-root branch comes from the sign of the expression before squaring evaluated at the initial point (here y(0) = −4 < 0, selecting y = −√{x² + 16}), whereas if the expression starts at 0, its sign alone cannot select a branch.

## Other ways to see it

```quarry-ways
- label: Verifying solutions and reading slope fields qualitatively
  text: 'To check whether y(x) solves an ODE, differentiate y(x) and plug y and [[dy|dx]] into both sides to confirm an identity. To match or sketch a slope field, evaluate [[dy|dx]] at test points (x, y): identical slopes across every horizontal row on a finite grid suggest [[dy|dx]] depends only on y, and identical slopes down every vertical column suggest dependence only on x (verify from the equation itself, because a finite sample can hide variation, as y'' = y + sin(πx) does at integer x). Horizontal zero-slope lines where substituting y = c and y'' = 0 satisfies the ODE throughout the interval mark constant equilibrium solutions.'
- label: Separating variables and solving initial value problems
  text: When [[dy|dx]] factors as f(x) h(y), first record constant equilibrium solutions y = c where the original rate is defined and f(x) h(c) = 0 throughout the interval (roots of h(c) = 0, or any constant c when f is identically 0). Then, on intervals where h(y) ≠ 0, rewrite as [[1|h(y)]] dy = f(x) dx, integrate both sides, insert + C immediately on the x-side, and use y(x₀) = y₀ to determine the constant and sign branch (keeping in mind that where uniqueness fails at h(c) = 0, solutions can also join that equilibrium to a nonzero-factor branch, as y = 0 for x ≤ 0 and y = x²/4 for x > 0 does at x = 0 for y' = √{|y|}).
  visual:
    kind: machine
    params:
      input: '[[dy|dx]] = 2xy, y(0) = −3'
      rule: ∫ [[1|y]] dy = ∫ 2x dx + C
      output: y = −3e^{x²}
    caption: For y ≠ 0, separating variables, integrating with + C, and applying y(0) = −3 isolates one curve.
- label: Exponential growth, decay, and Newton's Law of Cooling
  text: When rate of change is proportional to current amount ([[dy|dt]] = ky) with y(t₀) = y₀, separation yields y(t) = y₀ e^{k(t − t₀)} (simplifying to y₀ e^{kt} when t₀ = 0). For any nonzero amount, doubling time (for growth k > 0) and half-life (for decay [[dy|dt]] = −ky with k > 0) both equal [[ln 2|k]] (a zero amount stays at 0). In Newton's Law of Cooling ([[dT|dt]] = −k(T − T_{env})) with T(t₀) = T₀, separation gives T(t) = T_{env} + (T₀ − T_{env}) e^{−k(t − t₀)} (or T_{env} + (T₀ − T_{env}) e^{−kt} when t₀ = 0); the temperature gap T − T_{env} decays exponentially toward 0 when k > 0 (with k = 0 the gap stays constant, and with k < 0 a nonzero gap grows in magnitude).
  visual:
    kind: graph
    params:
      fn: exp
      base: 0.5
      a: 4
      k: 1
      xr:
      - 0
      - 4
      yr:
      - 0
      - 6
      hlines:
      - 1
      points:
      - - 0
        - 5
        - start 5
      - - 1
        - 3
        - half gap
      - - 2
        - 2
        - quarter gap
    caption: Cooling T(t) = 1 + 4([[1|2]])^{t} halves its gap to equilibrium y = 1 every step.
```

## Ways to say and write it

```quarry-forms
words: factor into x-part times y-part, separate dy from dx, integrate with plus C right away, and fit the starting point
sentence: Slope fields show the geometry of a differential equation, and on intervals where h(y) ≠ 0, separation of variables turns a product rate law into an integral relation (which may lack elementary antiderivatives or define y only implicitly).
math:
- '[[1|h(y)]] dy = f(x) dx (where h(y) ≠ 0; check constant equilibria f(x) h(c) = 0 and possible branch-to-equilibrium joins where h(y) = 0)'
- y(t) = y₀ e^{k(t − t₀)} (y₀ e^{kt} when t₀ = 0)
- T(t) = T_{env} + (T₀ − T_{env}) e^{−k(t − t₀)} (T_{env} + (T₀ − T_{env}) e^{−kt} when t₀ = 0)
analogy: Following compass bearings across a field from one chosen starting post.
```

## Strategy

```quarry-strategy
title: Approaching a first-order differential equation
steps:
- Check whether the problem asks to verify, read a slope field, or solve algebraically.
- 'Before dividing by h(y), write down constant equilibrium solutions y = c where the original rate is defined and f(x) h(c) = 0 throughout the interval (roots of h(c) = 0, or any constant c if f is identically 0). Where uniqueness fails at h(c) = 0, test piecewise joins across y = c (either joining a nonconstant branch to the equilibrium y = c or joining two nonconstant branches across y = c) with three checks: (1) the pieces meet at the same value, (2) their left and right slopes agree at the join, and (3) the joined function satisfies the original equation there. For example, for y'' = √{|y|}, joining y = 0 (x ≤ 0) to y = x²/4 (x > 0) at x = 0 meets at 0 = 0²/4, has matching left and right slopes 0 and lim_{h → 0⁺} (h²/4)/h = 0, and satisfies y''(0) = 0 = √{|y(0)|} (with y'' = √{|y|} on both sides). Likewise, for y'' = 3|y|^{2/3}, joining the negative and positive branches of y = x³ across y = 0 meets at 0, has matching one-sided slopes lim_{h → 0} (h³ − 0)/h = 0, and satisfies y''(0) = 0 = 3|y(0)|^{2/3} (with y'' = 3x² = 3|x³|^{2/3} for x ≠ 0).'
- On an interval where h(y) ≠ 0, separate, integrate with + C right away, apply the initial value, and verify by differentiating.
flow:
- ask: Does [[dy|dx]] factor cleanly into a product f(x) h(y)?
  "yes": Record constant equilibria where the rate is defined and f(x) h(c) = 0 across the interval; on intervals where h(y) ≠ 0, separate [[1|h(y)]] dy = f(x) dx, integrate both sides with + C, and apply (x₀, y₀). Whenever a solution crosses or meets a root h(c) = 0 (either joining a nonzero-factor branch to a constant equilibrium y = c, or joining two nonconstant branches across y = c, especially if h'(c) fails to exist or be continuous at h(c) = 0), test the join by matching both sides' values (continuity) and one-sided derivatives at the joining point and verifying the original ODE holds there (for example, y = 0 for x ≤ 0 with y = x²/4 for x > 0 on y' = √{|y|} at x = 0, or two nonconstant branches forming y = x³ across y(0) = 0 on y' = 3|y|^{2/3}).
  "no": Do not separate directly in (x, y); analyze solutions with a slope field, verify given candidate functions by direct substitution, or try a change of variables (such as u = x + y for y' = x + y).
```

## Common mistakes

```quarry-counter
- wrong: Every first-order differential equation can be solved by separation of variables.
  why: In a product f(x) h(y), the ratio of rates at two fixed x-values equals [[f(x₁)|f(x₂)]], which stays constant in y wherever defined. For x² + y² at x = 1 and x = 2, the ratio [[1 + y²|4 + y²]] changes from [[1|4]] at y = 0 to [[2|5]] at y = 1, proving x² + y² (and similarly x + y) cannot factor into f(x) h(y).
  right: Only equations factorable as [[dy|dx]] = f(x) h(y) are directly separable in (x, y); to rule out a product, check whether the ratio of rates at two fixed x-values varies with y (though a change of variables such as u = x + y can convert y' = x + y into the separable equation u' = 1 + u).
- wrong: Adding a constant C to any solution of [[dy|dx]] = y produces another solution.
  why: If y = e^{x}, then y + 5 has derivative e^{x} ≠ e^{x} + 5.
  right: Here the arbitrary constant multiplies the solution (y = A e^{x}) rather than adding to it.
```

## Tips

- In slope-field matching questions, test three reference sets: along the x-axis (y = 0), along the y-axis (x = 0), and along y = x.
- For an initial value problem, you may substitute (x₀, y₀) to find C right after integrating, before solving algebraically for y.

## Reminders

```quarry-remind
- skill: Integration by u-substitution
  text: Separating growth laws integrates [[1|y]] into ln|y|, while separating Newton's Law of Cooling integrates [[1|T − T_{env}]] into ln|T − T_{env}| (which has the form ln|y| when y represents the temperature difference T − T_{env}).
- skill: Natural logarithms and exponential rules
  text: Exponentiating ln|y| = kt + C₁ gives |y| = e^{C₁} e^{kt}, turning the additive constant into a multiplicative factor A = ±e^{C₁} in y = A e^{kt} (with y = T − T_{env} in cooling models).
```

## Practice ladder

```quarry-ladder
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/ladder/rung-1-verify-solution
  title: 'Rung 1: verifying a particular solution'
  q: Verify whether y(x) = 4e^{−2x} + 3 solves [[dy|dx]] = −2(y − 3) with y(0) = 7.
  steps:
  - do: 'Differentiate y(x): [[dy|dx]] = −8e^{−2x}.'
    because: The derivative of the constant 3 is 0 and the Chain Rule brings down −2.
  - do: Compute right side −2(y − 3) = −2(4e^{−2x} + 3 − 3) = −8e^{−2x}, and check y(0) = 4(1) + 3 = 7.
    because: Both sides equal −8e^{−2x} identically and the initial condition holds.
  a: Yes, y(x) = 4e^{−2x} + 3 satisfies both the ODE and y(0) = 7.
  check: Direct substitution confirms y'(x) = −8e^{−2x} = −2(4e^{−2x}) = −2(y − 3) for all x and y(0) = 4e^{0} + 3 = 7.
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/ladder/rung-2-separable-ivp
  title: 'Rung 2: solving a separable initial value problem'
  q: Solve [[dy|dx]] = 3x² y with y(0) = 2.
  steps:
  - do: Identify the constant equilibrium y = 0 (where 3x² y = 0). Because y(0) = 2 ≠ 0, divide by y on an interval around x = 0 to get [[1|y]] dy = 3x² dx, integrate to ln|y| = x³ + C₁, and exponentiate to y = A e^{x³} (A = ±e^{C₁}).
    because: Recording y = 0 preserves the equilibrium, and y(0) = 2 keeps y ≠ 0 near x = 0 so division by y is valid. Integrating both sides for y ≠ 0 gives ∫ [[1|y]] dy = ln|y| + C_{left} (since ln|y| is an antiderivative of 1/y for y ≠ 0) and ∫ 3x² dx = x³ + C_{right} (since x³ is an antiderivative of 3x²); combining the two arbitrary constants into one constant C₁ = C_{right} − C_{left} yields ln|y| = x³ + C₁, and exponentiating |y| = e^{C₁} e^{x³} gives y = A e^{x³}.
  - do: 'Substitute y(0) = 2: 2 = A e^{0} gives A = 2, so y(x) = 2e^{x³}.'
    because: Evaluating y(x) = A e^{x³} at x = 0 gives e^{0} = 1, so y(0) = A · 1 = A; therefore A equals y(0) = 2, and the positive initial value y(0) = 2 > 0 selects the positive branch A = +e^{C₁} = 2 from A = ±e^{C₁}.
  a: y(x) = 2e^{x³}.
  check: '[[dy|dx]] = 2e^{x³} · 3x² = 3x² y and y(0) = 2.'
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/ladder/rung-3-half-life-decay
  title: 'Rung 3: radioactive half-life from exponential decay'
  q: A radioactive isotope decays according to [[dM|dt]] = −kM from 60 mg to 15 mg in 12 days. Find its half-life.
  steps:
  - do: 'Write M(t) = 60e^{−kt} and plug in M(12) = 15: 15 = 60e^{−12k}, so e^{−12k} = [[1|4]] = ([[1|2]])².'
    because: Dividing remaining mass by starting mass isolates the exponential decay factor.
  - do: Since two half-lives drop the sample to [[1|4]] in 12 days, one half-life equals [[12|2]] = 6 days.
    because: Equivalently, k = [[ln 4|12]] = [[ln 2|6]], giving half-life [[ln 2|k]] = 6 days.
  a: "6 days."
  check: "60 mg → 30 mg at day 6 → 15 mg at day 12."
```

## Flash cards

```quarry-flash
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/flash/differential-equation
  q: differential equation
  a: An equation relating an unknown function y(x) to one or more of its derivatives, such as [[dy|dx]] = 2xy.
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/flash/slope-field
  q: slope field
  a: A grid of short tangent segments across the plane where each dash at (x, y) has slope equal to [[dy|dx]].
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/flash/equilibrium-solution
  q: equilibrium solution
  a: A constant function y(x) = c that satisfies the ODE throughout the interval when y = c and y' = 0 are substituted, forming a horizontal line of zero-slope dashes in a slope field.
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/flash/separable-equation
  q: separable equation
  a: A first-order ODE writable as [[dy|dx]] = f(x) h(y), separated into [[1|h(y)]] dy = f(x) dx on intervals where h(y) ≠ 0, while checking constant equilibria y = c where the original rate is defined and f(x) h(c) = 0 throughout the interval (and noting that where uniqueness fails at h(c) = 0, solutions can also join nonzero-factor branches to that equilibrium).
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/flash/initial-value-problem
  q: initial value problem
  a: A differential equation paired with conditions specified at one initial point, such as y(x₀) = y₀ for a first-order ODE (an initial value problem can have zero, one, or multiple solutions, though standard well-behaved cases select one curve).
- id: calculus-1/differential-equations-intro/slope-fields-and-separable-differential-equations/flash/exponential-growth-and-decay
  q: exponential growth and decay
  a: A proportional rate law [[dy|dt]] = ky with y(t₀) = y₀ solving to y(t) = y₀ e^{k(t − t₀)} (or y₀ e^{kt} when t₀ = 0). For y₀ > 0, k > 0 gives exponential growth and k < 0 gives decay; when signed y₀ ≠ 0 is allowed, growth and decay describe the magnitude |y(t)|.
```
