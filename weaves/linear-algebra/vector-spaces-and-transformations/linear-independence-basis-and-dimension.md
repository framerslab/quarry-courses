---
id: "3347288d-9ea8-5ede-af64-34855e870838"
slug: linear-independence-basis-and-dimension
title: Independence, basis, and dimension
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Independence, basis, and dimension

## In plain words

Vectors v₁, ..., v_{k} are **linearly independent** when no vector can be built from the others, meaning c₁v₁ + ... + c_{k}v_{k} = 0 holds only for c₁ = ... = c_{k} = 0. A **basis** of a vector space V is a linearly independent set that spans V; fixing an **ordered basis** B = (b₁, ..., bₙ) gives every vector in V one unique **coordinate vector** [v]_{B}. Every basis of V contains the same number of vectors, defining its **dimension** dim(V).

## Picture

```quarry-visual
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
    - v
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
caption: In ordered basis B = (⟨2, 1⟩, ⟨1, 2⟩), v = 2b₁ + 1b₂ has unique coordinate vector [v]_{B} = ⟨2, 1⟩.
```

![b₁ from (0, 0) to (2, 1). b₂ from (0, 0) to (1, 2). v from (0, 0) to (5, 4). Dashed guides: (0, 0) to (4, 2); (4, 2) to (5, 4).](./assets/diagrams/linear-independence-basis-and-dimension-picture-1.svg)

## Why it works

Redundant vectors waste computation and make coordinates ambiguous, while too few vectors leave directions unreachable. A basis strips a spanning set down to the exact independent core so every vector has one clean address in ℝ^{d}.

## The rule

For vectors v₁, ..., v_{k} in ℝⁿ (or after expressing polynomials, matrices, or other vectors as coordinate columns in a common ordered basis), place those coordinate vectors as columns of matrix A: they are linearly independent if and only if Ax = 0 has only x = 0 (every column of A is a pivot column, r = k). A basis of V is a set that is both independent and spanning. In an n-dimensional space V: any independent set has ≤ n vectors, any spanning set has ≥ n vectors, and any set of exactly n vectors is a basis if it is either independent or spanning. The pivot columns of the original matrix A form a basis for C(A).

## How to do it

1. To test linear independence of v₁, ..., v_{k}, first express them as coordinate vectors in a common ordered basis if they are not already in ℝⁿ, assemble A = [v₁ ... v_{k}], and row-reduce to echelon form.
2. If every column has a pivot (zero free variables), the vectors are linearly independent; if any column lacks a pivot, they are linearly dependent.
3. To extract a basis for span{v₁, ..., v_{k}}, keep the original objects vⱼ at the pivot column indices (or, for vectors already in ℝⁿ, the pivot columns of original A, never the reduced columns).
4. Count the basis vectors to read dim(C(A)) = rank(A).
5. To find the coordinate vector [v]_{B} in ordered basis B = (b₁, ..., bₙ), solve c₁b₁ + ... + cₙbₙ = v for ⟨c₁, ..., cₙ⟩.

## Table

```quarry-table
head:
- Property of k vectors in n-dim space
- Required count
- What can fail
rows:
- - Linearly independent
  - k ≤ n
  - More than n vectors are always dependent
- - Spanning set
  - k ≥ n
  - Fewer than n vectors can never span
- - Basis (independent + spanning)
  - k = n exactly
  - Fails only if dependent (det = 0 for square A)
```

## Worked example

```quarry-example
id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/example
title: Testing independence and extracting a basis
q: Determine whether v₁ = ⟨1, 2, 1⟩, v₂ = ⟨2, 5, 3⟩, and v₃ = ⟨1, 4, 3⟩ are linearly independent, and find a basis and dimension for span{v₁, v₂, v₃}.
steps:
- do: Place the vectors as columns of A = [1, 2, 1; 2, 5, 4; 1, 3, 3] and apply R₂ ← R₂ − 2R₁ and R₃ ← R₃ − R₁ to get [1, 2, 1; 0, 1, 2; 0, 1, 2].
  because: Column dependence shows up directly as non-pivot columns in echelon form.
- do: 'Apply R₃ ← R₃ − R₂ and R₁ ← R₁ − 2R₂ to reach RREF: [1, 0, −3; 0, 1, 2; 0, 0, 0].'
  because: Subtracting row 2 from row 3 removes the duplicate row, and subtracting twice row 2 from row 1 clears the entry above the second pivot, leaving pivots in columns 1 and 2 and free column 3.
- do: 'Read the dependence relation from column 3: v₃ = −3v₁ + 2v₂, proving {v₁, v₂, v₃} is linearly dependent.'
  because: "3v₁ − 2v₂ + v₃ = 0 is a nontrivial zero combination."
- do: 'Keep the original pivot columns 1 and 2: basis = {⟨1, 2, 1⟩, ⟨2, 5, 3⟩}, and dimension = 2.'
  because: The pivot columns of RREF are linearly independent and span RREF's column space; because invertible row operations preserve all linear dependence relations among columns, the matching columns of original A are linearly independent and span C(A).
a: Linearly dependent (v₃ = −3v₁ + 2v₂); basis {⟨1, 2, 1⟩, ⟨2, 5, 3⟩}, dimension 2
check: −3⟨1, 2, 1⟩ + 2⟨2, 5, 3⟩ = ⟨−3 + 4, −6 + 10, −3 + 6⟩ = ⟨1, 4, 3⟩ = v₃ confirms dependence and that v₁, v₂ span the full set; meanwhile the top 2 × 2 submatrix [1, 2; 2, 5] of [v₁, v₂] has determinant 1(5) − 2(2) = 1 ≠ 0, confirming v₁ and v₂ are linearly independent and form a basis of dimension 2.
```

