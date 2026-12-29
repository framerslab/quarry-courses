---
id: b9d2f791-52ad-5c6f-993e-128fa93a0c84
slug: area-between-curves-and-volumes-by-slicing
title: Areas and volumes by slicing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Areas and volumes by slicing

## In plain words

Finding the volume of a loaf of bread by summing the areas of thin parallel slices times their thickness is the core idea of **integration by slicing**. In the plane, stacking thin vertical or horizontal strips finds the area between two curves; in three dimensions, stacking circular **disks** or hollowed **washers** computes the volume of a solid of revolution.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: -1
  h: 0
  k: 4
  xr:
  - -2.5
  - 2
  yr:
  - -1
  - 5
  compare:
    fn: line
    m: 1
    c: 2
  points:
  - - -2
    - 0
    - (−2, 0)
  - - 1
    - 3
    - (1, 3)
caption: Vertical slices on [−2, 1] run from the dashed bottom line y = x + 2 up to the top parabola y = 4 − x², meeting at (−2, 0) and (1, 3).
```

![The graph of y = −x² + 4 for x from −2.5 to 2, solid, beside y = x + 2, dashed.](./assets/diagrams/area-between-curves-and-volumes-by-slicing-picture-1.svg)

## Why it works

Machined nozzles, storage tanks, lenses, and terrain basins rarely match elementary prisms or spheres. Whenever a cross-sectional area A(x) is integrable on a closed slicing interval [a, b], slicing converts the solid's volume into the definite integral ∫_{a}^{b} A(x) dx.

## The rule

Area: ∫_{a}^{b} (top − bottom) dx or ∫_{c}^{d} (right − left) dy. Volume by slicing: V = ∫_{a}^{b} A(x) dx (or ∫_{c}^{d} A(y) dy for horizontal slices). For a horizontal axis of revolution (vertical slices), disk method: V = π ∫_{a}^{b} (R(x))² dx; washer method (when each perpendicular slice sweeps out one uninterrupted radial band [r(x), R(x)] around the rotation axis, not multiple disconnected radial bands): V = π ∫_{a}^{b} ((R(x))² − (r(x))²) dx, where R is the farthest perpendicular distance from the axis to the slice and r is the shortest distance from the axis to the slice (with r = 0 whenever the slice touches or crosses the axis). For a vertical axis of revolution, perpendicular slices are horizontal, so express the radii as R(y) and r(y) and integrate with dy: V = π ∫_{c}^{d} (R(y))² dy or V = π ∫_{c}^{d} ((R(y))² − (r(y))²) dy.

## How to do it

1. Sketch the region and identify its actual boundary limits, combining curve intersections with any prescribed boundary lines (such as x = 0 when two curves meet only at x = 1).
2. Draw one sample strip to decide whether vertical (dx) or horizontal (dy) slicing keeps one single integral.
3. Write slice length s = top − bottom (or right − left), then build the cross-sectional area A from s.
4. For rotation around a shifted axis y = k, measure outer radius R and inner radius r perpendicularly from y = k (setting r = 0 if the slice meets the axis) and integrate π(R² − r²); if a slice crosses disjoint radial bands, sum π(R² − r²) across each band.

## Worked example

```quarry-example
id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing/example
title: Area between curves and square cross-section volume
q: Let R be the region bounded by y = 4 − x² and y = x + 2. Find (a) the area of R and (b) the volume of the solid with base R whose cross-sections perpendicular to the x-axis are squares.
steps:
- do: Solve 4 − x² = x + 2 to get x² + x − 2 = (x + 2)(x − 1) = 0, giving intersections x = −2 and x = 1.
  because: Intersections supply the exact left and right integration bounds.
- do: 'Test x = 0: 4 > 2, so vertical slice height is s(x) = (4 − x²) − (x + 2) = 2 − x − x².'
  because: Both curves are continuous and have no intersection inside (−2, 1), so by the Intermediate Value Theorem their top-and-bottom order cannot change on (−2, 1), and testing one interior point (x = 0) determines that the parabola sits above the line across the whole interval.
