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
  - id: d2l-maximum-likelihood
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 24.6 Maximum Likelihood'
    url: https://d2l.ai/chapter_mdl-probability-statistics/mdl-maximum-likelihood.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-linear-regression
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 2.1 Linear Regression'
    url: https://d2l.ai/chapter_linear-regression/linear-regression.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-softmax-regression
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 3.1 Softmax Regression'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: cs229
    publisher: Stanford University
    title: CS229 Lecture Notes
    url: https://cs229.stanford.edu/main_notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "9.4 Bayesian statistics and regularization"
  - id: cornell-cs4780
    publisher: Cornell University
    title: 'CS 4780 Lecture 12: Linear Regression'
    url: https://www.cs.cornell.edu/courses/cs4780/2022sp/notes/LectureNotes12.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: Estimating with MAP
  - id: islr
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "6.2.2 The Lasso: Bayesian Interpretation for Ridge Regression and the Lasso"
  - id: cmu-36705
    publisher: Carnegie Mellon University
    title: "36-705 Lecture Notes 24: Bayesian Inference"
    url: https://www.stat.cmu.edu/~larry/=stat705/Lecture24.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "5 Bernstein-von Mises theorem"
  - id: sklearn-linear-model
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.1. Linear Models'
    url: https://scikit-learn.org/stable/modules/linear_model.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.1.2. Ridge regression and classification and 1.1.3. Lasso"
  - id: mdn-data-types
    publisher: MDN Web Docs
    title: JavaScript data types and data structures
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures#number_type
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
    section: Number type
---

# MLE, MAP, and Gaussian priors

## In plain words

Loss functions in machine learning are not arbitrary formulas; many arise directly from **Maximum Likelihood Estimation (MLE)**. Given independent training examples `{(x_i, y_i)}`, MLE chooses parameters `θ` that maximize the joint likelihood `∏ P(y_i | x_i; θ)`, where `P` is a probability density when the target is continuous. Taking the logarithm converts products into sums without moving the maximum, so minimizing **negative log-likelihood (NLL)** yields familiar objectives: independent, zero-mean Gaussian noise `y ~ N(w^T x, σ²)` with common fixed variance gives **MSE**, and Bernoulli class labels give **binary cross-entropy**. [src:d2l-maximum-likelihood]

MLE relies purely on observed data and can overfit on small samples, for example predicting probability 1.0 after seeing three heads in three flips. **Maximum A Posteriori (MAP)** estimation applies Bayes' rule (`P(θ | D)` proportional to `P(D | θ) P(θ)`) by multiplying the likelihood by a **prior distribution** `P(θ)` encoding beliefs before seeing data. Minimizing `−log P(D | θ) − log P(θ)` turns the negative log-prior directly into a **regularization penalty**. [src:d2l-maximum-likelihood] [src:cs229]

This Bayesian view connects Ridge and Lasso to explicit priors. [src:islr] Placing independent zero-mean **Gaussian priors** `w_j ~ N(0, τ²)` on the weights adds `∑ w_j² / (2 τ²)` to negative log-likelihood. Multiplying the whole objective by `2 σ²` gives **L2 Ridge** on the sum of squared errors, `SSE + λ ∑ w_j²` with `λ = σ² / τ²`. [src:cornell-cs4780] [src:d2l-maximum-likelihood] Placing independent **Laplace priors** with density proportional to `exp(−|w_j| / b)`, which peak sharply at zero, adds `∑ |w_j| / b`, the **L1 Lasso** penalty. [src:d2l-maximum-likelihood] [src:islr] As sample size `n → ∞` in regular, identifiable models with a smooth prior that is positive near the true parameter, the log-likelihood sum grows linearly with `n` and outweighs the fixed prior. [src:d2l-maximum-likelihood] [src:cmu-36705]

## Picture

