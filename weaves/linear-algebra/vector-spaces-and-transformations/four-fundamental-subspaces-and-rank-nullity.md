---
id: c3bc2b0e-c2ec-5d1d-acf9-b06d01145930
slug: four-fundamental-subspaces-and-rank-nullity
title: Four subspaces and rank-nullity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Four subspaces and rank-nullity

## In plain words

Think of an m × n matrix A of rank r as a factory with n input channels and m output measurements: r independent input directions carry signal cleanly to the output floor, n − r input directions vanish to zero, r directions span the reachable outputs, and m − r output directions sit perpendicular to everything the factory can produce. Those four pieces are the **four fundamental subspaces**: the **row space** C(A^{T}) (dimension r) and **nullspace** N(A) (dimension n − r) inside ℝⁿ, and the **column space** C(A) (dimension r) and **left nullspace** N(A^{T}) (dimension m − r) inside ℝ^{m}. The **Rank-Nullity Theorem** locks the input side together: rank(A) + nullity(A) = n.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      RS["Row space dim r"] -->|"A restricted to row space is a bijection"| CS["Col space dim r"]
      NS["Nullspace dim n-r"] -.->|"A maps to 0"| Z["Zero in R^m"]
      LNS["Left null dim m-r"] --- CS
  title: Four fundamental subspaces of an m x n matrix A
caption: A maps its r-dim row space one-to-one onto its r-dim column space and sends N(A) to 0.
```

![Four fundamental subspaces of an m x n matrix A. Row space dim r leads to Col space dim r (A restricted to row space is a bijection). Col space dim r is joined to Left null dim m-r. Nullspace dim n-r leads to Zero in R^m (A maps to 0, a dashed line).](./assets/diagrams/four-fundamental-subspaces-and-rank-nullity-picture-1.svg)

## Why it works

These four subspaces give the complete architectural map of any linear system Ax = b. They show why row rank always equals column rank, why every consistent solution splits into x = x_{p} + xₙ, and which right-hand sides b are solvable: the equation A^{T}y = 0 says y · aⱼ = 0 for every column aⱼ of A, so N(A^{T}) is the orthogonal complement C(A)⊥ of C(A) in ℝ^{m}. Every subspace W of ℝ^{m} splits ℝ^{m} into W and W⊥ with dim(W) + dim(W⊥) = m, and because every vector in W is orthogonal to every vector in W⊥ we have W ⊆ (W⊥)⊥ with equal dimension dim((W⊥)⊥) = m − (m − dim W) = dim W, so (W⊥)⊥ = W. Applying that identity to W = C(A) gives (N(A^{T}))⊥ = (C(A)⊥)⊥ = C(A), so b ∈ C(A) if and only if y · b = 0 for every y ∈ N(A^{T}).

## The rule

For any m × n matrix A with RREF R and rank r: (1) dim C(A) = r (basis: pivot columns of original A). (2) dim C(A^{T}) = r (basis: nonzero rows of R). (3) dim N(A) = n − r (basis: special solutions of Rx = 0 from the n − r free columns). (4) dim N(A^{T}) = m − r (basis: a basis of solutions to A^{T}y = 0, or the transposes of the bottom m − r rows of the invertible row-operation matrix E reducing [A | I_{m}] to [R | E]; the zero rows of EA = R put those m − r transposed rows in N(A^{T}), and invertibility of E ensures they are linearly independent and hence form a basis). Rank-Nullity Theorem: dim C(A^{T}) + dim N(A) = r + (n − r) = n, and dim C(A) + dim N(A^{T}) = r + (m − r) = m.

## How to do it

1. Form [A | I_{m}] and row-reduce the A block to RREF R while applying the same row operations to I_{m} to build E, stopping once A reaches R without using pivots in the right block; count pivots r = rank(A).
2. Read a basis of C(A) from the r pivot columns of original A.
3. Read a basis of C(A^{T}) from the r nonzero rows of R.
4. Read a basis of N(A) by setting each of the n − r free variables to 1 (and others to 0) in Rx = 0.
5. Read the m − r rows of E corresponding to zero rows of R and transpose each such row into a column vector y to form a basis of N(A^{T}) (since y^{T}A = 0 ⇔ A^{T}y = 0).

## Table

```quarry-table
head:
- Subspace
- Lives in
- Dimension
- How to read a basis
rows:
- - Column space C(A)
  - ℝ^{m}
  - r
  - r pivot columns of original A
