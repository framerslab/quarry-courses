---
id: "3b50f4d7-967d-5242-865f-ed0280dc038e"
slug: overview
title: Matrices, inverses, and determinants
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/matrices-inverses-and-determinants
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - matrix-multiplication-and-transposes
  - inverses-elementary-matrices-and-lu
  - determinants-area-and-row-operations
  - cofactor-expansion-and-cramers-rule
---

# Matrices, inverses, and determinants

## The story

Matrices do far more than store coefficients of equations: they multiply to compose linear operations, factor into triangular pieces as PA = LU (or A = LU when no row swaps are needed) for fast repeated solves, and for square matrices carry a single number, the determinant det(A), that measures signed area or volume scaling and is nonzero precisely when a two-sided inverse A⁻¹ exists.

## In picture-book words

```quarry-eli5
text: |-
  Think of a matrix as a compact machine that takes an input vector and outputs a new vector. Feeding the output of machine B straight into machine A builds one combined machine AB, though running A before B usually gives a different result than B before A.

  When a square machine never sends distinct inputs to the same output, you can build a two-sided undo machine A⁻¹ that recovers every input. Recording elimination steps splits A (or PA after any needed row swaps, as in A = [0, 1; 1, 0]) into two triangular machines L and U so solving for ten different right-hand sides stays fast.

  The determinant is a square n × n machine's signed n-dimensional volume meter: its magnitude |det(A)| tells you the exact factor by which the matrix scales n-dimensional volumes (planar areas for 2 × 2, 3D volumes for 3 × 3—whereas 2I₃ has det = 8 and scales 3D volumes by 8 while scaling planar areas by 4), its sign tracks whether orientation is preserved or flipped, and 0 means the machine collapsed space into a lower dimension and has no inverse.
visual:
  kind: compose
  params:
    x: v
    inner: 'B: apply B'
    mid: Bv
    outer: 'A: apply A'
    out: A(Bv) = (AB)v
  caption: Matrix multiplication AB applies B first and A second so (AB)v = A(Bv).
```

## The plan

```quarry-plan
know:
- 'Product AB exists only when A''s column count matches B''s row count: (m × p)(p × n) produces an m × n matrix, and AB ≠ BA in general.'
- 'Transpose swaps rows and columns and reverses products: (AB)^{T} = B^{T}A^{T}.'
- 'Square matrix A is invertible when AA⁻¹ = A⁻¹A = I; for invertible square matrices A and B of the same size, their product inverts in reverse order: (AB)⁻¹ = B⁻¹A⁻¹.'
- LU factorization writes A = LU (so Ax = b splits into Lc = b and Ux = c), or PA = LU with row swaps (so Ax = b splits into Lc = Pb and Ux = c).
- Determinant det(A) measures signed area or volume scaling; A is invertible if and only if det(A) ≠ 0.
rebuild:
- "2 × 2 inverse formula. First check ad − bc; if ad − bc = 0, no inverse exists. Otherwise swap the diagonal entries, negate the off-diagonal entries, divide by ad − bc, and verify that the product with A equals I₂."
- Determinant via elimination. Reduce A to upper-triangular U while counting row swaps s and recording any nonzero row-scaling factors c₁, ..., c_{k}; multiply all n diagonal entries of U (including any zero), divide by the product of those scaling factors, and multiply by (−1)^{s}.
sheet:
- "2 × 2 inverse: for A = [a, b; c, d] with ad − bc ≠ 0, A⁻¹ = [[1|ad − bc]] [d, −b; −c, a]."
- 'Determinant product rule (for n × n matrices A and B): det(AB) = det(A) det(B) and det(A^{T}) = det(A).'
- 'Scalar multiple on an n × n matrix: det(cA) = cⁿ det(A).'
- 'Adjugate inverse (when det(A) ≠ 0): A⁻¹ = [[1|det(A)]] adj(A), where adj(A) = C^{T}.'
- 'Cramer''s rule: xᵢ = [[det(Aᵢ)|det(A)]] when det(A) ≠ 0.'
devices:
- Inner dimensions must match to multiply; outer dimensions give the product's shape.
- 'Socks-and-shoes rule: both transposes and inverses reverse product order.'
- Row additions never change det(A); row swaps flip its sign.
```

## Refreshers

