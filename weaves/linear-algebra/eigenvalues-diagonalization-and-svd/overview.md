---
id: "3fe59909-a2c0-5b19-8f88-4ca3a1ce7af0"
slug: overview
title: Eigenvalues, diagonalization, and SVD
version: "1.0.0"
contentType: reference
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
  lessons:
  - eigenvalues-and-eigenvectors
  - diagonalization-powers-and-markov
  - symmetric-matrices-and-spectral-theorem
  - singular-value-decomposition-and-pca
---

# Eigenvalues, diagonalization, and SVD

## The story

When a matrix acts on vectors, many transformations rotate or shear directions while special nonzero vectors called eigenvectors stay on their own line, stretching, shrinking, reversing, or collapsing to zero by a scalar eigenvalue. This unit computes eigenvalues and eigenspaces, diagonalizes matrices to power up Markov chains and dynamical systems, states and applies the Spectral Theorem (proving orthogonality for distinct eigenvalues) and positive definiteness tests for symmetric matrices, and extends orthogonal geometry to every real rectangular matrix through Singular Value Decomposition (SVD) and PCA.

## In picture-book words

```quarry-eli5
text: |-
  Imagine stretching a rubber sheet unequally, pulling hard northeast and gently northwest. Under that positive stretch, arrows drawn off the two pull lines turn to a new angle, while any nonzero arrow along a pull line stays on its invariant line and scales cleanly without turning. More generally, a linear transformation can also flip an invariant-line arrow backward (negative eigenvalue) or collapse it to zero (zero eigenvalue).

  Those nonzero vectors whose spanned lines stay invariant are eigenvectors, and their scaling factors are eigenvalues. Viewing a diagonalizable matrix along its eigenvector grid turns complicated repeated steps (like predicting weather or web traffic 100 steps ahead) into raising single numbers to the 100th power.

  When a matrix is rectangular or lacks a real eigenbasis, Singular Value Decomposition (SVD) finds perpendicular unit input axes v₁, ..., vₙ such that A maps each of the first r axes (where r = rank(A)) straight onto a perpendicular unit output axis uᵢ scaled by its positive singular value σᵢ (Avᵢ = σᵢuᵢ) while sending the remaining input axes to zero, powering data compression and Principal Component Analysis (PCA).
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 1
      - 0
      - v₁
    - - 0
      - 0
      - 3
      - 0
      - "3v₁"
    - - 0
      - 0
      - 1
      - -1
      - v₂
    - - 0
      - 0
      - 2
      - -2
      - "2v₂"
    guides: []
    angle: []
  caption: Matrix A = [3, 1; 0, 2] stretches v₁ = ⟨1, 0⟩ by 3 and v₂ = ⟨1, −1⟩ by 2 without turning either.
```

## The plan

```quarry-plan
know:
- Nonzero vector v is an eigenvector of square matrix A with eigenvalue λ when Av = λv; eigenvalues solve det(A − λI) = 0.
- Counted with algebraic multiplicity over the complex numbers (including any nonreal roots), the sum of all n eigenvalues equals trace(A), and their product equals det(A).
- Over a chosen scalar field (real or complex), A is diagonalizable as A = SDS⁻¹ iff it has n linearly independent eigenvectors (equivalently, det(A − λI) splits into linear factors over that field and GM = AM for every eigenvalue), enabling fast powers A^{k} = SD^{k}S⁻¹.
- 'Spectral Theorem: every real symmetric matrix (A = A^{T}) has real eigenvalues and an orthonormal eigenbasis, so A = QDQ^{T}.'
- Singular Value Decomposition A = UΣV^{T} exists for every real m × n matrix A, underpinning low-rank approximation, pseudoinverses, and PCA.
rebuild:
- "2 × 2 characteristic polynomial. Write λ² − tr(A)λ + det(A) = 0 directly from the diagonal sum and determinant, then factor when simple or use the quadratic formula (allowing complex roots when tr(A)² − 4 det(A) < 0)."
- SVD from A^{T}A. Find orthonormal eigenvectors vᵢ and eigenvalues λᵢ ≥ 0 of symmetric A^{T}A, take the square roots σᵢ = √{λᵢ} of the largest min(m, n) eigenvalues in descending order (including zeros as needed so an m × n matrix has min(m, n) singular values), compute uᵢ = Avᵢ / σᵢ only for σᵢ > 0, and complete U with an orthonormal basis of N(A^{T}).
sheet:
- 'Characteristic equation: det(A − λI) = 0; eigenspace E_{λ} = N(A − λI).'
- 'Trace and determinant checks (over the complex numbers, counting algebraic multiplicity): ∑ λᵢ = tr(A) and ∏ λᵢ = det(A).'
- 'Diagonalized powers: A^{k} = SD^{k}S⁻¹ (and Markov steady state solves Mq = q with q ≥ 0, ∑ qᵢ = 1).'
- 'Symmetric positive definite tests (n × n): x^{T}Ax > 0 for every x ≠ 0 ⇔ all n eigenvalues λᵢ > 0 ⇔ all n pivots (without row swaps) > 0 ⇔ all n leading principal minors > 0.'
- 'SVD and pseudoinverse: A = UΣV^{T} = ∑_{i=1}^{r} σᵢ uᵢvᵢ^{T} and A⁺ = VΣ⁺U^{T}.'
devices:
- Eigenvectors can never be the zero vector, though an eigenvalue λ may equal 0 (when A is singular).
- Real symmetric matrices guarantee real eigenvalues, perpendicular eigenvectors for distinct eigenvalues, and an orthonormal basis inside every repeated eigenspace.
- 'SVD works on every real matrix: square, tall, wide, or singular.'
```

