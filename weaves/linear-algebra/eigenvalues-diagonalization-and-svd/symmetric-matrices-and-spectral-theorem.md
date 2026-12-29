---
id: f04be80b-2def-52c3-9291-a9a622ea4f63
slug: symmetric-matrices-and-spectral-theorem
title: Symmetric matrices and positive tests
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Symmetric matrices and positive tests

## In plain words

Think of a smooth mixing bowl curving upward in every direction from its lowest point at the bottom: stepping away from the center in any compass direction strictly raises the bowl's height. The **Spectral Theorem** guarantees that every real **symmetric matrix** (A = A^{T}) has exclusively real eigenvalues and a complete orthonormal basis of eigenvectors, factoring as **A = QDQ^{T}**. A real symmetric n × n matrix is **positive definite** when its quadratic energy x^{T}Ax > 0 for every nonzero x, which we test below using three equivalent checks on its eigenvalues, its elimination pivots, or the determinants of its top-left square submatrices.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 1
    - 1
    - v₁ λ=5
  - - 0
    - 0
    - -1
    - 1
    - v₂ λ=1
  guides: []
  angle: []
caption: Symmetric A = [3, 2; 2, 3] has perpendicular eigenvectors v₁ = ⟨1, 1⟩ (λ = 5) and v₂ = ⟨−1, 1⟩ (λ = 1) with v₁ · v₂ = 0, scaling along unit directions q₁ = v₁ / √{2} and q₂ = v₂ / √{2}.
```

![v₁ λ=5 from (0, 0) to (1, 1). v₂ λ=1 from (0, 0) to (−1, 1).](./assets/diagrams/symmetric-matrices-and-spectral-theorem-picture-1.svg)

![Symmetric A = \[3, 2; 2, 3\] has perpendicular eigenvectors v₁ = ⟨1, 1⟩ (λ = 5) and v₂ = ⟨−1, 1⟩ (λ = 1) with v₁ · v₂ = 0, scaling along unit directions q₁ = v₁ / √2 and q₂ = v₂ / √2.](./assets/diagrams/symmetric-matrices-and-spectral-theorem-picture-2.svg)

![Symmetric A = \[3, 2; 2, 3\] has perpendicular eigenvectors v₁ = ⟨1, 1⟩ (λ = 5) and v₂ = ⟨−1, 1⟩ (λ = 1) with v₁ · v₂ = 0, scaling along unit directions q₁ = v₁ / √2 and q₂ = v₂ / √2.](./assets/diagrams/symmetric-matrices-and-spectral-theorem-picture-3.svg)

## Why it works

Symmetric matrices appear everywhere physics or optimization measures energy, curvature, or covariance (such as A^{T}A and Hessians). Knowing they never suffer defective eigenspaces or complex eigenvalues, and testing positive definiteness in seconds, confirms that when A is positive definite, x^{T}Ax > 0 for every nonzero x while 0^{T}A0 = 0 (making the origin the unique global minimum of x^{T}Ax), and that for a function twice continuously differentiable near a stationary point, a positive-definite Hessian guarantees a strict local minimum via second-order Taylor expansion (even though non-quadratic strict minima such as f(x) = x⁴ at 0 can have a zero Hessian).

## The rule

Spectral Theorem: real n × n matrix A is symmetric (A = A^{T}) if and only if A = QDQ^{T} = ∑_{i=1}^{n} λᵢ qᵢqᵢ^{T} for real diagonal D and real orthogonal Q (Q^{T}Q = I); eigenvectors from distinct eigenvalues are automatically orthogonal, and an orthonormal basis can be chosen within any repeated eigenspace. Symmetric matrix A is positive definite (PD) iff any of these five equivalent tests holds: (1) x^{T}Ax > 0 for all x ≠ 0, (2) all eigenvalues λᵢ > 0, (3) all n pivots of elimination (without row swaps) are > 0, (4) all n upper-left leading principal minors det(A_{k}) > 0, or (5) A = R^{T}R for some matrix R with independent columns. For positive semidefinite (PSD), replacing > 0 with ≥ 0 works for the quadratic-form test (x^{T}Ax ≥ 0 for all x) and the eigenvalue test (all λᵢ ≥ 0), whereas the determinant test requires all principal minors to be ≥ 0 (each principal minor is the determinant of a principal submatrix formed by keeping the same index set for rows and columns, and all those determinants must be ≥ 0), not in general only the upper-left leading principal minors (although nonnegative leading principal minors suffice for a 1 × 1 matrix, and strictly positive leading principal minors guarantee PD and hence PSD, a 2 × 2 matrix like diag(0, −1) has leading principal minors 0 and 0 yet is not PSD because its bottom-right principal minor is −1 < 0); likewise, the factorization test becomes A = R^{T}R with possibly dependent columns, and ordinary elimination without row swaps can hit a zero pivot.

## How to do it

1. Verify A^{T} = A first before applying the Spectral Theorem (which requires symmetry). For positive-definiteness tests of the quadratic form x^{T}Ax, a real nonsymmetric matrix satisfies x^{T}Ax = x^{T}((A + A^{T})/2)x, so the symmetric positive-definiteness tests apply directly to A when A = A^{T} and otherwise to its symmetric part (A + A^{T})/2.
2. Find all eigenvalues λᵢ (guaranteed real) and bases for each eigenspace of A when A is symmetric, or of its symmetric part (A + A^{T})/2 when testing the quadratic form x^{T}Ax of a real nonsymmetric matrix.
3. Normalize eigenvectors from distinct eigenspaces (they are already orthogonal); if an eigenvalue repeats, apply Gram-Schmidt inside its eigenspace.
4. Stack the orthonormal eigenvectors into Q so A = QDQ^{T} when A is symmetric (or (A + A^{T})/2 = QDQ^{T} on the nonsymmetric quadratic-form branch).
5. To test positive definiteness quickly by hand, let S = A when A is symmetric or S = (A + A^{T})/2 when testing x^{T}Ax for a real nonsymmetric matrix, and check all upper-left determinants det(S₁), det(S₂), ..., det(Sₙ) > 0 (or check all elimination pivots of S without row swaps > 0).

## Table

```quarry-table
head:
- Symmetric classification
- Energy x^{T}Ax (x ≠ 0)
- Eigenvalues λᵢ
- "2 × 2 example"
rows:
- - Positive definite (PD)
  - Always > 0 (bowl min)
  - All λᵢ > 0
  - '[3, 2; 2, 3] (λ = 5, 1)'
