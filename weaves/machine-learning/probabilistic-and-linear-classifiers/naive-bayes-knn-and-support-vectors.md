---
id: "9a9ca048-3554-58cd-b5f2-eacb9167e30f"
slug: naive-bayes-knn-and-support-vectors
title: Naive Bayes, k-NN, and SVMs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Generative Learning and Support Vector Machines'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: cmu-10601
    publisher: Carnegie Mellon University
    title: 'CMU 10-601: Naive Bayes and k-NN Classification'
    url: https://www.cs.cmu.edu/~mgormley/courses/10601/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: sklearn-svm
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: Support Vector Machines'
    url: https://scikit-learn.org/stable/modules/svm.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Naive Bayes, k-NN, and SVMs

## In plain words

Three classic classifiers illustrate starkly different modeling philosophies. **Naive Bayes** is a **generative** classifier: it models each class's prior `P(y)` and feature distribution `P(x | y)` assuming features are conditionally independent given `y`, then applies Bayes' rule. Adding **Laplace smoothing** (`+1` pseudocount) gives a positive likelihood to any in-vocabulary word absent from a class's training data instead of zeroing the product, making Multinomial Naive Bayes a fast text baseline even with tens of thousands of vocabulary terms. [src:cs229] [src:cmu-10601]

**k-Nearest Neighbors (k-NN)** is a **non-parametric, instance-based** learner: it stores the training set and predicts a new point's class by majority vote of its `k` closest neighbors (commonly after standardizing features). Small `k` (like `k = 1`) yields jagged low-bias, high-variance boundaries; larger `k` smooths noise at the cost of higher bias, and Euclidean distance becomes less informative in high dimensions. [src:islp]

A **Support Vector Machine (SVM)** is a **discriminative maximum-margin** classifier. For labels `y ∈ {−1, +1}`, linear SVM chooses `(w, b)` to maximize the geometric margin `2 / ||w||` between classes, equivalently minimizing `(1/2) ||w||² + C ∑ max(0, 1 − y_i (w^T x_i + b))` (L2 plus **hinge loss**). Only points on or inside the margin (**support vectors**) determine the boundary. Through the **kernel trick** (such as the RBF kernel `K(x, z) = exp(−γ ||x − z||²)`), SVMs compute inner products in high-dimensional nonlinear feature spaces without explicitly forming those coordinates. [src:cs229] [src:sklearn-svm]

## Picture

```quarry-visual
caption: Normal vector w stands perpendicular to the decision boundary, x+ lies on the positive margin, and the dashed segment shows the orthogonal projection of x+ onto the line spanned by w. [src:cs229]
alt: A coordinate plane showing weight vector w from (0,0) to (4,4) perpendicular to the dashed separating line through the origin, support vector x+ at (6,2) on the parallel dashed margin line, and its orthogonal projection onto w at (4,4) with angle θ between w and x+. [src:cs229]
drawing:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 4
      - w
    - - 0
      - 0
      - 6
      - 2
      - x+
    guides:
    - - -3
      - 3
      - 3
      - -3
    - - 6
      - 2
      - 4
      - 4
    - - 2
      - 6
      - 7
      - 1
    angle:
    - - 0
      - 1
      - θ
  alt: A coordinate plane showing weight vector w from (0,0) to (4,4) perpendicular to the dashed separating line through the origin, support vector x+ at (6,2) on the parallel dashed margin line, and its orthogonal projection onto w at (4,4) with angle θ between w and x+. [src:cs229]
```

![A coordinate plane showing weight vector w from (0,0) to (4,4) perpendicular to the dashed separating line through the origin, support vector x+ at (6,2) on the parallel dashed margin line, and its orthogonal projection onto w at (4,4) with angle θ between w and x+.](./assets/diagrams/naive-bayes-knn-and-support-vectors-picture-1.svg)

## Why it works

Comparing generative Naive Bayes, instance-based k-NN, and maximum-margin SVMs contrasts how inductive biases shape training cost, prediction cost, and boundary geometry. [src:islp] The kernel trick shows how inner products evaluate nonlinear decision surfaces without forming explicit high-dimensional coordinates. [src:cs229]

## The rule

Use Laplace-smoothed Naive Bayes for high-dimensional sparse text baselines, standardize features before k-NN or SVM when differing scales would distort distances or regularization, and for an RBF SVM tune `C` (margin softness) and `γ` (RBF width) on a log grid via cross-validation. [src:sklearn-svm] [src:islp]

## How to do it

1. Apply `MultinomialNB(alpha=1.0)` over word counts or TF-IDF features to establish a fast generative text benchmark. [src:cmu-10601]
2. Place `StandardScaler` ahead of `KNeighborsClassifier` and `SVC` in a `Pipeline` so large-range features do not distort Euclidean distances or RBF kernels. [src:sklearn-svm]
3. Select `k` for k-NN by odd values in cross-validation, checking that very small `k` does not memorize label noise. [src:islp]
4. Interpret linear SVM margins geometrically: `w` is perpendicular to the boundary and the full street width equals `2 / ||w||`. [src:cs229]
5. Switch from `LinearSVC` to `SVC(kernel="rbf")` only when linear boundaries underfit and sample count is moderate (under ~50,000 rows). [src:sklearn-svm]

