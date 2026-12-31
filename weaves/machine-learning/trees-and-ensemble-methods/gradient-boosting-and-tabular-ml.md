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
  - id: sklearn-ens
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Gradient Boosted Trees'
    url: https://scikit-learn.org/stable/modules/ensemble.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: islr
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "8.2.3 Boosting"
  - id: cornell-cs4780-boosting
    publisher: Cornell University
    title: 'CS 4780 lecture note 19: Boosting'
    url: https://www.cs.cornell.edu/courses/cs4780/2018fa/lectures/lecturenote19.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: raschka-ensembles
    publisher: Sebastian Raschka, Department of Statistics, University of Wisconsin–Madison
    title: 'STAT 451: Machine Learning, Lecture Notes: 7 Ensemble Methods'
    url: https://sebastianraschka.com/pdf/lecture-notes/stat451fs20/07-ensembles__notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "7.6.2 Gradient Boosting"
  - id: xgboost-tree-methods
    publisher: XGBoost developers
    title: 'XGBoost documentation: Tree Methods'
    url: https://xgboost.readthedocs.io/en/stable/treemethod.html
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Approximated Solutions
  - id: chen-guestrin-2016
    publisher: arXiv
    title: 'XGBoost: A Scalable Tree Boosting System'
    url: https://arxiv.org/pdf/1603.02754
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
    section: "2.1 Regularized Learning Objective and 3 Split finding algorithms"
  - id: lightgbm-parameters
    publisher: Microsoft / LightGBM developers
    title: 'LightGBM documentation: Parameters'
    url: https://lightgbm.readthedocs.io/en/stable/Parameters.html
    accessed: "2026-12-24"
    license: MIT License
  - id: josse-2019
    publisher: arXiv
    title: On the consistency of supervised learning with missing values
    url: https://arxiv.org/pdf/1902.06931
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
    section: "5.1 Dealing with missing values using decision trees"
  - id: grinsztajn-2022
    publisher: arXiv
    title: Why do tree-based models still outperform deep learning on tabular data?
    url: https://arxiv.org/html/2207.08815
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
  - id: borisov-2021
    publisher: arXiv
    title: 'Deep Neural Networks and Tabular Data: A Survey'
    url: https://arxiv.org/pdf/2110.01889
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
    section: I. Introduction and VII. Experiments
  - id: google-df-overfitting-gbdt
    publisher: Google Developers
    title: 'Decision Forests: Overfitting, regularization, and early stopping'
    url: https://developers.google.com/machine-learning/decision-forests/overfitting-gbdt
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: sklearn-gbc
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: GradientBoostingClassifier'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-hgbc
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: HistGradientBoostingClassifier'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: xgboost-param-tuning
    publisher: XGBoost developers
    title: 'XGBoost documentation: Notes on Parameter Tuning'
    url: https://xgboost.readthedocs.io/en/stable/tutorials/param_tuning.html
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: sklearn-pitfalls
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 12. Common pitfalls and recommended practices'
    url: https://scikit-learn.org/stable/common_pitfalls.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "12.2. Data leakage"
  - id: xgboost-python
    publisher: XGBoost developers
    title: 'XGBoost documentation: Python Package Introduction'
    url: https://xgboost.readthedocs.io/en/stable/python/python_intro.html
    accessed: "2026-12-28"
    license: Apache-2.0
    section: Early Stopping
---

# Gradient boosting on tabular data

## In plain words

While Random Forests train deep bootstrap trees in parallel to reduce **variance**, **boosting** trains shallow trees **sequentially** to reduce **bias**. [src:sklearn-ens] [src:cornell-cs4780-boosting] Early **AdaBoost** up-weights misclassified rows after every round; [src:sklearn-ens] **Gradient Boosted Decision Trees (GBDTs)** generalize this idea to any differentiable loss `L(y, F(x))` by fitting each new shallow tree `h_m(x)` to the **negative gradient (pseudo-residuals)** of the current ensemble predictions: `F_m(x) = F_{m−1}(x) + α · h_m(x)`. [src:sklearn-ens] [src:raschka-ensembles] Under half-squared-error loss `(1/2)(y − F)²`, the negative gradient is the residual `y − F_{m−1}(x)`. [src:cornell-cs4780-boosting]

