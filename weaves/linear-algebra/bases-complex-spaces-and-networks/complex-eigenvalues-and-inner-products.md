---
id: "0364d582-4742-515f-9b14-b1b81987cae7"
slug: complex-eigenvalues-and-inner-products
title: Complex spaces and inner products
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Complex spaces and inner products

## In plain words

Picture a clock hand turning by a fixed angle θ with sin θ ≠ 0: every nonzero real vector swings off its line (neither staying on its original ray nor landing on the opposite ray, since both require sin θ = 0), so the rotation has no real invariant lines. Allowing vectors to have complex entries in **complex vector space** Cⁿ restores complex vectors v satisfying Av = λv whose spanned complex eigenlines stay invariant while scaling by conjugate **complex eigenvalues** cos θ ± i sin θ on the unit circle.

Because squaring i gives −1, the ordinary dot product can make a nonzero complex vector look zero-length; conjugating every entry of the first vector flips each imaginary sign so each entry contributes the nonnegative squared magnitude |uᵢ|² (with the sum strictly positive for every nonzero vector). Replacing ordinary transpose with transpose-plus-conjugation defines the **conjugate transpose** A*, keeps lengths positive (||u||² = u*u), and defines **Hermitian matrices** (A* = A, real eigenvalues) and **unitary matrices** (U*U = I).

The same geometry extends to **inner product spaces** of functions: imagine laying two wave graphs on top of each other over [−π, π] and multiplying their heights at every x. Wherever positive products (both waves above zero or both below) cancel negative products (one wave above and one below) to zero total area, the two waves have zero net overlap and act like perpendicular vectors. Writing that total overlap as an integral defines the real inner product ⟨f, g⟩ = ∫_{−π}^{π} f(x)g(x) dx on real continuous functions on [−π, π] (for complex functions, conjugate the first factor: ⟨f, g⟩ = ∫_{−π}^{π} conj(f(x))g(x) dx), and two functions are orthogonal whenever ⟨f, g⟩ = 0.

Because an integral measures total area, two audio signals that agree everywhere except at isolated single-point glitches have zero difference in area and produce the exact same energy and overlap integrals. The function space **L²** on [−π, π] collects square-integrable functions (finite total energy ∫_{−π}^{π} |f(x)|² dx) and treats any two signals that agree outside a zero-length set as the same element.

In the trigonometric **Fourier system** {1, cos x, sin x, cos 2x, sin 2x, ...} on [−π, π], every distinct pair of waves has zero net overlap over a full period, forming an orthogonal family. Pairwise orthogonality alone does not guarantee every signal can be rebuilt (dropping the constant 1 leaves an orthogonal family that cannot represent 1); completeness in L² means that as the number of sine and cosine harmonics grows toward infinity, the remaining mean-square energy error tends to zero for every finite-energy signal on [−π, π]. The Fourier completeness theorem supplies that extra fact — showing the closed span of the trigonometric system is all of L² — so the system forms an orthogonal basis for L² signals.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 60
  coords: true
  label: λ₁
