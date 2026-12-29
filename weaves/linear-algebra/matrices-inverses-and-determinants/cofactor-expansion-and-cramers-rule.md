---
id: "96a616f2-8e18-57fc-ae04-58870e7c3fdc"
slug: cofactor-expansion-and-cramers-rule
title: Cofactors, adjugate, and Cramer's rule
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Cofactors, adjugate, and Cramer's rule

## In plain words

Think of expanding a determinant along a row with many zeros like inspecting a hallway of offices: you skip every empty room and inspect only the occupied ones. **Cofactor expansion** computes any n × n determinant by walking along one chosen row or column, multiplying each entry aᵢⱼ by its signed subdeterminant **cofactor** Cᵢⱼ = (−1)^{i+j} det(Mᵢⱼ) (where Mᵢⱼ deletes row i and column j), and summing. When det(A) ≠ 0, transposing the cofactor matrix yields the **adjugate** adj(A) = C^{T}, giving A⁻¹ = [[1|det(A)]] adj(A), and replacing column i of A with the right-hand side b to form Aᵢ yields **Cramer's rule**, xᵢ = [[det(Aᵢ)|det(A)]].

## Picture

```quarry-visual
kind: matrix_grid
params:
  heading: Expand along row 2
  labels:
  - c₁
  - c₂
  - c₃
  rows:
  - - 2
    - 0
    - 3
  - - 0
    - 4
    - 0
  - - 1
    - 5
    - 2
  augmented: false
caption: Row 2 has two zeros, reducing det(A) to +4 · det([2, 3; 1, 2]) = 4.
```

![Expand along row 2. Columns: c₁, c₂, c₃. Row 1: 2, 0, 3. Row 2: 0, 4, 0. Row 3: 1, 5, 2](./assets/diagrams/cofactor-expansion-and-cramers-rule-picture-1.svg)

## Why it works

Elimination beats cofactors on large dense numeric matrices, but cofactors and Cramer's rule shine when a matrix is sparse (full of zeros) or holds symbolic variables, letting you read one inverse entry or one solution component xᵢ in closed form. Cofactor expansion works because linearity splits row i into n single-entry rows aᵢⱼeⱼ^{T}, and moving row i to row 1 (i − 1 adjacent row swaps) and column j to column 1 (j − 1 adjacent column swaps) introduces the checkerboard sign (−1)^{i+j} times the determinant of a matrix whose first row is (aᵢⱼ, 0, ..., 0) and whose lower-right (n − 1) × (n − 1) submatrix is Mᵢⱼ. That determinant equals aᵢⱼ det(Mᵢⱼ): if aᵢⱼ = 0, row 1 is all zeros so the determinant is 0; if aᵢⱼ ≠ 0, subtracting multiples of row 1 from rows 2 through n clears column 1 below row 1 without altering Mᵢⱼ (since row 1 has zeros in columns 2 through n), reducing the matrix to a block-triangular form whose determinant is aᵢⱼ det(Mᵢⱼ) because elimination on rows 2 through n acts solely on Mᵢⱼ. Because det(A^{T}) = det(A) turns every row property into the matching column property, the determinant is also linear in each column; Cramer's rule follows by substituting b = Ax = x₁a₁ + ... + xₙaₙ into column i of Aᵢ and expanding det(Aᵢ) by column linearity: every term with k ≠ i has two identical columns and vanishes, leaving det(Aᵢ) = xᵢ det(A).

## The rule

With base case det([a]) = a and adj([a]) = [1] (defining the determinant of the empty 0 × 0 minor as 1, so [a]⁻¹ = [1/a] when a ≠ 0), for any n × n matrix (n ≥ 2) expanding along any row i gives det(A) = ∑_{j=1}^{n} aᵢⱼ Cᵢⱼ, where Cᵢⱼ = (−1)^{i+j} det(Mᵢⱼ) and Mᵢⱼ deletes row i and column j. The adjugate matrix adj(A) has (i, j) entry Cⱼᵢ, satisfying A · adj(A) = det(A) Iₙ. When det(A) ≠ 0, A⁻¹ = [[1|det(A)]] adj(A), and the unique solution of Ax = b has components xᵢ = [[det(Aᵢ)|det(A)]], where Aᵢ replaces column i of A with b.

## How to do it

1. Scan every row and column of A and pick the one containing the most zeros.
2. For each nonzero entry aᵢⱼ in that row or column, determine its checkerboard sign (−1)^{i+j}.
3. Delete row i and column j to form minor Mᵢⱼ, compute det(Mᵢⱼ), and multiply by (−1)^{i+j} aᵢⱼ.
4. Add the signed products to get det(A).
5. To solve for a single unknown xᵢ by Cramer's rule (with det(A) ≠ 0), replace column i of A with b to form Aᵢ and divide det(Aᵢ) by det(A).
6. To compute A⁻¹ via the adjugate, first confirm det(A) ≠ 0, compute every cofactor Cᵢⱼ = (−1)^{i+j} det(Mᵢⱼ), transpose C to form adj(A) = C^{T}, and divide every entry by det(A).

