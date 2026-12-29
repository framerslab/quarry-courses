---
id: eed5ed3b-2286-5b3d-84fa-025f88c8faa9
slug: overview
title: Vectors and linear systems
version: "1.0.0"
contentType: reference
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
  lessons:
  - vectors-and-linear-combinations
  - dot-products-norms-and-cross-products
  - gaussian-elimination-and-rref
  - pivot-columns-rank-and-solution-sets
---

# Vectors and linear systems

## The story

Linear algebra begins with two linked objects: vectors that combine by scaling and adding, and systems of linear equations that ask which combination hits a target. This unit builds vector operations, dot and cross products, and planes in space, then turns systems into augmented matrices solved systematically through Gaussian elimination, reduced row echelon form, pivots, and rank.

## In picture-book words

```quarry-eli5
text: |-
  Picture navigating a city map using two base moves: a vector is an ordered list of steps, and a linear combination scales each base move by any real multiplier (positive to go forward, negative to reverse, or zero to skip it) and adds the results together.

  A system of linear equations asks the reverse question: given a target destination, which real multipliers on the base moves land on that exact point? Sometimes one combination works, sometimes an entire family of combinations works, and sometimes no combination can reach the target.

  Gaussian elimination is a step-by-step simplifier that clears entries column by column into row echelon form (typically solved by back-substitution) or reduced row echelon form, which isolates a unique solution, displays free variables for an infinite family, or exposes an impossible row showing no solution exists.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 2
      - 1
      - u
    - - 2
      - 1
      - 3
      - 4
      - v
    - - 0
      - 0
      - 3
      - 4
      - u + v
    guides:
    - - 0
      - 0
      - 1
      - 3
    - - 1
      - 3
      - 3
      - 4
    angle: []
  caption: Adding u = ⟨2, 1⟩ and v = ⟨1, 3⟩ tip-to-tail lands at u + v = ⟨3, 4⟩.
```

## The plan

```quarry-plan
know:
- A vector in ℝⁿ is an ordered list of n real numbers that adds and scales component by component.
- The dot product u · v = ∑ uᵢvᵢ measures length through ||v|| = √{v · v} and, for nonzero u and v, the angle θ through cos θ = (u · v) / (||u|| ||v||).
- Elementary row operations (swap rows, scale a row by a nonzero number, add a multiple of one row to another) never change a linear system's solution set.
- Reduced row echelon form (RREF) puts a leading 1 in every pivot column with zeros above and below it.
- Rank r is the number of pivots; a consistent system with n variables has n − r free variables.
rebuild:
- Angle from dot product. For nonzero u and v, expand ||u − v||² = (u − v) · (u − v) = ||u||² + ||v||² − 2(u · v). For any triangle with sides of length a and b enclosing angle θ and opposite side of length c, the law of cosines states c² = a² + b² − 2ab cos θ. When u and v are not parallel, they form a triangle with side lengths a = ||u||, b = ||v||, included angle θ, and opposite side length c = ||u − v||, so the law of cosines gives ||u − v||² = ||u||² + ||v||² − 2||u|| ||v|| cos θ and hence u · v = ||u|| ||v|| cos θ; when u and v point in the same direction (θ = 0°, cos θ = 1) or opposite directions (θ = 180°, cos θ = −1), the triangle degenerates and direct scaling v = k u gives u · v = k||u||² = ±||u|| ||v|| = ||u|| ||v|| cos θ as well.
- 'Parametric solution form. After reaching RREF of [A | b], first check whether a pivot sits in the augmented column: if so, the system is inconsistent and has no solution; otherwise, solve each pivot variable in terms of the free variables and collect each free variable''s coefficient vector.'
sheet:
- 'Linear combination: c₁v₁ + c₂v₂ + ... + c_{k}v_{k}.'
- 'Cauchy-Schwarz inequality: |u · v| ≤ ||u|| ||v||.'
- 'Plane in ℝ³ through x₀ with nonzero normal n: n · (x − x₀) = 0.'
- Homogeneous system Ax = 0 always has x = 0; nonzero solutions exist when free variables exist (r < n).
- 'General solution of consistent Ax = b: x = x_{p} + xₙ (one particular solution plus all nullspace solutions).'
devices:
- Dot product returns a scalar; cross product in ℝ³ returns a vector orthogonal to both inputs (pointing perpendicular to their plane when u and v are nonparallel, and equal to 0 when they are parallel or zero).
- Eliminate downward to REF, then clear upward and scale pivots to 1 for RREF.
- A row [0 ... 0 | c] with c ≠ 0 means no solution.
```

## Refreshers

