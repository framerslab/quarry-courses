---
id: fee3bc62-5aa7-5d1e-95cd-75917c43ebba
slug: vector-spaces-and-subspaces
title: Vector spaces and subspaces
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Vector spaces and subspaces

## In plain words

A **vector space** V over ℝ is any collection of objects (vectors in ℝⁿ, polynomials, matrices, or functions) closed under addition and scalar multiplication and obeying eight defining axioms: addition is associative and commutative with a zero vector 0 and additive inverses −v, and scalar multiplication satisfies c(u + v) = cu + cv, (c + d)u = cu + du, c(du) = (cd)u, and 1u = u. A subset W of V is a **subspace** when it contains 0 and stays closed under both addition and scalar multiplication. Every matrix creates two flagship subspaces: its **column space** C(A) and its **nullspace** N(A).

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A[Test W] --> B{0 in W?}
      B -->|No| F[Not subspace]
      B -->|Yes| C{u+v and cu in W?}
      C -->|Yes| D[Subspace]
      C -->|No| F
  title: The three-part subspace test
caption: Check zero membership first, then test closure under both addition and scalar scaling.
```

![The three-part subspace test. Test W leads to 0 in W? 0 in W? leads to Not subspace (No) and u+v and cu in W? (Yes). u+v and cu in W? leads to Subspace (Yes) and Not subspace (No). 0 in W? and u+v and cu in W? stand in diamonds.](./assets/diagrams/vector-spaces-and-subspaces-picture-1.svg)

## Why it works

Treating polynomials, 2 × 2 matrices, and finite-dimensional signal spaces as vector spaces lets every theorem built from the vector space axioms alone (such as linear independence, basis, dimension, and linear maps) transfer directly. The three subspace tests suffice for a subset W of an ambient vector space V because associativity, commutativity, and distributivity are already inherited from V; checking that 0 ∈ W and that W is closed under addition and scalar multiplication ensures the restricted operations stay inside W (and scaling by −1 supplies additive inverses). Tools like orthogonal projection and least squares require an inner product as well, and infinite-dimensional signal or function spaces need extra care.

## The rule

Subspace Test: a subset W of a vector space V is a subspace if and only if (1) 0 ∈ W, (2) u + v ∈ W whenever u, v ∈ W, and (3) cu ∈ W whenever u ∈ W and c ∈ ℝ (equivalently, 0 ∈ W and cu + dv ∈ W for all u, v ∈ W and c, d ∈ ℝ). For an m × n matrix A, C(A) = {Ax : x ∈ ℝⁿ} is a subspace of ℝ^{m} and N(A) = {x ∈ ℝⁿ : Ax = 0} is a subspace of ℝⁿ.

## How to do it

1. Check first whether the zero vector of V satisfies the defining rule of W; if not, stop immediately because W cannot be a subspace.
2. Take two arbitrary elements u, v ∈ W and verify that their sum u + v still satisfies W's rule.
3. Take an arbitrary element u ∈ W and any real scalar c ∈ ℝ (including negative scalars) and verify cu satisfies W's rule.
4. To show W is not a subspace, either show that 0 ∉ W or give one explicit numeric counterexample violating closure under addition or scalar multiplication.

## Table

```quarry-table
head:
- Subset of ℝ³
- Contains 0?
- Closed under + and ×?
- Subspace?
rows:
- - Plane x − 2y + z = 0
  - "Yes"
  - "Yes"
  - Yes (2D subspace)
- - Shifted plane x − 2y + z = 3
  - No (0 ≠ 3)
  - "No"
  - No (affine plane)
- - Closed first octant x, y, z ≥ 0
  - "Yes"
  - Fails c = −1
  - "No"
- - Line t⟨1, −2, 4⟩
  - Yes (t = 0)
  - "Yes"
  - Yes (1D subspace)
```

## Worked example

```quarry-example
id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/example
title: Testing two planes in ℝ³ for the subspace property
q: 'Determine whether W₁ = {⟨x, y, z⟩ : x − 2y + z = 0} and W₂ = {⟨x, y, z⟩ : x − 2y + z = 3} are subspaces of ℝ³.'
steps:
- do: 'For W₁, check zero: 0 − 2(0) + 0 = 0, so ⟨0, 0, 0⟩ ∈ W₁.'
  because: The homogeneous equation holds at the origin.
