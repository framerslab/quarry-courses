---
id: "98fcb643-37dd-595c-8b93-a9a90caca75e"
slug: matrix-multiplication-and-transposes
title: Matrix multiplication and transposes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Matrix multiplication and transposes

## In plain words

Think of matrix multiplication like a two-stage assembly line where stage B transforms raw inputs and stage A transforms stage B's output into one combined machine AB, and think of the transpose like reflecting a spreadsheet across its main diagonal so each cell at (i, j) moves to (j, i), turning rows into columns without reversing entry order. Formally, **matrix multiplication** combines an m × p matrix A and a p × n matrix B into an m × n product AB whose (i, j) entry is the dot product of row i of A with column j of B (equivalently, each column j of AB is A times column j of B). The **transpose** A^{T} swaps rows and columns and reverses product order: (AB)^{T} = B^{T}A^{T}.

## Picture

```quarry-visual
kind: matrix_grid
params:
  heading: Product AB (2 × 2)
  labels:
  - c₁
  - c₂
  rows:
  - - 2
    - 7
  - - 3
    - -6
  augmented: false
caption: Dotting rows of A = [2, −1; 3, 4] with columns of B = [1, 2; 0, −3] gives AB.
```

![Product AB (2 × 2). Columns: c₁, c₂. Row 1: 2, 7. Row 2: 3, -6](./assets/diagrams/matrix-multiplication-and-transposes-picture-1.svg)

## Why it works

Defining matrix multiplication so column j of AB equals A times column j of B makes AB represent the composition of two linear maps: for any vector x, Bx is the weighted sum ∑ xⱼ bⱼ of the columns of B, and applying A turns each column bⱼ into Abⱼ (column j of AB), yielding (AB)x = A(Bx). That composition rule powers 3D graphics pipelines, neural network layers, and every factorization in linear algebra.

## The rule

For A (m × p) and B (p × n), (AB)ᵢⱼ = ∑_{k=1}^{p} aᵢ_{k}b_{k}ⱼ. Matrix multiplication is associative ((AB)C = A(BC)) and distributive, with identities satisfying AI_{p} = I_{m}A = A, but not commutative (AB ≠ BA in general). Transposes satisfy (A^{T})^{T} = A, (A + B)^{T} = A^{T} + B^{T} whenever A and B have the same dimensions, and (AB)^{T} = B^{T}A^{T} whenever AB is defined. A square matrix with A^{T} = A is symmetric.

## How to do it

1. Check shapes first: A (m × p) times B (p × n) requires matching inner dimensions p and produces an m × n matrix.
2. Compute entry (i, j) of AB as the dot product of row i of A with column j of B.
3. Or view Ax as a linear combination of the p columns of A weighted by x: Ax = x₁a₁ + ... + x_{p}a_{p}, and apply that to each of the n columns of B.
4. Never commute two matrices unless you verify AB = BA explicitly.
5. To transpose a product AB, transpose each factor and reverse the order to B^{T}A^{T}.

## Table

```quarry-table
head:
- Four views of AB
- What it computes
- When it shines
rows:
- - Row i · Col j
  - One entry (AB)ᵢⱼ at a time
  - Hand calculations of small products
- - A times each col of B
  - Column j of AB = A(col j of B)
  - Understanding column space and linear combinations
- - Each row of A times B
  - Row i of AB = (row i of A)B
  - Understanding row operations EA
- - Sum of outer products
  - ∑ (col k of A)(row k of B)
  - Low-rank approximations and SVD
```

## Worked example

