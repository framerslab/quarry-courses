---
id: "73fe14ad-12e6-5dfe-b021-068e6c88f9b0"
slug: gaussian-elimination-and-rref
title: Gaussian elimination and RREF
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Gaussian elimination and RREF

## In plain words

To read a matrix-vector product Ax, match each row i of the coefficient matrix A against the unknown vector x: the dot product of row i with x forms the left side of equation i, and the matching entry bᵢ of the right-hand vector b is its right side, packing the entire system into Ax = b. **Gaussian elimination** solves any linear system Ax = b by converting its augmented matrix [A | b] through three reversible **elementary row operations** until it reaches **row echelon form (REF)** or **reduced row echelon form (RREF)**. Every pivot marks a leading nonzero entry in its row, and in RREF every pivot equals 1 with zeros both above and below it so solutions read straight off.

## Picture

```quarry-visual
kind: matrix_grid
params:
  heading: Augmented [A | b]
  labels:
  - x
  - "y"
  - z
  - rhs
  rows:
  - - 1
    - 2
    - -1
    - 3
  - - 2
    - 5
    - 1
    - 13
  - - 1
    - 2
    - 1
    - 7
  augmented: true
caption: Each row encodes one linear equation before forward elimination clears column x.
```

![Augmented \[A | b\]. Columns: x, y, z, rhs. Row 1: 1, 2, -1, 3. Row 2: 2, 5, 1, 13. Row 3: 1, 2, 1, 7](./assets/diagrams/gaussian-elimination-and-rref-picture-1.svg)

## Why it works

Guessing substitutions fails quickly once a system has three or ten unknowns. Row reduction turns solving any linear system into one mechanical algorithm that works for every size and exposes the matrix's structure. It preserves the exact solution set because each elementary row operation is reversible: swapping Rᵢ and Rⱼ is undone by swapping them again, scaling Rᵢ by c ≠ 0 is undone by scaling by 1/c, and replacing Rᵢ with Rᵢ + cRⱼ (i ≠ j) is undone by Rᵢ − cRⱼ; thus every solution of the original equations satisfies the new equations and every solution of the new equations satisfies the originals.

## The rule

The three elementary row operations are: (1) swap two rows, (2) multiply a row by a nonzero scalar, and (3) replace a row by itself plus a scalar multiple of another row. A matrix is in row-echelon form (REF) when all zero rows sit at the bottom, each successive leading nonzero entry (pivot) sits strictly farther right than the pivot above it, and every entry below a pivot is 0. Every matrix has one unique reduced row-echelon form (RREF), which adds two conditions to REF: each pivot equals 1, and each pivot is the only nonzero entry in its column.

## How to do it

1. Write the system as an augmented matrix [A | b], placing 0 for any missing variable.
2. Find the leftmost column with a nonzero entry at or below the current row; swap rows if needed to place a nonzero pivot at the top of that subcolumn.
3. To clear each entry a below a nonzero pivot p, add −[[a|p]] times the pivot row to that lower row so the entry becomes a + (−[[a|p]])p = 0 (forward elimination to REF).
4. Repeat downward and rightward across the remaining submatrix until no nonzero pivots remain.
5. Scale every pivot row so its pivot equals 1, then clear all entries above each pivot moving from rightmost pivot to leftmost (backward elimination to RREF).

## Table

```quarry-table
head:
- Feature
- Row echelon form (REF)
- Reduced row echelon form (RREF)
rows:
- - Pivot value
  - Any nonzero number
  - Always 1
- - Entries below pivots
  - All 0
  - All 0
- - Entries above pivots
  - May be nonzero
  - All 0
- - Uniqueness for matrix A
  - Not unique in general (unique only for a zero matrix)
  - Strictly unique
- - Reading solutions
  - Typically solved by back-substitution (direct if already diagonal)
  - Reads directly off each row
```

## Worked example

