---
id: "76012341-f478-54bb-be78-bd304cc268bc"
slug: overview
title: Orthogonality and least squares
version: "1.0.0"
contentType: reference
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
  lessons:
  - orthogonal-subspaces-and-projections
  - gram-schmidt-and-qr-factorization
  - least-squares-and-linear-regression
---

# Orthogonality and least squares

## The story

Real measurements are noisy, so overdetermined systems Ax = b rarely have an exact solution. Orthogonality turns impossible equations into closest-point geometry: projecting b onto the column space C(A) makes the error perpendicular to every column, Gram-Schmidt builds orthonormal bases and A = QR, and the normal equations A^{T}Ax̂ = A^{T}b compute least-squares regression fits.

## In picture-book words

```quarry-eli5
text: |-
  Suppose a drone hovers directly over a wide flat runway so a plumb line dropped straight down lands on the tarmac. Dropping that vertical plumb line at a 90° angle hits the nearest point on the flat runway plane; every tilted path to the runway is strictly longer.

  Orthogonal projection does that exact plumb-line drop onto any flat subspace in any dimension. When noisy data points do not sit on a single straight line, a straight-line model Ax = b has no exact answer; dropping b perpendicularly onto the column space C(A) gives the best-fit model Ax̂ whose residual error stands at right angles to every column of A.

  Orthonormal bases (Gram-Schmidt and A = QR) make every coordinate and projection read off with simple dot products instead of computing (A^{T}A)⁻¹.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 2
      - b
    - - 0
      - 0
      - 3
      - 3
      - p
    - - 3
      - 3
      - 4
      - 2
      - e
    guides:
    - - 0
      - 0
      - 5
      - 5
    angle: []
  caption: Projecting b = ⟨4, 2⟩ onto y = x lands at p = ⟨3, 3⟩ with error e = ⟨1, −1⟩ perpendicular to the line.
```

## The plan

```quarry-plan
know:
- Two subspaces V and W are orthogonal when every v ∈ V dots to 0 with every w ∈ W; N(A) is the orthogonal complement of C(A^{T}), and N(A^{T}) is the orthogonal complement of C(A).
- The projection of b onto a nonzero line along a is p = [[a^{T}b|a^{T}a]] a, and onto C(A) (independent columns) is p = A(A^{T}A)⁻¹A^{T}b = Pb.
- A matrix Q with orthonormal columns satisfies Q^{T}Q = I and preserves vector lengths ||Qx|| = ||x|| and angles; when Q is square, it is an orthogonal matrix and satisfies Q⁻¹ = Q^{T}.
- Gram-Schmidt orthogonalizes independent columns into A = QR, where Q has orthonormal columns and R = Q^{T}A is upper triangular.
- Least squares minimizes ||b − Ax||² by solving the normal equations A^{T}Ax̂ = A^{T}b (or, when A has full column rank with thin factorization A = QR having orthonormal columns in Q and square invertible R, by solving Rx̂ = Q^{T}b).
rebuild:
- 'Normal equations from orthogonality. Require the residual e = b − Ax̂ to be orthogonal to every column of A: A^{T}(b − Ax̂) = 0 expands immediately to A^{T}Ax̂ = A^{T}b.'
- Gram-Schmidt step k. Start with a_{k}, subtract its projection along each already-built orthonormal vector q₁, ..., q_{k−1}, then divide by the remainder's norm.
sheet:
- 'Projection onto line a: p = [[a^{T}b|a^{T}a]] a, matrix P = [[aa^{T}|a^{T}a]].'
- 'Orthogonal projection matrix properties: P² = P (idempotent, true for every projection) and P^{T} = P (symmetric, specific to orthogonal projections).'
- 'Orthonormal coordinates: for v in span{q₁, ..., q_{k}}, v = (q₁ · v)q₁ + ... + (q_{k} · v)q_{k}.'
- 'Normal equations: A^{T}Ax̂ = A^{T}b, with residual e = b − Ax̂ orthogonal to C(A).'
- 'QR least squares: when A has full column rank with thin factorization A = QR (orthonormal Q, square invertible R), solve Rx̂ = Q^{T}b by back-substitution.'
devices:
- The shortest error vector e = b − p is always orthogonal to every vector in the subspace (e = 0 when b already lies in the subspace).
- Orthonormal columns turn (Q^{T}Q)⁻¹ into the identity I, erasing matrix inversion.
- Check every least-squares solution by verifying A^{T}e = 0.
```