```quarry-refresh
id: linear-algebra/matrices-inverses-and-determinants/refresh/triangular-back-substitution
title: Solving a triangular system
plain: Think of a triangular system like a row of dominoes where the first clue stands alone and each next clue depends only on answers you already know. An upper-triangular system has only zeros below its main diagonal, so the bottom equation involves at most the last unknown; when every diagonal entry is nonzero, solving from bottom to top (back-substitution) determines every variable uniquely in one pass without further elimination, while a zero on the diagonal may leave a variable undetermined or expose inconsistency.
why: 'Elimination is performed once to factor an invertible matrix as A = LU (or PA = LU when row swaps are needed); after that upfront factorization, each subsequent right-hand side b avoids a fresh elimination and takes only two triangular solves with nonzero diagonals: forward substitution for Lc = b (or Lc = Pb), where the first equation determines the first unknown and each next row introduces one new unknown, followed by back-substitution for Ux = c.'
steps:
- 'The problem: solve 2x + 3y = 12 and 4y = 8.'
- 'Solve the bottom equation first: 4y = 8 gives y = 2.'
- 'Substitute y = 2 into the top equation: 2x + 3(2) = 12, so 2x + 6 = 12.'
- 'Subtract 6 and divide by 2: 2x = 6 gives x = 3.'
- 'Check: 2(3) + 3(2) = 12 and 4(2) = 8.'
tryit:
- id: linear-algebra/matrices-inverses-and-determinants/refresh/triangular-back-substitution/try/forward-substitution-lower
  q: Solve the lower-triangular system c₁ = 5 and 2c₁ + c₂ = 13.
  a: c₁ = 5 and c₂ = 3, because 2(5) + c₂ = 13 gives c₂ = 3.
- id: linear-algebra/matrices-inverses-and-determinants/refresh/triangular-back-substitution/try/back-substitution-upper-3x3
  q: Solve x + y + z = 6, y + 2z = 7, and 3z = 9.
  a: z = 3, y = 1, x = 2, working upward from 3z = 9.
counter:
- wrong: Solve an upper-triangular system starting from the top row.
  why: In a nonsingular upper-triangular system, the top row can involve several unknowns while working from bottom to top introduces only one still-unknown variable at each equation.
  right: Start at the bottom row for upper-triangular systems and at the top row for lower-triangular systems.
tips:
- Lower triangular runs top-down (forward); upper triangular runs bottom-up (backward).
- Each step plugs already-known numbers into one equation.
visual:
  kind: matrix_grid
  params:
    heading: Upper triangular U
    labels:
    - x
    - "y"
    - rhs
    rows:
    - - 2
      - 3
      - 12
    - - 0
      - 4
      - 8
    augmented: true
  caption: Zero in the lower-left corner lets row 2 solve y = 2 immediately.
```

```quarry-refresh
id: linear-algebra/matrices-inverses-and-determinants/refresh/parallelogram-area-and-orientation
title: Area of a parallelogram in the plane
plain: 'Picture a flat rectangle sliced into thin horizontal strips and sheared parallel to its base: sliding the top edge sideways changes the tilt while keeping the base length and perpendicular height fixed, so the area stays unchanged. A parallelogram with base length b and perpendicular height h has area b · h; when one edge lies on the x-axis from (0, 0) to (a, 0) and the other edge runs to (c, d), its base is |a|, its perpendicular height is |d|, and its area equals |ad|.'
why: For any two nonzero edge vectors u = ⟨a, c⟩ and v = ⟨b, d⟩ (requiring u ≠ 0 and v ≠ 0), rotating u by 90° counterclockwise gives the perpendicular vector ⟨−c, a⟩ of length ||u||, and dividing by ||u|| yields the unit normal n = ⟨−c, a⟩ / ||u||. Its dot product with v is the signed perpendicular height n · v = (ad − bc) / ||u|| = ||v|| sin θ (where θ is the oriented counterclockwise angle from u to v). Multiplying base ||u|| by signed height (ad − bc) / ||u|| yields ad − bc, so the 2 × 2 determinant directly extends base times height while its sign tracks counterclockwise vs clockwise orientation; when u = 0 or v = 0, both the area and ad − bc equal 0.
steps:
- 'The problem: find the area of the parallelogram with vertices (0, 0), (4, 0), (1, 3), and (5, 3).'
- 'Read the horizontal base along the x-axis: base = 4.'
- 'Read the vertical height to (1, 3): height = 3.'
- 'Multiply base by height: 4 · 3 = 12.'
- 'Check: the sheared parallelogram has the exact same area as a 4 × 3 rectangle, 12.'
tryit:
- id: linear-algebra/matrices-inverses-and-determinants/refresh/parallelogram-area-and-orientation/try/area-of-sheared-parallelogram
  q: Find the area of the parallelogram formed by ⟨5, 0⟩ and ⟨2, 4⟩.
  a: "20, because base 5 times height 4 equals 20 (horizontal shear keeps area unchanged)."
- id: linear-algebra/matrices-inverses-and-determinants/refresh/parallelogram-area-and-orientation/try/zero-area-parallel-vectors
  q: What is the area of the parallelogram formed by ⟨2, 1⟩ and ⟨4, 2⟩?
  a: "0, because the two vectors lie on the same line and enclose no area."
counter:
- wrong: Multiply the lengths of the two sides of a tilted parallelogram to get its area.
  why: Side times side only equals area when the angle between the sides is 90°.
  right: Multiply base by perpendicular height (or compute |ad − bc|).
tips:
- Shearing a rectangle parallel to its base changes its tilt but never its area.
- When two edge vectors become parallel, area drops to 0.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 0
      - a
    - - 0
      - 0
      - 1
      - 3
      - b
    guides:
    - - 1
      - 0
      - 1
      - 3
    - - 4
      - 0
      - 5
      - 3
    - - 1
      - 3
      - 5
      - 3
    angle: []
  caption: Base 4 and height 3 give a parallelogram of area 12 regardless of the horizontal shear.
```

## Vocabulary

