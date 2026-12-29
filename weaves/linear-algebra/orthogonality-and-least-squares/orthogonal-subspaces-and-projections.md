---
id: "66b0bc75-bec1-5c25-9506-7e41ba66e67f"
slug: orthogonal-subspaces-and-projections
title: Orthogonal subspaces and projections
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Orthogonal subspaces and projections

## In plain words

Picture stretching the shortest taut string from a point in the air to a wide flat plane: the string meets the plane at a right angle and marks the single closest point on that plane. In ℝⁿ, two subspaces V and W are **orthogonal** when every vector in V dots to 0 with every vector in W, and the **orthogonal complement** of W holds every vector perpendicular to W. The **orthogonal projection** p = Pb of b onto W = C(A) finds the unique vector in W closest to b by forcing the residual error e = b − p to be perpendicular to W, where the projection matrix P maps every input b to its closest point in W (leaving vectors already in W unchanged, P² = P).

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 1
    - 3
    - b
  - - 0
    - 0
    - 2
    - 1
    - p
  - - 2
    - 1
    - 1
    - 3
    - e
  guides:
  - - 0
    - 0
    - 4
    - 2
  angle: []
caption: Projection p = ⟨2, 1⟩ lies on line a = ⟨2, 1⟩ with perpendicular error e = b − p = ⟨−1, 2⟩.
```

![b from (0, 0) to (1, 3). p from (0, 0) to (2, 1). e from (2, 1) to (1, 3). Dashed guides: (0, 0) to (4, 2).](./assets/diagrams/orthogonal-subspaces-and-projections-picture-1.svg)

## Why it works

Every matrix splits ℝⁿ into orthogonal complements C(A^{T}) and N(A), and splits ℝ^{m} into C(A) and N(A^{T}). Orthogonal projection turns that geometry into an explicit matrix P that decomposes any vector into its in-subspace signal p plus perpendicular residual e.

## The rule

For a nonzero line along a: p = [[a^{T}b|a^{T}a]] a and P = [[aa^{T}|a^{T}a]]. For subspace W = C(A) where A has independent columns: solve A^{T}Ax̂ = A^{T}b so p = Ax̂ = Pb with P = A(A^{T}A)⁻¹A^{T} and residual e = b − p ∈ N(A^{T}). Every orthogonal projection matrix satisfies P² = P (projecting twice changes nothing) and P^{T} = P (symmetric). Moreover, I − P projects onto the orthogonal complement of W.

## How to do it

1. To project b onto a single nonzero vector a, compute scalar x̂ = [[a^{T}b|a^{T}a]] and set p = x̂a.
2. To project b onto C(A) (independent columns), compute A^{T}A and A^{T}b.
3. Solve the square system A^{T}Ax̂ = A^{T}b for x̂.
4. Compute the projection p = Ax̂ and residual error e = b − p.
5. Verify orthogonality by confirming A^{T}e = 0 and ||b||² = ||p||² + ||e||².

## Table

```quarry-table
head:
- Target subspace
- Projection p
- Projection matrix P
- Error e = b − p
rows:
- - Line along nonzero a
  - '[[a^{T}b|a^{T}a]] a'
  - '[[aa^{T}|a^{T}a]]'
  - Orthogonal to a
- - Subspace C(A) (indep. cols)
  - Ax̂ with A^{T}Ax̂ = A^{T}b
  - A(A^{T}A)⁻¹A^{T}
  - In N(A^{T}), so A^{T}e = 0
- - Subspace C(Q) (orthonormal cols)
  - QQ^{T}b = ∑ (qᵢ · b)qᵢ
  - QQ^{T}
  - Orthogonal to every qᵢ
```

## Worked example

```quarry-example
id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/example
title: Projecting a vector onto a plane in ℝ³
q: Project b = ⟨1, 2, 3⟩ onto the plane W = C(A) spanned by a₁ = ⟨1, 1, 0⟩ and a₂ = ⟨0, 1, 1⟩, and find the residual e.
steps:
- do: Set A = [1, 0; 1, 1; 0, 1] and compute A^{T}A = [2, 1; 1, 2] and A^{T}b = ⟨1+2+0, 0+2+3⟩ = ⟨3, 5⟩.
  because: The normal matrix A^{T}A holds column dot products and A^{T}b holds column dots with b.
- do: 'Solve [2, 1; 1, 2] x̂ = ⟨3, 5⟩ using (A^{T}A)⁻¹ = [[1|3]] [2, −1; −1, 2]: x̂ = [[1|3]] ⟨6 − 5, −3 + 10⟩ = ⟨[[1|3]], [[7|3]]⟩.'
  because: det(A^{T}A) = 4 − 1 = 3 ≠ 0 ensures a unique solution, and multiplying [2, 1; 1, 2][2, −1; −1, 2] = [3, 0; 0, 3] = 3I verifies (A^{T}A)⁻¹ = [[1|3]] [2, −1; −1, 2].
- do: Compute p = Ax̂ = [[1|3]]⟨1, 1, 0⟩ + [[7|3]]⟨0, 1, 1⟩ = ⟨[[1|3]], [[8|3]], [[7|3]]⟩.
  because: p is the linear combination of A's columns weighted by x̂.
