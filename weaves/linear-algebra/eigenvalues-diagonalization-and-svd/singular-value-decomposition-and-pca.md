---
id: "0b0d8d40-eb9e-5c35-994d-54104f84131a"
slug: singular-value-decomposition-and-pca
title: Singular value decomposition and PCA
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Singular value decomposition and PCA

## In plain words

Picture rebuilding a grayscale photograph by stacking simple single-pattern transparent sheets, ordered from strongest to weakest weight: keeping the top k sheets makes the remaining total sum of squared pixel errors as small as possible. **Singular Value Decomposition (SVD)** performs that exact breakdown for any real m × n matrix A (rectangular, non-symmetric, or singular), factoring it as **A = UΣV^{T}**: V^{T} aligns input vectors with perpendicular unit input axes, Σ scales each axis by its nonnegative **singular value** σ₁ ≥ σ₂ ≥ ... ≥ σ_{r} > 0 (sending any remaining axes to zero), and U maps those scaled axes onto perpendicular output axes. Below we use this decomposition to build optimal **low-rank approximations**, the **pseudoinverse** A⁺, and **Principal Component Analysis (PCA)**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Energy captured by singular values
    data:
      values:
      - mode: σ₁²
        energy: 8
      - mode: σ₂²
        energy: 2
    mark: bar
    encoding:
      x:
        field: mode
        type: nominal
        title: Singular mode
      "y":
        field: energy
        type: quantitative
        title: Squared singular value
caption: For A = [2, 2; −1, 1], σ₁² = 8 holds 80% of total matrix energy (8 + 2 = 10).
```

![Energy captured by singular values. Squared singular value by Singular mode. σ₁² 8 and σ₂² 2.](./assets/diagrams/singular-value-decomposition-and-pca-picture-1.svg)

## Why it works

Eigendecomposition fails on non-square matrices and defective square matrices, yet real data tables are almost always rectangular. SVD unifies all four fundamental subspaces in orthonormal bases and powers image compression, recommender systems, least-squares solvers, and dimensionality reduction via PCA.

## The rule

Every real m × n matrix factors as A = UΣV^{T} with U ∈ ℝ^{m × m}, V ∈ ℝ^{n × n} orthogonal and Σ ∈ ℝ^{m × n} diagonal holding nonnegative singular values σ₁ ≥ ... ≥ σ_{p} ≥ 0 (where p = min(m, n), with r = rank(A) ≤ p positive values). The n eigenvalues λ₁ ≥ ... ≥ λₙ ≥ 0 of A^{T}A equal σ₁², ..., σ_{p}² padded with n − p zeros when n > m; the columns of V are eigenvectors of A^{T}A, uᵢ = Avᵢ / σᵢ for i ≤ r, and the pseudoinverse is A⁺ = VΣ⁺U^{T}. For a complex m × n matrix A, the SVD uses unitary matrices U and V with conjugate transpose V* to write A = UΣV* (where A* is the conjugate transpose formed by transposing A and taking the complex conjugate of every entry), and the singular values σᵢ = √{λᵢ} come from the nonnegative eigenvalues of A*A (using conjugate transpose A*). For real m × n matrices B, defining the Frobenius norm ||B||_{F} = √{∑_{i,j} b_{ij}²} (the square root of the sum of squared entries) and the matrix 2-norm ||B||₂ = max_{||x|| = 1} ||Bx|| (the maximum of ||Bx|| over unit vectors x), for any nonnegative integer k the rank-k truncation A_{k} = ∑_{i=1}^{min(k, r)} σᵢ uᵢ vᵢ^{T} (with A₀ = 0, summing through min(k, r) where r = rank(A) ≤ p = min(m, n)) minimizes both ||A − B||_{F} and ||A − B||₂ over all rank-at-most-k matrices B.

## How to do it

1. Choose the smaller symmetric product: form A^{T}A (n × n) when m ≥ n (the V-first route), or AA^{T} (m × m) when m < n (the U-first route).
2. Orthogonally diagonalize that chosen product to get sorted eigenvalues λ₁ ≥ ... ≥ 0 and orthonormal eigenvectors: columns of V on the A^{T}A route, or columns of U on the AA^{T} route.
3. Take singular values σᵢ = √{λᵢ} for all positive eigenvalues λᵢ > 0 (i = 1, ..., r) and place them along the main diagonal of the m × n matrix Σ with zeros elsewhere (both routes share this step).
4. Recover the paired vectors on the other side: on the A^{T}A route compute uᵢ = Avᵢ / σᵢ for i = 1, ..., r and complete U with an orthonormal basis of N(A^{T}) if r < m; on the AA^{T} route compute vᵢ = A^{T}uᵢ / σᵢ for i = 1, ..., r and complete V with an orthonormal basis of N(A) if r < n.
5. Both routes rejoin here: verify orthogonality (U^{T}U = I_{m} and V^{T}V = I_{n}) along with UΣV^{T} = A and Avᵢ = σᵢuᵢ for every positive mode (aligning signs and any repeated singular subspaces), then form rank-k approximations A_{k} or the pseudoinverse A⁺ = VΣ⁺U^{T} by first building the n × m matrix Σ⁺ from Σ^{T} with each positive diagonal entry σᵢ replaced by 1/σᵢ and all zeros left as 0.

## Table

```quarry-table
head:
- Factorization
- Applies to
- Basis matrices
- Diagonal values
rows:
- - Diagonalization A = SDS⁻¹
  - Non-defective square n × n (over a field where det(A − λI) splits, e.g. complex scalars)
  - Invertible S (need not be orthogonal)
  - Eigenvalues λᵢ (in that scalar field)
