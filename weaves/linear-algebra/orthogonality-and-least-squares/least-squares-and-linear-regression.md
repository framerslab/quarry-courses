---
id: "8f8a6926-52e3-54db-99fa-7ff597f69274"
slug: least-squares-and-linear-regression
title: Least squares and normal equations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Least squares and normal equations

## In plain words

Picture attaching identical ideal vertical springs from every scattered data point to a straight line, each exerting zero force when the line passes through the point and pulling or pushing proportionally to the signed vertical gap: the height of the line at each input is the fitted value, the vertical gap between data and line is the residual, and because each spring stores energy proportional to the square of its stretch, the line settles where the sum of squared residuals is minimized. In linear algebra, when an overdetermined system Ax = b has more equations than unknowns and no exact solution, the **least-squares** solution x̂ produces fitted values Ax̂ and residuals e = b − Ax̂ that minimize the sum of squared errors ||b − Ax||². Geometrically, Ax̂ is the orthogonal projection of b onto C(A), so x̂ solves the **normal equations** A^{T}Ax̂ = A^{T}b. Applied to data pairs (tᵢ, yᵢ), this matrix equation produces **linear regression** best-fit lines and curves.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Least-squares line y = 0.5 + 1.5t
    data:
      values:
      - t: 0
        fitted: 0.5
        observed: 0
      - t: 1
        fitted: 2
        observed: 3
      - t: 2
        fitted: 3.5
        observed: 3
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: t
        "y":
          field: fitted
          type: quantitative
          title: "y"
    - mark:
        type: point
        filled: true
        size: 70
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: observed
          type: quantitative
caption: The best-fit line y = 0.5 + 1.5t minimizes vertical squared errors to (0, 0), (1, 3), and (2, 3).
```

![Least-squares line y = 0.5 + 1.5t. y by t. 0.5 at 0, 2 at 1 and 3.5 at 2. 0 at 0, 3 at 1 and 3 at 2.](./assets/diagrams/least-squares-and-linear-regression-picture-1.svg)

## Why it works

Many experiments and data sets collect more observations than model parameters, and noisy measurements often place b outside C(A), making Ax = b inconsistent. Least squares always gives a unique best-fit projection p = Ax̂, and when A has linearly independent columns it also gives a unique parameter vector x̂, directly linking orthogonal projections to regression and machine learning.

## The rule

For an m × n matrix A with linearly independent columns and target vector b ∈ ℝ^{m}: the unique minimizer x̂ of E(x) = ||b − Ax||² = ∑_{i=1}^{m} (bᵢ − (Ax)ᵢ)² satisfies the normal equations A^{T}Ax̂ = A^{T}b (equivalently Rx̂ = Q^{T}b for the reduced thin QR factorization A = QR with square invertible R; for a full QR factorization, where Q is m × m orthogonal and R is m × n with an upper-triangular n × n leading block above m − n zero rows, use the first n rows of R and the first n entries of Q^{T}b). The fitted values are p = Ax̂, the residual vector e = b − p satisfies A^{T}e = 0, and the minimum sum of squared errors is SSE = ||e||². To fit a line y = C + Dt to points (t₁, y₁), ..., (t_{m}, y_{m}), set A = [1, t₁; ...; 1, t_{m}], x = ⟨C, D⟩, and b = ⟨y₁, ..., y_{m}⟩.

## How to do it

1. Write the ideal model equation at every data point to form design matrix A, parameter vector x, and data vector b.
2. Compute the normal matrix A^{T}A and right-hand side A^{T}b, or factor A = QR (thin QR) for better numerical accuracy.
3. Solve the normal equations A^{T}Ax̂ = A^{T}b for x̂ (or, on the QR path, solve the upper-triangular system Rx̂ = Q^{T}b by back-substitution).
4. Compute fitted values p = Ax̂ and residuals e = b − p.
5. Verify A^{T}e = 0 (for a line fit, residuals sum to 0 and t · e = 0) and report SSE = ||e||².

## Table

```quarry-table
head:
- Regression model
- Columns of design matrix A
- Unknowns x̂
rows:
- - Constant y = C
  - '[1]'
  - ⟨C⟩ (sample mean of y)
