---
id: c7bbe7d6-d913-5b01-8d71-b9c503bb540f
slug: bias-variance-regularization-and-cv
title: Bias, variance, and Ridge/Lasso
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: murphy-pml
    publisher: MIT Press
    title: 'Probabilistic Machine Learning: An Introduction (Book 1)'
    url: https://probml.github.io/pml-book/book1.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 4.0
  - id: sklearn-cv
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Cross-Validation and Linear Models'
    url: https://scikit-learn.org/stable/modules/cross_validation.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Bias, variance, and Ridge/Lasso

## In plain words

Expected squared error on an unseen point splits into three terms: `E[(y − f_hat(x))²] = Bias² + Variance + Irreducible Noise`. An overly simple model has **high bias (underfitting)**: both training and validation error stay high relative to the task baseline because it cannot represent the true pattern. An overly complex model has **high variance (overfitting)**: training error drops near zero while validation error rises because the fit tracks sample-specific noise. [src:islp] [src:murphy-pml]

**Regularization** adds a weight-norm penalty to the squared-error loss to shrink parameter magnitudes. In the sum-of-squares form used by scikit-learn, **L2 regularization (Ridge)** minimizes `SSE + λ ∑ w_j²` (yielding the normal equations `(X^T X + λ I) w = X^T y`, where `X^T X + λ I` is strictly invertible for `λ > 0`), shrinking correlated weights toward zero. **L1 regularization (Lasso)** adds `λ ∑ |w_j|` (for example `0.5 · SSE + λ ∑ |w_j|`), whose sharp corners on the coordinate axes drive small weights to **exact zero**. Leave the intercept `b` unpenalized so the penalty acts on feature slopes rather than shrinking the baseline target mean, and standardize features first so `λ` applies the same scale to every column. [src:islp] [src:sklearn-cv]

To select `λ` across multiple validation splits, use **k-fold cross-validation**: partition the training set into `k` equal folds (commonly 5 or 10), fit the full preprocessing-plus-model pipeline on `k − 1` folds, score on the remaining fold, rotate through all `k` folds, and average the validation scores. [src:sklearn-cv]

## Picture

```quarry-visual
caption: Training error falls with complexity while validation error forms a U-curve. [src:islp]
alt: A two-series line chart showing Train error dropping monotonically from 42 to 3 as polynomial degree grows from 1 to 6, while Validation error forms a U-curve falling from 45 to a minimum of 14 at degree 3 then rising to 38 at degree 6. [src:islp]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Bias-variance U-curve by degree
      data:
        values:
        - deg: 1
          err: 42
          split: Train
        - deg: 2
          err: 22
          split: Train
        - deg: 3
          err: 11
          split: Train
        - deg: 4
          err: 7
          split: Train
        - deg: 5
          err: 4
          split: Train
        - deg: 6
          err: 3
          split: Train
        - deg: 1
          err: 45
          split: Validation
        - deg: 2
          err: 24
          split: Validation
        - deg: 3
          err: 14
          split: Validation
        - deg: 4
          err: 18
          split: Validation
        - deg: 5
          err: 27
          split: Validation
        - deg: 6
          err: 38
          split: Validation
      mark: line
      encoding:
        x:
          field: deg
          type: quantitative
          title: Model complexity (degree)
        "y":
          field: err
          type: quantitative
          title: Error
        color:
          field: split
          type: nominal
  alt: A two-series line chart showing Train error dropping monotonically from 42 to 3 as polynomial degree grows from 1 to 6, while Validation error forms a U-curve falling from 45 to a minimum of 14 at degree 3 then rising to 38 at degree 6. [src:islp]
```

![A two-series line chart showing Train error dropping monotonically from 42 to 3 as polynomial degree grows from 1 to 6, while Validation error forms a U-curve falling from 45 to a minimum of 14 at degree 3 then rising to 38 at degree 6.](./assets/diagrams/bias-variance-regularization-and-cv-picture-1.svg)

## Why it works

Tuning choices in machine learning, including polynomial degree, tree depth, Ridge penalty `λ`, and dropout rate, shift the tradeoff between bias and variance. [src:islp] Running k-fold cross-validation over a `Pipeline` compares validation error across candidate settings without touching the sealed test set. [src:sklearn-cv]

## The rule

Standardize features before Ridge or Lasso, keep the intercept unpenalized, tune `λ` on a log scale inside k-fold cross-validation wrapping the entire preprocessing pipeline, and pick the simplest model near the validation minimum. [src:islp] [src:sklearn-cv]

## How to do it

1. Compare training error against validation error first: both high signals bias (underfitting), whereas low train and high validation signals variance (overfitting). [src:islp]
2. Choose Ridge (`L2`) when many correlated features each carry small signal, or Lasso (`L1`) / Elastic Net when you want sparse zeroed weights. [src:murphy-pml]
3. Place `StandardScaler` inside a `Pipeline` ahead of `Ridge` or `Lasso` so cross-validation refits scaling inside every fold. [src:sklearn-cv]
4. Search regularization strength `α` (named `alpha` in scikit-learn) across orders of magnitude such as `[0.01, 0.1, 1, 10, 100]` using 5-fold CV. [src:sklearn-cv]
5. Refit the winning hyperparameter on the combined training set and check generalization once on the sealed test split. [src:islp]

