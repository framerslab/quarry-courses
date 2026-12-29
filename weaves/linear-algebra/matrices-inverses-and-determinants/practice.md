---
id: "6a0a797a-c7c1-5d6b-b508-7a815289e71e"
slug: practice
title: 'Matrices, inverses, and determinants: practice'
version: "1.0.0"
contentType: exercise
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
---

# Matrices, inverses, and determinants: practice

## Worked examples

```quarry-examples
- id: linear-algebra/matrices-inverses-and-determinants/example/block-matrix-determinant
  title: Determinant of a block-triangular matrix
  q: Find det(M) for the 4 × 4 block-triangular matrix with top-left block A = [3, 1; 1, 2], bottom-right block D = [4, 1; 2, 3], bottom-left block 0, and arbitrary top-right block B.
  steps:
  - do: Apply R₂ ← R₂ − [[1|3]]R₁ to reduce the top-left block A to [3, 1; 0, [[5|3]]] (the top-right block B updates to a 2 × 2 block B' strictly above rows 3 and 4).
    because: Row replacement leaves det(M) unchanged, and the zero block in rows 3 and 4 is unaffected.
  - do: Apply R₄ ← R₄ − [[1|2]]R₃ to reduce the bottom-right block D to [4, 1; 0, [[5|2]]], putting all of M into upper-triangular form with diagonal entries 3, [[5|3]], 4, and [[5|2]].
    because: Because the bottom-left block is 0, row replacement within rows 3 and 4 preserves the zeros in columns 1 and 2 and leaves det(M) unchanged.
  - do: 'Multiply the upper-triangular diagonal entries: det(M) = 3 · [[5|3]] · 4 · [[5|2]] = 5 · 10 = 50.'
    because: For any upper-triangular matrix, the determinant equals the product of its diagonal entries, regardless of the entries in B'.
  a: "50"
  check: 'Verify that each diagonal block product matches its 2 × 2 determinant: 3([[5|3]]) = 5 = 3(2) − 1(1) = det(A) and 4([[5|2]]) = 10 = 4(3) − 1(2) = det(D), and row operations used no swaps or scalings, confirming det(M) = 5 · 10 = 50 independently of B.'
- id: linear-algebra/matrices-inverses-and-determinants/example/solve-two-rhs-with-one-lu
  title: Reusing one LU factorization for two right-hand sides
  q: Given A = [1, 0; 3, 1] [2, 4; 0, −2] = LU, solve Ax = ⟨6, 16⟩ and Ay = ⟨4, 14⟩.
  steps:
  - do: 'For b₁ = ⟨6, 16⟩: Lc = b₁ gives c₁ = 6 and 3(6) + c₂ = 16 ⇒ c₂ = −2; Ux = c gives −2x₂ = −2 ⇒ x₂ = 1 and 2x₁ + 4(1) = 6 ⇒ x₁ = 1.'
    because: In lower-triangular Lc = b₁, row 1 solves c₁ = 6 directly and row 2 then solves c₂; in upper-triangular Ux = c, row 2 solves x₂ first and row 1 then solves x₁, reusing L and U without re-eliminating A.
  - do: 'For b₂ = ⟨4, 14⟩: Lc = b₂ gives c₁ = 4 and 3(4) + c₂ = 14 ⇒ c₂ = 2; Uy = c gives −2y₂ = 2 ⇒ y₂ = −1 and 2y₁ + 4(−1) = 4 ⇒ y₁ = 4.'
    because: The same forward-then-backward substitution order (row 1 of Lc = b₂ gives c₁, then row 2 gives c₂; row 2 of Uy = c gives y₂, then row 1 gives y₁) solves the second right-hand side using the stored L and U.
  a: x = ⟨1, 1⟩ and y = ⟨4, −1⟩
  check: 'A = [2, 4; 6, 10]: A⟨1, 1⟩ = ⟨6, 16⟩ and A⟨4, −1⟩ = ⟨4, 14⟩.'
```

## Traps

```quarry-traps
- Assuming matrix multiplication commutes (AB = BA) or that AB = 0 implies A = 0 or B = 0.
- Forgetting to reverse the factor order in (AB)^{T} = B^{T}A^{T} and (AB)⁻¹ = B⁻¹A⁻¹.
- Writing det(cA) = c det(A) instead of cⁿ det(A) for an n × n matrix.
- 'Distributing determinants or inverses across sums: det(A + B) does not equal det(A) + det(B) in general, and (A + B)⁻¹ does not equal A⁻¹ + B⁻¹ in general (equality can hold in special cases, such as A = I₂, B = diag(2, −2) where both sides give −3, or A = I₂ and a 120° rotation B where (I₂ + B)(I₂ + B⁻¹) = I₂, so never assume either sum rule holds in general).'
- Forgetting to transpose the cofactor matrix when forming the adjugate adj(A) = C^{T}.
- Using Cramer's rule on a singular system where det(A) = 0.
```

## Quick checks

```quarry-quick
- id: linear-algebra/matrices-inverses-and-determinants/quick/multiply-2x2-identity-and-a
  q: What is the (1, 2) entry of [1, 3; 2, 0] [4, −1; 2, 5]?
  a: "14, because row 1 dotted with column 2 is 1(−1) + 3(5) = 14."
- id: linear-algebra/matrices-inverses-and-determinants/quick/inverse-of-diagonal-matrix
  q: What is the inverse of the 3 × 3 diagonal matrix [2, 0, 0; 0, −5, 0; 0, 0, 4] (also written diag(2, −5, 4), with 2, −5, 4 on the main diagonal and 0 elsewhere)?
  a: '[ [[1|2]], 0, 0; 0, −[[1|5]], 0; 0, 0, [[1|4]] ] (or diag([[1|2]], −[[1|5]], [[1|4]])), taking the reciprocal of each nonzero diagonal entry.'
- id: linear-algebra/matrices-inverses-and-determinants/quick/det-of-upper-triangular-3x3
  q: Find det([2, 7, −3; 0, −4, 9; 0, 0, 5]).
  a: −40, the product of the diagonal entries 2 · (−4) · 5.
- id: linear-algebra/matrices-inverses-and-determinants/quick/det-of-inverse-matrix
  q: If det(A) = −8, what is det(A⁻¹)?
  a: −[[1|8]], because det(A) det(A⁻¹) = det(I) = 1.
- id: linear-algebra/matrices-inverses-and-determinants/quick/invertibility-and-nullspace
  q: If an n × n matrix A has a nonzero vector x with Ax = 0, can A be invertible?
  a: No; if A⁻¹ existed, multiplying by A⁻¹ would force x = A⁻¹0 = 0, a contradiction.
- id: linear-algebra/matrices-inverses-and-determinants/quick/transpose-of-abc
  q: Expand (ABC)^{T}.
  a: C^{T}B^{T}A^{T}, reversing the order of all three factors.
```