## Refreshers

```quarry-refresh
id: linear-algebra/eigenvalues-diagonalization-and-svd/refresh/factoring-quadratic-equations
title: Factoring quadratic characteristic equations
plain: 'For any 2 × 2 matrix A = [a, b; c, d], det(A − λI) expands to the characteristic polynomial λ² − (a + d)λ + (ad − bc); setting it to zero gives the characteristic equation λ² − (a + d)λ + (ad − bc) = 0, which holds at its roots. When both roots are positive, factoring λ² − sλ + p = (λ − r₁)(λ − r₂) is like finding the positive length and width of a rectangle from its half-perimeter s and area p: you look for two numbers that add to the trace s and multiply to the determinant p. Because rectangle side lengths are positive, that picture applies to positive roots, while the sum-and-product identity (λ − r₁)(λ − r₂) = λ² − (r₁ + r₂)λ + r₁r₂ holds algebraically for negative or complex roots too (such as 6 and −1).'
why: 'Every 2 × 2 eigenvalue problem reduces to solving one quadratic polynomial λ² − tr(A)λ + det(A) = 0: factoring solves integer cases quickly, while the quadratic formula finds irrational or nonreal complex roots (such as λ² + 1 = 0), and checking sum = trace and product = determinant catches sign errors on the spot.'
steps:
- 'The problem: solve λ² − 7λ + 10 = 0.'
- 'Look for two numbers adding to 7 and multiplying to 10: 5 + 2 = 7 and 5 · 2 = 10.'
- Factor as (λ − 5)(λ − 2) = 0, since expanding gives λ² − (5 + 2)λ + 5 · 2 = λ² − 7λ + 10.
- 'Apply the zero-product rule: a product equals 0 only when a factor equals 0, so λ − 5 = 0 or λ − 2 = 0, giving λ₁ = 5 and λ₂ = 2.'
- 'Check: 5² − 7(5) + 10 = 25 − 35 + 10 = 0 and 2² − 7(2) + 10 = 4 − 14 + 10 = 0.'
tryit:
- id: linear-algebra/eigenvalues-diagonalization-and-svd/refresh/factoring-quadratic-equations/try/factor-lambda-sq-minus-5-plus-6
  q: Find both roots of λ² − 5λ + 6 = 0.
  a: λ = 2 and λ = 3, because (λ − 2)(λ − 3) = λ² − 5λ + 6.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/refresh/factoring-quadratic-equations/try/trace-and-det-from-roots
  q: A 2 × 2 matrix has eigenvalues 6 and −1. What are its trace and determinant?
  a: Trace = 6 + (−1) = 5 and determinant = 6 · (−1) = −6.
counter:
- wrong: In λ² − 7λ + 10 = 0, the eigenvalues are −5 and −2.
  why: In (λ − 5)(λ − 2) = 0, setting each factor to 0 yields +5 and +2, matching sum +7.
  right: Roots of (λ − r₁)(λ − r₂) = 0 are r₁ and r₂ with signs opposite the factor constants.
tips:
- Always verify your roots add to the matrix's trace and multiply to its determinant.
- Use the quadratic formula when integer factors do not exist.
visual:
  kind: area
  params:
    rows:
    - λ
    - −5
    cols:
    - λ
    - −2
    cells:
    - - λ²
      - −2λ
    - - −5λ
      - "10"
  caption: Expanding (λ − 5)(λ − 2) collects −5λ − 2λ = −7λ (trace 7) and (−5)(−2) = 10 (det 10).
```

