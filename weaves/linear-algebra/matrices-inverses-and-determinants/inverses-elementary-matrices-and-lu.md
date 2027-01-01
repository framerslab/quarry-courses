---
id: "04417b57-8cb9-5c17-88e3-6abb8fb1220a"
slug: inverses-elementary-matrices-and-lu
title: Matrix inverses and LU factorization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Matrix inverses and LU factorization

## In plain words

Think of a matrix inverse as an undo machine that recovers every input vector cleanly from its output. Formally, an n × n matrix A is **invertible** (nonsingular) when an n × n matrix A⁻¹ satisfies AA⁻¹ = A⁻¹A = Iₙ. Running Gauss-Jordan elimination on the augmented matrix [A | I] reduces it to [I | A⁻¹] whenever A is invertible (whereas a singular A cannot reduce its left block to I). Recording the forward elimination steps in lower-triangular **elementary matrices** likewise yields **LU factorization** A = LU (or PA = LU when row swaps are needed), which saves arithmetic across repeated solves.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A[Factor A = LU] --> B[Solve Lc = b]
      B --> C[Solve Ux = c]
      C --> D[Check Ax = b]
  title: Solving Ax = b with LU factorization
caption: For an invertible matrix A, factoring A = LU once (when no row swaps are needed) turns each new right-hand side b into two fast triangular solves, Lc = b and Ux = c; if pivoting is needed (as for [0, 1; 1, 0]), factor PA = LU once and solve Lc = Pb and Ux = c.
```

![Solving Ax = b with LU factorization. Factor A = LU leads to Solve Lc = b. Solve Lc = b leads to Solve Ux = c. Solve Ux = c leads to Check Ax = b.](./assets/diagrams/inverses-elementary-matrices-and-lu-picture-1.svg)

## Why it works

Row-reducing [A | I] to [I | A⁻¹] works because each elementary row operation left-multiplies both blocks by an elementary matrix; if E is the product of all those row operations, reducing [A | I] produces [EA | E], so reaching EA = I forces E = A⁻¹. However, full Gauss-Jordan inversion on [A | I] (which also scales pivots, clears above them, and updates the identity block) does extra arithmetic compared with factoring A = LU (or PA = LU), which saves work for repeated solves Ax = b with the same A by storing only the forward-elimination multipliers in L and the upper-triangular matrix U. Numerical accuracy in practice depends on the matrix, the pivoting strategy, and how factors or inverses are applied.

## The rule

A square n × n matrix A is invertible if and only if any of these equivalent Invertible Matrix Theorem conditions holds: A has n pivots (rank n), RREF(A) = Iₙ, Ax = 0 has only x = 0, Ax = b has a unique solution for every b ∈ ℝⁿ, or det(A) ≠ 0. For invertible n × n matrices A and B of the same size, (AB)⁻¹ = B⁻¹A⁻¹ and (A^{T})⁻¹ = (A⁻¹)^{T}. An n × n elementary matrix E is formed by applying one elementary row operation to Iₙ, so left-multiplying any n × p matrix by E performs that operation, and E⁻¹ is formed by applying the inverse row operation to Iₙ. When forward elimination reaches upper-triangular U using only row replacements Rᵢ ← Rᵢ − lᵢⱼRⱼ (with no row swaps and no row scalings), it produces A = LU where L has 1s on its diagonal and each multiplier lᵢⱼ in entry (i, j) below the diagonal.

## How to do it

1. For a 2 × 2 matrix [a, b; c, d], compute det = ad − bc; if nonzero, write A⁻¹ = [[1|ad − bc]] [d, −b; −c, a].
2. For larger matrices, form [A | I] and row-reduce to RREF; if the left block reaches I, the right block is A⁻¹; if a zero row appears on the left, A is singular.
3. To build the n × n elementary matrix E for a single row operation, apply that row operation to the identity matrix Iₙ; to find E⁻¹, apply the inverse row operation to Iₙ (swap the same rows, divide the scaled row by c, or flip the sign of the row-replacement multiple).
4. To compute A = LU (when no row swaps are needed), reduce A to upper-triangular U using only row replacements Rᵢ ← Rᵢ − lᵢⱼRⱼ and store each multiplier lᵢⱼ directly in position (i, j) of L.
5. To solve Ax = b using A = LU when A is invertible (so every diagonal entry of U is nonzero), solve Lc = b by forward substitution, then solve Ux = c by back-substitution; if U has a zero on its diagonal, handle Ux = c as a general upper-triangular system that may have free variables or no solution.
6. When a zero sits in a pivot slot during elimination, swap that row with a lower row that has a nonzero entry in the current pivot column (if none exists, A is singular). Build P by starting with Iₙ and applying every row swap to P in the same order, and whenever a swap happens after earlier columns are eliminated, swap those same rows in the already-recorded subdiagonal columns of L so PA = LU holds; then solve Lc = Pb and Ux = c.

## Table

```quarry-table
head:
- Method for Ax = b
- Steps
- Best suited for
rows:
- - "2 × 2 inverse formula"
  - A⁻¹b directly
  - Tiny 2 × 2 systems by hand
