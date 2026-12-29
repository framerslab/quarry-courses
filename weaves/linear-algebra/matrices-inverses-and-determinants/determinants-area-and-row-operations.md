---
id: "68d26c9f-8908-5f35-9dd1-b6aa8775fdcf"
slug: determinants-area-and-row-operations
title: Determinants as signed volume
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Determinants as signed volume

## In plain words

Picture zooming, shearing, or mirroring a unit square on a photograph: the area grows or shrinks by a scale factor, flips orientation when mirrored, or collapses flat to a line when squashed. The **determinant** det(A) of a square n × n matrix A is that signed factor by which the transformation x ↦ Ax scales n-dimensional area or volume, with a negative sign indicating an orientation flip. Three defining rules (det(I) = 1, row swaps negate det, and linearity in each row) let Gaussian elimination compute any determinant cleanly and test singularity: A is singular if and only if det(A) = 0.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 3
    - 1
    - Ae₁
  - - 0
    - 0
    - 1
    - 2
    - Ae₂
  guides:
  - - 3
    - 1
    - 4
    - 3
  - - 1
    - 2
    - 4
    - 3
  angle: []
caption: The unit square maps to a parallelogram of area |det(A)| = 3(2) − 1(1) = 5.
```

![Ae₁ from (0, 0) to (3, 1). Ae₂ from (0, 0) to (1, 2). Dashed guides: (3, 1) to (4, 3); (1, 2) to (4, 3).](./assets/diagrams/determinants-area-and-row-operations-picture-1.svg)

## Why it works

Those three row-operation rules directly capture signed area and volume: on a 2D parallelogram, shearing one edge parallel to the other keeps base and height (hence area) unchanged, scaling an edge by c scales area by |c| (and reverses orientation if c < 0), and swapping the two edges reflects orientation. Together with the normalization det(I) = 1 (which fixes the unit cube to volume 1 and rules out rescaled multiples such as 2 det(A)), these properties determine the determinant uniquely and imply every other rule, including det(AB) = det(A) det(B), while elimination computes det(A) without the factorial explosion of cofactor formulas.

## The rule

For square n × n matrices A and B: (1) det(Iₙ) = 1. (2) Swapping two rows negates det(A). (3) The determinant is linear in each row separately: holding all other rows fixed, adding two vectors in row i splits det(A) into the sum of two determinants (one with each vector in row i), and scaling row i by c scales det(A) by c (so scaling all n rows gives det(cA) = cⁿ det(A)). (4) Adding a multiple of one row to another leaves det(A) unchanged. (5) For any triangular matrix, det(A) equals the product of its diagonal entries. (6) det(AB) = det(A) det(B), det(A^{T}) = det(A), and A is invertible if and only if det(A) ≠ 0.

## How to do it

1. Reduce square matrix A to upper-triangular form U using row swaps and row replacements (avoiding row scaling, or tracking any nonzero scaling factor c ≠ 0 explicitly).
2. Count the number s of row swaps performed.
3. Multiply all n diagonal entries of U together (including any zero) to obtain det(U).
4. Multiply by (−1)^{s} (and divide by any nonzero scalar factors you multiplied into rows during reduction) to get det(A).
5. Conclude A is singular if det(A) = 0 and invertible if det(A) ≠ 0.

## Table

```quarry-table
head:
- Elementary row operation
- Effect on det(A)
- Geometric meaning
rows:
- - Row replacement Rᵢ ← Rᵢ + cRⱼ
  - Unchanged (× 1)
  - Shearing preserves area and volume
- - Row swap Rᵢ ↔ Rⱼ
  - Multiplies by −1
  - Reflection flips orientation
- - Row scaling Rᵢ ← cRᵢ (c ≠ 0)
  - Multiplies by c
  - Scaling one axis by c ≠ 0 multiplies ordinary volume by |c| (signed volume by c, reversing orientation if c < 0)
```

## Worked example

```quarry-example
id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/example
title: Computing a 3 × 3 determinant by elimination
q: Compute det(A) for A = [0, 2, 1; 1, −1, 3; 2, 0, 5] using row operations.
steps:
- do: Swap R₁ ↔ R₂ to get [1, −1, 3; 0, 2, 1; 2, 0, 5], recording 1 swap (factor −1).
  because: Moving a nonzero pivot into row 1 avoids division by zero and flips the determinant's sign once.
