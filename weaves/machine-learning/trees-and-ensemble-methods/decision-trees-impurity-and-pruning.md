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
  - id: sklearn-tree
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Decision Trees'
    url: https://scikit-learn.org/stable/modules/tree.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: islr
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "8.1 The Basics of Decision Trees and 8.2 Bagging, Random Forests, Boosting"
  - id: google-df-splitter
    publisher: Google Developers
    title: 'Decision Forests: Exact splitter for binary classification with numerical features'
    url: https://developers.google.com/machine-learning/decision-forests/binary-classification
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-df-pruning
    publisher: Google Developers
    title: 'Decision Forests: Overfitting and pruning'
    url: https://developers.google.com/machine-learning/decision-forests/overfitting-and-pruning
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-ml-glossary
    publisher: Google Developers
    title: Machine Learning Glossary
    url: https://developers.google.com/machine-learning/glossary#gini-impurity
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: gini impurity
  - id: cornell-cs4780-trees
    publisher: Cornell University
    title: 'CS 4780 lecture note 17: Decision Trees'
    url: https://www.cs.cornell.edu/courses/cs4780/2018fa/lectures/lecturenote17.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rpart-longintro
    publisher: CRAN / Mayo Foundation
    title: An Introduction to Recursive Partitioning Using the RPART Routines
    url: https://cran.r-project.org/web/packages/rpart/vignettes/longintro.pdf
    accessed: "2026-12-24"
    license: GPL-2 | GPL-3
    section: "3.1 Splitting criteria"
  - id: sklearn-dtc
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: DecisionTreeClassifier'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-dtr
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: DecisionTreeRegressor'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-ccp
    publisher: scikit-learn Developers
    title: 'scikit-learn Examples: Post pruning decision trees with cost complexity pruning'
    url: https://scikit-learn.org/stable/auto_examples/tree/plot_cost_complexity_pruning.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: inria-mooc-extrapolation
    publisher: Inria
    title: 'Scikit-learn course: Solution for Exercise M5.02'
    url: https://inria.github.io/scikit-learn-mooc/python_scripts/trees_sol_02.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: zadrozny-elkan-2001
    publisher: University of California, San Diego
    title: Obtaining calibrated probability estimates from decision trees and naive Bayesian classifiers
    url: https://cseweb.ucsd.edu/~elkan/calibrated.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "2.1 Deficiencies of decision tree methods and 2.3 Curtailment"
---

# Decision trees and pruning

## In plain words

A **decision tree** partitions feature space recursively into axis-aligned rectangles by asking binary threshold questions such as `income ≤ 65k` or `tenure > 12`. [src:islr] Unlike plain linear models, trees capture nonlinear interactions on their own. Multiplying a feature by a positive number leaves the groups that a split forms unchanged, apart from numerical effects between values that lie very close together, so you do not need `StandardScaler` before fitting a tree. [src:islr] [src:google-df-splitter] [src:sklearn-tree]

At each internal node, the greedy **CART** algorithm scans candidate `(feature, threshold)` splits and picks the one giving the largest weighted drop in **impurity**. [src:sklearn-tree] For classification, **Gini impurity** `G = 1 − ∑ p_k²` and **Shannon entropy** `H = −∑ p_k log₂(p_k)` [src:google-ml-glossary] [src:sklearn-tree] both equal `0` for a pure leaf and peak when classes are evenly split; reducing entropy is called **information gain**. [src:rpart-longintro] [src:cornell-cs4780-trees] [src:google-df-splitter] For regression trees, splits minimize the total squared error of the rows around their own child's mean target. [src:islr] [src:sklearn-tree]

Left unchecked, a decision tree can keep splitting until leaves hold a single training row, driving training error to 0% and increasing variance. [src:sklearn-tree] [src:sklearn-ccp] [src:islr] Controlling tree complexity uses **pre-pruning** (`max_depth`, `min_samples_leaf`, `min_impurity_decrease`) or **post-pruning** via **cost-complexity pruning** (`ccp_alpha`), which removes subtrees whose training gain fails to outweigh their extra leaf count. [src:sklearn-tree]

## Picture

```quarry-visual
caption: CART splits feature space recursively into purer leaves using threshold tests. [src:sklearn-tree]
alt: 'A top-down decision tree flowchart starting at Root (Income <= 60k?): the Yes branch goes to Debt > 40%?, which splits into High risk and Medium risk leaves; the No branch goes directly to a leaf labeled Low risk.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R{Income <= 60k?} -->|Yes| D{Debt > 40%?}
        R -->|No| L1[Low risk]
        D -->|Yes| L2[High risk]
        D -->|No| L3[Medium risk]
    title: CART risk tree with two-way splits
  alt: 'A top-down decision tree flowchart starting at Root (Income <= 60k?): the Yes branch goes to Debt > 40%?, which splits into High risk and Medium risk leaves; the No branch goes directly to a leaf labeled Low risk.'
```

![A top-down decision tree flowchart starting at Root (Income <= 60k?): the Yes branch goes to Debt > 40%?, which splits into High risk and Medium risk leaves; the No branch goes directly to a leaf labeled Low risk.](./assets/diagrams/decision-trees-impurity-and-pruning-picture-1.svg)

## Why it works

