---
id: c0b6644e-0bd2-5f90-a6c6-395905e812df
slug: diagonalization-powers-and-markov
title: Diagonalization and Markov chains
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Diagonalization and Markov chains

## In plain words

Think of translating a tangled multi-gear machine into separate independent dials where each dial turns at its own pure rate. An n × n matrix A is **diagonalizable** when it has n linearly independent eigenvectors, allowing the factorization **A = SDS⁻¹** where S holds the eigenvectors and D is diagonal with their eigenvalues. Diagonalization turns matrix powers into **A^{k} = SD^{k}S⁻¹**, unlocking closed-form evolution for discrete dynamical systems u_{k} = A^{k}u₀ and steady-state distributions of **Markov chains**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Markov chain converging to steady state
    data:
      values:
      - k: 0
        p: 1
        state: State A
      - k: 1
        p: 0.8
        state: State A
      - k: 2
        p: 0.7
        state: State A
      - k: 3
        p: 0.65
        state: State A
      - k: 4
        p: 0.625
        state: State A
      - k: 0
        p: 0
        state: State B
      - k: 1
        p: 0.2
        state: State B
      - k: 2
        p: 0.3
        state: State B
      - k: 3
        p: 0.35
        state: State B
      - k: 4
        p: 0.375
        state: State B
    mark: line
    encoding:
      x:
        field: k
        type: quantitative
        title: Step k
      "y":
        field: p
        type: quantitative
        title: Share
      color:
        field: state
        type: nominal
caption: With M = [0.8, 0.3; 0.2, 0.7] and u₀ = ⟨1, 0⟩, the transient 0.4(0.5)^{k}⟨1, −1⟩ mode decays to 0, so the full state vector u_{k} converges to the steady state ⟨0.6, 0.4⟩.
```

![Markov chain converging to steady state. Share by Step k. State A: 1 at 0, 0.8 at 1, 0.7 at 2, 0.65 at 3 and 0.625 at 4. State B: 0 at 0, 0.2 at 1, 0.3 at 2, 0.35 at 3 and 0.375 at 4.](./assets/diagrams/diagonalization-powers-and-markov-picture-1.svg)

## Why it works

Forecasting a system 50 steps into the future by applying A fifty times hides why the system grows, oscillates, or settles to equilibrium. Whenever A is diagonalizable over the chosen field, expanding any starting vector in its eigenbasis as u₀ = c₁v₁ + ... + cₙvₙ gives u_{k} = c₁λ₁^{k}v₁ + ... + cₙλₙ^{k}vₙ, exposing the long-run fate of every mode at a glance.

## The rule

Over a chosen scalar field (real or complex), an n × n matrix A is diagonalizable (A = SDS⁻¹) if and only if det(A − λI) splits into linear factors over that field and, for every eigenvalue λ, its geometric multiplicity GM = dim N(A − λI) equals its algebraic multiplicity AM (its multiplicity as a root of det(A − λI) = 0); always 1 ≤ GM ≤ AM. Having n distinct eigenvalues in the field is sufficient (not necessary) for diagonalizability. If det(A − λI) does not split over the chosen field (for example, a 90° rotation fails to split over ℝ, though it diagonalizes over ℂ with eigenvalues i and −i) or GM < AM for any eigenvalue, A is not diagonalizable over that field. For a column-stochastic Markov matrix M (entries ≥ 0, each column sums to 1), λ = 1 is an eigenvalue and every other eigenvalue satisfies |λ| ≤ 1 (where the modulus of a complex number a + bi is |a + bi| = √{a² + b²}); when every entry of M is strictly positive, probability vectors M^{k}u₀ converge to a unique steady state q (Mq = q, q ≥ 0, ∑ qᵢ = 1) and M^{k} → q1^{T}, where 1^{T} = [1, ..., 1] is the row vector of n ones (whereas general Markov matrices such as [0, 1; 1, 0] can oscillate without converging).

## How to do it

1. Find all eigenvalues λᵢ of A and record each algebraic multiplicity AM.
2. Find a basis of each eigenspace N(A − λᵢI) and count its dimension GM.
3. If the total count of independent eigenvectors equals n, place them as columns of S and put their matching eigenvalues in the exact same order on the diagonal of D.
4. Compute A^{k} = SD^{k}S⁻¹ (or expand u₀ = Sc and write u_{k} = ∑ cᵢλᵢ^{k}vᵢ).
5. For a Markov chain M, solve (M − I)q = 0 for a nonnegative eigenvector q ≥ 0 and rescale so the entries of q sum to 1 (normalization alone is not enough, since for M = I₂ the vector ⟨2, −1⟩ satisfies Mq = q and sums to 1 without being nonnegative).

## Table

```quarry-table
head:
- Matrix class
- Multiplicity condition
- Diagonalizable?
- Example
rows:
- - n distinct eigenvalues in the chosen scalar field
  - det(A − λI) has n distinct roots in that field (AM = GM = 1 for each λ)
  - Always yes over that field
  - '[4, 2; 1, 3] over ℝ (λ = 5, 2); 90° rotation over C (λ = ±i), not over ℝ'
