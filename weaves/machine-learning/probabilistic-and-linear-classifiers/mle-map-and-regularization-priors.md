---
id: "16fae9eb-95e8-50f2-9b2b-22b06d58b0ba"
slug: mle-map-and-regularization-priors
title: MLE, MAP, and Gaussian priors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: murphy-pml
    publisher: MIT Press
    title: 'Probabilistic Machine Learning: An Introduction (Book 1)'
    url: https://probml.github.io/pml-book/book1.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 4.0
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Probabilistic Interpretation of Regression'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: cmu-10601
    publisher: Carnegie Mellon University
    title: 'CMU 10-601: MLE, MAP, and Bayesian Regularization Notes'
    url: https://www.cs.cmu.edu/~mgormley/courses/10601/
    accessed: "2026-12-09"
    license: All rights reserved
---

# MLE, MAP, and Gaussian priors

## In plain words

Loss functions in machine learning are not arbitrary formulas; most arise directly from **Maximum Likelihood Estimation (MLE)**. Given independent training examples `{(x_i, y_i)}`, MLE chooses parameters `θ` that maximize the joint likelihood `∏ P(y_i | x_i; θ)`. Taking the logarithm converts products into sums without moving the maximum, so minimizing **negative log-likelihood (NLL)** yields familiar objectives: independent, zero-mean Gaussian noise `y ~ N(w^T x, σ²)` with common fixed variance gives **MSE**, and Bernoulli class labels give **binary cross-entropy**. [src:murphy-pml] [src:cs229]

MLE relies purely on observed data and can overfit on small samples, for example predicting probability 1.0 after seeing three heads in three flips. **Maximum A Posteriori (MAP)** estimation applies Bayes' rule (`P(θ | D)` proportional to `P(D | θ) P(θ)`) by multiplying the likelihood by a **prior distribution** `P(θ)` encoding beliefs before seeing data. Minimizing `−log P(D | θ) − log P(θ)` turns the negative log-prior directly into a **regularization penalty**. [src:murphy-pml] [src:cmu-10601]

This Bayesian view connects Ridge and Lasso to explicit priors. Placing a zero-mean **Gaussian prior** `w_j ~ N(0, τ²)` adds `∑ w_j² / (2 τ²)` to negative log-likelihood, reproducing **L2 Ridge** with `λ = σ² / τ²`. Placing a sharper **Laplace prior** with density proportional to `exp(−|w_j| / b)` adds `∑ |w_j| / b`, reproducing **L1 Lasso**. As sample size `n → ∞` in regular, identifiable models with a smooth prior that is positive near the true parameter, the likelihood sum grows linearly with `n` and outweighs the fixed prior. [src:murphy-pml] [src:cmu-10601]

## Picture

```quarry-visual
caption: MAP estimation turns Gaussian priors into L2 Ridge and Laplace priors into L1 Lasso. [src:murphy-pml]
alt: 'A three-column table comparing estimators: MLE uses no prior and no penalty (matching MAP under a constant prior over the same parameter space); Ridge MAP (highlighted) uses a Gaussian prior with L2 w^2 penalty; Lasso MAP uses a Laplace prior with L1 |w| penalty. [src:murphy-pml]'
drawing:
  kind: value_rows
  params:
    headings:
    - Estimator
    - Prior
    - Penalty
    rows:
    - - MLE
      - Flat / none
      - "0 (data only)"
    - - Ridge MAP
      - Gaussian N(0,v)
      - 'L2: lam * w^2'
    - - Lasso MAP
      - Laplace(0, b)
      - 'L1: lam * |w|'
    focus:
    - 2
  alt: 'A three-column table comparing estimators: MLE uses no prior and no penalty (matching MAP under a constant prior over the same parameter space); Ridge MAP (highlighted) uses a Gaussian prior with L2 w^2 penalty; Lasso MAP uses a Laplace prior with L1 |w| penalty. [src:murphy-pml]'
```

![A three-column table comparing estimators: MLE uses no prior and no penalty (matching MAP under a constant prior over the same parameter space); Ridge MAP (highlighted) uses a Gaussian prior with L2 w^2 penalty; Lasso MAP uses a Laplace prior with L1 |w| penalty.](./assets/diagrams/mle-map-and-regularization-priors-picture-1.svg)

## Why it works

Viewing MSE and cross-entropy as negative log-likelihoods links model objectives directly to distributional assumptions, such as Poisson for counts, Laplace for heavy tails, or Bernoulli for binary outcomes. [src:murphy-pml] Comparing MAP against MLE shows how a fixed prior shrinks small-sample estimates while its influence fades relative to the data term as sample size grows. [src:cmu-10601]

## The rule

Maximize log-likelihood (minimize negative log-likelihood) to avoid numerical underflow, and add a log-prior term for MAP estimation whenever small samples or correlated features require shrinkage. [src:murphy-pml] [src:cs229]

## How to do it