The **learning rate (shrinkage)** `α` (commonly `0.01` to `0.1`) scales each tree's contribution so the ensemble updates in small increments. [src:sklearn-ens] [src:raschka-ensembles] Modern implementations, including **XGBoost** (in histogram mode), **LightGBM**, and scikit-learn's `HistGradientBoosting`, bin continuous features into discrete histograms (such as 255 bins), [src:sklearn-ens] [src:xgboost-tree-methods] [src:lightgbm-parameters] accumulate gradient and Hessian totals per bin, and scan bin boundaries for split gains instead of sorting all individual values at each split. [src:chen-guestrin-2016] [src:sklearn-ens] Separately, they support L2 leaf-weight regularization [src:sklearn-ens] [src:chen-guestrin-2016] [src:lightgbm-parameters] and native missing-value handling: when some training rows at a split lack the feature's value, the tree learns which branch to send them down. [src:chen-guestrin-2016] [src:sklearn-ens] [src:josse-2019]

On medium-sized **tabular datasets** with mixed numeric and categorical columns, GBDTs are widely used alongside Random Forests. [src:grinsztajn-2022] Because sequential boosting can overfit as the number of trees grows, training workflows commonly pair small learning rates with **early stopping** monitored on a validation fold. [src:islr] [src:sklearn-ens] [src:google-df-overfitting-gbdt]

## Picture

```quarry-visual
caption: In this chart, training error falls steadily while validation error reaches its lowest plotted value, 16, at 200 trees.
alt: 'A two-series line chart over boosting rounds 0 to 500: Train error falls steadily from 60 to 4, while Validation error falls from 62 to a minimum of 16 at 200 trees then climbs back to 28 at 500 trees.'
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
  alt: 'A two-series line chart over boosting rounds 0 to 500: Train error falls steadily from 60 to 4, while Validation error falls from 62 to a minimum of 16 at 200 trees then climbs back to 28 at 500 trees.'
```

![A two-series line chart over boosting rounds 0 to 500: Train error falls steadily from 60 to 4, while Validation error falls from 62 to a minimum of 16 at 200 trees then climbs back to 28 at 500 trees.](./assets/diagrams/gradient-boosting-and-tabular-ml-picture-1.svg)

## Why it works

Tabular tasks such as credit risk, churn, and fraud combine mixed numeric and categorical columns with nonlinear interactions that shallow sequential trees model directly. [src:borisov-2021] [src:sklearn-ens] Separating residual fitting, shrinkage, tree depth, and early stopping clarifies how each hyperparameter changes the training and validation curves.

## The rule

Start with shallow trees, a learning rate of `0.1` or less, and early stopping on validation data. [src:sklearn-gbc] [src:sklearn-ens] [src:google-df-overfitting-gbdt] Let validation error, not training error, set the number of trees. [src:sklearn-ens] [src:google-df-overfitting-gbdt]

## How to do it

1. Encode any text columns, and establish a fast linear or Random Forest benchmark first so you have a reference score for comparing boosting.
2. Start with `HistGradientBoostingClassifier` or `HistGradientBoostingRegressor` using `learning_rate=0.05` and `early_stopping=True`, which sets aside part of the training rows for validation. These estimators also read DataFrame columns of the `category` type directly, up to 255 categories per column by default (`max_bins`); encode text columns with more categories. [src:sklearn-ens] [src:sklearn-hgbc] XGBoost and LightGBM work differently: pass validation data to `fit`, and set `early_stopping_rounds` when you create their scikit-learn style estimators. [src:xgboost-python] [src:lightgbm-parameters]
3. Control per-tree interaction depth via `max_leaf_nodes` (31 by default; try 15 to 63, for example) or `max_depth` (3 to 6, for example) and `min_samples_leaf` (20 by default; try up to 50, for example). [src:sklearn-ens] [src:sklearn-hgbc]
4. If training loss falls far below validation loss, raise `l2_regularization`. [src:sklearn-ens] XGBoost, LightGBM, and `GradientBoostingClassifier` also offer row subsampling (`subsample < 1.0`) and feature subsampling. In LightGBM, row subsampling stays off until `subsample_freq` (`bagging_freq`) is above 0. [src:sklearn-ens] [src:xgboost-param-tuning] [src:lightgbm-parameters]
5. Before deploying, compare errors across data slices, and for a classifier check that its predicted probabilities are calibrated.