- - Spectral A = QDQ^{T}
  - Real symmetric n × n
  - One orthogonal Q
  - Real eigenvalues λᵢ (any sign)
- - SVD A = UΣV^{T}
  - Every real m × n matrix
  - Two orthogonal U and V
  - Singular values σᵢ ≥ 0
```

## Worked example

```quarry-example
id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/example
title: Computing the SVD and rank-1 approximation of a 2 × 2 matrix
q: Compute the SVD A = UΣV^{T} of A = [2, 2; −1, 1] and find its best rank-1 approximation A₁ in the Frobenius norm.
steps:
- do: Compute A^{T}A = [2, −1; 2, 1] [2, 2; −1, 1] = [5, 3; 3, 5], which has tr = 10, det = 16, and eigenvalues λ₁ = 8, λ₂ = 2.
  because: With tr(A^{T}A) = 5 + 5 = 10 and det(A^{T}A) = 25 − 9 = 16, the characteristic polynomial is λ² − 10λ + 16 = (λ − 8)(λ − 2), whose roots are λ₁ = 8 and λ₂ = 2; taking square roots gives singular values σ₁ = √{8} = 2√{2} and σ₂ = √{2}.
- do: Solve (A^{T}A − 8I)x = 0 ⇒ [−3, 3; 3, −3]⟨x₁, x₂⟩ = 0 ⇒ x₁ = x₂, giving unit eigenvector v₁ = [[1|√{2}]]⟨1, 1⟩; solve (A^{T}A − 2I)x = 0 ⇒ [3, 3; 3, 3]⟨x₁, x₂⟩ = 0 ⇒ x₁ = −x₂, giving unit eigenvector v₂ = [[1|√{2}]]⟨1, −1⟩.
  because: Solving each shifted homogeneous system gives the orthogonal eigenvectors ⟨1, 1⟩ and ⟨1, −1⟩, and dividing each by its length √{2} produces orthonormal columns for V.
- do: Compute u₁ = Av₁ / σ₁ = ([[1|√{2}]] ⟨4, 0⟩) / (2√{2}) = ⟨1, 0⟩ and u₂ = Av₂ / σ₂ = ([[1|√{2}]] ⟨0, −2⟩) / √{2} = ⟨0, −1⟩, forming U = [1, 0; 0, −1].
  because: Computing uᵢ = Avᵢ / σᵢ guarantees Avᵢ = σᵢuᵢ with matching signs.