1. Write the conditional probability model `P(y_i | x_i; θ)` matching your target type (Gaussian for real values, Bernoulli for binary labels, Categorical for multiclass). [src:murphy-pml]
2. Take the negative log over all i.i.d. rows to convert the likelihood product into a numerically stable sum. [src:cs229]
3. Add `−log P(θ)` for MAP estimation (Gaussian prior for smooth L2 shrinkage, Laplace prior for sparse L1 weights, Beta prior for Bernoulli rates). [src:cmu-10601]
4. Differentiate with respect to `θ`, set the derivative to zero when closed form exists, or minimize with gradient descent. [src:cs229]
5. Verify how the MAP estimate interpolates between the prior mode at `n = 0` and the MLE estimate as `n` grows large. [src:murphy-pml]

## Worked example

```quarry-example
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/bernoulli-mle-vs-map
  title: Compare Bernoulli MLE against Beta-prior MAP shrinkage and Gaussian Ridge λ
  code: |-
    k, n = 8, 10
    p_mle = k / n

    # MAP mode for Beta(a, b) prior is (k + a - 1) / (n + a + b - 2)
    for a, b in [(2, 2), (6, 6)]:
        p_map = (k + a - 1) / (n + a + b - 2)
        print(f"Beta({a},{b}) MAP: {p_map:.3f} (vs MLE {p_mle:.3f})")

    # Gaussian likelihood variance sigma^2=1, Gaussian prior variance tau^2=0.5
    sigma_sq, tau_sq = 1.0, 0.5
    lam = sigma_sq / tau_sq
    print(f"Equivalent Ridge penalty lambda = sigma^2 / tau^2 = {lam:.1f}")
  stdin: ""
  output: |
    Beta(2,2) MAP: 0.750 (vs MLE 0.800)
    Beta(6,6) MAP: 0.650 (vs MLE 0.800)
    Equivalent Ridge penalty lambda = sigma^2 / tau^2 = 2.0
  text: With 8 heads in 10 flips, MLE outputs `0.800`, while a weak symmetric `Beta(2, 2)` prior pulls the MAP estimate gently to `0.750` and a stronger `Beta(6, 6)` prior pulls it to `0.650`. For Gaussian regression, a tighter prior variance `τ² = 0.5` increases the Ridge penalty to `λ = 2.0`. [src:murphy-pml] [src:cmu-10601]
```

## Trace

```quarry-trace
caption: Map common probabilistic assumptions to their ML loss and penalty [src:murphy-pml]
columns:
- Distribution
- Likelihood loss or MAP penalty
- Effect
rows:
- cells:
  - Gaussian noise
  - MSE loss
  - Squared error around conditional mean
  text: Maximizing log-likelihood under independent, zero-mean Gaussian errors with a common fixed variance minimizes the sum of squared residuals. [src:cs229]
- cells:
  - Bernoulli likelihood
  - Binary cross-entropy
  - Log-loss over predicted class probabilities
  text: Negative log-likelihood of binary labels gives logistic regression's convex loss. [src:murphy-pml]
- cells:
  - Gaussian weight prior
  - L2 Ridge penalty
  - Smoothly shrinks correlated weights
  text: Larger prior variance `τ²` means weaker regularization `λ = σ² / τ²`. [src:cmu-10601]
- cells:
  - Laplace weight prior
  - L1 Lasso penalty
  - Produces sparse zero weights
  text: The sharp peak of `exp(−|w|/b)` at zero concentrates posterior modes on axes. [src:murphy-pml]
```

## The trap

Multiplying raw probabilities `∏ P(y_i | x_i)` across thousands of rows immediately underflows 64-bit floats to `0.0` (since `0.5^1100 == 0.0` in IEEE-754). Always work in log-space (`∑ log P(y_i | x_i)`), and remember that MAP returns a single point estimate (the posterior mode) rather than full Bayesian posterior uncertainty. [src:murphy-pml] [src:cs229]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/gaussian-prior-ridge
  q: In linear regression with Gaussian noise variance `σ²`, what prior on weights `w` makes MAP estimation mathematically identical to Ridge regression?
  a: A zero-mean isotropic Gaussian prior `w_j ~ N(0, τ²)`, yielding Ridge penalty `λ = σ² / τ²`.
  why: Taking `−log P(w)` of a Gaussian density produces a quadratic `w_j² / (2 τ²)` term.
  cite: murphy-pml
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/why-log-likelihood
  q: Why do MLE (maximizing the log-likelihood sum) and MAP (maximizing the log-likelihood sum plus the log-prior) work in log-space instead of multiplying raw probabilities?
  a: The logarithm is strictly increasing (preserving the exact argmax) while converting the joint likelihood product into a numerically stable sum (and for MAP, turning the posterior product into a log-likelihood sum plus the log-prior).
  why: Multiplying thousands of probabilities underflows floating-point arithmetic to zero, whereas summing log-probabilities (plus `log P(θ)` for MAP) stays numerically stable.
  cite: cs229
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/large-n-map-mle
  q: What happens to the gap between a MAP estimate and an MLE estimate as the training sample size `n` grows very large?
  a: In regular, identifiable models with a fixed prior that is smooth and positive near the true parameter, the gap tends to zero because the log-likelihood sums `n` terms while the fixed log-prior stays constant.
  why: When the prior gives positive density around the true parameter, accumulating data evidence outweighs the fixed prior in the large-sample limit.
  cite: cmu-10601
```
