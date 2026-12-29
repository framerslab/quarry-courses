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
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: murphy-pml
    publisher: MIT Press
    title: 'Probabilistic Machine Learning: An Introduction (Book 1)'
    url: https://probml.github.io/pml-book/book1.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 4.0
  - id: sklearn-ens
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Ensemble Methods'
    url: https://scikit-learn.org/stable/modules/ensemble.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Bagging and Random Forests

## In plain words

A single deep decision tree has low bias and high variance. **Bootstrap aggregating (bagging)** addresses that variance by drawing `B` **bootstrap samples**, each sampling `n` rows with replacement from the training set, fitting a deep tree on every sample, and averaging predictions (for regression) or averaging class probabilities (for classification). Because each bootstrap draw omits `(1 − 1/n)^n ≈ 36.8%` of rows, those omitted rows provide an **out-of-bag (OOB)** validation estimate for each tree. [src:islp] [src:sklearn-ens]

Pure bagging hits a variance floor whenever one strong predictor dominates the top split across most bootstrap trees. If `B` identically distributed trees each have variance `σ²` and pairwise correlation `ρ`, the variance of their average is `ρ σ² + ((1 − ρ) / B) σ²`: with data and tree-growing settings fixed, adding more trees shrinks the `((1 − ρ) / B) σ²` term toward zero and stabilizes the prediction average rather than increasing variance or overfitting (though finite-sample OOB or classification error can still fluctuate), while `ρ σ²` remains. [src:islp] [src:murphy-pml]

**Random Forests** address this correlation floor by restricting each split: at every node split, each tree inspects only a random subset of `m` features (commonly `m ≈ √p` for classification or `m ≈ p/3` for regression) instead of all `p` features. Sampling candidate features at each split forces trees to split on different predictors, lowering pairwise correlation `ρ` and reducing the `ρ σ²` term in the ensemble average variance. [src:islp] [src:sklearn-ens]

## Picture

```quarry-visual
caption: Random Forests average parallel bootstrap trees that subsample features at each split. [src:islp]
alt: A left-to-right flowchart showing Training data splitting into three parallel Bootstrap + feature-subset branches (Tree 1, Tree 2, Tree B), whose predictions merge into an Average / Vote ensemble output. [src:islp]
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
  alt: A left-to-right flowchart showing Training data splitting into three parallel Bootstrap + feature-subset branches (Tree 1, Tree 2, Tree B), whose predictions merge into an Average / Vote ensemble output. [src:islp]
```

![A left-to-right flowchart showing Training data splitting into three parallel Bootstrap + feature-subset branches (Tree 1, Tree 2, Tree B), whose predictions merge into an Average / Vote ensemble output.](./assets/diagrams/bagging-and-random-forests-picture-1.svg)

## Why it works

Random Forests serve as a standard tabular baseline whose ensemble average stabilizes as `n_estimators` grows, and OOB scoring evaluates each training row on trees that omitted it without a separate split. [src:islp] The `ρ σ²` variance formula quantifies how correlation among ensemble members limits averaging variance. [src:murphy-pml]

## The rule

Configure Random Forests with split-time feature subsampling (such as `max_features="sqrt"` for classification) and `oob_score=True`; use OOB error to assess whether adding trees (starting around 200 trees as a baseline) meaningfully changes performance, noting that the OOB curve can fluctuate. [src:sklearn-ens] [src:islp]

## How to do it

1. Fit `RandomForestClassifier(n_estimators=300, max_features="sqrt", oob_score=True, random_state=42)` as a nonlinear tabular baseline. [src:sklearn-ens]
2. Compare `oob_score_` alongside cross-validation to inspect out-of-bag and fold-level validation scores. [src:islp]
3. Tune `max_features` and `min_samples_leaf` if trees stay too correlated or if memory and latency budgets require smaller forests. [src:sklearn-ens]
4. Inspect permutation feature importance on held-out validation data instead of relying on default impurity-based importances alone. [src:sklearn-ens]
5. Increase `n_estimators` until OOB error stabilizes within your compute budget; beyond that point, additional trees increase inference latency with diminishing change in the ensemble average. [src:islp]

## Worked example

```quarry-example
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/oob-fraction-and-variance-floor
  title: Verify the 36.8% out-of-bag fraction and Random Forest correlation variance floor [src:islp]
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
  text: As `n` grows, each bootstrap sample leaves out `1 / e ≈ 36.8%` of training rows for OOB validation. With 100 trees of variance `16.0`, decorrelating trees from `ρ = 0.50` down to `ρ = 0.15` slashes ensemble variance from `8.08` to `2.54`. [src:islp] [src:murphy-pml]
```

## Trace

```quarry-trace
caption: Contrast single trees, pure bagging, and Random Forests [src:islp]
columns:
- Method
- Features per split
- Bias and variance profile
rows:
- cells:
  - Single deep tree
  - All p features
  - Typically lower bias than shallower trees; can have high variance.
  text: A deep tree typically has lower bias than a shallower tree and can have high variance depending on the data and tree-growing procedure; its standalone accuracy depends on the dataset. [src:islp]
- cells:
  - Bagged trees
  - All p features
  - Can reduce variance while retaining roughly the bias of the base trees; for trees with common variance σ² and pairwise correlation ρ, ensemble variance approaches ρσ² as tree count grows.
  text: Strong predictors can recur near the root across bootstrap trees, depending on the dataset. [src:islp]
- cells:
  - Random Forest
  - Random subset m < p
  - Can increase tree bias; can lower ensemble variance
  text: Feature subsampling can increase single-tree bias and can lower ensemble variance by reducing `ρ σ²`, with the size of either change depending on the data and feature subset size. [src:murphy-pml]
```

## The trap

Default Gini-based `feature_importances_` (mean decrease in impurity) in Random Forests is systematically biased toward high-cardinality continuous features and random numeric IDs because they offer more candidate split thresholds on the training set. Always confirm feature importance with **permutation importance** measured on a held-out validation fold. [src:sklearn-ens]

## Quick checks

```quarry-quick
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/why-subsample-features
  q: What mechanism distinguishes a Random Forest from plain bagging of decision trees, and how does it affect ensemble variance?
  a: At each split, Random Forest samples a random subset of `m < p` candidate features. This can lower pairwise correlation `ρ` between trees and reduce the variance of their average, whose limiting variance under equal tree variance `σ²` and common correlation `ρ` is `ρ σ²`.
  why: Without feature subsampling, one strong predictor can dominate the top split across most bagged trees.
  cite: islp
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/oob-proportion
  q: Roughly what fraction of training rows are excluded from any given bootstrap sample of size `n` and thus available for out-of-bag evaluation?
  a: About `36.8%` (`1 / e`), since `(1 − 1/n)^n → e^(−1)` as `n` grows.
  why: Each row has probability `(1 − 1/n)` of being missed on each of the `n` independent draws with replacement.
  cite: islp
- id: machine-learning/trees-and-ensemble-methods/bagging-and-random-forests/more-trees-overfit
  q: Does increasing `n_estimators` from 200 to 1,000 in a Random Forest cause the forest to overfit more heavily?
  a: Generally no. With the data and tree-growing settings fixed, averaging more trees shrinks the `((1 − ρ)/B) σ²` term and stabilizes the prediction average, though a particular forest's classification error can still fluctuate.
  why: Unlike sequential boosting, bagging averages bootstrap draws from the same tree-building procedure rather than fitting new trees to training residuals.
  cite: murphy-pml
```
