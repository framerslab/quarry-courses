---
id: "82ea28eb-a106-5aa7-9105-1b5b624bffba"
slug: loss-functions-and-softmax-cross-entropy
title: Loss functions and softmax cross-entropy
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/neural-foundations-and-backpropagation/loss-functions-and-softmax-cross-entropy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-softmax
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Softmax Regression'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: d2l-softmax-implementation
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Softmax Regression Implementation'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression-scratch.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-linear-regression
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Linear Regression'
    url: https://d2l.ai/chapter_linear-regression/linear-regression.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-backprop
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Backpropagation'
    url: https://d2l.ai/chapter_multilayer-perceptrons/backprop.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
    section: "4.3.2.2 The Backward Pass"
  - id: pytorch-nn
    publisher: PyTorch Foundation
    title: 'PyTorch 2.16 documentation: CrossEntropyLoss'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.CrossEntropyLoss.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pytorch-bce
    publisher: PyTorch Foundation
    title: 'PyTorch 2.16 documentation: BCEWithLogitsLoss'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.BCEWithLogitsLoss.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cppreference-exp
    publisher: cppreference.com
    title: std::exp, std::expf, std::expl
    url: https://en.cppreference.com/cpp/numeric/math/exp
    accessed: "2026-12-24"
    license: CC BY-SA 3.0
    section: Notes
---

# Loss functions and softmax cross-entropy

## In plain words

A **loss function** turns model predictions and ground-truth targets into a single scalar objective that gradients can minimize. For continuous targets, mean squared error (MSE) squares residuals `(y_hat - y)^2` and weights large outliers quadratically, whereas **Huber loss** behaves quadratically near zero error and linearly beyond a threshold `delta`. [src:d2l-linear-regression]

For multi-class classification across `K` mutually exclusive classes, the final affine layer emits raw **logits** `z`. The **softmax** map converts logits into a valid probability vector `p_k = exp(z_k) / sum_j exp(z_j)`, and **cross-entropy loss** computes the negative log-probability of the true class `y`: `L = -log(p_y)`. [src:d2l-softmax] Evaluating `exp(z_k)` directly on large logits overflows 64-bit floating point (`exp(1000) -> inf`), producing `nan` in the ratio `inf / inf`. [src:d2l-softmax-implementation] [src:cppreference-exp]

Subtracting `m = max_j z_j` from every logit before exponentiating leaves the mathematical probabilities identical because `exp(z_k - m) / sum_j exp(z_j - m) = exp(-m) exp(z_k) / (exp(-m) sum_j exp(z_j))`, while bounding every exponent to `<= 0`. [src:d2l-softmax] [src:d2l-softmax-implementation] Combining log-softmax with cross-entropy yields the **log-sum-exp trick** and a compact analytical gradient with respect to the logits: `dL/dz = (p - one_hot(y)) / N` averaged over a batch of size `N`. [src:d2l-softmax-implementation] [src:d2l-backprop]

## Picture

```quarry-visual
caption: Subtracting the row maximum stabilizes softmax exponentiation, while differentiating batch-averaged softmax cross-entropy yields the logit gradient (p - one_hot(y)) / N. [src:d2l-softmax-implementation] [src:d2l-backprop]
alt: A left-to-right diagram showing raw logits z flowing into a shift block s = z - max(z), then into log-probabilities log p = s - log(sum(exp(s))), then into cross-entropy loss L = -mean(log p_y), with a dashed backward arrow showing dL/dz = (p - one_hot(y)) / N.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Z[Logits z] --> S["Shift s = z - max(z)"]
        S --> P["log p = s - log(sum(exp(s)))"]
        P --> L["Loss L = -mean(log p_y)"]
        L -. "dL/dz = (p - one_hot(y)) / N" .-> Z
    title: Numerically stable softmax cross-entropy
  alt: A left-to-right diagram showing raw logits z flowing into a shift block s = z - max(z), then into log-probabilities log p = s - log(sum(exp(s))), then into cross-entropy loss L = -mean(log p_y), with a dashed backward arrow showing dL/dz = (p - one_hot(y)) / N.
```