- - Row space C(A^{T})
  - ℝⁿ
  - r
  - r nonzero rows of RREF(A)
- - Nullspace N(A)
  - ℝⁿ
  - n − r
  - n − r special solutions of Rx = 0
- - Left nullspace N(A^{T})
  - ℝ^{m}
  - m − r
  - Basis of solutions to A^{T}y = 0 (or transposes of the last m − r rows of the invertible row-operation matrix E reducing A to R)
```

## Worked example

```quarry-example
id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/example
title: All four fundamental subspaces of a 3 × 4 matrix
q: Find bases and dimensions of C(A), C(A^{T}), N(A), and N(A^{T}) for A = [1, 2, 1, 3; 2, 4, 3, 7; 1, 2, 2, 4].
steps:
- do: 'Row-reduce [A | I₃]: R₂ ← R₂ − 2R₁ and R₃ ← R₃ − R₁ give [1, 2, 1, 3 | 1, 0, 0], [0, 0, 1, 1 | −2, 1, 0], [0, 0, 1, 1 | −1, 0, 1].'
  because: Tracking I₃ on the right records the exact row combinations inside E.
- do: Apply R₃ ← R₃ − R₂ and R₁ ← R₁ − R₂ to reach [R | E] with R = [1, 2, 0, 2; 0, 0, 1, 1; 0, 0, 0, 0] and bottom row of E equal to [1, −1, 1].
  because: Subtracting row 2 from row 3 removes the duplicate left-block row to produce a zero row, and subtracting row 2 from row 1 clears the entry above the column-3 pivot; pivots sit in columns 1 and 3, giving rank r = 2.
- do: 'Read C(A) (dim 2 in ℝ³) from pivot columns 1 and 3 of original A: {⟨1, 2, 1⟩, ⟨1, 3, 2⟩}; read C(A^{T}) (dim 2 in ℝ⁴) from nonzero rows of R: {⟨1, 2, 0, 2⟩, ⟨0, 0, 1, 1⟩}.'
  because: Original pivot columns span C(A); nonzero RREF rows span C(A^{T}).
- do: 'From Rx = 0 (x₁ = −2x₂ − 2x₄, x₃ = −x₄), read N(A) (dim 2 in ℝ⁴): {⟨−2, 1, 0, 0⟩, ⟨−2, 0, −1, 1⟩}. From the zero row of R, read N(A^{T}) (dim 1 in ℝ³) from row 3 of E: {⟨1, −1, 1⟩}.'
  because: Setting the free coordinates (x₂, x₄) to (1, 0) gives x₁ = −2 and x₃ = 0 (yielding ⟨−2, 1, 0, 0⟩), while setting (x₂, x₄) to (0, 1) gives x₁ = −2 and x₃ = −1 (yielding ⟨−2, 0, −1, 1⟩). For the left nullspace, row 3 of E gives (row 1 − row 2 + row 3) of A = 0, so A^{T}⟨1, −1, 1⟩ = 0.
a: 'C(A): {⟨1, 2, 1⟩, ⟨1, 3, 2⟩} (dim 2); C(A^{T}): {⟨1, 2, 0, 2⟩, ⟨0, 0, 1, 1⟩} (dim 2); N(A): {⟨−2, 1, 0, 0⟩, ⟨−2, 0, −1, 1⟩} (dim 2); N(A^{T}): {⟨1, −1, 1⟩} (dim 1)'
check: 'Rank-nullity: 2 + 2 = 4 = n and 2 + 1 = 3 = m. For N(A): A⟨−2, 1, 0, 0⟩ = ⟨0, 0, 0⟩ and A⟨−2, 0, −1, 1⟩ = ⟨0, 0, 0⟩ (independent by entries (1, 0) and (0, 1) in slots 2 and 4). For C(A^{T}): r₁ = ⟨1, 2, 0, 2⟩ and r₂ = ⟨0, 0, 1, 1⟩ are the independent nonzero rows of the row-equivalent RREF R (rebuilding A''s rows as r₁ + r₂, 2r₁ + 3r₂, and r₁ + 2r₂). For C(A) and N(A^{T}): ⟨1, 2, 1⟩ and ⟨1, 3, 2⟩ are independent (top 2 × 2 determinant 3 − 2 = 1 ≠ 0) and both dot to 0 with ⟨1, −1, 1⟩.'
```

## The trap

Swapping m and n in the Rank-Nullity Theorem and writing rank(A) + nullity(A) = m. Nullspace N(A) lives in ℝⁿ (column count n), so rank(A) + dim N(A) = n, while rank(A) + dim N(A^{T}) = m.

## Other ways to see it

```quarry-ways
- label: As the Rank-Nullity conservation law
  text: 'Input dimension n splits cleanly into r surviving dimensions (row space, mapped bijectively onto column space) plus n − r collapsed dimensions (nullspace): any vector x in the row space with Ax = 0 is orthogonal to every row of A and hence to itself (x · x = 0 ⇒ x = 0), so A restricted to C(A^{T}) is one-to-one, and because both C(A^{T}) and C(A) have dimension r it is onto C(A).'
