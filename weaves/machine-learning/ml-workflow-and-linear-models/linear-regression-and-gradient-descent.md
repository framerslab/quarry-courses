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
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 2.1 Linear Regression'
    url: https://d2l.ai/chapter_linear-regression/linear-regression.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-gradient-descent
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 9.1 Landscapes and Gradient Descent'
    url: https://d2l.ai/chapter_optimization/gd.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: google-loss
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Linear regression: Loss'
    url: https://developers.google.com/machine-learning/crash-course/linear-regression/loss
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-gradient-descent
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Linear regression: Gradient descent'
    url: https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-hyperparameters
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Linear regression: Hyperparameters'
    url: https://developers.google.com/machine-learning/crash-course/linear-regression/hyperparameters
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: sklearn-model-evaluation
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.4. Metrics and scoring: quantifying the quality of predictions'
    url: https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "3.4.6. Regression metrics"
  - id: sklearn-linear-model
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.1. Linear Models'
    url: https://scikit-learn.org/stable/modules/linear_model.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.1.1. Ordinary Least Squares"
  - id: toronto-csc421
    publisher: University of Toronto
    title: 'CSC421 Lecture 7: Optimization (Roger Grosse)'
    url: https://www.cs.toronto.edu/~rgrosse/courses/csc421_2019/readings/L07%20Optimization.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cs231n-optimization
    publisher: Stanford University
    title: 'CS231n Deep Learning for Computer Vision: Optimization'
    url: https://cs231n.github.io/optimization-1/#gd
    accessed: "2026-12-24"
    license: All rights reserved
    section: Gradient Descent
  - id: cmu-stochastic-gd
    publisher: Carnegie Mellon University
    title: 'Convex Optimization 10-725: Stochastic Gradient Descent (Ryan Tibshirani)'
    url: https://www.stat.cmu.edu/~ryantibs/convexopt/lectures/stochastic-gd.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: d2l-hyperopt
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 29.1 What Is Hyperparameter Optimization?'
    url: https://d2l.ai/chapter_hyperparameter-optimization/hyperopt-intro.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "29.1.1.2 The Configuration Space"
  - id: islr
    publisher: Springer / James, Witten, Hastie and Tibshirani
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "3.1.3 Assessing the Accuracy of the Model and 3.3.3 Potential Problems"
  - id: nist-residuals
    publisher: National Institute of Standards and Technology (NIST)
    title: 'NIST/SEMATECH e-Handbook of Statistical Methods: 5.2.4. Are the model residuals well-behaved?'
    url: https://www.itl.nist.gov/div898/handbook/pri/section2/pri24.htm
    accessed: "2026-12-24"
    license: NIST public information
  - id: nist-model-fit
    publisher: National Institute of Standards and Technology (NIST)
    title: 'NIST/SEMATECH e-Handbook of Statistical Methods: 4.4.4. How can I tell if a model fits my data?'
    url: https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm
    accessed: "2026-12-24"
    license: NIST public information
---

# Linear regression and descent

## In plain words

**Linear regression** predicts a continuous target as an affine function of the features: `y_hat = X w + b`, where each weight `w_j` measures how much the prediction changes per unit increase in feature `j` when the other features stay fixed. Training chooses `w` and `b` to minimize a **loss function**: **Mean Squared Error (MSE)** penalizes large residuals quadratically (`(1/n) ∑ (y_hat − y)²`), **MAE** applies a linear absolute penalty, and **Huber loss** behaves quadratically near zero and linearly in the tails. [src:d2l] [src:google-loss] To report the fit, **RMSE** returns MSE to the target's units, and **R²** compares the squared error with that of always predicting the mean of the scored targets. [src:sklearn-model-evaluation]

