---
id: "5a2e7077-338e-59a5-bcab-5ded01154d3e"
slug: linear-transformations-and-matrices
title: Linear transformations and matrices
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Linear transformations and matrices

## In plain words

A **linear transformation** T: ℝⁿ → ℝ^{m} satisfies T(u + v) = T(u) + T(v) and T(cu) = cT(u) for all vectors and scalars. Every linear map on ℝⁿ is uniquely encoded by its **standard matrix** A = [T(e₁) ... T(eₙ)] via T(x) = Ax, linking geometric motions (scaling, rotation, reflection, shear) to matrix algebra, composition to matrix products, **kernel** to N(A), and **range** to C(A).

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 2
    - 1
    - v
  - - 0
    - 0
    - -1
    - 2
    - Rv
  guides:
  - - 2
    - 0
    - 2
    - 1
  - - 0
    - 1
    - 2
    - 1
  - - -1
    - 0
    - -1
    - 2
  - - 0
    - 2
    - -1
    - 2
  angle: []
caption: Matrix R = [0, −1; 1, 0] rotates v = ⟨2, 1⟩ by 90° counterclockwise to Rv = ⟨−1, 2⟩.
```

![v from (0, 0) to (2, 1). Rv from (0, 0) to (−1, 2). Dashed guides: (2, 0) to (2, 1); (0, 1) to (2, 1); (−1, 0) to (−1, 2); (0, 2) to (−1, 2).](./assets/diagrams/linear-transformations-and-matrices-picture-1.svg)

## Why it works

The standard-matrix rule A = [T(e₁) ... T(eₙ)] works because any input x = ⟨x₁, ..., xₙ⟩ writes as x₁e₁ + ... + xₙeₙ, and linearity carries those same weights straight through to T(x) = x₁T(e₁) + ... + xₙT(eₙ) = Ax. Once you see matrices as geometric actions rather than static number grids, matrix multiplication becomes composing motions, for a 2 × 2 matrix |det(A)| is the area scale factor (while det(A) > 0 preserves orientation, det(A) < 0 reverses it, and det(A) = 0 collapses area), and one-to-one or onto properties reduce immediately to checking pivots.

## The rule

T: ℝⁿ → ℝ^{m} is linear if and only if T(cu + dv) = cT(u) + dT(v) for all u, v ∈ ℝⁿ and c, d ∈ ℝ (which forces T(0) = 0). Its unique standard matrix is A = [T(e₁) T(e₂) ... T(eₙ)]. T is one-to-one (injective) iff ker(T) = N(A) = {0} (rank = n), and onto (surjective) iff range(T) = C(A) = ℝ^{m} (rank = m). Composing T (matrix A) followed by S (matrix B) has standard matrix BA.

## How to do it

1. To test whether a formula T is linear, check T(0) = 0 first, then verify T(u + v) = T(u) + T(v) and T(cu) = cT(u).
2. To build the standard matrix A of linear T: ℝⁿ → ℝ^{m}, evaluate T(e₁), T(e₂), ..., T(eₙ) and place them as the columns of A.
3. To compose two linear maps (apply T first, then S), multiply their matrices in right-to-left order: B · A.
4. Find ker(T) by solving Ax = 0 and range(T) by taking the column space C(A).
5. Test one-to-one via r = n (no free variables) and onto via r = m (pivot in every row).

## Table

```quarry-table
head:
- "2D geometric map"
- Standard matrix A
- det(A)
- Geometric effect
rows:
- - Scale by (sₓ, s_{y})
  - '[sₓ, 0; 0, s_{y}]'
  - sₓ · s_{y}
  - Multiplies the x- and y-coordinates by sₓ and s_{y}, respectively (stretching, compressing, reversing, or collapsing)
- - Rotate CCW by θ
  - '[cos θ, −sin θ; sin θ, cos θ]'
  - "1"
  - Preserves lengths and orientation
