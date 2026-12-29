---
id: "8478e606-fe7a-5c55-b364-9530f0b22c6e"
slug: overview
title: Bases, complex spaces, and networks
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/bases-complex-spaces-and-networks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - change-of-basis-and-similarity
  - complex-eigenvalues-and-inner-products
  - graph-incidence-and-network-matrices
---

# Bases, complex spaces, and networks

## The story

Linear algebra reaches its full power when you step outside fixed standard coordinates and real columns. This unit changes bases to link similar matrices to one underlying operator, extends vectors and eigenvalues to complex spaces, Hermitian and unitary matrices, and function inner products (Fourier intuition), and applies all four fundamental subspaces directly to directed graphs, Kirchhoff's laws, and network Laplacians.

## In picture-book words

```quarry-eli5
text: |-
  Measuring a room in feet or in meters gives different numbers on paper even though the room never changed size. Changing basis does the same thing for a linear operator: rewriting the exact same transformation in a better set of axes changes the matrix from A to similar matrix P⁻¹AP while keeping its determinant, trace, and eigenvalues locked in place.

  Sometimes real matrices hide pure rotations whose eigenvalues live on the complex unit circle, and sometimes vectors are smooth waves like sin x and cos x whose inner product is an integral rather than a finite sum.

  Even a network of roads or electrical wires is a matrix in disguise: given a vector of node potentials x, its incidence matrix A computes the head-minus-tail differences Ax (and forward voltage drops −Ax), while its left nullspace captures conservation loops and powers of its adjacency matrix count k-step walks.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        VB[B-coords] -->|P| V[Std v]
        V -->|A| AV[Std Av]
        AV -->|P^-1| AVB[B-coords Av]
    title: Similarity [T]_B = P^-1 A P
  caption: Translating to standard basis (P), applying A, and translating back (P⁻¹) defines [T]_{B}.
```

## The plan

```quarry-plan
know:
- Change-of-basis matrix P = [b₁ ... bₙ] converts B-coordinates to standard coordinates (v = P[v]_{B}) and transforms any operator A to similar matrix [T]_{B} = P⁻¹AP.
- Similar matrices B = P⁻¹AP share the exact same rank, determinant, trace, characteristic polynomial, and eigenvalues.
- In complex space Cⁿ, the inner product u*v = ∑ conj(uᵢ)vᵢ conjugates the first vector so ||u||² = u*u > 0 for all u ≠ 0.
- Hermitian matrices (A* = A) have real eigenvalues, orthogonal eigenvectors for distinct eigenvalues, and an orthonormal basis inside every repeated eigenspace; unitary matrices (U*U = I) preserve lengths and have eigenvalues on the unit circle (|λ| = 1).
- 'A loopless directed graph''s incidence matrix A links Rank-Nullity directly to network physics: N(A) holds constant potentials on each weakly connected component, N(A^{T}) holds independent signed cycles (m − n + 1 when weakly connected), and L = A^{T}A is the symmetric PSD Laplacian of the underlying undirected graph.'
rebuild:
- 'Why complex inner products need conjugation. Test v = ⟨1, i⟩: v^{T}v = 1² + i² = 0 would assign length 0 to a nonzero vector, whereas v*v = 1(1) + (−i)(i) = 2 > 0.'
- Euler's loop count from Rank-Nullity. For a loopless weakly connected graph with n nodes and m edges, dim N(A) = 1 forces rank r = n − 1, so dim N(A^{T}) = m − r = m − n + 1 independent signed cycles.
sheet:
- 'Change of basis: v = P[v]_{B}, [v]_{B} = P⁻¹v, and [T]_{B} = P⁻¹AP.'
- 'Conjugate transpose: (A*)ᵢⱼ = conj(aⱼᵢ), and (AB)* = B*A*.'
- Hermitian A* = A ⇒ real λ; unitary U*U = I ⇒ |λ| = 1 and ||Uz|| = ||z||.
- 'Function inner product on real continuous functions (or real L² modulo equality almost everywhere) on [−π, π]: ⟨f, g⟩ = ∫_{−π}^{π} f(x)g(x) dx (for complex functions, ∫_{−π}^{π} conj(f(x))g(x) dx).'
- 'Graph Laplacian: L = A^{T}A with x^{T}Lx = ||Ax||² = ∑_{edges} (xⱼ − xᵢ)² ≥ 0.'
devices:
- Similar matrices are the same linear map dressed in two different coordinate systems.
- Transpose in ℝⁿ becomes conjugate transpose A* in Cⁿ.
- Adjacency matrix powers (M^{k})ᵢⱼ count exact walks of length k from node i to node j.
```

