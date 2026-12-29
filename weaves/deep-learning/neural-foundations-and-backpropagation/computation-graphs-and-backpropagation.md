---
id: "5c0c2fb0-8764-5f1f-9ba3-6398b979e112"
slug: computation-graphs-and-backpropagation
title: Computation graphs and backpropagation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/neural-foundations-and-backpropagation/computation-graphs-and-backpropagation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-backprop
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Forward Propagation, Backward Propagation, and Computational Graphs'
    url: https://d2l.ai/chapter_multilayer-perceptrons/backprop.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: goodfellow-dl
    publisher: MIT Press
    title: 'Deep Learning (Chapter 6: Deep Feedforward Networks)'
    url: https://www.deeplearningbook.org/contents/mlp.html
    accessed: "2026-12-10"
    license: All rights reserved (free online HTML edition)
  - id: cs231n-backprop
    publisher: Stanford University
    title: 'CS231n Course Notes: Backpropagation, Intuitions'
    url: https://cs231n.github.io/optimization-2/
    accessed: "2026-12-10"
    license: MIT
---

# Computation graphs and backpropagation

## In plain words

Every forward pass through a neural network defines a directed acyclic **computation graph** whose nodes are intermediate tensors and whose edges are elementary operations such as matrix multiplication, addition, and ReLU. During forward execution, each node computes its output and caches the minimal activations needed to evaluate its local derivative later. [src:d2l-backprop] [src:cs231n-backprop]

To minimize a scalar loss `L` that depends on millions of parameters, **backpropagation** runs **reverse-mode automatic differentiation** from `L` back to the inputs. Each node receives an upstream gradient `dL/dy` from its consumers and computes a **vector-Jacobian product (VJP)** to pass `dL/dx = (dL/dy) * (dy/dx)` to each input without materializing full Jacobian matrices. [src:goodfellow-dl] [src:d2l-backprop]

For an affine node `Z = XW + b` receiving upstream gradient `dZ` of shape `(N, D_out)`, the three local VJPs are `dW = X^T @ dZ`, `db = sum_rows(dZ)`, and `dX = dZ @ W^T`, each matching the exact shape of its corresponding tensor. Whenever a tensor feeds two or more downstream branches (a **fan-out** node), the multivariable chain rule requires summing the incoming gradients from every branch rather than overwriting them. [src:cs231n-backprop] [src:goodfellow-dl]

## Picture

```quarry-visual
caption: Forward pass caches Z1 and H1 so the backward pass propagates upstream gradients through local VJPs in reverse order. [src:d2l-backprop]
alt: A graph showing forward solid arrows from X and W1 to Z1, through ReLU to H1, and with W2 to logits and Loss, paired with dashed reverse arrows carrying dlogits, dW2, dH1, dZ1, and dW1 back to parameters.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X[X] --> Z1[Z1 = XW1 + b1]
        W1[W1] --> Z1
        Z1 --> H1[H1 = ReLU Z1]
        H1 --> LG[Logits = H1W2 + b2]
        W2[W2] --> LG
        LG --> L[Loss L]
        L -. dlogits .-> LG
        LG -. dW2 .-> W2
        LG -. dH1 .-> H1
        H1 -. dZ1 .-> Z1
        Z1 -. dW1 .-> W1
    title: Forward pass and reverse-mode gradient flow
  alt: A graph showing forward solid arrows from X and W1 to Z1, through ReLU to H1, and with W2 to logits and Loss, paired with dashed reverse arrows carrying dlogits, dW2, dH1, dZ1, and dW1 back to parameters.
```

![A graph showing forward solid arrows from X and W1 to Z1, through ReLU to H1, and with W2 to logits and Loss, paired with dashed reverse arrows carrying dlogits, dW2, dH1, dZ1, and dW1 back to parameters.](./assets/diagrams/computation-graphs-and-backpropagation-picture-1.svg)

## Why it works

