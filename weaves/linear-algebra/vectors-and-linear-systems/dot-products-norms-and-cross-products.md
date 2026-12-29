---
id: b41bbdb2-2899-50ca-9c1e-a67286c18e1a
slug: dot-products-norms-and-cross-products
title: Dot products, norms, and angles
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Dot products, norms, and angles

## In plain words

The **dot product** u · v = u₁v₁ + ... + uₙvₙ multiplies matching coordinates of two vectors in ℝⁿ and adds the products to produce a single scalar. It defines Euclidean length ||v|| = √{v · v}, the angle θ between nonzero vectors u and v via cos θ = (u · v) / (||u|| ||v||), and orthogonality whenever u · v = 0. In ℝ³, the **cross product** u × v returns a vector orthogonal to both inputs: when u and v are nonparallel (so u × v ≠ 0), it points in a perpendicular direction normal to the plane they span; when u and v are parallel or either input is zero, u × v = 0 (orthogonal to both inputs, with no direction or defined angle).

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 4
    - 0
    - u
  - - 0
    - 0
    - 2
    - 2
    - v
  guides:
  - - 2
    - 0
    - 2
    - 2
  angle: []
caption: Vectors u = ⟨4, 0⟩ and v = ⟨2, 2⟩ have u · v = 8, ||u|| = 4, ||v|| = 2√2, so θ = 45°.
```

![u from (0, 0) to (4, 0). v from (0, 0) to (2, 2). Dashed guides: (2, 0) to (2, 2).](./assets/diagrams/dot-products-norms-and-cross-products-picture-1.svg)

![Vectors u = ⟨4, 0⟩ and v = ⟨2, 2⟩ have u · v = 8, ||u|| = 4, ||v|| = 2√2, so θ = 45°.](./assets/diagrams/dot-products-norms-and-cross-products-picture-2.svg)

## Why it works

Coordinates alone hide geometry until you can measure lengths and right angles. The dot product turns perpendicularity into a quick arithmetic zero test in any dimension, while the cross product builds normal vectors for 3D planes, torque, and oriented areas. In ℝ³, the component formula u × v = ⟨u₂v₃ − u₃v₂, u₃v₁ − u₁v₃, u₁v₂ − u₂v₁⟩ is algebraically orthogonal to both inputs: expanding u · (u × v) = u₁(u₂v₃ − u₃v₂) + u₂(u₃v₁ − u₁v₃) + u₃(u₁v₂ − u₂v₁) = u₁u₂v₃ − u₁u₃v₂ + u₂u₃v₁ − u₂u₁v₃ + u₃u₁v₂ − u₃u₂v₁ = 0 cancels in pairs, and v · (u × v) = 0 by the same cancellation.

## The rule

For u, v ∈ ℝⁿ: u · v = ∑_{i=1}^{n} uᵢvᵢ, ||v|| = √{v · v}, unit vector v̂ = v / ||v|| for v ≠ 0, and |u · v| ≤ ||u|| ||v|| (Cauchy-Schwarz). Nonzero vectors are orthogonal when u · v = 0. In ℝ³, u × v = ⟨u₂v₃ − u₃v₂, u₃v₁ − u₁v₃, u₁v₂ − u₂v₁⟩ is orthogonal to both u and v, and a plane through x₀ with nonzero normal n satisfies n · (x − x₀) = 0.

## How to do it

1. Multiply corresponding components of u and v and sum all terms to get the scalar u · v.
2. Compute each norm ||u|| = √{u · u} and ||v|| = √{v · v}; divide a nonzero vector by its norm to obtain a unit vector.
3. Find the angle θ ∈ [0°, 180°] between nonzero vectors by computing the ratio r = (u · v) / (||u|| ||v||) ∈ [−1, 1] and taking θ = arccos(r): for any ratio r ∈ [−1, 1], arccos(r) returns the unique angle θ ∈ [0°, 180°] with cos θ = r (for an acute angle in a right triangle, cosine is adjacent over hypotenuse and sine is opposite over hypotenuse, and cosine turns negative on (90°, 180°]). If u · v = 0, then θ = 90°; when r is not a standard exact cosine value, leave θ in arccos form or evaluate it numerically.
4. In ℝ³, compute u × v by the cyclic component formula and verify u · (u × v) = 0 and v · (u × v) = 0.
5. Write a plane from a point x₀ and normal n by expanding n · (x − x₀) = 0 into ax + by + cz = d.

## Table

```quarry-table
head:
- Property
- Dot product u · v
- Cross product u × v
rows:
- - Dimension
  - Any ℝⁿ
  - ℝ³ for this formula (a vector cross product also exists in ℝ⁷)
- - Output type
  - Scalar in ℝ
  - Vector in ℝ³
- - Order symmetry
  - 'Commutative: u · v = v · u'
  - 'Anticommutative: u × v = −(v × u)'
