---
id: ec7d4e02-cd47-52d6-b232-06f9aef03c6c
slug: practice
title: 'Eigenvalues, diagonalization, and SVD: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/eigenvalues-diagonalization-and-svd
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Eigenvalues, diagonalization, and SVD: practice

## Worked examples

```quarry-examples
- id: linear-algebra/eigenvalues-diagonalization-and-svd/example/fibonacci-matrix-diagonalization
  title: Predicting a linear recurrence with eigenvalues
  q: A population follows x_{k+1} = 2x_{k} + 3y_{k} and y_{k+1} = x_{k}, starting at ⟨x₀, y₀⟩ = ⟨4, 0⟩. Find the eigenvalues of A = [2, 3; 1, 0] and compute ⟨x₃, y₃⟩ via eigen-expansion.
  steps:
  - do: tr(A) = 2 and det(A) = −3 give det(A − λI) = λ² − 2λ − 3 = (λ − 3)(λ + 1), whose roots are λ₁ = 3 (v₁ = ⟨3, 1⟩) and λ₂ = −1 (v₂ = ⟨−1, 1⟩).
    because: Check A⟨3, 1⟩ = ⟨9, 3⟩ = 3⟨3, 1⟩ and A⟨−1, 1⟩ = ⟨1, −1⟩ = −1⟨−1, 1⟩.
  - do: Expand u₀ = ⟨4, 0⟩ = 1⟨3, 1⟩ − 1⟨−1, 1⟩, so u_{k} = 3^{k}⟨3, 1⟩ − (−1)^{k}⟨−1, 1⟩.
    because: "1(3) − (−1) = 4 and 1(1) − 1(1) = 0 confirm u₀; because ⟨3, 1⟩ has eigenvalue 3 and ⟨−1, 1⟩ has eigenvalue −1, each application of A multiplies those two eigenvector components by 3 and −1, respectively, giving factors 3^{k} and (−1)^{k} after k steps."
  - do: 'Set k = 3: u₃ = 27⟨3, 1⟩ − (−1)⟨−1, 1⟩ = ⟨81 − 1, 27 + 1⟩ = ⟨80, 28⟩.'
    because: Multiply each mode by λᵢ³.
  a: λ = 3, −1 and ⟨x₃, y₃⟩ = ⟨80, 28⟩
  check: 'Eigenvalues: det(A − λI) = λ² − 2λ − 3 = (λ − 3)(λ + 1) has roots 3 and −1 (confirmed by A⟨3, 1⟩ = ⟨9, 3⟩ = 3⟨3, 1⟩ and A⟨−1, 1⟩ = ⟨1, −1⟩ = −1⟨−1, 1⟩). Recurrence step by step: u₀ = ⟨4, 0⟩ → u₁ = ⟨8, 4⟩ → u₂ = ⟨28, 8⟩ → u₃ = ⟨80, 28⟩.'
- id: linear-algebra/eigenvalues-diagonalization-and-svd/example/svd-of-rank-one-matrix
  title: Instant SVD of a rank-1 matrix
  q: Find the single nonzero singular value σ₁ and rank-1 SVD u₁, v₁ of A = [3, 4; 6, 8].
  steps:
  - do: Factor A = ⟨1, 2⟩ ⟨3, 4⟩^{T} (column vector a = ⟨1, 2⟩ times row vector b^{T} = [3, 4]).
    because: Every rank-1 matrix is a single outer product ab^{T}.
  - do: 'Normalize both vectors: ||a|| = √{5} gives u₁ = [[1|√{5}]] ⟨1, 2⟩; ||b|| = 5 gives v₁ = [[1|5]] ⟨3, 4⟩; multiply lengths to get σ₁ = ||a|| ||b|| = 5√{5}.'
    because: A = (||a|| ||b||) (a/||a||)(b/||b||)^{T} = σ₁ u₁v₁^{T}.
  a: σ₁ = 5√{5}, u₁ = [[1|√{5}]] ⟨1, 2⟩, v₁ = [[1|5]] ⟨3, 4⟩
  check: Unit-norm checks give ||u₁||² = [[1 + 4|5]] = 1, ||v₁||² = [[9 + 16|25]] = 1, and σ₁ = 5√{5} > 0, while reconstruction gives 5√{5} ([[1|√{5}]] ⟨1, 2⟩) ([[1|5]] ⟨3, 4⟩)^{T} = ⟨1, 2⟩⟨3, 4⟩^{T} = [3, 4; 6, 8] = A.
```

## Traps

```quarry-traps
- Reading the pivots of an echelon matrix U as the eigenvalues of A after performing row operations.
- Allowing the zero vector 0 as an eigenvector (eigenvectors must be nonzero; only eigenvalues may equal 0).
- Confusing invertibility (det ≠ 0) with diagonalizability (n independent eigenvectors).
- Assuming all positive entries guarantee a symmetric matrix is positive definite without checking leading minors or eigenvalues.
- Choosing bases for U and V independently in SVD instead of computing uᵢ = Avᵢ / σᵢ only for positive σᵢ > 0 and completing U with an orthonormal basis of N(A^{T}).
- Forgetting to mean-center data columns before interpreting SVD right singular vectors as PCA components.
```

## Quick checks

```quarry-quick
- id: linear-algebra/eigenvalues-diagonalization-and-svd/quick/eigenvalues-of-2x2-trace-5-det-6
  q: A 2 × 2 matrix has trace 5 and determinant 6. What are its eigenvalues?
  a: "2 and 3, solving λ² − 5λ + 6 = (λ − 2)(λ − 3) = 0."
- id: linear-algebra/eigenvalues-diagonalization-and-svd/quick/eigenvalues-of-a-cubed
  q: If a 2 × 2 matrix A has eigenvalues 2 and −3 (its complete spectrum), what are the eigenvalues of A³?
  a: "8 and −27, cubing each eigenvalue."
- id: linear-algebra/eigenvalues-diagonalization-and-svd/quick/markov-column-sum-rule
  q: In a Markov matrix M for column state vectors u_{k+1} = Mu_{k}, what must every column sum to?
  a: "1, with every entry nonnegative."
- id: linear-algebra/eigenvalues-diagonalization-and-svd/quick/symmetric-eigenvalue-type
  q: Can a real symmetric matrix ever have non-real complex eigenvalues?
  a: No; by the Spectral Theorem, every eigenvalue of a real symmetric matrix is real.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/quick/is-negative-identity-positive-definite
  q: Matrix A = [−2, 0; 0, −3] has det(A) = 6 > 0. Is it positive definite?
  a: No; its first leading minor is −2 < 0 (both eigenvalues are negative, making it negative definite).
- id: linear-algebra/eigenvalues-diagonalization-and-svd/quick/singular-values-of-symmetric-neg-5-and-2
  q: A real 2 × 2 symmetric matrix has eigenvalues −5 and 2 (its complete spectrum). What are its singular values?
  a: σ₁ = 5 and σ₂ = 2 (the absolute values of its eigenvalues sorted descending).
```