- label: As complete solution structure
  text: Ax = b is solvable precisely when b ∈ C(A) (equivalently, y^{T}b = 0 for every y ∈ N(A^{T})). Letting x_{p} be any one particular solution to Ax = b, subtracting it from any other solution x gives A(x − x_{p}) = b − b = 0, so x − x_{p} = xₙ ∈ N(A) and every solution equals x = x_{p} + xₙ.
- label: As row rank equals column rank
  text: The exact same r pivots count both the independent rows of R and the independent columns of A, proving dim C(A^{T}) = dim C(A) for every matrix.
```

## Ways to say and write it

```quarry-forms
words: Rank plus nullity always equals the number of columns n of matrix A.
sentence: A matrix maps its row space bijectively onto its column space and crushes its nullspace to zero.
math:
- rank(A) + nullity(A) = n
- dim C(A) = dim C(A^{T}) = r
- dim N(A^{T}) = m − r
analogy: 'Think of A as a factory with n raw inputs: r independent channels carry signal cleanly to the output floor while n − r channels vent to zero.'
```

## Strategy

```quarry-strategy
title: Finding all four fundamental subspaces of A
steps:
- Row-reduce [A | I_{m}] using pivots only in the left block until the left block reaches RREF R, giving [R | E] where E records the row operations.
- Verify r by counting pivots in the reduced A block R, then check dim N(A) against the free-variable (non-pivot column) count of R (pivots plus free columns equal n) and check dim N(A^{T}) against the zero-row count of R, which equals the free-variable count for A^{T} (pivots plus zero rows equal m).
- Pull C(A) from original A, C(A^{T}) from R, N(A) from free columns of R, and N(A^{T}) from zero-row lines of E.
- 'Check orthogonality: every row-space basis vector dots to 0 with every nullspace vector, and every column-space vector dots to 0 with every left-nullspace vector.'
flow:
- ask: Is m = n = r (full square rank)?
  "yes": Both nullspaces are {0}, and both C(A) and C(A^{T}) equal all of ℝⁿ.
  "no": Read the dimensions r, n − r, and m − r from [R | E] (any of these can be 0, such as n − r = 0 for a full-column-rank 5 × 3 matrix or r = 0 for a zero matrix).
```

## Common mistakes

```quarry-counter
- wrong: For a 3 × 5 matrix of rank 2, dim N(A) = 3 − 2 = 1.
  why: Solutions x of Ax = 0 have 5 entries (one per column), so 5 − 2 = 3 free variables exist.
  right: dim N(A) = n − r = 5 − 2 = 3, while dim N(A^{T}) = m − r = 3 − 2 = 1.
```

## Tips

- Always draw the two pairs: inside ℝⁿ sit C(A^{T}) (r) and N(A) (n − r); inside ℝ^{m} sit C(A) (r) and N(A^{T}) (m − r).
- Verify your basis of N(A) by checking every basis vector dots to 0 with every row of A.

## Reminders

```quarry-remind
- skill: Independence, basis, and dimension
  text: The dimension of each fundamental subspace equals the count of vectors in its basis.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/ladder/dimensions-from-shape-and-rank
  title: Finding all four dimensions from shape and rank
  q: A 5 × 8 matrix A has rank 3. Find the dimensions of C(A), C(A^{T}), N(A), and N(A^{T}).
  steps:
  - do: dim C(A) = dim C(A^{T}) = r = 3.
    because: Column rank and row rank both equal rank r.
  - do: dim N(A) = n − r = 8 − 3 = 5, and dim N(A^{T}) = m − r = 5 − 3 = 2.
    because: Apply Rank-Nullity to both A (n = 8) and A^{T} (m = 5).
  a: dim C(A) = 3, dim C(A^{T}) = 3, dim N(A) = 5, dim N(A^{T}) = 2
  check: "3 + 5 = 8 = n and 3 + 2 = 5 = m."
