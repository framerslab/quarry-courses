---
id: "0cf5024a-6573-567a-b303-0747569d68a1"
slug: decision-trees-impurity-and-pruning
title: Decision trees and pruning
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning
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
  - id: sklearn-tree
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Decision Trees'
    url: https://scikit-learn.org/stable/modules/tree.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: cmu-10601
    publisher: Carnegie Mellon University
    title: 'CMU 10-601: Decision Trees and Information Gain'
    url: https://www.cs.cmu.edu/~mgormley/courses/10601/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Decision trees and pruning

## In plain words

A **decision tree** partitions feature space recursively into axis-aligned rectangles by asking binary threshold questions such as `income ≤ 65k` or `tenure > 12`. Unlike linear models, trees capture nonlinear interactions and stay invariant to positive linear feature scaling, so you do not need `StandardScaler` before fitting a tree. [src:islp] [src:sklearn-tree]

At each internal node, the greedy **CART** algorithm scans candidate `(feature, threshold)` splits and picks the one giving the largest weighted drop in **impurity**. For classification, **Gini impurity** `G = 1 − ∑ p_k²` and **Shannon entropy** `H = −∑ p_k log₂(p_k)` both equal `0` for a pure leaf and peak when classes are evenly split; reducing entropy is called **information gain**. For regression trees, splits minimize the weighted sum of squared errors (variance) around each child's mean target. [src:islp] [src:cmu-10601]

Left unchecked, a decision tree can keep splitting until leaves hold a single training row, driving training error to 0% and increasing variance. Controlling tree complexity uses **pre-pruning** (`max_depth`, `min_samples_leaf`, `min_impurity_decrease`) or **post-pruning** via **cost-complexity pruning** (`ccp_alpha`), which removes subtrees whose training gain fails to outweigh their extra leaf count. [src:sklearn-tree] [src:islp]

## Picture

```quarry-visual
caption: CART splits feature space recursively into purer leaves using threshold tests. [src:islp]
alt: 'A top-down decision tree flowchart starting at Root (Income <= 60k?): the Yes branch goes to Debt > 40%?, which splits into High risk and Medium risk leaves; the No branch goes directly to a leaf labeled Low risk. [src:islp]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R{Income <= 60k?} -->|Yes| D{Debt > 40%?}
        R -->|No| L1[Low risk]
        D -->|Yes| L2[High risk]
        D -->|No| L3[Medium risk]
    title: CART binary classification tree
  alt: 'A top-down decision tree flowchart starting at Root (Income <= 60k?): the Yes branch goes to Debt > 40%?, which splits into High risk and Medium risk leaves; the No branch goes directly to a leaf labeled Low risk. [src:islp]'
```

![A top-down decision tree flowchart starting at Root (Income <= 60k?): the Yes branch goes to Debt > 40%?, which splits into High risk and Medium risk leaves; the No branch goes directly to a leaf labeled Low risk.](./assets/diagrams/decision-trees-impurity-and-pruning-picture-1.svg)

## Why it works

Decision trees serve both as standalone models and as the base learners inside Random Forests and gradient boosted trees. [src:islp] Impurity reduction and pruning explain how single deep trees behave and how constrained trees combine inside ensembles. [src:sklearn-tree]

## The rule

Tune tree depth, leaf size (`max_depth`, `min_samples_leaf`), or cost-complexity pruning (`ccp_alpha`) via cross-validation to control overfitting; set `min_samples_leaf` to at least 2 when you want to disallow single-row leaves. [src:sklearn-tree] [src:islp]

## How to do it

1. Start with `DecisionTreeClassifier` or `DecisionTreeRegressor` using default Gini/MSE criteria without needing numeric rescaling. [src:sklearn-tree]
2. Compute impurity reduction as `I(parent) − (n_L / n) I(left) − (n_R / n) I(right)` to verify how greedy splits rank candidate thresholds. [src:cmu-10601]
3. Sweep `max_depth` (for example 2 through 10) or `min_samples_leaf` in cross-validation and watch train vs validation scores diverge. [src:islp]
4. Inspect `cost_complexity_pruning_path(X_train, y_train)` to select the `ccp_alpha` with best validation accuracy and fewest leaves. [src:sklearn-tree]
5. Remember that regression trees predict flat leaf averages and cannot extrapolate linear trends outside the training range. [src:islp]

## Worked example

