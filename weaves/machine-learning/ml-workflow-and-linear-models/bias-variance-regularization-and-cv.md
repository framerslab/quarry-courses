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
  - id: d2l-generalization
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 2.6 Generalization'
    url: https://d2l.ai/chapter_linear-regression/generalization.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-weight-decay
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 2.7 Weight Decay'
    url: https://d2l.ai/chapter_linear-regression/weight-decay.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: sklearn-cv
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.1. Cross-validation: evaluating estimator performance'
    url: https://scikit-learn.org/stable/modules/cross_validation.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: sklearn-linear-model
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.1. Linear Models'
    url: https://scikit-learn.org/stable/modules/linear_model.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.1.2. Ridge regression and classification to 1.1.5. Elastic-Net"
  - id: sklearn-feature-selection
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.13. Feature selection'
    url: https://scikit-learn.org/stable/modules/feature_selection.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.13.4.1. L1-based feature selection"
  - id: islr
    publisher: Springer / James, Witten, Hastie and Tibshirani
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "6.1.3 Choosing the Optimal Model, 6.2 Shrinkage Methods and 8.1 The Basics of Decision Trees"
  - id: google-overfitting
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Overfitting'
    url: https://developers.google.com/machine-learning/crash-course/overfitting/overfitting
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-ml-glossary
    publisher: Google Developers
    title: Machine Learning Glossary
    url: https://developers.google.com/machine-learning/glossary#dropout-regularization
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: dropout regularization
---

# Bias, variance, and Ridge/Lasso

## In plain words

Averaged over training sets and noise, expected squared error on an unseen point splits into three terms: `E[(y − f_hat(x))²] = Bias² + Variance + Irreducible Noise`. An overly simple model has **high bias (underfitting)**: training and validation error both stay above what a richer model could reach, because it cannot represent the true pattern. An overly complex model has **high variance (overfitting)**: training error can drop near zero while validation error rises because the fit tracks sample-specific noise. [src:d2l-generalization]

**Regularization** here adds a weight-norm penalty to the squared-error loss to shrink the weights. **L2 regularization (Ridge)** minimizes `SSE + λ ∑ w_j²`. For centered `X` and `y` its normal equations are `(X^T X + λ I) w = X^T y`, and `X^T X + λ I` is invertible for every `λ > 0`. **L1 regularization (Lasso)** adds `λ ∑ |w_j|` instead (for example `0.5 · SSE + λ ∑ |w_j|`), whose sharp corners on the coordinate axes can drive small weights to **exact zero**. In scikit-learn, `Ridge` takes this `λ` as `alpha`, while `Lasso` minimizes `SSE / (2n) + alpha ∑ |w_j|`, so its `alpha` is this Lasso `λ` divided by the row count `n`. Leave the intercept `b` unpenalized so the penalty acts on feature slopes rather than shrinking the baseline target mean, and standardize features first so one `λ` treats every column alike. [src:d2l-weight-decay] [src:sklearn-linear-model]

To select `λ` across multiple validation splits, use **k-fold cross-validation**: partition the training set into `k` folds of nearly equal size (commonly 5 or 10), fit the full preprocessing-plus-model pipeline on `k − 1` folds, score on the remaining fold, rotate through all `k` folds, and average the validation scores. For forecasting, sort the rows by time and use `TimeSeriesSplit` instead, which validates on rows that come after its training rows. It splits by position, so where one date has many rows, split the dates and keep each date's rows together. [src:sklearn-cv] [src:d2l-generalization]

## Picture

```quarry-visual
caption: In this example, training error falls with complexity while validation error forms a U-curve. [src:d2l-generalization]
alt: A two-series line chart showing Train error dropping monotonically from 42 to 3 as polynomial degree grows from 1 to 6, while Validation error forms a U-curve falling from 45 to a minimum of 14 at degree 3 then rising to 38 at degree 6.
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
  alt: A two-series line chart showing Train error dropping monotonically from 42 to 3 as polynomial degree grows from 1 to 6, while Validation error forms a U-curve falling from 45 to a minimum of 14 at degree 3 then rising to 38 at degree 6.
```

![A two-series line chart showing Train error dropping monotonically from 42 to 3 as polynomial degree grows from 1 to 6, while Validation error forms a U-curve falling from 45 to a minimum of 14 at degree 3 then rising to 38 at degree 6.](./assets/diagrams/bias-variance-regularization-and-cv-picture-1.svg)

## Why it works

Tuning choices in machine learning, including polynomial degree, tree depth, and Ridge penalty `λ`, shift the tradeoff between bias and variance. [src:d2l-generalization] [src:islr] A higher dropout rate regularizes a neural network more strongly, against overfitting. [src:google-ml-glossary] Running k-fold cross-validation over a `Pipeline` compares validation error across candidate settings without touching the sealed test set. [src:sklearn-cv]

## The rule

Standardize features before Ridge or Lasso, and keep the intercept unpenalized. [src:d2l-weight-decay] [src:sklearn-linear-model] Tune `λ` by cross-validating the whole pipeline, [src:sklearn-cv] and pick the simplest model near the validation minimum. [src:islr]