For moderate feature counts `p`, minimizing MSE has a closed form. For this closed form only, give `X` an extra column of ones (counted in `p`), so that `b` becomes the last entry of `w`. The best weights then satisfy the **normal equations** `(X^T X) w = X^T y`. Libraries solve the problem by QR or SVD factorization rather than forming an explicit inverse. Forming the `p × p` matrix `X^T X` takes `O(n p²)` time and `O(p²)` storage, and factoring it takes `O(p³)` time, while full-batch passes grow expensive per step when row count `n` reaches millions. [src:d2l] On datasets with millions of rows and thousands of features, iterative **mini-batch SGD** streams batches of `m` rows in `O(m p)` time per step, a cost that does not depend on `n`. It can save a lot of memory compared with a full pass and never forms `X^T X`. Each step goes against the gradient of that batch's loss (`w ← w − α · grad`), so a single step can raise the loss on the full data. [src:d2l] [src:cmu-stochastic-gd]

**Batch gradient descent** averages gradients across all `n` rows per update, **stochastic gradient descent (SGD)** updates from one random row, and **mini-batch SGD** averages over a small batch, often 32 to 256 rows, whose size is often set by the memory available, while using vectorized matrix operations. [src:toronto-csc421] [src:cs231n-optimization] Plotting **residuals** (`y − y_hat`) against predictions can reveal patterns that aggregate metrics hide: curved arches suggest nonlinearity, isolated spikes suggest outliers, and funnel shapes suggest changing variance. [src:islr] [src:nist-model-fit]

## Picture

```quarry-visual
caption: In this chart, the well-tuned learning rate α lowers MSE quickly, a tiny α lowers it slowly, and the oversized α raises MSE from 100 to 165 over five epochs.
alt: 'A line chart of MSE loss over training epochs 0 to 5 for three learning rates: well-tuned α drops from 100 to 4, tiny α moves from 100 to 68, and oversized α climbs from 100 to 165.'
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
  alt: 'A line chart of MSE loss over training epochs 0 to 5 for three learning rates: well-tuned α drops from 100 to 4, tiny α moves from 100 to 68, and oversized α climbs from 100 to 165.'
```

![A line chart of MSE loss over training epochs 0 to 5 for three learning rates: well-tuned α drops from 100 to 4, tiny α moves from 100 to 68, and oversized α climbs from 100 to 165.](./assets/diagrams/linear-regression-and-gradient-descent-picture-1.svg)

## Why it works

Gradient-based learners, from logistic regression to large transformers, build on the downhill update introduced here. [src:d2l-gradient-descent] [src:cmu-stochastic-gd] Fitting once with MSE and once with MAE can show whether a few large errors pull the line, and a residual plot shows where errors depart from a linear trend. [src:google-loss] [src:nist-residuals]

## The rule

Use MSE when large errors should count most, and MAE or Huber to limit their pull. [src:google-loss] [src:d2l] Standardize multi-scale features before gradient descent, [src:toronto-csc421] and inspect residual plots alongside R². [src:nist-model-fit]

## How to do it

1. Fit a simple baseline (predicting the training mean) first so RMSE and R² have a clear reference point. Its R² is 0 on training rows whose targets vary, and it can fall below 0 on other rows. [src:sklearn-model-evaluation]
2. Compute the closed-form least-squares fit with `np.linalg.lstsq` or `LinearRegression` when `X` fits comfortably in memory. [src:d2l] [src:sklearn-linear-model]
3. For iterative optimization, use the original `X`, without a column of ones, and keep `b` apart. The MSE gradients are `grad_w = (2/n) X^T (X w + b − y)` and `grad_b = (2/n) ∑ (X w + b − y)`. [src:google-gradient-descent]
4. Tune learning rate `α` on a logarithmic grid (`1e-4` to `1e-1`) while watching loss drop smoothly without oscillation. [src:d2l-hyperopt] [src:google-hyperparameters]
5. Plot residuals (`y − y_hat`) against `y_hat` to verify roughly flat scatter around zero with no curved pattern. [src:nist-residuals]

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
  text: On this single-feature toy dataset (`x = [1, 2, 3, 4]`), exact least squares finds `w = 2.60`, `b = −0.50` with `MSE = 0.05` and `MAE = 0.20`. Starting from zero weights on the raw 1D feature, a single batch gradient descent update with `α = 0.05` moves MSE from `44.50` to `1.50` (`1.5021875`).