## Refreshers

```quarry-refresh
id: linear-algebra/bases-complex-spaces-and-networks/refresh/complex-conjugates-and-modulus
title: Complex conjugates and modulus
plain: A complex number z = a + bi (with a, b ∈ ℝ and i² = −1) plots as a point (a, b) in the plane; its complex conjugate conj(z) = a − bi acts like a mirror reflection across the horizontal real axis, flipping the sign of the imaginary part while keeping the same distance from the origin, with squared modulus |z|² = conj(z) · z = (a − bi)(a + bi) = a² + b² ≥ 0.
why: Lengths and complex inner products in Cⁿ rely on conj(z) · z = a² + b² staying real and nonnegative, ensuring ||u||² = u*u > 0 for every nonzero vector u.
steps:
- 'The problem: find conj(z) and |z| for z = 3 − 4i.'
- 'Flip the sign of the imaginary part: conj(z) = 3 + 4i.'
- Multiply conj(z) · z = (3 + 4i)(3 − 4i) = 3² − (4i)² = 9 − 16(−1) = 9 + 16 = 25.
- 'Take the nonnegative square root: |z| = √{25} = 5.'
- 'Check: √{3² + (−4)²} = √{9 + 16} = 5 confirms the distance from the origin, and reflecting (3, −4) across the real axis gives (3, 4), confirming conj(z) = 3 + 4i.'
tryit:
- id: linear-algebra/bases-complex-spaces-and-networks/refresh/complex-conjugates-and-modulus/try/modulus-of-1-plus-i
  q: Find conj(z) and |z|² for z = 1 + i.
  a: conj(z) = 1 − i and |z|² = (1 − i)(1 + i) = 1 + 1 = 2.
- id: linear-algebra/bases-complex-spaces-and-networks/refresh/complex-conjugates-and-modulus/try/product-of-conjugate-pair
  q: Multiply (2 + 3i)(2 − 3i).
  a: "13, because 2² + 3² = 4 + 9 = 13."
counter:
- wrong: (3 − 4i)(3 + 4i) = 9 − 16 = −7.
  why: Because i² = −1, −(4i)² equals −(−16) = +16, never −16.
  right: (a − bi)(a + bi) = a² + b², always nonnegative.
tips:
- In complex arithmetic, always remember i² = −1 so −b²i² = +b².
- A complex number equals its own conjugate (conj(z) = z) if and only if z is real.
visual:
  kind: point_r
  params:
    x: 3
    "y": -4
    signed: true
  caption: Worked input z = 3 − 4i sits at (3, −4) with modulus |3 − 4i| = 5; its conjugate 3 + 4i reflects across the real axis to (3, 4).
```

