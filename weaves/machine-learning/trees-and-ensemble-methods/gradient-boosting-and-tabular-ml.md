---
id: "43864e3d-0c1d-58e9-9a8e-51d41abe4acf"
slug: gradient-boosting-and-tabular-ml
title: Gradient boosting on tabular data
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml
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
  - id: sklearn-ens
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Gradient Boosted Trees'
    url: https://scikit-learn.org/stable/modules/ensemble.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: fastai
    publisher: fast.ai
    title: 'Practical Deep Learning for Coders: Tabular Modeling and Ensembles'
    url: https://course.fast.ai/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Gradient boosting on tabular data

## In plain words

While Random Forests train deep bootstrap trees in parallel to reduce **variance**, **boosting** trains shallow trees **sequentially** to reduce **bias**. Early **AdaBoost** up-weights misclassified rows after every round; **Gradient Boosted Decision Trees (GBDTs)** generalize this idea to any differentiable loss `L(y, F(x))` by fitting each new shallow tree `h_m(x)` to the **negative gradient (pseudo-residuals)** of the current ensemble predictions: `F_m(x) = F_{m−1}(x) + α · h_m(x)`. Under half-squared-error loss `(1/2)(y − F)²`, the negative gradient is the residual `y − F_{m−1}(x)`. [src:islp] [src:sklearn-ens]

The **learning rate (shrinkage)** `α` (commonly `0.01` to `0.1`) scales each tree's contribution so the ensemble updates in small increments. Modern implementations, including **XGBoost** (in histogram mode), **LightGBM**, and scikit-learn's `HistGradientBoosting`, bin continuous features into discrete histograms (such as 255 bins), accumulate gradient and Hessian totals per bin, and scan bin boundaries for split gains instead of sorting all individual values at each split. Separately, they support L2 leaf-weight regularization and native missing-value handling that learns a default branch direction at each split. [src:sklearn-ens] [src:fastai]

On medium-to-large **tabular datasets** with mixed numeric and categorical columns, GBDTs are widely used alongside linear and Random Forest baselines. Because sequential boosting can overfit as the number of trees grows, training workflows commonly pair small learning rates with **early stopping** monitored on a validation fold. [src:islp] [src:fastai]

## Picture

```quarry-visual
caption: In this chart, training error falls steadily while validation error reaches its lowest plotted value, 16, at 200 trees. [src:islp]
alt: 'A two-series line chart over boosting rounds 0 to 500: Train error falls steadily from 60 to 4, while Validation error falls from 62 to a minimum of 16 at 200 trees then climbs back to 28 at 500 trees. [src:islp]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Gradient boosting early stopping
      data:
        values:
        - trees: 0
          err: 60
          split: Train
        - trees: 100
          err: 24
          split: Train
        - trees: 200
          err: 13
          split: Train
        - trees: 300
          err: 8
          split: Train
        - trees: 400
          err: 5
          split: Train
        - trees: 500
          err: 4
          split: Train
        - trees: 0
          err: 62
          split: Validation
        - trees: 100
          err: 26
          split: Validation
        - trees: 200
          err: 16
          split: Validation
        - trees: 300
          err: 19
          split: Validation
        - trees: 400
          err: 23
          split: Validation
        - trees: 500
          err: 28
          split: Validation
      mark: line
      encoding:
        x:
          field: trees
          type: quantitative
          title: Boosting rounds (trees)
        "y":
          field: err
          type: quantitative
          title: Error
        color:
          field: split
          type: nominal
  alt: 'A two-series line chart over boosting rounds 0 to 500: Train error falls steadily from 60 to 4, while Validation error falls from 62 to a minimum of 16 at 200 trees then climbs back to 28 at 500 trees. [src:islp]'
```

![A two-series line chart over boosting rounds 0 to 500: Train error falls steadily from 60 to 4, while Validation error falls from 62 to a minimum of 16 at 200 trees then climbs back to 28 at 500 trees.](./assets/diagrams/gradient-boosting-and-tabular-ml-picture-1.svg)

## Why it works

Tabular tasks such as credit risk, churn, pricing, and fraud combine mixed numeric and categorical columns with nonlinear interactions that shallow sequential trees model directly. [src:fastai] Separating residual fitting, shrinkage, tree depth, and early stopping clarifies how each hyperparameter changes the training and validation curves. [src:islp]

## The rule

Common tabular GBDT starting points pair shallow trees (`max_depth` 3 to 6 or bounded `max_leaf_nodes`), a small learning rate (`0.03` to `0.1`), optional L2 leaf regularization, and validation-monitored early stopping, tuning tree count against validation error rather than growing trees indefinitely. [src:sklearn-ens] [src:islp]

## How to do it