- do: 'Compute area: ∫_{−2}^{1} (2 − x − x²) dx = [ 2x − [[x²|2]] − [[x³|3]] ]_{−2}^{1} = [[7|6]] − (−[[20|6]]) = [[9|2]].'
  because: Area integrates slice height s(x) from x = −2 to x = 1.
- do: 'Square s(x) for cross-sectional area: A(x) = (2 − x − x²)² = x^{4} + 2x³ − 3x² − 4x + 4. Integrate: [ [[x^{5}|5]] + [[x^{4}|2]] − x³ − 2x² + 4x ]_{−2}^{1} = [[17|10]] − (−[[64|10]]) = [[81|10]].'
  because: Each square slab has face area (s(x))² and thickness dx.
a: (a) Area = [[9|2]] square units; (b) Volume = [[81|10]] cubic units.
check: Centering with u = x + [[1|2]] rewrites the quadratic gap as s = [[9|4]] − u² on [−[[3|2]], [[3|2]]]. By even symmetry, Area = 2 ∫_{0}^{3/2} ([[9|4]] − u²) du = 2([[27|8]] − [[9|8]]) = [[9|2]], and Volume = 2 ∫_{0}^{3/2} ([[81|16]] − [[9|2]]u² + u^{4}) du = 2([[243|32]] − [[81|16]] + [[243|160]]) = [[81|10]].
```

## The trap

Measuring disk or washer radii from the x-axis when rotating around a shifted line y = k; always take R and r as perpendicular distance from y = k.

## Other ways to see it

```quarry-ways
- label: Vertical dx vs horizontal dy area slices
  text: 'When one upper curve y = f(x) stays above one lower curve y = g(x) across [a, b], Area = ∫_{a}^{b} (f(x) − g(x)) dx. When curves are written cleanly as x = p(y) on the right and x = q(y) on the left across [c, d], horizontal slices avoid splitting the region: Area = ∫_{c}^{d} (p(y) − q(y)) dy.'
- label: Known cross-sections, disks, and washers
  text: Stacking slabs of thickness dx and face area A(x) gives V = ∫_{a}^{b} A(x) dx (for example, A(x) = (s(x))² for squares or [[π|8]](s(x))² for semicircles of diameter s(x)). Revolving a strip around a line sweeps out a solid disk of area π(R(x))² when the strip touches the axis, or a hollow washer of area π((R(x))² − (r(x))²) when a gap separates the strip from the axis.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Solid disk cross-section
        width: 240
        height: 240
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
              - -2.6
              - 2.6
          "y":
            field: "y"
            type: quantitative
            title: vertical coordinate
            scale:
              domain:
              - -2.6
              - 2.6
        layer:
        - mark:
            type: line
            filled: true
            fillOpacity: 0.18
          data:
            values:
            - x: 2
              "y": 0
              o: 0
            - x: 1.93
              "y": 0.52
              o: 15
            - x: 1.73
              "y": 1
              o: 30
            - x: 1.41
              "y": 1.41
              o: 45
            - x: 1
              "y": 1.73
              o: 60
            - x: 0.52
              "y": 1.93
              o: 75
            - x: 0
              "y": 2
              o: 90
            - x: -0.52
              "y": 1.93
              o: 105
            - x: -1
              "y": 1.73
              o: 120
            - x: -1.41
              "y": 1.41
              o: 135
            - x: -1.73
              "y": 1
              o: 150
            - x: -1.93
              "y": 0.52
              o: 165
            - x: -2
              "y": 0
              o: 180
            - x: -1.93
              "y": -0.52
              o: 195
            - x: -1.73
              "y": -1
              o: 210
            - x: -1.41
              "y": -1.41
              o: 225
            - x: -1
              "y": -1.73
              o: 240
            - x: -0.52
              "y": -1.93
              o: 255
            - x: 0
              "y": -2
              o: 270
            - x: 0.52
              "y": -1.93
              o: 285
            - x: 1
              "y": -1.73
              o: 300
            - x: 1.41
              "y": -1.41
              o: 315
            - x: 1.73
              "y": -1
              o: 330
            - x: 1.93
              "y": -0.52
              o: 345
            - x: 2
              "y": 0
              o: 360
          encoding:
            order:
              field: o
        - mark: line
          data:
            values:
            - x: 0
              "y": 0
            - x: 2
              "y": 0
        - mark: point
          data:
            values:
            - x: 0
              "y": 0
            - x: 2
              "y": 0
        - mark: text
          data:
            values:
            - x: 1
              "y": 0.25
              label: R(x)
          encoding:
            text:
              field: label
              type: nominal
    caption: Revolving a perpendicular strip that meets the axis a full 360° sweeps a solid circular disk of radius R(x) and area π(R(x))².