## Worked example

```quarry-example
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/ridge-and-lasso-shrinkage
  title: Observe exact Ridge L2 shrinkage and Lasso L1 sparsity on one centered feature [src:islp]
  code: |-
    import numpy as np

    x = np.array([-1.0, 1.0])
    y = np.array([-2.0, 2.0])
    xtx = np.dot(x, x)   # 2.0
    xty = np.dot(x, y)   # 4.0

    for lam in (0, 2, 6):
        w_ridge = xty / (xtx + lam)
        print(f"Ridge lam={lam}: w={w_ridge:.2f}")

    # Soft-thresholding for 0.5 * sum((y - w*x)^2) + lam * |w|
    for lam in (0, 2, 4):
        w_lasso = np.sign(xty) * max(0.0, abs(xty) - lam) / xtx
        print(f"Lasso lam={lam}: w={w_lasso:.2f}")
  stdin: ""
  output: |
    Ridge lam=0: w=2.00
    Ridge lam=2: w=1.00
    Ridge lam=6: w=0.50
    Lasso lam=0: w=2.00
    Lasso lam=2: w=1.00
    Lasso lam=4: w=0.00
  text: Under the sum-of-squares Ridge objective (`SSE + λ w²`), increasing `λ` shrinks `w = x^T y / (x^T x + λ)` smoothly toward zero (`2.00 → 1.00 → 0.50`) without hitting zero. Under `0.5 · SSE + λ |w|`, Lasso subtracts a constant threshold and sets `w` to exact `0.00` once `λ ≥ |x^T y| = 4`. [src:islp] [src:murphy-pml]
```

## Trace

```quarry-trace
caption: Diagnose underfitting vs overfitting and select the matching penalty [src:islp]
columns:
- Symptom
- Diagnosis
- First remedy
rows:
- cells:
  - Train high, Val high
  - Possible high bias (underfitting)
  - Add informative features or capacity; lower λ
  text: High training and validation errors can reflect high bias (where adding more rows of the same features cannot fix a rigid model class) or irreducible noise. [src:islp]
- cells:
  - Train low, Val high
  - Possible high variance (overfitting)
  - Increase λ, simplify model, or add training data
  text: A wide train-validation gap can indicate overfitting to training noise, though a distribution shift between splits can also produce a gap. [src:islp]
- cells:
  - Correlated features
  - Collinear unstable weights
  - Use Ridge (L2) to share weight smoothly
  text: L2 stabilizes `(X^T X + λ I)` so correlated predictors shrink together rather than oscillating. [src:murphy-pml]
- cells:
  - Many irrelevant columns
  - Noise features dilute fit
  - Use Lasso (L1) or Elastic Net for sparsity
  text: The L1 diamond constraint corners can set small coefficients to exact zero, though Lasso can still retain some irrelevant predictors. [src:islp]
```

## The trap

Applying Ridge or Lasso to unstandardized features silently penalizes small-unit columns far less than large-unit columns: changing a feature from meters to millimeters scales its weight by 1,000 and its squared penalty by 1,000,000. Always standardize features inside each cross-validation fold before penalizing weights. [src:islp] [src:sklearn-cv]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/l1-vs-l2-sparsity
  q: Why does Lasso (L1) drive weak feature weights to exact zero while Ridge (L2) shrinks them close to zero without eliminating them?
  a: The L1 penalty has a constant-slope kink at zero (diamond constraint corners on the coordinate axes), whereas L2's gradient `2 λ w` vanishes as `w` approaches zero.
  why: Because L1 keeps pulling weights toward zero with constant force all the way to the axis, small coefficients snap to exact zero.
  cite: islp
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/cv-leakage
  q: You impute missing values on the full training set, then run 5-fold cross-validation to tune `Ridge(alpha=...)`. What subtle error remains?
  a: Each validation fold's missing values were imputed using statistics that included that same validation fold, causing fold-level data leakage.
  why: Wrapping imputation and scaling inside a `Pipeline` passed to `cross_val_score` refits them strictly on each 4-fold training split.
  cite: sklearn-cv
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/high-bias-fix
  q: A linear regression has a training MSE of 38 and a validation MSE of 40 on a task where a known baseline reaches an MSE of 5. Should you increase the Ridge penalty `λ` to close that error gap?
  a: No. Both training and validation MSE sit far above the baseline of 5 with a narrow gap, indicating possible high bias (underfitting). Increasing `λ` shrinks weights further and cannot lower training squared error; add richer features or nonlinear capacity instead.
  why: A stronger Ridge penalty increases bias to trade off variance, which targets overfitting rather than high training and validation MSE relative to the baseline.
  cite: murphy-pml
```
