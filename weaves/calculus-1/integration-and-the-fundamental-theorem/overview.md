---
id: "0d3b5ca7-a453-5c92-9492-7900297e1caf"
slug: overview
title: Integration and the Fundamental Theorem
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/integration-and-the-fundamental-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - antiderivatives-and-riemann-sums
  - the-fundamental-theorem-of-calculus
  - integration-by-u-substitution
  - area-between-curves-and-volumes-by-slicing
---

# Integration and the Fundamental Theorem

## The story

Differentiation takes a total and reports how fast it changes at every instant. Integration runs that process in reverse: starting from a rate of flow, speed, or cross-sectional area, you rebuild the total accumulation across an interval. This unit builds antiderivatives and Riemann sums, connects them through both parts of the Fundamental Theorem of Calculus, reverses the Chain Rule with u-substitution, and measures areas between curves and volumes by slicing.

## In picture-book words

```quarry-eli5
text: |-
  Imagine filling a water tank while turning the faucet handle smoothly so the flow rate changes every second. You cannot multiply one speed by the whole minute. Instead, slice the minute into narrow strips where the flow barely shifts, multiply each strip's height by its tiny width, and stack all those rectangles together.

  As the slices shrink toward zero width, their total converges to the exact definite integral. The Fundamental Theorem of Calculus proves you rarely need to sum infinitely many strips by hand: any antiderivative computes that net signed area in one subtraction.
visual:
  kind: area
  params:
    rows:
    - f(x)
    cols:
    - Δx₁
    - Δx₂
    cells:
    - - f(x₁) · Δx₁
      - f(x₂) · Δx₂
  caption: Each thin strip multiplies height f(x) by width Δx; adding strips estimates total accumulation.
```

## The plan

```quarry-plan
know:
- An indefinite integral ∫ f(x) dx = F(x) + C names the full family of antiderivatives whose derivative equals f(x).
- Left, right, midpoint, and trapezoidal sums estimate ∫_{a}^{b} f(x) dx from a formula (and left, right, trapezoidal, or midpoint sums when matching table entries are given), and for an integrable function (such as f continuous on [a, b]), their limit as n → ∞ defines exact net signed area.
- 'FTC Part 1 differentiates an accumulation integral: when f is integrable on a common interval containing a and all values of g(u) for u near x (with g(x) interior to that interval and f continuous at g(x)) and g is differentiable at x, [[d|dx]] ∫_{a}^{g(x)} f(t) dt = f(g(x)) g''(x); FTC Part 2 evaluates ∫_{a}^{b} f(x) dx = F(b) − F(a) when f is continuous on [a, b] and F'' = f.'
- Net change integrates an integrable (for instance continuous) rate ∫_{a}^{b} F'(t) dt = F(b) − F(a); total distance integrates speed ∫_{a}^{b} |v(t)| dt; average value of an integrable f on [a, b] (with b > a) divides ∫_{a}^{b} f(x) dx by (b − a).
- u-substitution reverses the Chain Rule; area integrates (top − bottom) dx or (right − left) dy; slicing volume integrates cross-sectional area A(x) dx.
rebuild:
- Verify every indefinite integral by differentiating your answer back to the original integrand.
- Convert x-bounds directly to u-bounds on definite u-substitutions instead of switching back to x.
- Draw the axis of revolution first and measure outer radius R and inner radius r directly from that axis before squaring.
sheet:
- ∫ x^{n} dx = [[x^{n + 1}|n + 1]] + C (n ≠ −1, on intervals where the powers are defined); ∫ [[1|x]] dx = ln|x| + C on any interval avoiding 0 (with independent constants on x > 0 and x < 0 if both sides of the disconnected domain are included); ∫ e^{x} dx = e^{x} + C.
- 'Trapezoidal Rule: T_{n} = [[Δx|2]](f(x₀) + 2f(x₁) + ... + 2f(x_{n − 1}) + f(x_{n})), with Δx = [[b − a|n]].'
- 'Washer volume about a horizontal axis (when each perpendicular slice forms one uninterrupted radial band [r(x), R(x)]): V = π ∫_{a}^{b} ((R(x))² − (r(x))²) dx.'
devices:
- Signed area below the x-axis counts negative; total distance integrates speed ∫_{a}^{b} |v(t)| dt directly (or splits at the boundaries of constant-sign pieces, including both zeros where v(t) = 0 and jumps where v(t) changes sign).
- In u-substitution, translate every x, dx, and definite bound into u before integrating.
- 'Square outer and inner radii separately: R² − r², never (R − r)².'
```

