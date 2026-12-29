---
id: de816ef0-5d89-5109-a1e1-79e08257e87a
slug: overview
title: Vector spaces and transformations
version: "1.0.0"
contentType: reference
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
  lessons:
  - vector-spaces-and-subspaces
  - linear-independence-basis-and-dimension
  - four-fundamental-subspaces-and-rank-nullity
  - linear-transformations-and-matrices
---

# Vector spaces and transformations

## The story

Vectors need not be arrows in ℝ² or ℝ³: polynomials, matrices, and signals obey the exact same addition and scaling rules. This unit formalizes vector spaces, subspaces, linear independence, basis, and dimension, maps every matrix to its four fundamental subspaces through the Rank-Nullity Theorem, and connects linear transformations to the geometry of matrices.

## In picture-book words

```quarry-eli5
text: |-
  Imagine a city map drawn on a transparent sheet of plastic. A linear transformation stretches, rotates, shears, reflects, or collapses that sheet while pinning the origin (0, 0) in place, mapping every straight line to a straight line or a single point, sending parallel lines to lines with the same direction (which may coincide or collapse to points), and preserving equal spacing along every line.

  Because linearity preserves vector addition and scalar multiplication (not merely straight grid lines), watching where the two unit arrows e₁ and e₂ land determines where every point on the sheet goes. A basis is a lean, non-redundant set of arrows that can reach every point in a space without wasting an arrow.

  Every matrix splits its input space and output space into four linked rooms: the vectors it maps to zero, the input directions it actually uses, the reachable outputs, and the vectors in the output space (codomain) that stand perpendicular to every reachable output (with 0 as the only reachable vector in the left nullspace).
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 1
      - 0
      - e₁
    - - 0
      - 0
      - 0
      - 1
      - e₂
    - - 0
      - 0
      - 2
      - 1
      - v
    - - 0
      - 0
      - -1
      - 2
      - Tv
    guides: []
    angle: []
  caption: A 90° counterclockwise rotation carries the arrow v = ⟨2, 1⟩ to Tv = ⟨−1, 2⟩ while preserving length and right angles.
```

## The plan

```quarry-plan
know:
- A subset W of a vector space V is a subspace if and only if 0 ∈ W, u + v ∈ W for all u, v ∈ W, and cu ∈ W for all c ∈ ℝ and u ∈ W.
- Vectors v₁, ..., v_{k} are linearly independent when c₁v₁ + ... + c_{k}v_{k} = 0 implies c₁ = ... = c_{k} = 0.
- A basis of V is a linearly independent spanning set; every basis of V has the same size, called dim(V).
- 'For an m × n matrix A of rank r: dim C(A) = dim C(A^{T}) = r, dim N(A) = n − r, and dim N(A^{T}) = m − r (Rank-Nullity: r + nullity = n).'
- 'Every linear map T: ℝⁿ → ℝ^{m} has a unique standard matrix A = [T(e₁) ... T(eₙ)] with ker(T) = N(A) and range(T) = C(A).'
rebuild:
- Basis for C(A) vs C(A^{T}). Row reduction can change the column space (even though some row operations leave it unchanged), so always take the pivot columns from original A for C(A); row operations always keep the row space intact, so take the nonzero rows of RREF for C(A^{T}).
- 'Standard matrix of a linear map on ℝ². For any linear transformation T: ℝ² → ℝ², compute where ⟨1, 0⟩ and ⟨0, 1⟩ land and stack those two output vectors as columns 1 and 2 (nonlinear geometry maps, such as nonzero translations, have no standard matrix).'
sheet:
- 'Subspace test: (1) 0 ∈ W, (2) closed under +, (3) closed under scalar ×.'
- 'Rank-Nullity Theorem: rank(A) + nullity(A) = n.'
- "2D rotation by θ: R(θ) = [cos θ, −sin θ; sin θ, cos θ]."
- "2D horizontal shear by k: S(k) = [1, k; 0, 1]."
- 'Composition of linear maps: if T has matrix A (T(x) = Ax) and S has matrix B (S(y) = By), then (S ∘ T)(x) = S(T(x)) = B(Ax) = (BA)x.'
devices:
- Pivot columns of original A span C(A); nonzero rows of RREF span C(A^{T}).
- 'A basis is the sweet spot: no redundant vectors (independent) and no missing directions (spanning).'
- 'Linear maps fix the origin: if T(0) ≠ 0, stop immediately; it is not linear.'
```

## Refreshers

