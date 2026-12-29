---
id: "08c579a0-99bd-57aa-8705-b2c9a1818e9c"
slug: applied-optimization-problems
title: Applied optimization problems
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/applications-of-derivatives/applied-optimization-problems
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Applied optimization problems

## In plain words

Stretch a fixed length of fence into a rectangle: making the yard wider forces it to be shorter, creating a tradeoff between gaining area in one direction and losing area in the other until the two effects balance at the largest possible area. Applied optimization uses derivatives to solve this kind of tradeoff under real-world limits, such as maximizing fenced area, maximizing box volume, or minimizing material cost. In the class of problems taught in this lesson, an **objective function** (what you want to maximize or minimize) is paired with an equality constraint (such as fixed fencing or volume) that eliminates one variable and reduces the problem to finding a global extremum of a one-variable function on its feasible domain.

## Picture

```quarry-visual
kind: area
params:
  rows:
  - w
  cols:
  - L = 120 − 2w
  cells:
  - - A(w) = 120w − 2w²
caption: Substituting L = 120 − 2w turns the 3-sided fenced pen into the single-variable area A(w) = 120w − 2w².
```

![Substituting L = 120 − 2w turns the 3-sided fenced pen into the single-variable area A(w) = 120w − 2w².](./assets/diagrams/applied-optimization-problems-picture-1.svg)

## Why it works

When a differentiable objective attains a global extremum on a feasible interval, it must do so either at an included boundary point or at an interior critical point where Q'(c) = 0; for a non-smooth objective, an interior point where Q' is undefined is also a candidate. Because a smooth objective on a non-closed domain can fail to attain a global optimum at all (for example, Q(x) = x on (0, ∞) takes values arbitrarily close to 0 while every allowed value stays positive, so it has no global minimum), verifying global behavior across the entire feasible domain is essential.

## The rule

