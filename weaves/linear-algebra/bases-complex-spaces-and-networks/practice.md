---
id: "3ca416c5-3d19-5a0d-8661-d06e0db4efa1"
slug: practice
title: 'Bases, complex spaces, and networks: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/bases-complex-spaces-and-networks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Bases, complex spaces, and networks: practice

## Worked examples

```quarry-examples
- id: linear-algebra/bases-complex-spaces-and-networks/example/similar-operator-in-eigenbasis
  title: Simplifying a shear-plus-stretch by changing to its eigenbasis
  q: Let A = [3, 1; 0, 2] and choose basis B = {⟨1, 0⟩, ⟨1, −1⟩}. Compute [T]_{B} = P⁻¹AP and explain why it is diagonal.
  steps:
  - do: Set P = [1, 1; 0, −1] (note P² = I₂, so P⁻¹ = P = [1, 1; 0, −1]).
    because: The columns of P are the given basis vectors ⟨1, 0⟩ and ⟨1, −1⟩ in that order, and checking [1, 1; 0, −1]² = [1, 0; 0, 1] confirms P⁻¹ = P.
  - do: Compute [T]_{B} = P⁻¹AP = [1, 1; 0, −1] [3, 1; 0, 2] [1, 1; 0, −1] = [3, 3; 0, −2] [1, 1; 0, −1] = [3, 0; 0, 2].
    because: Both columns of P are eigenvectors of A (with λ = 3 and λ = 2), so changing to basis B diagonalizes A.
  a: '[T]_{B} = [3, 0; 0, 2]'
  check: A⟨1, 0⟩ = ⟨3, 0⟩ = 3⟨1, 0⟩ gives column 1 = ⟨3, 0⟩ and A⟨1, −1⟩ = ⟨2, −2⟩ = 2⟨1, −1⟩ gives column 2 = ⟨0, 2⟩, directly verifying [T]_{B} = [3, 0; 0, 2] (with matching trace 5 and det 6).
- id: linear-algebra/bases-complex-spaces-and-networks/example/disconnected-graph-laplacian-components
  title: Detecting disconnected components from the graph Laplacian
  q: 'A 4-node graph has two separate edges: 1 → 2 and 3 → 4 (two components). Write A and L = A^{T}A and count the zero eigenvalues of L.'
  steps:
  - do: Write A = [−1, 1, 0, 0; 0, 0, −1, 1] (rank 2) and L = A^{T}A = [1, −1, 0, 0; −1, 1, 0, 0; 0, 0, 1, −1; 0, 0, −1, 1].
    because: Each directed arrow supplies one incidence row (−1 at tail, +1 at head), giving row 1 = [−1, 1, 0, 0] for 1 → 2 and row 2 = [0, 0, −1, 1] for 3 → 4; in L = A^{T}A, entry (i, j) is the dot product of columns i and j of A, so columns belonging to different components never share a nonzero entry in the same row and dot to 0, leaving two separate 2 × 2 blocks along the diagonal.
  - do: 'Solve Lx = 0: x₁ = x₂ and x₃ = x₄ give basis {⟨1, 1, 0, 0⟩, ⟨0, 0, 1, 1⟩}, so λ = 0 has multiplicity 2, matching the 2 connected components.'
    because: Because L is real symmetric, the Spectral Theorem guarantees that L is diagonalizable, so the algebraic multiplicity of λ = 0 equals its geometric multiplicity dim N(L) = 2 (matching the 2 connected components).
  a: A = [−1, 1, 0, 0; 0, 0, −1, 1]; L = [1, −1, 0, 0; −1, 1, 0, 0; 0, 0, 1, −1; 0, 0, −1, 1]; two zero eigenvalues (dim N(L) = 2, matching two connected components)
  check: Row 1 = [−1, 1, 0, 0] matches edge 1 → 2 and row 2 = [0, 0, −1, 1] matches edge 3 → 4; multiplying A^{T}A gives column dot products ⟨−1, 0⟩ · ⟨−1, 0⟩ = 1 and ⟨−1, 0⟩ · ⟨1, 0⟩ = −1 on {1, 2}, the same 2 × 2 block [1, −1; −1, 1] on {3, 4}, and 0 between the two blocks, confirming L; each 2 × 2 block has eigenvalues 0 and 2, giving spectrum {0, 0, 2, 2} (two zero eigenvalues).
```

## Traps

```quarry-traps
- Writing PAP⁻¹ instead of P⁻¹AP when P holds basis B as its columns.
- Assuming two matrices with the same trace and determinant (or same characteristic polynomial) are automatically similar.
- Computing complex inner products with plain transpose u^{T}v instead of conjugate transpose u*v.
- Putting non-real imaginary numbers on the main diagonal of a supposed Hermitian matrix.
- Confusing a graph's m × n incidence matrix A with its n × n adjacency matrix M.
```

## Quick checks

```quarry-quick
- id: linear-algebra/bases-complex-spaces-and-networks/quick/det-of-similar-matrix
  q: If det(A) = 7 and B = P⁻¹AP for invertible P, what is det(B)?
  a: "7, because determinant is invariant under similarity."
- id: linear-algebra/bases-complex-spaces-and-networks/quick/conjugate-transpose-of-2x2
  q: What is the conjugate transpose A* of A = [1, 2 + 3i; 4i, 5]?
  a: '[1, −4i; 2 − 3i, 5], transposing rows/columns and conjugating every entry.'
- id: linear-algebra/bases-complex-spaces-and-networks/quick/norm-of-complex-vector-i-2
  q: Find the Euclidean norm ||v|| of complex vector v = ⟨i, 2⟩.
  a: √{5}, because v*v = (−i)(i) + 2(2) = 1 + 4 = 5.
- id: linear-algebra/bases-complex-spaces-and-networks/quick/connected-graph-4-nodes-6-edges-loops
  q: How many independent signed cycles (loops) does a loopless weakly connected graph with 4 nodes and 6 edges have?
  a: "3 independent signed cycles, because m − n + 1 = 6 − 4 + 1 = 3."
- id: linear-algebra/bases-complex-spaces-and-networks/quick/zero-eigenvalues-of-connected-laplacian
  q: How many zero eigenvalues does the graph Laplacian L = A^{T}A of a weakly connected graph have?
  a: Exactly 1 (corresponding to the constant eigenvector ⟨1, 1, ..., 1⟩).
- id: linear-algebra/bases-complex-spaces-and-networks/quick/integral-orthogonality-of-1-and-x-cubed
  q: Using the definite-integral power rule ∫_{a}^{b} x^{n} dx = [ [[x^{n+1}|n + 1]] ]_{a}^{b} = [[b^{n+1} − a^{n+1}|n + 1]] (for nonnegative integer n) under ⟨f, g⟩ = ∫_{−1}^{1} f(x)g(x) dx on real continuous functions on [−1, 1], are f(x) = 1 and g(x) = x³ orthogonal?
  a: Yes, because ∫_{−1}^{1} x³ dx = [ [[x⁴|4]] ]_{−1}^{1} = [[1|4]] − [[1|4]] = 0 (matching odd symmetry on a symmetric interval).
```