- - Gauss-Jordan [A | I]
  - Reduce to [I | A⁻¹]
  - Explicitly finding a 3 × 3 inverse
- - LU factorization PA = LU
  - Factor once, then Lc = Pb and Ux = c
  - Repeated solves and large numerical systems
```

## Worked example

```quarry-example
id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/example
title: Finding A = LU and solving Ax = b
q: Factor A = [2, 1, 1; 4, 3, 3; 8, 7, 9] into LU and solve Ax = ⟨4, 10, 24⟩.
steps:
- do: Clear column 1 with l₂₁ = 4/2 = 2 (R₂ ← R₂ − 2R₁ → [0, 1, 1]) and l₃₁ = 8/2 = 4 (R₃ ← R₃ − 4R₁ → [0, 3, 5]).
  because: Dividing each entry to be cleared (4 and 8) by the column-1 pivot 2 gives the exact multiples 2 and 4 whose subtraction cancels those entries to 0, and those same multipliers fill column 1 of L beneath its diagonal 1.
- do: Clear column 2 with l₃₂ = 3/1 = 3 (R₃ ← R₃ − 3R₂ → [0, 0, 2]), giving U = [2, 1, 1; 0, 1, 1; 0, 0, 2] and L = [1, 0, 0; 2, 1, 0; 4, 3, 1].
  because: After step 1, the entries in rows 2 and 3 of column 2 are 1 and 3, so subtracting 3 times row 2 from row 3 cancels the 3 to 0; this leaves U upper triangular and places the third multiplier l₃₂ = 3 directly into L.
- do: 'Solve Lc = ⟨4, 10, 24⟩: c₁ = 4, 2(4) + c₂ = 10 ⇒ c₂ = 2, and 4(4) + 3(2) + c₃ = 24 ⇒ c₃ = 2.'
  because: Forward substitution runs top-down on lower-triangular L.
- do: 'Solve Ux = ⟨4, 2, 2⟩: 2x₃ = 2 ⇒ x₃ = 1, x₂ + 1 = 2 ⇒ x₂ = 1, and 2x₁ + 1 + 1 = 4 ⇒ x₁ = 1.'
  because: Back-substitution runs bottom-up on upper-triangular U.
a: L = [1, 0, 0; 2, 1, 0; 4, 3, 1], U = [2, 1, 1; 0, 1, 1; 0, 0, 2], and x = ⟨1, 1, 1⟩
check: Multiplying the displayed factors gives LU = [2, 1, 1; 4, 2+1, 2+1; 8, 4+3, 4+3+2] = [2, 1, 1; 4, 3, 3; 8, 7, 9] = A, and A⟨1, 1, 1⟩ = ⟨2 + 1 + 1, 4 + 3 + 3, 8 + 7 + 9⟩ = ⟨4, 10, 24⟩.
```

## The trap

Writing (AB)⁻¹ = A⁻¹B⁻¹ or (A + B)⁻¹ = A⁻¹ + B⁻¹. Product inverses reverse order to B⁻¹A⁻¹, and sums of matrices almost never invert term by term (for instance, I + (−I) = 0 is not even invertible).

## Other ways to see it

```quarry-ways
- label: As elementary matrices
  text: Every row operation is left-multiplication by an invertible elementary matrix E. When E₁ through E_{k} are the downward row-replacement matrices (adding multiples of pivot rows to rows below, with no swaps or row scalings) satisfying E_{k}...E₁A = U, reversing them gives A = (E₁⁻¹...E_{k}⁻¹)U = LU with L = E₁⁻¹...E_{k}⁻¹ unit lower triangular.