Optimization method: (1) write the objective Q, (2) write the constraint linking variables, (3) reduce Q to one variable on its feasible domain, (4) find all critical numbers of Q (interior points of the feasible domain where Q' is 0 or undefined), (5) verify global optimality across the feasible domain: on a closed interval [a, b] where Q is continuous, compare Q at all interior critical numbers and both endpoints; on a single open or half-open interval where Q is continuous, confirm a unique global minimum using either the global sign pattern (Q'(x) < 0 to the left of c and Q'(x) > 0 to the right of c) or Q'(c) = 0 with Q''(x) > 0 throughout the interior (with reversed signs for a unique global maximum), because a derivative test at a single point c alone classifies only a local extremum.

## How to do it

1. Draw a diagram and assign letters to every variable measurement.
2. Write the objective formula to maximize or minimize and the constraint equation that restricts which variable combinations are feasible (such as a fixed budget, perimeter, or volume, or a curve equation like y = √{x}).
3. Solve the constraint for one variable and substitute into the objective so only one independent variable remains.
4. State the physical domain (lengths and areas must stay nonnegative).
5. Differentiate Q(x), solve Q'(x) = 0 for stationary points in the feasible domain, separately list any feasible interior inputs where Q'(x) does not exist, verify the global maximum or minimum, and answer the exact question asked with units.

## Worked example

```quarry-example
id: calculus-1/applications-of-derivatives/applied-optimization-problems/example
title: Maximum fenced pasture beside a river
q: A farmer has 120 m of fencing to enclose a rectangular pasture beside a straight river, needing no fence along the river. Find the dimensions that maximize the enclosed area.
steps:
- do: 'Let w be the two sides perpendicular to the river and L be the side parallel to it. Constraint: 2w + L = 120, so L = 120 − 2w. Enclosing a positive-area pasture requires 0 < w < 60, and we extend A(w) continuously to the closed interval [0, 60] for comparison.'
  because: Both w > 0 and L = 120 − 2w > 0 give 0 < w < 60; including the degenerate zero-area endpoints w = 0 and w = 60 lets us apply the closed-interval method, and the maximizing dimensions will be strictly positive.
- do: 'Write area as a one-variable objective: A(w) = w(120 − 2w) = 120w − 2w².'
  because: Area equals width times length.
- do: Differentiate and solve A'(w) = 120 − 4w = 0, giving w = 30 m and L = 120 − 60 = 60 m.
  because: Because A(w) is differentiable on (0, 60), any interior maximum must have A'(w) = 0; solving 120 − 4w = 0 identifies w = 30 as the lone interior candidate.
- do: 'Verify global maximum: A''''(w) = −4 < 0 everywhere (and A(0) = A(60) = 0 < A(30) = 1800 m²).'
  because: Negative second derivative confirms w = 30 yields the absolute maximum area.
a: Width 30 m by length 60 m (maximum area 1800 m²).
check: Completing the square gives A(w) = 1800 − 2(w − 30)² ≤ 1800 for all w in [0, 60], with equality only at w = 30 m, verifying the unique global maximum of 1800 m² (illustrated by w = 29 and w = 31 both giving 1798 m²).
```

## The trap

Differentiating the constraint equation instead of the objective function, or forgetting to verify whether a critical point gives a maximum or a minimum.

## Other ways to see it

```quarry-ways
- label: Reading the optimization curve
  text: When fencing 120 m along three sides of a rectangle, the area A(w) = 120w − 2w² forms a downward parabola over [0, 60]. Its single peak occurs right where A'(w) = 0, midway between the zero-area extremes w = 0 and w = 60.
  visual:
    kind: graph
    params:
      fn: square
      a: -2
      h: 3
      k: 18
      xr:
      - 0
      - 6
      yr:
      - 0
      - 20
      marks:
      - vertex
      points:
      - - 3
        - 18
        - max (3, 18)
    caption: With x = w/10 (tens of meters) and y = A/100 (hundreds of square meters), the plotted curve y = A(10x)/100 = 12x − 2x² peaks at (3, 18), representing w = 30 m and A = 1800 m².
- label: Feasible domain bounds shape the optimum
  text: Physical constraints restrict the domain of the objective function, such as cutting squares of side x from a 12-by-12 sheet requiring 0 ≤ x ≤ 6. Writing that interval down before differentiating prevents accepting impossible negative lengths or missing an optimum that sits at an endpoint.
```

## Ways to say and write it

```quarry-forms
words: reduce the objective to one variable using the constraint, check all feasible candidates (stationary points where Q prime equals zero, interior points where Q prime is undefined, and included boundary points), and verify global optimality
sentence: Some constrained optimization problems can be reduced to finding global extrema of a one-variable objective on its feasible domain.
math:
- Q'(c) = 0
- Q'(c) = 0 and Q''(c) < 0 ⇒ local max
- Q'(c) = 0 and Q''(c) > 0 ⇒ local min
analogy: Adjusting a fixed-perimeter rectangular garden by signed changes Δw and ΔL (where widening Δw > 0 forces shortening ΔL < 0) changes its area by the exact amount ΔA = L · Δw + w · ΔL + Δw · ΔL; the corner term Δw · ΔL vanishes at first order, so peak area occurs where dA = L · dw + w · dL = 0, meaning L · dw = −w · dL (the area gained from widening balances the area lost from shortening).
```

## Strategy

```quarry-strategy
title: Solving a single-variable optimization problem
steps:
- Separate the objective (maximize/minimize) from the constraint (given fixed number).
- Express the objective in one variable and record the feasible interval.
- Find all interior critical numbers (both where Q'(x) = 0 and where Q'(x) is undefined, as at x = 0 for |x|) along with any feasible endpoints, verify global optimality across the domain, and compute all requested dimensions.
flow:
- ask: Is the feasible domain a closed interval [a, b]?
  "yes": If Q is continuous on [a, b], evaluate Q at endpoints a and b and at every critical number inside (a, b). If Q has discontinuities in [a, b], also check every interior critical number, endpoints a and b, and any included discontinuity points, then compare those candidate values against the one-sided limiting behavior on each continuous piece.
  "no": Check all interior critical numbers, any included endpoints (such as x = 0 on [0, ∞)), and boundary or limiting behavior (such as x → ∞), then compare candidate values or prove a global sign pattern or bound across the domain.
```

## Common mistakes

```quarry-counter
- wrong: After finding x = 2 from V'(x) = 0, stop without checking endpoints or concavity.
  why: A zero derivative could be a local minimum or flat inflection point, or an endpoint could beat it.
  right: Always confirm global optimality with the closed-interval test, a global sign/second-derivative check, or a sharp algebraic bound attained at the candidate.
```

## Tips

- To minimize distance, minimize squared distance D = (Δx)² + (Δy)² to remove the outer square root (though a coordinate formula itself, such as y = √{x}, can leave an inner square root inside D).
- Reread the question at the very end to make sure you report what was asked (dimensions, value of x, or maximum area).

## Reminders

```quarry-remind
- skill: Extrema, MVT, and concavity
  text: For a continuous function on a closed interval [a, b], absolute extrema occur at interior critical numbers or the endpoints a and b; first-derivative sign changes and concavity classify local turning points.
- skill: Pythagorean, area, and volume formulas
  text: Use the fixed constraint equation to eliminate a second variable before differentiating.
```

## Practice ladder

```quarry-ladder
- id: calculus-1/applications-of-derivatives/applied-optimization-problems/ladder/rung-1-minimum-sum-fixed-product
  title: 'Rung 1: minimizing a sum with a fixed product'
  q: Find two positive numbers x and y whose product is 100 and whose sum S = x + y is as small as possible.
  steps:
  - do: Solve xy = 100 for y = [[100|x]] (x > 0) and substitute into S(x) = x + 100x^{−1}.
    because: This eliminates y and puts S in terms of one positive variable x.
  - do: Set S'(x) = 1 − [[100|x²]] = 0 to get x² = 100, so x = 10 (since x > 0) and y = 10; verify S''(x) = [[200|x³]] > 0 for all x > 0.
    because: S'' > 0 across the whole open domain (0, ∞) confirms a global minimum of S = 20.
  a: x = 10 and y = 10 (minimum sum 20).
  check: For all x > 0, S(x) − 20 = x + [[100|x]] − 20 = [[(x − 10)²|x]] ≥ 0, with equality only at x = 10 (giving y = 10), verifying the unique global minimum sum of 20 (illustrated by x = 5, y = 20 giving 25 and x = 8, y = 12.5 giving 20.5).
- id: calculus-1/applications-of-derivatives/applied-optimization-problems/ladder/rung-2-open-top-box
  title: 'Rung 2: maximum volume of an open-top box'
  q: Equal x-by-x squares are cut from the four corners of a 12 in by 12 in sheet of cardboard, and the flaps are folded up. Find x that maximizes the box's volume.
  steps:
  - do: Base is (12 − 2x) by (12 − 2x) and height is x, giving V(x) = x(12 − 2x)² = 4x³ − 48x² + 144x for 0 < x < 6, extended to [0, 6] for the closed-interval check.
    because: A box with positive volume needs x > 0 and 12 − 2x > 0, so 0 < x < 6; extending the continuous formula V(x) to the degenerate zero-volume endpoints x = 0 and x = 6 allows evaluating all candidates on [0, 6] to confirm the interior maximum.
  - do: Solve V'(x) = 12x² − 96x + 144 = 12(x − 2)(x − 6) = 0, giving x = 2 in (and endpoint x = 6).
    because: 'Because V(x) is a polynomial, it is continuous on [0, 6], so by the Extreme Value Theorem a global maximum is attained; x = 2 is the only interior critical number in (0, 6), leaving x = 0, 2, 6 as the complete candidate list: V(0) = 0, V(2) = 2(8)² = 128 in³, V(6) = 0, confirming x = 2 gives the global maximum.'
  a: x = 2 in (maximum volume 128 in³).
  check: For all x in [0, 6], 128 − V(x) = 128 − (4x³ − 48x² + 144x) = 4(x − 2)²(8 − x) ≥ 0, with equality only at x = 2, verifying the unique global maximum of 128 in³ (illustrated by V(1) = 100 in³ and V(3) = 108 in³).
- id: calculus-1/applications-of-derivatives/applied-optimization-problems/ladder/rung-3-closest-point-on-curve
  title: 'Rung 3: closest point on y = √x to (4, 0)'
  q: Find the point on the curve y = √{x} that is closest to the point (4, 0).
  steps:
  - do: Minimize squared distance D(x) = (x − 4)² + (√{x} − 0)² = x² − 8x + 16 + x = x² − 7x + 16 for x ≥ 0.
    because: Because √{D} is strictly increasing, minimizing D(x) avoids square-root derivatives and hits the exact same x.
  - do: Set D'(x) = 2x − 7 = 0 to get x = [[7|2]] and y = √{[[7|2]]}; note D''(x) = 2 > 0 everywhere.
    because: Constant positive second derivative proves x = [[7|2]] is the unique global minimizer (minimizing input), giving minimum squared distance [[15|4]] and minimum distance [[√{15}|2]].
  a: ([[7|2]], √{[[7|2]]}) (minimum distance [[√{15}|2]])
  check: Completing the square gives D(x) = (x − [[7|2]])² + [[15|4]] ≥ [[15|4]] for all x ≥ 0, with equality only at x = [[7|2]], verifying the closest point ([[7|2]], √{[[7|2]]}) and minimum distance √{[[15|4]]} = [[√{15}|2]] (illustrated by D(3) = D(4) = 4 > [[15|4]]).
```

## Flash cards

```quarry-flash
- id: calculus-1/applications-of-derivatives/applied-optimization-problems/flash/objective-function
  q: objective function
  a: The formula representing the quantity (such as area, volume, cost, or distance) to be maximized or minimized; it may depend on one or more variables before constraints reduce it to a single variable.
- id: calculus-1/applications-of-derivatives/applied-optimization-problems/flash/minimize-distance-trick
  q: Why can you minimize squared distance D(x) instead of √{D(x)} in closest-point problems?
  a: Because square root is strictly increasing for nonnegative inputs, so D(x) and √{D(x)} have the exact same set of minimizing inputs (whether unique or tied, as for closest points on y = x² to (0, 1) at x = ±[[1|√{2}]]).
- id: calculus-1/applications-of-derivatives/applied-optimization-problems/flash/open-domain-global-check
  q: If Q has a single critical point c on (0, ∞) and Q''(x) > 0 for all x > 0, what do you know about c?
  a: c is the unique global (absolute) minimizer of Q on (0, ∞), so Q(c) is the global minimum.
```
