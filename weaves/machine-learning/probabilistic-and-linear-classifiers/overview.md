---
id: "9f54ace6-c54c-5af6-b9d7-aa12cb49df7f"
slug: overview
title: Probabilistic and linear classifiers
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/probabilistic-and-linear-classifiers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - mle-map-and-regularization-priors
  - logistic-regression-and-cross-entropy
  - classification-metrics-roc-and-pr
  - naive-bayes-knn-and-support-vectors
---

# Probabilistic and linear classifiers

## The story

Unify loss functions and regularization through MLE and MAP estimation, train logistic and softmax classifiers with cross-entropy loss, evaluate imbalanced predictions with precision-recall and ROC-AUC, and compare Naive Bayes, k-NN, and maximum-margin SVMs.

## Vocabulary

```quarry-vocab
- id: maximum-likelihood
  term: maximum likelihood estimation (MLE)
  plain: Choosing model parameters that maximize the likelihood of the observed training targets under an assumed distribution. The likelihood uses probabilities for discrete targets and densities for continuous ones.
- id: map-estimation
  term: maximum a posteriori (MAP)
  plain: Choosing the parameters at the peak of the posterior, which is proportional to the likelihood times a prior distribution. The negative log-prior acts as a regularization penalty.
- id: cross-entropy-loss
  term: cross-entropy loss
  plain: The negative log-likelihood loss for classification, −∑ y_c log(p_c), which heavily penalizes confident wrong probabilities.
- id: roc-auc
  term: ROC-AUC
  plain: The area under the Receiver Operating Characteristic curve plotting true positive rate against false positive rate across all classification thresholds.
- id: maximum-margin
  term: maximum margin
  plain: The widest geometric buffer that a linear hyperplane can leave between two separable classes. The closest training points (support vectors) set its position.
```