## The trap

Taking the pivot columns of the reduced matrix R instead of the original matrix A as a basis for C(A). Row operations can change the column space (for example, turning ⟨1, 2, 1⟩ into ⟨1, 0, 0⟩, which may not lie in C(A), even though an invertible square matrix keeps column space ℝⁿ).

## Other ways to see it

```quarry-ways
- label: As pivot columns of A
  text: 'Row reduction preserves every linear relation among columns: if column 3 equals −3(col 1) + 2(col 2) in RREF, that exact same relation holds in original A.'
- label: As unique coordinates [v]_{B}
  text: Spanning guarantees every v ∈ V has at least one coordinate representation; independence guarantees that representation is unique.
- label: As shrinking or growing to a basis
  text: Any spanning set shrinks to a basis by dropping dependent vectors; any independent set extends to a basis of V by adding vectors outside its current span.
```

## Ways to say and write it

```quarry-forms
words: Independent vectors have only the trivial zero combination; a basis is both independent and spanning.
sentence: Every basis of a vector space shares the same count of vectors, called its dimension.
math:
- v₁, ..., v_{k} are linearly independent ⇔ (c₁v₁ + ... + c_{k}v_{k} = 0 ⇒ c₁ = ... = c_{k} = 0)
- v = c₁b₁ + ... + cₙbₙ ⇔ [v]_{B} = ⟨c₁, ..., cₙ⟩
- dim(C(A)) = rank(A)
analogy: 'A basis is a minimalist toolbox: every job in the workshop can be done, and removing any single tool makes some jobs impossible.'
```

## Strategy

```quarry-strategy
title: Finding a basis and dimension of a span
steps:
- Place the vectors as columns of matrix A.
- Row-reduce A to RREF to identify pivot columns.
- Select those exact column indices from the original unreduced matrix A as the basis.
- Count the pivot columns to state the dimension.
flow:
- ask: Does every column of A contain a pivot?
  "yes": The vectors are linearly independent and already form a basis of their span.
  "no": Drop the non-pivot columns and keep the original pivot columns as a basis.
```

## Common mistakes

```quarry-counter
- wrong: A basis for C(A) of A = [1, 2; 2, 4; 1, 2] is {⟨1, 0, 0⟩} from its RREF.
  why: ⟨1, 0, 0⟩ is not a multiple of ⟨1, 2, 1⟩ and does not lie in C(A).
  right: 'Use RREF only to locate pivot column indices, then copy those columns from original A: {⟨1, 2, 1⟩}.'
```

## Tips

- Remember: row operations always preserve row space and column dependence relations, but can change the column space, so take C(A) basis vectors from the original matrix A.
- A set containing the zero vector is automatically linearly dependent (1 · 0 = 0).

## Reminders