- do: Write A = UΣV^{T} with Σ = [2√{2}, 0; 0, √{2}], and best rank-1 approximation A₁ = σ₁u₁v₁^{T} = 2√{2} ⟨1, 0⟩ ([[1|√{2}]] ⟨1, 1⟩)^{T} = [2, 2; 0, 0].
  because: By the Eckart-Young theorem, keeping the largest singular mode σ₁u₁v₁^{T} minimizes Frobenius error among all matrices of rank at most 1 (retaining 8 / (8 + 2) = 80% of squared Frobenius norm).
a: U = [1, 0; 0, −1], Σ = [2√{2}, 0; 0, √{2}], V = [[1|√{2}]] [1, 1; 1, −1]; best rank-1 A₁ = [2, 2; 0, 0]
check: 'U^{T}U = I₂ and V^{T}V = [[1|2]][2, 0; 0, 2] = I₂ confirm both factors are orthogonal; A₁ + σ₂u₂v₂^{T} = [2, 2; 0, 0] + [0, 0; −1, 1] = A verifies reconstruction; the residual A − A₁ = [0, 0; −1, 1] has Frobenius norm √{(−1)² + 1²} = √{2} = σ₂. For every 2 × 2 matrix B of rank at most 1, B has a unit null vector z (Bz = 0, ||z|| = 1): letting M = A − B with rows rᵢ, Cauchy-Schwarz gives (rᵢ · z)² ≤ ||rᵢ||² ||z||² = ||rᵢ||² for each row, and summing over all rows gives ||Mz||² = ∑ (rᵢ · z)² ≤ ∑ ||rᵢ||² = ||M||_{F}², so ||(A − B)z|| ≤ ||A − B||_{F}. Expanding z in the orthonormal right singular vectors gives ||(A − B)z||² = ||Az||² = 8(v₁ · z)² + 2(v₂ · z)² ≥ 2((v₁ · z)² + (v₂ · z)²) = 2, so ||A − B||_{F} ≥ √{2}, confirming A₁ attains the minimum Frobenius error.'
```

## The trap

Finding U from eigenvectors of AA^{T} and V from eigenvectors of A^{T}A independently without enforcing Avᵢ = σᵢuᵢ. Independently chosen eigenvectors can flip sign (±uᵢ) and, when a singular value repeats, can also differ by a rotation inside the repeated subspace, yielding the wrong matrix UΣV^{T}.

## Other ways to see it

```quarry-ways
- label: As orthonormal bases for all four subspaces
  text: The first r columns of V span row space C(A^{T}), the last n − r span N(A); the first r columns of U span column space C(A), and the last m − r span N(A^{T}).
- label: As optimal rank-k compression
  text: 'For any nonnegative integer k, truncating SVD to A_{k} = ∑_{i=1}^{min(k, r)} σᵢ uᵢ vᵢ^{T} (with A₀ = 0) keeps the strongest orthogonal modes up to min(k, r): by the Eckart-Young theorem, A_{k} minimizes the Frobenius approximation error ||A − B||_{F} over all rank-at-most-k matrices B. For any nonzero matrix A ≠ 0 (so ||A||_{F}² = ∑_{i=1}^{r} σᵢ² > 0), among all orthogonal projections of A onto k-dimensional input subspaces (AP with 1 ≤ k ≤ n, where P is an orthogonal projector onto a k-dimensional subspace of ℝⁿ) or k-dimensional output subspaces (PA with 1 ≤ k ≤ m, where P is an orthogonal projector onto a k-dimensional subspace of ℝ^{m}), A_{k} maximizes the retained fraction (∑_{i=1}^{min(k, r)} σᵢ²) / (∑_{i=1}^{r} σᵢ²) of total squared Frobenius norm (when A = 0, both the approximation and the residual are 0 and no retained percentage is defined).'