caption: Rotation by 60° has conjugate eigenvalues cos 60° ± i sin 60° on the unit circle (|λ| = 1); the plotted point shows λ₁ = cos 60° + i sin 60°.
```

![The unit circle with the point λ₁ at 60° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/complex-eigenvalues-and-inner-products-picture-1.svg)

## Why it works

Without conjugation, nonzero vector v = ⟨1, i⟩ would give v^{T}v = 1² + i² = 0, so conjugating the first factor makes v*v = |1|² + |i|² = 2 > 0. That exact rule makes unitary matrices preserve squared length (||Uz||² = z*U*Uz = ||z||²) and forces Hermitian eigenvalues to be real (from λ(v*v) = v*Hv = (Hv)*v = conj(λ)(v*v) with v*v > 0), extending projection, Gram-Schmidt, and the Spectral Theorem directly to oscillations, circuits, quantum states, and Fourier signal processing.

## The rule

In Cⁿ: (A*)ᵢⱼ = conj(aⱼᵢ), complex inner product ⟨u, v⟩ = u*v = ∑_{i=1}^{n} conj(uᵢ)vᵢ, and ||u|| = √{u*u} ≥ 0. Real matrix A with complex Av = λv always has conjugate pair A(conj(v)) = conj(λ) conj(v). Hermitian H (H* = H) has real eigenvalues, orthogonal eigenvectors for distinct eigenvalues, and an orthonormal eigenbasis (H = UDU*); unitary U (U*U = I) preserves lengths (||Uz|| = ||z||) and has |λ| = 1. A real inner product ⟨f, g⟩ on a real vector space satisfies symmetry ⟨f, g⟩ = ⟨g, f⟩, bilinearity, and positivity (⟨f, f⟩ > 0 for f ≠ 0), such as ⟨f, g⟩ = ∫_{−π}^{π} f(x)g(x) dx on real continuous functions on [−π, π] (or on real L²([−π, π]) with functions identified modulo equality almost everywhere, so a representative supported at a single point has norm 0 and represents the zero element of L²); on complex continuous or L² functions, conjugate the first factor: ∫_{−π}^{π} conj(f(x))g(x) dx.

## How to do it

1. To compute conjugate transpose A*, transpose rows and columns AND flip the sign of every imaginary part i → −i.
2. Compute complex inner products as u*v (conjugating u first) so ||u||² = u*u is always real and ≥ 0.
3. For a real 2 × 2 matrix whose characteristic quadratic has negative discriminant Δ = tr(A)² − 4 det(A) < 0, the quadratic formula gives conjugate eigenvalues a ± bi with a = tr(A)/2 and b = √{−Δ}/2; compute one eigenvector v for a + bi, and the eigenvector for a − bi is automatically conj(v).
4. Identify Hermitian (H* = H) and unitary (U*U = I) structure immediately to know eigenvalues are real or on the unit circle.
5. To project a function f onto a finite orthogonal family {g₁, ..., g_{N}} of nonzero functions, compute each coefficient c_{k} = ⟨g_{k}, f⟩ / ⟨g_{k}, g_{k}⟩ using the inner product (conjugating the first argument for complex functions), then add the weighted terms S_{N} = ∑_{k=1}^{N} c_{k} g_{k}. For example, projecting f(x) = 1 + 2 cos(x) + 3 sin(x) onto {1, cos x} uses pairwise orthogonality (⟨1, cos x⟩ = ⟨1, sin x⟩ = ⟨cos x, sin x⟩ = 0, ⟨1, 1⟩ = 2π, ⟨cos x, cos x⟩ = ∫_{−π}^{π} cos² x dx = ∫_{−π}^{π} (1 + cos 2x)/2 dx = π since cos 2x completes two full periods over [−π, π] and integrates to 0) to get c₁ = (2π)/(2π) = 1 and c₂ = (2π)/π = 2, giving S₂(x) = 1 + 2 cos(x).
6. Verify a finite projection by checking that the residual f − S_{N} is orthogonal to every basis function in the family: in the example above, f(x) − S₂(x) = 3 sin(x) satisfies ⟨1, 3 sin x⟩ = 0 and ⟨cos x, 3 sin x⟩ = 0.
7. Work in L² on [−π, π], whose elements are equivalence classes of measurable functions with finite energy ∫_{−π}^{π} |f(x)|² dx that agree almost everywhere (outside a set of measure zero). For a real-valued function, measurability means preimages of intervals have well-defined measure; for a complex-valued function, both its real and imaginary parts are measurable (equivalently, preimages of open subsets of C are measurable).
8. For an infinite orthogonal sequence {g₁, g₂, ...} of nonzero functions (g_{k} ≠ 0) in L², compute each coefficient c_{k} = ⟨g_{k}, f⟩ / ⟨g_{k}, g_{k}⟩ so the k-th term has squared norm w_{k} = |⟨g_{k}, f⟩|² / ||g_{k}||² ≥ 0. Because ||f − S_{N}||² = ||f||² − ∑_{k=1}^{N} w_{k} ≥ 0 (Bessel's inequality), the partial sums ∑_{k=1}^{N} w_{k} form a nondecreasing sequence of real numbers bounded above by ||f||² (every bounded nondecreasing sequence of real numbers converges), so the series ∑_{k=1}^{∞} w_{k} ≤ ||f||² converges.
9. Measure the squared distance between two partial sums by the tail ||S_{N} − S_{M}||² = ∑_{k=M+1}^{N} w_{k}, which shrinks toward 0 as M grows. For example, if w_{k} = 1/k², the squared distance from M = 10 to N = 100 is ∑_{k=11}^{100} 1/k² < ∑_{k=11}^{100} (1/(k − 1) − 1/k) = [[1|10]] − [[1|100]] = 0.09 (since for each k ≥ 11, 1/(k − 1) − 1/k = 1/[k(k − 1)] > 1/k² because k(k − 1) < k²).
10. Because those tails shrink below any ε², (S_{N}) is a Cauchy sequence (late partial sums stay arbitrarily close). Completeness of L² (every Cauchy sequence in L² converges in mean-square norm to an element of L²) guarantees S_{N} converges in mean-square norm (||S_{N} − p|| → 0) to a limit p in the closed span (all finite combinations together with their L² limits).
11. To pass inner products to the limit, use Cauchy-Schwarz (|⟨u, v⟩| ≤ ||u|| ||v||): for v = 0 both sides are 0, and for v ≠ 0 choosing t = ⟨v, u⟩ / ⟨v, v⟩ makes u − tv orthogonal to v so 0 ≤ ||u − tv||² = ||u||² − |⟨v, u⟩|² / ||v||².
12. Since ⟨gⱼ, f − S_{N}⟩ = 0 for every N ≥ j and |⟨gⱼ, S_{N} − p⟩| ≤ ||gⱼ|| ||S_{N} − p|| → 0 by Cauchy-Schwarz, passing to the limit gives ⟨gⱼ, f − p⟩ = 0 for every gⱼ. By conjugate-linearity in the first argument, ⟨∑ aⱼ gⱼ, f − p⟩ = ∑ conj(aⱼ) ⟨gⱼ, f − p⟩ = 0 for every finite linear combination, and by continuity of the inner product (again via Cauchy-Schwarz), ⟨w, f − p⟩ = 0 for every L² limit w of those combinations, confirming p is the orthogonal projection onto the entire closed span.

## Table

```quarry-table
head:
- Concept
- Real space ℝⁿ
- Complex space Cⁿ
- Function space on [−π, π]
rows:
- - Inner product
  - u^{T}v = ∑ uᵢvᵢ
  - u*v = ∑ conj(uᵢ)vᵢ
  - ∫_{−π}^{π} f(x)g(x) dx (real f, g)