- label: As Gauss-Jordan on [A | I]
  text: Solving AX = I column by column is identical to reducing [A | I] until the left half becomes I and the right half holds A⁻¹.
- label: As staged LU solves
  text: 'Keep L and U separate: L unrolls the forward combinations on b to produce c, and U back-substitutes to produce x.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Eliminate A
        - 'L mults: 2, 4, 3'
      - - Forward Lc=b
        - c = ⟨4, 2, 2⟩
      - - Back Ux=c
        - x = ⟨1, 1, 1⟩
    caption: Multipliers fill L directly, then forward and back solves yield x = ⟨1, 1, 1⟩.
```

## Ways to say and write it

```quarry-forms
words: In forward elimination without row swaps or scalings, each elimination multiplier lᵢⱼ that clears entry (i, j) goes directly into entry (i, j) of L (a later pivot swap also swaps the affected rows in the previously computed columns of L).
sentence: A square matrix is invertible exactly when elimination produces a full set of n nonzero pivots.
math:
- AA⁻¹ = A⁻¹A = I
- (AB)⁻¹ = B⁻¹A⁻¹
- Given A = LU, Ax = b ⇔ Lc = b and Ux = c (with c = Ux); given PA = LU, Ax = b ⇔ Lc = Pb and Ux = c.
analogy: 'Factoring A = LU (or PA = LU when row swaps are needed) is like pre-cutting ingredients before guests arrive: each new order b finishes in seconds.'
```

## Strategy

```quarry-strategy
title: Factoring A = LU and solving Ax = b
steps:
- Eliminate downward without row scaling, recording each multiplier lᵢⱼ = (entry to clear) / pivot.
- Place 1s on L's diagonal, 0s above, and every lᵢⱼ below.
- Verify LU = A before solving (or LU = PA when row swaps were recorded in P).
- Solve Lc = b top-down (or Lc = Pb when using PA = LU), then Ux = c bottom-up, and check Ax = b.
flow:
- ask: Is a zero encountered in a pivot position during elimination?
  "yes": Look for a lower row with a nonzero entry in the current pivot column; if one exists, swap those rows in the current working matrix, record the swap in P, and swap the corresponding entries in the completed columns of L so PA = LU holds for the original input A (then solve Lc = Pb and Ux = c). If no lower row has a nonzero entry in that column, A is singular and has no unique solve.
  "no": Eliminate directly with multipliers lᵢⱼ to form A = LU.
```

## Common mistakes

```quarry-counter
- wrong: (A + B)⁻¹ = A⁻¹ + B⁻¹.
  why: 'Take A = I and B = I: (I + I)⁻¹ = (2I)⁻¹ = [[1|2]]I, whereas I⁻¹ + I⁻¹ = 2I.'
  right: Add A + B first, check whether det(A + B) ≠ 0 (since even two invertible matrices can have a singular sum, such as I + (−I) = 0), and invert A + B as a single matrix only when it is nonsingular.
```

## Tips

- Always verify an inverse by checking AA⁻¹ = I before moving on.
- When the row step subtracts lᵢⱼRⱼ from Rᵢ, L stores the exact signed multiplier lᵢⱼ (positive or negative; for example, clearing −3 below a pivot of 1 uses l₂₁ = −3, so L stores −3).

## Reminders

```quarry-remind
- skill: Gaussian elimination and RREF
  text: Gauss-Jordan runs the exact same RREF algorithm on [A | I] to compute A⁻¹.
- skill: Matrix multiplication and transposes
  text: Elementary matrices express every row operation as left-multiplication EA.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/ladder/inverse-of-2x2-matrix
  title: Inverting a 2 × 2 matrix by formula
  q: Find the inverse of A = [4, 7; 2, 6].
  steps:
  - do: Compute ad − bc = 4(6) − 7(2) = 24 − 14 = 10 ≠ 0.
    because: A nonzero determinant confirms the inverse exists.
  - do: 'Swap diagonal entries, negate off-diagonals, and divide by 10: A⁻¹ = [[1|10]] [6, −7; −2, 4] = [ [[3|5]], −[[7|10]]; −[[1|5]], [[2|5]] ].'
    because: Apply the 2 × 2 inverse rule.
  a: A⁻¹ = [[1|10]] [6, −7; −2, 4]
  check: '[4, 7; 2, 6] [6, −7; −2, 4] = [10, 0; 0, 10] = 10I.'