```quarry-example
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/gini-and-entropy-split-gain
  title: Compute Gini impurity and entropy gain for two candidate CART splits
  code: |-
    import math

    def gini(counts):
        n = sum(counts)
        return 1.0 - sum((c / n) ** 2 for c in counts)

    def entropy(counts):
        n = sum(counts)
        return -sum((c / n) * math.log2(c / n) for c in counts if c > 0)

    parent = [4, 4]
    for name, left, right in [("Partial split", [3, 1], [1, 3]), ("Pure split", [4, 0], [0, 4])]:
        w_gini = 0.5 * gini(left) + 0.5 * gini(right)
        w_ent = 0.5 * entropy(left) + 0.5 * entropy(right)
        print(f"{name:13s} | Gini {gini(parent):.3f}->{w_gini:.3f} (gain {gini(parent)-w_gini:.3f}) | H gain {entropy(parent)-w_ent:.3f}")
  stdin: ""
  output: |
    Partial split | Gini 0.500->0.375 (gain 0.125) | H gain 0.189
    Pure split    | Gini 0.500->0.000 (gain 0.500) | H gain 1.000
  text: Starting from a balanced `[4, 4]` parent (`Gini = 0.500`, `Entropy = 1.000` bit), the `[3, 1] / [1, 3]` split lowers Gini by `0.125`, whereas the pure `[4, 0] / [0, 4]` split drops impurity all the way to `0.000`, so CART selects the pure split immediately. [src:islp] [src:cmu-10601]
```

## Trace

```quarry-trace
caption: Compare key decision tree splitting criteria and pruning controls [src:sklearn-tree]
columns:
- Setting
- Effect
- Overfit risk
rows:
- cells:
  - Gini vs Entropy
  - Both measure impurity and can rank splits differently
  - Similar; Gini skips logarithms [src:islp]
  text: Gini and entropy both measure node impurity, though they can rank candidate splits differently on the same parent node; Gini avoids logarithms. [src:islp]
- cells:
  - max_depth=None
  - No depth limit
  - Can lead to high variance on noisy data
  text: Unlimited depth can lead to high variance on noisy data depending on the data and other stopping conditions, and leaves can still remain impure when another stopping condition applies or identical feature vectors have conflicting labels. [src:sklearn-tree]
- cells:
  - min_samples_leaf=20
  - Split allowed only if each child has 20+ training rows [src:sklearn-tree]
  - Requiring larger leaves can stabilize leaf probability estimates and reduce variance.
  text: A split is allowed only when each resulting child has at least 20 training rows (an unsplit root can have fewer than 20 rows), stabilizing leaf class proportions and means. [src:sklearn-tree]
- cells:
  - ccp_alpha > 0
  - Post-prunes weak subtrees
  - Can reduce leaf count; can raise training error
  text: A positive `ccp_alpha` can reduce the leaf count while potentially increasing training error, and post-pruning can retain interaction splits that strict early stopping misses. [src:islp]
```

## The trap

Because CART chooses splits greedily from top to bottom, slightly perturbing 5% of training rows can change the root split and produce a completely different tree structure. In addition, regression trees output constant step values per leaf, so predicting outside the training feature range repeats the nearest boundary leaf instead of extrapolating a trend. [src:islp] [src:sklearn-tree]

## Quick checks

```quarry-quick
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/pure-leaf-impurity
  q: What are the Gini impurity and Shannon entropy of a leaf containing 12 positive rows and 0 negative rows?
  a: Both Gini impurity and entropy equal exactly `0` because the leaf is completely pure.
  why: '`1 − 1² = 0` and `−1 · log₂(1) = 0` whenever a single class holds 100% probability.'
  cite: cmu-10601
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/scaling-invariance
  q: Does multiplying a numeric feature by 1,000 during both training and prediction change the predictions of a CART decision tree?
  a: In exact arithmetic, no. Each CART midpoint threshold scales by 1,000, preserving the split partitions and predictions.
  why: Unlike linear models, SVMs, or k-NN, trees do not compute Euclidean distances or weight norms.
  cite: islp
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/tree-extrapolation
  q: Why does a squared-error CART regression tree trained solely on home sizes from 800 to 3,000 sq ft predict the same flat value for 4,000 and 5,000 sq ft homes?
  a: With size as the sole feature, both unseen homes follow the same branches to the rightmost training leaf and receive its constant prediction (the mean training target in that leaf).
  why: Every prediction of a CART regression tree is bounded between the minimum and maximum training leaf means.
  cite: sklearn-tree
```