## Refreshers

```quarry-refresh
id: linear-algebra/orthogonality-and-least-squares/refresh/pythagorean-law-for-orthogonal-vectors
title: Pythagorean law for orthogonal vectors
plain: 'Think of walking straight east for 6 blocks and straight north for 8 blocks: the straight-line distance back to your start is 10 blocks, not 14, because the two legs meet at a right angle. In ℝⁿ, whenever two vectors u and v satisfy u · v = 0, expanding ||u + v||² = (u + v) · (u + v) cancels the cross term 2(u · v) and leaves ||u + v||² = ||u||² + ||v||².'
why: Splitting b = p + e into a subspace projection p and an orthogonal error e gives, for every w in the subspace, ||b − w||² = ||e||² + ||p − w||², which equals ||e||² only when w = p, proving p is uniquely closest.
steps:
- 'The problem: verify u = ⟨2, 1⟩ and v = ⟨−1, 2⟩ are orthogonal and check ||u + v||² = ||u||² + ||v||².'
- 'Compute dot product: u · v = 2(−1) + 1(2) = −2 + 2 = 0 (orthogonal).'
- 'Compute each vector''s squared norm from its dot product with itself: ||u||² = u · u = 2² + 1² = 5 and ||v||² = v · v = (−1)² + 2² = 5, so ||u||² + ||v||² = 10.'
- Compute u + v = ⟨1, 3⟩ and ||u + v||² = 1² + 3² = 1 + 9 = 10.
- 'Check: 10 = 10 confirms the Pythagorean theorem in vector form.'
tryit:
- id: linear-algebra/orthogonality-and-least-squares/refresh/pythagorean-law-for-orthogonal-vectors/try/norm-squared-orthogonal-sum
  q: If u and v are orthogonal with ||u|| = 6 and ||v|| = 8, what is ||u + v||?
  a: "10, because ||u + v||² = 6² + 8² = 36 + 64 = 100."
- id: linear-algebra/orthogonality-and-least-squares/refresh/pythagorean-law-for-orthogonal-vectors/try/verify-non-orthogonal-fails
  q: For u = ⟨1, 0⟩ and v = ⟨1, 1⟩, does ||u + v||² equal ||u||² + ||v||²?
  a: No; ||u + v||² = ||⟨2, 1⟩||² = 5, while ||u||² + ||v||² = 1 + 2 = 3, because u · v = 1 ≠ 0.
counter:
- wrong: '||u + v||² = ||u||² + ||v||² holds for every pair of vectors u and v.'
  why: In general ||u + v||² = ||u||² + 2(u · v) + ||v||², so the equality holds only when u · v = 0.
  right: Verify u · v = 0 before applying ||u + v||² = ||u||² + ||v||².
tips:
- Work with squared norms ||v||² = v · v to avoid carrying square roots through intermediate algebra.
- For orthogonal p and e, ||p + e||² = ||p||² + ||e||² guarantees ||p|| ≤ ||b||.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 2
      - 1
      - u
    - - 0
      - 0
      - -1
      - 2
      - v
    - - 0
      - 0
      - 1
      - 3
      - u + v
    guides:
    - - 2
      - 1
      - 1
      - 3
    - - -1
      - 2
      - 1
      - 3
    angle: []
  caption: Orthogonal u = ⟨2, 1⟩ and v = ⟨−1, 2⟩ satisfy u · v = 0 and ||u||² + ||v||² = 5 + 5 = 10 = ||u + v||².
```

