---
id: d8fea088-a4d9-5ce3-a017-3fc816ceaaf8
slug: numpy-ndarrays-dtypes-and-views
title: NumPy arrays, dtypes, and views
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/reproducible-arrays-and-tables/numpy-ndarrays-dtypes-and-views
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: numpy-basics
    publisher: NumPy Developers
    title: 'NumPy User Guide: Array Creation and Data Types'
    url: https://numpy.org/doc/stable/user/basics.types.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: numpy-indexing
    publisher: NumPy Developers
    title: 'NumPy User Guide: Indexing on ndarrays'
    url: https://numpy.org/doc/stable/user/basics.indexing.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: numpy-copies
    publisher: NumPy Developers
    title: 'NumPy User Guide: Copies and Views'
    url: https://numpy.org/doc/stable/user/basics.copies.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# NumPy arrays, dtypes, and views

## In plain words

A **NumPy `ndarray`** is a grid of values that all share one fixed-width binary data type (`dtype`), laid out in a contiguous block of memory. Unlike a Python list of object pointers, fixed-width storage lets NumPy compute an element's memory offset directly from its shape and strides and slice sub-arrays without copying bytes. [src:numpy-basics]

Every `ndarray` carries four core attributes: `shape` (lengths along each axis, such as `(2, 3)`), `ndim` (number of axes), `size` (total elements), and `dtype` (`int64`, `float64`, `bool`, and fixed-size integer types like `int32` or `uint8`). Basic slicing (`arr[0, 1:3]`) returns a **view** pointing into the same memory buffer, whereas **boolean mask indexing** (`arr[arr > 25]`) and fancy integer-array indexing (`arr[ [0, 1] ]`) allocate a **copy**. [src:numpy-indexing]

Because views share memory, writing to a slice mutates the parent array in place, similar to mutating an aliased Python list through a second name. Call `.copy()` explicitly whenever you need an independent array, and inspect `sub.base is arr` (or `np.shares_memory(sub, arr)`) to check whether an array shares memory with another buffer. [src:numpy-copies]

## Picture

```quarry-visual
caption: A C-contiguous 2x3 int64 ndarray stores six 8-byte integers in row-major order. [src:numpy-basics]
alt: A labeled 2 by 3 integer matrix titled 2x3 int64 ndarray with column headers col 0, col 1, col 2 and rows [10, 20, 30] and [40, 50, 60]. [src:numpy-basics]
text: In a C-contiguous int64 array, every cell holds an 8-byte integer in contiguous memory, so indexing row r and column c computes a direct byte offset from the shape and strides. [src:numpy-basics]
drawing:
  kind: matrix_grid
  params:
    heading: "2x3 int64 ndarray"
    labels:
    - col 0
    - col 1
    - col 2
    rows:
    - - 10
      - 20
      - 30
    - - 40
      - 50
      - 60
    augmented: false
  alt: A 2 by 3 matrix grid labeled 2x3 int64 ndarray with columns col 0, col 1, col 2 and values 10, 20, 30 on row 1 and 40, 50, 60 on row 2. [src:numpy-basics]
```

![A 2 by 3 matrix grid labeled 2x3 int64 ndarray with columns col 0, col 1, col 2 and values 10, 20, 30 on row 1 and 40, 50, 60 on row 2.](./assets/diagrams/numpy-ndarrays-dtypes-and-views-picture-1.svg)

## Why it works

Fixed-width binary storage places homogeneous elements in a typed memory buffer indexed by shape and strides rather than per-element Python object pointers. [src:numpy-basics] Distinguishing indexing operations that return views from those that return copies tells you whether writing to a selection also modifies the parent array. [src:numpy-copies]

## The rule

Check `.shape` and `.dtype` after creating arrays, remember that basic slices return memory-sharing views while boolean masks and fancy indexing return copies, and call `.copy()` whenever you plan to mutate a slice independently. [src:numpy-indexing] [src:numpy-copies]

## How to do it

1. Create typed arrays with `np.array(..., dtype=np.float64)` or constructors such as `np.zeros`, `np.arange`, and `np.linspace`. [src:numpy-basics]
2. Inspect `arr.shape`, `arr.ndim`, `arr.dtype`, and `arr.nbytes` to verify layout and memory footprint.
3. Select rectangular sub-arrays with `arr[row_slice, col_slice]`, keeping in mind the result is a view sharing memory with `arr`. [src:numpy-indexing]
4. Filter elements by condition using boolean masks (`arr[(arr >= 20) & (arr <= 50)]`), using `&`, `|`, and `~` with parentheses instead of `and`/`or`/`not`. [src:numpy-indexing]
5. Append `.copy()` before mutating a slice whenever the parent array must remain unchanged. [src:numpy-copies]

## Worked example