## Worked example

```quarry-example
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/residual-boosting-by-hand
  title: Trace two rounds of squared-error residual boosting with shrinkage lr=0.5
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
  text: Starting from the mean `15.0` (`MSE = 17.00`), each shallow stump fits the remaining residuals `[−5, −3, 3, 5]` and `[−3, −1, 1, 3]` and takes a half-step (`lr = 0.5`), cutting MSE sequentially from `17.00 → 5.00 → 2.00`. The large step and the two fixed rounds only keep the arithmetic short; real training commonly uses a smaller rate and early stopping.
```

## Trace

```quarry-trace
caption: Compare Random Forests (bagging) vs Gradient Boosting (GBDTs)
columns:
- Property
- Random Forest
- Gradient Boosting
rows:
- cells:
  - Tree training
  - Parallel bootstrap draws
  - Sequential on negative loss gradients
  text: A forest can grow its trees at the same time on several cores, while each boosting round depends on the round before it. [src:sklearn-ens] [src:raschka-ensembles]
- cells:
  - Typical tree depth
  - Deep (low bias)
  - Shallow (depth 3 to 6) [src:sklearn-ens] [src:sklearn-gbc] [src:google-df-overfitting-gbdt]
  text: Boosting builds complexity gradually from weak learners rather than averaging full trees. [src:islr] [src:sklearn-ens]
- cells:
  - Primary target
  - Variance reduction
  - Bias reduction, while limiting variance
  text: Additional shallow trees can reduce bias, while shrinkage, depth limits, and regularization can help control variance. [src:cornell-cs4780-boosting] [src:xgboost-param-tuning]
- cells:
  - Too many trees
  - Prediction average stabilizes
  - Can overfit without early stopping
  text: Extra boosting rounds can go on lowering training error after validation error has started to rise. [src:google-df-overfitting-gbdt]
```

## The trap

Using the test set to pick the early-stopping round leaks test information into the ensemble's effective capacity (`n_iter_`), so the test score tends to look too good. [src:sklearn-pitfalls] [src:sklearn-hgbc] Always reserve a dedicated validation split (or inner CV fold) for early stopping, and keep the sealed test split completely outside the training loop. [src:google-df-overfitting-gbdt] [src:sklearn-pitfalls]

## Quick checks

```quarry-quick
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/pseudo-residuals-mse
  q: In gradient boosting for squared-error regression, what target values does each newly added tree fit?
  a: The residuals `y − F_{m−1}(x)` (the negative gradient of `(1/2)(y − F)²` with respect to `F`) left unexplained by the existing ensemble.
  why: Adding a scaled tree trained on residuals performs functional gradient descent in prediction space.
  cite: cornell-cs4780-boosting
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/bagging-vs-boosting-trees
  q: Why can adding thousands of extra trees overfit a gradient boosted model even though adding extra trees rarely overfits a Random Forest?
  a: Boosting adds trees that fit the current loss gradients, so extra rounds can fit training noise, whereas a Random Forest averages additional bootstrap draws from the same tree-building procedure, stabilizing its prediction.
  why: Once the real pattern is fitted, most of the error that remains is noise, and later rounds fit that.
  cite: islr
- id: machine-learning/trees-and-ensemble-methods/gradient-boosting-and-tabular-ml/histogram-binning
  q: How do modern GBDT implementations like `HistGradientBoosting`, XGBoost (histogram mode), and LightGBM speed up split finding on large tabular datasets?
  a: They bin numeric feature values into fixed histograms (such as 255 bins), accumulate gradient and Hessian totals per bin, and scan bin boundaries for split gains instead of sorting all individual values.
  why: Scanning bin totals takes less compute and memory than sorting every value.
  cite: sklearn-ens
```