```quarry-refresh
id: linear-algebra/eigenvalues-diagonalization-and-svd/refresh/powers-of-diagonal-matrices
title: Raising diagonal matrices to powers
plain: Multiplying a diagonal matrix D = diag(d₁, d₂, ..., dₙ) by itself scales each coordinate independently, like separate volume sliders that never affect one another, so D^{k} = diag(d₁^{k}, d₂^{k}, ..., dₙ^{k}) for every positive integer k.
why: Diagonalization A = SDS⁻¹ reduces A^{k} to SD^{k}S⁻¹, replacing k − 1 repeated matrix multiplications for k ≥ 1 (or k repeated matrix-vector multiplications on a starting vector) with scalar powers along D's diagonal.
steps:
- 'The problem: compute D⁴ for D = [3, 0; 0, −2].'
- Applying D four times scales the first coordinate by 3 four times in a row, giving top-left entry 3⁴ = 81.
- Applying D four times scales the second coordinate by −2 four times in a row, giving bottom-right entry (−2)⁴ = 16.
- Off-diagonal entries remain 0 because each off-diagonal row-column dot product pairs every nonzero diagonal entry with a 0 in the other matrix, leaving D⁴ = [81, 0; 0, 16].
- 'Check: D² = [9, 0; 0, 4], and D²D² = [81, 0; 0, 16].'
tryit:
- id: linear-algebra/eigenvalues-diagonalization-and-svd/refresh/powers-of-diagonal-matrices/try/cube-of-diagonal-matrix
  q: Compute D³ for D = [2, 0; 0, 0.5].
  a: '[8, 0; 0, 0.125], raising 2³ = 8 and (0.5)³ = 0.125 on the diagonal.'
- id: linear-algebra/eigenvalues-diagonalization-and-svd/refresh/powers-of-diagonal-matrices/try/limit-of-small-diagonal-entries
  q: As k → ∞, what does [1, 0; 0, 0.5]^{k} approach?
  a: '[1, 0; 0, 0], because 1^{k} = 1 while (0.5)^{k} → 0.'
counter:
- wrong: Raising any matrix A to the k-th power always equals raising each entry of A to the k-th power.
  why: Off-diagonal entries mix rows and columns during matrix multiplication, so entrywise powers fail in general (even though special non-diagonal exceptions like [1, 1; 0, 0] happen to agree for every positive integer power).
  right: When A is diagonalizable, factor A = SDS⁻¹, raise diagonal entries of D to power k, and compute SD^{k}S⁻¹.
tips:
- Diagonal entries with |dᵢ| < 1 decay to 0 as k grows; entries with |dᵢ| > 1 grow without bound in magnitude |dᵢ^{k}| → ∞ (alternating in sign when dᵢ < −1).
- Diagonalization clarifies how A acts along its invariant directions and also makes repeated applications A^{k} straightforward to compute.
visual:
  kind: matrix_grid
  params:
    heading: Diagonal D⁴
    labels:
    - c₁
    - c₂
    rows:
    - - 81
      - 0
    - - 0
      - 16
    augmented: false
  caption: 'Diagonal matrix powers raise each diagonal entry independently: 3⁴ = 81 and (−2)⁴ = 16.'
```

## Vocabulary

