---
id: "480a58a4-c194-5c43-b9a7-c83d34337d04"
slug: computational-graphs-and-backprop
title: Backpropagation and chain rule
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/neural-networks-and-responsible-ml/computational-graphs-and-backprop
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
    title: 'Dive into Deep Learning: Forward Propagation and Backpropagation'
    url: https://d2l.ai/
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Backpropagation and Gradient Checking'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: cmu-10601
    publisher: Carnegie Mellon University
    title: 'CMU 10-601: Automatic Differentiation and Backpropagation'
    url: https://www.cs.cmu.edu/~mgormley/courses/10601/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Backpropagation and chain rule

## In plain words

A neural network with millions of parameters cannot estimate derivatives by perturbing each weight separately (which would require millions of forward passes per step). **Backpropagation** is **reverse-mode automatic differentiation** over a **computational graph**: one **forward pass** computes and caches intermediate node values from inputs to scalar loss `L`, and one **backward pass** applies the multivariable **chain rule** in reverse topological order to compute `dL / dW` for *every* weight simultaneously at roughly the cost of two forward passes. [src:d2l] [src:cs229]

At each node `v = f(u)`, backprop multiplies the **upstream gradient** arriving from the loss (`dL / dv`) by the node's **local derivative** (`dv / du`) to pass `dL / du = (dL / dv) · (dv / du)` backward. When one node feeds multiple branches in the graph, reverse-mode **sums** the incoming gradients from every branch. For a linear layer `Z = X W + b` with upstream gradient `G = dL / dZ`, the matrix gradients stay remarkably compact: `dL / dW = X^T G`, `dL / db = ∑ G`, and `dL / dX = G W^T`. [src:d2l] [src:cmu-10601]

Because deep backprop multiplies `L` local layer Jacobians across layers, if every layer Jacobian has spectral norm `c` (its largest singular value), the backpropagated gradient norm is at most `c^L` times the incoming gradient norm: `c < 1` forces exponential decay (**vanishing gradients**), while `c > 1` permits exponential growth (**exploding gradients**) depending on Jacobian directions. Whenever you hand-code a custom backward rule, verify it against **central finite differences** `(L(w + h) − L(w − h)) / (2 h)` on a small synthetic test case. [src:cs229] [src:d2l]

## Picture

```quarry-visual
caption: Forward pass caches activations; backward pass multiplies local derivatives by chain rule. [src:d2l]
alt: 'Four sequential stage tiles showing: 1. Forward z (1.5*2 - 1 = 2), 2. ReLU + Loss (0.5*(2-5)^2=4.5), 3. Local grad (dL/dz = -3.0), and 4. Chain rule (dL/dw = -6.0). [src:d2l]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Forward z"
      - "1.5*2 - 1 = 2"
    - - "2. ReLU + Loss"
      - "0.5*(2-5)^2=4.5"
    - - "3. Local grad"
      - dL/dz = -3.0
    - - "4. Chain rule"
      - dL/dw = -6.0
  alt: 'Four sequential stage tiles showing: 1. Forward z (1.5*2 - 1 = 2), 2. ReLU + Loss (0.5*(2-5)^2=4.5), 3. Local grad (dL/dz = -3.0), and 4. Chain rule (dL/dw = -6.0). [src:d2l]'
```

![Four sequential stage tiles showing: 1. Forward z (1.5*2 - 1 = 2), 2. ReLU + Loss (0.5*(2-5)^2=4.5), 3. Local grad (dL/dz = -3.0), and 4. Chain rule (dL/dw = -6.0).](./assets/diagrams/computational-graphs-and-backprop-picture-1.svg)

## Why it works

Frameworks (`PyTorch`, `JAX`, `TensorFlow`) run this computational-graph reverse pass under `loss.backward()`. [src:d2l] Tracing how upstream and local gradients multiply connects the chain rule directly to vanishing gradients, exploding norms, and custom backward rules. [src:cs229]

## The rule

Cache forward activations needed for local derivatives, accumulate (sum) gradients at fan-out branches, clip exploding gradient norms if needed, and verify custom analytic gradients with central finite differences before training. [src:d2l] [src:cs229]

## How to do it