```

## Ways to say and write it

```quarry-forms
words: integrate top minus bottom for area, cross-sectional area A of x for known slices, and pi times R squared minus r squared for washers
sentence: Every geometric area or slicing volume integrates the measure of one representative thin slice across the region.
math:
- Area = ∫_{a}^{b} (top − bottom) dx
- V = ∫_{a}^{b} A(x) dx
- V = π ∫_{a}^{b} ((R(x))² − (r(x))²) dx
analogy: Stacking thin coins of changing radii to build a turned wooden vase, or stacking flat metal washers when a drill bore runs through the center.
```

## Strategy

```quarry-strategy
title: Setting up any area or slicing volume integral
steps:
- 'Find intersections and sketch the region. For solids of revolution (disks/washers): also mark the rotation axis as a dashed line.'
- 'Pick slice orientation and write the slice integrand: for planar area, integrate top minus bottom in dx (or right minus left in dy) across a single-segment slice, or add the lengths of its separate segments if a slice has gaps; for general cross-section slicing, write the cross-sectional area A(x) (or A(y)) perpendicular to the slicing axis; for solids of revolution (disks/washers), slice perpendicular to the rotation axis.'
- For disks or washers, measure outer radius R and inner radius r perpendicularly from the rotation axis (see the rule for the single-band condition and r = 0).
flow:
- ask: Is the axis of revolution vertical (x = c) using disks or washers?
  "yes": Use horizontal dy slices with curves written as x = p(y), and integrate π((R(y))² − (r(y))²) dy.
  "no": For a horizontal axis y = k, use vertical dx slices and integrate π((R(x))² − (r(x))²) dx (for an oblique axis, slice perpendicular to that axis).
```

## Common mistakes

```quarry-counter
- wrong: Rotating any region around y = 0 and around y = −2 always yields the same volume.
  why: When a region sits above y = 0, moving the axis down to y = −2 pushes every strip 2 units farther from the axis, increasing both outer and inner radii by 2 and enlarging every cross-sectional ring. For example, the unit square 0 ≤ x ≤ 1, 0 ≤ y ≤ 1 sweeps a cylinder of volume π around y = 0, but a hollow ring of outer radius 3 and inner radius 2 with volume π(3² − 2²) = 5π around y = −2.
  right: Volume depends on the region's distance from the rotation axis; moving the axis farther from a region lying on one side increases both radii and the volume.
```

## Tips

- If a slice splits into disconnected pieces that sweep overlapping radial distances around the axis (such as y ∈ [−2, −1] ∪ [1, 2] rotated about y = 0, both sweeping [1, 2]), merge the overlapping band so it counts once (area 3π, not 6π).
- Verify whether a cross-section's slice length s is a semicircle's diameter (area [[π|8]]s²) or radius (area [[π|2]]s²).

## Reminders

```quarry-remind
- skill: Fundamental Theorem of Calculus
  text: After setting up the slice formula, a continuous cross-sectional area A(x) evaluates with one antiderivative subtraction by FTC Part 2, while a piecewise-continuous A(x) with jumps can be split at each jump and evaluated piecewise.
- skill: Chain Rule and basic geometric areas
  text: Circle, square, and semicircle area formulas turn slice length s(x) directly into cross-sectional area A(x).
