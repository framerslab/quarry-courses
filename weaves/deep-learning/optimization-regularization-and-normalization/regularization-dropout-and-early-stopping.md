---
id: c37eec19-31ca-594a-97aa-2073961f32ee
slug: regularization-dropout-and-early-stopping
title: Regularization, dropout, and early stopping
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/optimization-regularization-and-normalization/regularization-dropout-and-early-stopping
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-dropout
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Dropout and Weight Decay'
    url: https://d2l.ai/chapter_multilayer-perceptrons/dropout.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: goodfellow-reg
    publisher: MIT Press
    title: 'Deep Learning (Chapter 7: Regularization for Deep Learning)'
    url: https://www.deeplearningbook.org/contents/regularization.html
    accessed: "2026-12-10"
    license: All rights reserved (free online HTML edition)
  - id: cs231n-opt
    publisher: Stanford University
    title: 'CS231n Course Notes: Neural Networks Part 3 (Learning and Evaluation)'
    url: https://cs231n.github.io/neural-networks-3/
    accessed: "2026-12-10"
    license: MIT
---

# Regularization, dropout, and early stopping

## In plain words

Overparameterized neural networks can fit training labels closely while scoring worse on held-out examples, producing a **generalization gap** between training loss and validation loss. Regularization techniques add parameter penalties, stochastic masks, input transforms, target smoothing, or stopping criteria during training, trading higher training loss against constrained effective capacity. [src:goodfellow-reg] [src:d2l-dropout]

**Weight decay** multiplies parameters by `(1 - eta * lambda)` on each decoupled step, shrinking weight norms toward zero. **Inverted dropout** samples a binary Bernoulli mask `m` with drop probability `p` on each training forward pass, zeroes dropped activations, and divides remaining activations by `1 - p`: `h_train = (h * m) / (1 - p)`. Scaling at train time preserves the expected activation `E[h_train] = h` so evaluation passes `h` unchanged with no runtime mask or multiplication. [src:d2l-dropout] [src:goodfellow-reg]

Three additional tools act on data, targets, and training duration. **Data augmentation** applies label-preserving transforms (such as crops, flips, or jitter) to expand effective input diversity; **label smoothing** replaces hard one-hot targets with `(1 - eps) * y + eps / K` so cross-entropy does not push logits toward infinity; and **early stopping** snapshots the weights at the lowest validation loss and halts training after a patience window with no validation gain. [src:goodfellow-reg] [src:cs231n-opt]

## Picture

```quarry-visual
caption: Inverted dropout masks and rescales activations by 1 / (1 - p) during training while acting as the identity function at evaluation time. [src:d2l-dropout]
alt: 'A two-branch forward flowchart comparing training mode and evaluation mode for inverted dropout: in training mode, activation h is multiplied by m / (1 - p) before passing to the next layer; in evaluation mode, h passes unchanged to the next layer.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        H[Hidden h] --> M{Mode}
        M -- "train()" --> D["h * mask / (1 - p)"]
        M -- "eval()" --> E["Identity: h unchanged"]
        D --> N[Next layer]
        E --> N
    title: Inverted dropout in train vs eval mode
  alt: 'A two-branch forward flowchart comparing training mode and evaluation mode for inverted dropout: in training mode, activation h is multiplied by m / (1 - p) before passing to the next layer; in evaluation mode, h passes unchanged to the next layer.'
```

![A two-branch forward flowchart comparing training mode and evaluation mode for inverted dropout: in training mode, activation h is multiplied by m / (1 - p) before passing to the next layer; in evaluation mode, h passes unchanged to the next layer.](./assets/diagrams/regularization-dropout-and-early-stopping-picture-1.svg)

## Why it works

Without the `1 / (1 - p)` scaling inside inverted dropout, turning dropout off at evaluation time multiplies the expected input magnitude into the next layer by `1 / (1 - p)`, shifting pre-activations away from the distribution seen during training. [src:d2l-dropout] Similarly, hard one-hot targets under cross-entropy reward arbitrarily large logit gaps (`z_true -> +inf`), which drives overconfident probabilities even on misclassified inputs; label smoothing bounds the optimal logit gap to a finite constant. [src:goodfellow-reg]

## The rule

Always toggle `model.train()` before training loops and `model.eval()` before validation or test inference, apply the exact same dropout mask `m / (1 - p)` during backpropagation as in the forward pass, and checkpoint the best validation weights whenever early stopping is enabled. [src:d2l-dropout] [src:cs231n-opt]

## How to do it

1. Track both training loss and validation loss every epoch to spot where validation loss flattens or rises while training loss continues falling. [src:goodfellow-reg]
2. Apply decoupled weight decay to weight matrices (typically `1e-4` to `1e-2`) while excluding 1D biases and normalization scales. [src:goodfellow-reg]
3. Insert inverted dropout (`p` often `0.1` to `0.5`) on high-parameter linear blocks during training and disable it cleanly in `eval()` mode. [src:d2l-dropout]
4. When using label smoothing (`eps` typically `0.05` to `0.1`), expect a higher minimum possible training cross-entropy floor equal to the entropy of the smoothed target distribution. [src:cs231n-opt]

## Worked example