1. Draw the computational graph breaking a layer into elementary ops (`matmul`, `add`, `ReLU`, `loss`). [src:d2l]
2. Run the forward pass and store each intermediate tensor required by its local derivative (`x` for `w*x`, mask `z > 0` for ReLU). [src:cmu-10601]
3. Start at the scalar loss with `dL / dL = 1` and propagate `upstream * local` backward node by node. [src:d2l]
4. Check every gradient tensor's shape: `dL / dW` must match `W.shape` identically. [src:d2l]
5. Validate hand-derived gradients with central differences `(L(w + 1e-4) − L(w − 1e-4)) / 2e-4` expecting relative error under `1e-6`. [src:cs229]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/computational-graphs-and-backprop/analytic-vs-finite-diff-backprop
  title: Verify analytic ReLU backpropagation against central finite differences
  code: |-
    def forward_loss(x, w, b, y):
        z = w * x + b
        a = max(0.0, z)
        return z, a, 0.5 * (a - y) ** 2

    x, w, b, y = 2.0, 1.5, -1.0, 5.0
    z, a, loss = forward_loss(x, w, b, y)

    # Reverse-mode backpropagation
    dL_da = a - y
    dL_dz = dL_da * (1.0 if z > 0.0 else 0.0)
    dL_dw = dL_dz * x
    dL_db = dL_dz

    # Central finite-difference check on w
    h = 1e-4
    num_dw = (forward_loss(x, w + h, b, y)[2] - forward_loss(x, w - h, b, y)[2]) / (2.0 * h)
    print(f"Forward: z={z:.1f}, a={a:.1f}, L={loss:.1f}")
    print(f"Analytic: dL/dw={dL_dw:.4f}, dL/db={dL_db:.4f} | Finite-diff dL/dw={num_dw:.4f}")
  stdin: ""
  output: |
    Forward: z=2.0, a=2.0, L=4.5
    Analytic: dL/dw=-6.0000, dL/db=-3.0000 | Finite-diff dL/dw=-6.0000
  text: The forward pass yields `z = 2.0`, `a = 2.0`, `L = 4.5`. Multiplying upstream `dL/da = −3.0` through the active ReLU gate (`1.0`) and input `x = 2.0` gives `dL/dw = −6.0000`, matching central finite differences at the displayed four-decimal precision. [src:d2l] [src:cs229]
```

## Trace

```quarry-trace
caption: Read how common graph nodes route upstream gradient G backward [src:d2l]
columns:
- Forward op
- Backward rule
- Intuition
rows:
- cells:
  - z = u + v
  - dL/du = G, dL/dv = G
  - Addition distributes gradient equally
  text: Residual skip connections (`x + F(x)`) create a direct gradient highway via addition. [src:d2l]
- cells:
  - z = u * v
  - dL/du = G * v, dL/dv = G * u
  - Multiplication swaps the two inputs
  text: Scaling an input directly scales the gradient flowing to its partner. [src:cmu-10601]
- cells:
  - a = max(0, z)
  - dL/dz = G if z > 0 else 0
  - ReLU acts as a binary gate
  text: The derivative gives `G` for `z > 0` and `0` for `z < 0`; ReLU is nondifferentiable at `z = 0`, where `0` is a common backpropagation convention. [src:d2l]
- cells:
  - Z = X @ W
  - dW = X^T @ G, dX = G @ W^T
  - Chain rule sets transpose; shapes check compatibility
  text: The chain rule determines the transpose and factor order (even when all matrices are square), while shape checking rules out incompatible products. [src:d2l]
```

## The trap

In PyTorch and similar autograd engines, calling `loss.backward()` **accumulates** (`+=`) into existing `.grad` buffers rather than overwriting them. Forgetting `optimizer.zero_grad()` inside the training loop silently sums gradients across batches forever, causing training loss to oscillate or diverge inexplicably. [src:d2l]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/computational-graphs-and-backprop/reverse-vs-finite-diff
  q: Why does deep learning use reverse-mode backpropagation instead of finite differences to train a network with 10 million parameters?
  a: Backpropagation computes all 10 million parameter gradients in one forward pass plus one backward pass (together costing roughly twice a forward pass alone), whereas finite differences would require over 10 million separate forward passes per step.
  why: Reverse-mode autodiff shares intermediate chain-rule factors when mapping many parameters to one scalar loss.
  cite: d2l
- id: machine-learning/neural-networks-and-responsible-ml/computational-graphs-and-backprop/relu-zero-gradient
  q: In the backward pass of `a = max(0, z)`, what gradient passes to `z` when the forward pre-activation was `z = −1.4`?
  a: '`0.0`, because the ReLU gate was closed (`z ≤ 0`) during the forward pass.'
  why: ReLU's local derivative is `0` for negative inputs and `1` for positive inputs.
  cite: cmu-10601
- id: machine-learning/neural-networks-and-responsible-ml/computational-graphs-and-backprop/vanishing-gradients
  q: Why do repeated multiplications across dozens of layers cause vanishing or exploding gradients?
  a: 'If all `L` layer Jacobians have spectral norm `c`, the backpropagated gradient norm is at most `c^L` times the incoming gradient norm: `c < 1` forces exponential decay toward `0`, while `c > 1` permits exponential growth depending on Jacobian directions.'
  why: Residual skip connections, normalization layers, and He or Xavier initialization are used to moderate gradient scaling across deep stacks.
  cite: cs229
```