- - Reflect across x-axis
  - '[1, 0; 0, −1]'
  - −1
  - Flips y-sign and orientation
- - Horizontal shear by k
  - '[1, k; 0, 1]'
  - "1"
  - Tilts vertical lines when k ≠ 0 (leaves them vertical if k = 0), keeps area
- - Project onto x-axis
  - '[1, 0; 0, 0]'
  - "0"
  - Collapses plane onto x-axis
```

## Worked example

```quarry-example
id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/example
title: Building a standard matrix and composing with rotation
q: Find the standard matrix A of T(x, y) = ⟨2x − y, x + 3y⟩, then find the matrix of T followed by a 90° counterclockwise rotation R.
steps:
- do: Rewrite T(x, y) = ⟨2x − y, x + 3y⟩ = x⟨2, 1⟩ + y⟨−1, 3⟩, confirm T is linear, and read the basis images T(1, 0) = ⟨2, 1⟩ and T(0, 1) = ⟨−1, 3⟩ to form A = [2, −1; 1, 3].
  because: Writing T(x, y) as x⟨2, 1⟩ + y⟨−1, 3⟩ shows T(cu + dv) = cT(u) + dT(v) for all vectors u, v and scalars c, d, so T is linear and its action on every input is uniquely determined by the columns T(e₁) and T(e₂).
- do: 'Write the 90° CCW rotation matrix: R(1, 0) = ⟨0, 1⟩ and R(0, 1) = ⟨−1, 0⟩, giving R = [0, −1; 1, 0].'
  because: cos 90° = 0 and sin 90° = 1.
- do: 'Multiply in right-to-left order (T first, R second): RA = [0, −1; 1, 0] [2, −1; 1, 3] = [−1, −3; 2, −1].'
  because: R(T(x)) = R(Ax) = (RA)x.
a: A = [2, −1; 1, 3] and composite matrix RA = [−1, −3; 2, −1]
check: 'Check both basis vectors: T(e₁) = ⟨2, 1⟩ (col 1 of A), then R(⟨2, 1⟩) = ⟨−1, 2⟩ (col 1 of RA); T(e₂) = ⟨−1, 3⟩ (col 2 of A), then R(⟨−1, 3⟩) = ⟨−3, −1⟩ (col 2 of RA). Matching on the basis {e₁, e₂} verifies A and RA on every vector in ℝ².'
```

## The trap

Multiplying composed transformations in left-to-right order (AB instead of BA) when T happens first and S happens second, or forgetting that T(x) = Ax + b with b ≠ 0 is affine rather than linear.

## Other ways to see it

```quarry-ways
- label: As tracking the basis arrows
  text: On ℝ², writing x = x₁e₁ + x₂e₂ and using linearity forces T(x) = x₁T(e₁) + x₂T(e₂), so the two basis images determine T everywhere; in general on ℝⁿ, all n standard basis images T(e₁), ..., T(eₙ) determine T everywhere.
- label: As linear scaling vs affine shift
  text: A 1D linear transformation T(x) = ax scales (and for a < 0 reflects) the line while keeping T(0) = 0; adding a nonzero constant shift produces an affine map T(x) = ax + b with T(0) = b ≠ 0, which is not linear.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 0
      compare:
        fn: line
        m: 2
        c: 2
      xr:
      - -3
      - 3
      yr:
      - -4
      - 6
      points:
      - - 0
        - 0
        - (0, 0)
      - - 0
        - 2
        - (0, 2)
    caption: Linear map y = 2x (solid) fixes (0, 0); adding a vertical shift gives affine map y = 2x + 2 (dashed) with T(0) = 2 ≠ 0.
- label: As kernel and range
  text: ker(T) = N(A) reveals what T collapses to zero; range(T) = C(A) reveals every output T can reach.
