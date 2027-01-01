---
id: "028d9393-828b-5fed-9816-6957a44c7801"
slug: pivot-columns-rank-and-solution-sets
title: Rank, free variables, and solutions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rank, free variables, and solutions

## In plain words

Once an augmented matrix [A | b] reaches reduced row echelon form, its **pivot columns** classify the solution count and identify which variables are pivot variables and which are free (while the remaining entries determine the actual solution values). The **rank** r is the count of pivots in A: a pivot in the augmented column signals an inconsistent system with no solution; when the system is consistent (no pivot in the augmented column), r = n pivots gives a unique solution, and r < n leaves n − r **free variables** whose choices parameterize infinitely many solutions.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A["RREF of [A | b]"] --> B{Pivot in b?}
      B -->|Yes| C[No solution]
      B -->|No| D{r equals n?}
      D -->|Yes| E[Unique x]
      D -->|No| F[Infinitely many]
  title: Classifying Ax = b from RREF
caption: Two checks on RREF decide whether Ax = b has 0, 1, or infinitely many solutions.
```

![Classifying Ax = b from RREF. RREF of \[A | b\] leads to Pivot in b? Pivot in b? leads to No solution (Yes) and r equals n? (No). r equals n? leads to Unique x (Yes) and Infinitely many (No). Pivot in b? and r equals n? stand in diamonds.](./assets/diagrams/pivot-columns-rank-and-solution-sets-picture-1.svg)

## Why it works

Most real systems in engineering and data science are not tidy square systems with one answer. Knowing how rank and free variables govern existence and uniqueness lets you write every solution cleanly in parametric vector form x = x_{p} + c₁s₁ + ... + c_{k}s_{k}.

## The rule

For an m × n system Ax = b with RREF of [A | b]: (1) Inconsistent (0 solutions) if and only if the augmented column has a pivot (a row [0 ... 0 | 1]). (2) Consistent with a unique solution if consistent and r = n (no free variables). (3) Consistent with infinitely many solutions if consistent and r < n (n − r free variables). A homogeneous system Ax = 0 is always consistent and has nontrivial solutions if and only if r < n.

## How to do it

1. Reduce [A | b] to RREF and locate every leading 1.
2. Check for a contradiction row [0 ... 0 | c] with c ≠ 0; if present, stop and report no solution.
3. Label variables in pivot columns as pivot variables and variables in non-pivot columns as free variables.
4. Solve each pivot row for its pivot variable in terms of the free variables.
5. Write the solution vector x = x_{p} + t₁s₁ + ... + t_{k}s_{k} by separating constants from each free variable's coefficient vector.

## Table

```quarry-table
head:
- Outcome
- RREF signature
- Rank vs columns n
- Solution count
rows:
- - Inconsistent
  - Row [0 ... 0 | 1] in [A | b]
  - rank([A | b]) > rank(A)
  - "0"
- - Unique solution
  - No contradiction; pivot in every variable column
  - r = n (0 free variables)
  - "1"
- - Infinitely many
  - No contradiction; at least one non-pivot variable column
  - r < n (n − r free variables)
  - ∞ (parametric family)
```

## Worked example

```quarry-example
id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/example
title: Writing the parametric vector solution of a 2 × 4 system
q: Find all solutions of x₁ + 2x₂ − x₃ + 3x₄ = 5 and 2x₁ + 4x₂ + x₃ + 3x₄ = 7 in parametric vector form.
steps:
- do: Write [1, 2, −1, 3 | 5] and [2, 4, 1, 3 | 7], then apply R₂ ← R₂ − 2R₁ to get [0, 0, 3, −3 | −3].
  because: Eliminate below the column-1 pivot; the same row operation also clears the row-2 entry of column 2, leaving column 2 equal to ⟨2, 0⟩ with no pivot.
- do: Scale R₂ ← [[1|3]]R₂ to [0, 0, 1, −1 | −1], then clear upward with R₁ ← R₁ + R₂ to get [1, 2, 0, 2 | 4].
  because: Dividing row 2 by 3 makes its column-3 pivot 1, and adding the scaled row 2 to row 1 cancels the −1 above that pivot; the resulting RREF has pivots in columns 1 and 3 (rank r = 2), leaving x₂ and x₄ as free variables.
- do: 'Solve for the pivot variables: x₁ = 4 − 2x₂ − 2x₄ and x₃ = −1 + x₄.'
  because: Move every free-variable term to the right side of its pivot equation.