```quarry-visual
caption: With independent weight priors centered at zero and of one common scale, MAP estimation turns Gaussian priors into L2 Ridge and Laplace priors into L1 Lasso. [src:islr]
alt: 'A three-column table comparing estimators: MLE uses no prior and no penalty (matching MAP under a constant prior over the same parameter space); Ridge MAP (highlighted) uses a Gaussian prior with L2 w^2 penalty; Lasso MAP uses a Laplace prior with L1 |w| penalty.'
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
  alt: 'A three-column table comparing estimators: MLE uses no prior and no penalty (matching MAP under a constant prior over the same parameter space); Ridge MAP (highlighted) uses a Gaussian prior with L2 w^2 penalty; Lasso MAP uses a Laplace prior with L1 |w| penalty.'
```

![A three-column table comparing estimators: MLE uses no prior and no penalty (matching MAP under a constant prior over the same parameter space); Ridge MAP (highlighted) uses a Gaussian prior with L2 w^2 penalty; Lasso MAP uses a Laplace prior with L1 |w| penalty.](./assets/diagrams/mle-map-and-regularization-priors-picture-1.svg)

## Why it works

Viewing MSE and cross-entropy as negative log-likelihoods links model objectives directly to distributional assumptions, such as Poisson for counts, Laplace for heavy tails, or Bernoulli for binary outcomes. [src:d2l-maximum-likelihood] [src:d2l-linear-regression] Comparing MAP against MLE shows how a fixed prior pulls small-sample estimates toward its peak while its influence fades relative to the data term as sample size grows. [src:d2l-maximum-likelihood]

## The rule

Maximize the log-likelihood instead of a raw probability product, which can underflow. [src:d2l-maximum-likelihood] Add a log-prior term (MAP) when small samples or correlated features call for shrinkage. [src:d2l-maximum-likelihood] [src:sklearn-linear-model]

## How to do it

1. Write the conditional probability model `P(y_i | x_i; θ)` matching your target type (Gaussian for real values, Bernoulli for binary labels, Categorical for multiclass). [src:d2l-maximum-likelihood]
2. Take the negative log over all i.i.d. rows to convert the likelihood product into a numerically stable sum. [src:d2l-maximum-likelihood]
3. Add `−log P(θ)` for MAP estimation (Gaussian prior for smooth L2 shrinkage, Laplace prior for sparse L1 weights, Beta prior for Bernoulli rates). [src:d2l-maximum-likelihood]
4. For a smooth objective with an interior optimum, set the derivative with respect to `θ` to zero, or minimize with gradient descent. [src:d2l-maximum-likelihood] An L1 penalty has a corner at zero, so use a solver built for it, such as coordinate descent. [src:sklearn-linear-model]
5. Check how the MAP estimate moves with `n`. In the coin example below, a `Beta(2, 2)` prior gives its own peak, 0.5, before any flip, and the estimate approaches the MLE as flips accumulate. [src:d2l-maximum-likelihood]

## Worked example

```quarry-example
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/bernoulli-mle-vs-map
  title: Compare Bernoulli MLE against Beta-prior MAP shrinkage and Gaussian Ridge λ
  code: |-
    k, n = 8, 10
    p_mle = k / n

    # MAP mode for a Beta(a, b) prior with a, b > 1 is (k + a - 1) / (n + a + b - 2)
    for a, b in [(2, 2), (6, 6)]:
        p_map = (k + a - 1) / (n + a + b - 2)
        print(f"Beta({a},{b}) MAP: {p_map:.3f} (vs MLE {p_mle:.3f})")

    # Ridge on the sum of squared errors: noise variance sigma^2=1, prior variance tau^2=0.5
    sigma_sq, tau_sq = 1.0, 0.5
    lam = sigma_sq / tau_sq
    print(f"Equivalent Ridge penalty lambda = sigma^2 / tau^2 = {lam:.1f}")
  stdin: ""
  output: |
    Beta(2,2) MAP: 0.750 (vs MLE 0.800)
    Beta(6,6) MAP: 0.650 (vs MLE 0.800)
    Equivalent Ridge penalty lambda = sigma^2 / tau^2 = 2.0
  text: With 8 heads in 10 flips, MLE outputs `0.800`, while a weak symmetric `Beta(2, 2)` prior pulls the MAP estimate gently to `0.750` and a stronger `Beta(6, 6)` prior pulls it to `0.650`. For Gaussian regression with noise variance 1, a prior variance of `τ² = 0.5` gives Ridge on the sum of squared errors a penalty of `λ = 2.0`, and a tighter prior gives a larger one.
```

