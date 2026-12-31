---
id: "90844b77-26c4-58f7-9ad1-1e8e4bb85e1f"
slug: logistic-regression-and-cross-entropy
title: Logistic regression and softmax
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 3.1 Softmax Regression'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: google-sigmoid
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Logistic regression: Calculating a probability with the sigmoid function'
    url: https://developers.google.com/machine-learning/crash-course/logistic-regression/sigmoid-function
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: berkeley-cs189
    publisher: University of California, Berkeley
    title: 'CS 189 Lecture 17: Vanishing Gradients; ReLUs; Output Units and Losses; Neurobiology'
    url: https://people.eecs.berkeley.edu/~jrs/189s25/lec/17.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Output Units and Losses
  - id: tyagi-2024
    publisher: arXiv
    title: 'Making Sigmoid-MSE Great Again: Output Reset Challenges Softmax Cross-Entropy in Neural Network Classification'
    url: https://arxiv.org/pdf/2411.11213
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: google-thresholding
    publisher: Google Developers
    title: 'Machine Learning Crash Course: Thresholds and the confusion matrix'
    url: https://developers.google.com/machine-learning/crash-course/classification/thresholding
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: sklearn-linear-model
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 1.1. Linear Models'
    url: https://scikit-learn.org/stable/modules/linear_model.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: "1.1.11. Logistic regression"
  - id: sklearn-preprocessing
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 8.3. Preprocessing data'
    url: https://scikit-learn.org/stable/modules/preprocessing.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "8.3.1. Standardization, or mean removal and variance scaling"
  - id: sklearn-logistic-regression
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: LogisticRegression'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-logistic-regression-cv
    publisher: scikit-learn Developers
    title: 'scikit-learn API Reference: LogisticRegressionCV'
    url: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegressionCV.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-model-evaluation
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.4. Metrics and scoring: quantifying the quality of predictions'
    url: https://scikit-learn.org/stable/modules/model_evaluation.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: "3.4.4.12. Log loss"
  - id: sklearn-classification-threshold
    publisher: scikit-learn Developers
    title: 'scikit-learn User Guide: 3.3. Tuning the decision threshold for class prediction'
    url: https://scikit-learn.org/stable/modules/classification_threshold.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: northeastern-cs6140
    publisher: Northeastern University
    title: 'CS6140 discussion: Logistic Regression Trained with Different Loss Functions'
    url: https://www.khoury.northeastern.edu/home/vip/teach/MLcourse/2_GD_REG_pton_NN/lecture_notes/logistic_regression_loss_function/logistic_regression_loss.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "4 Comparison"
  - id: ubc-cs340
    publisher: University of British Columbia
    title: 'CS340 HW5 Q2 solutions: Uniqueness of MLE estimates in logistic regression'
    url: https://www.cs.ubc.ca/~arnaud/cs340/HW5_q2.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: soudry-2018
    publisher: Journal of Machine Learning Research
    title: The Implicit Bias of Gradient Descent on Separable Data
    url: https://arxiv.org/pdf/1710.10345
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: knauer-2024
    publisher: arXiv
    title: 'Squeezing lemons with hammers: An evaluation of AutoML and tabular deep learning for data-scarce classification applications'
    url: https://arxiv.org/html/2405.07662v1
    accessed: "2026-12-24"
    license: arXiv.org perpetual, non-exclusive license 1.0
---

# Logistic regression and softmax

## In plain words

Despite its name, **logistic regression** is the foundational linear model for **classification**. [src:sklearn-linear-model] For binary labels `y ∈ {0, 1}`, it computes a linear score (**logit**) `z = w^T x + b` and maps `z` into a valid probability `p = σ(z) = 1 / (1 + e^(−z))` via the **sigmoid** function. Notice that `log(p / (1 − p)) = w^T x + b`, meaning logistic regression models the **log-odds** linearly and places a linear decision hyperplane at `w^T x + b = 0` (`p = 0.5`). [src:google-sigmoid] [src:d2l]

Training minimizes **binary cross-entropy (log-loss)**: `L = −(1/n) ∑ [y_i log(p_i) + (1 − y_i) log(1 − p_i)]`. [src:sklearn-model-evaluation] Unlike MSE paired with a sigmoid (which is generally non-convex and multiplies the gradient by `2 p (1 − p)`, vanishing at the tails), binary cross-entropy is **convex** in `(w, b)` and produces the gradient `(1/n) X^T (p − y)` for `w` and `(1/n) ∑ (p_i − y_i)` for `b`. Both have the same form as in linear regression, with predicted probabilities `p`. [src:northeastern-cs6140] [src:tyagi-2024] [src:d2l]