```

## Trace

```quarry-trace
caption: Compare regression losses and metrics by outlier sensitivity
columns:
- Metric
- Formula
- Behavior on outliers
rows:
- cells:
  - MSE / RMSE
  - Mean squared residual (and its root)
  - Heavily penalizes large errors
  text: Squaring residuals often makes MSE smoother to optimize, but a single extreme point can dominate the fit. [src:d2l] [src:google-loss]
- cells:
  - MAE
  - Mean absolute residual
  - Linear penalty; constant tail slope
  text: MAE averages absolute errors in the original target units; the median minimizes absolute loss for a constant prediction, and an arbitrarily large residual can still make MAE arbitrarily large. [src:google-loss] [src:d2l]
- cells:
  - Huber loss
  - Quadratic near 0, linear past δ
  - Quadratic core; linear tail with constant slope
  text: Huber combines MSE's smooth curve near zero with a tail whose slope stays bounded, as MAE's does. [src:d2l]
- cells:
  - R²
  - "1 − SSR / SST (for SST > 0) [src:sklearn-model-evaluation]"
  - Scale-free comparison with a mean predictor; sensitive to outliers, since residuals are squared [src:islr]
  text: With SSR the residual sum of squares and SST > 0, R² compares the model's MSE with that of a constant prediction, the mean of the scored targets, which gets `R² = 0`. [src:sklearn-model-evaluation]
```

## The trap

Running gradient descent on unscaled features, such as square footage in thousands beside bedroom count from 1 to 5, stretches the MSE contours into a narrow ravine: the steep direction limits the learning rate, so progress along the shallow direction is slow. Standardize multi-scale numeric inputs before gradient descent, [src:toronto-csc421] and inspect residual plots because a high R² alone does not rule out a curved relationship. [src:nist-model-fit]

## Quick checks

```quarry-quick
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/mse-vs-mae-outliers
  q: Your housing dataset contains a few extreme luxury mansions with noisy labels. Why might Huber or MAE loss be preferable to MSE?
  a: MSE squares residuals, so a handful of extreme errors can dominate the fit and pull predictions away from typical homes. MAE and Huber grow only linearly in the tails, so each extreme error pulls less.
  why: For MAE and Huber the slope of the loss against the residual stays bounded, while for MSE it grows with the residual.
  cite: d2l
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/gd-overshoot
  q: During gradient descent on a convex MSE objective, training loss increases every epoch and soon becomes `inf` or `NaN`. What is the first fix to try?
  a: Reduce the learning rate `α` (and verify that input features are standardized), because a step that is too large jumps past the minimum and can land farther away.
  why: On a quadratic surface, a step size above `2 / L_max`, where `L_max` is the largest curvature, makes any error along that steepest direction grow at every full-batch update.
  cite: d2l-gradient-descent
- id: machine-learning/ml-workflow-and-linear-models/linear-regression-and-gradient-descent/normal-eq-vs-sgd
  q: Why do practitioners use mini-batch SGD instead of the closed-form normal equations when training on tens of millions of rows and thousands of features?
  a: Forming the `p × p` matrix `X^T X` takes `O(n p²)` time and `O(p²)` storage, and factoring it takes `O(p³)` time, while full-batch passes are expensive per step for large `n`. Mini-batch SGD instead streams batches of `m` rows in `O(m p)` time per step, a cost that does not depend on `n`, without forming `X^T X`.
  why: The batch size sets the cost of a step, so a larger dataset means more steps per pass, not slower steps.
  cite: d2l
```