- - Positive semidefinite (PSD)
  - Always ≥ 0 (bowl or valley)
  - All λᵢ ≥ 0 (singular PSD has at least one 0)
  - '[1, 2; 2, 4] (singular PSD: λ = 5, 0)'
- - Indefinite
  - Both > 0 and < 0 (saddle)
  - Some > 0 and some < 0
  - '[2, 0; 0, −1] (λ = 2, −1)'
- - Negative definite (ND)
  - Always < 0 (hill max)
  - All λᵢ < 0
  - '[−2, 0; 0, −5] (λ = −2, −5)'
```

## Worked example

```quarry-example
id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/example
title: Orthogonal diagonalization and positive-definite tests
q: Orthogonally diagonalize A = [3, 2; 2, 3] as QDQ^{T} and verify positive definiteness by both eigenvalues and leading minors.
steps:
- do: Check symmetry A^{T} = A and compute tr(A) = 6, det(A) = 9 − 4 = 5, giving (λ − 5)(λ − 1) = 0 so λ₁ = 5, λ₂ = 1.
  because: A 2 × 2 matrix has characteristic equation λ² − tr(A)λ + det(A) = 0, so tr(A) = 6 and det(A) = 5 give λ² − 6λ + 5 = (λ − 5)(λ − 1) = 0 with roots 5 and 1.