```

## Practice ladder

```quarry-ladder
- id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing/ladder/rung-1-horizontal-area
  title: 'Rung 1: area with horizontal dy slices'
  q: Find the area enclosed between x = y² − 2y and the vertical line x = 3.
  steps:
  - do: Solve y² − 2y = 3 to get y² − 2y − 3 = (y − 3)(y + 1) = 0, so y = −1 and y = 3 with 3 ≥ y² − 2y.
    because: Subtracting gives 3 − (y² − 2y) = (3 − y)(y + 1) ≥ 0 on [−1, 3], confirming x = 3 lies to the right of x = y² − 2y across the entire interval.
  - do: Integrate ∫_{−1}^{3} (3 + 2y − y²) dy = [ 3y + y² − [[y³|3]] ]_{−1}^{3} = (9 + 9 − 9) − (−3 + 1 + [[1|3]]) = 9 + [[5|3]] = [[32|3]].
    because: Integrating (right − left) dy handles the region in a single integral.
  a: '[[32|3]] square units.'
  check: Shifting u = y − 1 rewrites the horizontal width as 4 − u² on [−2, 2]; by even symmetry, 2 ∫_{0}^{2} (4 − u²) du = 2(8 − [[8|3]]) = [[32|3]].
- id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing/ladder/rung-2-disk-method
  title: 'Rung 2: disk volume around the x-axis'
  q: Find the volume generated when the region under y = √{x + 1} on [0, 3] is revolved around the x-axis.
  steps:
  - do: Set disk radius R(x) = √{x + 1} and write V = π ∫_{0}^{3} (√{x + 1})² dx = π ∫_{0}^{3} (x + 1) dx.
    because: Each vertical slice touches the x-axis with no inner gap, sweeping a solid disk of radius √{x + 1} and area π(x + 1).
  - do: Evaluate π [ [[x²|2]] + x ]_{0}^{3} = π([[9|2]] + 3) = [[15π|2]].
    because: The upper bound gives [[9|2]] + 3 = [[15|2]] and the lower bound evaluates to 0.
  a: '[[15π|2]] cubic units.'
  check: The cross-sectional area π(x + 1) increases linearly from π at x = 0 to 4π at x = 3, so its average area is [[π + 4π|2]] = [[5π|2]] across length 3, giving 3 · [[5π|2]] = [[15π|2]].
- id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing/ladder/rung-3-shifted-axis-washer
  title: 'Rung 3: washer setup around a shifted horizontal axis'
  q: Set up (do not evaluate) the washer integral when the region bounded by y = √{x} and y = 2 on [0, 4] is revolved around the horizontal line y = 5.
  steps:
  - do: 'Measure distances down from y = 5: the farther boundary y = √{x} gives outer radius R(x) = 5 − √{x}, and the nearer boundary y = 2 gives inner radius r(x) = 5 − 2 = 3.'
    because: Both radii measure perpendicular distance from the rotation line y = 5 rather than from y = 0.
  - do: Write V = π ∫_{0}^{4} ((5 − √{x})² − 3²) dx.
    because: Each cross-section is a washer of area π(R² − r²).
  a: V = π ∫_{0}^{4} ((5 − √{x})² − 9) dx.
  check: On [0, 4], 0 ≤ √{x} ≤ 2 < 5, so y = √{x} stays farther from y = 5 with R(x) = 5 − √{x} and y = 2 stays closer with r(x) = 3 (meeting at x = 4 where R = r = 3); substituting into π(R² − r²) gives V = π ∫_{0}^{4} ((5 − √{x})² − 9) dx.
```

## Flash cards

```quarry-flash
- id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing/flash/washer-cross-section
  q: washer cross-section
  a: A hollow ring slice of area π((R(x))² − (r(x))²) swept when a strip with a gap from the rotation axis (0 < r(x) < R(x)) revolves 360°; when r(x) = 0, it becomes a solid disk of area π(R(x))².
- id: calculus-1/integration-and-the-fundamental-theorem/area-between-curves-and-volumes-by-slicing/flash/vertical-vs-horizontal-slices
  q: When should you integrate with respect to y instead of x for area between curves?
  a: 'When horizontal slices keep one right curve p(y) and one left curve q(y) across [c, d], avoiding splitting: ∫_{c}^{d} (p(y) − q(y)) dy.'
```
