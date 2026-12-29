---
id: "58f64461-4bb6-5ebd-9b2b-94137f4eb218"
slug: overview
title: Trees and ensemble methods
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/trees-and-ensemble-methods
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - decision-trees-impurity-and-pruning
  - bagging-and-random-forests
  - gradient-boosting-and-tabular-ml
---

# Trees and ensemble methods

## The story

Partition feature space with greedy CART decision trees using Gini impurity and entropy, constrain tree size with pruning, average bootstrap tree ensembles in Random Forests, and fit sequential residual trees with gradient boosting.

## Vocabulary

```quarry-vocab
- id: gini-impurity
  term: Gini impurity
  plain: A node-splitting criterion equal to 1 − ∑ p_k² that reaches 0 when all rows in a leaf share one class and peaks when classes are evenly mixed.
- id: cost-complexity-pruning
  term: cost-complexity pruning
  plain: Removing weak branches from a grown decision tree by penalizing leaf count (`R_α(T) = R(T) + α |T|`).
- id: bagging
  term: bootstrap aggregating (bagging)
  plain: Training multiple models on bootstrap resamples of the training data and averaging their predictions.
- id: out-of-bag-error
  term: out-of-bag (OOB) error
  plain: A built-in validation estimate computed by scoring each training row using only the ensemble trees whose bootstrap sample excluded that row.
- id: gradient-boosting
  term: gradient boosting
  plain: Building an additive ensemble of shallow trees sequentially, where each new tree fits the negative gradient (pseudo-residuals) of the loss left by earlier trees.
```