- do: 'Find eigenvectors: A − 5I = [−2, 2; 2, −2] gives v₁ = ⟨1, 1⟩ ⇒ q₁ = [[1|√{2}]] ⟨1, 1⟩; A − I = [2, 2; 2, 2] gives v₂ = ⟨−1, 1⟩ ⇒ q₂ = [[1|√{2}]] ⟨−1, 1⟩.'
  because: Solving (A − 5I)x = 0 gives −2x₁ + 2x₂ = 0 (so x₁ = x₂, giving v₁ = ⟨1, 1⟩), and (A − I)x = 0 gives 2x₁ + 2x₂ = 0 (so x₁ = −x₂, giving v₂ = ⟨−1, 1⟩); dividing each vector by its norm √{2} gives unit vectors that are automatically perpendicular (q₁ · q₂ = 0) because A is symmetric with distinct eigenvalues.
- do: Assemble Q = [[1|√{2}]] [1, −1; 1, 1] and D = [5, 0; 0, 1], giving A = QDQ^{T} = 5q₁q₁^{T} + 1q₂q₂^{T}.
  because: For orthogonal Q, Q⁻¹ simplifies to Q^{T}.
- do: 'Verify leading minors: det(A₁) = 3 > 0 and det(A₂) = 9 − 4 = 5 > 0, matching λ₁ = 5 > 0, λ₂ = 1 > 0.'
  because: Both Sylvester's criterion and the eigenvalue test confirm A is positive definite.
a: Q = [[1|√{2}]] [1, −1; 1, 1], D = [5, 0; 0, 1]; A is positive definite
check: Q^{T}Q = [[1|2]][2, 0; 0, 2] = I₂ confirms Q is orthogonal; 5q₁q₁^{T} + q₂q₂^{T} = [[5|2]][1, 1; 1, 1] + [[1|2]][1, −1; −1, 1] = [3, 2; 2, 3] = A reconstructs A, and its leading minors are det([3]) = 3 > 0 and det(A) = 9 − 4 = 5 > 0.
```

## The trap

Checking only that all entries of A (or all diagonal entries of A) are positive to claim positive definiteness. Matrix [1, 3; 3, 1] has all positive entries yet det = −8 < 0 and eigenvalue −2, making it indefinite.

## Other ways to see it

```quarry-ways
- label: As weighted rank-1 projections
  text: Expanding QDQ^{T} = λ₁q₁q₁^{T} + ... + λₙqₙqₙ^{T} writes every symmetric matrix as a sum of perpendicular projection matrices weighted by real eigenvalues.
- label: As completing the square in quadratic forms
  text: For 2 × 2 symmetric [a, b; b, c], x^{T}Ax = ax₁² + 2bx₁x₂ + cx₂²; whenever a ≠ 0, completing the square gives a(x₁ + [[b|a]]x₂)² + [[ac − b²|a]]x₂², where the first outer coefficient a is the first elimination pivot and the second outer coefficient (ac − b²)/a equals the second elimination pivot whenever it is nonzero (if (ac − b²)/a = 0, such as when a = b = c = 1, the matrix has rank 1 and only one nonzero pivot, so it is not positive definite; when a = 0, use the original quadratic form or pivot on c if c ≠ 0).
- label: As energy bowls in optimization
  text: When A is positive definite, the level set x^{T}Ax = 1 is an ellipsoid (an ellipse in 2D, axis-aligned when A is diagonal or tilted otherwise) whose principal directions can be chosen as orthonormal eigenvectors qᵢ with semi-axis lengths 1 / √{λᵢ}.