```

## Ways to say and write it

```quarry-forms
words: 'For a linear map T: ℝⁿ → ℝ^{m}, the columns of T''s standard matrix are the images of the n standard basis vectors.'
sentence: Composing linear transformations multiplies their matrices in right-to-left order.
math:
- A = [T(e₁) T(e₂) ... T(eₙ)]
- ker(T) = N(A), range(T) = C(A)
- dim ker(T) + dim range(T) = n
analogy: A standard matrix is a stencil built from the n output strokes T(e₁), ..., T(eₙ) (the two output strokes T(e₁) and T(e₂) on ℝ²) that determines every output in the space.
```

## Strategy

```quarry-strategy
title: Finding and composing standard matrices
steps:
- Feed e₁ = ⟨1, 0, ...⟩, e₂ = ⟨0, 1, ...⟩, ... into T.
- Stack the outputs side by side as the columns of A.
- Verify A on every standard basis vector e₁, ..., eₙ (not a single sample vector), confirming Aeⱼ = T(eⱼ) for each j.
- For S after T, multiply B · A with the first transformation on the right.
flow:
- ask: Does T(0) equal 0?
  "yes": 'Test linearity T(cu + dv) = cT(u) + dT(v): if it fails (for example, T(x) = x² fixes 0 yet fails T(2) = 2T(1)), stop because T is nonlinear; only when linearity holds, build A = [T(e₁) ... T(eₙ)].'
  "no": 'Stop: T is not linear (a translation x ↦ x + b with b ≠ 0 is affine, not linear; it is linear only when b = 0, which gives the identity).'
```

## Common mistakes

```quarry-counter
- wrong: To apply shear S first and then rotation R, multiply SR.
  why: (SR)x = S(Rx) applies R first and S second, the reverse order.
  right: 'Put the first transformation on the right: (RS)x = R(Sx).'
```

## Tips

- Verify a composite matrix BA by applying T then S to every standard basis vector e₁, ..., eₙ and checking that the outputs match the columns of BA.
- Remember: injective ⇔ ker(T) = {0} (r = n), and surjective ⇔ range(T) = ℝ^{m} (r = m).

## Reminders

```quarry-remind
- skill: Four subspaces and rank-nullity
  text: Kernel and range of T(x) = Ax are literally N(A) and C(A), obeying dim ker(T) + dim range(T) = n.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/ladder/translation-is-not-linear
  title: Why a shift is not linear
  q: Is F(x, y) = ⟨x + 1, 2y⟩ a linear transformation from ℝ² to ℝ²?
  steps:
  - do: 'Test the zero vector: F(0, 0) = ⟨1, 0⟩ ≠ ⟨0, 0⟩.'
    because: Every linear transformation must map 0 to 0.
  - do: Conclude F is not linear.
    because: Constant shifts break both T(0) = 0 and T(u + v) = T(u) + T(v).
  a: No, because F(0, 0) = ⟨1, 0⟩ ≠ ⟨0, 0⟩
  check: Also F(2⟨1, 0⟩) = ⟨3, 0⟩ ≠ 2F(1, 0) = ⟨4, 0⟩.
- id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/ladder/horizontal-shear-action
  title: Applying a horizontal shear
  q: Apply the horizontal shear matrix S = [1, 2; 0, 1] to v = ⟨3, 2⟩ and check its determinant.
  steps:
  - do: Compute Sv = [1, 2; 0, 1] ⟨3, 2⟩ = ⟨3 + 4, 2⟩ = ⟨7, 2⟩.
    because: Horizontal shear slides x by 2y while keeping height y fixed.
  - do: Compute det(S) = 1(1) − 2(0) = 1.
    because: Shearing preserves area and orientation.
  a: Sv = ⟨7, 2⟩ and det(S) = 1
  check: 'For Sv: height stays 2 while the x-coordinate shifts by 2(2) = 4, giving ⟨3 + 4, 2⟩ = ⟨7, 2⟩. For det(S): the unit-square edges e₁, e₂ map to ⟨1, 0⟩ and ⟨2, 1⟩, enclosing signed area +1 = det(S).'