- do: 'For u = ⟨u₁, u₂, u₃⟩ and v = ⟨v₁, v₂, v₃⟩ in W₁ and scalar c ∈ ℝ: (cu₁ + v₁) − 2(cu₂ + v₂) + (cu₃ + v₃) = c(u₁ − 2u₂ + u₃) + (v₁ − 2v₂ + v₃) = c(0) + 0 = 0.'
  because: One line verifies closure under both addition (c = 1) and scalar multiplication (v = 0).
- do: 'For W₂, test ⟨0, 0, 0⟩: 0 − 2(0) + 0 = 0 ≠ 3, so ⟨0, 0, 0⟩ ∉ W₂.'
  because: Missing the zero vector disqualifies W₂ immediately.
a: W₁ is a subspace of ℝ³; W₂ is not a subspace
check: W₁ is the nullspace of the 1 × 3 matrix [1, −2, 1], whereas W₂ is shifted away from the origin.
```

## The trap

Assuming the union of two subspaces is a subspace. The union of the x-axis and y-axis in ℝ² contains ⟨1, 0⟩ and ⟨0, 1⟩, yet their sum ⟨1, 1⟩ lies on neither axis. (Intersections of subspaces are always subspaces; the union of two subspaces of the same vector space is a subspace if and only if one is contained in the other.)

## Other ways to see it

```quarry-ways
- label: As flat slices through the origin
  text: The only subspaces of ℝ³ are {0}, lines through the origin, planes through the origin, and all of ℝ³ itself, never curved surfaces or shifted planes.
- label: As solution sets of Ax = 0
  text: Any homogeneous linear constraint Ax = 0 automatically passes the subspace test because A0 = 0, A(u + v) = 0 + 0 = 0, and A(cu) = c0 = 0.
- label: 'Beyond ℝⁿ: polynomials and matrices'
  text: The space P₂ of polynomials a + bt + ct² and the space M_{2×2} of 2 × 2 matrices add and scale entrywise, obeying every vector space axiom.
```

## Ways to say and write it

```quarry-forms
words: A subspace contains the zero vector and never escapes when you add or scale its elements.
sentence: Every nullspace N(A) and column space C(A) is automatically a subspace.
math:
- "0 ∈ W"
- u, v ∈ W ⇒ u + v ∈ W
- u ∈ W, c ∈ ℝ ⇒ cu ∈ W
analogy: 'A subspace is a closed club centered at zero: mixing or scaling any members always keeps you inside the club.'
```

## Strategy

```quarry-strategy
title: Proving or disproving that W is a subspace
steps:
- Plug in 0 first; if 0 fails, stop with that one counterexample.
- Test c = −1 if W has inequalities like x ≥ 0.
- Test two simple vectors like u = ⟨1, 1⟩ and v = ⟨1, 1⟩ if W has nonlinear powers like y = x².
- If all checks look linear and homogeneous, prove 0 ∈ W and c₁u + c₂v ∈ W algebraically.
flow:
- ask: Is the zero vector in W?
  "yes": Test whether u + v and cu stay in W for all u, v ∈ W and all c ∈ ℝ.
  "no": 'Stop: W is not a subspace.'
```

## Common mistakes

```quarry-counter
- wrong: The union of two distinct lines through the origin in ℝ² is a subspace.
  why: Choosing a nonzero vector from each distinct line and adding them produces a vector off both lines, breaking closure under addition (only when the two lines coincide is their union a subspace).
  right: The intersection of any two subspaces is a subspace, whereas their union is only a subspace when one sits inside the other.
```

## Tips

- Always test 0 ∈ W first because a single failed check immediately rules out a subspace (catching every shifted line or plane).
- Remember that C(A) lives in ℝ^{m} (the output space) while N(A) lives in ℝⁿ (the input space).

## Reminders

```quarry-remind
- skill: Rank, free variables, and solutions
  text: The nullspace N(A) is the exact solution set of the homogeneous system Ax = 0.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/ladder/first-quadrant-not-a-subspace
  title: Why the closed first quadrant fails
  q: 'Is Q = {⟨x, y⟩ ∈ ℝ² : x ≥ 0 and y ≥ 0} a subspace of ℝ²?'
  steps:
  - do: Notice ⟨0, 0⟩ ∈ Q and Q is closed under addition, but test c = −1 on u = ⟨1, 2⟩ ∈ Q.
    because: Scalar multiplication must hold for every real scalar, negative scalars included.
  - do: (−1)⟨1, 2⟩ = ⟨−1, −2⟩ ∉ Q, so Q is not a subspace.
    because: One counterexample disproves closure under scalar multiplication.
  a: No; it fails scalar multiplication by negative scalars
  check: ⟨1, 2⟩ ∈ Q, yet −⟨1, 2⟩ = ⟨−1, −2⟩ leaves Q.