```

## Ways to say and write it

```quarry-forms
words: Every real symmetric matrix orthogonally diagonalizes into QDQ^{T} with real eigenvalues, perpendicular eigenvectors for distinct eigenvalues, and an orthonormal basis chosen inside any repeated eigenspace.
sentence: A real symmetric n × n matrix is positive definite when all n eigenvalues, all n elimination pivots without row swaps, and all n leading determinants are strictly positive.
math:
- A = A^{T} ⇔ A = QDQ^{T}
- q(x) = x^{T}Ax = ∑ λᵢ (qᵢ^{T}x)²
- 'For symmetric A: PD ⇔ all λᵢ > 0 ⇔ all leading principal minors det(A_{k}) > 0; PSD ⇔ all λᵢ ≥ 0 ⇔ all principal minors ≥ 0'
analogy: 'A positive definite matrix is a tilted mixing bowl: no matter which compass direction you step away from the bottom, elevation x^{T}Ax strictly climbs.'
```

## Strategy

```quarry-strategy
title: Testing positive definiteness and building QDQ^{T}
steps:
- Confirm symmetry A = A^{T} first (required for A = QDQ^{T}); when also testing positive definiteness, check that all diagonal entries are positive (if any aᵢᵢ ≤ 0, A is immediately not positive definite, though it still orthogonally diagonalizes).
- Compute leading principal minors det(A₁), ..., det(Aₙ) (or pivots without row swaps) to test PD in seconds.
- To build QDQ^{T}, compute eigenvalues, orthonormalize each eigenspace, and verify QDQ^{T} = A.
flow:
- ask: Are all leading principal minors det(A₁), det(A₂), ..., det(Aₙ) strictly positive?
  "yes": Symmetric matrix A is positive definite (Sylvester's criterion).
  "no": 'A is not positive definite; check all eigenvalues of symmetric A to classify it: all λᵢ ≥ 0 is PSD, all λᵢ ≤ 0 is negative semidefinite (such as diag(−1, 0); the zero matrix is both PSD and negative semidefinite), all λᵢ < 0 is negative definite, and mixed positive and negative λᵢ is indefinite.'
```

## Common mistakes

```quarry-counter
- wrong: A = [1, 3; 3, 1] is positive definite because every entry is positive.
  why: At x = ⟨1, −1⟩, x^{T}Ax = 1 − 6 + 1 = −4 < 0.
  right: Positive definiteness of a real symmetric n × n matrix requires all n leading minors (or all n eigenvalues, or all n elimination pivots without row swaps) to be strictly positive.
```

## Tips

- Whenever a symmetric matrix has a repeated eigenvalue, run Gram-Schmidt inside that eigenspace to finish building Q.
- Remember: det(A) > 0 alone is not enough for 2 × 2 PD; check a₁₁ > 0 too, since [−1, 0; 0, −1] has det = +1 but is negative definite.

## Reminders

```quarry-remind
- skill: Gram-Schmidt and QR factorization
  text: The Spectral Theorem builds an orthogonal matrix Q (Q⁻¹ = Q^{T}) directly from orthonormal eigenvectors.
- skill: Diagonalization and Markov chains
  text: A = QDQ^{T} is the orthogonal special case of A = SDS⁻¹ enjoyed by every real symmetric matrix.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/ladder/prove-orthogonal-eigenvectors
  title: Orthogonal eigenvectors for distinct eigenvalues of a symmetric matrix
  q: If A = A^{T}, Av₁ = λ₁v₁, Av₂ = λ₂v₂, and λ₁ ≠ λ₂, prove v₁ · v₂ = 0.
  steps:
  - do: Compute λ₁(v₁^{T}v₂) = (Av₁)^{T}v₂ = v₁^{T}A^{T}v₂ = v₁^{T}Av₂ = λ₂(v₁^{T}v₂).
    because: Using A^{T} = A moves A cleanly from v₁ over to v₂.
  - do: Subtract to get (λ₁ − λ₂)(v₁ · v₂) = 0; since λ₁ ≠ λ₂, v₁ · v₂ = 0.
    because: The nonzero scalar λ₁ − λ₂ cancels out.
  a: v₁ · v₂ = 0
  check: Under A = A^{T}, Av₁ = λ₁v₁, and Av₂ = λ₂v₂, evaluating v₁^{T}Av₂ both ways forces (λ₁ − λ₂)(v₁^{T}v₂) = 0; since λ₁ − λ₂ ≠ 0, v₁ · v₂ = 0 holds in general (matching ⟨1, 1⟩ · ⟨−1, 1⟩ = 0 in the worked example).
- id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/ladder/sylvester-3x3-positive-definite-test
  title: Testing a 3 × 3 matrix by leading principal minors
  q: Use leading principal minors to test whether A = [2, −1, 0; −1, 2, −1; 0, −1, 2] is positive definite.
  steps:
  - do: Compute det(A₁) = 2 > 0 and det(A₂) = det([2, −1; −1, 2]) = 4 − 1 = 3 > 0.
    because: The 1 × 1 determinant is the entry 2 itself, and the 2 × 2 determinant is ad − bc = 2(2) − (−1)(−1) = 3; for the 3 × 3 determinant in the next step, first-row cofactor expansion supplies the alternating signs +, −, + on entries 2, −1, 0.
  - do: Compute det(A₃) = 2 det([2, −1; −1, 2]) − (−1) det([−1, −1; 0, 2]) = 2(3) + (−2) = 4 > 0.
    because: All three leading minors (2, 3, 4) are strictly positive, proving A is positive definite.
  a: Positive definite (leading minors 2, 3, 4 are all > 0)
  check: Elimination pivots without row swaps are d₁ = 2, d₂ = [[3|2]], d₃ = [[4|3]], all strictly positive.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/ladder/classify-psd-vs-indefinite
  title: Distinguishing PSD from indefinite matrices
  q: Classify B = [1, 2; 2, 4] and C = [1, 3; 3, 1] by their quadratic forms and eigenvalues.
  steps:
  - do: 'For B = [1, 2; 2, 4]: x^{T}Bx = (x₁ + 2x₂)² ≥ 0, with det = 0 and tr = 5 giving λ = 5, 0 (positive semidefinite).'
    because: B never goes negative, but vanishes along x = ⟨−2, 1⟩.
  - do: 'For C = [1, 3; 3, 1]: tr = 2 and det = 1 − 9 = −8 give λ = 4 and λ = −2 (indefinite).'
    because: Opposite-sign eigenvalues make x^{T}Cx positive along ⟨1, 1⟩ and negative along ⟨1, −1⟩.
  a: B is positive semidefinite (λ = 5, 0); C is indefinite (λ = 4, −2)
  check: det(B − λI) = (1 − λ)(4 − λ) − 4 = λ(λ − 5) verifies λ = 5, 0 and det(C − λI) = (1 − λ)² − 9 = (λ − 4)(λ + 2) verifies λ = 4, −2; for the quadratic forms, x^{T}Bx = (x₁ + 2x₂)² ≥ 0 vanishes at ⟨−2, 1⟩ (PSD) while x^{T}Cx = x₁² + 6x₁x₂ + x₂² gives 8 at ⟨1, 1⟩ and −4 at ⟨1, −1⟩ (indefinite).
- id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/ladder/ata-is-always-psd-or-pd
  title: Why A^{T}A is always positive semidefinite
  q: Explain why A^{T}A is positive semidefinite for every real matrix A, and strictly positive definite when A has independent columns.
  steps:
  - do: Write x^{T}(A^{T}A)x = (Ax)^{T}(Ax) = ||Ax||² ≥ 0 for every vector x ∈ ℝⁿ.
    because: A squared Euclidean norm can never be negative.
  - do: When A has independent columns, Ax = 0 forces x = 0, so ||Ax||² > 0 for every x ≠ 0.
    because: Zero nullspace turns ≥ 0 into strict > 0.
  a: x^{T}(A^{T}A)x = ||Ax||² ≥ 0 always, and > 0 for all x ≠ 0 iff A has independent columns
  check: For every vector x, x^{T}(A^{T}A)x = (Ax)^{T}(Ax) = ||Ax||² ≥ 0; when A has linearly independent columns, Ax ≠ 0 for every x ≠ 0, so ||Ax||² > 0 and A^{T}A is positive definite, whereas if columns are dependent, any nonzero x ∈ N(A) gives ||Ax||² = 0, ruling out positive definiteness.
```

## Flash cards

```quarry-flash
- id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/flash/spectral-theorem-guarantees
  q: What two properties does the Spectral Theorem guarantee for every real symmetric matrix A = A^{T}?
  a: All eigenvalues are real, and A has an orthonormal basis of eigenvectors giving A = QDQ^{T}.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/symmetric-matrices-and-spectral-theorem/flash/leading-minors-pd-criterion
  q: What leading-minor test confirms a symmetric 2 × 2 matrix [a, b; b, c] is positive definite?
  a: Both a > 0 and ac − b² > 0 (strict inequalities for PD; for PSD, check all principal minors a ≥ 0, c ≥ 0, and ac − b² ≥ 0).
```
