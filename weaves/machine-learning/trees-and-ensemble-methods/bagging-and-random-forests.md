---
id: "4900de63-b750-5863-b762-c7ed5d43f0ab"
slug: bagging-and-random-forests
title: Bagging and Random Forests
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: islr
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "8.1 The Basics of Decision Trees and 8.2 Bagging, Random Forests, Boosting"
  - id: sklearn-ens
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Ensemble Methods'
    url: https://scikit-learn.org/stable/modules/ensemble.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: louppe-2014
    publisher: University of Liège
    title: 'Understanding Random Forests: From Theory to Practice (PhD thesis)'
    url: https://arxiv.org/pdf/1407.7502
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
    section: "4.2 Ensemble methods based on randomization, 4.3 Random Forests and 7.2.2 Bias due to empirical impurity estimations"
  - id: google-ml-glossary
    publisher: Google Developers
    title: Machine Learning Glossary
    url: https://developers.google.com/machine-learning/glossary#out-of-bag-evaluation-oob-evaluation
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: out-of-bag evaluation (OOB evaluation)
  - id: google-df-random-forests
    publisher: Google Developers
    title: 'Decision Forests: Random forests'
    url: https://developers.google.com/machine-learning/decision-forests/random-forests
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Attribute sampling
  - id: probst-boulesteix-2017
    publisher: arXiv
    title: To tune or not to tune the number of trees in random forest?
    url: https://arxiv.org/pdf/1705.05654
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
    section: "4.6 Convergence"
  - id: grinsztajn-2022
    publisher: arXiv
    title: Why do tree-based models still outperform deep learning on tabular data?
    url: https://arxiv.org/html/2207.08815
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
  - id: sklearn-performance
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 10.2. Computational Performance'
    url: https://scikit-learn.org/stable/computing/computational_performance.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-permutation
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 5.2. Permutation feature importance'
    url: https://scikit-learn.org/stable/modules/permutation_importance.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: sklearn-permutation-example
    publisher: scikit-learn Developers
    title: 'scikit-learn Examples: Permutation Importance vs Random Forest Feature Importance (MDI)'
    url: https://scikit-learn.org/stable/auto_examples/inspection/plot_permutation_importance.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
---

# Bagging and Random Forests

## In plain words

A single deep decision tree often has low bias and high variance. **Bootstrap aggregating (bagging)** addresses that variance by drawing `B` **bootstrap samples**, each sampling `n` rows with replacement from the training set, fitting a deep tree on every sample, and averaging predictions (for regression) or averaging class probabilities (for classification). [src:islr] [src:sklearn-ens] [src:louppe-2014] On average a bootstrap sample omits a fraction `(1 − 1/n)^n` of the rows, which approaches 36.8% as `n` grows, and those rows provide an **out-of-bag (OOB)** validation estimate. [src:louppe-2014] [src:google-ml-glossary]

Pure bagging can hit a variance floor when one strong predictor dominates the top split across most bootstrap trees. [src:islr] If `B` identically distributed trees each have variance `σ²` and pairwise correlation `ρ`, the variance of their average, taken over random training sets and the trees' own randomness, is `ρ σ² + ((1 − ρ) / B) σ²`: with data and tree-growing settings fixed, adding more trees shrinks the `((1 − ρ) / B) σ²` term toward zero and stabilizes the prediction average rather than increasing variance or overfitting (though finite-sample OOB or classification error can still fluctuate), while `ρ σ²` remains. [src:louppe-2014] [src:probst-boulesteix-2017] [src:islr]

**Random Forests** address this correlation floor by restricting each split: at every node split, each tree draws a random subset of `m` candidate features (commonly `m ≈ √p` for classification or `m ≈ p/3` for regression) instead of comparing all `p` features. Libraries can look at further features when none of the drawn ones allows a split. [src:islr] [src:google-df-random-forests] Some splits then cannot use the strongest predictor, so the trees can differ more, which can lower their pairwise correlation `ρ` and with it the `ρ σ²` term. [src:islr] [src:louppe-2014]

## Picture

```quarry-visual
caption: Random Forests average parallel bootstrap trees that subsample features at each split. [src:sklearn-ens]
alt: A left-to-right flowchart showing Training data splitting into three parallel Bootstrap + feature-subset branches (Tree 1, Tree 2, Tree B), whose predictions merge into an Average / Vote ensemble output.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        D[(Train data)] --> B1[Boot 1 + m]
        D --> B2[Boot 2 + m]
        D --> B3[Boot B + m]
        B1 --> T1[Tree 1]
        B2 --> T2[Tree 2]
        B3 --> T3[Tree B]
        T1 --> A[Average vote]
        T2 --> A
        T3 --> A
    title: Random Forest parallel ensemble
  alt: A left-to-right flowchart showing Training data splitting into three parallel Bootstrap + feature-subset branches (Tree 1, Tree 2, Tree B), whose predictions merge into an Average / Vote ensemble output.
```

![A left-to-right flowchart showing Training data splitting into three parallel Bootstrap + feature-subset branches (Tree 1, Tree 2, Tree B), whose predictions merge into an Average / Vote ensemble output.](./assets/diagrams/bagging-and-random-forests-picture-1.svg)

## Why it works

Random Forests are a common choice for tabular data, with an ensemble average that stabilizes as `n_estimators` grows, [src:grinsztajn-2022] [src:louppe-2014] and OOB scoring evaluates each training row on trees that omitted it without a separate split. [src:islr]

