---
id: f1eb6e05-8102-504e-abc1-4070e114b4ad
slug: change-of-basis-and-similarity
title: Change of basis and similarity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Change of basis and similarity

## In plain words

Describing a linear transformation in a new basis is like translating a novel into another language: the coordinate numbers and matrix entries generally change (though some vectors or matrices, such as P⁻¹IP = I, keep the same numbers) while the underlying transformation stays identical. Forming the invertible **change-of-basis matrix** P = [b₁ ... bₙ] from basis B = {b₁, ..., bₙ} converts coordinates via v = P[v]_{B} and rewrites any linear operator's matrix A as the **similar matrix** **[T]_{B} = P⁻¹AP**, preserving rank, determinant, trace, and eigenvalues.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      X[B-coords x] -->|P| STD[Std Px]
      STD -->|A| OUT[Std APx]
      OUT -->|P^-1| RES[B-coords P^-1APx]
  title: Action of [T]_B = P^-1 A P
caption: Applying [T]_{B} translates B-coordinates via P, runs A, and translates back via P⁻¹.
```

![Action of \[T\]_B = P^-1 A P. B-coords x leads to Std Px (P). Std Px leads to Std APx (A). Std APx leads to B-coords P^-1APx (P^-1).](./assets/diagrams/change-of-basis-and-similarity-picture-1.svg)

## Why it works

Similarity factorizations of square operators (such as diagonalization A = SDS⁻¹ and orthogonal diagonalization A = QDQ^{T}) are strategic changes of basis using the same basis on input and output to simplify an operator's matrix, in contrast to factorizations like LU and QR that also apply to rectangular matrices.

## The rule

Let B = {b₁, ..., bₙ} be a basis of ℝⁿ and P = [b₁ ... bₙ]. Then v = P[v]_{B} and [v]_{B} = P⁻¹v. If linear operator T has standard matrix A (T(v) = Av), its matrix relative to basis B satisfies [T(v)]_{B} = [T]_{B}[v]_{B} with [T]_{B} = P⁻¹AP (column j of [T]_{B} is [T(bⱼ)]_{B}). Two n × n matrices A and M are similar if M = P⁻¹AP for some invertible P; similar matrices share identical rank, determinant, trace, characteristic polynomial, and eigenvalues (with matching algebraic and geometric multiplicities).

## How to do it

1. Assemble the basis vectors of B as columns of the change-of-basis matrix P = [b₁ ... bₙ].
2. Find [v]_{B} = P⁻¹v (or solve P[v]_{B} = v by row reduction) to read any vector in B-coordinates.
3. Compute the operator matrix in basis B either via [T]_{B} = P⁻¹AP or column by column as [T(bⱼ)]_{B}.
4. Verify similarity invariants: check tr([T]_{B}) = tr(A) and det([T]_{B}) = det(A).
5. To change directly from basis B to another basis C, use [v]_{C} = P_{C}⁻¹ P_{B} [v]_{B}.

## Table

```quarry-table
head:
- Matrix property
- Preserved by B = P⁻¹AP?
- Why
rows:
- - Determinant
  - 'Yes: det(P⁻¹AP) = det(A)'
  - det(P⁻¹) det(A) det(P) = det(A)
- - Trace
  - 'Yes: tr(P⁻¹AP) = tr(A)'
  - 'Cyclic trace: tr((P⁻¹A)P) = tr(PP⁻¹A)'
- - Characteristic polynomial & λᵢ
  - 'Yes: identical roots and algebraic/geometric multiplicities'
  - det(P⁻¹(A − λI)P) = det(A − λI) fixes algebraic multiplicities, and v → P⁻¹v maps eigenspaces invertibly to preserve geometric multiplicities
- - Rank and nullity
  - 'Yes: identical dimensions'
  - Invertible P preserves independence
- - Eigenvectors & C(A)
  - 'No: transformed by P⁻¹'
  - If Av = λv, then B(P⁻¹v) = λ(P⁻¹v); right-multiplying by invertible P preserves C(A), so C(P⁻¹AP) = P⁻¹C(A)
```

## Worked example

```quarry-example
id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/example
title: Finding [T]_{B} = P⁻¹AP and verifying invariants
q: Let A = [5, −6; 2, −2] and basis B = {⟨3, 1⟩, ⟨2, 1⟩}. Compute [T]_{B} = P⁻¹AP, verify trace and determinant, and check the action on v = ⟨5, 2⟩.
steps:
- do: Set P = [3, 2; 1, 1] with det(P) = 3 − 2 = 1, so P⁻¹ = [1, −2; −1, 3].
  because: Columns of P hold the vectors of basis B; applying the 2 × 2 inverse rule [[1|ad − bc]] [d, −b; −c, a] with det(P) = 3(1) − 2(1) = 1 swaps the diagonal entries and negates the off-diagonals to give P⁻¹ = [1, −2; −1, 3] (verified by PP⁻¹ = [3 − 2, −6 + 6; 1 − 1, −2 + 3] = I₂).