- id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/ladder/gauss-jordan-inverse
  title: Finding an inverse by Gauss-Jordan elimination
  q: Use [A | I] → [I | A⁻¹] to invert A = [1, 2; 3, 5].
  steps:
  - do: Start with [1, 2 | 1, 0], [3, 5 | 0, 1]; R₂ ← R₂ − 3R₁ gives [0, −1 | −3, 1], then R₂ ← −R₂ gives [0, 1 | 3, −1].
    because: Forward elimination clears below pivot 1 and normalizes pivot 2.
  - do: R₁ ← R₁ − 2R₂ gives [1, 0 | −5, 2], so A⁻¹ = [−5, 2; 3, −1].
    because: Once the left side is I, the right side is A⁻¹.
  a: A⁻¹ = [−5, 2; 3, −1]
  check: '[1, 2; 3, 5] [−5, 2; 3, −1] = [−5+6, 2−2; −15+15, 6−5] = I.'
- id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/ladder/elementary-matrix-and-its-inverse
  title: Elementary matrix for row replacement
  q: Write the 3 × 3 elementary matrix E that performs R₂ ← R₂ − 3R₁, and write E⁻¹.
  steps:
  - do: Apply R₂ ← R₂ − 3R₁ to I₃ to obtain E = [1, 0, 0; −3, 1, 0; 0, 0, 1].
    because: Every elementary matrix is created by applying that row operation to the identity matrix.
  - do: 'Undo subtracting 3R₁ by adding 3R₁: E⁻¹ = [1, 0, 0; 3, 1, 0; 0, 0, 1].'
    because: Flipping the off-diagonal sign reverses the row operation immediately.
  a: E = [1, 0, 0; −3, 1, 0; 0, 0, 1] and E⁻¹ = [1, 0, 0; 3, 1, 0; 0, 0, 1]
  check: For any 3 × n matrix M with rows r₁, r₂, r₃, multiplying EM gives rows r₁, −3r₁ + r₂ = r₂ − 3r₁, and r₃, confirming E performs R₂ ← R₂ − 3R₁; also EE⁻¹ = I₃ since (−3)(1) + 1(3) = 0 in entry (2, 1).
- id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/ladder/reverse-order-inverse-product
  title: Inverting a product of matrices
  q: If A and B are invertible n × n matrices, simplify (AB)⁻¹ and verify it.
  steps:
  - do: Multiply (AB)(B⁻¹A⁻¹) = A(BB⁻¹)A⁻¹ = AIA⁻¹ = AA⁻¹ = I.
    because: Associativity groups B next to B⁻¹ so they cancel in the middle first.
  - do: Similarly (B⁻¹A⁻¹)(AB) = B⁻¹(A⁻¹A)B = B⁻¹IB = I, so (AB)⁻¹ = B⁻¹A⁻¹.
    because: Associativity groups A⁻¹ beside A so A⁻¹A = I, leaving B⁻¹B = I and confirming B⁻¹A⁻¹ is also a left inverse (completing the two-sided inverse check).
  a: (AB)⁻¹ = B⁻¹A⁻¹
  check: 'Both products equal the identity: (AB)(B⁻¹A⁻¹) = A(BB⁻¹)A⁻¹ = AIA⁻¹ = AA⁻¹ = I and (B⁻¹A⁻¹)(AB) = B⁻¹(A⁻¹A)B = B⁻¹IB = I, verifying B⁻¹A⁻¹ is the two-sided inverse of AB.'
```

## Flash cards

```quarry-flash
- id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/flash/invertible-matrix-pivots
  q: How many pivots must an n × n matrix have to be invertible?
  a: Exactly n pivots (full rank n, with RREF equal to Iₙ).
- id: linear-algebra/matrices-inverses-and-determinants/inverses-elementary-matrices-and-lu/flash/two-step-lu-solve
  q: Once A = LU is known for an invertible matrix A, what two triangular systems solve Ax = b?
  a: First solve Lc = b by forward substitution, then solve Ux = c by back-substitution (invertibility ensures every diagonal entry of U is nonzero so back-substitution produces the unique solution; if U has a zero on its diagonal, Ax = b may be inconsistent or have free variables).
```