## Refreshers

```quarry-refresh
id: calculus-1/integration-and-the-fundamental-theorem/refresh/sigma-and-power-algebra
title: Sigma notation and rewriting powers
plain: Sigma notation Σ_{k = 1}^{n} a_{k} offers a compact way to write a Riemann sum of n rectangle areas as the index k steps through every integer from 1 to n. Rewriting roots and reciprocals as rational or negative powers makes the exponent n visible when applying the reverse power rule (for n ≠ −1). Think of sigma as a compact loop and rational powers as putting terms in one uniform format.
why: Without compact sigma notation and fractional/negative exponent rewrites, every Riemann sum or radical antiderivative turns into tedious case-by-case algebra.
steps:
- 'The problem: evaluate Σ_{k = 1}^{4} (2k − 1) and rewrite [[4|√{x}]] − [[3|x²]] as powers of x.'
- Plug k = 1, 2, 3, 4 into 2k − 1 to get terms 1, 3, 5, and 7.
- 'Add the four terms: 1 + 3 + 5 + 7 = 16.'
- Rewrite √{x} as x^{1/2} in the denominator, giving 4x^{−1/2}, and [[1|x²]] as x^{−2}, giving −3x^{−2}.
- 'Check both parts: pairing symmetric sum terms gives (1 + 7) + (3 + 5) = 8 + 8 = 16; for x > 0, exponent laws give 4x^{−1/2} − 3x^{−2} = [[4|x^{1/2}]] − [[3|x²]] = [[4|√{x}]] − [[3|x²]].'
tryit:
- id: calculus-1/integration-and-the-fundamental-theorem/refresh/sigma-and-power-algebra/try/eval-sigma
  q: Evaluate the finite sum Σ_{k = 1}^{3} k².
  a: "1² + 2² + 3² = 1 + 4 + 9 = 14."
- id: calculus-1/integration-and-the-fundamental-theorem/refresh/sigma-and-power-algebra/try/rewrite-powers
  q: Rewrite [[5|x³]] + 2x√{x} as a sum of constant multiples of powers of x.
  a: "5x^{−3} + 2x^{3/2} (for x > 0)."
counter:
- wrong: Rewrite [[1|x² + 1]] as x^{−2} + 1.
  why: Negative exponents do not split across addition in a denominator.
  right: Write (x² + 1)^{−1}; terms in a denominator cannot be broken apart over a plus sign.
tips:
- 'Count how many terms a sigma sum holds before adding: from k = a to k = b there are (b − a + 1) terms.'
- Simplify products like x · √{x} = x^{1 + 1/2} = x^{3/2} before integrating.
visual:
  kind: fntable
  params:
    in: k
    out: "2k − 1"
    x:
    - "1"
    - "2"
    - "3"
    - "4"
    "y":
    - "1"
    - "3"
    - "5"
    - "7"
    eval:
    - "1"
    - "4"
  caption: Stepping index k from 1 to 4 builds the four odd terms whose sigma sum is 16.
```