- - Zero condition (nonzero)
  - u and v are perpendicular (90°)
  - u and v are parallel (0° or 180°)
- - Magnitude meaning
  - '|u · v| = ||u|| ||v|| |cos θ| (for nonzero u, v)'
  - '||u × v|| = ||u|| ||v|| sin θ (parallelogram area, for nonzero u, v)'
```

## Worked example

```quarry-example
id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/example
title: Testing orthogonality and computing a cross product
q: For u = ⟨1, 2, −2⟩ and v = ⟨2, 0, 1⟩, find u · v, ||u||, ||v||, and u × v.
steps:
- do: u · v = 1(2) + 2(0) + (−2)(1) = 2 + 0 − 2 = 0.
  because: Multiply matching entries and sum; zero shows u and v are orthogonal.
- do: '||u|| = √{1² + 2² + (−2)²} = √{9} = 3, and ||v|| = √{2² + 0² + 1²} = √{5}.'
  because: Euclidean length is the square root of a vector's dot product with itself.
- do: u × v = ⟨2(1) − (−2)(0), (−2)(2) − 1(1), 1(0) − 2(2)⟩ = ⟨2, −5, −4⟩.
  because: Apply the cyclic cross-product formula component by component.
a: u · v = 0 (orthogonal), ||u|| = 3, ||v|| = √{5}, and u × v = ⟨2, −5, −4⟩
check: 'Recheck u · v = 2 + 0 − 2 = 0, ||u||² = 1 + 4 + 4 = 9 = 3², and ||v||² = 4 + 0 + 1 = 5 = (√{5})². For w = ⟨2, −5, −4⟩: u · w = 2 − 10 + 8 = 0 and v · w = 4 + 0 − 4 = 0 confirm perpendicularity; ||w|| = √{4 + 25 + 16} = √{45} = 3√{5} = ||u|| ||v|| sin 90° confirms magnitude; and w₁ = u₂v₃ − u₃v₂ = 2(1) − (−2)(0) = +2 confirms the orientation rather than −w.'
```

## The trap

Writing a dot product as a vector ⟨u₁v₁, u₂v₂⟩ instead of adding those products into a single scalar, or reversing the middle component of u × v to u₁v₃ − u₃v₁ instead of the cyclic order u₃v₁ − u₁v₃.

## Other ways to see it

```quarry-ways
- label: As alignment score
  text: 'For fixed nonzero u and nonzero v in ℝⁿ drawn from the origin, the set {w : u · w = 0} is an (n − 1)-dimensional hyperplane through the origin perpendicular to u (a line in ℝ² and a plane in ℝ³): u · v > 0 gives an angle in [0°, 90°) (the tip of v lies on the same side of that hyperplane as u, including parallel at 0°); u · v = 0 means v lies in that perpendicular hyperplane at 90°; and u · v < 0 gives an angle in (90°, 180°] (the tip of v lies on the opposite side, including opposite at 180°). A zero vector has no defined angle.'
- label: As Cauchy-Schwarz bound
  text: If either vector is zero, both sides of |u · v| ≤ ||u|| ||v|| equal 0; for nonzero vectors, |cos θ| ≤ 1 gives |u · v| = ||u|| ||v|| |cos θ| ≤ ||u|| ||v||, with equality only when one vector is a scalar multiple of the other.
- label: As a plane normal in ℝ³
  text: Every displacement x − x₀ lying inside a plane is perpendicular to its normal n, so the plane equation is n · (x − x₀) = 0.
```

## Ways to say and write it

```quarry-forms
words: Two nonzero vectors are orthogonal exactly when their dot product equals zero.
sentence: For two nonzero vectors, dividing the dot product by both norms gives the cosine of the angle between them.
math:
- u · v = ||u|| ||v|| cos θ (for u ≠ 0, v ≠ 0); u · v = 0 if u = 0 or v = 0
- '|u · v| ≤ ||u|| ||v||'
- n · (x − x₀) = 0 (nonzero normal n in ℝ³)
analogy: 'A dot product acts like a sunlight shadow meter: perpendicular vectors cast zero shadow on each other.'
```

## Common mistakes

```quarry-counter
- wrong: ⟨2, 3⟩ · ⟨4, −1⟩ = ⟨8, −3⟩.
  why: The dot product sums the component products into one scalar number.
  right: ⟨2, 3⟩ · ⟨4, −1⟩ = 8 + (−3) = 5.
- wrong: v × u = u × v for vectors in ℝ³.
  why: Swapping order flips the cross product's orientation to its negative.
  right: v × u = −(u × v).