![A left-to-right diagram showing raw logits z flowing into a shift block s = z - max(z), then into log-probabilities log p = s - log(sum(exp(s))), then into cross-entropy loss L = -mean(log p_y), with a dashed backward arrow showing dL/dz = (p - one_hot(y)) / N.](./assets/diagrams/loss-functions-and-softmax-cross-entropy-picture-1.svg)

## Why it works

Computing `log(softmax(z))` in two separate floating-point stages risks both overflow in `exp(z)` and underflow to `log(0) = -inf` when a probability rounds to zero. [src:d2l-softmax-implementation] Computing the log-probabilities directly from the shifted logits avoids both and exposes the clean `(p - one_hot(y)) / N` residual that scales proportionally to prediction error rather than saturating like squared error on probabilities. [src:d2l-softmax-implementation] [src:d2l-backprop] [src:d2l-softmax]

## The rule

Pass raw logits (never pre-softmaxed probabilities) into fused cross-entropy or binary-cross-entropy-with-logits routines, apply row-maximum subtraction only to multi-class softmax (never shift binary logits passed to sigmoid, because sigmoid probabilities change under a shift), [src:pytorch-nn] [src:pytorch-bce] [src:d2l-softmax] and verify that batch reduction (`mean` vs `sum`) matches your learning rate scaling. [src:pytorch-nn] [src:d2l-linear-regression]

## How to do it

1. For multi-class classification, keep the final layer as a raw affine projection producing logits of shape `(N, K)` (binary tasks instead pass unshifted `(N, 1)` logits to `BCEWithLogitsLoss`). [src:pytorch-nn] [src:pytorch-bce]
2. For multi-class softmax, compute `m = np.max(logits, axis=1, keepdims=True)` and subtract `m` from each row so the largest shifted entry equals 0. [src:d2l-softmax-implementation]
3. Evaluate `log_probs = shifted - np.log(np.sum(np.exp(shifted), axis=1, keepdims=True))`, gather `-log_probs[row, target]` per example, and average across the `N` batch rows to obtain the scalar batch-mean loss. [src:d2l-softmax-implementation]
4. Compute the gradient of that batch-mean loss directly as `(probs - one_hot(targets)) / N` with `probs = np.exp(log_probs)` without differentiating through separate `exp` and `log` passes. [src:d2l-backprop]

## Worked example

```quarry-example
- id: deep-learning/neural-foundations-and-backpropagation/loss-functions-and-softmax-cross-entropy/stable-softmax-and-grad-check
  title: Verify log-sum-exp log-softmax stability and cross-entropy gradient
  code: |-
    import numpy as np

    def log_softmax(logits):
        shifted = logits - np.max(logits, axis=1, keepdims=True)
        return shifted - np.log(np.sum(np.exp(shifted), axis=1, keepdims=True))

    extreme = np.array(((1000.0, 1001.0, 999.0),))
    print("stable softmax on large logits:", np.round(np.exp(log_softmax(extreme))[0], 4).tolist())

    logits = np.array((
        (2.0, 1.0, 0.1),
        (-0.5, 1.5, 0.3),
        (0.2, -0.4, 1.8),
    ))
    targets = np.array((0, 1, 2))
    n = len(targets)

    log_probs = log_softmax(logits)
    probs = np.exp(log_probs)
    loss = -np.mean(log_probs[np.arange(n), targets])

    one_hot = np.zeros_like(probs)
    one_hot[np.arange(n), targets] = 1
    grad_analytic = (probs - one_hot) / n

    eps = 1e-6
    grad_num = np.zeros_like(logits)
    for i in range(logits.shape[0]):
        for j in range(logits.shape[1]):
            l_plus = logits.copy()
            l_minus = logits.copy()
            l_plus[i, j] += eps
            l_minus[i, j] -= eps
            loss_p = -np.mean(log_softmax(l_plus)[np.arange(n), targets])
            loss_m = -np.mean(log_softmax(l_minus)[np.arange(n), targets])
            grad_num[i, j] = (loss_p - loss_m) / (2 * eps)

    print("cross-entropy loss:", f"{loss:.4f}")
    print("row 0 probs:", np.round(probs[0], 4).tolist())
    print("grad max abs diff:", f"{np.max(np.abs(grad_analytic - grad_num)):.2e}")
  stdin: ""
  output: |
    stable softmax on large logits: [0.2447, 0.6652, 0.09]
    cross-entropy loss: 0.3504
    row 0 probs: [0.659, 0.2424, 0.0986]
    grad max abs diff: 4.89e-11
  text: Subtracting the row maximum turns `(1000, 1001, 999)` into `(-1, 0, -2)` so `log_softmax` stays finite (`exp(log_softmax) = [0.2447, 0.6652, 0.09]`), computing cross-entropy directly from `log_probs` avoids taking `log(0)` on underflowed probabilities, and `(probs - one_hot) / n` matches central finite differences within `4.89e-11`.
```