```quarry-refresh
id: linear-algebra/bases-complex-spaces-and-networks/refresh/reading-a-directed-graph
title: Nodes and directed edges of a graph
plain: 'Think of a route map with n stops linked by m arrows between distinct stops: a loopless directed graph pairs those n nodes (vertices) with m directed edges (arrows) pointing from a tail node to a distinct head node. Recording each arrow as a row of a matrix turns routing, loops, and flows into linear algebra.'
why: In a loopless directed graph, every incidence matrix row encodes one arrow (−1 at its tail, +1 at its distinct head, and 0 elsewhere), and every adjacency matrix entry records direct links between nodes.
steps:
- 'The problem: encode edge e₁ from node 1 to node 2 in a 3-node graph.'
- 'Create a row with 3 entries, one per node: [node 1, node 2, node 3].'
- Place −1 in the tail column (node 1) where the arrow leaves.
- Place +1 in the head column (node 2) where the arrow arrives, and 0 in unused node 3.
- 'Result: row [−1, 1, 0]. Check: multiplying [−1, 1, 0] by potentials ⟨x₁, x₂, x₃⟩ gives x₂ − x₁, the potential change across edge e₁.'
tryit:
- id: linear-algebra/bases-complex-spaces-and-networks/refresh/reading-a-directed-graph/try/row-sum-of-incidence-matrix
  q: What is the sum of the entries in every row of the incidence matrix of a loopless directed graph?
  a: "0, because each edge has one −1 (tail) and one +1 (head)."
- id: linear-algebra/bases-complex-spaces-and-networks/refresh/reading-a-directed-graph/try/edge-from-3-to-1
  q: Write the 3-node incidence row for a directed edge from node 3 to node 1.
  a: '[1, 0, −1], with −1 at tail node 3 and +1 at head node 1.'
counter:
- wrong: Put +1 at the tail node and −1 at the head node when computing head minus tail.
  why: Ax computes potential difference x_{head} − x_{tail} only when head gets +1 and tail gets −1.
  right: Place −1 at the tail (leaving) and +1 at the head (arriving).
tips:
- Check every row of a loopless incidence matrix by verifying −1 at the edge's tail, +1 at its distinct head, and 0 in every other entry (which also ensures the row sums to 0).
- Because every row sums to 0, the constant vector ⟨1, 1, ..., 1⟩ always lies in N(A).
visual:
  kind: matrix_grid
  params:
    heading: "3-node incidence A"
    labels:
    - n₁
    - n₂
    - n₃
    rows:
    - - -1
      - 1
      - 0
    - - 0
      - -1
      - 1
    - - -1
      - 0
      - 1
    augmented: false
  caption: Each row marks tail (−1) and head (+1) for edges 1→2, 2→3, and 1→3.
```

## Vocabulary