Forward-mode differentiation computes one input's effect on all outputs per pass, requiring `P` passes for `P` parameters. Because deep learning maps millions of parameters to one scalar loss (`P >> 1`), reverse-mode backpropagation computes all `P` parameter gradients in a single backward sweep at roughly 2x the compute of one forward pass, trading activation memory to cache intermediate tensors. [src:goodfellow-dl] [src:d2l-backprop]

## The rule

Check that every backward gradient tensor has the exact same shape as its forward tensor, sum gradients whenever a node fans out to multiple paths, and verify any custom backward derivation against central finite differences `(L(w + eps) - L(w - eps)) / (2 * eps)` in 64-bit floating point. [src:cs231n-backprop] [src:d2l-backprop]

## How to do it

1. Run the forward pass in topological order and store the cached tensors required by each backward rule (`X`, `Z1`, `H1`, `probs`). [src:d2l-backprop]
2. Seed the reverse pass at the scalar loss with `dL/dL = 1` and compute `dlogits = (probs - one_hot(y)) / N`. [src:cs231n-backprop]
3. Backpropagate through the output affine layer: `dW2 = H1.T @ dlogits`, `db2 = dlogits.sum(axis=0)`, and `dH1 = dlogits @ W2.T`. [src:cs231n-backprop]
4. Mask the ReLU gradient with `dZ1 = dH1 * (Z1 > 0)`, then compute `dW1 = X.T @ dZ1` and `db1 = dZ1.sum(axis=0)`. [src:d2l-backprop]
5. Compare the analytical `dW1` entries against central finite differences with `eps = 1e-6` to confirm errors stay near `1e-9` or smaller. [src:cs231n-backprop]

## Worked example

```quarry-example
- id: deep-learning/neural-foundations-and-backpropagation/computation-graphs-and-backpropagation/manual-mlp-backprop-check
  title: Compute 2-layer MLP gradients by reverse-mode backprop and verify with finite differences
  code: |-
    import numpy as np

    X = np.array(((0.5, -1.2), (-0.8, 0.9), (1.1, 0.4)))
    y = np.array((1, 0, 1))
    W1 = np.array(((0.4, -0.5, 0.7), (0.6, 0.3, -0.2)))
    b1 = np.array((0.1, 0.0, -0.1))
    W2 = np.array(((0.5, -0.4), (-0.3, 0.8), (0.9, -0.6)))
    b2 = np.array((0.05, -0.05))

    def forward_loss(W1_, b1_, W2_, b2_):
        Z1 = X @ W1_ + b1_
        H1 = np.maximum(0, Z1)
        logits = H1 @ W2_ + b2_
        shifted = logits - np.max(logits, axis=1, keepdims=True)
        probs = np.exp(shifted) / np.sum(np.exp(shifted), axis=1, keepdims=True)
        loss = -np.mean(np.log(probs[np.arange(len(y)), y]))
        return loss, (Z1, H1, probs)

    loss, (Z1, H1, probs) = forward_loss(W1, b1, W2, b2)
    n = len(y)
    dlogits = probs.copy()
    dlogits[np.arange(n), y] -= 1
    dlogits /= n

    dW2 = H1.T @ dlogits
    db2 = np.sum(dlogits, axis=0)
    dH1 = dlogits @ W2.T
    dZ1 = dH1 * (Z1 > 0)
    dW1 = X.T @ dZ1
    db1 = np.sum(dZ1, axis=0)

    eps = 1e-6
    num_dW1 = np.zeros_like(W1)
    for i in range(W1.shape[0]):
        for j in range(W1.shape[1]):
            W_p, W_m = W1.copy(), W1.copy()
            W_p[i, j] += eps
            W_m[i, j] -= eps
            num_dW1[i, j] = (forward_loss(W_p, b1, W2, b2)[0] - forward_loss(W_m, b1, W2, b2)[0]) / (2 * eps)

    print("loss:", f"{loss:.4f}")
    print("active hidden units:", int(np.sum(Z1 > 0)), "of", Z1.size)
    print("dW2 norm:", f"{np.linalg.norm(dW2):.4f}")
    print("dW1 norm:", f"{np.linalg.norm(dW1):.4f}")
    print("dW1 max abs error vs finite diff:", f"{np.max(np.abs(dW1 - num_dW1)):.2e}")
  stdin: ""
  output: |
    loss: 1.3117
    active hidden units: 5 of 9
    dW2 norm: 0.4901
    dW1 norm: 0.8462
    dW1 max abs error vs finite diff: 1.38e-10
  text: Reverse-mode backprop propagates `dlogits` through the cached `H1` and ReLU mask `Z1 > 0` (5 of 9 hidden entries active), matching central finite differences on `W1` with a maximum absolute error of `1.38e-10`. [src:cs231n-backprop] [src:d2l-backprop]
```