- label: As Principal Component Analysis (PCA)
  text: Center each feature column of data matrix X (with m ≥ 2 sample rows and n features) by computing that column's arithmetic mean (the sum of its m entries divided by m) and subtracting that mean from every entry in the column so each column has mean 0. The sample covariance matrix C = [[1|m − 1]] X^{T}X has (i, j) entry equal to the sample covariance between centered feature columns i and j. For any unit direction w, the projected score vector Xw has mean 0 and sample variance ||Xw||² / (m − 1) = w^{T}Cw. Substituting X = UΣV^{T} gives C = V ([[1|m − 1]] Σ^{T}Σ) V^{T}, so each right singular vector vᵢ produces projected scores Xvᵢ = σᵢuᵢ (for i ≤ r) and the first k right singular vectors v₁, ..., v_{k} maximize the total sample variance captured across k orthonormal directions (their k-dimensional subspace captures the largest possible sum of projected variances, though individual directions inside that span can have smaller variance than v₁ when the covariance eigenvalues differ).
```

## Ways to say and write it

```quarry-forms
words: For any real matrix A of rank r, SVD maps the first r orthonormal input axes vᵢ onto scaled orthonormal output axes σᵢuᵢ and sends the remaining n − r input axes to zero.
sentence: Truncating SVD to its k largest singular values gives a closest approximation to A in Frobenius norm over all matrices of rank at most k.
math:
- A = UΣV^{T} = ∑_{i=1}^{r} σᵢ uᵢvᵢ^{T}
- 'For 1 ≤ i ≤ r: Avᵢ = σᵢuᵢ and A^{T}uᵢ = σᵢvᵢ (remaining columns satisfy Avᵢ = 0 for r < i ≤ n and A^{T}uᵢ = 0 for r < i ≤ m)'
- A⁺ = VΣ⁺U^{T}
analogy: 'Think of SVD as building an image from ranked rank-1 layers ordered by their squared-norm contribution σᵢ²: the leading layers carry the largest share of overall energy, while smaller trailing layers add progressively smaller corrections that can hold either fine detail or noise.'
```

## Strategy

```quarry-strategy
title: Computing A = UΣV^{T} cleanly
steps:
- Form A^{T}A and diagonalize it orthogonally to get sorted λ₁ ≥ ... ≥ λₙ and orthonormal v₁, ..., vₙ.
- Set σᵢ = √{λᵢ} for each positive eigenvalue λᵢ > 0 (i = 1, ..., r), and assemble the m × n matrix Σ with those σᵢ on the leading diagonal and zeros elsewhere.
- Compute uᵢ = (1 / σᵢ) Avᵢ for i = 1, ..., r so the sign of uᵢ is locked to vᵢ automatically; for a rank-deficient or tall matrix (r < m), complete U to m orthonormal columns with an orthonormal basis of N(A^{T}).
- Verify UΣV^{T} = ∑_{i=1}^{r} σᵢ uᵢvᵢ^{T} = A.
flow:
- ask: Is m smaller than n (a wide matrix)?
  "yes": Diagonalize the smaller m × m matrix AA^{T} for U first, compute vᵢ = A^{T}uᵢ / σᵢ only for σᵢ > 0, and complete V with an orthonormal basis of N(A).
  "no": Diagonalize A^{T}A for V first, compute uᵢ = Avᵢ / σᵢ only for σᵢ > 0, and complete U with an orthonormal basis of N(A^{T}).
```

## Common mistakes

```quarry-counter
- wrong: Pick any unit eigenvectors of AA^{T} for U and any unit eigenvectors of A^{T}A for V, then multiply UΣV^{T}.
  why: Independently chosen bases can flip signs or differ by a rotation inside a repeated singular subspace, violating Avᵢ = σᵢuᵢ.
  right: Always compute uᵢ = Avᵢ / σᵢ from V (or vᵢ = A^{T}uᵢ / σᵢ from U) for each σᵢ > 0 so Avᵢ = σᵢuᵢ holds for every positive mode.
