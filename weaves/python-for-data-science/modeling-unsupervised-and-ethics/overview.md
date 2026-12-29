---
id: "6f3f1dce-c52c-50c6-8d94-9846c43f3dd8"
slug: overview
title: Modeling, clustering, and data ethics
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/modeling-unsupervised-and-ethics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - splits-leakage-and-sklearn-pipelines
  - regression-classification-and-cv
  - kmeans-clustering-and-pca
  - sampling-bias-simpsons-paradox-and-ethics
---

# Modeling, clustering, and data ethics

## The story

Build leak-free scikit-learn preprocessing and modeling pipelines, compare OLS regression, k-NN, and logistic regression with cross-validation, discover unlabeled structure using standardized k-means clustering and PCA, and guard against sampling bias, Simpson's paradox, and re-identification risks.

## Vocabulary

```quarry-vocab
- id: python-for-data-science/modeling-unsupervised-and-ethics/term/data-leakage
  term: data leakage
  plain: Any mistake where information from the validation or test set influences preprocessing parameters, feature selection, or model fitting, inflating evaluation scores.
- id: python-for-data-science/modeling-unsupervised-and-ethics/term/pipeline
  term: scikit-learn Pipeline
  plain: A composable sequence of preprocessing transformers ending in an estimator that fits every step strictly on training folds and applies identical transforms to test data.
- id: python-for-data-science/modeling-unsupervised-and-ethics/term/cross-validation
  term: k-fold cross-validation
  plain: Partitioning the training set into k folds so the model trains k times on k - 1 folds and scores on each held-out fold to compare candidate hyperparameters.
- id: python-for-data-science/modeling-unsupervised-and-ethics/term/pca
  term: principal component analysis (PCA)
  plain: An unsupervised linear projection that rotates centered (and commonly standardized) numeric features onto orthogonal axes ordered by the share of variance each explains.
- id: python-for-data-science/modeling-unsupervised-and-ethics/term/simpsons-paradox
  term: Simpson's paradox
  plain: A trend reversal in which an association or rate favors one group inside every subgroup yet reverses direction when subgroups are pooled together.
```