- do: Compute error e = b − p = ⟨1 − [[1|3]], 2 − [[8|3]], 3 − [[7|3]]⟩ = ⟨[[2|3]], −[[2|3]], [[2|3]]⟩.
  because: Subtracting the projection leaves the component perpendicular to the plane.
a: p = ⟨[[1|3]], [[8|3]], [[7|3]]⟩ and e = ⟨[[2|3]], −[[2|3]], [[2|3]]⟩
check: a₁ · e = [[2|3]] − [[2|3]] + 0 = 0, a₂ · e = 0 − [[2|3]] + [[2|3]] = 0, and ||p||² + ||e||² = [[114|9]] + [[12|9]] = 14 = ||b||².
```

## The trap

Trying to cancel A(A^{T}A)⁻¹A^{T} into A(A⁻¹(A^{T})⁻¹)A^{T} = I for a rectangular matrix A. When A is tall (m > n) with n linearly independent columns, A is not square and has no inverse, so A(A^{T}A)⁻¹A^{T} is a rank-n projection matrix, never I_{m}.

## Other ways to see it

```quarry-ways
- label: As orthogonal decomposition b = p + e
  text: Every vector b in ℝ^{m} splits uniquely into p ∈ C(A) plus e ∈ N(A^{T}). Because e is orthogonal to all of C(A) and p − w lies in C(A), we have (p − w) · e = 0, so every vector w ∈ C(A) satisfies ||b − w||² = ||p − w||² + ||e||² ≥ ||e||².
- label: As an idempotent symmetric operator
  text: Applying P twice does nothing new (P² = P) because p already sits inside W; symmetry (P^{T} = P) reflects that the drop hits W at exact right angles.
- label: As paired fundamental subspaces
  text: Ax = 0 literally says x is orthogonal to every row of A, so N(A) and C(A^{T}) are orthogonal complements in ℝⁿ, and likewise N(A^{T}) and C(A) in ℝ^{m}.
```

## Ways to say and write it

```quarry-forms
words: Projecting b onto C(A) chooses p in C(A) so that b − p is orthogonal to every column of A.
sentence: A matrix P is an orthogonal projection if and only if P² = P and P^{T} = P.
math:
- p = A(A^{T}A)⁻¹A^{T}b (when A has linearly independent columns)
- A^{T}(b − Ax̂) = 0
- P² = P and P^{T} = P
analogy: Dropping a perpendicular straight onto a flat ramp finds the closest spot on the ramp; dropping from that spot a second time leaves it in the exact same spot (P² = P).
```

## Strategy

```quarry-strategy
title: Projecting b onto a subspace C(A)
steps:
- 'Classify the columns of A: single vector, already orthonormal basis, or general linearly independent columns.'
- 'Choose the shortest valid route: dot-product scaling for one vector, Q(Q^{T}b) for orthonormal columns, or normal equations for general independent columns.'
- 'Verify the geometry after computing p and e: p must lie in C(A) and e = b − p must be orthogonal to every column of A.'
flow:
- ask: Are the columns of A already orthonormal (Q^{T}Q = I)?
  "yes": Skip inverting A^{T}A and compute p = Q(Q^{T}b) directly.
  "no": When A has full column rank, solve A^{T}Ax̂ = A^{T}b for the unique x̂ and form p = Ax̂ (if A has dependent columns, any solution x̂ to A^{T}Ax̂ = A^{T}b still produces the same unique projection p = Ax̂).
```

## Common mistakes

```quarry-counter
- wrong: A(A^{T}A)⁻¹A^{T} simplifies to AA⁻¹(A^{T})⁻¹A^{T} = I.
  why: A rectangular m × n matrix with m > n has no inverse A⁻¹; breaking (A^{T}A)⁻¹ apart is illegal unless A is square and invertible.
  right: Keep P = A(A^{T}A)⁻¹A^{T} intact; in that full-column-rank formula P = I only when A is square and invertible (in general, the orthogonal projection onto C(A) equals I whenever C(A) fills ℝ^{m}, even for a wide matrix such as A = [1, 0]).
```

## Tips

- Notice that P = [[aa^{T}|a^{T}a]] has numerator a matrix (aa^{T}) and denominator a scalar (a^{T}a).
- Always test your projection p by confirming both that p lies in C(A) (p = Ax̂ for some x̂) and that A^{T}(b − p) = 0.

## Reminders

```quarry-remind
- skill: Four subspaces and rank-nullity
  text: The residual e = b − p lies in the left nullspace N(A^{T}), which is the orthogonal complement of C(A).
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/ladder/project-onto-a-line
  title: Projecting onto a line in ℝ²
  q: Project b = ⟨1, 3⟩ onto the line spanned by a = ⟨2, 1⟩ and find the error e.
  steps:
  - do: Compute x̂ = [[a · b|a · a]] = [[2(1) + 1(3)|2² + 1²]] = [[5|5]] = 1.
    because: Requiring the error b − x̂a to be perpendicular to a sets a · (b − x̂a) = 0, which rearranges to x̂(a · a) = a · b and solves to x̂ = [[a · b|a · a]].
  - do: Set p = 1 · ⟨2, 1⟩ = ⟨2, 1⟩ and e = b − p = ⟨1 − 2, 3 − 1⟩ = ⟨−1, 2⟩.
    because: Subtracting p from b isolates the perpendicular component.
  a: p = ⟨2, 1⟩ and e = ⟨−1, 2⟩
  check: a · e = 2(−1) + 1(2) = 0, and ||p||² + ||e||² = 5 + 5 = 10 = ||b||².