```quarry-example
id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/example
title: Solving a 3 × 3 system by RREF
q: Solve x + 2y − z = 3, 2x + 5y + z = 13, and x + 2y + z = 7 using Gaussian elimination to RREF.
steps:
- do: Write [A | b] with rows [1, 2, −1 | 3], [2, 5, 1 | 13], [1, 2, 1 | 7], then apply R₂ ← R₂ − 2R₁ and R₃ ← R₃ − R₁ to get [1, 2, −1 | 3], [0, 1, 3 | 7], [0, 0, 2 | 4].
  because: Clearing below the first pivot in column 1 removes x from rows 2 and 3 (leaving y + 3z = 7 in row 2 and isolating z in row 3).
- do: Scale R₃ ← [[1|2]]R₃ to obtain [0, 0, 1 | 2].
  because: Each pivot in RREF must equal 1.
- do: Clear column 3 upward with R₂ ← R₂ − 3R₃ and R₁ ← R₁ + R₃, giving [1, 2, 0 | 5], [0, 1, 0 | 1], [0, 0, 1 | 2].
  because: The backward pass clears pivots right-to-left because when a pivot row is used to clear entries above it, every pivot column already cleared to its right has 0 in that pivot row (and every entry to the left of the pivot is already 0 from the forward pass), so earlier cleared columns stay zero.
- do: Clear column 2 upward with R₁ ← R₁ − 2R₂, landing on [1, 0, 0 | 3], [0, 1, 0 | 1], [0, 0, 1 | 2].
  because: Subtracting twice row 2 cancels the 2 above the column-2 pivot, while the 0 in column 3 of row 2 keeps the already-cleared column-3 entry at 0, reaching RREF with x = 3, y = 1, z = 2.
a: (x, y, z) = (3, 1, 2)
check: "3 + 2(1) − 2 = 3, 2(3) + 5(1) + 2 = 13, and 3 + 2(1) + 2 = 7."
```

## The trap

Applying a row operation to the coefficient columns while forgetting to apply the exact same operation to the augmented right-hand-side column, or multiplying a row by 0 (which destroys an equation).

## Other ways to see it

```quarry-ways
- label: As elimination stages
  text: Forward elimination clears below every pivot to build a staircase of zeros; backward elimination clears above every coefficient pivot so each row with a pivot in a coefficient column contains only its own pivot variable (plus any free variables, as in [1, 2 | 3] giving x = 3 − 2y with y free).
  visual:
    kind: stage_tiles
    params:
      stages:
      - - R₂−2R₁, R₃−R₁
        - y+3z=7, 2z=4
      - - R₃ ← R₃ ÷ 2
        - '[0, 0, 1 | 2]'
      - - Clear upward
        - (3, 1, 2)
    caption: 'Three stages solve the 3 × 3 system, represented by a 3 × 4 augmented matrix: stage 1 leaves rows [1, 2, −1 | 3], [0, 1, 3 | 7], [0, 0, 2 | 4], stage 2 divides row 3 by 2 to scale its pivot from 2 to 1 (giving the equation z = 2), and stage 3 clears upward to (3, 1, 2).'
- label: As intersecting lines in the plane
  text: In a 2 × 2 system, each equation with a nonzero coefficient pair represents a line in ℝ² (while 0x + 0y = 0 describes the entire plane and 0x + 0y = c with c ≠ 0 describes the empty set). Row operations preserve the common solution set, which can be a single point, a line, the entire plane, or empty. Swapping rows relabels equations, nonzero scaling leaves a line unchanged, and row replacement can replace one line while keeping a unique intersection fixed.
  visual:
    kind: graph
    params:
      fn: line
      m: -1
      c: 3
      compare:
        fn: line
        m: 2
        c: 0
      xr:
      - -2
      - 4
      yr:
      - -2
      - 5
      points:
      - - 1
        - 2
        - (1, 2)
    caption: The lines y = −x + 3 (solid) and y = 2x (dashed) intersect at the unique solution (1, 2).
- label: As a repeatable loop in code
  text: Gaussian elimination iterates column by column with nested loops, setting the multiplier m to the entry being cleared divided by the nonzero pivot in that column and replacing each lower row Rᵢ with Rᵢ − m · R_{p} to zero out entries below the pivot.
```

