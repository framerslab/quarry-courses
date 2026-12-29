---
id: "884c09fc-74ad-5a9b-b2a3-e75e45035793"
slug: eigenvalues-and-eigenvectors
title: Eigenvalues and eigenvectors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Eigenvalues and eigenvectors

## In plain words

Think of a spinning globe: every point sweeps around in circles except points on the North-South rotation axis, which stay on their own line. For a square n × n matrix A, a nonzero vector v is an **eigenvector** with **eigenvalue** λ when Av = λv, meaning A scales v along its own line (stretching, shrinking, reversing, or collapsing it to zero) without turning it off that line. Solving the **characteristic equation** det(A − λI) = 0 finds all eigenvalues, and the nullspace N(A − λI) forms the corresponding **eigenspace** (containing the eigenvectors together with 0).

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 2
    - 1
    - v₁
  - - 0
    - 0
    - 10
    - 5
    - Av₁
  - - 0
    - 0
    - 1
    - -1
    - v₂
  - - 0
    - 0
    - 2
    - -2
    - Av₂
  guides: []
  angle: []
caption: For A = [4, 2; 1, 3], Av₁ = 5v₁ along ⟨2, 1⟩ and Av₂ = 2v₂ along ⟨1, −1⟩.
```

![v₁ from (0, 0) to (2, 1). Av₁ from (0, 0) to (10, 5). v₂ from (0, 0) to (1, −1). Av₂ from (0, 0) to (2, −2).](./assets/diagrams/eigenvalues-and-eigenvectors-picture-1.svg)

## Why it works

Eigenvectors uncover the natural invariant axes of a linear operator (such as vibration modes of a bridge, principal growth rates of a population, or stationary states of a quantum system) where matrix action simplifies to plain scalar multiplication.

## The rule

det(A − λI) = 0 finds eigenvalues; for each λ, solve (A − λI)v = 0 for nonzero eigenvectors; the algebraic multiplicity of λ is the number of times λ occurs as a root of det(A − λI) (for example, (λ − 3)² = 0 has λ = 3 with algebraic multiplicity 2), while its geometric multiplicity is dim N(A − λI). Over the full complex spectrum counted with algebraic multiplicity, Σ λᵢ = tr(A) and Π λᵢ = det(A) (for example, the real 90° rotation [0, −1; 1, 0] has no real eigenvalues, yet its complex eigenvalues i and −i satisfy i + (−i) = 0 = tr(A) and i(−i) = 1 = det(A)).

## How to do it

1. Form A − λI by subtracting λ from every main-diagonal entry of A.
2. Expand det(A − λI) = 0 (for 2 × 2, use λ² − tr(A)λ + det(A) = 0 directly) and solve for all roots λᵢ. For a real matrix (so the characteristic polynomial has real coefficients), whenever a quadratic discriminant is negative (say −d with d > 0), use the imaginary unit i (where i² = −1) and take √{−d} = i√{d} to obtain a complex conjugate pair of eigenvalues (finding complex eigenvectors uses the same elimination on A − λI with complex arithmetic: for the 90° rotation at λ = i, [−i, −1; 1, −i]x = 0 has first equation −ix₁ − x₂ = 0 ⇒ x₂ = −ix₁, which satisfies the second equation x₁ − i(−ix₁) = x₁ + i²x₁ = x₁ − x₁ = 0, giving x = ⟨1, −i⟩).
3. Verify ∑ λᵢ = tr(A) and ∏ λᵢ = det(A) over the full complex spectrum counted with algebraic multiplicity (for instance, a real 90° rotation has complex eigenvalues i and −i whose sum is 0 and product is 1).
4. For each distinct eigenvalue λ, substitute it into A − λI and find a basis of the nullspace N(A − λI).
5. Check each computed basis eigenvector directly by multiplying Av and confirming it equals λv (by linearity, checking every basis vector verifies the entire eigenspace).

## Table

```quarry-table
head:
- Matrix property
- Eigenvalue effect
- Example
rows:
- - Triangular or diagonal A
  - Diagonal entries are the eigenvalues
  - diag(4, −1, 3) has λ = 4, −1, 3
- - Singular A (det(A) = 0)
  - λ = 0 is an eigenvalue
  - E₀ = N(A) ≠ {0}
- - Power A^{k}
  - Retains eigenvectors of A with eigenvalues λ^{k} (and can gain others)
  - Av = λv ⇒ A²v = λ²v; diag(1, −1)² = I₂ has every nonzero vector as an eigenvector (gaining all vectors off the two coordinate axes)