- - Repeated λ with splitting & full eigenspace
  - det(A − λI) splits over the field and GM = AM for every λ
  - "Yes"
  - I₂ = [1, 0; 0, 1] (AM = GM = 2)
- - Defective matrix
  - GM < AM for some λ
  - "No"
  - Scaled shear [2, 1; 0, 2] (AM = 2, GM = 1)
```

## Worked example

```quarry-example
id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/example
title: Diagonalizing A to compute A⁴
q: Diagonalize A = [4, 2; 1, 3] as SDS⁻¹ and use the factorization to compute A⁴.
steps:
- do: Use λ₁ = 5 (v₁ = ⟨2, 1⟩) and λ₂ = 2 (v₂ = ⟨1, −1⟩) to set S = [2, 1; 1, −1] and D = [5, 0; 0, 2].
  because: Two distinct eigenvalues guarantee independent eigenvectors, making S invertible (det(S) = −3).
- do: 'Invert S: S⁻¹ = −[[1|3]] [−1, −1; −1, 2] = [[1|3]] [1, 1; 1, −2].'
  because: For a 2 × 2 matrix [a, b; c, d] with ad − bc ≠ 0, the inverse is [[1|ad − bc]] [d, −b; −c, a]; here det(S) = 2(−1) − 1(1) = −3 ≠ 0, so dividing the adjugate [−1, −1; −1, 2] by −3 gives S⁻¹ = [[1|3]] [1, 1; 1, −2] (verified by SS⁻¹ = I₂).
- do: 'Raise D to the 4th power: D⁴ = [5⁴, 0; 0, 2⁴] = [625, 0; 0, 16].'
  because: Diagonal powers apply independently to each diagonal eigenvalue.
- do: Compute A⁴ = SD⁴S⁻¹ = [[1|3]] [1250, 16; 625, −16] [1, 1; 1, −2] = [[1|3]] [1266, 1218; 609, 657] = [422, 406; 203, 219].
  because: Expanding A⁴ = (SDS⁻¹)(SDS⁻¹)(SDS⁻¹)(SDS⁻¹) cancels every adjacent S⁻¹S = I pair in the middle, leaving SD⁴S⁻¹.
a: A = [2, 1; 1, −1] [5, 0; 0, 2] ([[1|3]] [1, 1; 1, −2]) and A⁴ = [422, 406; 203, 219]
check: AS = [4, 2; 1, 3][2, 1; 1, −1] = [10, 2; 5, −2] = SD with det(S) = −3 ≠ 0 confirms A = SDS⁻¹; direct squaring gives A² = [18, 14; 7, 11] and A⁴ = A²A² = [324+98, 252+154; 126+77, 98+121] = [422, 406; 203, 219].
```

## The trap

Scrambling the column order of S relative to the diagonal order of D, or assuming that invertibility guarantees diagonalizability. Column j of S must always be an eigenvector for diagonal entry dⱼⱼ of D.

## Other ways to see it

```quarry-ways
- label: As eigenvector coordinates
  text: 'Expanding u₀ = c₁v₁ + ... + cₙvₙ lets every mode evolve independently: after k steps, mode i is scaled by λᵢ^{k}.'
- label: As algebraic vs geometric multiplicity
  text: Algebraic multiplicity counts how many times (λ − λ₀) divides det(A − λI); geometric multiplicity counts how many independent eigenvectors actually exist for λ₀. Diagonalization over the chosen field succeeds if and only if the eigenspace bases together supply n linearly independent eigenvectors over that field (equivalently, det(A − λI) splits into linear factors over the field and GM = AM for every eigenvalue).
- label: As Markov steady states
  text: Because each column of M sums to 1, (M − I)^{T}⟨1, ..., 1⟩ = 0, forcing det(M − I) = 0 so λ = 1 is always an eigenvalue. When every entry of M is strictly positive, probability vectors M^{k}u₀ converge to the unique steady state q and M^{k} → q1^{T} (whereas a general Markov matrix such as [0, 1; 1, 0] leaves the probability vector ⟨0.5, 0.5⟩ fixed at every step, yet oscillates without converging whenever the starting shares differ).