```quarry-refresh
id: calculus-1/integration-and-the-fundamental-theorem/refresh/chain-rule-and-geometry-areas
title: Chain Rule and basic geometric areas
plain: Many u-substitutions run a Chain Rule derivative in reverse, so spotting an inner expression g(x) alongside a constant multiple of g'(x) helps identify a useful substitution (though some substitutions also rewrite leftover factors in terms of u without an explicit g'(x) factor). Geometric area formulas for triangles, trapezoids, and circles also provide fast sanity checks for definite integrals and give the cross-sectional area formulas needed for slicing volumes.
why: Spotting an inner derivative immediately tells you which u-substitution works, and knowing elementary area formulas lets you write the slice integrand A(x) directly from a sketch.
steps:
- 'The problem: differentiate (x² + 5)^{4} and compute the area of a trapezoid with parallel heights 3 and 7 and width 4.'
- Identify outer rule u^{4} (derivative 4u³) and inner rule u = x² + 5 (derivative 2x).
- 'Multiply outer derivative by inner derivative: 4(x² + 5)³ · 2x = 8x(x² + 5)³.'
- 'Average the two parallel heights of the trapezoid and multiply by width: [[3 + 7|2]] · 4 = 5 · 4 = 20.'
- 'Check both parts: expanding (x² + 5)^{4} = x^{8} + 20x^{6} + 150x^{4} + 500x² + 625 and differentiating term by term gives 8x^{7} + 120x^{5} + 600x³ + 1000x = 8x(x² + 5)³; for the trapezoid, placing a second congruent copy upside down forms a parallelogram with base 3 + 7 = 10 and perpendicular height 4, giving area 10 × 4 = 40, so one trapezoid has area [[40|2]] = 20.'
tryit:
- id: calculus-1/integration-and-the-fundamental-theorem/refresh/chain-rule-and-geometry-areas/try/chain-deriv
  q: Differentiate sin(3x² + 1) using the Chain Rule.
  a: "6x cos(3x² + 1)."
- id: calculus-1/integration-and-the-fundamental-theorem/refresh/chain-rule-and-geometry-areas/try/semicircle-area
  q: Find the area of a semicircle whose diameter is s.
  a: Radius is r = [[s|2]], so area is [[1|2]]π([[s|2]])² = [[π|8]]s².
counter:
- wrong: The area of a semicircle with diameter s is [[π|2]]s².
  why: s is the full diameter, not the radius; plugging diameter into r² inflates the area by a factor of 4.
  right: Halve the diameter first to get r = [[s|2]], giving area [[π|8]]s².
tips:
- When differentiating a composite function, pause to notice what factor popped out from the inner derivative.
- Check whether a slice length s gives a semicircle's diameter or its radius before squaring.
visual:
  kind: compose
  params:
    x: x
    inner: u = x² + 5
    mid: u
    outer: u⁴
    out: (x² + 5)⁴
  caption: Seeing the inner rule u = x² + 5 inside u⁴ prepares you to reverse the Chain Rule.
```

## Vocabulary