- id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/ladder/kernel-and-range-of-r3-to-r2-map
  title: Kernel, range, one-to-one, and onto
  q: For T(x, y, z) = ⟨x + y, y + z⟩, find its standard matrix A, ker(T), and state whether T is one-to-one or onto ℝ².
  steps:
  - do: Columns are T(e₁) = ⟨1, 0⟩, T(e₂) = ⟨1, 1⟩, T(e₃) = ⟨0, 1⟩, giving A = [1, 1, 0; 0, 1, 1] with rank r = 2.
    because: Both rows have pivots (r = m = 2), so range(T) = ℝ² (onto).
  - do: 'Subtract row 2 from row 1 to get RREF [1, 0, −1; 0, 1, 1], which reads x − z = 0 and y + z = 0, so x = z and y = −z, giving ker(T) = {z⟨1, −1, 1⟩ : z ∈ ℝ} = span{⟨1, −1, 1⟩} ≠ {0} (not one-to-one).'
    because: Solving the RREF equations in terms of the free variable z yields all vectors z⟨1, −1, 1⟩ in ker(T), and a nontrivial kernel means multiple inputs collapse to the same output.
  a: A = [1, 1, 0; 0, 1, 1]; ker(T) = span{⟨1, −1, 1⟩}; onto ℝ² but not one-to-one
  check: 'Checking the standard basis verifies A: Ae₁ = ⟨1, 0⟩ = T(e₁), Ae₂ = ⟨1, 1⟩ = T(e₂), and Ae₃ = ⟨0, 1⟩ = T(e₃). Because T(e₁) = ⟨1, 0⟩ and T(e₃) = ⟨0, 1⟩ span ℝ², range(T) = ℝ² (onto, dim 2). By Rank-Nullity, dim ker(T) = 3 − 2 = 1, and since the nonzero input ⟨1, −1, 1⟩ satisfies T(1, −1, 1) = ⟨1 − 1, −1 + 1⟩ = ⟨0, 0⟩, span{⟨1, −1, 1⟩} is the full kernel (so T is not one-to-one).'
- id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/ladder/reflect-across-line-y-equals-x
  title: Standard matrix of reflection across y = x
  q: Find the standard matrix for reflection across the diagonal line y = x in ℝ².
  steps:
  - do: 'Reflection swaps coordinates: T(1, 0) = ⟨0, 1⟩ and T(0, 1) = ⟨1, 0⟩.'
    because: Swapping (x, y) to (y, x) reflects across y = x because the midpoint ([[x + y|2]], [[x + y|2]]) lies on y = x and the displacement ⟨y − x, x − y⟩ = (y − x)⟨1, −1⟩ is perpendicular to the line's direction ⟨1, 1⟩.
  - do: 'Stack both columns: A = [0, 1; 1, 0].'
    because: The images T(e₁) and T(e₂) form columns 1 and 2 of the standard matrix A; A is orthogonal with A^{T}A = I and det(A) = 0 − 1 = −1, confirming an orientation-reversing reflection across y = x (whereas det = −1 alone only shows orientation reversal, not a reflection).
  a: A = [0, 1; 1, 0]
  check: A⟨1, 1⟩ = ⟨1, 1⟩ verifies that A fixes the mirror axis y = x, and A⟨1, −1⟩ = ⟨−1, 1⟩ = −⟨1, −1⟩ verifies that A negates the perpendicular direction, confirming reflection across y = x (with A² = I₂).
```

## Flash cards

```quarry-flash
- id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/flash/columns-of-standard-matrix
  q: 'How do you build the standard matrix A of a linear transformation T: ℝⁿ → ℝ^{m}?'
  a: Place T(e₁), T(e₂), ..., T(eₙ) as the columns of A.
- id: linear-algebra/vector-spaces-and-transformations/linear-transformations-and-matrices/flash/injective-kernel-criterion
  q: What kernel condition proves a linear transformation T is one-to-one?
  a: ker(T) = {0} (equivalently, rank(A) = n with zero free variables).
```