```quarry-vocab
- id: linear-algebra/bases-complex-spaces-and-networks/term/change-of-basis-matrix
  term: change-of-basis matrix
  pronunciation: CHAYNJ uv BAY-sis MAY-triks
  plain: The invertible matrix P = [b₁ ... bₙ] whose columns are the vectors of basis B, translating B-coordinates into standard coordinates via v = P[v]_{B}.
  like: A currency converter switching prices cleanly between two coordinate units.
  example: For B = {⟨3, 1⟩, ⟨2, 1⟩}, P = [3, 2; 1, 1] converts [v]_{B} = ⟨1, 2⟩ to v = ⟨7, 3⟩.
  visual:
    kind: compose
    params:
      x: '[v]_B'
      inner: P
      mid: v
      outer: P⁻¹
      out: '[v]_B'
    caption: Multiplying by P converts B-coordinates to standard form; P⁻¹ converts back.
- id: linear-algebra/bases-complex-spaces-and-networks/term/similar-matrices
  term: similar matrices
  pronunciation: SIM-uh-ler MAY-trih-seez
  plain: Two n × n matrices A and B related by B = P⁻¹AP for some invertible matrix P, representing the exact same linear operator in two different bases.
  like: Two photos of the same sculpture taken from different camera angles.
  example: A = [5, −6; 2, −2] and [1, 0; 3, 2] are similar via P = [3, 2; 1, 1], sharing trace 3, det 2, and eigenvalues 1, 2.
  visual:
    kind: value_rows
    params:
      headings:
      - Property
      - A
      - P⁻¹AP
      rows:
      - - Trace
        - "3"
        - "3 (same)"
      - - Determinant
        - "2"
        - "2 (same)"
      - - Eigenvalues
        - "1, 2"
        - "1, 2 (same)"
      focus:
      - 1
      - 2
      - 3
    caption: Similarity B = P⁻¹AP preserves trace, determinant, rank, and eigenvalues.
- id: linear-algebra/bases-complex-spaces-and-networks/term/hermitian-matrix
  term: Hermitian matrix
  pronunciation: her-MEE-shun MAY-triks
  plain: A complex square matrix H equal to its own conjugate transpose (H* = H), generalizing real symmetric matrices with guaranteed real eigenvalues, orthogonal eigenvectors for distinct eigenvalues, and an orthonormal eigenbasis.
  like: A symmetric mirror that flips imaginary signs across the main diagonal.
  example: H = [2, 1 − i; 1 + i, 3] is Hermitian with real eigenvalues 4 and 1.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Symmetry
        - H* = H
      - - Eigenvalues
        - Always real
      - - Diagonal form
        - H = UDU*
    caption: Hermitian matrices extend the Spectral Theorem cleanly to complex spaces.
- id: linear-algebra/bases-complex-spaces-and-networks/term/unitary-matrix
  term: unitary matrix
  pronunciation: YOO-nih-ter-ee MAY-triks
  plain: A complex square matrix U satisfying U*U = UU* = I (so U⁻¹ = U*), preserving complex inner products, vector lengths, and placing all eigenvalues on the unit circle |λ| = 1.
  like: The complex counterpart of an orthogonal rotation or reflection matrix.
  example: The 90° rotation [0, −1; 1, 0] is unitary with eigenvalues i and −i (both |λ| = 1).
  visual:
    kind: unit_circle
    params:
      deg: 90
      coords: true
      label: i
    caption: Every eigenvalue of a unitary matrix sits on the unit circle |λ| = 1, such as i at 90°.
- id: linear-algebra/bases-complex-spaces-and-networks/term/inner-product-space
  term: inner product space
  pronunciation: IN-er PROD-ukt spays
  plain: A vector space equipped with a bracket ⟨u, v⟩ that is bilinear, symmetric, and positive definite over ℝ (or conjugate-symmetric, positive definite, conjugate-linear in the first argument, and linear in the second over C under this unit's convention), defining lengths and angles even for functions and polynomials.
  like: A generalized dot product that measures overlap between waves or functions via an integral.
  example: On real continuous functions over [−π, π], ⟨f, g⟩ = ∫_{−π}^{π} f(x)g(x) dx (for complex functions, ∫_{−π}^{π} conj(f(x))g(x) dx) makes sin x and cos x orthogonal.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -3.14159265
      - 3.14159265
      yr:
      - -1.5
      - 1.5
      compare:
        fn: cos
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: On [−π, π], sin x (solid) and cos x (dashed) satisfy ∫_{−π}^{π} sin x cos x dx = 0, making them orthogonal functions.
- id: linear-algebra/bases-complex-spaces-and-networks/term/incidence-matrix
  term: incidence matrix
  pronunciation: IN-sih-dunts MAY-triks
  plain: An m × n matrix A representing a loopless directed graph with m edges and n nodes, where each edge row puts −1 at its tail node, +1 at its distinct head node, and 0 elsewhere (a self-loop would cancel to a zero row and hide which vertex that loop attaches to, even though the vertex keeps its column).
  like: A ledger recording which node sends and which node receives along every wire in a circuit.
  example: A 3-node path 1 → 2 → 3 has incidence matrix [−1, 1, 0; 0, −1, 1].
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          N1((1)) -->|e1| N2((2))
          N2 -->|e2| N3((3))
          N1 -->|e3| N3
      title: Three-node directed triangle graph
    caption: 'Three nodes and three directed edges form one independent signed cycle in N(A^{T}): traversing 1 → 2 → 3 → 1 follows e₁ and e₂ forward and crosses e₃ backward, giving the circulation vector y = ⟨1, 1, −1⟩ with A^{T}y = 0.'
```
