---
id: "75a21580-0e5b-5621-b65d-03e943220730"
slug: linear-regression-and-gradient-descent
title: Linear regression and descent
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent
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
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Supervised Learning and Linear Regression'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Linear Neural Networks for Regression'
    url: https://d2l.ai/
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
---

# Linear regression and descent

## In plain words

**Linear regression** predicts a continuous target as an affine combination of features: `y_hat = X w + b`, where each weight `w_j` measures how much the prediction changes per unit increase in feature `j`. Training chooses `w` and `b` to minimize a **loss function**: **Mean Squared Error (MSE)** penalizes large residuals quadratically (`(1/n) ∑ (y_hat − y)²`), **RMSE** returns MSE to the target's units, **MAE** applies a linear absolute penalty, **Huber loss** behaves quadratically near zero and linearly in the tails, and **R²** reports the fraction of target variance explained. [src:islp] [src:cs229]

For moderate feature counts `p`, minimizing MSE yields the closed-form **normal equations** `(X^T X) w = X^T y`, solved via QR or SVD factorization rather than forming an explicit inverse. Forming the `p × p` matrix `X^T X` takes `O(n p²)` time and `O(p²)` storage, and factoring it takes `O(p³)` time, while full-batch passes grow expensive per step when row count `n` reaches millions. On datasets with millions of rows and thousands of features, iterative **mini-batch SGD** streams batches of `b` rows in `O(b p)` time per step and `O(b p + p)` working memory independent of `n` without forming `X^T X`, stepping downhill along loss partial derivatives (`w ← w − α · grad`). [src:cs229] [src:d2l]

**Batch gradient descent** averages gradients across all `n` rows per update, **stochastic gradient descent (SGD)** updates from one random row, and **mini-batch SGD** averages over 32 to 256 rows in constant memory per batch while using vectorized matrix operations. Plotting **residuals** (`y − y_hat`) against predictions reveals patterns that aggregate metrics hide: curved arches indicate nonlinearity, isolated spikes indicate outliers, and funnel shapes indicate changing variance. [src:d2l] [src:islp]

## Picture

```quarry-visual
caption: In this chart, the well-tuned learning rate α lowers MSE quickly, a tiny α decreases slowly, and the oversized α raises MSE from 100 to 165 over five epochs. [src:d2l]
alt: 'A line chart of MSE loss over training epochs 0 to 5 for three learning rates: well-tuned α drops from 100 to 4, tiny α moves from 100 to 68, and oversized α climbs from 100 to 165. [src:d2l]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Gradient descent loss by step size
      data:
        values:
        - epoch: 0
          loss: 100
          lr: Good lr
        - epoch: 1
          loss: 45
          lr: Good lr
        - epoch: 2
          loss: 20
          lr: Good lr
        - epoch: 3
          loss: 10
          lr: Good lr
        - epoch: 4
          loss: 6
          lr: Good lr
        - epoch: 5
          loss: 4
          lr: Good lr
        - epoch: 0
          loss: 100
          lr: Tiny lr
        - epoch: 1
          loss: 92
          lr: Tiny lr
        - epoch: 2
          loss: 85
          lr: Tiny lr
        - epoch: 3
          loss: 79
          lr: Tiny lr
        - epoch: 4
          loss: 73
          lr: Tiny lr
        - epoch: 5
          loss: 68
          lr: Tiny lr
        - epoch: 0
          loss: 100
          lr: Large lr
        - epoch: 1
          loss: 112
          lr: Large lr
        - epoch: 2
          loss: 124
          lr: Large lr
        - epoch: 3
          loss: 138
          lr: Large lr
        - epoch: 4
          loss: 150
          lr: Large lr
        - epoch: 5
          loss: 165
          lr: Large lr
      mark: line
      encoding:
        x:
          field: epoch
          type: quantitative
          title: Epoch
        "y":
          field: loss
          type: quantitative
          title: MSE loss
        color:
          field: lr
          type: nominal
  alt: 'A line chart of MSE loss over training epochs 0 to 5 for three learning rates: well-tuned α drops from 100 to 4, tiny α moves from 100 to 68, and oversized α climbs from 100 to 165. [src:d2l]'
```

![A line chart of MSE loss over training epochs 0 to 5 for three learning rates: well-tuned α drops from 100 to 4, tiny α moves from 100 to 68, and oversized α climbs from 100 to 165.](./assets/diagrams/linear-regression-and-gradient-descent-picture-1.svg)

## Why it works

Gradient-based learners, from logistic regression to large transformers, optimize parameters using the same partial-derivative descent update introduced here on a convex quadratic loss. [src:d2l] Comparing MSE against MAE and inspecting residual plots shows how individual large residuals affect the fitted line and where errors depart from a linear trend. [src:islp]

## The rule

Match the regression loss to error sensitivity (MSE/RMSE for squared error, MAE or Huber for linear tail penalties on large residuals), standardize multi-scale numeric features before gradient descent, and inspect residual plots alongside R². [src:islp] [src:d2l]

## How to do it

1. Fit a simple baseline (predicting the training mean) first so RMSE and R² have a clear reference point. [src:islp]
2. Compute the closed-form least-squares fit with `np.linalg.lstsq` or `LinearRegression` when `X` fits comfortably in memory. [src:cs229]
3. For iterative optimization, derive MSE gradients `grad_w = (2/n) X^T (X w + b − y)` and `grad_b = (2/n) ∑ (X w + b − y)`. [src:d2l]
4. Tune learning rate `α` on a logarithmic grid (`1e-4` to `1e-1`) while watching loss drop smoothly without oscillation. [src:d2l]
5. Plot residuals (`y − y_hat`) against `y_hat` to verify roughly flat scatter around zero with no curved pattern. [src:islp]