```quarry-refresh
id: linear-algebra/vectors-and-linear-systems/refresh/two-variable-elimination
title: Eliminating a variable in two equations
plain: A system of two linear equations seeks every ordered pair (x, y) that makes both equations true at once. Adding or subtracting multiples of the equations cancels one variable; when the remaining variable keeps a nonzero coefficient, you can solve for it directly. If both variables cancel, a contradiction such as 0 = 1 means no solution, whereas 0 = 0 adds no new constraint and leaves the remaining equation to decide the solution set (infinitely many solutions if it is consistent with at least one nonzero coefficient or is also 0 = 0, and no solution if it is a contradiction such as 0x + 0y = 1).
why: Gaussian elimination on large matrices is the exact same cancellation idea written in an organized grid without repeating variable names.
steps:
- 'The problem: solve 2x + y = 7 and x − y = 2.'
- 'Add the two equations term by term so +y and −y cancel: (2x + x) + (y − y) = 7 + 2, giving 3x = 9.'
- Divide by 3 to find x = 3.
- 'Substitute x = 3 into x − y = 2: 3 − y = 2, so y = 1.'
- 'Check in both original equations: 2(3) + 1 = 7 and 3 − 1 = 2.'
tryit:
- id: linear-algebra/vectors-and-linear-systems/refresh/two-variable-elimination/try/solve-sum-and-difference
  q: Solve x + y = 10 and x − y = 4.
  a: x = 7 and y = 3, because adding gives 2x = 14 so x = 7, and 7 + y = 10 gives y = 3.
- id: linear-algebra/vectors-and-linear-systems/refresh/two-variable-elimination/try/solve-by-substitution-check
  q: If 3x + 2y = 12 and y = 3, what is x?
  a: x = 2, because 3x + 6 = 12 gives 3x = 6.
counter:
- wrong: When adding 2x + y = 7 and x − y = 2, add only the left sides and keep 7 on the right.
  why: Adding equations preserves equality only when both left sides and both right sides are added.
  right: 'Add both sides: 3x = 7 + 2 = 9.'
tips:
- Always substitute your final pair back into both original equations.
- Line up matching variables vertically before adding or subtracting rows.
visual:
  kind: matrix_grid
  params:
    heading: Two-equation system
    labels:
    - x
    - "y"
    - rhs
    rows:
    - - 2
      - 1
      - 7
    - - 1
      - -1
      - 2
    augmented: true
  caption: Aligning coefficients of 2x + y = 7 and x − y = 2 prepares them for elimination.
```

```quarry-refresh
id: linear-algebra/vectors-and-linear-systems/refresh/pythagorean-distance-in-coordinates
title: Distance between coordinate points
plain: The straight-line distance between two points (x₁, y₁) and (x₂, y₂) is d = √{(x₂ − x₁)² + (y₂ − y₁)²}. When the two points differ in both coordinates, this segment is the hypotenuse of a right triangle with leg lengths |x₂ − x₁| and |y₂ − y₁|; when they share a coordinate, the triangle collapses to a segment of length equal to the absolute change in the other coordinate (or 0 if the points coincide).
why: The Euclidean norm in ℝⁿ generalizes this exact formula by squaring every component, adding all squares, and taking the square root.
steps:
- 'The problem: find the distance from P(1, 2) to Q(4, 6).'
- 'Compute the coordinate changes: dx = 4 − 1 = 3 and dy = 6 − 2 = 4.'
- 'Square each leg and add: 3² + 4² = 9 + 16 = 25.'
- 'Take the nonnegative square root: √{25} = 5.'
- 'Check: 3, 4, 5 is a right-triangle triple, so the distance is 5.'
tryit:
- id: linear-algebra/vectors-and-linear-systems/refresh/pythagorean-distance-in-coordinates/try/origin-to-5-12
  q: Find the distance from (0, 0) to (5, 12).
  a: "13, because √{5² + 12²} = √{25 + 144} = √{169} = 13."
- id: linear-algebra/vectors-and-linear-systems/refresh/pythagorean-distance-in-coordinates/try/distance-with-negatives
  q: Find the distance from (−1, 3) to (2, −1).
  a: "5, because dx = 3, dy = −4 (giving leg lengths |3| = 3 and |−4| = 4), and √{3² + (−4)²} = √{25} = 5."
counter:
- wrong: √{3² + 4²} = 3 + 4 = 7.
  why: Square roots do not distribute across addition; you must add the squares first.
  right: √{3² + 4²} = √{9 + 16} = √{25} = 5.
tips:
- Wrap negative differences in parentheses before squaring so (−4)² = 16.
- Distance is always nonnegative.
visual:
  kind: point_r
  params:
    x: 3
    "y": 4
  caption: Horizontal change 3 and vertical change 4 form a right triangle of hypotenuse 5.
```

## Vocabulary

