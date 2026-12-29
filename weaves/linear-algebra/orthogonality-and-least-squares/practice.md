---
id: "373ae7e8-5378-52c2-9f15-bfeec470ae60"
slug: practice
title: 'Orthogonality and least squares: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/orthogonality-and-least-squares
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Orthogonality and least squares: practice

## Worked examples

```quarry-examples
- id: linear-algebra/orthogonality-and-least-squares/example/least-squares-via-qr-factorization
  title: Solving least squares directly through A = QR
  q: Given A = [1, 1; 1, 0; 0, 1] with columns a₁ = ⟨1, 1, 0⟩ and a₂ = ⟨1, 0, 1⟩, use Gram-Schmidt to find Q and R, then solve Rx̂ = Q^{T}b for b = ⟨2, 0, 2⟩.
  steps:
  - do: q₁ = [[1|√{2}]] ⟨1, 1, 0⟩ with r₁₁ = √{2}. Next r₁₂ = q₁ · a₂ = [[1|√{2}]], so A₂ = ⟨1, 0, 1⟩ − [[1|2]]⟨1, 1, 0⟩ = ⟨[[1|2]], −[[1|2]], 1⟩ with ||A₂|| = √{[[3|2]]}.
    because: Dividing a₁ by its norm √{2} gives unit vector q₁, and subtracting the projection (q₁ · a₂)q₁ removes the component of a₂ along q₁ so A₂ is perpendicular to q₁.
  - do: Normalize q₂ = √{[[2|3]]} ⟨[[1|2]], −[[1|2]], 1⟩ = [[1|√{6}]] ⟨1, −1, 2⟩, giving R = [√{2}, [[1|√{2}]]; 0, √{[[3|2]]}].
    because: Rewriting A₂ = a₂ − [[1|√{2}]]q₁ = √{[[3|2]]}q₂ as a₂ = [[1|√{2}]]q₁ + √{[[3|2]]}q₂ shows that those two coefficients r₁₂ = [[1|√{2}]] and r₂₂ = √{[[3|2]]} form the second column of R (while r₁₁ = √{2} and r₂₁ = 0 come from a₁ = √{2}q₁); also check q₁ · q₂ = 0 and ||q₂|| = 1.
  - do: 'Compute Q^{T}b = ⟨[[2|√{2}]], [[6|√{6}]]⟩ = ⟨√{2}, √{6}⟩, then solve Rx̂ = Q^{T}b: √{[[3|2]]} x̂₂ = √{6} ⇒ x̂₂ = 2, and √{2} x̂₁ + [[2|√{2}]] = √{2} ⇒ x̂₁ = 0.'
    because: Because R is upper triangular, its second row involves only x̂₂; substituting x̂₂ = 2 into the first row leaves one linear equation in x̂₁.
  a: Q has columns q₁ = [[1|√{2}]]⟨1, 1, 0⟩ and q₂ = [[1|√{6}]]⟨1, −1, 2⟩; R = [√{2}, [[1|√{2}]]; 0, √{[[3|2]]}]; x̂ = ⟨0, 2⟩ (exact fit p = 2a₂ = ⟨2, 0, 2⟩ = b)
  check: Q^{T}Q = I₂ and upper-triangular R give QR = [1, 1; 1, 0; 0, 1] = A (matching both columns a₁ and a₂); for the solve, 0⟨1, 1, 0⟩ + 2⟨1, 0, 1⟩ = ⟨2, 0, 2⟩ = b confirms x̂ = ⟨0, 2⟩ with residual e = 0.
- id: linear-algebra/orthogonality-and-least-squares/example/householder-reflection-orthogonal
  title: Verifying a Householder reflection matrix is orthogonal and symmetric
  q: For unit vector u = ⟨[[3|5]], [[4|5]]⟩, form the reflection matrix H = I − 2uu^{T} and verify H^{T} = H and H² = I.
  steps:
  - do: Compute 2uu^{T} = [[2|25]] [9, 12; 12, 16] = [[1|25]] [18, 24; 24, 32], so H = I − 2uu^{T} = [[1|25]] [7, −24; −24, −7].
    because: For unit vector u, uu^{T} projects any vector onto the u direction, so subtracting 2uu^{T} from the identity reverses the component along u while leaving every perpendicular component unchanged.
  - do: Observe H^{T} = H (symmetric), and compute H² = [[1|625]] [49 + 576, −168 + 168; −168 + 168, 576 + 49] = [[1|625]] [625, 0; 0, 625] = I.
    because: Squaring this matrix confirms orthogonality for this example; in general for any unit vector u, (uu^{T})² = u(u^{T}u)u^{T} = uu^{T}, so (I − 2uu^{T})² = I − 4uu^{T} + 4uu^{T} = I.
  a: H = [[1|25]] [7, −24; −24, −7] is both symmetric and orthogonal
  check: The reported matrix H = [[1|25]] [7, −24; −24, −7] is symmetric (off-diagonals both −[[24|25]]), reverses ⟨3, 4⟩ (H⟨3, 4⟩ = [[1|25]]⟨21 − 96, −72 − 28⟩ = ⟨−3, −4⟩), and fixes perpendicular ⟨−4, 3⟩ (H⟨−4, 3⟩ = [[1|25]]⟨−28 − 72, 96 − 21⟩ = ⟨−4, 3⟩), confirming H^{T} = H and H² = I.
```