- id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/ladder/rank-one-projection-matrix
  title: Building a 2 × 2 line projection matrix
  q: Write the projection matrix P onto the line along a = ⟨1, 2⟩, and verify P² = P.
  steps:
  - do: Form P = [[aa^{T}|a^{T}a]] = [[1|5]] [1, 2; 2, 4].
    because: Outer product aa^{T} divided by a^{T}a = 5 gives the rank-1 projection matrix.
  - do: Compute P² = [[1|25]] [1, 2; 2, 4] [1, 2; 2, 4] = [[1|25]] [5, 10; 10, 20] = [[1|5]] [1, 2; 2, 4] = P.
    because: Multiplying the two scalar factors gives [[1|5]] · [[1|5]] = [[1|25]], while the integer matrix squares to 5 times itself (row-column dot products give 1² + 2² = 5, 1(2) + 2(4) = 10, and 2² + 4² = 20), so [[5|25]] reduces to [[1|5]] and P² = P.
  a: P = [[1|5]] [1, 2; 2, 4]
  check: P^{T} = P (symmetric), P⟨1, 2⟩ = [[1|5]]⟨5, 10⟩ = ⟨1, 2⟩ (fixes the line), and P⟨−2, 1⟩ = [[1|5]]⟨0, 0⟩ = ⟨0, 0⟩ (sends the perpendicular direction to zero).
- id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/ladder/orthogonal-complement-of-line-in-r3
  title: Finding an orthogonal complement basis
  q: Find a basis for the orthogonal complement of the line W = span{⟨1, 2, −1⟩} in ℝ³.
  steps:
  - do: 'Write the orthogonality condition as A x = 0 with A = [1, 2, −1]: x₁ + 2x₂ − x₃ = 0.'
    because: Vectors orthogonal to W form the nullspace N(A).
  - do: Solve x₁ = −2x₂ + x₃ with x₂, x₃ free to obtain basis {⟨−2, 1, 0⟩, ⟨1, 0, 1⟩}.
    because: Setting free variables (x₂, x₃) = (1, 0) gives ⟨−2, 1, 0⟩ and (x₂, x₃) = (0, 1) gives ⟨1, 0, 1⟩.
  a: '{⟨−2, 1, 0⟩, ⟨1, 0, 1⟩}'
  check: ⟨1, 2, −1⟩ · ⟨−2, 1, 0⟩ = 0 and ⟨1, 2, −1⟩ · ⟨1, 0, 1⟩ = 0 confirm membership; their (x₂, x₃) coordinates (1, 0) and (0, 1) confirm independence, and the orthogonal complement has dimension 3 − 1 = 2, so they form a basis.
- id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/ladder/projection-leaves-subspace-unchanged
  title: Projecting a vector already inside C(A)
  q: Show algebraically that if b = Ax lies inside C(A), then Pb = b.
  steps:
  - do: 'For any A, test p = b = Ax against both defining algebraic conditions of orthogonal projection onto C(A): first, p = Ax lies in C(A); second, the residual e = b − p = 0 satisfies A^{T}e = A^{T}0 = 0, so e is orthogonal to C(A). Therefore Pb = b.'
    because: A vector p is the orthogonal projection of b onto C(A) if and only if p ∈ C(A) and A^{T}(b − p) = 0; since p = b satisfies both conditions and the orthogonal projection is unique, Pb = b with residual e = 0.
  - do: When A has linearly independent columns so P = A(A^{T}A)⁻¹A^{T}, substituting b = Ax gives Pb = A(A^{T}A)⁻¹A^{T}(Ax) = A(A^{T}A)⁻¹(A^{T}A)x = AIx = Ax = b.
    because: Associativity pairs (A^{T}A)⁻¹ directly beside A^{T}A to cancel to the identity matrix I.
  a: Pb = b (and error e = 0)
  check: Since b ∈ C(A), w = b achieves ||b − b|| = 0, while every other vector w ≠ b in C(A) has strictly positive distance ||b − w|| > 0; thus p = b is the unique closest point in C(A), confirming Pb = b.
```

## Flash cards

```quarry-flash
- id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/flash/two-matrix-properties-of-projection
  q: What two algebraic equations characterize every orthogonal projection matrix P?
  a: P² = P (idempotent) and P^{T} = P (symmetric).
- id: linear-algebra/orthogonality-and-least-squares/orthogonal-subspaces-and-projections/flash/projection-onto-a-line-formula
  q: What is the formula for projecting vector b onto the line spanned by nonzero vector a?
  a: p = [[a^{T}b|a^{T}a]] a.
```