- - Squared norm
  - u^{T}u = ∑ uᵢ²
  - u*u = ∑ |uᵢ|²
  - ∫_{−π}^{π} f(x)² dx (real f)
- - Self-adjoint (real λ)
  - Symmetric A^{T} = A
  - Hermitian H* = H
  - Fourier projection (Pf)(x) = (⟨sin, f⟩/π) sin x is self-adjoint on L²[−π, π] (eigenvalue 1 on span{sin x} and 0 on its orthogonal complement)
- - Length-preserving
  - Orthogonal Q^{T}Q = I
  - Unitary U*U = I
  - 'Normalize the orthogonal Fourier family to an orthonormal basis {e_{k}} by dividing 1 by √{2π} and each cos(nx), sin(nx) by √{π}; by Fourier completeness (a separate theorem showing the trigonometric waves span a dense subspace of L²), the closed-span projection of any f ∈ L² equals f itself, so the coefficient map f ↦ (⟨e_{k}, f⟩) preserves the L² norm as the ℓ² norm (the space of sequences whose squared magnitudes have a finite sum): ||f||_{L²}² = ∑ |⟨e_{k}, f⟩|² (Parseval)'
```

## Worked example

```quarry-example
id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/example
title: Complex eigenvectors of a 90° rotation and complex inner product
q: Find the complex eigenvalues and eigenvectors of R = [0, −1; 1, 0], verify they are complex-orthogonal, and compute u*v for u = ⟨1 + i, 2⟩ and v = ⟨i, 1 − i⟩.
steps:
- do: Compute det(R − λI) = λ² + 1 = 0, giving complex conjugate eigenvalues λ₁ = i and λ₂ = −i.
  because: Expanding det([−λ, −1; 1, −λ]) = (−λ)(−λ) − (−1)(1) = λ² + 1 yields roots ±i (consistent with a 90° rotation having no real invariant line).