```quarry-vocab
- id: calculus-1/integration-and-the-fundamental-theorem/term/antiderivative
  term: antiderivative
  pronunciation: AN-tee-dih-RIV-uh-tiv
  plain: A function F whose derivative equals a given function f on an interval; adding any constant C produces every antiderivative of f on that interval.
  like: Reconstructing an entire family of parallel road profiles from a single grade chart.
  example: F(x) = x³ + C is the general antiderivative of f(x) = 3x² because [[d|dx]](x³ + C) = 3x².
  visual:
    kind: mapping
    params:
      pairs:
      - - x³ + 0
        - "3x²"
      - - x³ + 5
        - "3x²"
      - - x³ − 2
        - "3x²"
      ok: true
    caption: Every vertical shift x³ + C differentiates to the exact same rate 3x².
- id: calculus-1/integration-and-the-fundamental-theorem/term/riemann-sum
  term: Riemann sum
  pronunciation: REE-mahn sum
  plain: A finite sum Σ_{k = 1}^{n} f(x_{k}^{*}) Δx_{k} of signed rectangle areas formed by partitioning [a, b] into n strips of widths Δx_{k} and sampling f once in each strip (reducing to the equal-width case Σ_{k = 1}^{n} f(x_{k}^{*}) Δx when every strip has width Δx = [[b − a|n]]).
  like: Estimating the area of a curved bay by tiling it with narrow rectangular barges.
  example: For f(x) = x² + 1 on [0, 4] with n = 4 midpoints, M_{4} = 1 · (1.25 + 3.25 + 7.25 + 13.25) = 25.
  visual:
    kind: fntable
    params:
      in: k
      out: f(x_{k}^{*}) Δx
      x:
      - "1"
      - "2"
      - "3"
      - "4"
      "y":
      - "1.25"
      - "3.25"
      - "7.25"
      - "13.25"
      eval:
      - "2"
    caption: Four midpoint strip areas for x² + 1 on [0, 4] sum to the Riemann estimate M_{4} = 25.
- id: calculus-1/integration-and-the-fundamental-theorem/term/definite-integral
  term: definite integral
  pronunciation: DEF-ih-nit IN-tih-grul
  plain: The signed net area between y = f(x) and the x-axis on [a, b], defined as the limit of Riemann sums as the widest subinterval shrinks to 0. A function is **integrable** on [a, b] when that Riemann-sum limit exists and yields the same finite number regardless of how subintervals and sample points are chosen (every continuous function on [a, b] is integrable).
  like: A bank balance tally where deposits above the axis add and withdrawals below subtract.
  example: ∫_{0}^{4} (x − 2) dx = 0 because the negative triangle on [0, 2] cancels the equal positive triangle on [2, 4].
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: -2
      xr:
      - 0
      - 4
      yr:
      - -3
      - 3
      points:
      - - 0
        - -2
        - −2
      - - 2
        - 0
        - zero
      - - 4
        - 2
        - "2"
    caption: Equal triangles below and above the x-axis on [0, 4] cancel to net signed area 0.
- id: calculus-1/integration-and-the-fundamental-theorem/term/fundamental-theorem-of-calculus
  term: Fundamental Theorem of Calculus
  pronunciation: fun-duh-MEN-tul THEER-um uv KAL-kyoo-lus
  plain: 'The two-part theorem linking derivatives and integrals: Part 1 differentiates an accumulation integral to recover the integrand, and Part 2 evaluates ∫_{a}^{b} f(x) dx as F(b) − F(a).'
  like: A two-way bridge proving that slope-finding and area-summing undo each other.
  example: Because [[d|dx]]([[x³|3]]) = x², FTC Part 2 gives ∫_{0}^{3} x² dx = [[3³|3]] − 0 = 9.
  visual:
    kind: machine
    params:
      input: f(t) on [a, x]
      rule: ∫ then [[d|dx]]
      output: f(x)
    caption: Differentiating an accumulation integral returns the continuous integrand f(x).
- id: calculus-1/integration-and-the-fundamental-theorem/term/net-change
  term: net change
  pronunciation: net chaynj
  plain: The overall difference F(b) − F(a) of a quantity across [a, b], computed by integrating its integrable (for instance continuous) instantaneous rate F'(t) over that interval.
  like: Comparing your starting and ending mileposts rather than reading your odometer.
  example: Moving −16 m then +7 m yields net displacement −9 m, even though total distance is 23 m.
  visual:
    kind: walk
    params:
      lo: -18
      hi: 4
      start: 0
      moves:
      - -16
      - 7
    caption: Stepping −16 m then +7 m gives net change −9 m while covering 23 m of total distance.
- id: calculus-1/integration-and-the-fundamental-theorem/term/u-substitution
  term: u-substitution
  pronunciation: yoo sub-stih-TOO-shun
  plain: 'An integration method reversing the Chain Rule: when g is continuously differentiable and f is continuous on an interval containing the range of g (with F'' = f), setting u = g(x) and du = g''(x) dx yields ∫ f(g(x)) g''(x) dx = F(g(x)) + C.'
  like: Temporarily relabeling a wrapped box as one item so it moves cleanly across a conveyor belt.
  example: In ∫ 2x(x² + 1)² dx, setting u = x² + 1 and du = 2x dx collapses the integral to ∫ u² du.
  visual:
    kind: compose
    params:
      x: x
      inner: u = x² + 1
      mid: u
      outer: u²
      out: (x² + 1)²
    caption: With u = x² + 1 and du = 2x dx, relabeling the inner rule turns ∫ 2x(x² + 1)² dx into ∫ u² du.
- id: calculus-1/integration-and-the-fundamental-theorem/term/washer-cross-section
  term: washer cross-section
  pronunciation: WOSH-er kros SEK-shun
  plain: A hollow ring slice of area π((R(x))² − (r(x))²) swept by revolving a strip that sits a positive distance r(x) from the rotation axis (a solid disk when r(x) = 0).
  like: A flat metal hardware washer made by punching a smaller disk out of a larger disk.
  example: Rotating the region between y = √{x} and y = x on [0, 1] around y = 0 gives ring area π(x − x²).
  visual:
    kind: vega_lite
    params:
      spec:
        title: Washer cross-section
        data:
          values:
          - x: 0
            "y": 0
        encoding:
          x:
            field: x
            type: quantitative
            title: horizontal coordinate
            scale:
              domain:
              - -3
              - 3
          "y":
            field: "y"
            type: quantitative
            title: vertical coordinate
            scale:
              domain:
              - -3
              - 3
        layer:
        - mark: line
          data:
            values:
            - x: 2
              "y": 0
            - x: 1.93
              "y": 0.52
            - x: 1.73
              "y": 1
            - x: 1.41
              "y": 1.41
            - x: 1
              "y": 1.73
            - x: 0.52
              "y": 1.93
            - x: 0
              "y": 2
            - x: -0.52
              "y": 1.93
            - x: -1
              "y": 1.73
            - x: -1.41
              "y": 1.41
            - x: -1.73
              "y": 1
            - x: -1.93
              "y": 0.52
            - x: -2
              "y": 0
        - mark: line
          data:
            values:
            - x: 1
              "y": 0
            - x: 0.97
              "y": 0.26
            - x: 0.87
              "y": 0.5
            - x: 0.71
              "y": 0.71
            - x: 0.5
              "y": 0.87
            - x: 0.26
              "y": 0.97
            - x: 0
              "y": 1
            - x: -0.26
              "y": 0.97
            - x: -0.5
              "y": 0.87
            - x: -0.71
              "y": 0.71
            - x: -0.87
              "y": 0.5
            - x: -0.97
              "y": 0.26
            - x: -1
              "y": 0
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: 2
              "y": 0
        - mark: line
          data:
            values:
            - x: 2
              "y": 0
            - x: 1.93
              "y": -0.52
            - x: 1.73
              "y": -1
            - x: 1.41
              "y": -1.41
            - x: 1
              "y": -1.73
            - x: 0.52
              "y": -1.93
            - x: 0
              "y": -2
            - x: -0.52
              "y": -1.93
            - x: -1
              "y": -1.73
            - x: -1.41
              "y": -1.41
            - x: -1.73
              "y": -1
            - x: -1.93
              "y": -0.52
            - x: -2
              "y": 0
        - mark: line
          data:
            values:
            - x: 1
              "y": 0
            - x: 0.97
              "y": -0.26
            - x: 0.87
              "y": -0.5
            - x: 0.71
              "y": -0.71
            - x: 0.5
              "y": -0.87
            - x: 0.26
              "y": -0.97
            - x: 0
              "y": -1
            - x: -0.26
              "y": -0.97
            - x: -0.5
              "y": -0.87
            - x: -0.71
              "y": -0.71
            - x: -0.87
              "y": -0.5
            - x: -0.97
              "y": -0.26
            - x: -1
              "y": 0
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: -0.71
              "y": 0.71
        - mark: point
          data:
            values:
            - x: 0
              "y": 0
            - x: 2
              "y": 0
            - x: -0.71
              "y": 0.71
        - mark: text
          data:
            values:
            - x: 1.45
              "y": 0.15
              label: R(x)
            - x: -0.9
              "y": 1.05
              label: r(x)
          encoding:
            text:
              field: label
              type: nominal
    caption: 'Two concentric boundaries of outer radius R(x) and inner radius r(x): subtracting the inner disk area π r² from the outer disk π R² leaves the washer area.'
```