```quarry-refresh
id: linear-algebra/vector-spaces-and-transformations/refresh/column-combinations-and-ax
title: Reading Ax as a column combination
plain: Multiplying an m × n matrix A by a vector x ∈ ℝⁿ forms the linear combination x₁a₁ + x₂a₂ + ... + xₙaₙ of the columns of A. Therefore Ax = b has a solution if and only if b can be built from A's columns.
why: The column space C(A) is literally the set of all outputs Ax, and the nullspace N(A) is the set of all weight vectors x whose column combination cancels to 0.
steps:
- 'The problem: write [2, 1; −1, 3] ⟨4, −2⟩ as a linear combination of columns.'
- Identify column 1 as ⟨2, −1⟩ and column 2 as ⟨1, 3⟩.
- 'Multiply column 1 by 4 and column 2 by −2: 4⟨2, −1⟩ + (−2)⟨1, 3⟩.'
- Compute ⟨8, −4⟩ + ⟨−2, −6⟩ = ⟨6, −10⟩.
- 'Check with row dot products: 2(4) + 1(−2) = 6 and (−1)(4) + 3(−2) = −10.'
tryit:
- id: linear-algebra/vector-spaces-and-transformations/refresh/column-combinations-and-ax/try/ax-on-standard-basis-e2
  q: For any 3 × 3 matrix A, what vector equals A⟨0, 1, 0⟩?
  a: The second column of A, because 0a₁ + 1a₂ + 0a₃ = a₂.
- id: linear-algebra/vector-spaces-and-transformations/refresh/column-combinations-and-ax/try/zero-combination-test
  q: Find a nonzero vector x such that [1, 2; 3, 6] x = ⟨0, 0⟩.
  a: x = ⟨−2, 1⟩ (or any nonzero multiple), because −2⟨1, 3⟩ + 1⟨2, 6⟩ = ⟨0, 0⟩.
counter:
- wrong: A⟨0, 1, 0⟩ extracts the second row of A.
  why: Right multiplication by a general column vector forms a weighted linear combination of the columns of A, and multiplying by the standard basis vector eⱼ specifically selects column j (never row j).
  right: Aeⱼ always equals column j of A.
tips:
- Remember Aeⱼ = column j of A; that identity builds every standard transformation matrix.
- A nonzero solution to Ax = 0 proves the columns of A are linearly dependent.
visual:
  kind: matrix_grid
  params:
    heading: Columns of A
    labels:
    - a₁
    - a₂
    rows:
    - - 2
      - 1
    - - -1
      - 3
    augmented: false
  caption: Ax multiplies column a₁ by x₁ and column a₂ by x₂ before adding.
```

```quarry-refresh
id: linear-algebra/vector-spaces-and-transformations/refresh/function-composition-order
title: Order in function composition
plain: When two functions S and T are composed as (S ∘ T)(x) = S(T(x)), the inner function T acts on x first, and the outer function S acts on the result T(x) second.
why: 'Linear transformations compose through matrix multiplication in the exact same right-to-left order: if T has matrix A and S has matrix B, then S(T(x)) has matrix BA.'
steps:
- 'The problem: for T(x) = 2x and S(x) = x + 3, compare S(T(4)) and T(S(4)).'
- 'For S(T(4)), apply inner T first: T(4) = 8, then S(8) = 11.'
- 'For T(S(4)), apply inner S first: S(4) = 7, then T(7) = 14.'
- Notice 11 ≠ 14 because composition order changes the result.
- 'Check: S(T(x)) = 2x + 3 while T(S(x)) = 2(x + 3) = 2x + 6.'
tryit:
- id: linear-algebra/vector-spaces-and-transformations/refresh/function-composition-order/try/first-map-on-right
  q: If a matrix product BA acts on a vector x as BAx, which matrix transforms x first?
  a: A acts first to produce Ax, then B acts on Ax to produce B(Ax).
- id: linear-algebra/vector-spaces-and-transformations/refresh/function-composition-order/try/reflect-then-scale
  q: If T reflects x to −x and S triples its input, what is S(T(5))?
  a: −15, because T(5) = −5 and S(−5) = −15.
counter:
- wrong: In (BA)x, apply B first because B stands on the left.
  why: Vectors stand on the right of matrices, so the matrix nearest x acts first.
  right: 'Read matrix products on column vectors from right to left: A first, then B.'
tips:
- Keep parentheses visible as B(Ax) whenever composing geometric operations like rotate-then-shear.
- Only special pairs of transformations commute.
visual:
  kind: compose
  params:
    x: x
    inner: 'T: apply A'
    mid: Ax
    outer: 'S: apply B'
    out: (BA)x
  caption: In S(T(x)) = (BA)x, the inner map A acts on x first and B acts second.
```

## Vocabulary

