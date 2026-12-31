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
    title: CS229 Lecture Notes
    url: https://cs229.stanford.edu/main_notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "4 Generative learning algorithms; 5 Kernel methods; 6 Support vector machines"
  - id: islr
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in R (first edition, seventh printing)
    url: https://www.statlearning.com/s/ISLR-Seventh-Printing.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "2.2.3 The Classification Setting; 4.6.6 An Application to Caravan Insurance Data"
  - id: sklearn-svm
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.4. Support Vector Machines'
    url: https://scikit-learn.org/stable/modules/svm.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
  - id: sklearn-naive-bayes
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.9. Naive Bayes'
    url: https://scikit-learn.org/stable/modules/naive_bayes.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.9.2. Multinomial Naive Bayes"
  - id: sklearn-neighbors
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.6. Nearest Neighbors'
    url: https://scikit-learn.org/stable/modules/neighbors.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-calibration
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.16. Probability calibration'
    url: https://scikit-learn.org/stable/modules/calibration.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "1.16.1. Calibration curves"
  - id: sklearn-preprocessing
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 8.3. Preprocessing data'
    url: https://scikit-learn.org/stable/modules/preprocessing.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "8.3.1. Standardization, or mean removal and variance scaling"
  - id: sklearn-svc
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: SVC'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-rbf-parameters
    publisher: scikit-learn Developers
    title: 'scikit-learn Examples: RBF SVM parameters'
    url: https://scikit-learn.org/stable/auto_examples/svm/plot_rbf_parameters.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: mit-6034-svm
    publisher: Massachusetts Institute of Technology
    title: "6.034: An Idiot’s guide to Support vector machines (SVMs)"
    url: https://web.mit.edu/6.034/wwwbob/svm-notes-long-08.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Maximizing the margin (aka street width)
  - id: keerthi-lin-2003
    publisher: National Taiwan University
    title: Asymptotic Behaviors of Support Vector Machines with Gaussian Kernel
    url: https://www.csie.ntu.edu.tw/~cjlin/papers/limit.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ibm-knn
    publisher: IBM
    title: What is the k-nearest neighbors algorithm?
    url: https://www.ibm.com/think/topics/knn
    accessed: "2026-12-24"
    license: All rights reserved
---

# Naive Bayes, k-NN, and SVMs

## In plain words

Three classic classifiers illustrate starkly different modeling philosophies. **Naive Bayes** is a **generative** classifier: it models each class's prior `P(y)` and feature distribution `P(x | y)` assuming features are conditionally independent given `y`, then applies Bayes' rule. [src:cs229] Adding **Laplace smoothing** (`+1` pseudocount) gives a positive likelihood to any in-vocabulary word absent from a class's training data instead of zeroing the product, making Multinomial Naive Bayes a fast text baseline even with tens of thousands of vocabulary terms. [src:cs229] [src:sklearn-naive-bayes]

**k-Nearest Neighbors (k-NN)** is a **non-parametric, instance-based** learner: it stores the training set and predicts a new point's class by majority vote of its `k` closest neighbors (commonly after standardizing features). [src:sklearn-neighbors] [src:islr] Small `k` (like `k = 1`) yields jagged low-bias, high-variance boundaries; larger `k` smooths noise at the cost of higher bias, and Euclidean distance becomes less informative in high dimensions. [src:islr] [src:sklearn-neighbors]

A **Support Vector Machine (SVM)** is a **discriminative maximum-margin** classifier. For labels `y ∈ {−1, +1}` that a line can separate, the **hard-margin** linear SVM chooses `(w, b)` to maximize the geometric margin `2 / ||w||` between classes while every point keeps `y_i (w^T x_i + b) ≥ 1`. The **soft-margin** SVM minimizes `(1/2) ||w||² + C ∑ max(0, 1 − y_i (w^T x_i + b))` (L2 plus **hinge loss**), trading a wide margin against violations; a larger `C` penalizes them more heavily. [src:cs229] [src:mit-6034-svm] [src:sklearn-svm] Only the **support vectors**, the points on the margin or on the wrong side of it, determine the boundary. [src:sklearn-svm] Through the **kernel trick** (such as the RBF kernel `K(x, z) = exp(−γ ||x − z||²)`), SVMs compute inner products in high-dimensional nonlinear feature spaces without explicitly forming those coordinates. [src:sklearn-svm] [src:cs229]

## Picture

```quarry-visual
caption: 'The arrow w shows only a direction: the weight vector stands perpendicular to the decision boundary. [src:cs229] The point x+ lies on the positive margin, and the dashed segment shows its orthogonal projection onto the line spanned by w. With margin scores of ±1, the weights themselves would be (1/8, 1/8).'
alt: A coordinate plane showing the direction of weight vector w, not its length, as an arrow from (0,0) to (4,4), perpendicular to the dashed separating line through the origin, support vector x+ at (6,2) on the parallel dashed margin line, and its orthogonal projection onto the line of w at (4,4) with angle θ between w and x+.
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
  alt: A coordinate plane showing the direction of weight vector w, not its length, as an arrow from (0,0) to (4,4), perpendicular to the dashed separating line through the origin, support vector x+ at (6,2) on the parallel dashed margin line, and its orthogonal projection onto the line of w at (4,4) with angle θ between w and x+.
```

![A coordinate plane showing the direction of weight vector w, not its length, as an arrow from (0,0) to (4,4), perpendicular to the dashed separating line through the origin, support vector x+ at (6,2) on the parallel dashed margin line, and its orthogonal projection onto the line of w at (4,4) with angle θ between w and x+.](./assets/diagrams/naive-bayes-knn-and-support-vectors-picture-1.svg)