## Table

```quarry-table
head:
- Tool
- Work for n × n matrix
- Best use case
rows:
- - Gaussian elimination
  - About [[2|3]]n³ operations
  - Solving numerical systems of any size n ≥ 4
- - Cofactor expansion
  - Up to n! terms (can stay exponential even on sparse tridiagonal matrices)
  - "2 × 2, 3 × 3, sparse, or symbolic matrices"
- - Cramer's rule
  - "2 determinants for one component (n + 1 for all n components)"
  - Closed-form formula for one variable xᵢ in small symbolic systems
```

## Worked example

```quarry-example
id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/example
title: Sparse cofactor expansion and Cramer's rule
q: Find det(A) for A = [2, 0, 3; 0, 4, 0; 1, 5, 2] by cofactor expansion, then solve 2x + y = 5, 3x + 4y = 10 using Cramer's rule.
steps:
- do: 'Expand A along row 2: det(A) = 0 · C₂₁ + 4 · C₂₂ + 0 · C₂₃ = 4 · (−1)^{2+2} det([2, 3; 1, 2]).'
  because: Row 2 has two zeros, leaving only the (2, 2) entry.
- do: Compute det([2, 3; 1, 2]) = 2(2) − 3(1) = 1, so det(A) = 4(1) = 4.
  because: The surviving entry 4 is in row 2, column 2, so its cofactor sign is (−1)^{2+2} = (−1)⁴ = +1, and the 2 × 2 determinant rule ad − bc gives det([2, 3; 1, 2]) = 2(2) − 3(1) = 1.
- do: For 2x + y = 5, 3x + 4y = 10, let B = [2, 1; 3, 4] with det(B) = 8 − 3 = 5.
  because: det(B) ≠ 0 guarantees a unique solution via Cramer's rule.
- do: Compute det(B₁) = det([5, 1; 10, 4]) = 20 − 10 = 10 and det(B₂) = det([2, 5; 3, 10]) = 20 − 15 = 5, giving x = [[10|5]] = 2 and y = [[5|5]] = 1.
  because: By column linearity of the determinant, replacing column i of B with b produces det(Bᵢ) = xᵢ det(B), so dividing det(B₁) and det(B₂) by det(B) = 5 recovers x and y.
a: det(A) = 4; Cramer's rule gives x = 2, y = 1
check: Expanding A down column 1 gives 2(8 − 0) + 1(0 − 12) = 4; substituting (2, 1) gives 2(2)+1 = 5 and 3(2)+4(1) = 10.
```

## The trap

Forgetting to transpose the cofactor matrix when forming adj(A) = C^{T}, or dropping the alternating (−1)^{i+j} signs when expanding along a row or column.

## Other ways to see it

```quarry-ways
- label: As picking the sparsest line
  text: You are free to expand along any row or any column; choosing one with two zeros in a 3 × 3 matrix turns three subdeterminants into one.
- label: As a single-coordinate lookup
  text: Cramer's rule isolates x₂ without solving for x₁ or x₃ first, making sensitivity analysis with symbolic parameters immediate.
```

## Ways to say and write it

```quarry-forms
words: Every cofactor pairs the minor determinant with a plus or minus checkerboard sign.
sentence: When det(A) ≠ 0, replacing column i with b and dividing its determinant by det(A) yields the unique component xᵢ directly.
math:
- Cᵢⱼ = (−1)^{i+j} det(Mᵢⱼ)
- A⁻¹ = [[1|det(A)]] adj(A) (det(A) ≠ 0)
- xᵢ = [[det(Aᵢ)|det(A)]] (det(A) ≠ 0)
analogy: Cofactor expansion along a zero-filled row skips empty rooms and inspects only the occupied ones.
```

## Common mistakes

```quarry-counter
- wrong: A⁻¹ = [[1|det(A)]] C without transposing C.
  why: Entry (i, j) of adj(A) must be Cⱼᵢ so row i of A pairs with its own cofactors along the diagonal.
  right: 'Always transpose the cofactor matrix: adj(A) = C^{T}.'
```

## Tips

- Always pick the row or column with the highest number of zeros before starting cofactor expansion.
- For solving a dense numerical system larger than 3 × 3, Gaussian elimination or LU factorization is generally much faster than Cramer's rule; determinant ratios remain practical when special structure makes the determinants easy to compute or when you need a symbolic formula for one variable.