```quarry-example
- id: deep-learning/optimization-regularization-and-normalization/regularization-dropout-and-early-stopping/inverted-dropout-and-label-smoothing
  title: Verify inverted dropout expectation preservation and label smoothing cross-entropy
  code: |-
    import numpy as np

    rng = np.random.default_rng(12)
    h = np.array((1.2, 0.8, 1.5, 0.5, 2.0, 1.0, 0.6, 1.4))
    p = 0.25

    keep = rng.random(h.shape) >= p
    h_train = h * keep / (1 - p)
    h_eval = h.copy()

    print("keep mask:", keep.astype(int).tolist())
    print("train sum vs eval sum:", f"{h_train.sum():.3f} vs {h_eval.sum():.3f}")

    trials = rng.random((20000, len(h))) >= p
    mean_train = np.mean(h * trials / (1 - p), axis=0)
    print("max mean shift over 20k masks:", f"{np.max(np.abs(mean_train - h_eval)):.4f}")

    probs = np.array((0.85, 0.10, 0.05))
    eps = 0.1
    n_classes = len(probs)
    hard_y = np.array((1.0, 0.0, 0.0))
    smooth_y = (1 - eps) * hard_y + eps / n_classes
    hard_ce = -np.sum(hard_y * np.log(probs))
    smooth_ce = -np.sum(smooth_y * np.log(probs))
    print("smooth target:", np.round(smooth_y, 4).tolist())
    print(f"CE hard={hard_ce:.4f}, CE smooth={smooth_ce:.4f}")
  stdin: ""
  output: |
    keep mask: [1, 1, 0, 0, 1, 0, 1, 0]
    train sum vs eval sum: 6.133 vs 9.000
    max mean shift over 20k masks: 0.0041
    smooth target: [0.9333, 0.0333, 0.0333]
    CE hard=0.1625, CE smooth=0.3283
  text: On one single draw (`p = 0.25`), the mask drops 4 of 8 units (`train sum 6.133 vs eval sum 9.000`), but averaged across 20,000 masks the inverted-dropout mean matches `h_eval` within `0.0041`. Smoothing a 3-class target with `eps = 0.1` shifts targets to `[0.9333, 0.0333, 0.0333]` and raises cross-entropy on `[0.85, 0.10, 0.05]` from `0.1625` to `0.3283`. [src:d2l-dropout] [src:goodfellow-reg]
```

## Trace

```quarry-trace
caption: Compare deep network regularization mechanisms and their train vs eval behavior [src:goodfellow-reg] [src:d2l-dropout]
columns:
- Technique
- Train-time action
- Eval-time action
rows:
- cells:
  - Weight decay
  - 'Decoupled: w *= (1 - lr * lambda); coupled L2 adds lambda * w to grad'
  - No extra decay op; uses the saved weights
  text: Decoupled weight decay multiplies the current weights by (1 - lr * lambda) as part of each update; coupled L2 regularization adds lambda * w to the gradient before the optimizer processes it. [src:goodfellow-reg]
- cells:
  - Inverted dropout
  - Zeroes units with prob p; scales rest by 1/(1-p)
  - Identity pass-through
  text: Applies a random binary mask per training forward pass while dividing kept units by (1 - p) so expected activation magnitude matches evaluation mode. [src:d2l-dropout]
- cells:
  - Label smoothing
  - Replaces hard 1/0 target with (1-eps)*y + eps/K
  - Evaluate standard accuracy or NLL
  text: Bounds the optimal logit gap to a finite constant and softens predicted probabilities. [src:cs231n-opt]
- cells:
  - Early stopping
  - Snapshots weights at lowest validation metric
  - Loads best saved checkpoint
  text: Halts training after validation loss fails to decrease over a set patience window and restores the checkpoint with the lowest observed validation loss. [src:goodfellow-reg]
```

## The trap

Leaving a model in training mode during validation or production inference keeps dropout masks active, injecting random noise into predictions and making repeated calls on the same input return different answers. Another common mistake is adding strong dropout and heavy weight decay when the model is already underfitting (high training error), which shrinks capacity further instead of addressing bias. [src:d2l-dropout] [src:cs231n-opt]

## Quick checks

```quarry-quick
- id: deep-learning/optimization-regularization-and-normalization/regularization-dropout-and-early-stopping/inverted-dropout-factor
  q: With inverted dropout probability `p = 0.5`, an active hidden unit has raw value `2`. What value does it pass forward during training, and what value during evaluation?
  a: During training it passes `2 / (1 - 0.5) = 4` whenever kept (and `0` when dropped); during evaluation it passes `2` unchanged.
  why: Its expected training output is `0.5 * 4 + 0.5 * 0 = 2`, matching evaluation mode exactly.
  cite: d2l-dropout
- id: deep-learning/optimization-regularization-and-normalization/regularization-dropout-and-early-stopping/label-smoothing-floor
  q: On a 3-class task with label smoothing `eps = 0.1`, the exact smoothed target `(14/15, 1/30, 1/30)` has Shannon entropy `H(q) ~= 0.291` nats. If training accuracy reaches 99% while training cross-entropy levels off near `0.30`, why can the loss never reach `0`?
  a: Because cross-entropy `H(q, p) = H(q) + KL(q || p)` is bounded below by `H(q) ~= 0.291` nats (attained at `p = q`), even an exact probability match cannot drive training cross-entropy below `0.291`.
  why: Smoothed targets have positive Shannon entropy `H(q) > 0`, raising the minimum attainable cross-entropy floor above `0`.
  cite: goodfellow-reg
- id: deep-learning/optimization-regularization-and-normalization/regularization-dropout-and-early-stopping/early-stopping-checkpoint
  q: An early stopping loop uses `patience = 5` and stops at epoch 28 after validation loss reached its lowest value at epoch 23 and failed to decrease over epochs 24 through 28. Which checkpoint should you keep?
  a: Keep the checkpoint saved at epoch 23 (the epoch with the lowest validation loss), not the final weights from epoch 28.
  why: The five patience epochs checked whether validation loss would fall below the epoch-23 minimum before halting training.
  cite: goodfellow-reg
```