- - Inverse A⁻¹ (invertible A)
  - Same eigenvectors, eigenvalues 1 / λ
  - Av = λv ⇒ A⁻¹v = (1/λ)v
- - Shifted matrix A + cI
  - Same eigenvectors, eigenvalues λ + c
  - (A + cI)v = (λ + c)v
```

## Worked example

```quarry-example
id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/example
title: Finding eigenvalues and eigenvectors of a 2 × 2 matrix
q: Find all eigenvalues and a basis for each eigenspace of A = [4, 2; 1, 3].
steps:
- do: Compute tr(A) = 4 + 3 = 7 and det(A) = 4(3) − 2(1) = 10, so det(A − λI) = λ² − 7λ + 10 = (λ − 5)(λ − 2). Setting (λ − 5)(λ − 2) = 0 gives λ₁ = 5 and λ₂ = 2.
  because: An eigenvector satisfies Av = λv with v ≠ 0, meaning (A − λI)v = 0 has a nonzero solution, which happens precisely when A − λI is singular (det(A − λI) = 0); by the zero-product rule, (λ − 5)(λ − 2) = 0 holds only when λ = 5 or λ = 2.
- do: 'For λ₁ = 5: A − 5I = [−1, 2; 1, −2] reduces to [1, −2; 0, 0], so x₁ = 2x₂ and E₅ = span{⟨2, 1⟩}.'
  because: The second row cancels, confirming det(A − 5I) = 0 and leaving the single equation x₁ − 2x₂ = 0; setting the free variable x₂ = t gives x₁ = 2t, so every solution has the form t⟨2, 1⟩ and E₅ = span{⟨2, 1⟩}.
- do: 'For λ₂ = 2: A − 2I = [2, 2; 1, 1] reduces to [1, 1; 0, 0], so x₁ = −x₂ and E₂ = span{⟨1, −1⟩}.'
  because: Row reduction of (A − 2I)x = 0 imposes the single equation x₁ + x₂ = 0, so every solution satisfies x₂ = −x₁ and has the form x₁⟨1, −1⟩; conversely every multiple of ⟨1, −1⟩ solves the equation, establishing E₂ = span{⟨1, −1⟩}.
a: λ₁ = 5 with eigenvector ⟨2, 1⟩; λ₂ = 2 with eigenvector ⟨1, −1⟩
check: A⟨2, 1⟩ = ⟨8 + 2, 2 + 3⟩ = ⟨10, 5⟩ = 5⟨2, 1⟩; A⟨1, −1⟩ = ⟨4 − 2, 1 − 3⟩ = ⟨2, −2⟩ = 2⟨1, −1⟩.
```

## The trap

Row-reducing A to U and reading U's diagonal pivots as the eigenvalues of A. Elementary row operations preserve solutions of Ax = 0, not eigenvalues. (For instance, [0, 1; 1, 0] has eigenvalues +1 and −1, whereas swapping its rows produces I₂ with eigenvalues +1 and +1.)

## Other ways to see it

```quarry-ways
- label: As invariant directions
  text: If you place a laser pointer along a real eigenvector v, applying A keeps the beam on the same line when λ ≠ 0 (scaling its reach by |λ| and reversing direction when λ < 0) and collapses the beam to the origin when λ = 0.
- label: As solving characteristic quadratics
  text: Factoring solves a 2 × 2 characteristic quadratic λ² − tr(A)λ + det(A) = 0 quickly when integer or simple linear factors are easy to spot, while the quadratic formula works for every 2 × 2 characteristic quadratic and can produce irrational or complex roots (such as λ² + 1 = 0 for a 90° rotation, giving λ = i and −i).
  visual:
    kind: note
    params:
      lines:
      - λ² − tr(A)λ + det(A) = 0
      - 'Factor when simple: λ² − 7λ + 10 = (λ − 5)(λ − 2)'
      - 'Quadratic formula: λ = [[tr(A) ± √{tr(A)² − 4 det(A)}|2]]'
      - 'Complex roots: λ² + 1 = 0 ⇒ λ = i, −i'
    caption: Factor simple 2 × 2 characteristic quadratics, and use the quadratic formula for irrational or complex roots.
- label: As nullspaces of shifted matrices
  text: Each eigenvalue λ is precisely the shift that makes A − λI singular; its eigenvectors are the nonzero vectors in N(A − λI).