```

## Ways to say and write it

```quarry-forms
words: Diagonalizing A into SDS⁻¹ puts eigenvectors in S and matching eigenvalues in D so powers hit D alone.
sentence: A matrix is diagonalizable if and only if it possesses a full basis of n linearly independent eigenvectors.
math:
- 'For invertible S: A = SDS⁻¹ ⇔ AS = SD'
- A^{k} = SD^{k}S⁻¹
- u_{k} = c₁λ₁^{k}v₁ + ... + cₙλₙ^{k}vₙ
analogy: Diagonalization translates a tangled multi-gear machine into separate independent dials where each dial turns at its own pure rate λᵢ.
```

## Strategy

```quarry-strategy
title: Diagonalizing A and computing A^{k}
steps:
- Choose the scalar field (real or complex) and find all eigenvalues and eigenspace bases over that field.
- Verify det(A − λI) splits into linear factors over the chosen field and the independent eigenvectors total n (if the polynomial fails to split over ℝ, such as a 90° rotation, A is not diagonalizable over ℝ; if GM < AM for some eigenvalue, A is defective).
- Align column j of S with diagonal entry dⱼⱼ of D.
- Compute S⁻¹ and form A^{k} = SD^{k}S⁻¹ (or solve Sc = u₀ for u_{k} = SD^{k}c).
flow:
- ask: Does det(A − λI) split over the chosen field with GM = AM for every eigenvalue (giving n independent eigenvectors)?
  "yes": Form S and D so A = SDS⁻¹ and A^{k} = SD^{k}S⁻¹.
  "no": 'Stop: A is not diagonalizable over that field (either det(A − λI) fails to split over ℝ, or GM < AM makes A defective).'
```

## Common mistakes

```quarry-counter
- wrong: Every invertible matrix is diagonalizable.
  why: Scaled shear matrix [2, 1; 0, 2] has det = 4 ≠ 0 (invertible) yet has only one independent eigenvector (not diagonalizable).
  right: Invertibility checks λ ≠ 0 (A⁻¹ exists); diagonalizability checks n independent eigenvectors (S⁻¹ exists).
```

## Tips

- Always double-check AS = SD column by column before inverting S.
- In a Markov chain, remember that columns (not rows, in column-vector convention u_{k+1} = Mu_{k}) sum to 1.

## Reminders

```quarry-remind
- skill: Eigenvalues and eigenvectors
  text: Diagonalization assembles the eigenvectors of A into S and their matching eigenvalues into D.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/ladder/defective-shear-matrix
  title: Identifying a defective (non-diagonalizable) matrix
  q: Show that A = [2, 1; 0, 2] is not diagonalizable.
  steps:
  - do: A is upper triangular with repeated eigenvalue λ = 2 of algebraic multiplicity AM = 2.
    because: For any upper-triangular matrix with diagonal entries a₁₁, ..., aₙₙ, det(A − λI) = ∏ᵢ (aᵢᵢ − λ); for this matrix both diagonal entries are 2, giving (2 − λ)² = 0 and repeated root λ = 2 with AM = 2.
  - do: Compute A − 2I = [0, 1; 0, 0], which has rank 1 and nullity GM = 2 − 1 = 1 < 2 (only E₂ = span{⟨1, 0⟩}).
    because: GM = 1 < AM = 2 leaves A short of 2 independent eigenvectors, so A is defective.
  a: 'Not diagonalizable (defective: AM = 2 but GM = 1)'
  check: If A = S(2I)S⁻¹, then A would equal 2SS⁻¹ = 2I ≠ [2, 1; 0, 2].
- id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/ladder/markov-steady-state-vector
  title: Finding the steady state of a Markov chain
  q: Find the steady-state probability vector q for M = [0.8, 0.3; 0.2, 0.7] and find u_{k} starting from u₀ = ⟨1, 0⟩.
  steps:
  - do: 'Solve (M − I)q = [−0.2, 0.3; 0.2, −0.3] q = 0: 0.2q₁ = 0.3q₂ ⇒ q₁ = 1.5q₂; scaling q₁ + q₂ = 1 gives q = ⟨0.6, 0.4⟩.'
    because: Steady-state probability vectors are eigenvectors for λ = 1 with nonnegative entries q ≥ 0 that sum to 1.
  - do: The second eigenvalue is tr(M) − 1 = 0.5 with v₂ = ⟨1, −1⟩; writing u₀ = ⟨0.6, 0.4⟩ + 0.4⟨1, −1⟩ gives u_{k} = ⟨0.6, 0.4⟩ + 0.4(0.5)^{k}⟨1, −1⟩ → ⟨0.6, 0.4⟩.
    because: Direct multiplication checks M⟨1, −1⟩ = ⟨0.5, −0.5⟩ = 0.5⟨1, −1⟩, and subtracting q from u₀ gives u₀ − q = ⟨0.4, −0.4⟩ = 0.4⟨1, −1⟩; each multiplication by M then leaves q unchanged and multiplies v₂ by 0.5, so 0.4(0.5)^{k}⟨1, −1⟩ decays exponentially to 0 because |0.5| < 1.
  a: Steady state q = ⟨0.6, 0.4⟩; u_{k} = ⟨0.6, 0.4⟩ + 0.4(0.5)^{k}⟨1, −1⟩
  check: At k = 0, ⟨0.6, 0.4⟩ + 0.4⟨1, −1⟩ = ⟨1, 0⟩ = u₀; since M⟨0.6, 0.4⟩ = ⟨0.6, 0.4⟩ and M⟨1, −1⟩ = ⟨0.5, −0.5⟩ = 0.5⟨1, −1⟩, multiplying by M advances (0.5)^{k} to (0.5)^{k+1} for every k ≥ 0.