- do: 'Collect coefficients into vectors: x = ⟨4, 0, −1, 0⟩ + x₂⟨−2, 1, 0, 0⟩ + x₄⟨−2, 0, 1, 1⟩.'
  because: Because Ax is the weighted sum x₁a₁ + ... + xₙaₙ of A's columns, multiplying column j by (uⱼ + vⱼ) equals uⱼaⱼ + vⱼaⱼ (and likewise for uⱼ − vⱼ), so A(u + v) = Au + Av and A(u − v) = Au − Av. Hence any solution x of Ax = b satisfies A(x − x_{p}) = Ax − Ax_{p} = b − b = 0, so x − x_{p} solves Ax = 0; conversely, adding any homogeneous solution x_{h} (with Ax_{h} = 0) to x_{p} satisfies A(x_{p} + x_{h}) = Ax_{p} + Ax_{h} = b + 0 = b. Each direction vector is obtained by solving Ax = 0 with its corresponding free variable set to 1 and every other free variable set to 0.
a: x = ⟨4, 0, −1, 0⟩ + x₂⟨−2, 1, 0, 0⟩ + x₄⟨−2, 0, 1, 1⟩ (rank 2, two free variables)
check: 'Test x_{p}: 4 − (−1) = 5 and 8 − 1 = 7. Test s₁ = ⟨−2, 1, 0, 0⟩: −2 + 2 = 0 and −4 + 4 = 0. Test s₂ = ⟨−2, 0, 1, 1⟩: −2 − 1 + 3 = 0 and −4 + 1 + 3 = 0. Subtracting twice equation 1 from equation 2 forces 3x₃ − 3x₄ = −3, so x₃ = −1 + x₄ and equation 1 then forces x₁ = 4 − 2x₂ − 2x₄. Thus the coefficient matrix has two pivots (columns 1 and 3, rank 2), and since s₁ and s₂ have free-coordinate pairs (1, 0) and (0, 1) in (x₂, x₄) while x_{p} has (0, 0), every free-coordinate pair occurs and the family gives every solution.'
```

## The trap

Confusing a zero row [0, ..., 0 | 0] (such as [0, 0, 0 | 0] for three unknowns) with inconsistency or assuming it always forces free variables. A zero row adds no contradiction and means fewer pivots than rows (not necessarily fewer pivots than variables: for example, [1 | 2] and [0 | 0] still has full column rank with unique solution x = 2); inconsistency is signaled by a contradiction row [0, ..., 0 | c] with all zero coefficients and c ≠ 0.

## Other ways to see it

```quarry-ways
- label: As particular plus homogeneous
  text: Every solution of Ax = b splits into x = x_{p} + xₙ, where x_{p} hits b (setting all free variables to 0) and xₙ solves Axₙ = 0.
- label: As counting degrees of freedom
  text: A pivot in the augmented column signals a contradiction with no solution. In a consistent system, each of the r coefficient pivots determines one pivot variable in terms of the remaining n − r free variables.
```

## Ways to say and write it

```quarry-forms
words: Every solution equals one particular solution plus any linear combination of the special homogeneous solutions.
sentence: A linear system has zero, one, or infinitely many solutions, never exactly two.
math:
- rank(A) = r ≤ min(m, n)
- 'for a consistent system with n unknowns and rank r: free variables = n − r'
- x = x_{p} + c₁s₁ + ... + c_{k}s_{k}
analogy: 'Start at one valid budget or address (the particular solution), then apply any trade-off move whose net changes cancel to zero (homogeneous solutions): with one free trade-off you slide along a single line, and with two independent free trade-offs, as in the worked example, you move across a two-dimensional plane without breaking any equation.'
```

## Common mistakes

```quarry-counter
- wrong: A zero row [0, ..., 0 | 0] (for example, [0, 0, 0 | 0] in three unknowns) in RREF means the system has no solution.
  why: "0x₁ + ... + 0xₙ = 0 is true for every vector and indicates a redundant equation, not a contradiction."
  right: In n unknowns, only a contradiction row [0, ..., 0 | c] with n coefficient zeros and c ≠ 0 (for example, [0, 0, 0 | c] for three unknowns or [0, 0, 0, 0 | c] for four) signals no solution.
