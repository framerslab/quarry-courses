---
id: "883aa2c2-6104-509a-97b4-08814417999c"
slug: vectorization-broadcasting-and-linalg
title: Vectorization, broadcasting, and dot
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/reproducible-arrays-and-tables/vectorization-broadcasting-and-linalg
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: numpy-broadcast
    publisher: NumPy Developers
    title: 'NumPy User Guide: Broadcasting'
    url: https://numpy.org/doc/stable/user/basics.broadcasting.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: numpy-linalg
    publisher: NumPy Developers
    title: 'NumPy Reference: Linear Algebra (numpy.linalg)'
    url: https://numpy.org/doc/stable/reference/routines.linalg.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Vectorization, broadcasting, and dot

## In plain words

**Vectorization** replaces Python element-by-element loops with NumPy **universal functions (ufuncs)** that execute compiled C loops over contiguous memory buffers. **Broadcasting** lets ufuncs combine arrays of different shapes without allocating a tiled copy, while the `@` matrix-multiplication operator runs compiled linear algebra routines for dot products and projections. [src:numpy-broadcast]

In a Python loop, the interpreter executes bytecode and checks dynamic object types on every iteration, whereas a compiled ufunc such as `np.sqrt(x)` or `x * 2 + 1` runs a C loop over the typed array buffer. Axis reductions (`arr.mean(axis=0)` down each column, `arr.sum(axis=1)` across each row) collapse one dimension in a compiled pass. [src:numpy-linalg]

To decide whether two shapes can **broadcast**, align them from the **trailing (rightmost) axis** leftward. Two axes are compatible if they are equal or one of them equals `1`; missing leading axes are treated as `1`. Thus a `(3, 2)` matrix and a `(2,)` column-means vector align as `(3, 2)` and `(1, 2)` and broadcast to `(3, 2)`. [src:numpy-broadcast]

## Picture

```quarry-visual
caption: Broadcasting aligns trailing axes from right to left and stretches dimensions of length 1. [src:numpy-broadcast]
alt: Three-column table titled Left shape, Right shape, Result showing (3, 2) with (2,) giving (3, 2); (3, 2) with (3, 1) giving (3, 2); and (3, 2) with (3,) raising ValueError. [src:numpy-broadcast]
text: Missing leading axes pad with 1 on the left, and two aligned axes are compatible when they are equal or one equals 1. [src:numpy-broadcast]
drawing:
  kind: value_rows
  params:
    headings:
    - Left shape
    - Right shape
    - Result
    rows:
    - - (3, 2)
      - (2,)
      - (3, 2)
    - - (3, 2)
      - (3, 1)
      - (3, 2)
    - - (3, 2)
      - (3,)
      - ValueError
    focus:
    - 1
    - 2
  alt: 'Table with columns Left shape, Right shape, and Result: (3, 2) with (2,) gives (3, 2); (3, 2) with (3, 1) gives (3, 2); (3, 2) with (3,) raises ValueError. [src:numpy-broadcast]'
```

![Table with columns Left shape, Right shape, and Result: (3, 2) with (2,) gives (3, 2); (3, 2) with (3, 1) gives (3, 2); (3, 2) with (3,) raises ValueError.](./assets/diagrams/vectorization-broadcasting-and-linalg-picture-1.svg)

## Why it works

Vectorized ufuncs dispatch element-wise operations directly to compiled loops over typed memory buffers instead of per-element Python bytecode loops. Broadcasting aligns arrays of compatible shapes without manual tiling, and `@` expresses dot products and linear combinations such as `X @ w + b` directly as array expressions. [src:numpy-broadcast] [src:numpy-linalg]

## The rule

Align shapes from the rightmost axis for broadcasting (axes must match or equal 1), use `axis=0` to reduce down columns and `axis=1` across rows, and use `@` for matrix multiplication while reserving `*` for element-wise products. [src:numpy-broadcast] [src:numpy-linalg]

## How to do it

1. Replace explicit Python element loops with ufuncs (`np.log`, `np.exp`, `np.where`) and vectorized arithmetic operators. [src:numpy-broadcast]
2. Check compatibility from the trailing dimension before broadcasting; reshape an existing 1D vector to `(n, 1)` with `v[:, np.newaxis]` when aligning along rows. [src:numpy-broadcast]
3. Pass `axis=0` to reduce down columns and `axis=1` to reduce across rows; add `keepdims=True` during row-wise reductions (`axis=1`) so the `(n, 1)` shape aligns back with the matrix rows (column-wise 1D summaries of shape `(m,)` already align with the trailing axis). [src:numpy-broadcast]
4. Use `A @ B` (or `np.dot`) for matrix-matrix and matrix-vector products, and `np.linalg.solve(A, b)` instead of inverting `A` explicitly when solving linear systems. [src:numpy-linalg]