- id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/ladder/stability-condition-for-discrete-systems
  title: Stability of u_{k} = A^{k}u₀
  q: For a diagonalizable matrix A, what eigenvalue condition ensures A^{k}u₀ → 0 as k → ∞ for every starting vector u₀?
  steps:
  - do: Expand A^{k}u₀ = c₁λ₁^{k}v₁ + ... + cₙλₙ^{k}vₙ in the eigenbasis.
    because: Because the eigenvectors of a diagonalizable matrix form a basis, every starting vector u₀ expands uniquely as ∑ cᵢvᵢ, and choosing u₀ = vᵢ isolates any single mode (cᵢ = 1 with all other coefficients 0) to test necessity.
  - do: Require |λᵢ| < 1 for every eigenvalue i = 1, ..., n.
    because: λᵢ^{k} → 0 for all modes if and only if every eigenvalue lies strictly inside the unit circle (|λᵢ| < 1).
  a: '|λᵢ| < 1 for every eigenvalue λᵢ of A'
  check: 'Here |a + bi| = √{a² + b²} is the complex modulus, and for a complex vector vᵢ its real part Re(vᵢ) and imaginary part Im(vᵢ) are formed componentwise so vᵢ = Re(vᵢ) + i Im(vᵢ). Sufficiency: if every |λᵢ| < 1, each term cᵢλᵢ^{k}vᵢ in the finite eigenbasis sum tends to 0, so A^{k}u₀ → 0. Necessity: if any |λᵢ| ≥ 1, starting at u₀ = vᵢ never decays to 0; when A is real and vᵢ is complex with |λᵢ| ≥ 1, at least one of the real starting vectors Re(vᵢ) or Im(vᵢ) must fail to decay (since decay of both would force A^{k}vᵢ = A^{k}Re(vᵢ) + i A^{k}Im(vᵢ) = λᵢ^{k}vᵢ to decay, contradicting |λᵢ| ≥ 1).'
- id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/ladder/invertibility-vs-diagonalizability
  title: Distinguishing invertibility from diagonalizability
  q: Give a 2 × 2 matrix that is diagonalizable but not invertible, and one that is invertible but not diagonalizable.
  steps:
  - do: A = [1, 0; 0, 0] is already diagonal (hence diagonalizable with λ = 1, 0) but singular because det(A) = 0.
    because: Invertibility depends on having no zero eigenvalues, whereas diagonalizability depends on having enough eigenvectors.
  - do: B = [2, 1; 0, 2] has det(B) = 4 ≠ 0 (invertible), yet GM = 1 < AM = 2 makes it non-diagonalizable.
    because: Solving (B − 2I)x = [0, 1; 0, 0]⟨x₁, x₂⟩ = 0 forces x₂ = 0 with x₁ free, giving a one-dimensional eigenspace span{⟨1, 0⟩} for the double eigenvalue 2 (GM = 1 < AM = 2) even though det(B) = 4 ≠ 0; together with A, this shows invertibility and diagonalizability are independent.
  a: 'Diagonalizable & singular: [1, 0; 0, 0]; invertible & non-diagonalizable: [2, 1; 0, 2]'
  check: A = [1, 0; 0, 0] is diagonal (diagonalizable) with det(A) = 0 (not invertible); B = [2, 1; 0, 2] has det(B) = 4 ≠ 0 (invertible), while B − 2I = [0, 1; 0, 0] has rank 1, leaving only one independent eigenvector ⟨1, 0⟩ for double eigenvalue 2 (not diagonalizable).
```

## Flash cards

```quarry-flash
- id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/flash/condition-for-diagonalizability
  q: When is an n × n matrix A diagonalizable?
  a: If and only if it has n linearly independent eigenvectors over the chosen field (equivalently, det(A − λI) splits into linear factors over that field and GM = AM for every eigenvalue).
- id: linear-algebra/eigenvalues-diagonalization-and-svd/diagonalization-powers-and-markov/flash/guaranteed-markov-eigenvalue
  q: What eigenvalue does every Markov transition matrix M always possess?
  a: λ = 1, whose nonnegative eigenvector (normalized to sum to 1) is a steady state.
```