```

## Ways to say and write it

```quarry-forms
words: An eigenvector is a nonzero vector that matrix A only scales by its eigenvalue λ.
sentence: The eigenvalues of A are the roots of det(A − λI) = 0; counted with algebraic multiplicity over the full complex spectrum, they sum to tr(A) and multiply to det(A).
math:
- Av = λv (v ≠ 0)
- det(A − λI) = 0
- ∑ λᵢ = tr(A), ∏ λᵢ = det(A) (over the full complex spectrum, counted with algebraic multiplicity)
analogy: 'Think of a spinning globe: every point moves except points on the North-South rotation axis, which stays pointed in its own direction (eigenvector with λ = 1).'
```

## Strategy

```quarry-strategy
title: Finding eigenvalues and eigenspaces
steps:
- Check if A is triangular (its diagonal entries are immediately its eigenvalues) or has proportional rows (which immediately gives λ = 0).
- For triangular matrices read eigenvalues off the diagonal, for 2 × 2 matrices use the quadratic formula on λ² − tr(A)λ + det(A) = 0, and for 3 × 3 or larger matrices factor the characteristic polynomial into linear or quadratic factors when a root is visible (for larger matrices whose characteristic polynomial does not factor cleanly by hand, exact symbolic software or a dedicated numerical eigenvalue library replaces hand factoring and naive row reduction on approximate eigenvalues).
- Verify trace = sum of eigenvalues and det = product of eigenvalues over the full complex spectrum counted with algebraic multiplicity (including any nonreal conjugate pairs such as i and −i for a real 90° rotation).
- For each λ, row-reduce A − λI to echelon form (singularity guarantees at least one zero row in the echelon form, though the unreduced A − λI need not have one, as in A − 5I = [−1, 2; 1, −2]) and read its nullspace basis.
flow:
- ask: When reducing A − λI, did you get full rank (no free variables)?
  "yes": If exact row reduction is performed correctly and A − λI has full rank, then λ is not an eigenvalue (otherwise re-check your row reduction before rejecting λ).
  "no": Read the special nullspace solutions as the eigenspace basis for λ.
```

## Common mistakes

```quarry-counter
- wrong: Row-reduce A to upper-triangular U and read U's diagonal entries as the eigenvalues of A.
  why: Elementary row operations generally change det(A − λI) and can change eigenvalues (though some operations, such as adding row 2 of I₂ to row 1, preserve both eigenvalues at 1).
  right: Compute det(A − λI) = 0 on the original matrix A (if you simplify A − λI symbolically before expanding det, track every row swap sign flip and row scaling factor; row replacement preserves det). Once a specific eigenvalue λ is found, row-reduce A − λI to find its eigenspace.
```

## Tips

- Always run the trace check (∑ λᵢ = tr(A)) and determinant check (∏ λᵢ = det(A)) over the full complex spectrum counted with algebraic multiplicity before computing eigenvectors (for instance, a real 90° rotation has no real eigenvalues, while its complex roots i and −i sum to 0 and multiply to 1).
- Remember that 0 can be an eigenvalue (when A is singular), but the zero vector 0 is never an eigenvector.

## Reminders

```quarry-remind
- skill: Determinants as signed volume
  text: The characteristic equation det(A − λI) = 0 uses the determinant singularity test to locate every eigenvalue.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/ladder/verify-given-eigenvector
  title: Testing whether a vector is an eigenvector
  q: Is v = ⟨1, 2⟩ an eigenvector of A = [5, −1; 2, 2]? If so, find its eigenvalue.
  steps:
  - do: Multiply Av = [5, −1; 2, 2] ⟨1, 2⟩ = ⟨5 − 2, 2 + 4⟩ = ⟨3, 6⟩.
    because: Direct multiplication immediately reveals whether Av is a scalar multiple of v.
  - do: Notice ⟨3, 6⟩ = 3⟨1, 2⟩ = 3v, so v is an eigenvector with eigenvalue λ = 3.
    because: Both components scale by the exact same factor 3.
  a: Yes, with eigenvalue λ = 3
  check: (A − 3I)v = [2, −1; 2, −1]⟨1, 2⟩ = ⟨2 − 2, 2 − 2⟩ = ⟨0, 0⟩ verifies both eigenvalue λ = 3 and eigenvector v = ⟨1, 2⟩.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/ladder/triangular-matrix-eigenvalues
  title: Eigenvalues of an upper-triangular matrix
  q: Find the eigenvalues, trace, and determinant of A = [4, 7, −2; 0, −1, 5; 0, 0, 3].
  steps:
  - do: A − λI is upper triangular with diagonal entries 4 − λ, −1 − λ, and 3 − λ, so det(A − λI) = (4 − λ)(−1 − λ)(3 − λ). Setting this determinant to 0 gives eigenvalues λ = 4, −1, and 3.
    because: The determinant of any triangular matrix is the product of its diagonal entries.
  - do: Read λ = 4, −1, 3 directly; tr(A) = 4 − 1 + 3 = 6 and det(A) = 4(−1)(3) = −12.
    because: The trace adds the diagonal entries (4 − 1 + 3 = 6), and the determinant of a triangular matrix multiplies its diagonal entries (4(−1)(3) = −12), matching the sum and product of the eigenvalues.
  a: λ = 4, −1, 3; trace = 6; det = −12
  check: Substituting 4, −1, and 3 into det(A − λI) = (4 − λ)(−1 − λ)(3 − λ) yields 0 for all three; their sum 4 + (−1) + 3 = 6 matches tr(A), and their product 4(−1)(3) = −12 matches det(A).