```quarry-vocab
- id: linear-algebra/eigenvalues-diagonalization-and-svd/term/eigenvalue
  term: eigenvalue
  pronunciation: EYE-gun-val-yoo
  plain: A scalar λ for which a square matrix A has at least one nonzero vector v satisfying Av = λv, found as a root of det(A − λI) = 0.
  like: The stretch factor applied along an invariant line of a transformation.
  example: A = [4, 2; 1, 3] has eigenvalues λ₁ = 5 and λ₂ = 2.
  visual:
    kind: fntable
    params:
      in: λ
      out: det(A − λI)
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 4
      - 0
      - -2
      - -2
      - 0
      eval:
      - 2
      - 5
    caption: The characteristic polynomial λ² − 7λ + 10 vanishes at eigenvalues λ = 2 and λ = 5.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/term/eigenvector
  term: eigenvector
  pronunciation: EYE-gun-vek-ter
  plain: A nonzero vector v satisfying Av = λv for some scalar λ, meaning A scales v without rotating it off its own line.
  like: A compass direction that points along the exact same line before and after a matrix acts.
  example: v = ⟨2, 1⟩ is an eigenvector of [4, 2; 1, 3] with eigenvalue 5 because [4, 2; 1, 3]⟨2, 1⟩ = ⟨10, 5⟩ = 5⟨2, 1⟩.
  visual:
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
        - "5v₁"
      guides: []
      angle: []
    caption: Eigenvector v₁ = ⟨2, 1⟩ stays on its exact ray, stretched by factor λ = 5 to ⟨10, 5⟩.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/term/diagonalization
  term: diagonalization
  pronunciation: dy-ag-uh-nul-ih-ZAY-shun
  plain: Factoring an n × n matrix as A = SDS⁻¹, where S holds n linearly independent eigenvectors in its columns and D holds their matching eigenvalues on its diagonal.
  like: Changing into the matrix's own natural axes where its action becomes pure coordinate stretching.
  example: '[4, 2; 1, 3] = [2, 1; 1, −1] [5, 0; 0, 2] [2, 1; 1, −1]⁻¹.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - To eigenbasis
        - y = S⁻¹x
      - - Stretch axes
        - D^k y
      - - Back to std
        - SD^kS⁻¹x
    caption: Diagonalization changes coordinates via S⁻¹, scales with D^{k}, and returns via S.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/term/markov-matrix
  term: Markov matrix
  pronunciation: MAR-kof MAY-triks
  plain: A square transition matrix M with nonnegative entries whose columns each sum to 1, guaranteeing λ = 1 is an eigenvalue and preserving total probability.
  like: A population-flow table moving fixed fractions of users between states each step without losing anyone.
  example: M = [0.8, 0.3; 0.2, 0.7] has steady-state eigenvector q = ⟨0.6, 0.4⟩ satisfying Mq = q.
  visual:
    kind: value_rows
    params:
      headings:
      - Step k
      - State A
      - State B
      rows:
      - - "0"
        - "1"
        - "0"
      - - "1"
        - "0.8"
        - "0.2"
      - - "2"
        - "0.7"
        - "0.3"
      - - ∞
        - "0.6"
        - "0.4"
      focus:
      - 4
    caption: Repeatedly applying M = [0.8, 0.3; 0.2, 0.7] converges smoothly to steady state ⟨0.6, 0.4⟩.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/term/positive-definite
  term: positive definite matrix
  pronunciation: POZ-ih-tiv DEF-ih-nit MAY-triks
  plain: A real symmetric n × n matrix A whose quadratic energy x^{T}Ax is strictly positive for every nonzero vector x, equivalently having all n eigenvalues positive, all n elimination pivots without row swaps strictly positive, and all n leading minors positive.
  like: An upward-opening bowl whose unique lowest point sits cleanly at the origin.
  example: A = [3, 2; 2, 3] is positive definite because its eigenvalues are 5 > 0 and 1 > 0.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      b: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 9
    caption: Like y = x² > 0 for x ≠ 0, a positive definite form x^{T}Ax curves upward in every direction.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/term/singular-value-decomposition
  term: singular value decomposition
  pronunciation: SING-gyoo-ler VAL-yoo dee-kom-puh-ZISH-un
  plain: The factorization A = UΣV^{T} of any real m × n matrix into orthogonal U (m × m), nonnegative diagonal Σ (m × n) holding singular values σ₁ ≥ ... ≥ σ_{r} > 0, and orthogonal V^{T} (n × n).
  like: 'Breaking any matrix distortion into three clean moves: a rigid orthogonal transformation V^{T}, axis scaling Σ, and another rigid orthogonal transformation U.'
  example: '[2, 2; −1, 1] decomposes with singular values σ₁ = 2√{2} and σ₂ = √{2}.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          X[Input x] --> VT[Orthogonal V^T]
          VT --> S[Stretch Sigma]
          S --> U[Orthogonal U]
          U --> Y[Output Ax]
      title: Geometric SVD action A = U Sigma V^T
    caption: Any real m × n matrix acts as a length-preserving orthogonal transformation V^{T} (built from rotations and reflections), axis scaling Σ, and orthogonal transformation U.
```