- - Straight line y = C + Dt
  - '[1, t]'
  - ⟨C, D⟩ (intercept and slope)
- - Parabola y = C + Dt + Et²
  - '[1, t, t²]'
  - ⟨C, D, E⟩ (linear in parameters)
```

## Worked example

```quarry-example
id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/example
title: Fitting the best-fit line to three points
q: Find the least-squares line y = C + Dt fitting (0, 0), (1, 3), and (2, 3), along with the residuals and SSE.
steps:
- do: Form the overdetermined system Ax = b with A = [1, 0; 1, 1; 1, 2], x = ⟨C, D⟩, and b = ⟨0, 3, 3⟩.
  because: Plug each (tᵢ, yᵢ) into C + Dtᵢ = yᵢ.
- do: Compute A^{T}A = [3, 3; 3, 5] and A^{T}b = ⟨0 + 3 + 3, 0(0) + 1(3) + 2(3)⟩ = ⟨6, 9⟩.
  because: The least-squares residual e = b − Ax̂ must be orthogonal to every column of A, so A^{T}(b − Ax̂) = 0, which rearranges to the normal equations A^{T}Ax̂ = A^{T}b.
- do: 'Solve [3, 3; 3, 5] ⟨C, D⟩ = ⟨6, 9⟩: subtract row 1 from row 2 to get 2D = 3 ⇒ D = [[3|2]] = 1.5, then 3C + [[9|2]] = 6 ⇒ 3C = [[3|2]] ⇒ C = [[1|2]] = 0.5.'
  because: Both equations share coefficient 3 on C, so subtracting row 1 from row 2 cancels C and leaves 2D = 3; substituting D = [[3|2]] back into 3C + 3D = 6 then isolates C.
- do: Evaluate fitted values p = ⟨0.5, 2, 3.5⟩, residuals e = b − p = ⟨−0.5, 1, −0.5⟩, and SSE = (−0.5)² + 1² + (−0.5)² = 1.5.
  because: Each residual eᵢ measures the vertical gap between observed yᵢ and the fitted line; squaring and summing them evaluates the least-squares objective E(x̂) = ||b − Ax̂||² = SSE at the fitted coefficients.
a: y = 0.5 + 1.5t, residuals e = ⟨−0.5, 1, −0.5⟩, SSE = 1.5
check: ∑ eᵢ = −0.5 + 1 − 0.5 = 0 and t · e = 0(−0.5) + 1(1) + 2(−0.5) = 0 confirm A^{T}e = 0, and the squared residuals sum to (−0.5)² + 1² + (−0.5)² = 0.25 + 1 + 0.25 = 1.5 = SSE.
```

## The trap

Trying to solve an inconsistent system Ax = b by ordinary row reduction on [A | b]: elementary row operations preserve exact solutions, but nonorthogonal row operations generally change the Euclidean residual norm ||b − Ax||² and can change C(A), spoiling the least-squares fit.

## Other ways to see it

```quarry-ways
- label: As orthogonal projection in ℝ^{m}
  text: Viewed in ℝ^{m} (one axis per data point), fitting a line finds the point p closest to b in the span of ⟨1, ..., 1⟩ and ⟨t₁, ..., t_{m}⟩; this span is a 2D plane when at least two input values tᵢ differ, and a 1D line when all tᵢ are equal.
- label: As adjusting slope and intercept
  text: For the data points (0, 0), (1, 3), and (2, 3), the unique least-squares line y = 1.5x + 0.5 achieves SSE = 1.5; any change in slope or intercept, such as tilting and shifting to y = x + 1 (dashed, SSE = 2), strictly increases the sum of squared vertical residuals.
  visual:
    kind: graph
    params:
      fn: line
      m: 1.5
      c: 0.5
      xr:
      - -0.5
      - 2.5
      yr:
      - -0.5
      - 4
      compare:
        fn: line
        m: 1
        c: 1
      points:
      - - 0
        - 0
        - (0, 0)
      - - 1
        - 3
        - (1, 3)
      - - 2
        - 3
        - (2, 3)
    caption: For (0, 0), (1, 3), and (2, 3), the unique least-squares line y = 1.5x + 0.5 has SSE = 1.5, while y = x + 1 (dashed) raises SSE to 2.