```quarry-example
id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/example
title: Computing AB, BA, and (AB)^{T}
q: For A = [2, −1; 3, 4] and B = [1, 2; 0, −3], compute AB, BA, and verify (AB)^{T} = B^{T}A^{T}.
steps:
- do: 'Compute AB: row 1 gives [2(1)+(−1)(0), 2(2)+(−1)(−3)] = [2, 7]; row 2 gives [3(1)+4(0), 3(2)+4(−3)] = [3, −6].'
  because: Each entry of AB dots a row of A with a column of B.
- do: 'Compute BA: row 1 gives [1(2)+2(3), 1(−1)+2(4)] = [8, 7]; row 2 gives [0(2)+(−3)(3), 0(−1)+(−3)(4)] = [−9, −12].'
  because: Now B supplies the rows and A supplies the columns for the dot products, and reversing the order gives BA ≠ AB.
- do: Transpose AB to get (AB)^{T} = [2, 3; 7, −6], and compute B^{T}A^{T} = [1, 0; 2, −3] [2, 3; −1, 4] = [2, 3; 7, −6].
  because: Transposing exchanges row and column indices, turning row i of A and column j of B into column i of A^{T} and row j of B^{T}, so entry (j, i) of (AB)^{T} equals row j of B^{T} dotted with column i of A^{T}, confirming (AB)^{T} = B^{T}A^{T}.
a: AB = [2, 7; 3, −6], BA = [8, 7; −9, −12], and (AB)^{T} = B^{T}A^{T} = [2, 3; 7, −6]
check: 'Check both products by column combinations: AB has columns 1⟨2, 3⟩ + 0⟨−1, 4⟩ = ⟨2, 3⟩ and 2⟨2, 3⟩ − 3⟨−1, 4⟩ = ⟨7, −6⟩; BA has columns 2⟨1, 0⟩ + 3⟨2, −3⟩ = ⟨8, −9⟩ and −1⟨1, 0⟩ + 4⟨2, −3⟩ = ⟨7, −12⟩; and swapping rows and columns of AB gives [2, 3; 7, −6] = B^{T}A^{T}.'
```

## The trap

Assuming AB = BA or (AB)^{T} = A^{T}B^{T}. Both fail in general: matrix products do not commute, and transposing a product always reverses the factor order to B^{T}A^{T}.

## Other ways to see it

```quarry-ways
- label: As column combinations
  text: For an m × p matrix A with columns a₁, ..., aₚ and vector x in ℝᵖ, writing Ax = x₁a₁ + x₂a₂ + ... + xₚaₚ shows immediately that Ax is a linear combination of the columns of A.
- label: As row-column dot products
  text: Each cell (i, j) accumulates a running total ∑ aᵢ_{k}b_{k}ⱼ, matching a triple loop in code over i, j, and k.
- label: As symmetric products A^{T}A
  text: For any rectangular m × n matrix A, the product A^{T}A is always n × n and symmetric because (A^{T}A)^{T} = A^{T}(A^{T})^{T} = A^{T}A.
```

## Ways to say and write it

```quarry-forms
words: Entry i, j of AB is the dot product of row i of A with column j of B.
sentence: Matrix multiplication requires matching inner dimensions and does not commute in general (AB and BA can differ even when both are defined, though some pairs such as A and I commute).
math:
- (AB)ᵢⱼ = ∑_{k=1}^{p} aᵢ_{k}b_{k}ⱼ
- (AB)^{T} = B^{T}A^{T}
- (A^{T}A)^{T} = A^{T}A
analogy: 'Like putting on socks then shoes, order matters: reversing the operations changes the outcome.'
```

## Strategy

```quarry-strategy
title: Multiplying two matrices reliably
steps:
- 'Write the dimensions side by side: (m × p)(p × n) → m × n.'
- Draw an empty m × n result grid.
- Fill cell (i, j) by sliding across row i of A and down column j of B.
- Sanity-check column j of AB by checking the column combination A(col j of B).
flow:
- ask: Does the column count of the left matrix equal the row count of the right matrix?
  "yes": Multiply row i of the left matrix with column j of the right matrix for each output cell.
  "no": 'Stop: the product is undefined in that order.'
```

## Common mistakes

```quarry-counter
- wrong: (AB)^{T} = A^{T}B^{T}.
  why: If A is 3 × 2 and B is 2 × 4, A^{T}B^{T} is (2 × 3)(4 × 2) which is not even defined.
  right: (AB)^{T} = B^{T}A^{T}, whose shape is (4 × 2)(2 × 3) = 4 × 3.
```

## Tips

- Always write matrix dimensions beneath a product expression before multiplying.
- Remember that the j-th column of AB depends only on A and the j-th column of B.

## Reminders