```quarry-vocab
- id: linear-algebra/vectors-and-linear-systems/term/vector
  term: vector
  pronunciation: VEK-ter
  plain: An ordered list of real numbers ⟨v₁, v₂, ..., vₙ⟩ in ℝⁿ, representing a displacement from the origin; every nonzero vector can be pictured as an arrow with positive length and a direction, while the zero vector has length 0 and no direction.
  like: 'Step-by-step walking directions: 3 blocks east and 4 blocks north.'
  example: v = ⟨3, 4⟩ is a vector in ℝ² with horizontal component 3 and vertical component 4.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 4
        - v
      guides:
      - - 3
        - 0
        - 3
        - 4
      - - 0
        - 4
        - 3
        - 4
      angle: []
    caption: The arrow v = ⟨3, 4⟩ runs from the origin to (3, 4).
- id: linear-algebra/vectors-and-linear-systems/term/linear-combination
  term: linear combination
  pronunciation: LIN-ee-er kom-buh-NAY-shun
  plain: 'A sum of scalar multiples of vectors: c₁v₁ + c₂v₂ + ... + c_{k}v_{k}, where each cᵢ is a real scalar weight.'
  like: Blending fixed recipes by scaling each ingredient list and adding the totals.
  example: "2⟨1, 0⟩ + 3⟨0, 1⟩ = ⟨2, 3⟩ is a linear combination of the standard basis vectors."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Scale u
        - "2⟨2,1⟩ = ⟨4,2⟩"
      - - Scale v
        - "1⟨1,−1⟩ = ⟨1,−1⟩"
      - - Add both
        - ⟨5, 1⟩
    caption: Scaling u and v then adding produces the linear combination ⟨5, 1⟩.
- id: linear-algebra/vectors-and-linear-systems/term/span
  term: span
  pronunciation: SPAN
  plain: The set of every linear combination c₁v₁ + ... + c_{k}v_{k} that can be formed from a given collection of vectors.
  like: Every location on a grid you can reach using only allowed compass moves.
  example: Two non-parallel vectors in ℝ² span the entire plane ℝ².
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 2
        - 1
        - u
      - - 0
        - 0
        - 4
        - 2
        - "2u"
      - - 0
        - 0
        - -2
        - -1
        - −u
      guides: []
      angle: []
    caption: All scalar multiples of u = ⟨2, 1⟩ fill a single line through the origin.
- id: linear-algebra/vectors-and-linear-systems/term/dot-product
  term: dot product
  pronunciation: DOT PROD-ukt
  plain: 'The scalar sum of products of matching components of two vectors in ℝⁿ: u · v = u₁v₁ + u₂v₂ + ... + uₙvₙ.'
  like: Totaling a grocery receipt by multiplying each item's quantity by its unit price and adding.
  example: ⟨2, −1, 3⟩ · ⟨4, 5, 1⟩ = 8 − 5 + 3 = 6.
  visual:
    kind: value_rows
    params:
      headings:
      - Index
      - uᵢ · vᵢ
      - Running sum
      rows:
      - - "1"
        - "2 · 4 = 8"
        - "8"
      - - "2"
        - (−1) · 5 = −5
        - "3"
      - - "3"
        - "3 · 1 = 3"
        - "6"
      focus:
      - 3
    caption: Multiplying matching entries of ⟨2, −1, 3⟩ and ⟨4, 5, 1⟩ sums to 6.
- id: linear-algebra/vectors-and-linear-systems/term/augmented-matrix
  term: augmented matrix
  pronunciation: awg-MEN-tid MAY-triks
  plain: A rectangular array of numbers storing a linear system's variable coefficients alongside a final column of right-hand-side constants.
  like: A spreadsheet of equations where each column holds one variable and the last column holds totals.
  example: The system 2x + y = 5, x − y = 1 has rows [2, 1 | 5] and [1, −1 | 1].
  visual:
    kind: matrix_grid
    params:
      heading: Augmented [A | b]
      labels:
      - x
      - "y"
      - b
      rows:
      - - 2
        - 1
        - 5
      - - 1
        - -1
        - 1
      augmented: true
    caption: The vertical bar separates variable coefficients from right-side constants.
- id: linear-algebra/vectors-and-linear-systems/term/rank
  term: rank
  pronunciation: RANK
  plain: The number of pivot positions (nonzero rows) in any echelon form of a matrix, counting its independent equations or columns.
  like: The count of genuinely new facts in a list of clues after removing repeats.
  example: A 3 × 4 coefficient matrix whose RREF has two leading 1s has rank 2 and two free variables, whereas a consistent 3 × 4 augmented matrix [A | b] (three unknowns) with two pivots has rank 2 and one free variable.
  visual:
    kind: matrix_grid
    params:
      heading: Rank-2 echelon form
      labels:
      - x₁
      - x₂
      - x₃
      - rhs
      rows:
      - - 1
        - 0
        - 2
        - 5
      - - 0
        - 1
        - -1
        - 3
      - - 0
        - 0
        - 0
        - 0
      augmented: true
    caption: Two leading 1s and one zero row give rank 2 with x₃ free.
```