- do: 'For λ₁ = i: (R − iI) = [−i, −1; 1, −i] gives x₁ = ix₂ ⇒ v₁ = ⟨i, 1⟩; conjugating gives v₂ = ⟨−i, 1⟩ for λ₂ = −i.'
  because: 'Solving (R − iI)x = 0 has second row x₁ − ix₂ = 0 (first row −ix₁ − x₂ = 0 is −i times it), so setting x₂ = 1 gives x₁ = i and eigenvector v₁ = [i, 1]ᵀ (check: R[i, 1]ᵀ = [−1, i]ᵀ = i[i, 1]ᵀ). Because R has real entries, taking the complex conjugate of Rv₁ = iv₁ gives R·conj(v₁) = −i·conj(v₁), so v₂ = conj(v₁) = [−i, 1]ᵀ is the eigenvector for λ₂ = −i.'
- do: 'Test complex orthogonality: v₁*v₂ = [−i, 1] ⟨−i, 1⟩ = (−i)(−i) + 1(1) = −1 + 1 = 0.'
  because: Conjugating v₁ = ⟨i, 1⟩ gives v₁* = [−i, 1], and multiplying (−i)(−i) = i² = −1 against +1 gives −1 + 1 = 0 (more generally, for any unitary matrix R*R = I, v₁*v₂ = (Rv₁)*(Rv₂) = conj(λ₁)λ₂(v₁*v₂), so when λ₁ ≠ λ₂ with |λ₁| = 1 we have conj(λ₁)λ₂ ≠ 1, forcing v₁*v₂ = 0).
- do: For u = ⟨1 + i, 2⟩ and v = ⟨i, 1 − i⟩, form u* = [1 − i, 2] and multiply u*v = (1 − i)(i) + 2(1 − i) = (i + 1) + (2 − 2i) = 3 − i.
  because: Conjugating u first gives the true complex inner product; note also ||u||² = u*u = 2 + 4 = 6.
a: λ = ±i with v₁ = ⟨i, 1⟩, v₂ = ⟨−i, 1⟩ (v₁*v₂ = 0); u*v = 3 − i
check: Check R⟨i, 1⟩ = ⟨−1, i⟩ = i⟨i, 1⟩, R⟨−i, 1⟩ = ⟨−1, −i⟩ = (−i)⟨−i, 1⟩, and v₁*v₂ = (−i)(−i) + 1(1) = 0; independently, for v = ⟨i, 1 − i⟩ and u = ⟨1 + i, 2⟩, the conjugate row is v* = [−i, 1 + i], so v*u = (−i)(1 + i) + (1 + i)·2 = (1 − i) + (2 + 2i) = 3 + i = conj(u*v).
```

## The trap

Computing complex inner products without conjugating (using u^{T}v instead of u*v) or claiming a Hermitian matrix can have imaginary entries on its main diagonal. Because conj(hᵢᵢ) = hᵢᵢ, every diagonal entry of a Hermitian matrix must be real.

## Other ways to see it

```quarry-ways
- label: As rotation eigenvalues on the unit circle
  text: A 2D rotation matrix R(θ) = [cos θ, −sin θ; sin θ, cos θ] turns every real arrow when sin θ ≠ 0, giving complex conjugate eigenvalues cos θ ± i sin θ lying directly on the unit circle |λ| = 1.
- label: As Hermitian and unitary symmetry
  text: Hermitian H* = H guarantees real energy x*Hx ∈ ℝ and real eigenvalues, while unitary U*U = I preserves total probability ||Uz||² = ||z||².
- label: As Fourier projection in function space
  text: Under ⟨f, g⟩ = ∫_{−π}^{π} f(x)g(x) dx in real L²([−π, π]) (or ∫_{−π}^{π} conj(f(x))g(x) dx in complex L²([−π, π])), the trigonometric waves {1, cos x, sin x, cos 2x, sin 2x, ...} form a complete orthogonal system, so a Fourier series projects a signal onto these orthogonal waves with convergence in the L² norm.