## Trace

```quarry-trace
caption: Match task output types to their standard loss functions and logit conventions
columns:
- Task
- Output shape
- Loss and expectation
rows:
- cells:
  - Regression
  - (N, 1) real
  - MSE or Huber on raw predictions
  text: MSE penalizes large residuals quadratically; Huber caps the gradient magnitude past delta. [src:d2l-linear-regression]
- cells:
  - Binary classification
  - (N, 1) logit
  - BCEWithLogitsLoss on raw logit
  text: Fuses sigmoid and binary cross-entropy with log-sum-exp stability for a single probability. [src:pytorch-bce]
- cells:
  - Multi-class (exclusive)
  - (N, K) logits
  - CrossEntropyLoss on raw logits + integer class id
  text: Assumes exactly one true class per sample and computes -log(softmax(z)_y). [src:d2l-softmax]
- cells:
  - Multi-label (independent)
  - (N, K) logits
  - BCEWithLogitsLoss independently per label
  text: Uses K independent sigmoids so multiple classes can be active simultaneously. [src:pytorch-bce]
```

## The trap

Applying `softmax` inside the model's `forward()` method and then passing those probabilities into a framework's `CrossEntropyLoss` applies softmax a second time. [src:pytorch-nn] [src:d2l-softmax-implementation] The second softmax then traps the training loss above a positive floor: the model trains, but its loss cannot come close to zero. [src:d2l-softmax-implementation]

## Quick checks

```quarry-quick
- id: deep-learning/neural-foundations-and-backpropagation/loss-functions-and-softmax-cross-entropy/shift-invariance
  q: Adding a constant `c = -500` to every element of a logit vector `z` changes the raw scores dramatically. How does it change `softmax(z)`?
  a: It does not change `softmax(z)` at all, because `exp(c)` factors out of both numerator and denominator and cancels.
  why: 'Choosing `c = -max(z)` uses this freedom: every shifted score is then at most 0, so no exponential can overflow.'
  cite: d2l-softmax
- id: deep-learning/neural-foundations-and-backpropagation/loss-functions-and-softmax-cross-entropy/double-softmax-bug
  q: A 10-class classifier applies `softmax` on its last layer and passes those probabilities into `CrossEntropyLoss`. Why does the true-class probability that the loss sees stay far below `1` even when the classifier's own softmax output is a perfect one-hot vector?
  a: '`CrossEntropyLoss` expects raw logits and applies `log_softmax` internally; feeding probabilities confined to `[0, 1]` bounds the logit spread to at most `1`, so even a one-hot vector `(1, 0, ..., 0)` yields a second-softmax probability of `e / (e + 9) ~= 0.232`.'
  why: Compressing class scores into `[0, 1]` before `CrossEntropyLoss` caps the maximum probability at `e / (e + 9)` and floors cross-entropy loss at `-log(e / (e + 9)) ~= 1.46`.
  cite: pytorch-nn
- id: deep-learning/neural-foundations-and-backpropagation/loss-functions-and-softmax-cross-entropy/grad-formula
  q: For a single training example (`N = 1`) with true class 0 and softmax probabilities `[0.7, 0.2, 0.1]`, what is the gradient of cross-entropy loss with respect to the logits?
  a: '`[-0.3, 0.2, 0.1]`, obtained directly from `p - one_hot(y)`.'
  why: The gradient pushes the true class logit upward (negative gradient reduces loss when subtracted) and pushes incorrect class logits downward in proportion to their probability mass.
  cite: d2l-softmax
```