- do: Multiply AP = [5, −6; 2, −2] [3, 2; 1, 1] = [9, 4; 4, 2].
  because: The columns of AP are the standard images T(b₁) = ⟨9, 4⟩ and T(b₂) = ⟨4, 2⟩.
- do: Multiply [T]_{B} = P⁻¹(AP) = [1, −2; −1, 3] [9, 4; 4, 2] = [1, 0; 3, 2].
  because: Left-multiplying AP by P⁻¹ converts each standard-coordinate image column of AP into its B-coordinates (and the triangular result exposes eigenvalues 1 and 2).
- do: 'Verify invariants: tr(A) = 5 − 2 = 3 = tr([T]_{B}) and det(A) = −10 + 12 = 2 = det([T]_{B}). For v = ⟨5, 2⟩ = b₁ + b₂ ([v]_{B} = ⟨1, 1⟩), [T]_{B}⟨1, 1⟩ = ⟨1, 5⟩, and P⟨1, 5⟩ = ⟨13, 6⟩ = A⟨5, 2⟩.'
  because: Both coordinate paths land on the exact same output vector ⟨13, 6⟩.
a: '[T]_{B} = [1, 0; 3, 2] (trace 3, det 2, eigenvalues 1 and 2)'
check: T(b₁) = ⟨9, 4⟩ = 1⟨3, 1⟩ + 3⟨2, 1⟩ (col 1 = ⟨1, 3⟩) and T(b₂) = ⟨4, 2⟩ = 2⟨2, 1⟩ (col 2 = ⟨0, 2⟩).
```

## The trap

Reversing P and P⁻¹ in [T]_{B} = P⁻¹AP and writing PAP⁻¹ instead. Remember P maps B-coordinates to standard coordinates (on the right, acting first on [v]_{B}), and P⁻¹ maps standard outputs back to B-coordinates (on the left, acting last).

## Other ways to see it

```quarry-ways
- label: As diagonalization in disguise
  text: 'Writing A = SDS⁻¹ rearranges directly to D = S⁻¹AS: diagonalization is literally changing to the eigenvector basis S so the operator becomes diagonal.'
- label: As column-by-column encoding [T(bⱼ)]_{B}
  text: Apply T to each basis vector bⱼ, express the result T(bⱼ) in basis B, and stack those coordinate vectors as columns, producing the exact same matrix P⁻¹AP.
- label: As testing whether two matrices are similar
  text: If two matrices differ in trace, determinant, rank, eigenvalues, or geometric multiplicities, they cannot be similar (though matching trace and det alone is not sufficient).
```

## Ways to say and write it

```quarry-forms
words: Changing basis conjugates an operator's matrix from A to P⁻¹AP so both matrices represent the exact same linear transformation in different coordinate systems.
sentence: 'Similar matrices share every coordinate-free invariant: rank, trace, determinant, and eigenvalues.'
math:
- v = P[v]_{B} ⇔ [v]_{B} = P⁻¹v
- '[T]_{B} = P⁻¹AP'
- det(P⁻¹AP) = det(A), tr(P⁻¹AP) = tr(A)
analogy: 'Changing basis is like translating a novel into another language: the printed characters change, while the plot and characters stay identical.'
```

## Strategy

```quarry-strategy
title: Computing an operator matrix [T]_{B}
steps:
- Form P = [b₁ ... bₙ]; either compute P⁻¹ directly, or row-reduce the augmented matrix [P | AP] → [I | P⁻¹AP].
- Compute [T]_{B} = P⁻¹AP (or, if you used the [P | AP] row-reduction route, read [T]_{B} directly off the right block).
- Check tr([T]_{B}) = tr(A) and det([T]_{B}) = det(A).
- Test one sample vector v by verifying P([T]_{B}[v]_{B}) = Av.
flow:
- ask: Is B an orthonormal basis (P = Q is orthogonal)?
  "yes": Replace P⁻¹ with Q^{T} and compute [T]_{B} = Q^{T}AQ directly.
  "no": Compute P⁻¹ (or reduce [P | AP]) to get [T]_{B} = P⁻¹AP.
```

## Common mistakes

```quarry-counter
- wrong: If P has basis B as its columns, then [T]_{B} = PAP⁻¹.
  why: Applying PAP⁻¹ to [v]_{B} starts by applying P⁻¹ to B-coordinates instead of standard coordinates.
  right: 'Always read right-to-left: P maps [v]_{B} → v, A maps v → Av, and P⁻¹ maps Av → [Av]_{B}, giving [T]_{B} = P⁻¹AP.'
```

## Tips

- Trace the coordinate path right-to-left: B → standard (P) → standard (A) → B (P⁻¹).
- Remember that row-equivalent matrices need not be similar: elementary row operations can change eigenvalues (though some operations, like adding row 2 of an upper-triangular matrix to row 1, preserve the diagonal and eigenvalues).

## Reminders

```quarry-remind
- skill: Independence, basis, and dimension
  text: The coordinate vector [v]_{B} holds the unique scalar weights building v from basis B.