- id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/ladder/parabola-fails-linearity
  title: Why the parabola y = x² fails
  q: 'Is P = {⟨x, x²⟩ : x ∈ ℝ} a subspace of ℝ²?'
  steps:
  - do: ⟨0, 0⟩ ∈ P, so test scalar scaling on u = ⟨1, 1⟩ ∈ P with c = 2.
    because: Containing the zero vector does not guarantee closure under scaling; for y = x², doubling x multiplies x² by 4 rather than 2, so testing c = 2 on u = ⟨1, 1⟩ checks whether 2u = ⟨2, 2⟩ meets the parabola requirement y = 4 at x = 2.
  - do: "2u = ⟨2, 2⟩, but on the parabola x = 2 requires y = 2² = 4 ≠ 2, so 2u ∉ P."
    because: 'P is not closed under scalar multiplication (nor addition: ⟨1, 1⟩ + ⟨1, 1⟩ = ⟨2, 2⟩ ∉ P).'
  a: No; 2⟨1, 1⟩ = ⟨2, 2⟩ does not satisfy y = x²
  check: At x = 2, y = 4 ≠ 2.
- id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/ladder/proving-nullspace-is-subspace
  title: Proving N(A) is always a subspace
  q: 'Prove that for any m × n matrix A, N(A) = {x ∈ ℝⁿ : Ax = 0} is a subspace of ℝⁿ.'
  steps:
  - do: 'Check zero: A0 = 0, so 0 ∈ N(A).'
    because: Every homogeneous system has the zero solution.
  - do: 'For u, v ∈ N(A) and c ∈ ℝ: A(u + v) = Au + Av = 0 + 0 = 0 and A(cu) = c(Au) = c0 = 0.'
    because: Matrix multiplication distributes over addition and pulls out scalars.
  a: N(A) passes all three subspace axioms for every matrix A
  check: 'Check directly for any u, v ∈ N(A) and c, d ∈ ℝ: A0 = 0 confirms 0 ∈ N(A), and A(cu + dv) = c(Au) + d(Av) = c0 + d0 = 0 confirms closure under both addition (c = d = 1) and scalar multiplication (d = 0).'
- id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/ladder/describe-column-space-line
  title: Describing a matrix's column space
  q: Describe C(A) geometrically for A = [1, 2; 2, 4; 3, 6].
  steps:
  - do: 'Observe that column 2 equals 2 times column 1: ⟨2, 4, 6⟩ = 2⟨1, 2, 3⟩.'
    because: All linear combinations of both columns reduce to multiples of ⟨1, 2, 3⟩.
  - do: 'Therefore C(A) = {t⟨1, 2, 3⟩ : t ∈ ℝ}, a line through the origin in ℝ³.'
    because: The span of one nonzero vector in ℝ³ is a line through the origin.
  a: The line through the origin in ℝ³ spanned by ⟨1, 2, 3⟩
  check: For any x = ⟨x₁, x₂⟩, Ax = (x₁ + 2x₂)⟨1, 2, 3⟩, so every output lies on that line; conversely, for any t ∈ ℝ, A⟨t, 0⟩ = t⟨1, 2, 3⟩, so every point on the line is reached.
```

## Flash cards

```quarry-flash
- id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/flash/three-subspace-conditions
  q: What three conditions make a subset W a subspace of vector space V?
  a: "0 ∈ W, closure under vector addition (u + v ∈ W), and closure under scalar multiplication (cu ∈ W)."
- id: linear-algebra/vector-spaces-and-transformations/vector-spaces-and-subspaces/flash/ambient-spaces-of-ca-and-na
  q: For a 3 × 5 matrix A, which space contains C(A) and which contains N(A)?
  a: C(A) lies in ℝ³ (columns have 3 entries) and N(A) lies in ℝ⁵ (solutions x have 5 entries).
```