## Worked example

```quarry-example
- id: python-for-data-science/reproducible-arrays-and-tables/vectorization-broadcasting-and-linalg/center-and-score
  title: Standardize feature columns by broadcasting and compute linear scores
  code: |-
    import numpy as np

    X = np.array([[10, 100], [20, 200], [30, 300]], dtype=np.float64)
    col_mean = X.mean(axis=0)          # shape (2,)
    col_std = X.std(axis=0)            # shape (2,)
    Z = (X - col_mean) / col_std       # broadcasts (3, 2) with (2,)
    weights = np.array([2, 1], dtype=np.float64)
    scores = Z @ weights
    print("means:", col_mean.tolist())
    print("scores:", np.round(scores, 4).tolist())
  stdin: ""
  output: |
    means: [20.0, 200.0]
    scores: [-3.6742, 0.0, 3.6742]
  text: Subtracting `(2,)` from `(3, 2)` broadcasts across all three rows without allocating a tiled mean matrix, and `Z @ weights` computes the matrix-vector dot product across all rows in one `@` expression. [src:numpy-broadcast] [src:numpy-linalg]
```

## Trace

```quarry-trace
caption: Trace shape alignment from the trailing axis under NumPy broadcasting [src:numpy-broadcast]
columns:
- Left shape
- Right shape
- Aligned result
rows:
- cells:
  - '`(3, 2)`'
  - '`(2,)`'
  - '`(3, 2)` (valid)'
  text: Right shape pads on the left to `(1, 2)`, matching trailing axis 2 and stretching 1 to 3. [src:numpy-broadcast]
- cells:
  - '`(3, 2)`'
  - '`(3, 1)`'
  - '`(3, 2)` (valid)'
  text: Trailing axis 1 stretches across both columns; use `row_sum[:, None]` or `keepdims=True`. [src:numpy-broadcast]
- cells:
  - '`(3, 2)`'
  - '`(3,)`'
  - '`ValueError`'
  text: Right shape aligns as `(1, 3)`, which clashes with trailing axis `2` (`2 != 3`). [src:numpy-broadcast]
- cells:
  - '`(4, 1, 5)`'
  - '`(3, 5)`'
  - '`(4, 3, 5)` (valid)'
  text: Pads to `(1, 3, 5)`; axes `(4,1)`, `(1,3)`, and `(5,5)` are all compatible. [src:numpy-broadcast]
```

## The trap

Writing `X - X.mean(axis=1)` on a `(3, 2)` array raises `ValueError: operands could not be broadcast together with shapes (3,2) (3,)`. On a square `(3, 3)` array, it runs without raising an error and broadcasts the 1D row means across columns instead of rows. Pass `keepdims=True` (`X - X.mean(axis=1, keepdims=True)`) so row summaries keep shape `(3, 1)`. Also distinguish `*` (element-wise multiply) from `@` (matrix multiply). [src:numpy-broadcast]

## Quick checks

```quarry-quick
- id: python-for-data-science/reproducible-arrays-and-tables/vectorization-broadcasting-and-linalg/qc-broadcast-shape
  q: Can NumPy broadcast an array of shape `(5, 4)` with an array of shape `(5,)` directly?
  a: No; trailing axes `4` and `5` disagree, so NumPy raises `ValueError`. Reshape the `(5,)` array to `(5, 1)` first.
  why: 'Broadcasting aligns from the rightmost axis: `(5,)` pads on the left to `(1, 5)`, which conflicts with trailing dimension `4`.'
  cite: numpy-broadcast
- id: python-for-data-science/reproducible-arrays-and-tables/vectorization-broadcasting-and-linalg/qc-square-keepdims
  q: Why is `M - M.mean(axis=1)` especially risky when `M` is a square `(4, 4)` matrix?
  a: Because `(4,)` broadcasts across columns instead of rows, silently subtracting row means from the wrong axis without raising an error.
  why: Using `M.mean(axis=1, keepdims=True)` on a 2D array of shape `(n, m)` produces shape `(n, 1)`, so broadcasting subtracts each row's mean across that row's columns.
  cite: numpy-broadcast
- id: python-for-data-science/reproducible-arrays-and-tables/vectorization-broadcasting-and-linalg/qc-star-vs-at
  q: For two `(2, 2)` NumPy arrays `A` and `B`, how does `A * B` differ from `A @ B`?
  a: '`A * B` multiplies corresponding entries element by element, whereas `A @ B` performs standard matrix multiplication.'
  why: NumPy treats `*` as an element-wise ufunc and `@` as matrix multiplication (dot products of rows by columns).
  cite: numpy-linalg
```