## Trace

```quarry-trace
caption: Map common probabilistic assumptions to their ML loss and penalty
columns:
- Distribution
- Likelihood loss or MAP penalty
- Effect
rows:
- cells:
  - Gaussian noise
  - MSE loss
  - Squared error around conditional mean
  text: Maximizing log-likelihood under independent, zero-mean Gaussian errors with a common fixed variance minimizes the sum of squared residuals. [src:d2l-maximum-likelihood]
- cells:
  - Bernoulli likelihood
  - Binary cross-entropy
  - Log-loss over predicted class probabilities
  text: Negative log-likelihood of binary labels gives logistic regression's convex loss. [src:d2l-softmax-regression]
- cells:
  - Gaussian weight prior
  - L2 Ridge penalty
  - Shrinks weights smoothly toward zero
  text: 'Larger prior variance `τ²` means weaker regularization: on the sum of squared errors, `λ = σ² / τ²`. [src:cornell-cs4780] [src:d2l-maximum-likelihood]'
- cells:
  - Laplace weight prior
  - L1 Lasso penalty
  - Can set weights to exact zero
  text: The sharp peak of `exp(−|w|/b)` at zero can put the posterior mode at exact zero for some weights. [src:d2l-maximum-likelihood] [src:islr]
```

## The trap

Multiplying raw probabilities `∏ P(y_i | x_i)` across thousands of rows can underflow 64-bit floats to `0.0` (for example, `0.5^1100` evaluates to `0.0`). [src:d2l-maximum-likelihood] [src:mdn-data-types] Always work in log-space (`∑ log P(y_i | x_i)`), and remember that MAP returns a single point estimate (the posterior mode) rather than full Bayesian posterior uncertainty. [src:d2l-maximum-likelihood]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/gaussian-prior-ridge
  q: In linear regression with Gaussian noise variance `σ²`, what prior on weights `w` makes MAP estimation mathematically identical to Ridge regression?
  a: Independent zero-mean Gaussian priors with one common variance, `w_j ~ N(0, τ²)`. For Ridge on the sum of squared errors they give the penalty `λ = σ² / τ²`.
  why: Taking `−log P(w)` gives `∑ w_j² / (2 τ²)`, and multiplying the whole objective by `2 σ²` leaves `SSE + (σ² / τ²) ∑ w_j²`.
  cite: cornell-cs4780
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/why-log-likelihood
  q: Why do MLE (maximizing the log-likelihood sum) and MAP (maximizing the log-likelihood sum plus the log-prior) work in log-space instead of multiplying raw probabilities?
  a: The logarithm is strictly increasing (preserving the exact argmax) while converting the joint likelihood product into a numerically stable sum (and for MAP, turning the posterior product into a log-likelihood sum plus the log-prior).
  why: For example, 1,100 factors of 0.5 multiply to `0.0` in 64-bit floats, while the sum of their logs is about −762.
  cite: d2l-maximum-likelihood
- id: machine-learning/probabilistic-and-linear-classifiers/mle-map-and-regularization-priors/large-n-map-mle
  q: What happens to the gap between a MAP estimate and an MLE estimate as the training sample size `n` grows very large?
  a: In regular, identifiable models with a fixed prior that is smooth and positive near the true parameter, the gap tends to zero because the log-likelihood sums `n` terms while the fixed log-prior stays constant.
  why: The log-likelihood is `n` times an average over rows, so the prior's share of the objective shrinks like `1 / n`.
  cite: d2l-maximum-likelihood
```