```quarry-vocab
- id: linear-algebra/vector-spaces-and-transformations/term/subspace
  term: subspace
  pronunciation: SUB-spays
  plain: A nonempty subset W of a vector space V that contains the zero vector and stays inside W under every vector sum u + v and scalar multiple cu.
  like: A flat sheet or line passing straight through the origin so scaling and adding arrows never leaves it.
  example: Every plane ax + by + cz = 0 through the origin is a subspace of ℝ³.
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
        - 4
        - 2
        - "2u"
      - - 0
        - 0
        - -2
        - -1
        - −u
      guides:
      - - -4
        - -2
        - 6
        - 3
      angle: []
    caption: Any line through the origin is closed under addition and scalar multiplication.
- id: linear-algebra/vector-spaces-and-transformations/term/linear-independence
  term: linear independence
  pronunciation: LIN-ee-er in-dih-PEN-dunts
  plain: 'The property of a vector set {v₁, ..., v_{k}} that no vector is a linear combination of the others: c₁v₁ + ... + c_{k}v_{k} = 0 forces every cᵢ = 0.'
  like: A crew where no member duplicates work the rest of the team can already do together.
  example: ⟨1, 0⟩ and ⟨0, 1⟩ are linearly independent; ⟨1, 2⟩ and ⟨3, 6⟩ are dependent.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 1
        - v₁
      - - 0
        - 0
        - 1
        - 3
        - v₂
      guides: []
      angle: []
    caption: Non-collinear vectors v₁ = ⟨3, 1⟩ and v₂ = ⟨1, 3⟩ point along independent directions.
- id: linear-algebra/vector-spaces-and-transformations/term/basis
  term: basis
  pronunciation: BAY-sis
  plain: A set of vectors in a vector space V that is both linearly independent and spans all of V; once ordered as (b₁, ..., bₙ), it gives every vector in V one unique coordinate list.
  like: A minimal set of grid axes that labels every address in the room once and only once.
  example: '{⟨2, 1⟩, ⟨1, 2⟩} is a basis of ℝ² because it has 2 independent vectors.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 2
        - 1
        - b₁
      - - 0
        - 0
        - 1
        - 2
        - b₂
      - - 0
        - 0
        - 5
        - 4
        - "2b₁+b₂"
      guides:
      - - 0
        - 0
        - 4
        - 2
      - - 4
        - 2
        - 5
        - 4
      angle: []
    caption: Ordered basis (b₁, b₂) gives ⟨5, 4⟩ the unique coordinate pair (2, 1); reversing the basis order to (b₂, b₁) gives (1, 2).
- id: linear-algebra/vector-spaces-and-transformations/term/dimension
  term: dimension
  pronunciation: dih-MEN-shun
  plain: The exact number of vectors in any basis of a vector space V, written dim(V).
  like: The number of independent coordinates required to pinpoint any object in the space.
  example: dim(ℝ³) = 3, dim(P₂) = 3, dim(M_{2×2}) = 4 (with standard basis matrices Eᵢⱼ having 1 in entry (i, j) and 0 elsewhere), and the zero subspace {0} has dimension 0.
  visual:
    kind: value_rows
    params:
      headings:
      - Space
      - Standard basis
      - dim
      rows:
      - - ℝ³
        - e₁, e₂, e₃
        - "3"
      - - P₂
        - "1, t, t²"
        - "3"
      - - M₂ₓ₂
        - E₁₁,E₁₂,E₂₁,E₂₂
        - "4"
      focus:
      - 2
    caption: Dimension counts basis elements across vectors, polynomials, and matrices; Eᵢⱼ denotes the matrix with 1 in entry (i, j) and 0 elsewhere, so E₁₁, E₁₂, E₂₁, E₂₂ form a basis of M_{2×2}.
- id: linear-algebra/vector-spaces-and-transformations/term/nullspace
  term: nullspace
  pronunciation: NUL-spays
  plain: 'The subspace N(A) = {x ∈ ℝⁿ : Ax = 0} of all vectors mapped to zero by an m × n matrix A, also called the kernel of the transformation x ↦ Ax.'
  like: 'The blind spot of a camera: every motion along these directions produces zero change in the image.'
  example: For A = [1, 2; 2, 4], N(A) is the line spanned by ⟨−2, 1⟩.
  visual:
    kind: mapping
    params:
      pairs:
      - - ⟨0, 0⟩
        - "0"
      - - ⟨−2, 1⟩
        - "0"
      - - ⟨4, −2⟩
        - "0"
      ok: true
    caption: Every multiple of ⟨−2, 1⟩ collapses to the zero vector under A = [1, 2; 2, 4].
- id: linear-algebra/vector-spaces-and-transformations/term/linear-transformation
  term: linear transformation
  pronunciation: LIN-ee-er tranz-for-MAY-shun
  plain: 'A map T: V → W preserving both vector addition and scalar multiplication: T(u + v) = T(u) + T(v) and T(cu) = cT(u) for all u, v ∈ V and c ∈ ℝ.'
  like: A uniform grid warp that fixes the origin, maps every line to a line or a point, preserves equal spacing along lines, and sends noncollapsed parallel lines to the same direction (possibly coinciding).
  example: Rotation by θ about the origin, orthogonal projection onto a line through the origin, and differentiation on polynomials are all linear transformations.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Additivity
        - T(u+v) = Tu+Tv
      - - Homogeneity
        - T(cu) = cT(u)
      - - Combined
        - T(cu+dv)=cTu+dTv
    caption: Preserving sums and scalar multiples defines every linear transformation.
```