```quarry-vocab
- id: linear-algebra/matrices-inverses-and-determinants/term/matrix-product
  term: matrix product
  pronunciation: MAY-triks PROD-ukt
  plain: The m × n matrix AB formed from an m × p matrix A and a p × n matrix B whose (i, j) entry equals row i of A dotted with column j of B.
  like: Applying two assembly-line steps in sequence and summarizing the combined effect in one table.
  example: Multiplying a 3 × 2 matrix by a 2 × 4 matrix produces a 3 × 4 matrix.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Shape A
        - m × p
      - - Shape B
        - p × n (inner p)
      - - Product AB
        - m × n
    caption: Matching inner dimensions p collapse to leave an m × n product.
- id: linear-algebra/matrices-inverses-and-determinants/term/transpose
  term: transpose
  pronunciation: TRANZ-pohz
  plain: The matrix A^{T} formed by flipping A across its main diagonal so row i of A becomes column i of A^{T}, turning an m × n matrix into an n × m matrix.
  like: Pivoting a spreadsheet so rows become columns and columns become rows.
  example: If A has rows [1, 2, 3] and [4, 5, 6], then A^{T} has columns ⟨1, 2, 3⟩ and ⟨4, 5, 6⟩.
  visual:
    kind: value_rows
    params:
      headings:
      - Matrix
      - Shape
      - (i, j) entry
      rows:
      - - A
        - m × n
        - aᵢⱼ
      - - A^T
        - n × m
        - aⱼᵢ
      - - (AB)^T
        - p × m
        - ∑ b(k,i)a(j,k)
      focus:
      - 2
    caption: For A (m × n) and B (n × p), transposing swaps indices and gives (AB)^{T} = B^{T}A^{T} of shape p × m with (i, j) entry ∑_{k=1}^{n} b_{k}ᵢaⱼ_{k}.
- id: linear-algebra/matrices-inverses-and-determinants/term/inverse-matrix
  term: inverse matrix
  pronunciation: IN-vers MAY-triks
  plain: For an n × n matrix A, the unique matrix A⁻¹ satisfying AA⁻¹ = A⁻¹A = Iₙ; it exists if and only if A has n pivots (det(A) ≠ 0).
  like: A decryption key that restores every encoded vector back to its exact original input.
  example: The inverse of [1, 2; 3, 5] is [−5, 2; 3, −1].
  visual:
    kind: compose
    params:
      x: x
      inner: A
      mid: b = Ax
      outer: A⁻¹
      out: A⁻¹b = x
    caption: Applying A⁻¹ after A brings every output b = Ax back to x.
- id: linear-algebra/matrices-inverses-and-determinants/term/lu-factorization
  term: LU factorization
  pronunciation: EL-YOO fak-ter-uh-ZAY-shun
  plain: Expressing a matrix A = LU as a lower-triangular matrix L with 1s on its diagonal (recording elimination multipliers) times an upper-triangular matrix U (which need not be in row-echelon form).
  like: Saving the elimination recipe once so new right-hand sides run in seconds.
  example: '[2, 1; 6, 5] = [1, 0; 3, 1] [2, 1; 0, 2].'
  visual:
    kind: matrix_grid
    params:
      heading: Lower factor L
      labels:
      - c₁
      - c₂
      - c₃
      rows:
      - - 1
        - 0
        - 0
      - - 2
        - 1
        - 0
      - - 4
        - 3
        - 1
      augmented: false
    caption: L holds 1s on its diagonal and each elimination multiplier below the diagonal.
- id: linear-algebra/matrices-inverses-and-determinants/term/determinant
  term: determinant
  pronunciation: dih-TER-muh-nunt
  plain: A scalar det(A) defined for every square matrix A that gives the signed volume scaling factor of the linear map x ↦ Ax and equals 0 exactly when A is singular.
  like: An area multiplier with a built-in mirror flag showing whether space got flipped.
  example: For A = [3, 1; 1, 2], det(A) = 3(2) − 1(1) = 5.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 1
        - a₁
      - - 0
        - 0
        - 1
        - 2
        - a₂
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
    caption: Columns ⟨3, 1⟩ and ⟨1, 2⟩ span a parallelogram of signed area det(A) = 5.
- id: linear-algebra/matrices-inverses-and-determinants/term/cofactor
  term: cofactor
  pronunciation: KOH-fak-ter
  plain: The signed minor Cᵢⱼ = (−1)^{i+j} det(Mᵢⱼ) obtained by deleting row i and column j of A, taking the smaller determinant, and applying the checkerboard sign.
  like: Each entry's signed weight when expanding a determinant across one row or column.
  example: At row 1, column 2, (−1)^{1+2} = −1 multiplies the 2 × 2 subdeterminant det(M₁₂), giving C₁₂ = −det(M₁₂).
  visual:
    kind: matrix_grid
    params:
      heading: Checkerboard signs
      labels:
      - c₁
      - c₂
      - c₃
      rows:
      - - 1
        - -1
        - 1
      - - -1
        - 1
        - -1
      - - 1
        - -1
        - 1
      augmented: false
    caption: Cofactor signs alternate +1 and −1 across every row and column.
```
