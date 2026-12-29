---
id: "874c591f-2e09-5cde-9f99-999f970a6101"
slug: gram-schmidt-and-qr-factorization
title: Gram-Schmidt and QR factorization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Gram-Schmidt and QR factorization

## In plain words

Imagine splitting an aircraft's wind vector into a tailwind along the flight path and a crosswind at right angles to it: subtracting the tailwind component leaves only the perpendicular crosswind. Extending that idea to vectors in ℝⁿ gives an **orthonormal basis** {q₁, ..., qₙ} of unit vectors meeting at exact right angles (Q^{T}Q = I), turning projections into P = QQ^{T} and square inverses into Q⁻¹ = Q^{T}. The **Gram-Schmidt process** converts any independent columns {a₁, ..., aₙ} into orthonormal {q₁, ..., qₙ} by subtracting each vector's components along prior directions and scaling the perpendicular remainder to unit length, yielding **QR factorization** A = QR with upper-triangular R = Q^{T}A.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Normalize a₁
    - q₁ = A₁ / ||A₁||
  - - Strip q₁ part
    - A₂=a₂−(q₁·a₂)q₁
  - - Normalize A₂
    - q₂ = A₂ / ||A₂||
  - - Assemble QR
    - R = Q^T A
caption: Gram-Schmidt removes prior projections, normalizes to Q, and reads R = Q^{T}A.
```

![A calculation drawn in stages](./assets/diagrams/gram-schmidt-and-qr-factorization-picture-1.svg)

## Why it works

Orthonormal columns satisfy Q^{T}Q = I (giving Q⁻¹ = Q^{T} when Q is square) and preserve Euclidean lengths in exact arithmetic (||Qx|| = ||x||); for full-column-rank least squares via A = QR, they replace the normal equations with the triangular solve Rx̂ = Q^{T}b without forming A^{T}A. In floating-point arithmetic, classical Gram-Schmidt can lose orthogonality, so numerical libraries use modified Gram-Schmidt or Householder QR to drive least squares and eigenvalue algorithms.

## The rule

Columns q₁, ..., qₙ of Q are orthonormal iff Q^{T}Q = Iₙ. When Q is square (an orthogonal matrix), Q⁻¹ = Q^{T}, ||Qx|| = ||x||, and (Qx) · (Qy) = x · y. Given linearly independent input columns a₁, ..., aₙ, set A₁ = a₁ ≠ 0, q₁ = A₁ / ||A₁||, and for each k ≥ 2 set A_{k} = a_{k} − ∑_{j=1}^{k−1} (qⱼ^{T}a_{k})qⱼ and q_{k} = A_{k} / ||A_{k}||. Every orthogonal remainder A_{k} is guaranteed to be nonzero: if A_{k} = 0, then a_{k} would equal the linear combination ∑_{j=1}^{k−1} (qⱼ^{T}a_{k})qⱼ of q₁, ..., q_{k−1} and therefore lie in span{a₁, ..., a_{k−1}} (since span{q₁, ..., q_{k−1}} = span{a₁, ..., a_{k−1}}), contradicting linear independence. Writing each a_{k} in terms of q₁, ..., q_{k} yields the thin factorization A = QR where R = Q^{T}A is square, invertible, and upper triangular with positive diagonal entries r_{kk} = ||A_{k}|| > 0.

## How to do it

1. Set A₁ = a₁ and normalize q₁ = A₁ / ||A₁||.
2. For step k = 2, 3, ..., subtract from a_{k} its projection onto each already-found qⱼ: A_{k} = a_{k} − (q₁ · a_{k})q₁ − ... − (q_{k−1} · a_{k})q_{k−1}.
3. Check that A_{k} dots to 0 with every earlier qⱼ before normalizing q_{k} = A_{k} / ||A_{k}||.
4. Assemble Q = [q₁ ... qₙ] and compute upper-triangular R = Q^{T}A (whose entries above and on the diagonal are rᵢⱼ = qᵢ · aⱼ, with 0 below).
5. Verify Q^{T}Q = I and QR = A.

## Table

```quarry-table
head:
- Operation
- General basis A
- Orthonormal basis Q (Q^{T}Q = I)
rows:
- - Coordinates of v in span
  - Solve Ax = v
  - x = Q^{T}v (dot products only)
- - Projection matrix P
  - A(A^{T}A)⁻¹A^{T}
  - QQ^{T}
- - Square inverse
  - Gauss-Jordan or LU
  - Q⁻¹ = Q^{T} (free transpose)
