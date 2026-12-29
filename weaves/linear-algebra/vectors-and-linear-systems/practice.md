---
id: "14c47b2a-ffcf-5e3f-a88f-1078ec65cc28"
slug: practice
title: 'Vectors and linear systems: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vectors-and-linear-systems
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Vectors and linear systems: practice

## Worked examples

```quarry-examples
- id: linear-algebra/vectors-and-linear-systems/example/plane-from-three-points
  title: Finding a plane through three points in ℝ³
  q: Find the equation of the plane passing through A(1, 0, 0), B(0, 2, 0), and C(0, 0, 3).
  steps:
  - do: 'Form two edge vectors in the plane: u = B − A = ⟨−1, 2, 0⟩ and v = C − A = ⟨−1, 0, 3⟩.'
    because: Both displacements lie inside the plane.
  - do: Take the cross product n = u × v = ⟨2(3) − 0(0), 0(−1) − (−1)(3), (−1)(0) − 2(−1)⟩ = ⟨6, 3, 2⟩.
    because: The two edge vectors u and v are not parallel, so their cross product n = ⟨6, 3, 2⟩ is nonzero and perpendicular to both edges, making it a valid normal to the plane.
  - do: 'Expand n · (x − A) = 0: 6(x − 1) + 3(y − 0) + 2(z − 0) = 0, so 6x + 3y + 2z = 6.'
    because: Every point (x, y, z) in the plane satisfies n · (x − A) = 0.
  a: "6x + 3y + 2z = 6"
  check: 'Test all three points: A gives 6(1) = 6, B gives 3(2) = 6, C gives 2(3) = 6.'
- id: linear-algebra/vectors-and-linear-systems/example/traffic-flow-network-system
  title: Solving an underdetermined network flow system
  q: Three intersections satisfy signed flow balance x₁ + x₂ = 50 and x₂ + x₃ = 40 (where negative values represent reversed flow). Express all signed flows in parametric vector form with x₃ free, and state the bounds if all flows must be nonnegative.
  steps:
  - do: 'Write [1, 1, 0 | 50] and [0, 1, 1 | 40], then apply R₁ ← R₁ − R₂ to reach RREF: [1, 0, −1 | 10] and [0, 1, 1 | 40].'
    because: Clearing above the column-2 pivot isolates x₁ and x₂ in terms of free variable x₃.
  - do: Read x₁ = 10 + x₃ and x₂ = 40 − x₃, giving x = ⟨10, 40, 0⟩ + x₃⟨1, −1, 1⟩ for any real x₃ (or 0 ≤ x₃ ≤ 40 if flows on fixed routes must be nonnegative).
    because: Separate the constant particular flow from the free-variable direction; if flows must be nonnegative, x₁ = 10 + x₃ ≥ 0 gives x₃ ≥ −10, x₂ = 40 − x₃ ≥ 0 gives x₃ ≤ 40, and x₃ ≥ 0 together require 0 ≤ x₃ ≤ 40.
  a: x = ⟨10, 40, 0⟩ + x₃⟨1, −1, 1⟩ for any x₃ ∈ ℝ (or 0 ≤ x₃ ≤ 40 for nonnegative flows)
  check: For every real x₃, x₁ + x₂ = (10 + x₃) + (40 − x₃) = 50 and x₂ + x₃ = (40 − x₃) + x₃ = 40, so every displayed vector is a solution. Conversely, in any solution, the second original equation forces x₂ = 40 − x₃ and the first then forces x₁ = 50 − (40 − x₃) = 10 + x₃, confirming the family includes every solution. Requiring x₁, x₂, x₃ ≥ 0 gives 10 + x₃ ≥ 0, 40 − x₃ ≥ 0, and x₃ ≥ 0, so 0 ≤ x₃ ≤ 40.
```

## Traps

```quarry-traps
- Adding vectors of different dimensions, such as trying to add a vector in ℝ² to a vector in ℝ³.
- Returning a vector instead of a scalar for the dot product u · v.
- Forgetting that u × v reverses sign when you swap the order to v × u.
- Applying a row operation to the coefficient columns without updating the augmented column.
- Mistaking a row of all zeros [0 ... 0 | 0] for an inconsistent system.
- Assuming a homogeneous system Ax = 0 can ever be inconsistent (x = 0 always solves it).
```

## Quick checks

```quarry-quick
- id: linear-algebra/vectors-and-linear-systems/quick/linear-combination-2-1-minus-3-2
  q: Compute 2⟨3, −1⟩ − ⟨1, 4⟩.
  a: ⟨5, −6⟩, because ⟨6, −2⟩ − ⟨1, 4⟩ = ⟨5, −6⟩.
- id: linear-algebra/vectors-and-linear-systems/quick/dot-product-orthogonal-check
  q: Are u = ⟨3, −2, 1⟩ and v = ⟨2, 4, 2⟩ orthogonal?
  a: Yes, because u · v = 6 − 8 + 2 = 0.
- id: linear-algebra/vectors-and-linear-systems/quick/unit-vector-6-8
  q: Find the unit vector pointing in the same direction as ⟨6, 8⟩.
  a: ⟨[[3|5]], [[4|5]]⟩, because ||⟨6, 8⟩|| = √{36 + 64} = 10.
- id: linear-algebra/vectors-and-linear-systems/quick/cross-product-basis-i-j
  q: What is ⟨1, 0, 0⟩ × ⟨0, 1, 0⟩?
  a: ⟨0, 0, 1⟩, computed directly from the cyclic component formula ⟨0(0) − 0(1), 0(0) − 1(0), 1(1) − 0(0)⟩ = ⟨0, 0, 1⟩.
- id: linear-algebra/vectors-and-linear-systems/quick/free-variables-4-by-6-rank-3
  q: A consistent 4 × 6 linear system has rank 3. How many free variables does it have?
  a: "3 free variables, because n − r = 6 − 3 = 3."
- id: linear-algebra/vectors-and-linear-systems/quick/inconsistent-last-row
  q: What does the row [0, 0, 0 | 5] in an echelon form of [A | b] mean?
  a: The system is inconsistent and has no solution, because 0 = 5 is impossible.
```