```

## Ways to say and write it

```quarry-forms
words: Conjugating the first vector in u*v guarantees every nonzero complex vector has strictly positive length.
sentence: For any finite orthogonal family of nonzero vectors (each g_{k} ≠ 0 so ⟨g_{k}, g_{k}⟩ ≠ 0), the same projection formula works in ℝⁿ, Cⁿ, and function spaces; for an infinite orthogonal family of nonzero waves in L², its partial sums converge in L² norm to the projection onto the closed span, producing Fourier series.
math:
- ⟨u, v⟩ = u*v = ∑ conj(uᵢ)vᵢ
- H* = H ⇒ λ ∈ ℝ; U*U = I ⇒ |λ| = 1
- ⟨f, g⟩ = ∫_{−π}^{π} f(x)g(x) dx on real continuous functions (or ∫_{−π}^{π} conj(f(x))g(x) dx for complex functions)
analogy: 'A Fourier series works like an audio spectrum analyzer built from orthogonal projections: on [−π, π] for k ≥ 1, dividing the inner products ⟨cos kx, f⟩ and ⟨sin kx, f⟩ by π (since ⟨cos kx, cos kx⟩ = ⟨sin kx, sin kx⟩ = π) gives the two Fourier coefficients a_{k} and b_{k} at frequency k, and for real signals the displayed magnitude bar combines them as √{a_{k}² + b_{k}²}.'
```

## Strategy

```quarry-strategy
title: Working in Cⁿ and inner product spaces
steps:
- Always conjugate when forming A* or u*v; never use plain u^{T}v for complex lengths.
- For real matrices with complex roots a ± bi, solve (A − (a + bi)I)v = 0 once and conjugate to get the second eigenvector free.
- In function inner products (with the first argument conjugated for complex functions), check ⟨f, g⟩ = 0 for orthogonality; when projecting f onto a nonzero function g ≠ 0, compute (⟨g, f⟩ / ⟨g, g⟩) g.
flow:
- ask: Does a real 2 × 2 matrix satisfy tr(A)² − 4 det(A) < 0?
  "yes": It has a complex conjugate eigenvalue pair a ± bi, which acts as a Euclidean rotation combined with uniform scaling after a real change of basis.
  "no": Both eigenvalues are real.
```

## Common mistakes

```quarry-counter
- wrong: H = [i, 1; 1, 2] is Hermitian because it is symmetric.
  why: Taking H* conjugates i to −i, giving H* = [−i, 1; 1, 2] ≠ H.
  right: Hermitian matrices have real diagonal entries and complex-conjugate off-diagonal pairs hⱼᵢ = conj(hᵢⱼ).
```

## Tips

- Note that complex inner products are conjugate-symmetric: ⟨v, u⟩ = conj(⟨u, v⟩), not equal unless real.
- Remember that a real matrix's non-real eigenvalues always arrive in conjugate pairs a ± bi.

## Reminders

```quarry-remind
- skill: Symmetric matrices and positive tests
  text: Hermitian H* = H and unitary U*U = I generalize real symmetric and orthogonal matrices directly into Cⁿ.
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/ladder/why-complex-inner-product-conjugates
  title: Why complex length requires conjugation
  q: Compare v^{T}v and v*v for v = ⟨1, i⟩ in C².
  steps:
  - do: 'Without conjugation: v^{T}v = 1² + i² = 1 − 1 = 0 even though v ≠ 0.'
    because: Plain transpose fails positivity and cannot measure length in Cⁿ.
  - do: 'With conjugate transpose: v*v = [1, −i] ⟨1, i⟩ = 1(1) + (−i)(i) = 1 + 1 = 2 > 0, so ||v|| = √{2}.'
    because: Multiplying conj(vᵢ)vᵢ = |vᵢ|² ensures ||v|| > 0 for every nonzero complex vector.
  a: v^{T}v = 0 (broken); v*v = 2, giving ||v|| = √{2}
  check: For v = ⟨1, i⟩, summing squared magnitudes gives |1|² + |i|² = 1 + 1 = 2 = v*v (so ||v|| = √{2}), while unconjugated squares give 1² + i² = 1 − 1 = 0 = v^{T}v.
- id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/ladder/hermitian-matrix-real-eigenvalues
  title: Eigenvalues of a Hermitian matrix
  q: Verify H = [2, 1 − i; 1 + i, 3] is Hermitian and find its eigenvalues.
  steps:
  - do: Transpose H to [2, 1 + i; 1 − i, 3] and conjugate every entry to recover H* = [2, 1 − i; 1 + i, 3] = H.
    because: Real diagonal entries and conjugate off-diagonals confirm H is Hermitian.
  - do: tr(H) = 5 and det(H) = 6 − (1 − i)(1 + i) = 6 − 2 = 4, so the characteristic polynomial is λ² − 5λ + 4 = (λ − 4)(λ − 1), whose roots are λ = 4 and λ = 1.
    because: For any 2 × 2 matrix H, the characteristic polynomial is λ² − tr(H)λ + det(H), whose roots give the two eigenvalues (guaranteed to be real here because H is Hermitian).
  a: H* = H (Hermitian), with real eigenvalues λ = 4 and λ = 1
  check: Diagonal entries 2 and 3 are real and the off-diagonal entries are complex conjugates (conj(1 − i) = 1 + i), confirming H* = H; 4 + 1 = 5 = tr(H) and 4 · 1 = 4 = det(H) confirm the eigenvalues 4 and 1.