- - Least squares Ax ≈ b
  - Solve A^{T}Ax̂ = A^{T}b
  - Solve Rx̂ = Q^{T}b (via A = QR)
```

## Worked example

```quarry-example
id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/example
title: Computing the A = QR factorization of a 3 × 3 matrix
q: Apply Gram-Schmidt to A = [1, 1, 2; 0, 2, 1; 1, 1, 0] to find Q and upper-triangular R with A = QR.
steps:
- do: 'Column 1: A₁ = ⟨1, 0, 1⟩ has ||A₁|| = √{2}, so q₁ = [[1|√{2}]] ⟨1, 0, 1⟩ and r₁₁ = √{2}.'
  because: Dividing the nonzero column A₁ by its length ||A₁|| = √{2} preserves its direction while scaling its norm to 1, and r₁₁ = ||A₁|| records the scale factor so r₁₁q₁ = A₁.
- do: 'Column 2: r₁₂ = q₁ · ⟨1, 2, 1⟩ = [[2|√{2}]] = √{2}; subtract r₁₂q₁ = ⟨1, 0, 1⟩ from a₂ to get A₂ = ⟨0, 2, 0⟩ with r₂₂ = ||A₂|| = 2 and q₂ = ⟨0, 1, 0⟩.'
  because: Because q₁ has unit length, the dot product r₁₂ = q₁ · a₂ isolates the component of a₂ along q₁; subtracting r₁₂q₁ leaves A₂ perpendicular to q₁.
- do: 'Column 3: r₁₃ = q₁ · ⟨2, 1, 0⟩ = √{2} and r₂₃ = q₂ · ⟨2, 1, 0⟩ = 1; subtract ⟨1, 0, 1⟩ + ⟨0, 1, 0⟩ from a₃ to get A₃ = ⟨1, 0, −1⟩ with r₃₃ = √{2} and q₃ = [[1|√{2}]] ⟨1, 0, −1⟩.'
  because: Because q₁ and q₂ are unit vectors orthogonal to each other, r₁₃ = q₁ · a₃ and r₂₃ = q₂ · a₃ isolate the components of a₃ along q₁ and q₂; subtracting both projections leaves A₃ orthogonal to both q₁ and q₂.
- do: Assemble Q = [ [[1|√{2}]], 0, [[1|√{2}]]; 0, 1, 0; [[1|√{2}]], 0, −[[1|√{2}]] ] and R = [√{2}, √{2}, √{2}; 0, 2, 1; 0, 0, √{2}].
  because: Each column of R holds the coefficients reconstructing a_{k} from q₁, ..., q_{k}.
a: Q has columns [[1|√{2}]]⟨1, 0, 1⟩, ⟨0, 1, 0⟩, [[1|√{2}]]⟨1, 0, −1⟩; R = [√{2}, √{2}, √{2}; 0, 2, 1; 0, 0, √{2}]
check: Q^{T}Q = I₃, and QR = [1, 1, 2; 0, 2, 1; 1, 1, 0] = A (matching columns ⟨1, 0, 1⟩, ⟨1, 2, 1⟩, and ⟨2, 1, 0⟩).
```

## The trap

Forgetting to normalize qⱼ before using the simplified formula (qⱼ · a_{k})qⱼ. If you use unnormalized orthogonal vectors Aⱼ instead of unit vectors qⱼ, you must divide by Aⱼ · Aⱼ: [[Aⱼ · a_{k}|Aⱼ · Aⱼ]] Aⱼ.

## Other ways to see it

```quarry-ways
- label: As stripping away shadow components
  text: At each step, (qⱼ · a_{k})qⱼ is the shadow of a_{k} along qⱼ. Subtracting every shadow leaves only the genuinely new perpendicular component A_{k}.
- label: As rigid length-preserving motion
  text: Because ||Qx||² = x^{T}Q^{T}Qx = x^{T}x = ||x||², orthogonal matrices never stretch or shrink vectors, making them numerically stable building blocks.