```

## Tips

- Dot a 3D cross product with both original vectors to confirm perpendicularity (both must be 0), and also verify either the cyclic component formula or both magnitude and orientation, since 0 and −(u × v) also dot to 0 with u and v.
- Remember ||v||² = v · v so you never take a square root too early.

## Reminders

```quarry-remind
- skill: Vectors and linear combinations
  text: Coordinate vectors in ℝⁿ carry matched positions that pair up inside u · v.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/ladder/norm-and-unit-vector
  title: Finding length and a unit vector
  q: Find the norm and unit vector in the direction of v = ⟨3, −4⟩.
  steps:
  - do: '||v|| = √{3² + (−4)²} = √{9 + 16} = √{25} = 5.'
    because: Sum the squares of both coordinates and take the square root.
  - do: Divide by 5 to get unit vector v̂ = ⟨[[3|5]], −[[4|5]]⟩.
    because: Scaling by 1 / ||v|| sets the new length to 1 without changing direction.
  a: '||v|| = 5, unit vector ⟨[[3|5]], −[[4|5]]⟩'
  check: ([[3|5]])² + (−[[4|5]])² = [[9|25]] + [[16|25]] = 1 confirms unit length, and ⟨[[3|5]], −[[4|5]]⟩ = [[1|5]]⟨3, −4⟩ with positive scalar [[1|5]] confirms the direction of v.
- id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/ladder/angle-between-two-vectors
  title: Finding the angle between two vectors
  q: Find the angle θ between u = ⟨1, 1⟩ and v = ⟨1, 0⟩.
  steps:
  - do: u · v = 1(1) + 1(0) = 1, ||u|| = √{2}, and ||v|| = 1.
    because: The cosine formula needs the dot product and both lengths.
  - do: cos θ = [[1|√2]] = [[√2|2]], so θ = 45° (or [[π|4]] radians).
    because: In an isosceles right triangle with legs 1 and 1, both acute angles equal 90°/2 = 45° and the hypotenuse is √{1² + 1²} = √{2}, so cos 45° = [[1|√2]] = [[√2|2]] (unique on 0° to 180°); since 180° = π radians, 45° = ([[45|180]])π = [[π|4]] radians.
  a: θ = 45° ([[π|4]] radians)
  check: ⟨1, 1⟩ bisects the first quadrant at 45° above the x-axis vector ⟨1, 0⟩.
- id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/ladder/compute-cross-product-3d
  title: Computing a 3D cross product
  q: Compute ⟨1, 0, 2⟩ × ⟨0, 3, 1⟩.
  steps:
  - do: Components are 0(1) − 2(3) = −6, 2(0) − 1(1) = −1, and 1(3) − 0(0) = 3.
    because: Each output component combines the other two coordinate pairs.
  - do: Combine into ⟨−6, −1, 3⟩.
    because: The cross product returns a vector in ℝ³.
  a: ⟨−6, −1, 3⟩
  check: 'For w = ⟨−6, −1, 3⟩: ⟨1, 0, 2⟩ · w = −6 + 0 + 6 = 0 and ⟨0, 3, 1⟩ · w = 0 − 3 + 3 = 0 confirm perpendicularity. With ||u||² = 5, ||v||² = 10, and u · v = 2, the cosine formula gives cos θ = [[2|√50]]. By the Pythagorean theorem on a right triangle with hypotenuse 1 and legs cos θ and sin θ, cos² θ + sin² θ = 1, so sin² θ = 1 − cos² θ = 1 − [[4|50]] = [[46|50]] and ||u||²||v||² sin² θ = 50([[46|50]]) = 46, matching ||w||² = 36 + 1 + 9 = 46. Finally, w₃ = u₁v₂ − u₂v₁ = 1(3) − 0(0) = +3 confirms orientation rather than −w.'
- id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/ladder/plane-equation-from-point-and-normal
  title: Writing a plane equation from a normal vector
  q: Find the equation of the plane through P₀(1, 2, 3) with normal vector n = ⟨2, −1, 4⟩.
  steps:
  - do: 'Set n · (x − x₀) = 0: 2(x − 1) − 1(y − 2) + 4(z − 3) = 0.'
    because: Every displacement ⟨x − 1, y − 2, z − 3⟩ in the plane is perpendicular to n.
  - do: 'Expand and collect constants: 2x − 2 − y + 2 + 4z − 12 = 0, so 2x − y + 4z = 12.'
    because: Standard form places variables on the left and the constant on the right.
  a: "2x − y + 4z = 12"
  check: 'Substitute (1, 2, 3): 2(1) − 2 + 4(3) = 2 − 2 + 12 = 12 confirms the plane contains P₀, and the left-hand coefficients ⟨2, −1, 4⟩ match the requested normal vector n.'
```

## Flash cards

```quarry-flash
- id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/flash/orthogonality-dot-product-test
  q: When are two nonzero vectors u and v orthogonal?
  a: 'Exactly when their dot product equals zero: u · v = 0.'
- id: linear-algebra/vectors-and-linear-systems/dot-products-norms-and-cross-products/flash/compute-norm-1-2-2
  q: What is the Euclidean norm of v = ⟨1, −2, 2⟩?
  a: "3, because √{1² + (−2)² + 2²} = √{9} = 3."
```