- id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/ladder/rank-one-eigenvalues-with-zero
  title: Eigenvalues of a singular rank-1 matrix
  q: Find both eigenvalues and eigenvectors of A = [1, 2; 3, 6] without expanding a quadratic.
  steps:
  - do: Because row 2 = 3(row 1), det(A) = 0, so λ₁ = 0 with nullspace eigenvector v₁ = ⟨−2, 1⟩.
    because: Every singular matrix has eigenvalue 0 whose eigenvectors are its nonzero nullspace vectors; the first row gives x₁ + 2x₂ = 0, and setting x₂ = 1 yields v₁ = ⟨−2, 1⟩.
  - do: 'Use trace: 0 + λ₂ = tr(A) = 1 + 6 = 7 ⇒ λ₂ = 7, with column-space eigenvector v₂ = ⟨1, 3⟩.'
    because: Every column of A is a multiple of ⟨1, 3⟩, so A⟨1, 3⟩ = ⟨7, 21⟩ = 7⟨1, 3⟩.
  a: λ₁ = 0 (v₁ = ⟨−2, 1⟩) and λ₂ = 7 (v₂ = ⟨1, 3⟩)
  check: "0 + 7 = 7 = tr(A) and 0 · 7 = 0 = det(A) verify the eigenvalues; directly, A⟨−2, 1⟩ = ⟨0, 0⟩ = 0⟨−2, 1⟩ and A⟨1, 3⟩ = ⟨7, 21⟩ = 7⟨1, 3⟩ verify both eigenvectors."
- id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/ladder/eigenvalues-of-powers-and-inverses
  title: Eigenvalues of A² and A⁻¹
  q: If Av = 4v for nonzero v and invertible A, find the eigenvalues of A² and A⁻¹ corresponding to v.
  steps:
  - do: 'Multiply Av = 4v on the left by A: A²v = A(4v) = 4(Av) = 4(4v) = 16v.'
    because: Applying A twice stretches v by 4² = 16.
  - do: 'Multiply Av = 4v on the left by A⁻¹: v = 4A⁻¹v, so A⁻¹v = [[1|4]]v.'
    because: Undoing a stretch by 4 shrinks v by [[1|4]].
  a: "16 for A² and [[1|4]] for A⁻¹ (both sharing eigenvector v)"
  check: Applying A to Av = 4v gives A²v = A(4v) = 16v, and applying A to A⁻¹v = [[1|4]]v gives [[1|4]](4v) = v, confirming both eigenvalues.
```

## Flash cards

```quarry-flash
- id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/flash/trace-and-det-eigenvalue-identities
  q: How do the eigenvalues λ₁, ..., λₙ of an n × n matrix A relate to tr(A) and det(A)?
  a: Counted with algebraic multiplicity over the complex numbers (including any nonreal roots), their sum equals tr(A) and their product equals det(A).
- id: linear-algebra/eigenvalues-diagonalization-and-svd/eigenvalues-and-eigenvectors/flash/can-zero-be-eigenvalue-or-eigenvector
  q: Can 0 be an eigenvalue? Can the zero vector 0 be an eigenvector?
  a: "0 can be an eigenvalue (whenever A is singular), but the zero vector is never an eigenvector by definition."
```