- label: As triangular book-keeping A = QR
  text: Because each a_{k} is a linear combination of only q₁, ..., q_{k} (never later q's), the coefficient matrix R = Q^{T}A is automatically upper triangular.
```

## Ways to say and write it

```quarry-forms
words: Given linearly independent columns, subtract every projection along earlier orthonormal vectors, then divide each nonzero perpendicular remainder by its length.
sentence: For full-column-rank A, thin QR factorization A = QR replaces the normal matrix A^{T}A with a single upper-triangular solve Rx̂ = Q^{T}b.
math:
- Q^{T}Q = I
- A_{k} = a_{k} − ∑_{j=1}^{k−1} (qⱼ^{T}a_{k})qⱼ
- A = QR with R = Q^{T}A
analogy: 'Squaring up a carpenter''s frame on a workbench: lock the first edge along a fixed reference line, remove any lean of the second board along that edge until a try square sits flush at 90 degrees, and mark each perpendicular axis with a 1-unit ruler so coordinates along different axes never mix.'
```

## Strategy

```quarry-strategy
title: Running Gram-Schmidt to produce A = QR
steps:
- 'Start with an empty orthonormal list and process each column a_{k} in order (starting at k = 1): subtract projections onto all orthonormal vectors qⱼ retained so far to get the remainder A_{k} (for k = 1, the empty sum leaves A₁ = a₁).'
- 'Check whether A_{k} = 0: if A_{k} ≠ 0, record its norm ||A_{k}|| and append the unit vector q = A_{k} / ||A_{k}||; when A has full column rank, every column gives A_{k} ≠ 0 with r_{jk} = qⱼ · a_{k} and r_{kk} = ||A_{k}||.'
- Check orthogonality qᵢ · qⱼ = 0 for all i ≠ j and unit length qᵢ · qᵢ = 1 at every step to detect arithmetic or rounding drift early before continuing.
- Verify QR = A at the end (or that the retained q vectors form an orthonormal basis of C(A) when dependent columns were dropped).
flow:
- ask: Did the remainder A_{k} turn out to be the zero vector (including a₁ = 0 on column 1)?
  "yes": a_{k} is zero or linearly dependent on earlier columns; drop it without adding a new q vector, and continue subtracting projections only onto the orthonormal vectors retained so far when building a basis of C(A).
  "no": Normalize A_{k} / ||A_{k}||, append it to the orthonormal list, and continue to the next column.
```

## Common mistakes

```quarry-counter
- wrong: A₂ = a₂ − (a₁ · a₂)a₁ when ||a₁|| ≠ 1.
  why: Skipping the denominator a₁ · a₁ scales the subtracted projection by ||a₁||² instead of 1.
  right: Either divide by a₁ · a₁ (using [[a₁ · a₂|a₁ · a₁]] a₁) or normalize q₁ = a₁ / ||a₁|| first.
```

## Tips

- To avoid messy square roots during hand calculations, build orthogonal A₁, A₂, A₃ first using [[Aⱼ · a_{k}|Aⱼ · Aⱼ]] Aⱼ, and normalize all vectors once at the very end.
- For a real m × n matrix Q with orthonormal columns (including rectangular Q with m > n), Q^{T}Q = Iₙ, whereas QQ^{T} is the orthogonal projector P onto C(Q) (and equals I_{m} only when m = n).

## Reminders

```quarry-remind
- skill: Orthogonal subspaces and projections
  text: Each Gram-Schmidt step subtracts the orthogonal projection of a_{k} onto the subspace already built.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/ladder/verify-orthogonal-matrix-and-inverse
  title: Checking an orthogonal matrix and its inverse
  q: Verify Q = [[1|5]] [3, −4; 4, 3] is orthogonal and write Q⁻¹.
  steps:
  - do: 'Check column lengths: ([[3|5]])² + ([[4|5]])² = 1 and (−[[4|5]])² + ([[3|5]])² = 1; check dot product: ([[3|5]])(−[[4|5]]) + ([[4|5]])([[3|5]]) = 0.'
    because: Unit-length perpendicular columns confirm Q^{T}Q = I₂.
  - do: Write Q⁻¹ = Q^{T} = [[1|5]] [3, 4; −4, 3].
    because: For any square orthogonal matrix, the inverse equals the transpose.
  a: Q is orthogonal and Q⁻¹ = [[1|5]] [3, 4; −4, 3]
  check: Q^{T}Q = [[1|25]] [25, 0; 0, 25] = I₂.
- id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/ladder/coordinates-in-orthonormal-basis
  title: Finding coordinates in an orthonormal basis
  q: Write v = ⟨7, 1⟩ as c₁q₁ + c₂q₂ for the orthonormal basis q₁ = ⟨[[3|5]], [[4|5]]⟩, q₂ = ⟨−[[4|5]], [[3|5]]⟩.
  steps:
  - do: Compute c₁ = q₁ · v = [[3|5]](7) + [[4|5]](1) = [[25|5]] = 5.
    because: Orthonormal coordinates come directly from dot products without solving a linear system.
  - do: Compute c₂ = q₂ · v = −[[4|5]](7) + [[3|5]](1) = −[[25|5]] = −5, so v = 5q₁ − 5q₂.
    because: Because q₂ · q₁ = 0 and q₂ · q₂ = 1, dotting v = c₁q₁ + c₂q₂ with q₂ cancels the q₁ term and isolates c₂.
  a: v = 5q₁ − 5q₂ (coordinates ⟨5, −5⟩)
  check: "5⟨[[3|5]], [[4|5]]⟩ − 5⟨−[[4|5]], [[3|5]]⟩ = ⟨3 + 4, 4 − 3⟩ = ⟨7, 1⟩, and ||v||² = 50 = 5² + (−5)²."
- id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/ladder/two-vector-gram-schmidt-2d
  title: Gram-Schmidt on two vectors in ℝ²
  q: Orthonormalize a₁ = ⟨3, 4⟩ and a₂ = ⟨5, 0⟩.
  steps:
  - do: '||a₁|| = 5, so q₁ = ⟨[[3|5]], [[4|5]]⟩.'
    because: Dividing a₁ = ⟨3, 4⟩ by its length √{3² + 4²} = 5 preserves its direction while scaling its length to 1.
  - do: q₁ · a₂ = 3, so A₂ = ⟨5, 0⟩ − 3⟨[[3|5]], [[4|5]]⟩ = ⟨[[16|5]], −[[12|5]]⟩ with ||A₂|| = [[20|5]] = 4, giving q₂ = ⟨[[4|5]], −[[3|5]]⟩.
    because: Subtracting the q₁ projection leaves a residual vector A₂ perpendicular to q₁, and dividing by its norm 4 scales it to unit length.
  a: q₁ = ⟨[[3|5]], [[4|5]]⟩ and q₂ = ⟨[[4|5]], −[[3|5]]⟩
  check: q₁ · q₂ = [[12|25]] − [[12|25]] = 0 and ||q₁|| = ||q₂|| = 1 verify orthonormality; reconstructing a₁ = 5q₁ = ⟨3, 4⟩ and a₂ = 3q₁ + 4q₂ = ⟨5, 0⟩ with positive normalization factors 5 and 4 confirms the Gram-Schmidt span and orientation.
- id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/ladder/qr-simplifies-normal-equations
  title: Simplifying normal equations with A = QR
  q: For full-column-rank A with thin QR factorization A = QR (orthonormal columns Q and square invertible upper-triangular R), show how substituting A = QR turns A^{T}Ax̂ = A^{T}b into Rx̂ = Q^{T}b.
  steps:
  - do: 'Substitute the thin factorization A = QR: (QR)^{T}(QR)x̂ = (QR)^{T}b becomes R^{T}(Q^{T}Q)Rx̂ = R^{T}Q^{T}b.'
    because: Use (QR)^{T} = R^{T}Q^{T}.
  - do: Replace Q^{T}Q = Iₙ to get R^{T}Rx̂ = R^{T}Q^{T}b; because A has full column rank, the thin factor R is square and invertible, so multiplying by (R^{T})⁻¹ gives Rx̂ = Q^{T}b.
    because: Full column rank forces every diagonal entry of thin R to be nonzero (and positive under this lesson's Gram-Schmidt convention), making R and R^{T} square and invertible.
  a: Rx̂ = Q^{T}b, solved directly by back-substitution
  check: Substitute Rx̂ = Q^{T}b into R^{T}(Rx̂) = R^{T}(Q^{T}b) to recover R^{T}Rx̂ = R^{T}Q^{T}b = A^{T}b; since R^{T} is invertible, the two systems are algebraically equivalent.
```

## Flash cards

```quarry-flash
- id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/flash/inverse-of-square-orthogonal-matrix
  q: What is the inverse of a square orthogonal matrix Q?
  a: Its transpose Q^{T}, because Q^{T}Q = QQ^{T} = I.
- id: linear-algebra/orthogonality-and-least-squares/gram-schmidt-and-qr-factorization/flash/qr-least-squares-equation
  q: When A has full column rank with thin QR factorization A = QR (orthonormal Q and square invertible R), what triangular system gives the unique least-squares solution x̂?
  a: Rx̂ = Q^{T}b, solved by back-substitution.
```