## Worked example

```quarry-example
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/ols-and-one-gd-step
  title: Compare exact least squares against one batch gradient descent step in NumPy
  code: |-
    import numpy as np

    x = np.array([1.0, 2.0, 3.0, 4.0])
    y = np.array([2.0, 5.0, 7.0, 10.0])

    # Exact least squares via design matrix [x, 1]
    A = np.column_stack([x, np.ones_like(x)])
    w_ols, b_ols = np.linalg.lstsq(A, y, rcond=None)[0]
    pred_ols = w_ols * x + b_ols
    mse_ols = np.mean((pred_ols - y) ** 2)
    mae_ols = np.mean(np.abs(pred_ols - y))

    # One batch gradient descent step from (0, 0) with lr=0.05
    w, b, lr = 0.0, 0.0, 0.05
    err = (w * x + b) - y
    mse_0 = np.mean(err ** 2)
    w -= lr * (2.0 / len(x)) * np.dot(err, x)
    b -= lr * (2.0 / len(x)) * np.sum(err)
    mse_1 = np.mean(((w * x + b) - y) ** 2)

    print(f"OLS: w={w_ols:.2f}, b={b_ols:.2f}, MSE={mse_ols:.2f}, MAE={mae_ols:.2f}")
    print(f"GD0 -> GD1: MSE {mse_0:.2f} -> {mse_1:.2f} at w={w:.3f}, b={b:.2f}")
  stdin: ""
  output: |
    OLS: w=2.60, b=-0.50, MSE=0.05, MAE=0.20
    GD0 -> GD1: MSE 44.50 -> 1.50 at w=1.825, b=0.60
  text: On this single-feature toy dataset (`x = [1, 2, 3, 4]`), exact least squares finds `w = 2.60`, `b = −0.50` with `MSE = 0.05` and `MAE = 0.20`. Starting from zero weights on the raw 1D feature, a single batch gradient descent update with `α = 0.05` moves MSE from `44.50` to `1.50` (`1.5021875`). [src:cs229] [src:d2l]
```

## Trace

```quarry-trace
caption: Compare regression losses and metrics by outlier sensitivity [src:islp]
columns:
- Metric
- Formula
- Behavior on outliers
rows:
- cells:
  - MSE / RMSE
  - Mean squared residual (and its root)
  - Heavily penalizes large errors
  text: Squaring residuals makes MSE smooth everywhere but sensitive to single extreme points. [src:islp]
- cells:
  - MAE
  - Mean absolute residual
  - Linear penalty; constant tail slope
  text: MAE averages absolute errors in the original target units; the median minimizes absolute loss for a constant prediction, and an arbitrarily large residual can still make MAE arbitrarily large. [src:islp]
- cells:
  - Huber loss
  - Quadratic near 0, linear past δ
  - Quadratic core with linear tail slope
  text: Huber combines MSE's smooth gradient near zero with MAE's bounded gradient magnitude on extreme residuals. [src:d2l]
- cells:
  - R²
  - "1 − SSR / SST (for SST > 0) [src:islp]"
  - Scale-free variance explained
  text: With SSR the residual sum of squares and SST > 0, R² compares model MSE directly against a constant mean predictor (`R² = 0`). [src:islp]
```

## The trap

Running gradient descent on unscaled features, such as square footage in thousands beside bedroom count from 1 to 5, stretches the MSE contours into a narrow ravine, requiring a tiny learning rate that zigzags slowly. Standardize multi-scale numeric inputs before gradient descent, and inspect residual plots because a high R² alone does not rule out a curved relationship. [src:d2l] [src:islp]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/mse-vs-mae-outliers
  q: Your housing dataset contains a few extreme luxury mansions with noisy labels. Why might Huber or MAE loss be preferable to MSE?
  a: MSE squares residuals, so a handful of extreme errors dominate the gradient and pull predictions away from typical homes, whereas MAE and Huber bound large-error gradient magnitude.
  why: Linear tail penalties keep the gradient magnitude bounded for extreme residuals instead of growing linearly with residual size.
  cite: islp
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/gd-overshoot
  q: During gradient descent on a convex MSE objective, training loss increases every epoch and soon overflows to `NaN`. What is the first fix to try?
  a: Reduce the learning rate `α` (and verify that input features are standardized), because steps are overshooting across the minimum.
  why: On a quadratic surface, step sizes above `2 / L_max` amplify distance from the minimum on every update.
  cite: d2l
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/normal-eq-vs-sgd
  q: Why do practitioners use mini-batch SGD instead of the closed-form normal equations when training on tens of millions of rows and thousands of features?
  a: Forming the `p × p` matrix `X^T X` takes `O(n p²)` time and `O(p²)` storage, and factoring it takes `O(p³)` time, while full-batch passes are expensive per step for large `n`. Mini-batch SGD instead streams batches of `b` rows in `O(b p)` time per step and `O(b p + p)` working memory independent of `n`, without forming `X^T X`.
  why: Mini-batch updates stream through rows incrementally without building or factoring `X^T X` while still using vectorized matrix operations.
  cite: cs229
```