## How to do it

1. Compare training error with validation error first: both high suggests bias (underfitting), whereas low training error with high validation error suggests variance (overfitting). [src:d2l-generalization]
2. Choose Ridge (`L2`) when many correlated features each carry small signal, or Lasso (`L1`) / Elastic Net when you want sparse zeroed weights. [src:islr] [src:sklearn-linear-model]
3. Place `StandardScaler` inside a `Pipeline` ahead of `Ridge` or `Lasso` so cross-validation refits scaling inside every fold. [src:sklearn-cv] [src:sklearn-linear-model]
4. Search the penalty strength (`alpha` in scikit-learn) across orders of magnitude such as `[0.01, 0.1, 1, 10, 100]` using 5-fold CV, or `TimeSeriesSplit` on time-sorted rows for a forecast, with its `gap` (a number of rows) covering every label that looks past the cutoff. [src:sklearn-linear-model] [src:sklearn-cv]
5. Refit the model with the winning setting on all the training rows and check generalization once on the sealed test split. [src:d2l-generalization]

## Worked example

```quarry-example
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/ridge-and-lasso-shrinkage
  title: Observe exact Ridge L2 shrinkage and Lasso L1 sparsity on one centered feature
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
  text: Under the sum-of-squares Ridge objective (`SSE + λ w²`), increasing `λ` shrinks `w = x^T y / (x^T x + λ)` smoothly toward zero (`2.00 → 1.00 → 0.50`) without reaching zero. Under `0.5 · SSE + λ |w|`, Lasso subtracts a constant threshold and sets `w` to exact `0.00` once `λ ≥ |x^T y| = 4`.
```

## Trace

```quarry-trace
caption: Diagnose underfitting vs overfitting and select the matching penalty
columns:
- Symptom
- Diagnosis
- First remedy
rows:
- cells:
  - Train high, Val high
  - Possible high bias (underfitting)
  - Add informative features or capacity; lower λ
  text: High training and validation errors can reflect high bias (where adding more rows of the same features cannot fix a rigid model class) or irreducible noise. [src:d2l-generalization]
- cells:
  - Train low, Val high
  - Possible high variance (overfitting)
  - Increase λ, simplify model, or add training data
  text: A wide train-validation gap can indicate overfitting to training noise, though a distribution shift between splits can also produce a gap. [src:d2l-generalization] [src:google-overfitting]
- cells:
  - Correlated features
  - Coefficient estimates can be unstable
  - Use Ridge (L2), which tends to spread the weight
  text: Adding `λ I` to `X^T X` steadies the solution, so small changes in the data move the weights of correlated predictors less. [src:d2l-weight-decay] [src:sklearn-linear-model]
- cells:
  - Many irrelevant columns
  - Noise features can raise variance
  - Use Lasso (L1) or Elastic Net for sparsity
  text: The L1 diamond constraint corners can set small coefficients to exact zero, though Lasso can still retain some irrelevant predictors. [src:d2l-weight-decay] [src:sklearn-feature-selection]
```

## The trap

Applying Ridge to unstandardized features makes the penalty depend on the units. To give the same predictions, a feature changed from meters to millimeters needs a weight 1,000 times smaller, whose squared penalty is 1,000,000 times smaller. [src:d2l-weight-decay] [src:sklearn-linear-model] Always standardize features inside each cross-validation fold before penalizing weights. [src:sklearn-cv] [src:d2l-weight-decay]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/l1-vs-l2-sparsity
  q: Why can Lasso (L1) drive weak feature weights to exact zero, while Ridge (L2) usually only shrinks them close to zero?
  a: The L1 penalty keeps the same slope right up to zero and flips its sign there (diamond constraint corners on the coordinate axes), whereas L2's gradient `2 λ w` vanishes as `w` approaches zero.
  why: At zero, the L1 penalty can balance any loss gradient up to size `λ`, so a weak feature's weight stays exactly there.
  cite: d2l-weight-decay
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/cv-leakage
  q: You fill missing values with the median of the full training set, then run 5-fold cross-validation to tune `Ridge(alpha=...)`. What subtle error remains?
  a: 'The median was computed from all the training rows, so for every fold it carries information from the validation rows into the rows that train the model: fold-level data leakage.'
  why: Wrapping imputation and scaling inside a `Pipeline` passed to `cross_val_score` refits them strictly on each 4-fold training split.
  cite: sklearn-cv
- id: machine-learning/ml-workflow-and-linear-models/bias-variance-regularization-and-cv/high-bias-fix
  q: A linear regression has a training MSE of 38 and a validation MSE of 40 on a task where a known baseline reaches an MSE of 5. Should you increase the Ridge penalty `λ` to close that error gap?
  a: No. Both training and validation MSE sit far above the baseline of 5 with a narrow gap, indicating possible high bias (underfitting). Increasing `λ` shrinks weights further and cannot lower training squared error; add richer features or nonlinear capacity instead.
  why: A stronger Ridge penalty increases bias to trade off variance, which targets overfitting rather than high training and validation MSE relative to the baseline.
  cite: d2l-generalization
```