- label: As linear in the parameters
  text: Fitting a parabola y = C + Dt + Et² is linear least squares because the design matrix A = [1, t, t²] is independent of the parameters, and the unknown coefficients C, D, E enter linearly in the fitted values A⟨C, D, E⟩.
```

## Ways to say and write it

```quarry-forms
words: The least-squares vector x̂ solves A^{T}Ax̂ = A^{T}b so that the residual vector e = b − Ax̂ is orthogonal to every column of A.
sentence: Minimizing the sum of squared residuals equals projecting the observed data onto the model's column space.
math:
- A^{T}Ax̂ = A^{T}b
- e = b − Ax̂, A^{T}e = 0
- SSE = ||b − Ax̂||²
analogy: 'Balancing a rigid bar against vertical pulls attached at each horizontal position tᵢ: the fitted line reaches mechanical equilibrium when the signed residuals cancel vertically (∑eᵢ = 0, matching the constant column of A) and their turning moments cancel (∑tᵢeᵢ = 0, matching the t-column of A).'
```

## Strategy

```quarry-strategy
title: Fitting a least-squares line to data
steps:
- 'List columns of A: column 1 of all 1s, column 2 of inputs tᵢ; set b to outputs yᵢ.'
- Compute A^{T}A (2 × 2) and A^{T}b (2 × 1).
- Solve A^{T}Ax̂ = A^{T}b for intercept C and slope D.
- 'Check residuals eᵢ = yᵢ − (C + Dtᵢ): verify ∑ eᵢ = 0 and ∑ tᵢeᵢ = 0.'
flow:
- ask: Are all input values tᵢ centered so ∑ tᵢ = 0?
  "yes": A^{T}A becomes diagonal with entries m and ∑ tᵢ²; when ∑ tᵢ² > 0, C and D solve by two instant divisions (if every tᵢ = 0, C is the sample mean and D is undetermined).
  "no": If at least two tᵢ values differ, solve the invertible 2 × 2 symmetric normal system A^{T}Ax̂ = A^{T}b; if all inputs equal the same nonzero value t₀, A^{T}A is singular and every pair satisfying C + Dt₀ = ȳ (the sample mean of y) is a least-squares solution.
```

## Common mistakes

```quarry-counter
- wrong: Row-reduce A to RREF first, then form E^{T}Ex̂ = E^{T}b.
  why: Nonorthogonal row operations can change the Euclidean norm ||b − Ax||² used to measure residuals (and can change C(A)), so minimizing residuals after row reduction generally gives a different solution.
  right: Form A^{T}A and A^{T}b (or factor A = QR) from the original unreduced matrix A.
```

## Tips

- Always verify A^{T}e = 0 after computing e = b − Ax̂; this checks optimality of x̂, while independently recomputing e = b − Ax̂ and SSE = ||e||² guards against arithmetic slips in the reported residual and error sum.
- Remember that least-squares line fits minimize vertical squared errors (yᵢ − pᵢ)², not perpendicular distances to the line.

## Reminders

```quarry-remind
- skill: Orthogonal subspaces and projections
  text: The normal equations A^{T}Ax̂ = A^{T}b are the exact projection condition A^{T}(b − Ax̂) = 0.
- skill: Gram-Schmidt and QR factorization
  text: When A has orthonormal-factor decomposition A = QR, solving the upper-triangular system Rx̂ = Q^{T}b yields the same least-squares solution as A^{T}Ax̂ = A^{T}b without squaring entries into A^{T}A.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/ladder/constant-fit-equals-sample-mean
  title: Fitting a constant model y = C
  q: Find the least-squares constant C fitting the measurements b = ⟨2, 5, 8⟩.
  steps:
  - do: Set A = ⟨1, 1, 1⟩ (3 × 1), so A^{T}A = [3] and A^{T}b = [2 + 5 + 8] = [15].
    because: The model C = bᵢ has one column of all 1s.
  - do: Solve 3C = 15 to get C = 5.
    because: Dividing 3C = 15 by 3 isolates C = 5, and because 15 = 2 + 5 + 8 is the sum of the 3 observations, this derives that the least-squares constant equals the arithmetic mean.
  a: C = 5 (the sample mean)
  check: Residuals e = ⟨−3, 0, 3⟩ sum to 0, confirming A^{T}e = 0.