## Worked example

```quarry-example
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/svm-margin-and-laplace-nb
  title: Compute linear SVM margin, hinge loss, and Laplace-smoothed Naive Bayes likelihood
  code: |-
    import numpy as np

    # Linear SVM hyperplane: 3*x1 + 4*x2 - 5 = 0
    w = np.array([3.0, 4.0])
    b = -5.0
    norm_w = np.linalg.norm(w)
    margin_width = 2.0 / norm_w

    for name, x, y in [("x_pos", [2.0, 0.0], 1), ("x_neg", [0.0, 1.0], -1), ("x_far", [3.0, 2.0], 1)]:
        score = float(np.dot(w, x) + b)
        hinge = max(0.0, 1.0 - y * score)
        print(f"{name}: score={score:+.1f}, signed_dist={score/norm_w:+.2f}, hinge={hinge:.2f}")
    print(f"||w||={norm_w:.1f}, full margin width=2/||w||={margin_width:.2f}")

    # Laplace smoothing (alpha=1) for an unseen in-vocab word given 4 spam word tokens, vocab V=6
    count, total_words, vocab_v = 0, 4, 6
    print(f"NB P(word|spam): raw={count/total_words:.3f}, smoothed={(count + 1)/(total_words + vocab_v):.3f}")
  stdin: ""
  output: |
    x_pos: score=+1.0, signed_dist=+0.20, hinge=0.00
    x_neg: score=-1.0, signed_dist=-0.20, hinge=0.00
    x_far: score=+12.0, signed_dist=+2.40, hinge=0.00
    ||w||=5.0, full margin width=2/||w||=0.40
    NB P(word|spam): raw=0.000, smoothed=0.100
  text: Points `x_pos` and `x_neg` have scores `±1.0` and lie `0.20` from the specified hyperplane on its `+1` and `−1` margin planes, spanning a full margin width of `2 / 5 = 0.40`. For Multinomial Naive Bayes with 4 total spam word tokens and vocabulary size `V = 6`, adding `+1` smoothing lifts an in-vocabulary word with zero spam count from `0.000` to `0.100`. [src:cs229] [src:cmu-10601]
```

## Trace

```quarry-trace
caption: Compare Naive Bayes, k-NN, and RBF SVM trade-offs side by side [src:islp]
columns:
- Classifier
- Model type
- Key strength and weakness
rows:
- cells:
  - Naive Bayes
  - Generative parametric
  - Fast on sparse text; class-conditional feature dependence can miscalibrate predicted probabilities
  text: Dependence between features conditional on the class can miscalibrate predicted probabilities even when class rankings remain usable. [src:cmu-10601]
- cells:
  - k-NN
  - Non-parametric lazy
  - Little fitting work; slow queries and sensitive to irrelevant dimensions
  text: Brute-force k-NN stores the training data and compares each query against all stored points (while indexed variants build a search structure), scaling poorly as `n` or `d` grows. [src:islp]
- cells:
  - Linear SVM
  - Discriminative margin
  - Strong in high dimensions; depends only on support vectors
  text: Maximizing `2 / ||w||` regularizes the boundary directly via L2 weight norm. [src:cs229]
- cells:
  - RBF Kernel SVM
  - Nonlinear margin
  - Captures curved boundaries; `O(n²)` to `O(n³)` training limits very large `n` [src:sklearn-svm]
  text: Large `γ` localizes the influence of support vectors and can cause overfitting. [src:sklearn-svm]
```

## The trap

Setting RBF kernel parameter `γ` too high in `SVC(kernel="rbf")` shrinks each support vector's influence to a tiny bubble around itself, hitting 100% training accuracy while classifying every nearby test point into the majority class. Similarly, forgetting `StandardScaler` before k-NN or RBF SVM lets one high-magnitude feature completely dominate Euclidean distances. [src:sklearn-svm] [src:islp]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/laplace-zero-prob
  q: Why does Multinomial Naive Bayes add Laplace smoothing (`+1`) to word counts before estimating `P(word | class)`?
  a: Without smoothing, an in-vocabulary word absent from a class's training data gives `P(word | class) = 0`, multiplying the class posterior score to zero regardless of other evidence.
  why: Adding a pseudocount gives every in-vocabulary item a strictly positive likelihood.
  cite: cmu-10601
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/svm-margin-formula
  q: In a hard-margin linear SVM with constraints `y_i (w^T x_i + b) ≥ 1`, why does minimizing `(1/2) ||w||²` maximize the geometric margin?
  a: The perpendicular distance between the `+1` and `−1` margin hyperplanes equals `2 / ||w||`, so shrinking `||w||` directly widens the margin.
  why: Minimizing `(1/2) ||w||²` is a smooth convex quadratic program equivalent to maximizing `2 / ||w||`.
  cite: cs229
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/knn-k-bias-variance
  q: How does changing `k` from `1` to `25` in k-Nearest Neighbors affect bias and variance?
  a: Variance decreases and bias increases because averaging 25 neighbors smooths local training noise and blurs sharp boundary details.
  why: At `k = 1`, the classifier memorizes every single training point (zero training error, very high variance).
  cite: islp
```