```quarry-refresh
id: linear-algebra/orthogonality-and-least-squares/refresh/normal-matrix-ata-properties
title: Properties of the normal matrix A^{T}A
plain: Think of comparing a table of daily measurements column by column to see how much each column overlaps with itself and with every other column. For any m × n matrix A, the product A^{T}A is an n × n symmetric matrix whose (i, j) entry equals the dot product of column i and column j of A. Crucially, A^{T}A has the exact same nullspace as A, so A^{T}A is invertible if and only if A has linearly independent columns.
why: The normal equations A^{T}Ax̂ = A^{T}b have a unique least-squares solution whenever A^{T}A is invertible, which happens precisely when the columns of A are linearly independent.
steps:
- 'The problem: form A^{T}A for A = [1, 0; 1, 1; 1, 2] and check whether it is invertible.'
- Write columns a₁ = ⟨1, 1, 1⟩ and a₂ = ⟨0, 1, 2⟩.
- 'Compute column dot products: a₁ · a₁ = 3, a₁ · a₂ = 3, a₂ · a₂ = 5.'
- Assemble A^{T}A = [3, 3; 3, 5] and check det(A^{T}A) = 3(5) − 3(3) = 6 ≠ 0.
- 'Check: multiplying A^{T} = [1, 1, 1; 0, 1, 2] by A = [1, 0; 1, 1; 1, 2] gives [1+1+1, 0+1+2; 0+1+2, 0+1+4] = [3, 3; 3, 5], and a₂ = ⟨0, 1, 2⟩ is not a scalar multiple of a₁ = ⟨1, 1, 1⟩, confirming independence and invertibility.'
tryit:
- id: linear-algebra/orthogonality-and-least-squares/refresh/normal-matrix-ata-properties/try/diagonal-entries-of-ata
  q: What does entry (j, j) on the main diagonal of A^{T}A represent?
  a: The squared norm ||aⱼ||² = aⱼ · aⱼ of column j of A.
- id: linear-algebra/orthogonality-and-least-squares/refresh/normal-matrix-ata-properties/try/ata-when-columns-orthogonal
  q: What shape does A^{T}A have when all columns of A are mutually orthogonal?
  a: A diagonal matrix, because every off-diagonal dot product aᵢ · aⱼ (i ≠ j) equals 0.
counter:
- wrong: A^{T}A is always invertible for every rectangular matrix A.
  why: If A has dependent columns, some nonzero x satisfies Ax = 0 and hence A^{T}Ax = 0, making A^{T}A singular.
  right: A^{T}A is invertible if and only if A has full column rank (independent columns).
tips:
- Every entry of A^{T}A is a column dot product aᵢ · aⱼ, which makes computing it fast and error-resistant.
- Check that A^{T}A is symmetric before solving the normal equations.
visual:
  kind: matrix_grid
  params:
    heading: Normal matrix A^T A
    labels:
    - a₁
    - a₂
    rows:
    - - 3
      - 3
    - - 3
      - 5
    augmented: false
  caption: 'Symmetric entries record column dot products: 3, 3 on row 1 and 3, 5 on row 2.'
```

## Vocabulary