```

## Tips

- Always verify both the particular vector x_{p} (must satisfy Ax_{p} = b) and each special vector sᵢ (must satisfy Asᵢ = 0).
- Remember that a homogeneous system Ax = 0 with more columns than rows (n > m) always has infinitely many solutions.

## Reminders

```quarry-remind
- skill: Gaussian elimination and RREF
  text: Pivot positions and free columns are read directly from the unique RREF of [A | b].
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/ladder/spot-an-inconsistent-system
  title: Recognizing an inconsistent system
  q: Classify the system x + 2y = 3 and 2x + 4y = 8.
  steps:
  - do: Apply R₂ ← R₂ − 2R₁ to [1, 2 | 3], [2, 4 | 8] to obtain [1, 2 | 3], [0, 0 | 2].
    because: Row 2 now reads 0x + 0y = 2.
  - do: Conclude the system is inconsistent and has no solution.
    because: "0 = 2 is impossible for any x and y."
  a: Inconsistent (no solution)
  check: The two lines x + 2y = 3 and x + 2y = 4 are parallel with different intercepts.
- id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/ladder/solve-homogeneous-system
  title: Solving a homogeneous system Ax = 0
  q: Find all solutions of x₁ + 3x₂ − x₃ = 0 and 2x₁ + 6x₂ + x₃ = 0.
  steps:
  - do: Apply R₂ ← R₂ − 2R₁ to [1, 3, −1 | 0], [2, 6, 1 | 0] to get [0, 0, 3 | 0], so x₃ = 0.
    because: Subtracting twice row 1 from row 2 cancels both the x₁ and x₂ terms, leaving 3x₃ = 0 and therefore x₃ = 0.
  - do: 'Substitute x₃ = 0 into row 1: x₁ = −3x₂ with x₂ free, giving x = x₂⟨−3, 1, 0⟩.'
    because: Column 2 has no pivot, so x₂ is free.
  a: x = x₂⟨−3, 1, 0⟩ for any x₂ ∈ ℝ
  check: 'Substitute x = ⟨−3t, t, 0⟩ for any real t: (−3t) + 3t − 0 = 0 and 2(−3t) + 6t + 0 = 0, so every vector in the family solves both equations. Conversely, subtracting twice the first original equation from the second forces 3x₃ = 0 (so x₃ = 0), and the first equation then forces x₁ = −3x₂, verifying that no other solutions exist.'
- id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/ladder/count-free-variables-from-rank
  title: Counting free variables from shape and rank
  q: A consistent system Ax = b has 3 equations, 5 unknowns, and rank 2. How many free variables does it have, and can its solution be unique?
  steps:
  - do: Free variables = n − r = 5 − 2 = 3.
    because: Out of 5 variable columns, 2 hold pivots and the remaining 3 are free.
  - do: The solution cannot be unique because there are 3 free variables.
    because: Any system with more unknowns than equations (n > m) has r ≤ m < n and therefore at least one free variable when consistent.
  a: "3 free variables; infinitely many solutions (never unique)"
  check: "2 pivot variables + 3 free variables = 5 unknowns total; because the system is consistent, varying even one of the 3 free variables over all of ℝ generates infinitely many distinct solutions, confirming the solution cannot be unique."
- id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/ladder/parameter-for-consistency
  title: Choosing a right-hand side for consistency
  q: For which value of k is the system x + 2y = 4, 3x + 6y = k consistent?
  steps:
  - do: Apply R₂ ← R₂ − 3R₁ to [1, 2 | 4], [3, 6 | k] to get [1, 2 | 4], [0, 0 | k − 12].
    because: Eliminating x reveals the compatibility condition in row 2.
  - do: Set k − 12 = 0 to find k = 12.
    because: Any k ≠ 12 creates a contradiction row [0, 0 | k − 12].
  a: k = 12
  check: Because 3x + 6y = 3(x + 2y), every common solution requires k = 3(4) = 12, so no other value of k can work. At k = 12, the pair (4, 0) satisfies 4 + 2(0) = 4 and 3(4) + 6(0) = 12, confirming the system is consistent.
```

## Flash cards

```quarry-flash
- id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/flash/homogeneous-more-columns-than-rows
  q: Must a homogeneous system Ax = 0 with 3 equations and 4 unknowns have a nonzero solution?
  a: Yes; rank r ≤ 3 < 4 guarantees at least 4 − 3 = 1 free variable and infinitely many solutions.
- id: linear-algebra/vectors-and-linear-systems/pivot-columns-rank-and-solution-sets/flash/inconsistent-row-signature
  q: What row in an echelon form of [A | b] proves Ax = b has no solution?
  a: A row [0, 0, ..., 0 | c] with c ≠ 0 (equivalently, a pivot in the augmented column).
```