For `K > 2` mutually exclusive classes, logistic regression generalizes directly to **softmax regression**: compute one logit `z_k = w_k^T x + b_k` per class, exponentiate, and normalize `p_k = exp(z_k) / ∑_j exp(z_j)` (subtracting `max(z)` first for numerical stability). A gradient step on multiclass cross-entropy `−log(p_y)` pushes the true class's logit up and the competing logits down. [src:d2l]

## Picture

```quarry-visual
caption: The sigmoid takes values strictly between 0% and 100% for finite logits, approaches those endpoints as limits, and equals 50% at logit 0. [src:google-sigmoid]
alt: A piecewise-linear line chart through rounded integer samples of Sigmoid probability (%) from 0% at logit -6 (approximately 0.25%) through 12% at -2, 50% at 0, 88% at 2, to 100% at logit 6 (approximately 99.75%).
drawing:
  kind: vega_lite
  params:
    spec:
      title: Logistic sigmoid probability (%)
      data:
        values:
        - z: -6
          pct: 0
        - z: -4
          pct: 2
        - z: -2
          pct: 12
        - z: -1
          pct: 27
        - z: 0
          pct: 50
        - z: 1
          pct: 73
        - z: 2
          pct: 88
        - z: 4
          pct: 98
        - z: 6
          pct: 100
      mark: line
      encoding:
        x:
          field: z
          type: quantitative
          title: Linear logit z
        "y":
          field: pct
          type: quantitative
          title: Probability (%)
  alt: A piecewise-linear line chart through rounded integer samples of Sigmoid probability (%) from 0% at logit -6 (approximately 0.25%) through 12% at -2, 50% at 0, 88% at 2, to 100% at logit 6 (approximately 99.75%).
```

![A piecewise-linear line chart through rounded integer samples of Sigmoid probability (%) from 0% at logit -6 (approximately 0.25%) through 12% at -2, 50% at 0, 88% at 2, to 100% at logit 6 (approximately 99.75%).](./assets/diagrams/logistic-regression-and-cross-entropy-picture-1.svg)

## Why it works

Neural network classifiers commonly end with a sigmoid or softmax output layer trained with cross-entropy, using the same logit-to-probability mapping and gradient form introduced here. [src:berkeley-cs189] [src:sklearn-model-evaluation] [src:d2l] Regularized logistic regression over engineered tabular features also serves as a linear probabilistic baseline before fitting nonlinear models. [src:knauer-2024]

## The rule

Train binary classifiers with sigmoid plus binary cross-entropy, and multiclass classifiers with stabilized softmax (`z − max(z)`) plus categorical cross-entropy. [src:sklearn-model-evaluation] [src:d2l] Add an L2 penalty to keep the weights finite on separable data. [src:ubc-cs340]

## How to do it

1. Standardize numeric features inside a `Pipeline` before fitting `LogisticRegression` so L2 regularization acts evenly on every coefficient. [src:sklearn-preprocessing] [src:sklearn-linear-model]
2. Avoid `exp` overflow when you compute probabilities. For a binary logit use `1 / (1 + np.exp(-z))` when `z ≥ 0` and the equal form `np.exp(z) / (1 + np.exp(z))` when `z < 0`. For multiclass logits use `softmax(z - z.max())`. [src:google-sigmoid] [src:d2l]
3. Evaluate predicted probabilities with log-loss (`cross-entropy`) alongside discrete class metrics so overconfident errors are penalized. [src:sklearn-model-evaluation] [src:d2l]
4. Tune the regularization strength on a log grid by cross-validating the whole `Pipeline`, for example with `GridSearchCV`, so each fold fits its own scaler. Version 1.10 of scikit-learn deprecated the old parameter `C` and brought in `alpha = 1 / C`, so there a larger `alpha` regularizes more. A usual range is `1e-4` to `1e4`, the default grid of `LogisticRegressionCV`. [src:sklearn-logistic-regression] [src:sklearn-logistic-regression-cv]
5. Choose the decision threshold `t` from validation costs rather than assuming `p ≥ 0.5` is optimal for imbalanced classes. [src:sklearn-classification-threshold] [src:google-thresholding]

## Worked example