```quarry-vocab
- id: linear-algebra/orthogonality-and-least-squares/term/orthogonal-complement
  term: orthogonal complement
  pronunciation: or-THOG-uh-nul KOM-pluh-ment
  plain: For a subspace W of ℝⁿ, the set of all vectors in ℝⁿ that are orthogonal to every vector in W; its dimension equals n − dim(W).
  like: The line sticking straight out at 90° from a flat tabletop.
  example: In ℝ³, the orthogonal complement of the xy-plane is the z-axis.
  visual:
    kind: value_rows
    params:
      headings:
      - Subspace
      - Orthogonal comp
      - Dim sum
      rows:
      - - C(A^T) (r)
        - N(A) (n − r)
        - "n"
      - - C(A) (r)
        - N(A^T) (m − r)
        - m
      focus:
      - 1
      - 2
    caption: The four fundamental subspaces form two orthogonal-complement pairs.
- id: linear-algebra/orthogonality-and-least-squares/term/orthogonal-projection
  term: orthogonal projection
  pronunciation: or-THOG-uh-nul pruh-JEK-shun
  plain: The unique vector p ∈ W closest to b, determined by requiring the residual error e = b − p to be orthogonal to every vector in subspace W.
  like: The shadow cast straight down onto a floor when light shines directly overhead.
  example: Projecting ⟨1, 3⟩ onto the line of ⟨2, 1⟩ gives p = ⟨2, 1⟩ with error e = ⟨−1, 2⟩.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 4
        - b
      - - 0
        - 0
        - 3
        - 0
        - p
      - - 3
        - 0
        - 3
        - 4
        - e
      guides:
      - - 0
        - 0
        - 5
        - 0
      angle: []
    caption: Projecting b = ⟨3, 4⟩ onto the x-axis drops straight down to p = ⟨3, 0⟩ with e = ⟨0, 4⟩.
- id: linear-algebra/orthogonality-and-least-squares/term/orthonormal-basis
  term: orthonormal basis
  pronunciation: or-thoh-NOR-mul BAY-sis
  plain: A basis {q₁, ..., q_{k}} whose vectors all have unit length (||qᵢ|| = 1) and are mutually perpendicular (qᵢ · qⱼ = 0 for i ≠ j).
  like: A rotated set of ruler axes, each exactly one unit long and meeting at exact right angles.
  example: '{⟨[[3|5]], [[4|5]]⟩, ⟨−[[4|5]], [[3|5]]⟩} is an orthonormal basis of ℝ².'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 4
        - "5q₁"
      - - 0
        - 0
        - -4
        - 3
        - "5q₂"
      guides: []
      angle:
      - - 0
        - 1
        - "90°"
    caption: Scaled by 5 for integer ticks, q₁ = ⟨0.6, 0.8⟩ and q₂ = ⟨−0.8, 0.6⟩ meet at 90°.
- id: linear-algebra/orthogonality-and-least-squares/term/orthogonal-matrix
  term: orthogonal matrix
  pronunciation: or-THOG-uh-nul MAY-triks
  plain: A square matrix Q whose columns form an orthonormal basis of ℝⁿ, so Q^{T}Q = QQ^{T} = Iₙ and Q⁻¹ = Q^{T}.
  like: A rigid rotation or mirror flip that preserves every distance and angle.
  example: Every 2D rotation matrix [cos θ, −sin θ; sin θ, cos θ] is orthogonal.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - qᵢ · qⱼ
        - "1 if i=j, else 0"
      - - Inverse
        - Q⁻¹ = Q^T
      - - Geometry
        - '||Qx|| = ||x||'
    caption: Orthonormal columns (qᵢ · qⱼ is 1 when i = j and 0 otherwise) make inversion a free transpose and preserve all lengths.
- id: linear-algebra/orthogonality-and-least-squares/term/gram-schmidt-process
  term: Gram-Schmidt process
  pronunciation: GRAM SHMIT PROS-es
  plain: An iterative algorithm that converts any linearly independent set {a₁, ..., aₙ} into an orthonormal basis {q₁, ..., qₙ} spanning the exact same subspace, yielding A = QR.
  like: Straightening crooked tent poles one at a time until every pole stands at 90° to the previous ones.
  example: From a₁ = ⟨3, 0⟩ and a₂ = ⟨2, 4⟩, Gram-Schmidt removes ⟨2, 0⟩ to leave A₂ = ⟨0, 4⟩, then normalizes to ⟨1, 0⟩ and ⟨0, 1⟩.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 0
        - a₁
      - - 0
        - 0
        - 2
        - 4
        - a₂
      - - 0
        - 0
        - 0
        - 4
        - A₂
      guides:
      - - 2
        - 0
        - 2
        - 4
      - - 0
        - 4
        - 2
        - 4
      angle:
      - - 0
        - 2
        - "90°"
    caption: Subtracting the horizontal projection ⟨2, 0⟩ from a₂ = ⟨2, 4⟩ leaves orthogonal A₂ = ⟨0, 4⟩.
- id: linear-algebra/orthogonality-and-least-squares/term/normal-equations
  term: normal equations
  pronunciation: NOR-mul ih-KWAY-zhunz
  plain: The square symmetric linear system A^{T}Ax̂ = A^{T}b whose solution x̂ minimizes the squared residual ||b − Ax||² when Ax = b has no exact solution.
  like: 'Like finding the nearest point on a straight paved road to a hiker standing off-trail: the shortest path from the hiker to the road meets the road at a right angle.'
  example: Fitting y = C + Dt to (0, 0), (1, 3), (2, 3) yields [3, 3; 3, 5] ⟨C, D⟩ = ⟨6, 9⟩.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Inconsistent Ax = b] --> B[Multiply by A^T]
          B --> C[A^T A x = A^T b]
          C --> D[Best fit p = Ax]
      title: From inconsistent system to normal equations
    caption: Left-multiplying by A^{T} turns an unsolvable system into a solvable normal system.
```