## Ways to say and write it

```quarry-forms
words: Subtracting a multiple of one row from another clears entries below a pivot without changing the solution set.
sentence: Every matrix reduces to one unique RREF regardless of which valid sequence of row operations you choose.
math:
- Rᵢ ↔ Rⱼ
- Rᵢ ← cRᵢ (c ≠ 0)
- Rᵢ ← Rᵢ + cRⱼ (i ≠ j)
analogy: 'Row operations are legal moves on a balance scale: they change how the equations look while keeping the exact same answer.'
```

## Strategy

```quarry-strategy
title: Reducing an augmented matrix to RREF
steps:
- Work column by column from left to right to place pivots and zero out entries below them.
- 'Avoid creating fractions early: swap a row with a leading 1 into the pivot spot when available.'
- Once in REF, scale every pivot row so each pivot equals 1, then work from the bottom-right pivot upward and leftward to clear entries above every pivot.
- 'Verify the RREF matrix form directly: confirm all zero rows sit at the bottom, each leading entry is 1 and sits strictly right of the pivot above it, and every other entry in each pivot column is 0. Then classify and check solutions: a pivot in the augmented column [0, ..., 0 | c] (c ≠ 0) means no solution; otherwise substitute the single pivot values (or parametric expressions from Lesson 4 when free variables remain) back into the original equations.'
flow:
- ask: Is the current pivot position equal to 0?
  "yes": Swap with a lower row that has a nonzero entry in this column, clear all entries below the new pivot, and move down one row and right one column; if no lower row has a nonzero entry in this column, stay in the same row and move right to the next column to search for a pivot there.
  "no": Use this pivot to eliminate all entries below it, then move down one row and right one column.
- ask: Does the unreduced submatrix from the current row and column onward contain a nonzero entry?
  "yes": In the leftmost column of that submatrix that has a nonzero entry, place a pivot in the current row (swapping from a lower row if needed), eliminate below it, and then advance to the next row and next column.
  "no": Forward elimination to REF is complete; scale each pivot to 1 and clear upward to finish RREF.
```

## Common mistakes

```quarry-counter
- wrong: 'Scale row 2 by 0 to clear it: R₂ ← 0 · R₂.'
  why: Multiplying by 0 is not reversible and erases an equation's constraint.
  right: Only nonzero scalars are legal row scalings; to clear a selected entry in row 2 when row 1 has a nonzero entry in that column, use R₂ ← R₂ + cR₁ (which clears the entire row only if row 2 is a scalar multiple of row 1).
```

## Tips

- Record each row operation beside the arrow (such as R₂ ← R₂ − 2R₁) so sign slips are quick to spot and audit.
- Always apply every row operation across the entire row, including the augmented column.

## Reminders