- id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/ladder/basis-of-rank-one-nullspace
  title: Nullspace basis of a rank-1 matrix
  q: Find a basis for N(A) when A = [1, −2, 3; 2, −4, 6].
  steps:
  - do: Apply R₂ ← R₂ − 2R₁ to get R = [1, −2, 3; 0, 0, 0], so r = 1 and x₂, x₃ are free.
    because: Row 2 is twice row 1.
  - do: Solve x₁ = 2x₂ − 3x₃; setting (x₂, x₃) = (1, 0) and (0, 1) gives basis {⟨2, 1, 0⟩, ⟨−3, 0, 1⟩}.
    because: Two free variables give dim N(A) = 3 − 1 = 2.
  a: '{⟨2, 1, 0⟩, ⟨−3, 0, 1⟩} (dim 2)'
  check: 'Both vectors solve Ax = 0: row 1 gives 1(2) − 2(1) + 3(0) = 0 and 1(−3) − 2(0) + 3(1) = 0 (and row 2 is twice row 1). Their last two coordinates are (1, 0) and (0, 1), so they are linearly independent and form a basis of the 2-dimensional nullspace N(A).'
- id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/ladder/solvability-via-left-nullspace
  title: Checking solvability via the left nullspace
  q: For A = [1, 2, 1, 3; 2, 4, 3, 7; 1, 2, 2, 4], we found N(A^{T}) = span{⟨1, −1, 1⟩}. Is Ax = ⟨2, 5, 3⟩ consistent?
  steps:
  - do: 'Dot b = ⟨2, 5, 3⟩ with the left-nullspace basis vector y = ⟨1, −1, 1⟩: 1(2) − 1(5) + 1(3) = 0.'
    because: If Ax = b, then y^{T}b = y^{T}Ax = (A^{T}y)^{T}x = 0.
  - do: Because y · b = 0, b lies in C(A), so Ax = b is consistent (indeed, col 1 + col 3 = ⟨2, 5, 3⟩).
    because: Because A^{T}y = 0 means y is orthogonal to every column of A, N(A^{T}) is the orthogonal complement of C(A) in ℝ^{m}, so b ∈ C(A) if and only if y · b = 0 for every basis vector y of N(A^{T}).
  a: Yes, consistent (for example, x = ⟨1, 0, 1, 0⟩ solves Ax = b)
  check: "1⟨1, 2, 1⟩ + 1⟨1, 3, 2⟩ = ⟨2, 5, 3⟩."
- id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/ladder/full-column-rank-implies-zero-nullspace
  title: Full column rank and unique solutions
  q: If a 5 × 3 matrix A has rank 3, what is N(A), and how many solutions can Ax = b have?
  steps:
  - do: By Rank-Nullity, dim N(A) = n − r = 3 − 3 = 0, so N(A) = {0}.
    because: Every column has a pivot, leaving zero free variables.
  - do: Ax = b has at most one solution (0 solutions if b ∉ C(A), or 1 unique solution if b ∈ C(A)).
    because: With N(A) = {0}, if Ax₁ = Ax₂ = b then A(x₁ − x₂) = 0 forces x₁ = x₂.
  a: N(A) = {0}; Ax = b has either 0 or 1 solution (never infinitely many)
  check: 'With n = 3 columns and r = 3 pivots, there are n − r = 0 free variables, forcing N(A) = {0}. Hence x ↦ Ax is one-to-one: each b ∈ C(A) has exactly 1 solution and each b ∉ C(A) has 0 solutions.'
```

## Flash cards

```quarry-flash
- id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/flash/rank-nullity-4x7-rank-3
  q: A 4 × 7 matrix A has rank 3. What is dim N(A) and what is dim N(A^{T})?
  a: dim N(A) = 7 − 3 = 4, and dim N(A^{T}) = 4 − 3 = 1.
- id: linear-algebra/vector-spaces-and-transformations/four-fundamental-subspaces-and-rank-nullity/flash/basis-of-row-space
  q: Where do you read a basis for the row space C(A^{T}) after reducing A to RREF?
  a: The r nonzero rows of RREF(A) (because row operations preserve the row space).
```
