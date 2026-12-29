---
id: "7cada6d5-b61a-56b4-92bf-f4915525d14f"
slug: overview
title: ML workflow and linear models
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/ml-workflow-and-linear-models
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - problem-framing-and-data-splits
  - preprocessing-encoding-and-pipelines
  - linear-regression-and-gradient-descent
  - bias-variance-regularization-and-cv
---

# ML workflow and linear models

## The story

Frame supervised, unsupervised, and reinforcement learning tasks, partition data into training, validation, and test splits, build fit-on-train preprocessing pipelines, fit linear regression via normal equations and gradient descent, and tune Ridge and Lasso penalties with k-fold cross-validation.

## Vocabulary

```quarry-vocab
- id: data-leakage
  term: data leakage
  plain: Any pathway through which information from validation, test, or future outcomes enters model training or preprocessing, producing artificially inflated evaluation scores.
- id: feature-pipeline
  term: feature pipeline
  plain: A chained sequence of preprocessing transformers and an estimator whose statistics are fitted strictly on training folds and applied unchanged to held-out data.
- id: gradient-descent
  term: gradient descent
  plain: An iterative optimization algorithm that updates model weights in the opposite direction of the loss gradient scaled by a learning rate.
- id: bias-variance-tradeoff
  term: bias-variance tradeoff
  plain: The balance between underfitting error from overly rigid assumptions (high bias) and overfitting sensitivity to training-sample noise (high variance).
- id: regularization
  term: regularization
  plain: Adding a penalty on parameter magnitude, such as L2 Ridge or L1 Lasso, to shrink model weights during fitting.
```