```

## Tips

- Always sort the full list of min(m, n) singular values from largest to smallest: σ₁ ≥ σ₂ ≥ ... ≥ σ_{r} > 0 followed by any trailing zeros σ_{r+1} = ... = σ_{min(m, n)} = 0.
- Notice that singular values are always ≥ 0; for a real symmetric matrix, the singular values are the absolute eigenvalues |λⱼ| sorted in descending order (for instance, eigenvalues 2 and −5 give σ₁ = 5 and σ₂ = 2).

## Reminders

```quarry-remind
- skill: Symmetric matrices and positive tests
  text: SVD applies the Spectral Theorem to symmetric positive semidefinite A^{T}A to build orthogonal V and nonnegative σᵢ.
- skill: Least squares and normal equations
  text: Applying the pseudoinverse matrix A⁺ to b produces the minimum-norm least-squares solution x̂ = A⁺b even when columns of A are dependent.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/ladder/singular-values-of-rectangular-matrix
  title: Finding singular values of a rectangular matrix
  q: Find the singular values of A = [3, 0, 0; 0, 0, 4].
  steps:
  - do: Because m = 2 < n = 3, form the smaller 2 × 2 matrix AA^{T} = [9, 0; 0, 16].
    because: AA^{T} and A^{T}A share the exact same nonzero eigenvalues.
  - do: 'Take square roots in descending order: σ₁ = √{16} = 4 and σ₂ = √{9} = 3.'
    because: The nonzero eigenvalues 16 and 9 of AA^{T} are the squared singular values σᵢ², so taking their positive square roots in descending order σ₁ ≥ σ₂ ≥ ... ≥ 0 gives σ₁ = 4 and σ₂ = 3.
  a: σ₁ = 4 and σ₂ = 3
  check: Independently, A^{T}A = diag(9, 0, 16) has positive eigenvalues 16 and 9, whose square roots sorted descending give σ₁ = 4 and σ₂ = 3.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/ladder/energy-fraction-of-rank-1-approximation
  title: Energy retained by a rank-1 approximation
  q: A rank-2 matrix has only two nonzero singular values, σ₁ = 6 and σ₂ = 2. What percentage of total Frobenius energy ||A||_{F}² = ∑ σᵢ² does the rank-1 approximation A₁ capture?
  steps:
  - do: Compute total energy σ₁² + σ₂² = 36 + 4 = 40.
    because: Total squared Frobenius norm equals the sum of squared singular values.
  - do: 'Divide mode 1 energy by total: [[36|40]] = [[9|10]] = 90%.'
    because: The retained leading mode contributes σ₁² = 6² = 36 out of the total squared Frobenius norm 40.
  a: "90%"
  check: Residual error satisfies ||A − A₁||_{F}² = σ₂² = 4, which is 10% of 40.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/ladder/pseudoinverse-of-column-vector
  title: Computing the pseudoinverse A⁺ of a tall matrix
  q: Find the Moore-Penrose pseudoinverse A⁺ of A = ⟨3, 4⟩ (a 2 × 1 matrix) using SVD.
  steps:
  - do: A^{T}A = [25] gives σ₁ = 5, V = [1], and u₁ = [[1|5]] ⟨3, 4⟩.
    because: Since A^{T}A = [25] is 1 × 1, its unit eigenvectors are [1] and [−1] with eigenvalue 25; choosing v₁ = [1] gives σ₁ = √25 = 5 and u₁ = Av₁/σ₁ = ⟨3, 4⟩/5.
  - do: Invert σ₁ to [[1|5]] in Σ⁺ = [ [[1|5]], 0 ] and form A⁺ = VΣ⁺U^{T} = [[1|5]] u₁^{T} = [[1|25]] [3, 4].
    because: In Σ⁺ = [ [[1|5]], 0 ], the zero entry cancels the second row of U^{T}, leaving A⁺ = [[1|5]] u₁^{T} = [[1|25]] [3, 4]. Checking the normal equations A^{T}Ax̂ = A^{T}b for arbitrary b = ⟨b₁, b₂⟩ gives 25x̂ = 3b₁ + 4b₂, so x̂ = [[3b₁ + 4b₂|25]] = A⁺b uniquely minimizes ||Ax − b||₂.
  a: A⁺ = [[1|25]] [3, 4]
  check: For any b ∈ ℝ², A⁺b = [[3b₁ + 4b₂|25]] = (A^{T}A)⁻¹A^{T}b.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/ladder/pca-connection-to-svd
  title: Reading PCA principal components from SVD
  q: Why does SVD of a mean-centered data matrix X (m ≥ 2 samples × n features) immediately deliver Principal Component Analysis?
  steps:
  - do: Substitute X = UΣV^{T} into the sample covariance matrix C = [[1|m − 1]] X^{T}X = [[1|m − 1]] V(Σ^{T}Σ)V^{T}.
    because: U^{T}U = I cancels U completely, leaving the Spectral Theorem factorization of C.
  - do: Read the principal component directions directly from columns v₁, v₂, ... of V, with sample variance [[σᵢ²|m − 1]] along direction vᵢ for i ≤ r (and 0 for r < i ≤ n).
    because: Any unit direction w = ∑ cᵢvᵢ (with ∑ cᵢ² = 1) has sample variance w^{T}Cw = ∑ cᵢ² λᵢ(C), a weighted average of the sorted covariance eigenvalues λ₁ ≥ ... ≥ λₙ, so v₁ maximizes variance at λ₁. For any k orthonormal vectors w₁, ..., w_{k}, expanding total captured variance gives ∑_{j=1}^{k} wⱼ^{T}Cwⱼ = ∑_{i=1}^{n} αᵢ λᵢ(C), where αᵢ = ∑_{j=1}^{k} (vᵢ · wⱼ)² is the squared length of the orthogonal projection of unit vector vᵢ onto span{w₁, ..., w_{k}}, so each weight satisfies αᵢ ∈ [0, 1] and ∑_{i=1}^{n} αᵢ = ∑_{j=1}^{k} ||wⱼ||² = k. With λ₁ ≥ ... ≥ λₙ, this weighted sum is maximized by placing weight 1 on the top k eigenvalues, so the first k orthonormal eigenvectors v₁, ..., v_{k} jointly maximize total captured variance at λ₁ + ... + λ_{k}.
  a: Columns of V are the eigenvectors of covariance [[1|m − 1]]X^{T}X with variance [[σᵢ²|m − 1]] for i ≤ r (and 0 for r < i ≤ n)
  check: For every column vᵢ of V, Cvᵢ = [[1|m − 1]] X^{T}Xvᵢ = [[1|m − 1]] V(Σ^{T}Σ)V^{T}vᵢ equals [[σᵢ²|m − 1]] vᵢ for i ≤ r and 0 for i > r; matching this, the centered scores satisfy Xvᵢ = σᵢuᵢ (sample variance [[1|m − 1]] ||Xvᵢ||² = [[σᵢ²|m − 1]]) for i ≤ r and Xvᵢ = 0 (sample variance 0) for i > r.
```

## Flash cards

```quarry-flash
- id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/flash/singular-values-from-ata
  q: How are the nonzero singular values σᵢ of a matrix A defined from A^{T}A (real A) or A*A (complex A)?
  a: σᵢ = √{λᵢ}, the positive square roots of the positive eigenvalues of A^{T}A for real A (or A*A for complex A, using conjugate transpose A*), sorted descending.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/singular-value-decomposition-and-pca/flash/svd-pseudoinverse-formula
  q: Given A = UΣV^{T}, what is the Moore-Penrose pseudoinverse A⁺?
  a: A⁺ = VΣ⁺U^{T}, where Σ⁺ transposes Σ and replaces each nonzero σᵢ with [[1|σᵢ]].
```