Decision trees serve both as standalone models and as the base learners inside Random Forests and gradient boosted trees. [src:islr] [src:cornell-cs4780-trees] Impurity reduction and pruning explain how single deep trees behave and how constrained trees combine inside ensembles.

## The rule

Tune `max_depth`, `min_samples_leaf`, or `ccp_alpha` by cross-validation to control overfitting. [src:google-df-pruning] [src:sklearn-tree] [src:islr] Set `min_samples_leaf` to at least 2 so that no split makes a single-row leaf. [src:sklearn-dtc]

## How to do it

1. Encode any text columns as numbers, then start with `DecisionTreeClassifier` or `DecisionTreeRegressor` using default Gini/MSE criteria without needing numeric rescaling. [src:sklearn-dtc] [src:sklearn-dtr] [src:google-df-splitter]
2. Compute impurity reduction as `I(parent) − (n_L / n) I(left) − (n_R / n) I(right)` to verify how greedy splits rank candidate thresholds. [src:rpart-longintro] [src:google-df-splitter]
3. Sweep `max_depth` (for example 2 through 10) or `min_samples_leaf` in cross-validation and watch train vs validation scores diverge. [src:google-df-pruning] [src:cornell-cs4780-trees]
4. Get candidate `ccp_alpha` values from `cost_complexity_pruning_path(X_train, y_train)`, fit one tree per value, and score each tree on validation data. Keep the value with the best validation score (accuracy for classes, squared error for numbers), and prefer the tree with fewer leaves when scores are close. [src:sklearn-ccp]
5. Check that new inputs stay inside the training range before you rely on a regression tree, because its flat leaf averages cannot extrapolate a linear trend. [src:sklearn-tree] [src:inria-mooc-extrapolation]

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
  text: Starting from a balanced `[4, 4]` parent (`Gini = 0.500`, `Entropy = 1.000` bit), the `[3, 1] / [1, 3]` split lowers Gini by `0.125`, whereas the pure `[4, 0] / [0, 4]` split drops impurity all the way to `0.000`, so CART selects the pure split immediately.
```

## Trace

```quarry-trace
caption: Compare key decision tree splitting criteria and pruning controls
columns:
- Setting
- Effect
- Overfit risk
rows:
- cells:
  - Gini vs Entropy
  - Both measure how mixed a node is
  - Similar; Gini skips logarithms [src:rpart-longintro] [src:sklearn-tree]
  text: The two can rank candidate splits of one node differently, so swapping them can change the tree. [src:rpart-longintro] [src:sklearn-tree]
- cells:
  - max_depth=None
  - No depth limit
  - Can lead to high variance on noisy data [src:google-df-pruning] [src:islr]
  text: Leaves can stay impure even then, when another stopping condition applies or identical feature vectors have conflicting labels. [src:sklearn-dtc] [src:cornell-cs4780-trees]
- cells:
  - min_samples_leaf=20
  - Split allowed only if each child has 20+ training rows [src:sklearn-dtc]
  - Larger leaves can reduce variance
  text: A larger leaf averages over more rows, which steadies its class proportions or mean. A root that never splits can have fewer than 20 rows. [src:sklearn-dtc] [src:islr] [src:zadrozny-elkan-2001]
- cells:
  - ccp_alpha > 0
  - Post-prunes weak subtrees
  - Can reduce leaf count; can raise training error
  text: Raising `ccp_alpha` prunes as much or more. [src:sklearn-ccp] Post-pruning can retain interaction splits that strict early stopping misses. [src:islr] [src:cornell-cs4780-trees]
```

## The trap

CART chooses splits greedily from top to bottom, and a change to even a few training rows can give a completely different tree structure. [src:islr] [src:google-df-pruning] In addition, regression trees output constant step values per leaf, so predicting outside the training feature range repeats the nearest boundary leaf instead of extrapolating a trend. [src:sklearn-tree] [src:inria-mooc-extrapolation]

## Quick checks

```quarry-quick
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/pure-leaf-impurity
  q: What are the Gini impurity and Shannon entropy of a leaf containing 12 positive rows and 0 negative rows?
  a: Both Gini impurity and entropy equal exactly `0` because the leaf is completely pure.
  why: '`1 − 1² = 0` and `−1 · log₂(1) = 0` whenever a single class holds 100% probability.'
  cite: rpart-longintro
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/scaling-invariance
  q: Does multiplying a numeric feature by 1,000 during both training and prediction change the predictions of a CART decision tree?
  a: In exact arithmetic, and with equally good splits resolved the same way, no. Each CART midpoint threshold scales by 1,000, preserving the split partitions and predictions.
  why: Each split only compares a value with a threshold, so values kept in the same order fall into the same groups.
  cite: google-df-splitter
- id: machine-learning/trees-and-ensemble-methods/decision-trees-impurity-and-pruning/tree-extrapolation
  q: Why does a squared-error CART regression tree trained solely on home sizes from 800 to 3,000 sq ft predict the same flat value for 4,000 and 5,000 sq ft homes?
  a: With size as the sole feature, both unseen homes follow the same branches to the rightmost training leaf and receive its constant prediction (the mean training target in that leaf).
  why: Every threshold learned from these rows lies below 3,000 sq ft, so both homes go the same way at every split.
  cite: sklearn-tree
```