1. Establish a fast linear or Random Forest benchmark first so you have a reference score for comparing boosting. [src:fastai]
2. Start with `HistGradientBoostingClassifier` / `HistGradientBoostingRegressor` (or XGBoost/LightGBM) using `learning_rate=0.05` and `early_stopping=True`. [src:sklearn-ens]
3. Control per-tree interaction depth via `max_leaf_nodes` (15 to 63) or `max_depth` (3 to 6) and `min_samples_leaf` (20 to 50). [src:sklearn-ens]
4. Add `l2_regularization` (or, in XGBoost, LightGBM, or `GradientBoostingClassifier`, row subsampling `subsample < 1.0` and feature subsampling) if training loss far outpaces validation. [src:islp]
5. Verify probability calibration and slice errors after early stopping before deploying the tabular model. [src:fastai]

## Worked example

```quarry-example
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/residual-boosting-by-hand
  title: Trace two rounds of squared-error residual boosting with shrinkage lr=0.5 [src:islp]
  code: |-
    import numpy as np

    y = np.array([10.0, 12.0, 18.0, 20.0])
    lr = 0.5
    pred = np.full_like(y, y.mean())  # Round 0: constant mean = 15.0
    print(f"Round 0: pred={pred.tolist()}, MSE={np.mean((y - pred)**2):.2f}")

    for m in (1, 2):
        resid = y - pred
        # Decision stump splitting left indices {0,1} and right indices {2,3}
        stump = np.array([resid[:2].mean(), resid[:2].mean(), resid[2:].mean(), resid[2:].mean()])
        pred = pred + lr * stump
        print(f"Round {m}: resid={resid.tolist()} -> pred={pred.tolist()}, MSE={np.mean((y - pred)**2):.2f}")
  stdin: ""
  output: |
    Round 0: pred=[15.0, 15.0, 15.0, 15.0], MSE=17.00
    Round 1: resid=[-5.0, -3.0, 3.0, 5.0] -> pred=[13.0, 13.0, 17.0, 17.0], MSE=5.00
    Round 2: resid=[-3.0, -1.0, 1.0, 3.0] -> pred=[12.0, 12.0, 18.0, 18.0], MSE=2.00
  text: Starting from the mean `15.0` (`MSE = 17.00`), each shallow stump fits the remaining residuals `[−5, −3, 3, 5]` and `[−3, −1, 1, 3]` and takes a half-step (`lr = 0.5`), cutting MSE sequentially from `17.00 → 5.00 → 2.00`. [src:islp] [src:sklearn-ens]
```

## Trace

```quarry-trace
caption: Compare Random Forests (bagging) vs Gradient Boosting (GBDTs) [src:islp]
columns:
- Property
- Random Forest
- Gradient Boosting
rows:
- cells:
  - Tree training
  - Parallel bootstrap draws
  - Sequential on negative loss gradients
  text: GBDT tree `m` fits the negative gradients of the chosen loss evaluated at the current ensemble's predictions (proportional to ordinary residuals for squared-error loss). [src:islp]
- cells:
  - Typical tree depth
  - Deep (low bias)
  - Shallow (depth 3 to 6) [src:sklearn-ens]
  text: Boosting builds complexity gradually from weak learners rather than averaging full trees. [src:islp]
- cells:
  - Primary target
  - Variance reduction
  - Bias reduction (then tune variance)
  text: GBDTs fit sequential shallow trees to reduce bias, then control variance through shrinkage, depth limits, and regularization. [src:fastai]
- cells:
  - Too many trees
  - Prediction average stabilizes
  - Can overfit without early stopping
  text: Monitor validation error with early stopping when growing large boosted ensembles. [src:sklearn-ens]
```

## The trap

Using the test set to pick the early-stopping round leaks test information into the ensemble's effective capacity (`n_iter_`), producing overly optimistic test scores. Always reserve a dedicated validation split (or inner CV fold) for early stopping, and keep the sealed test split completely outside the training loop. [src:sklearn-ens] [src:fastai]

## Quick checks

```quarry-quick
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/pseudo-residuals-mse
  q: In gradient boosting for squared-error regression, what target values does each newly added tree fit?
  a: The residuals `y − F_{m−1}(x)` (the negative gradient of `(1/2)(y − F)²` with respect to `F`) left unexplained by the existing ensemble.
  why: Adding a scaled tree trained on residuals performs functional gradient descent in prediction space.
  cite: islp
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/bagging-vs-boosting-trees
  q: Why can adding thousands of extra trees overfit a gradient boosted model even though adding extra trees rarely overfits a Random Forest?
  a: Boosting adds trees that fit the current loss gradients, so extra rounds can fit training noise, whereas a Random Forest averages additional bootstrap draws from the same tree-building procedure, stabilizing its prediction.
  why: Validation-based early stopping monitors validation error and halts boosting when validation error stops decreasing rather than growing trees indefinitely.
  cite: sklearn-ens
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/histogram-binning
  q: How do modern GBDT implementations like `HistGradientBoosting`, XGBoost (histogram mode), and LightGBM speed up split finding on large tabular datasets?
  a: They bin numeric feature values into fixed histograms (such as 255 bins), accumulate gradient and Hessian totals per bin, and scan bin boundaries for split gains instead of sorting all individual values.
  why: Scanning bin totals lowers split-finding compute and memory compared with full value sorting.
  cite: sklearn-ens
```