## Reminders

```quarry-remind
- skill: Determinants as signed volume
  text: Every minor Mᵢⱼ uses the exact same determinant rules on a smaller (n − 1) × (n − 1) matrix.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/ladder/expand-along-column-with-zeros
  title: Expanding along a sparse column
  q: Compute det([3, 0, 1; 2, 5, 4; 1, 0, 2]) along column 2.
  steps:
  - do: Only entry (2, 2) = 5 is nonzero in column 2, with sign (−1)^{2+2} = +1.
    because: Entries (1, 2) and (3, 2) are 0 and contribute nothing.
  - do: Multiply 5 · det([3, 1; 1, 2]) = 5(6 − 1) = 25.
    because: Deleting row 2 and column 2 leaves [3, 1; 1, 2].
  a: "25"
  check: 'Row 1 expansion: 3(10 − 0) − 0 + 1(0 − 5) = 30 − 5 = 25.'
- id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/ladder/adjugate-of-2x2-matrix
  title: Building the adjugate to invert a 2 × 2 matrix
  q: Find the cofactor matrix C, adj(A) = C^{T}, and A⁻¹ for A = [5, 2; 7, 3].
  steps:
  - do: 'Cofactors: C₁₁ = +3, C₁₂ = −7, C₂₁ = −2, C₂₂ = +5, so C = [3, −7; −2, 5].'
    because: Apply checkerboard signs (+, −, −, +) to the 1 × 1 minors.
  - do: Transpose C to get adj(A) = [3, −2; −7, 5]; since det(A) = 15 − 14 = 1, A⁻¹ = [3, −2; −7, 5].
    because: A⁻¹ = [[1|det(A)]] adj(A) recovers the familiar 2 × 2 inverse rule.
  a: C = [3, −7; −2, 5], and adj(A) = A⁻¹ = [3, −2; −7, 5]
  check: Cofactors C₁₁ = 3, C₁₂ = −7, C₂₁ = −2, C₂₂ = 5 give C = [3, −7; −2, 5]; transposing gives adj(A) = [3, −2; −7, 5]; and [5, 2; 7, 3] [3, −2; −7, 5] = [15 − 14, −10 + 10; 21 − 21, −14 + 15] = I₂.
- id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/ladder/cramers-rule-single-variable
  title: Finding one unknown by Cramer's rule
  q: Find x₂ only in the system x₁ + 2x₂ = 7, 3x₁ − x₂ = 7.
  steps:
  - do: det(A) = det([1, 2; 3, −1]) = −1 − 6 = −7.
    because: Checking that det(A) ≠ 0 confirms the system has a unique solution and supplies the denominator for Cramer's rule.
  - do: 'Replace column 2 with ⟨7, 7⟩: det(A₂) = det([1, 7; 3, 7]) = 7 − 21 = −14, so x₂ = [[−14|−7]] = 2.'
    because: Cramer's rule divides det(A₂) by det(A).
  a: x₂ = 2
  check: With x₂ = 2, x₁ = 7 − 4 = 3, and 3(3) − 2 = 7.
- id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/ladder/false-cofactor-expansion-zero
  title: Why off-diagonal entries of A · adj(A) vanish
  q: Why does row 1 of A dotted with the cofactors of row 2 always equal 0?
  steps:
  - do: The sum a₁₁C₂₁ + a₁₂C₂₂ + ... + a₁ₙC₂ₙ equals the row-2 cofactor expansion of a matrix B whose row 2 has been replaced by a copy of row 1.
    because: The cofactors of row 2 do not depend on the entries of row 2.
  - do: Because B has two identical rows, det(B) = 0.
    because: Swapping two identical rows leaves B unchanged while negating det(B), forcing det(B) = 0.
  a: It equals the determinant of a matrix with two equal rows, which is always 0
  check: Applying the same duplicated-row argument to every i ≠ j makes every off-diagonal entry of A · adj(A) equal 0, while ordinary row-i cofactor expansion gives det(A) on every diagonal entry (i, i), establishing A · adj(A) = det(A) Iₙ for every square matrix A.
```

## Flash cards

```quarry-flash
- id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/flash/sign-of-cofactor-2-3
  q: What checkerboard sign multiplies the minor M₂₃ in cofactor C₂₃?
  a: Negative (−1), because (−1)^{2+3} = (−1)⁵ = −1.
- id: linear-algebra/matrices-inverses-and-determinants/cofactor-expansion-and-cramers-rule/flash/cramers-rule-requirement
  q: When can Cramer's rule be applied to Ax = b?
  a: Only when A is square and invertible (det(A) ≠ 0).
```