- do: Apply R₃ ← R₃ − 2R₁ to obtain [1, −1, 3; 0, 2, 1; 0, 2, −1].
  because: Subtracting 2 = 2/1 times row 1 clears the entry 2 below pivot 1 in column 1, and row replacement never changes the determinant.
- do: Apply R₃ ← R₃ − R₂ to reach upper-triangular U = [1, −1, 3; 0, 2, 1; 0, 0, −2].
  because: Both row 2 and row 3 have 2 in column 2, so subtracting R₂ from R₃ clears the column-2 entry to 0 and leaves −1 − 1 = −2 in column 3; row replacement preserves det, and U's diagonal product is 1 · 2 · (−2) = −4.
- do: 'Multiply by (−1)¹ for the one swap: det(A) = (−1)(−4) = 4.'
  because: Undo the single sign flip from step 1.
a: det(A) = 4
check: 'Verify by a second elimination path: swap R₁ ↔ R₃ (1 swap, factor −1) to get [2, 0, 5; 1, −1, 3; 0, 2, 1], apply R₂ ← R₂ − [[1|2]]R₁ to get row 2 equal to [0, −1, [[1|2]]], then R₃ ← R₃ + 2R₂ to get row 3 equal to [0, 0, 2]; the diagonal product is 2(−1)(2) = −4, and (−1)¹(−4) = 4.'
```

## The trap

Writing det(cA) = c det(A) or det(A + B) = det(A) + det(B). Scaling an n × n matrix scales all n rows, giving cⁿ det(A), and determinants do not distribute across matrix addition.

## Other ways to see it

```quarry-ways
- label: As signed area and volume
  text: '|det(A)| is the area (2D) or volume (3D) of the image of the unit cube. When det(A) ≠ 0, the sign of det(A) (not the nonnegative magnitude |det(A)|) distinguishes preserved orientation (det(A) > 0, right-handed axes stay right-handed) from reversed orientation (det(A) < 0, axes are mirrored); when det(A) = 0, the image collapses to a lower dimension with zero area or volume.'
- label: As pivot product after elimination
  text: When PA = LU, det(P) det(A) = det(L) det(U) = 1 · (u₁₁u₂₂...uₙₙ), so det(A) = (−1)^{swaps} ∏ uᵢᵢ.
- label: As dependent vs independent 2 × 2 rows
  text: A 2 × 2 matrix has det(A) = 0 exactly when its two row vectors are linearly dependent (one row is a scalar multiple of the other, covering two parallel lines, two vertical lines, coincident lines, and zero rows), so the system cannot have a unique solution.
  visual:
    kind: graph
    params:
      fn: line
      m: 0.5
      c: 1
      compare:
        fn: line
        m: 0.5
        c: -1
      xr:
      - -4
      - 4
      yr:
      - -4
      - 4
    caption: Parallel lines y = 0.5x + 1 (solid) and y = 0.5x − 1 (dashed) have proportional coefficient rows [1, −2] and [2, −4], giving det(A) = 0 and no unique intersection.
```

## Ways to say and write it

```quarry-forms
words: If elimination reduces A to upper-triangular U using row replacements, s row swaps, and nonzero row-scaling factors c₁, ..., c_{k}, then det(A) = (−1)^{s} times the product of the diagonal entries of U divided by c₁...c_{k} (with no row scalings, det(A) = (−1)^{s} times the diagonal product of U).
sentence: A square matrix collapses space into a lower dimension if and only if its determinant equals zero.
math:
- det(AB) = det(A) det(B)
- det(cA) = cⁿ det(A)
- det(A⁻¹) = [[1|det(A)]] (when det(A) ≠ 0)
analogy: 'Think of det(A) as the signed zoom factor on a lens: |det(A)| scales area or volume, negative means looking through a mirror, and 0 means the image collapsed into a lower dimension (such as a line or a point in 2D).'
```

## Strategy

```quarry-strategy
title: Computing det(A) by Gaussian elimination
steps:
- Eliminate downward using only row replacements and row swaps.
- Tally every row swap as one sign flip (−1).
- Stop immediately and return 0 if any column produces a zero pivot that cannot be swapped away.
- Otherwise multiply the diagonal entries of U and attach (−1)^{swaps}.
flow:
- ask: Is the matrix already upper or lower triangular?
  "yes": Multiply its main diagonal entries directly.
  "no": Row-reduce to upper-triangular U while counting row swaps.