## Traps

```quarry-traps
- Applying ||u + v||² = ||u||² + ||v||² when u and v are not orthogonal.
- Breaking (A^{T}A)⁻¹ into A⁻¹(A^{T})⁻¹ when A is a rectangular (non-square) matrix.
- Omitting the denominator a · a in Gram-Schmidt when subtracting projections onto unnormalized vectors.
- Assuming a rectangular matrix Q (m × n with m > n) with orthonormal columns satisfies QQ^{T} = I_{m} (its orthonormal columns give Q^{T}Q = Iₙ, while QQ^{T} is the orthogonal projection matrix onto C(Q)).
- Row-reducing an inconsistent matrix [A | b] before forming the normal equations A^{T}Ax̂ = A^{T}b.
```

## Quick checks

```quarry-quick
- id: linear-algebra/orthogonality-and-least-squares/quick/project-4-2-onto-x-axis
  q: What is the orthogonal projection of ⟨4, 2⟩ onto the line spanned by ⟨1, 0⟩?
  a: ⟨4, 0⟩, with orthogonal error ⟨0, 2⟩.
- id: linear-algebra/orthogonality-and-least-squares/quick/square-of-projection-matrix
  q: If P is a projection matrix, what does P⁵ equal?
  a: P, because P² = P implies every positive integer power of P equals P.
- id: linear-algebra/orthogonality-and-least-squares/quick/determinant-of-orthogonal-matrix
  q: What are the only two possible values of det(Q) for a real orthogonal matrix Q?
  a: "+1 or −1, because Q^{T}Q = I implies (det Q)² = 1."
- id: linear-algebra/orthogonality-and-least-squares/quick/length-after-orthogonal-matrix
  q: If Q is orthogonal and ||x|| = 7, what is ||Qx||?
  a: "7, because orthogonal matrices preserve every Euclidean vector length."
- id: linear-algebra/orthogonality-and-least-squares/quick/dim-orthogonal-complement-in-r5
  q: If W is a 2-dimensional subspace of ℝ⁵, what is the dimension of its orthogonal complement?
  a: "3, because dim(W) + dim(orthogonal complement) = 5."
- id: linear-algebra/orthogonality-and-least-squares/quick/least-squares-mean-of-four-numbers
  q: What single constant C minimizes (C − 1)² + (C − 3)² + (C − 5)² + (C − 7)²?
  a: C = 4, the arithmetic mean (1 + 3 + 5 + 7) / 4.
```
