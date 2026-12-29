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
  - id: islp
    publisher: Springer / ISLR Authors
    title: An Introduction to Statistical Learning with Applications in Python (ISLP)
    url: https://www.statlearning.com/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Softmax Regression and Cross-Entropy'
    url: https://d2l.ai/
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Classification and Logistic Regression'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Logistic regression and softmax

## In plain words

Despite its name, **logistic regression** is the foundational linear model for **classification**. For binary labels `y ∈ {0, 1}`, it computes a linear score (**logit**) `z = w^T x + b` and maps `z` into a valid probability `p = σ(z) = 1 / (1 + e^(−z))` via the **sigmoid** function. Notice that `log(p / (1 − p)) = w^T x + b`, meaning logistic regression models the **log-odds** linearly and places a linear decision hyperplane at `w^T x + b = 0` (`p = 0.5`). [src:islp] [src:d2l]

Training minimizes **binary cross-entropy (log-loss)**: `L = −(1/n) ∑ [y_i log(p_i) + (1 − y_i) log(1 − p_i)]`. Unlike MSE paired with a sigmoid (which is generally non-convex and multiplies the gradient by `2 p (1 − p)`, vanishing at the tails), binary cross-entropy is **convex** in `(w, b)` and produces the gradient `(1/n) X^T (p − y)`, which is identical in form to linear regression with predicted probabilities `p`. [src:cs229] [src:d2l]

For `K > 2` mutually exclusive classes, logistic regression generalizes directly to **softmax regression**: compute one logit `z_k = w_k^T x + b_k` per class, exponentiate, and normalize `p_k = exp(z_k) / ∑_j exp(z_j)` (subtracting `max(z)` first for numerical stability). Minimizing multiclass cross-entropy `−log(p_y)` increases the true class's logit while pushing competing class logits down. [src:d2l] [src:islp]

## Picture

```quarry-visual
caption: The sigmoid takes values strictly between 0% and 100% for finite logits, approaches those endpoints as limits, and equals 50% at logit 0. [src:d2l]
alt: A piecewise-linear line chart through rounded integer samples of Sigmoid probability (%) from 0% at logit -6 (approximately 0.25%) through 12% at -2, 50% at 0, 88% at 2, to 100% at logit 6 (approximately 99.75%). [src:d2l]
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
  alt: A piecewise-linear line chart through rounded integer samples of Sigmoid probability (%) from 0% at logit -6 (approximately 0.25%) through 12% at -2, 50% at 0, 88% at 2, to 100% at logit 6 (approximately 99.75%). [src:d2l]
```

![A piecewise-linear line chart through rounded integer samples of Sigmoid probability (%) from 0% at logit -6 (approximately 0.25%) through 12% at -2, 50% at 0, 88% at 2, to 100% at logit 6 (approximately 99.75%).](./assets/diagrams/logistic-regression-and-cross-entropy-picture-1.svg)

## Why it works

Neural network classifiers end with a sigmoid or softmax output layer trained with cross-entropy, using the same logit-to-probability mapping and gradient form introduced here. [src:d2l] Regularized logistic regression over engineered tabular features also serves as a linear probabilistic baseline before fitting nonlinear models. [src:islp]

## The rule

Train binary classifiers with sigmoid plus binary cross-entropy and multiclass classifiers with numerically stabilized softmax (`z − max(z)`) plus categorical cross-entropy. Adding a positive L2 penalty (controlled via inverse regularization strength `C = 1 / λ` in scikit-learn) is one way to keep weights finite on separable data. [src:d2l] [src:cs229]

## How to do it

1. Standardize numeric features inside a `Pipeline` before fitting `LogisticRegression` so L2 regularization acts evenly on every coefficient. [src:islp]
2. Compute probabilities via `p = 1 / (1 + np.exp(-z))` for binary tasks or `softmax(z - z.max())` for multiclass tasks to prevent `exp` overflow. [src:d2l]
3. Evaluate predicted probabilities with log-loss (`cross-entropy`) alongside discrete class metrics so overconfident errors are penalized. [src:d2l]
4. Tune inverse regularization strength `C = 1 / λ` on a log grid (`0.01` to `100`) using stratified cross-validation. [src:islp]
5. Choose the decision threshold `t` from validation costs rather than assuming `p ≥ 0.5` is optimal for imbalanced classes. [src:islp]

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
  text: The sigmoid maps symmetric logits `[−2, 0, 2]` to `[0.1192, 0.5, 0.8808]`. A confident error (`p = 0.1` when `y = 1`) incurs over 10× higher cross-entropy (`2.303`) than `p = 0.8` (`0.223`). Subtracting `max(logits)` bounds each exponential in `(0, 1]` for numerical stability while leaving the softmax probabilities (summing to `1.0`) unchanged. [src:d2l] [src:cs229]
```

## Trace

```quarry-trace
caption: Connect binary logistic regression to multiclass softmax regression [src:d2l]
columns:
- Task
- Output link
- Loss formula
rows:
- cells:
  - Binary (2 classes)
  - Sigmoid σ(z)
  - −[y log p + (1 − y) log(1 − p)]
  text: One linear logit `z` suffices because `P(y = 0) = 1 − P(y = 1)`. [src:islp]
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

If a dataset is strictly linearly separable, scaling a separating vector in unregularized logistic regression drives `||w|| → ∞` as training cross-entropy approaches zero, since no finite vector attains that infimum. Adding a positive L2 penalty (enabled by default in scikit-learn via `C`) or another weight constraint bounds the weights; remember that **larger** `C` means **weaker** regularization (`C = 1 / λ`). [src:islp] [src:d2l]

## Quick checks

```quarry-quick
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/cross-entropy-vs-mse
  q: Why does logistic regression minimize binary cross-entropy instead of mean squared error on `σ(w^T x + b)`?
  a: Cross-entropy is convex in `(w, b)` and gives logit gradient `p − y`, whereas MSE on a sigmoid is generally non-convex and multiplies that gradient by `2 p (1 − p)`, which vanishes at the tails.
  why: Cross-entropy arises directly from Bernoulli maximum likelihood and cancels the saturating sigmoid derivative.
  cite: d2l
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/softmax-shift
  q: Why do numerical implementations subtract `max(z)` from logits before exponentiating inside softmax?
  a: Subtracting a constant from every logit leaves softmax probabilities unchanged while putting the largest exponential at 1 and avoiding `exp(z)` overflow.
  why: A common factor `exp(−max(z))` cancels identically in numerator and denominator.
  cite: d2l
- id: machine-learning/probabilistic-and-linear-classifiers/logistic-regression-and-cross-entropy/separable-weights
  q: What happens to unregularized logistic regression weights when training classes are strictly linearly separable?
  a: Scaling a separating parameter vector drives training cross-entropy toward zero, so no finite vector attains that infimum and weight magnitudes diverge unless a penalty (such as L2) or constraint bounds them.
  why: Scaling `w` upward sharpens the sigmoid indefinitely whenever every margin is positive.
  cite: islp
```