- id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/ladder/centered-inputs-diagonal-normal-matrix
  title: Fitting a line with centered inputs
  q: Fit y = C + Dt to (−1, 1), (0, 2), and (1, 6).
  steps:
  - do: Form A = [1, −1; 1, 0; 1, 1]; because the columns are orthogonal, A^{T}A = [3, 0; 0, 2] and A^{T}b = ⟨9, 5⟩.
    because: Centering t around 0 makes the columns of A orthogonal and A^{T}A diagonal.
  - do: Read C = [[9|3]] = 3 and D = [[5|2]] = 2.5 directly, giving y = 3 + 2.5t.
    because: A diagonal normal matrix decouples intercept and slope completely.
  a: y = 3 + 2.5t
  check: p = ⟨0.5, 3, 5.5⟩, e = ⟨0.5, −1, 0.5⟩, with ∑ eᵢ = 0 and t · e = −0.5 + 0 + 0.5 = 0.
- id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/ladder/overdetermined-single-unknown
  title: Least-squares solution of an inconsistent 3 × 1 system
  q: Find the least-squares solution x̂ to x = 2, x = 4, and 2x = 5.
  steps:
  - do: Write A = ⟨1, 1, 2⟩ and b = ⟨2, 4, 5⟩, then compute A^{T}A = 1 + 1 + 4 = 6 and A^{T}b = 2 + 4 + 10 = 16.
    because: Project b onto the 1D column space spanned by A.
  - do: Solve 6x̂ = 16 to obtain x̂ = [[8|3]].
    because: Dividing both sides of 6x̂ = 16 by 6 yields [[16|6]] = [[8|3]].
  a: x̂ = [[8|3]]
  check: e = ⟨−[[2|3]], [[4|3]], −[[1|3]]⟩ satisfies A^{T}e = −[[2|3]] + [[4|3]] − [[2|3]] = 0.
- id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/ladder/why-independent-columns-give-unique-fit
  title: Unique least-squares coefficients
  q: Prove that if A has linearly independent columns, then A^{T}A is invertible.
  steps:
  - do: Suppose A^{T}Ax = 0; multiply on the left by x^{T} to get x^{T}A^{T}Ax = (Ax)^{T}(Ax) = ||Ax||² = 0.
    because: The quadratic form x^{T}A^{T}Ax equals the squared length of Ax.
  - do: '||Ax||² = 0 forces Ax = 0, and independent columns of A force x = 0, so N(A^{T}A) = {0} and square A^{T}A is invertible.'
    because: Zero nullspace on a square matrix guarantees invertibility.
  a: N(A^{T}A) = N(A) = {0}, so square matrix A^{T}A is invertible
  check: 'Verify N(A^{T}A) = N(A) in both directions: Ax = 0 immediately implies A^{T}Ax = 0, and conversely A^{T}Ax = 0 gives ||Ax||² = x^{T}A^{T}Ax = 0, forcing Ax = 0; since independent columns give N(A) = {0}, N(A^{T}A) = {0} and square A^{T}A is invertible.'
```

## Flash cards

```quarry-flash
- id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/flash/normal-equations-formula
  q: What matrix equation gives the least-squares minimizers x̂ of ||b − Ax||² for an inconsistent system Ax = b, and when is x̂ unique?
  a: The normal equations A^{T}Ax̂ = A^{T}b give all least-squares minimizers, and the minimizer x̂ is unique exactly when A has full column rank (so A^{T}A is invertible).
- id: linear-algebra/orthogonality-and-least-squares/least-squares-and-linear-regression/flash/residual-orthogonality-check
  q: What quick dot-product check confirms that e = b − Ax̂ is the true least-squares residual?
  a: 'A^{T}e = 0: the residual vector must be orthogonal to every column of A.'
```