## Why it works

Comparing generative Naive Bayes, instance-based k-NN, and maximum-margin SVMs contrasts how inductive biases shape training cost, prediction cost, and boundary geometry. [src:sklearn-naive-bayes] [src:sklearn-neighbors] [src:sklearn-svm]

## The rule

Start sparse text with Laplace-smoothed Naive Bayes. [src:sklearn-naive-bayes] Standardize features of differing scales before k-NN or an SVM. [src:islr] [src:sklearn-svm] [src:sklearn-preprocessing] For an RBF SVM, tune `C` and `γ` on a log grid by cross-validation. [src:sklearn-rbf-parameters] [src:sklearn-svm]

## How to do it

1. Apply `MultinomialNB(alpha=1.0)` over word counts or TF-IDF features to establish a fast generative text benchmark. [src:sklearn-naive-bayes]
2. For dense numeric features, place `StandardScaler` ahead of `KNeighborsClassifier` and `SVC` in a `Pipeline` so large-range features do not distort Euclidean distances or RBF kernels. Sparse input needs `StandardScaler(with_mean=False)`, because centering would fill in its zeros. [src:sklearn-svm] [src:islr] [src:sklearn-preprocessing]
3. Select `k` for k-NN by cross-validation, with odd values when there are two classes so votes cannot tie, and check that a very small `k` does not memorize label noise. [src:ibm-knn] [src:islr] [src:sklearn-neighbors]
4. Interpret linear SVM margins geometrically: `w` is perpendicular to the boundary and the full street width equals `2 / ||w||`. [src:cs229] [src:mit-6034-svm]
5. Switch from `LinearSVC` to `SVC(kernel="rbf")` only when linear boundaries underfit and sample count is moderate (up to tens of thousands of rows). [src:sklearn-svc] [src:islr]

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
  text: Points `x_pos` and `x_neg` have scores `±1.0` and lie `0.20` from the specified hyperplane on its `+1` and `−1` margin planes, spanning a full margin width of `2 / 5 = 0.40`. For Multinomial Naive Bayes with 4 total spam word tokens and vocabulary size `V = 6`, adding `+1` smoothing lifts an in-vocabulary word with zero spam count from `0.000` to `0.100`.
```

## Trace

```quarry-trace
caption: Compare Naive Bayes, k-NN, and RBF SVM trade-offs side by side
columns:
- Classifier
- Model type
- Key strength and weakness
rows:
- cells:
  - Naive Bayes
  - Generative parametric
  - Fast on sparse text; class-conditional feature dependence can miscalibrate predicted probabilities
  text: Dependence between features conditional on the class can miscalibrate predicted probabilities even when class rankings remain usable. [src:sklearn-calibration] [src:sklearn-naive-bayes]
- cells:
  - k-NN
  - Non-parametric lazy
  - Little fitting work; slow queries and sensitive to irrelevant dimensions
  text: Brute-force k-NN stores the training data and compares each query against all stored points (while indexed variants build a search structure), scaling poorly as `n` or `d` grows. [src:sklearn-neighbors]
- cells:
  - Linear SVM
  - Discriminative margin
  - Strong in high dimensions; depends only on support vectors
  text: A training point outside the margin on its own side has a hinge loss of 0, so it pulls the boundary nowhere. [src:sklearn-svm] [src:mit-6034-svm]
- cells:
  - RBF Kernel SVM
  - Nonlinear margin
  - Captures curved boundaries; `O(n²)` to `O(n³)` training limits very large `n` [src:sklearn-svm] [src:islr]
  text: Large `γ` localizes the influence of support vectors and can cause overfitting. [src:sklearn-rbf-parameters]
```

## The trap

Setting RBF kernel parameter `γ` too high in `SVC(kernel="rbf")` shrinks each support vector's influence to a tiny bubble around itself, and tuning `C` cannot repair it. [src:sklearn-rbf-parameters] When one class has more rows, new points outside those bubbles then usually go to that class. [src:keerthi-lin-2003] Similarly, forgetting `StandardScaler` before k-NN or RBF SVM can let a feature with a much larger spread dominate Euclidean distances. [src:islr] [src:sklearn-preprocessing]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/laplace-zero-prob
  q: Why does Multinomial Naive Bayes add Laplace smoothing (`+1`) to word counts before estimating `P(word | class)`?
  a: Without smoothing, an in-vocabulary word absent from a class's training data gives `P(word | class) = 0`, multiplying the class posterior score to zero regardless of other evidence.
  why: Adding a pseudocount gives every in-vocabulary item a strictly positive likelihood.
  cite: cs229
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/svm-margin-formula
  q: In a hard-margin linear SVM with constraints `y_i (w^T x_i + b) ≥ 1`, why does minimizing `(1/2) ||w||²` maximize the geometric margin?
  a: The perpendicular distance between the `+1` and `−1` margin hyperplanes equals `2 / ||w||`, so shrinking `||w||` directly widens the margin.
  why: A point on either margin hyperplane has score `±1`, and dividing the size of a score by `||w||` gives the distance, so each hyperplane lies `1 / ||w||` from the boundary.
  cite: cs229
- id: machine-learning/probabilistic-and-linear-classifiers/naive-bayes-knn-and-support-vectors/knn-k-bias-variance
  q: How does changing `k` from `1` to `25` in k-Nearest Neighbors affect bias and variance?
  a: Variance tends to fall and bias tends to rise, because averaging 25 neighbors smooths local training noise and blurs sharp boundary details.
  why: At `k = 1` the closest single training point decides, so one noisy label changes every prediction around it.
  cite: islr
```