```quarry-remind
- skill: Vectors and linear combinations
  text: Solving [A | b] finds the scalar weights x that build b as a linear combination of A's columns.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/ladder/write-augmented-matrix
  title: Writing an augmented matrix
  q: Write the augmented matrix for 3x − y = 4 and x + 2y = 6, then swap rows so a leading 1 sits on top.
  steps:
  - do: Record rows [3, −1 | 4] and [1, 2 | 6].
    because: Place x coefficients in column 1, y coefficients in column 2, and constants after the bar.
  - do: Swap R₁ ↔ R₂ to obtain [1, 2 | 6] and [3, −1 | 4].
    because: Swapping rows preserves all solutions and puts a clean pivot 1 in row 1.
  a: Rows [1, 2 | 6] and [3, −1 | 4]
  check: Row 1 is [1, 2 | 6], which starts with a leading 1 and encodes x + 2y = 6; row 2 is [3, −1 | 4], which encodes 3x − y = 4, preserving both original equations.
- id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/ladder/eliminate-2x2-system
  title: Eliminating a 2 × 2 system (2 × 3 augmented matrix)
  q: Reduce [1, 3 | 7] and [2, 5 | 12] to RREF.
  steps:
  - do: R₂ ← R₂ − 2R₁ gives [1, 3 | 7] and [0, −1 | −2], then R₂ ← −R₂ gives [0, 1 | 2].
    because: Eliminate below pivot 1 and scale the second pivot to 1.
  - do: R₁ ← R₁ − 3R₂ gives [1, 0 | 1] and [0, 1 | 2].
    because: Clearing above the second pivot reads x = 1, y = 2.
  a: RREF rows [1, 0 | 1] and [0, 1 | 2] (solution x = 1, y = 2)
  check: The coefficient block is the 2 × 2 identity I₂ (RREF), R₂ ← −(R₂ − 2R₁) gives rhs −(12 − 14) = 2, R₁ ← R₁ − 3R₂ gives rhs 7 − 6 = 1, and substituting (1, 2) gives 1 + 3(2) = 7 and 2(1) + 5(2) = 12.
- id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/ladder/row-swap-for-zero-pivot
  title: Handling a zero in the pivot slot
  q: Solve 2y = 8 and 3x + y = 10 using row reduction.
  steps:
  - do: Write [0, 2 | 8] and [3, 1 | 10], then swap R₁ ↔ R₂ to get [3, 1 | 10] and [0, 2 | 8].
    because: Zero cannot serve as a pivot when a nonzero entry sits below it.
  - do: Scale R₂ ← [[1|2]]R₂ to [0, 1 | 4], then R₁ ← R₁ − R₂ gives [3, 0 | 6], so R₁ ← [[1|3]]R₁ gives [1, 0 | 2].
    because: Dividing row 2 by 2 makes its pivot 1, subtracting that row from row 1 clears the y entry above the second pivot, and dividing row 1 by 3 makes its pivot 1, putting the matrix in RREF and reading off x = 2 and y = 4.
  a: x = 2, y = 4
  check: "2(4) = 8 and 3(2) + 4 = 10."
- id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/ladder/ref-to-rref-back-pass
  title: Completing the backward pass to RREF
  q: Finish reducing the REF matrix [1, 2, 1 | 6], [0, 1, −1 | 1], [0, 0, 1 | 2] to RREF.
  steps:
  - do: R₂ ← R₂ + R₃ gives [0, 1, 0 | 3], and R₁ ← R₁ − R₃ gives [1, 2, 0 | 4].
    because: Clear column 3 above the bottom pivot first.
  - do: R₁ ← R₁ − 2R₂ gives [1, 0, 0 | −2].
    because: Clear column 2 above its pivot to read x = −2, y = 3, z = 2.
  a: RREF rows [1, 0, 0 | −2], [0, 1, 0 | 3], and [0, 0, 1 | 2] (solution x = −2, y = 3, z = 2)
  check: The coefficient block is the 3 × 3 identity I₃ (RREF), the backward operations give rhs entries 1 + 2 = 3 (row 2), 6 − 2 = 4 then 4 − 2(3) = −2 (row 1), and 2 (row 3), and substituting (−2, 3, 2) satisfies −2 + 2(3) + 2 = 6, 3 − 2 = 1, and z = 2.
```

## Flash cards

```quarry-flash
- id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/flash/three-elementary-row-operations
  q: What are the three elementary row operations?
  a: Swap two rows, scale a row by a nonzero scalar, or add a scalar multiple of one row to another row.
- id: linear-algebra/vectors-and-linear-systems/gaussian-elimination-and-rref/flash/rref-uniqueness
  q: Can two different valid sequences of row operations produce two different RREFs for the same matrix?
  a: No; every matrix has one unique reduced row echelon form.
```