## Trace

```quarry-trace
caption: Local backward rules (VJPs) for core MLP graph nodes [src:cs231n-backprop] [src:d2l-backprop]
columns:
- Forward op
- Upstream
- Local backward rule
rows:
- cells:
  - Z = X @ W
  - dZ (N, D_out)
  - dX = dZ @ W.T; dW = X.T @ dZ
  text: Matrix transpose aligns inner dimensions so dX matches X and dW matches W. [src:cs231n-backprop]
- cells:
  - Z = U + b
  - dZ (N, D_out)
  - dU = dZ; db = sum(dZ, axis=0)
  text: Broadcasting b across N rows in forward becomes summing across axis 0 in backward. [src:cs231n-backprop]
- cells:
  - H = max(0, Z)
  - dH (N, D)
  - dZ = dH * (Z > 0)
  text: ReLU acts as a binary gate routing upstream gradients unchanged where Z > 0 and zeroing them where Z <= 0. [src:cs231n-backprop]
- cells:
  - Fan-out x -> (a, b)
  - da, db
  - dx = da + db
  text: Multivariable chain rule adds every branch's contribution to the shared source tensor. [src:goodfellow-dl]
```

## The trap

Forgetting to zero accumulated parameter gradients between mini-batch iterations in autograd frameworks (`optimizer.zero_grad()`) silently adds the previous batch's gradients onto the new batch's gradients. Mutating a cached activation in place (such as in-place ReLU on a tensor still needed by another branch) corrupts the backward pass or raises an autograd version-counter error. When running finite-difference gradient checks on a ReLU network, perturbations `w + eps` and `w - eps` can straddle the non-differentiable kink at `z = 0`, where the left slope (0) and right slope (1) disagree and create a spurious mismatch with the one-sided analytical subgradient. [src:d2l-backprop] [src:cs231n-backprop]

## Quick checks

```quarry-quick
- id: deep-learning/neural-foundations-and-backpropagation/computation-graphs-and-backpropagation/reverse-vs-forward-mode
  q: Why do deep learning frameworks use reverse-mode automatic differentiation rather than forward-mode differentiation for training?
  a: Training differentiates one scalar loss with respect to millions of parameters, and reverse-mode computes all parameter gradients in one backward pass instead of one pass per parameter.
  why: Forward-mode cost scales with input count (parameters), while reverse-mode cost scales with output count (1 scalar loss).
  cite: goodfellow-dl
- id: deep-learning/neural-foundations-and-backpropagation/computation-graphs-and-backpropagation/bias-gradient-sum
  q: In `Z = XW + b` with batch size `N = 64` and `b` of shape `(128,)`, how is `db` computed from `dZ` of shape `(64, 128)`?
  a: By summing `dZ` over axis 0 (`np.sum(dZ, axis=0)`), returning a vector of shape `(128,)`.
  why: Because `b` is broadcast (copied) to all 64 rows in the forward pass, it acts as a fan-out node whose 64 incoming gradients sum.
  cite: cs231n-backprop
- id: deep-learning/neural-foundations-and-backpropagation/computation-graphs-and-backpropagation/finite-diff-kink
  q: When gradient-checking a ReLU network with central finite differences, why can an exact `z = 0` entry cause a spurious mismatch?
  a: Perturbing `w + eps` and `w - eps` can cross the non-differentiable kink at `z = 0`, where the left slope (0) and right slope (1) disagree.
  why: Finite differences straddle the kink and report an intermediate slope, whereas analytical subgradient code evaluates one side.
  cite: cs231n-backprop
```