```

## Common mistakes

```quarry-counter
- wrong: det(2A) = 2 det(A) for a 3 × 3 matrix A.
  why: "2A multiplies every row of A by 2, contributing three factors of 2."
  right: det(2A) = 2³ det(A) = 8 det(A).
- wrong: det(A + B) = det(A) + det(B).
  why: 'Take A = I₂ and B = I₂: det(2I₂) = 4, whereas det(I₂) + det(I₂) = 1 + 1 = 2.'
  right: Add A + B first, then compute the determinant.
```

## Tips

- Always look for a zero row, proportional rows, or an already triangular matrix before computing.
- Track row swaps with tally marks so you never drop a minus sign.

## Reminders

```quarry-remind
- skill: Matrix inverses and LU factorization
  text: When A = LU with no row swaps, det(A) is the product of all n diagonal entries of U (including any zero on the diagonal).
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/ladder/signed-area-of-2x2-columns
  title: Signed area and orientation flip
  q: Find det([3, 1; 1, 2]) and det([1, 3; 2, 1]), and explain the sign change.
  steps:
  - do: det([3, 1; 1, 2]) = 3(2) − 1(1) = 5.
    because: Positive 5 means area 5 with standard counterclockwise orientation.
  - do: det([1, 3; 2, 1]) = 1(1) − 3(2) = −5.
    because: Swapping two columns negates the determinant, reflecting orientation while keeping area 5.
  a: "5 and −5 (same area 5, opposite orientation)"
  check: Rotating the first edge ⟨3, 1⟩ by 90° counterclockwise gives the perpendicular vector ⟨−1, 3⟩ of the same length (base). Dotting ⟨−1, 3⟩ with the second edge ⟨1, 2⟩ multiplies that base length by the second edge's signed perpendicular component (height), giving (−1)(1) + 3(2) = 5 for the signed area before the swap and −5 after reversing the two edges.
- id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/ladder/scaling-a-3x3-matrix-determinant
  title: Determinant of a scaled matrix cA
  q: If A is a 3 × 3 matrix with det(A) = 4, compute det(2A).
  steps:
  - do: Recognize that 2A multiplies all 3 rows of A by 2.
    because: Each scaled row multiplies the determinant by 2.
  - do: Compute det(2A) = 2³ det(A) = 8 · 4 = 32.
    because: Doubling every side of a 3D box multiplies its volume by 2³ = 8.
  a: "32"
  check: det(2I₃) = 2 · 2 · 2 = 8, and det(2A) = det(2I₃) det(A) = 8 · 4 = 32.
- id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/ladder/product-and-inverse-determinants
  title: Using det(AB) = det(A) det(B)
  q: Given n × n matrices with det(A) = 5 and det(B) = −3, find det(A^{T}B⁻¹).
  steps:
  - do: Use det(A^{T}) = det(A) = 5 and det(B⁻¹) = [[1|det(B)]] = −[[1|3]].
    because: Transposing preserves the determinant and inverting takes its reciprocal.
  - do: 'Multiply: det(A^{T}B⁻¹) = 5 · (−[[1|3]]) = −[[5|3]].'
    because: The determinant of a product equals the product of the determinants.
  a: −[[5|3]]
  check: Multiplying back by det(B) = −3 recovers (−[[5|3]])(−3) = 5 = det(A^{T}).
- id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/ladder/singularity-parameter-test
  title: Finding when a matrix is singular
  q: For which value of k is A = [k, 4; 3, 6] singular?
  steps:
  - do: Compute det(A) = 6k − 12.
    because: Apply the 2 × 2 determinant rule ad − bc = k(6) − 4(3) = 6k − 12.
  - do: Solve 6k − 12 = 0 to get k = 2.
    because: Setting det(A) = 0 gives 6k − 12 = 0, so adding 12 gives 6k = 12 and dividing by 6 gives k = 2.
  a: k = 2
  check: det([2, 4; 3, 6]) = 12 − 12 = 0.
```

## Flash cards

```quarry-flash
- id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/flash/det-3a-for-4x4
  q: If A is 4 × 4 and det(A) = 2, what is det(3A)?
  a: "3⁴ · 2 = 81 · 2 = 162."
- id: linear-algebra/matrices-inverses-and-determinants/determinants-area-and-row-operations/flash/effect-of-row-swap-on-det
  q: How does swapping two rows of A affect det(A)?
  a: It multiplies det(A) by −1.
```