```quarry-remind
- skill: Vector spaces and subspaces
  text: Every subspace W has its own basis and dimension, bounded by 0 ≤ dim(W) ≤ dim(V).
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/ladder/two-vector-basis-of-r2
  title: Testing two vectors as a basis of ℝ²
  q: Do v₁ = ⟨3, −1⟩ and v₂ = ⟨2, 4⟩ form a basis of ℝ²?
  steps:
  - do: Form A = [3, 2; −1, 4] and compute det(A) = 3(4) − 2(−1) = 12 + 2 = 14 ≠ 0.
    because: Two vectors in ℝ² are independent if and only if their 2 × 2 determinant is nonzero.
  - do: Because 2 independent vectors sit in 2-dimensional ℝ², they automatically span ℝ² and form a basis.
    because: Any n independent vectors in an n-dimensional space form a basis.
  a: Yes; det = 14 ≠ 0 proves they are independent and span ℝ²
  check: Neither vector is a scalar multiple of the other.
- id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/ladder/coordinate-vector-in-nonstandard-basis
  title: Finding a coordinate vector [v]_{B}
  q: Find the coordinate vector of v = ⟨5, 4⟩ relative to ordered basis B = (⟨2, 1⟩, ⟨1, 2⟩).
  steps:
  - do: Solve c₁⟨2, 1⟩ + c₂⟨1, 2⟩ = ⟨5, 4⟩, i.e., 2c₁ + c₂ = 5 and c₁ + 2c₂ = 4.
    because: Coordinates are the unique basis weights building v.
  - do: 'Multiply the first equation by 2 and subtract the second: 3c₁ = 6 ⇒ c₁ = 2, then 2 + 2c₂ = 4 ⇒ c₂ = 1, giving [v]_{B} = ⟨2, 1⟩.'
    because: Doubling the first equation gives 4c₁ + 2c₂ = 10, so subtracting c₁ + 2c₂ = 4 cancels the c₂ terms to leave 3c₁ = 6 (giving c₁ = 2), and substituting c₁ = 2 into c₁ + 2c₂ = 4 determines c₂ = 1 uniquely.
  a: '[v]_{B} = ⟨2, 1⟩'
  check: "2⟨2, 1⟩ + 1⟨1, 2⟩ = ⟨4 + 1, 2 + 2⟩ = ⟨5, 4⟩."
- id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/ladder/polynomial-space-dimension-and-coords
  title: Basis and coordinates in polynomial space P₂
  q: What is dim(P₂), and what is the coordinate vector of p(t) = 4 − 2t + 5t² in the ordered standard basis B = (1, t, t²)?
  steps:
  - do: 'Every degree ≤ 2 polynomial is uniquely a₀ · 1 + a₁ · t + a₂ · t², so {1, t, t²} is a basis of size 3: dim(P₂) = 3.'
    because: Three independent basis monomials span all quadratics and lower degrees.
  - do: 'Read coefficients of 1, t, t² in order: [p]_{B} = ⟨4, −2, 5⟩.'
    because: Matching basis order turns polynomial algebra into ℝ³ vector arithmetic.
  a: dim(P₂) = 3 and [p]_{B} = ⟨4, −2, 5⟩
  check: Every polynomial in P₂ has the form a₀ + a₁t + a₂t², so {1, t, t²} spans P₂; if a₀ + a₁t + a₂t² = 0 for all t, evaluating at t = 0 gives a₀ = 0, and evaluating at t = 1 and t = −1 gives a₁ + a₂ = 0 and −a₁ + a₂ = 0, forcing a₁ = a₂ = 0 (linear independence), so dim(P₂) = 3. For coordinates, 4(1) + (−2)(t) + 5(t²) = 4 − 2t + 5t².
- id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/ladder/too-many-vectors-in-r3
  title: Why four vectors in ℝ³ must be dependent
  q: Can four vectors in ℝ³ ever be linearly independent?
  steps:
  - do: Place the four vectors as columns of a 3 × 4 matrix A.
    because: Testing c₁v₁ + c₂v₂ + c₃v₃ + c₄v₄ = 0 solves Ax = 0.
  - do: A 3 × 4 matrix has at most 3 pivots (r ≤ 3 < 4), leaving at least 4 − 3 = 1 free variable and a nonzero solution to Ax = 0.
    because: Each of the 3 rows can hold at most one pivot, so at least one of the 4 columns has no pivot; assigning a nonzero value to that free variable (and solving back for the pivot variables) produces a nonzero solution to Ax = 0, proving linear dependence.
  a: No; more than 3 vectors in ℝ³ are always linearly dependent
  check: Every linearly independent set in 3-dimensional ℝ³ has at most 3 vectors, and 4 > 3 exceeds that bound, confirming four vectors in ℝ³ must be linearly dependent.
```

## Flash cards

```quarry-flash
- id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/flash/dimension-of-p3
  q: What is the dimension of P₃, the vector space of polynomials of degree at most 3?
  a: "4, because the standard basis {1, t, t², t³} has four polynomials."
- id: linear-algebra/vector-spaces-and-transformations/linear-independence-basis-and-dimension/flash/columns-for-column-space-basis
  q: When finding a basis for C(A), do you take pivot columns from A or from RREF(A)?
  a: Always from the original matrix A, because row operations can change the column space.
```
