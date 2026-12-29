---
id: "87b86332-4c21-5498-913f-e1e3d668a2bd"
slug: practice
title: 'Vector spaces and transformations: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vector-spaces-and-transformations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Vector spaces and transformations: practice

## Worked examples

```quarry-examples
- id: linear-algebra/vector-spaces-and-transformations/example/derivative-operator-on-polynomials
  title: Matrix of differentiation on quadratic polynomials
  q: 'For the derivative map T: P₂ → P₂ defined by T(a + bt + ct²) = p''(t) = b + 2ct in the ordered basis B = (1, t, t²), write its 3 × 3 matrix D (whose column j is the coordinate vector [T(bⱼ)]_{B} of the j-th basis image), and find ker(T) and range(T).'
  steps:
  - do: 'Using the differentiation rules (1)'' = 0, (t)'' = 1, and (t²)'' = 2t, evaluate T on each basis element: T(1) = 0 → ⟨0, 0, 0⟩, T(t) = 1 → ⟨1, 0, 0⟩, and T(t²) = 2t → ⟨0, 2, 0⟩.'
    because: Each basis derivative's coordinate vector forms one column of D.
  - do: Assemble D = [0, 1, 0; 0, 0, 2; 0, 0, 0] with rank 2.
    because: Two pivots give rank 2, so dim range(T) = 2 and dim ker(T) = 3 − 2 = 1. Explicitly, the output T(a + bt + ct²) = b + 2ct spans all linear polynomials P₁ as b and c vary over ℝ, and vanishes exactly when b = c = 0, leaving the constant polynomials a (span{1}) in ker(T).
  a: D = [0, 1, 0; 0, 0, 2; 0, 0, 0]; ker(T) = constants (dim 1); range(T) = P₁ (dim 2)
  check: For any polynomial p(t) = a + bt + ct² ∈ P₂ (including lower-degree polynomials and zero, where c, b, or a may be 0) with coordinate vector [p]_{B} = ⟨a, b, c⟩, D⟨a, b, c⟩ = ⟨b, 2c, 0⟩ matches [p']_{B} for p'(t) = b + 2ct. Setting ⟨b, 2c, 0⟩ = ⟨0, 0, 0⟩ forces b = c = 0 with a free, confirming ker(T) = span{1} (all constant polynomials, dim 1), while all outputs ⟨b, 2c, 0⟩ = b⟨1, 0, 0⟩ + 2c⟨0, 1, 0⟩ confirm range(T) = span{1, t} = P₁ (dim 2).
- id: linear-algebra/vector-spaces-and-transformations/example/rank-one-matrix-four-subspaces
  title: Four subspaces of a rank-1 outer product uv^{T}
  q: Let A = ⟨1, 2⟩ ⟨3, −1, 2⟩^{T} = [3, −1, 2; 6, −2, 4]. Find bases for C(A) and C(A^{T}), and state dim N(A) and dim N(A^{T}).
  steps:
  - do: Every column of A is a multiple of u = ⟨1, 2⟩ and every row is a multiple of v = ⟨3, −1, 2⟩, so rank r = 1.
    because: Any nonzero outer product uv^{T} has rank 1.
  - do: Basis of C(A) is {⟨1, 2⟩} (dim 1), basis of C(A^{T}) is {⟨3, −1, 2⟩} (dim 1), dim N(A) = 3 − 1 = 2, and dim N(A^{T}) = 2 − 1 = 1.
    because: Rank-Nullity fixes both nullspace dimensions immediately.
  a: 'C(A): {⟨1, 2⟩}; C(A^{T}): {⟨3, −1, 2⟩}; dim N(A) = 2; dim N(A^{T}) = 1'
  check: For every x ∈ ℝ³, Ax = u(v^{T}x) is a scalar multiple of u = ⟨1, 2⟩ (nonzero when v^{T}x ≠ 0), confirming {⟨1, 2⟩} is a basis of C(A) (dim 1) and Ax = 0 ⇔ v^{T}x = 0 gives dim N(A) = 3 − 1 = 2. Likewise A^{T}y = v(u^{T}y) confirms {⟨3, −1, 2⟩} is a basis of C(A^{T}) (dim 1) and A^{T}y = 0 ⇔ u^{T}y = 0 gives dim N(A^{T}) = 2 − 1 = 1 (spanned by ⟨−2, 1⟩).
```

## Traps

```quarry-traps
- Calling a shifted line or plane (not passing through the origin) a subspace.
- Assuming the union of two subspaces is a subspace when their sum can leave both sets.
- Taking pivot columns from RREF(A) instead of original A as a basis for C(A).
- 'Confusing m and n in the Rank-Nullity Theorem: for an m × n matrix A, the input-space identity is rank(A) + dim N(A) = n (the column count, which equals m only when A is square), while the transpose identity is rank(A) + dim N(A^{T}) = m.'
- Treating a translation T(x) = x + b (with b ≠ 0) as a linear transformation.
- Multiplying composed linear maps left-to-right instead of right-to-left (BA for A first, then B).
```

## Quick checks

```quarry-quick
- id: linear-algebra/vector-spaces-and-transformations/quick/is-plane-through-origin-subspace
  q: 'Is {⟨x, y, z⟩ : 3x − y + 2z = 0} a subspace of ℝ³?'
  a: Yes; it contains 0 and is closed under addition and scalar multiplication (it is N([3, −1, 2])).
- id: linear-algebra/vector-spaces-and-transformations/quick/can-two-vectors-span-r3
  q: Can two vectors ever span ℝ³?
  a: No; any spanning set of 3-dimensional ℝ³ must contain at least 3 vectors.
- id: linear-algebra/vector-spaces-and-transformations/quick/dimension-of-2x3-matrices
  q: What is the dimension of the vector space M_{2×3} of all 2 × 3 real matrices?
  a: "6, because the six standard basis matrices Eᵢⱼ (each with 1 in entry (i, j) and 0 elsewhere, for 1 ≤ i ≤ 2 and 1 ≤ j ≤ 3) are linearly independent and write every 2 × 3 matrix A uniquely as ∑ aᵢⱼEᵢⱼ."
- id: linear-algebra/vector-spaces-and-transformations/quick/rank-nullity-6x4-rank-3
  q: A 6 × 4 matrix has rank 3. What is its nullity dim N(A)?
  a: "1, because nullity = n − r = 4 − 3 = 1."
- id: linear-algebra/vector-spaces-and-transformations/quick/standard-matrix-of-scaling-reflection
  q: What is the standard matrix of T(x, y) = ⟨3x, −y⟩?
  a: '[3, 0; 0, −1], from T(1, 0) = ⟨3, 0⟩ and T(0, 1) = ⟨0, −1⟩.'
- id: linear-algebra/vector-spaces-and-transformations/quick/can-r2-to-r3-map-be-onto
  q: 'Can a linear map T: ℝ² → ℝ³ be onto ℝ³?'
  a: No; dim range(T) = rank(A) ≤ 2 < 3, so its range cannot cover all of ℝ³.
```