## The rule

Grow a Random Forest with feature subsampling at each split, such as `max_features="sqrt"`, and set `oob_score=True`. [src:sklearn-ens] Add trees until the OOB error levels off, allowing for small fluctuations. [src:probst-boulesteix-2017]

## How to do it

1. Fit `RandomForestClassifier(n_estimators=300, max_features="sqrt", oob_score=True, random_state=42)` on numeric or encoded columns as a nonlinear tabular baseline. [src:sklearn-ens]
2. Compare `oob_score_` alongside cross-validation to inspect out-of-bag and fold-level validation scores. [src:sklearn-ens] [src:islr]
3. Tune `max_features` and `min_samples_leaf` if trees stay too correlated or if memory and latency budgets require smaller forests. [src:sklearn-ens] [src:louppe-2014] [src:sklearn-performance]
4. Inspect permutation feature importance on held-out validation data instead of relying on default impurity-based importances alone. [src:sklearn-permutation]
5. Increase `n_estimators` until OOB error stabilizes within your compute budget; beyond that point, additional trees increase inference latency with diminishing change in the ensemble average. [src:probst-boulesteix-2017] [src:sklearn-ens] [src:sklearn-performance]

## Worked example

```quarry-example
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/oob-fraction-and-variance-floor
  title: Verify the 36.8% out-of-bag fraction and Random Forest correlation variance floor
  code: |-
    for n in (10, 100, 10000):
        oob_prob = (1.0 - 1.0 / n) ** n
        print(f"n={n:5d} -> OOB fraction = {oob_prob:.3f}")

    # Ensemble mean variance: rho * sigma^2 + ((1 - rho) / B) * sigma^2
    sigma_sq, B = 16.0, 100
    for name, rho in [("Pure bagging (rho=0.50)", 0.50), ("Random Forest (rho=0.15)", 0.15)]:
        var_mean = rho * sigma_sq + ((1.0 - rho) / B) * sigma_sq
        print(f"{name}: ensemble var = {var_mean:.2f} (single tree = {sigma_sq:.1f})")
  stdin: ""
  output: |
    n=   10 -> OOB fraction = 0.349
    n=  100 -> OOB fraction = 0.366
    n=10000 -> OOB fraction = 0.368
    Pure bagging (rho=0.50): ensemble var = 8.08 (single tree = 16.0)
    Random Forest (rho=0.15): ensemble var = 2.54 (single tree = 16.0)
  text: As `n` grows, the share of training rows that a bootstrap sample leaves out on average approaches `1 / e ≈ 36.8%`. [src:louppe-2014] With 100 trees of variance `16.0`, lowering the correlation from `ρ = 0.50` to `ρ = 0.15` cuts ensemble variance from `8.08` to `2.54`.
```

## Trace

```quarry-trace
caption: Contrast single trees, pure bagging, and Random Forests
columns:
- Method
- Features per split
- Bias and variance profile
rows:
- cells:
  - Single deep tree
  - All p features
  - Typically lower bias than shallower trees; can have high variance.
  text: Its standalone accuracy depends on the dataset and on how the tree is grown. [src:islr]
- cells:
  - Bagged trees
  - All p features
  - Can reduce variance while retaining roughly the bias of the base trees; for trees with common variance σ² and pairwise correlation ρ, ensemble variance approaches ρσ² as tree count grows. [src:louppe-2014]
  text: With `ρ = 0.5`, no number of trees brings the variance of the average under half of one tree's. [src:louppe-2014]
- cells:
  - Random Forest
  - Random subset of m features, usually m < p
  - Can increase tree bias; can lower ensemble variance
  text: The size of either change depends on the data and on `m`. [src:sklearn-ens] [src:louppe-2014]
```

## The trap

Default Gini-based `feature_importances_` (mean decrease in impurity) in Random Forests is systematically biased toward high-cardinality continuous features and random numeric IDs because they offer more candidate split thresholds on the training set. [src:sklearn-permutation] [src:sklearn-permutation-example] [src:louppe-2014]

## Quick checks

```quarry-quick
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/why-subsample-features
  q: What mechanism distinguishes a Random Forest from plain bagging of decision trees, and how does it affect ensemble variance?
  a: At each split, Random Forest samples a random subset of `m < p` candidate features. This can lower pairwise correlation `ρ` between trees and reduce the variance of their average, whose limiting variance under equal tree variance `σ²` and common correlation `ρ` is `ρ σ²`.
  why: Without feature subsampling, one strong predictor can dominate the top split across most bagged trees.
  cite: islr
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/oob-proportion
  q: On average, roughly what fraction of `n` training rows does a bootstrap sample of size `n` leave out, so that they are available for out-of-bag evaluation?
  a: About `36.8%` (`1 / e`) for large `n`, since `(1 − 1/n)^n → e^(−1)` as `n` grows.
  why: Each row has probability `(1 − 1/n)` of being missed on each of the `n` independent draws with replacement.
  cite: louppe-2014
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/more-trees-overfit
  q: Does increasing `n_estimators` from 200 to 1,000 in a Random Forest cause the forest to overfit more heavily?
  a: Generally no. With the data and tree-growing settings fixed, averaging more trees shrinks the `((1 − ρ)/B) σ²` term and stabilizes the prediction average, though a particular forest's classification error can still fluctuate.
  why: Unlike sequential boosting, bagging averages bootstrap draws from the same tree-building procedure rather than fitting new trees to training residuals.
  cite: louppe-2014
```