```quarry-remind
- skill: Dot products, norms, and angles
  text: Every entry (AB)ᵢⱼ is a dot product between row i of A and column j of B.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/ladder/matrix-vector-column-combination
  title: Matrix times vector as a column combination
  q: Compute [1, 3; 2, −1] ⟨4, −2⟩ using column combinations.
  steps:
  - do: 'Weight column 1 by 4 and column 2 by −2: 4⟨1, 2⟩ + (−2)⟨3, −1⟩.'
    because: Ax combines the columns of A using the entries of x.
  - do: 'Add: ⟨4, 8⟩ + ⟨−6, 2⟩ = ⟨−2, 10⟩.'
    because: Combine matching coordinates.
  a: ⟨−2, 10⟩
  check: 'Row dot products: 1(4) + 3(−2) = −2 and 2(4) + (−1)(−2) = 10.'
- id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/ladder/dimension-compatibility-check
  title: Checking product dimensions
  q: If A is 3 × 4 and B is 4 × 2, which of AB and BA is defined, and what is its size?
  steps:
  - do: 'For AB: (3 × 4)(4 × 2) has matching inner dimension 4, so AB is defined with size 3 × 2.'
    because: Outer numbers 3 and 2 give the resulting rows and columns.
  - do: 'For BA: (4 × 2)(3 × 4) has mismatched inner dimensions 2 ≠ 3, so BA is undefined.'
    because: Rows of B have length 2 while columns of A have length 3.
  a: AB is 3 × 2; BA is undefined
  check: For AB, the transpose check (AB)^{T} = B^{T}A^{T} has shape (2 × 4)(4 × 3) = 2 × 3, matching (3 × 2)^{T}; for BA, the required inner dimensions are 2 (columns of B) and 3 (rows of A), which do not match, confirming BA is undefined.
- id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/ladder/zero-product-of-nonzero-matrices
  title: Nonzero matrices multiplying to zero
  q: Compute AB for A = [1, −1; 2, −2] and B = [3, 5; 3, 5].
  steps:
  - do: Row 1 of A dotted with either column of B gives 1(3) − 1(3) = 0 and 1(5) − 1(5) = 0.
    because: Every column of B satisfies the same cancellation.
  - do: Row 2 of A gives 2(3) − 2(3) = 0 and 2(5) − 2(5) = 0, so AB = [0, 0; 0, 0].
    because: Each column of B has two equal entries, and row 2 of A weights them by 2 and −2, so each dot product cancels to zero; unlike real numbers, AB = 0 does not require A = 0 or B = 0.
  a: AB = [0, 0; 0, 0] even though A ≠ 0 and B ≠ 0
  check: The columns of B are 3⟨1, 1⟩ and 5⟨1, 1⟩, and A⟨1, 1⟩ = ⟨1 − 1, 2 − 2⟩ = ⟨0, 0⟩, so scaling by 3 and 5 gives both columns of AB equal to ⟨0, 0⟩.
- id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/ladder/symmetric-product-at-a
  title: Building a symmetric matrix A^{T}A
  q: For A = [1, 2; 0, −1; 2, 1], compute A^{T}A and verify it is symmetric.
  steps:
  - do: Write A^{T} = [1, 0, 2; 2, −1, 1] (2 × 3) and multiply by A (3 × 2).
    because: The result is 2 × 2 with entries equal to dot products of A's columns.
  - do: Entry (1,1) = 1+0+4 = 5, (1,2) = 2+0+2 = 4, (2,1) = 2+0+2 = 4, (2,2) = 4+1+1 = 6, giving [5, 4; 4, 6].
    because: Off-diagonal entries both equal col 1 · col 2 = 4, so (A^{T}A)^{T} = A^{T}A.
  a: A^{T}A = [5, 4; 4, 6], which is symmetric
  check: The diagonal entries match the squared column lengths ||a₁||² = 1 + 0 + 4 = 5 and ||a₂||² = 4 + 1 + 1 = 6, both off-diagonal entries match a₁ · a₂ = 2 + 0 + 2 = 4, and transposing [5, 4; 4, 6] leaves every entry unchanged.
```

## Flash cards

```quarry-flash
- id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/flash/transpose-of-product-rule
  q: What is (AB)^{T}?
  a: B^{T}A^{T}, reversing the order of the factors.
- id: linear-algebra/matrices-inverses-and-determinants/matrix-multiplication-and-transposes/flash/shape-of-3x5-times-5x2
  q: What is the shape of AB if A is 3 × 5 and B is 5 × 2?
  a: "3 × 2, because the inner 5s match and the outer numbers remain."
```