```quarry-example
- id: python-for-data-science/reproducible-arrays-and-tables/numpy-ndarrays-dtypes-and-views/view-copy-and-mask
  title: Observe view aliasing vs boolean mask copies in NumPy
  code: |-
    import numpy as np

    grid = np.array([ [10, 20, 30], [40, 50, 60] ], dtype=np.int64)
    view = grid[0, 1:]          # basic slice -> view
    view[0] = 99                # mutates grid[0, 1] too

    high = grid[grid >= 40]     # boolean mask -> copy
    high[0] = 0                 # does not change grid

    print("grid[0]:", grid[0].tolist())
    print("grid[1]:", grid[1].tolist())
    print("view_shares:", view.base is grid, "mask_shares:", high.base is grid)
  stdin: ""
  output: |
    grid[0]: [10, 99, 30]
    grid[1]: [40, 50, 60]
    view_shares: True mask_shares: False
  text: Assigning `view[0] = 99` updates `grid[0, 1]` because basic slicing shares memory (`view.base is grid`). After that update, `grid[grid >= 40]` copies `[99, 40, 50, 60]` into `high`, so assigning `high[0] = 0` leaves `grid[0, 1]` equal to `99` (and the rest of `grid` untouched) because boolean indexing allocates an independent 1D copy. [src:numpy-copies]
```

## Trace

```quarry-trace
caption: Trace view vs copy behavior on `grid = np.array([ [10, 20, 30], [40, 50, 60] ], dtype=np.int64)` (shape `(2, 3)`) [src:numpy-indexing]
columns:
- Expression
- Result shape
- Memory behavior
rows:
- cells:
  - '`grid[0, 1:]`'
  - '`(2,)`'
  - View (shares memory with `grid`)
  text: For this 2x3 `grid`, `grid[0, 1:]` has shape `(2,)` and shares memory with `grid` by adjusting start offset and strides; its `.base` points to the array that owns the buffer (here `grid`, or an earlier base array if `grid` were itself a view). [src:numpy-indexing]
- cells:
  - '`grid[0, 1:].copy()`'
  - '`(2,)`'
  - Copy (`base is None`)
  text: Explicit `.copy()` allocates an independent buffer, so writes to the copy modify only the copy and leave `grid` unchanged. [src:numpy-copies]
- cells:
  - '`grid[grid >= 40]`'
  - '`(3,)` (1D)'
  - Copy (`base is None`)
  text: Boolean mask selection gathers the 3 entries matching `>= 40` (`40`, `50`, `60`) into a new 1D array that owns its memory buffer. [src:numpy-indexing]
- cells:
  - '`grid.astype(np.float64)`'
  - '`(2, 3)`'
  - Copy with new `dtype`
  text: '`astype` allocates a new array by default (`copy=True`) with the requested dtype. [src:numpy-basics]'
```

## The trap

Two NumPy pitfalls catch beginners constantly: first, mutating an `int64` array by assigning `arr[0] = 3.9` silently truncates `3.9` to `3` instead of upgrading the array to float; second, writing `arr > 10 and arr < 50` raises `ValueError: The truth value of an array with more than one element is ambiguous`. Always use element-wise `&`, `|`, `~` with parentheses around each comparison: `(arr > 10) & (arr < 50)`. [src:numpy-indexing]

## Quick checks

```quarry-quick
- id: python-for-data-science/reproducible-arrays-and-tables/numpy-ndarrays-dtypes-and-views/qc-slice-aliasing
  q: Given `a = np.array([1, 2, 3, 4])`, `b = a[1:3]`, and `b[0] = 99`, what is `a.tolist()`?
  a: '`[1, 99, 3, 4]`.'
  why: Basic slicing returns a view into `a`'s memory buffer, so writing to `b[0]` modifies `a[1]` directly.
  cite: numpy-copies
- id: python-for-data-science/reproducible-arrays-and-tables/numpy-ndarrays-dtypes-and-views/qc-int-truncation
  q: If `scores = np.array([10, 20, 30], dtype=np.int64)` and you run `scores[0] = 12.8`, what value is stored in `scores[0]`?
  a: '`12` (the fractional `.8` is silently truncated).'
  why: A NumPy ndarray has a fixed dtype; assigning a float into an integer array casts and truncates the value to fit `int64`.
  cite: numpy-basics
- id: python-for-data-science/reproducible-arrays-and-tables/numpy-ndarrays-dtypes-and-views/qc-boolean-operators
  q: Why does `(x > 0) & (x < 10)` work on a multi-element NumPy array while `x > 0 and x < 10` fails?
  a: Python's `and` expects a single truth value, whereas `&` applies element-wise logical AND across every entry of two boolean arrays.
  why: Parentheses are required around each comparison because `&` binds tighter than `>` and `<` in Python operator precedence.
  cite: numpy-indexing
```