```quarry-example
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/sigmoid-softmax-cross-entropy
  title: Compute sigmoid, binary cross-entropy, and stabilized softmax in NumPy
  code: |-
    import numpy as np

    z = np.array([-2.0, 0.0, 2.0])
    sigmoid = 1.0 / (1.0 + np.exp(-z))
    print("sigmoid:", np.round(sigmoid, 4).tolist())

    # Binary cross-entropy when true label y=1
    for p in (0.8, 0.1):
        print(f"y=1, p={p:.1f} -> BCE={-np.log(p):.3f}")

    # Numerically stable softmax for 3-class logits
    logits = np.array([2.0, 1.0, 0.0])
    shifted = logits - np.max(logits)
    probs = np.exp(shifted) / np.sum(np.exp(shifted))
    print("softmax:", np.round(probs, 3).tolist(), "sum=", round(float(probs.sum()), 3))
  stdin: ""
  output: |
    sigmoid: [0.1192, 0.5, 0.8808]
    y=1, p=0.8 -> BCE=0.223
    y=1, p=0.1 -> BCE=2.303
    softmax: [0.665, 0.245, 0.09] sum= 1.0
  text: The sigmoid maps symmetric logits `[−2, 0, 2]` to `[0.1192, 0.5, 0.8808]`. When `y = 1`, the confident error `p = 0.1` costs `2.303`, more than 10 times the `0.223` of `p = 0.8`. Subtracting `max(logits)` keeps every exponential at or below 1 for numerical stability while leaving the softmax probabilities (summing to `1.0`) unchanged.
```

## Trace

```quarry-trace
caption: Connect binary logistic regression to multiclass softmax regression
columns:
- Task
- Output link
- Loss formula
rows:
- cells:
  - Binary (2 classes)
  - Sigmoid σ(z)
  - −[y log p + (1 − y) log(1 − p)]
  text: One linear logit `z` suffices because `P(y = 0) = 1 − P(y = 1)`. [src:d2l]
- cells:
  - Multiclass (K classes)
  - Softmax exp(z_k) / ∑ exp(z_j)
  - −log(p_true_class)
  text: Every class gets a weight vector `w_k`, and probabilities sum to 1. [src:d2l]
- cells:
  - Multi-label (tags)
  - Independent sigmoids
  - Sum of binary cross-entropies
  text: When an item can hold multiple tags at once, classes do not compete inside a softmax. [src:d2l]
```

## The trap

If a dataset is strictly linearly separable, scaling a separating `(w, b)` up in unregularized logistic regression drives `||w|| → ∞` as training cross-entropy approaches zero, since no finite vector attains that infimum. [src:soudry-2018] Adding a positive L2 penalty or another weight constraint bounds the weights. `LogisticRegression` in scikit-learn applies an L2 penalty by default (`alpha=1.0` from version 1.10, the same strength as the older `C=1.0`). Code that sets `C` runs the other way: a **smaller** `C` is a **stronger** penalty. [src:sklearn-logistic-regression] [src:ubc-cs340]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/cross-entropy-vs-mse
  q: Why does logistic regression minimize binary cross-entropy instead of mean squared error on `σ(w^T x + b)`?
  a: Cross-entropy is convex in `(w, b)` and gives logit gradient `p − y`, whereas MSE on a sigmoid is generally non-convex and multiplies that gradient by `2 p (1 − p)`, which vanishes where the sigmoid saturates.
  why: Bernoulli maximum likelihood leads to cross-entropy, and its logarithm cancels the saturating derivative of the sigmoid.
  cite: northeastern-cs6140
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/softmax-shift
  q: Why do numerical implementations subtract `max(z)` from logits before exponentiating inside softmax?
  a: Subtracting a constant from every logit leaves softmax probabilities unchanged while making the largest exponential 1, so `exp` cannot overflow.
  why: The factor `exp(−max(z))` appears in the numerator and in every term of the denominator, so it cancels.
  cite: d2l
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/separable-weights
  q: What happens to unregularized logistic regression weights when training classes are strictly linearly separable?
  a: 'No finite weights reach the lowest loss: scaling a separating `(w, b)` up keeps driving training cross-entropy toward zero, so weight magnitudes grow without bound unless a penalty (such as L2) or a constraint stops them.'
  why: Scaling `w` and `b` up together keeps every margin positive and makes the sigmoid ever sharper, so the loss keeps falling.
  cite: soudry-2018
```