- skill: Diagonalization and Markov chains
  text: Diagonalization A = SDS⁻¹ means A is similar to diagonal matrix D via its eigenbasis S.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/ladder/standard-to-b-coordinates
  title: Converting standard coordinates to basis B
  q: Find [v]_{B} for v = ⟨7, 3⟩ in basis B = {⟨3, 1⟩, ⟨2, 1⟩}.
  steps:
  - do: Form P = [3, 2; 1, 1] with P⁻¹ = [1, −2; −1, 3].
    because: Because det(P) = 3(1) − 2(1) = 1, the 2 × 2 inverse rule gives P⁻¹ = [1, −2; −1, 3] (checked by PP⁻¹ = I₂), which converts standard coordinates via [v]_{B} = P⁻¹v.
  - do: Compute [v]_{B} = [1, −2; −1, 3] ⟨7, 3⟩ = ⟨7 − 6, −7 + 9⟩ = ⟨1, 2⟩.
    because: Multiplying both sides of P[v]_{B} = v by P⁻¹ yields [v]_{B} = P⁻¹v, so the resulting entries 1 and 2 are the exact weights on b₁ and b₂.
  a: '[v]_{B} = ⟨1, 2⟩'
  check: "1⟨3, 1⟩ + 2⟨2, 1⟩ = ⟨3 + 4, 1 + 2⟩ = ⟨7, 3⟩."
- id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/ladder/change-between-two-nonstandard-bases
  title: Converting between two non-standard bases
  q: How do you convert [v]_{B} directly into [v]_{C} when P_{B} and P_{C} hold bases B and C?
  steps:
  - do: 'Convert B-coordinates to standard coordinates: v = P_{B}[v]_{B}.'
    because: Standard coordinates serve as the shared bridge between B and C.
  - do: 'Multiply by P_{C}⁻¹: [v]_{C} = P_{C}⁻¹ P_{B} [v]_{B}.'
    because: Because P_{C}[v]_{C} = v = P_{B}[v]_{B} and P_{C} is invertible, multiplying both sides on the left by P_{C}⁻¹ cancels P_{C} and recovers [v]_{C} = P_{C}⁻¹P_{B}[v]_{B} (equivalently found in one pass by row-reducing [P_{C} | P_{B}] → [I | P_{C}⁻¹P_{B}]).
  a: '[v]_{C} = (P_{C}⁻¹ P_{B}) [v]_{B}'
  check: Check P_{C}[v]_{C} = P_{C}(P_{C}⁻¹P_{B}[v]_{B}) = P_{B}[v]_{B} = v.
- id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/ladder/prove-trace-invariance
  title: Proving similar matrices have equal traces
  q: Using tr(XY) = tr(YX), prove that tr(P⁻¹AP) = tr(A) for every invertible P.
  steps:
  - do: 'Group X = P⁻¹A and Y = P: tr(P⁻¹AP) = tr((P⁻¹A)P) = tr(P(P⁻¹A)).'
    because: The trace of a product is unchanged when factors shift cyclically.
  - do: Cancel PP⁻¹ = I to get tr(IA) = tr(A).
    because: Because PP⁻¹ = I and IA = A, the change-of-basis factors cancel completely, showing that trace is invariant under similarity.
  a: tr(P⁻¹AP) = tr(PP⁻¹A) = tr(A)
  check: Because trace equals the sum of eigenvalues, this matches eigenvalue invariance.
- id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/ladder/non-similar-matrices-with-same-eigenvalues
  title: Testing similarity when eigenvalues match
  q: Matrices A = [2, 1; 0, 2] and B = [2, 0; 0, 2] share trace 4, det 4, and eigenvalues 2, 2. Are they similar?
  steps:
  - do: 'Test any invertible P on B = 2I₂: P⁻¹BP = P⁻¹(2I₂)P = 2(P⁻¹P) = 2I₂ = B ≠ A.'
    because: Scalar multiples of the identity are similar only to themselves.
  - do: Equivalently, dim N(A − 2I) = 1 while dim N(B − 2I) = 2, so their geometric multiplicities disagree.
    because: Similar matrices must have equal geometric multiplicities for every eigenvalue.
  a: No; A and B are not similar
  check: 'Matching characteristic polynomials is necessary (and sufficient when all roots are distinct in the field), but not sufficient with repeated roots: here rank(A − 2I) = rank([0, 1; 0, 0]) = 1 while rank(B − 2I) = rank([0, 0; 0, 0]) = 0, confirming A and B are not similar.'
```

## Flash cards

```quarry-flash
- id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/flash/operator-matrix-in-basis-b
  q: If P = [b₁ ... bₙ] holds basis B and A is T's standard matrix, what is [T]_{B}?
  a: '[T]_{B} = P⁻¹AP.'
- id: linear-algebra/bases-complex-spaces-and-networks/change-of-basis-and-similarity/flash/four-similarity-invariants
  q: Name four properties guaranteed to be identical for any two similar matrices A and P⁻¹AP.
  a: Rank, determinant, trace, and eigenvalues (plus their algebraic and geometric multiplicities).
```