- id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/ladder/orthogonal-polynomials-integral-inner-product
  title: Testing orthogonality in a function space
  q: Using the definite-integral power rule ∫_{a}^{b} x^{n} dx = [ [[x^{n+1}|n + 1]] ]_{a}^{b} = [[b^{n+1} − a^{n+1}|n + 1]] (for nonnegative integer n, where [F(x)]_{a}^{b} means F(b) − F(a)), show that f(x) = 1 and g(x) = x are orthogonal under ⟨f, g⟩ = ∫_{−1}^{1} f(x)g(x) dx on real continuous functions on [−1, 1], and find ||f|| and ||g||.
  steps:
  - do: Compute ⟨1, x⟩ = ∫_{−1}^{1} x dx = [ [[x²|2]] ]_{−1}^{1} = [[1|2]] − [[1|2]] = 0.
    because: Any odd function whose definite integral exists over a symmetric interval [−a, a] integrates to 0 (and x is continuous, hence integrable on [−1, 1]), proving orthogonality.
  - do: Compute ||1||² = ∫_{−1}^{1} 1 dx = [x]_{−1}^{1} = 1 − (−1) = 2 ⇒ ||1|| = √{2}, and ||x||² = ∫_{−1}^{1} x² dx = [ [[x³|3]] ]_{−1}^{1} = [[1|3]] − (−[[1|3]]) = [[2|3]] ⇒ ||x|| = √{[[2|3]]}.
    because: Evaluating the antiderivatives x and [[x³|3]] between endpoints −1 and 1 computes each squared norm, and ||f|| = √{⟨f, f⟩}.
  a: ⟨1, x⟩ = 0 (orthogonal); ||1|| = √{2} and ||x|| = √{[[2|3]]}
  check: Odd symmetry of x on [−1, 1] confirms ⟨1, x⟩ = 0, and endpoint evaluations [x]_{−1}^{1} = 2 and [ [[x³|3]] ]_{−1}^{1} = [[2|3]] confirm ||1||² = 2 and ||x||² = [[2|3]].
- id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/ladder/fourier-projection-of-a-function
  title: Projecting onto the line spanned by sin x
  q: On [−π, π], the real Fourier waves {sin x, cos x, sin 2x} are pairwise orthogonal (⟨sin x, cos x⟩ = ⟨sin x, sin 2x⟩ = 0) with ⟨sin x, sin x⟩ = ⟨cos x, cos x⟩ = π. If h(x) = 3 sin x − 5 cos x + sin 2x, what is ⟨sin x, h⟩ / ⟨sin x, sin x⟩?
  steps:
  - do: By linearity and orthogonality of {sin x, cos x, sin 2x}, ⟨sin x, h⟩ = 3⟨sin x, sin x⟩ − 5(0) + 1(0) = 3π (because all functions here are real-valued, the inner product is symmetric, ⟨sin x, h⟩ = ⟨h, sin x⟩).
    because: Every orthogonal wave drops out of the integral.
  - do: Divide by ⟨sin x, sin x⟩ = π to recover the exact Fourier coefficient 3.
    because: Fourier coefficients are orthogonal projection coordinates in function space.
  a: "3 (the exact coefficient on sin x)"
  check: The residual h(x) − 3 sin x = −5 cos x + sin 2x satisfies ⟨sin x, −5 cos x + sin 2x⟩ = −5(0) + 0 = 0, confirming 3 is the exact projection coefficient.
```

## Flash cards

```quarry-flash
- id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/flash/hermitian-diagonal-entries
  q: What must be true about every main-diagonal entry of a Hermitian matrix H* = H?
  a: Every diagonal entry must be a real number, because hᵢᵢ = conj(hᵢᵢ).
- id: linear-algebra/bases-complex-spaces-and-networks/complex-eigenvalues-and-inner-products/flash/unitary-eigenvalue-modulus
  q: Where do all eigenvalues of a unitary matrix U*U = I lie in the complex plane?
  a: On the unit circle, with modulus |λ| = 1.
```
