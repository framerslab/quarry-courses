---
id: "3ff08ad9-7956-5a38-ac68-4057aa2c44b3"
slug: tensors-affine-layers-and-activations
title: Tensors, affine layers, and activations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/neural-foundations-and-backpropagation/tensors-affine-layers-and-activations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-mlp
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Multilayer Perceptrons'
    url: https://d2l.ai/chapter_multilayer-perceptrons/mlp.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: cs231n-nn
    publisher: Stanford University
    title: 'CS231n Course Notes: Neural Networks Part 1 and Backpropagation'
    url: https://cs231n.github.io/neural-networks-1/
    accessed: "2026-12-10"
    license: MIT
  - id: d2l-ndarray
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Data Manipulation'
    url: https://d2l.ai/chapter_preliminaries/ndarray.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-softmax
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Softmax Regression'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
    section: "3.1.1.5 Decision Regions"
  - id: d2l-linear-scratch
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Linear Regression Implementation from Scratch'
    url: https://d2l.ai/chapter_linear-regression/linear-regression-scratch.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "2.3.1.3 The Loss"
  - id: numpy-broadcasting
    publisher: NumPy Developers
    title: 'NumPy v2.5 Manual: Broadcasting'
    url: https://numpy.org/doc/stable/user/basics.broadcasting.html
    accessed: "2026-12-23"
    license: BSD-3-Clause
    section: General broadcasting rules
  - id: hendrycks-2016-gelu
    publisher: arXiv
    title: Gaussian Error Linear Units (GELUs) (arXiv:1606.08415)
    url: https://arxiv.org/pdf/1606.08415
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: xu-2015
    publisher: arXiv
    title: Empirical Evaluation of Rectified Activations in Convolution Network (arXiv:1505.00853)
    url: https://arxiv.org/pdf/1505.00853
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2.2 Leaky Rectified Linear Unit"
---

# Tensors, affine layers, and activations

## In plain words

A deep network processes batches of inputs as multidimensional arrays called **tensors**, where the leading axis indexes examples (`N`) and trailing axes hold features (`D`). [src:d2l-ndarray] [src:d2l-mlp] Each **affine layer** computes `Z = XW + b`, multiplying an `(N, D_in)` batch by a `(D_in, D_out)` weight matrix `W` and broadcasting a `(D_out,)` bias vector `b` across every row. [src:d2l-mlp]

Stacking two affine layers with no nonlinearity produces `(XW1 + b1)W2 + b2 = X(W1W2) + (b1W2 + b2)`, which is algebraically identical to a single affine layer with effective weight `W1W2`. [src:d2l-mlp] Inserting an elementwise **activation function** `H = phi(Z)` between affine maps breaks that linear collapse and lets a multilayer perceptron (MLP) carve out curved or non-convex decision regions, which a classifier with no hidden layer cannot do. [src:d2l-mlp] [src:d2l-softmax]

Common choices carry distinct derivative profiles: **ReLU** (`max(0, z)`) passes positive values unchanged with derivative 1 and zeroes negative values; **Leaky ReLU** (`max(alpha * z, z)` with `0 < alpha < 1`) keeps a small positive slope `alpha` on negative inputs; **GELU** weights `z` smoothly by the standard normal CDF; and **sigmoid** (`1 / (1 + exp(-z))`) or **tanh** squash values into `(0, 1)` or `(-1, 1)` while saturating to near-zero slope at large magnitudes. [src:d2l-mlp] [src:xu-2015]

## Picture

```quarry-visual
caption: An affine map followed by an elementwise activation turns input batch X into hidden features H before the output projection. [src:d2l-mlp]
alt: A left-to-right flowchart showing input tensor X entering the first affine layer Z1 = XW1 + b1, passing through elementwise ReLU to hidden tensor H1, and entering the output affine layer Y = H1W2 + b2.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X["X (N, 2)"] --> Z1["Z1 = XW1 + b1 (N, 3)"]
        Z1 --> H1["H1 = ReLU(Z1) (N, 3)"]
        H1 --> Y["Y = H1W2 + b2 (N, 1)"]
    title: Two-layer MLP tensor shape flow
  alt: A left-to-right flowchart showing input tensor X entering the first affine layer Z1 = XW1 + b1, passing through elementwise ReLU to hidden tensor H1, and entering the output affine layer Y = H1W2 + b2.
```

![A left-to-right flowchart showing input tensor X entering the first affine layer Z1 = XW1 + b1, passing through elementwise ReLU to hidden tensor H1, and entering the output affine layer Y = H1W2 + b2.](./assets/diagrams/tensors-affine-layers-and-activations-picture-1.svg)

## Why it works

Without an activation function between matrix multiplications, adding layers never expands the set of representable functions beyond those of one affine layer. [src:d2l-mlp] Check tensor shapes at every layer boundary before training, because a broadcasting bug can be silent: subtracting an `(N,)` target from an `(N, 1)` prediction gives an `(N, N)` matrix, and training runs without failing. [src:d2l-linear-scratch]

## The rule

Check that every matrix product matches inner dimensions `(N, D_in) @ (D_in, D_out) -> (N, D_out)`, verify bias shape `(D_out,)` broadcasts across axis 0 only, and place a nonlinear activation after every hidden affine layer while leaving the final prediction layer linear for regression or raw logits. [src:d2l-mlp] [src:cs231n-nn]

## How to do it

1. Inspect the batch axis `N` and feature axis `D_in` of input tensor `X` before allocating layer parameters.
2. Allocate `W` with shape `(D_in, D_out)` and `b` with shape `(D_out,)` so `X @ W + b` produces `(N, D_out)`. [src:d2l-mlp]
3. Apply a hidden activation such as ReLU or GELU elementwise to produce `H` of the exact same shape `(N, D_out)`. [src:d2l-mlp]
4. Compute the final output with an affine layer that omits hidden squashing so downstream losses receive unbounded predictions or logits. [src:cs231n-nn]

## Worked example

```quarry-example
- id: deep-learning/neural-foundations-and-backpropagation/tensors-affine-layers-and-activations/linear-collapse-vs-relu
  title: Verify linear layer collapse against a ReLU hidden layer in NumPy
  code: |-
    import numpy as np

    X = np.array((
        (1.0, -2.0),
        (-1.0, 1.5),
        (2.0, 0.5),
        (-0.5, -1.0),
    ))
    W1 = np.array((
        (0.8, -0.6, 0.4),
        (0.5, 0.9, -0.7),
    ))
    b1 = np.array((0.1, -0.2, 0.3))
    W2 = np.array((
        (1.2,),
        (-0.8,),
        (0.5,),
    ))
    b2 = np.array((0.25,))

    Z1 = X @ W1 + b1
    H_lin = Z1
    Y_lin = H_lin @ W2 + b2
    Y_collapsed = X @ (W1 @ W2) + (b1 @ W2 + b2)

    H_relu = np.maximum(0, Z1)
    Y_relu = H_relu @ W2 + b2

    print("shapes:", X.shape, Z1.shape, Y_relu.shape)
    print("linear max diff vs single affine:", f"{np.max(np.abs(Y_lin - Y_collapsed)):.1e}")
    print("Z1 row 0:", np.round(Z1[0], 3).tolist())
    print("ReLU row 0:", np.round(H_relu[0], 3).tolist())
    print("Y_lin:", np.round(Y_lin.ravel(), 3).tolist())
    print("Y_relu:", np.round(Y_relu.ravel(), 3).tolist())
  stdin: ""
  output: |
    shapes: (4, 2) (4, 3) (4, 1)
    linear max diff vs single affine: 4.4e-16
    Z1 row 0: [-0.1, -2.6, 2.1]
    ReLU row 0: [0.0, 0.0, 2.1]
    Y_lin: [3.26, -1.665, 3.725, 0.33]
    Y_relu: [1.3, -1.09, 2.965, 0.65]
  text: The two stacked affine layers match the single collapsed matrix product to machine precision (`4.4e-16`), whereas inserting `np.maximum(0, Z1)` zeroes the negative entries in row 0 (`-0.1`, `-2.6`) and changes every output prediction.
```

## Trace

```quarry-trace
caption: Compare activation functions by formula and derivative behavior
columns:
- Activation
- Formula
- Derivative profile
rows:
- cells:
  - ReLU
  - max(0, z)
  - "1 for z > 0, 0 for z < 0"
  text: Constant slope on the positive side avoids positive-tail saturation, while units stuck below zero output zero gradient. [src:cs231n-nn]
- cells:
  - Leaky ReLU
  - max(alpha * z, z), 0 < alpha < 1
  - "1 for z > 0, alpha for z < 0"
  text: Retaining a small positive slope alpha (0 < alpha < 1) on negative inputs keeps gradients non-zero when pre-activations fall below zero. [src:cs231n-nn] [src:xu-2015]
- cells:
  - GELU
  - z * Phi(z)
  - Phi(z) + z * phi(z), smooth and crosses 0 near z ~= -0.752
  text: Weighting z by the Gaussian CDF gives a smooth non-monotonic activation that crosses 0 at z = 0 with slope 1/2 and has its minimum, about -0.17, near z ~= -0.75. [src:d2l-mlp] [src:hendrycks-2016-gelu]
- cells:
  - tanh
  - (e^z - e^-z)/(e^z + e^-z)
  - "1 - tanh(z)^2 in (0, 1]"
  text: Zero-centered outputs lie in (-1, 1), while derivatives shrink close to 0 once |z| exceeds about 3. [src:d2l-mlp]
```

## The trap

Applying ReLU or sigmoid to the final output layer of a regression model clips or squashes predictions (for example, preventing negative targets or values above 1). [src:cs231n-nn] A second bug is silent: with a bias of shape `(N, 1)` instead of `(D_out,)`, NumPy broadcasting copies its one column across all `D_out` outputs, so the sum keeps the expected shape `(N, D_out)` while each example gets one shared offset. A bias of shape `(D_out, 1)` is not silent when `N` and `D_out` differ and neither is 1: NumPy raises a `ValueError`. [src:numpy-broadcasting]

## Quick checks

```quarry-quick
- id: deep-learning/neural-foundations-and-backpropagation/tensors-affine-layers-and-activations/linear-stack-collapse
  q: A network stacks four affine layers with no activation functions between them. What class of functions can it represent?
  a: Only affine functions of the input, because composing `XW1 + b1` with subsequent linear maps reduces to one equivalent weight matrix and one bias vector.
  why: Matrix multiplication is associative, so the product of four weight matrices is still a single linear map regardless of hidden width.
  cite: d2l-mlp
- id: deep-learning/neural-foundations-and-backpropagation/tensors-affine-layers-and-activations/tensor-shape-check
  q: An input batch `X` has shape `(32, 128)` and feeds into an affine layer with 64 output units. What are the shapes of `W`, `b`, and `Z`?
  a: '`W` has shape `(128, 64)`, `b` has shape `(64,)`, and `Z = XW + b` has shape `(32, 64)`.'
  why: The inner dimension 128 contracts during matrix multiplication, leaving `(32, 64)`, and `b` broadcasts across all 32 rows.
  cite: d2l-mlp
- id: deep-learning/neural-foundations-and-backpropagation/tensors-affine-layers-and-activations/sigmoid-saturation
  q: How does the local slope of sigmoid `s(z) = 1 / (1 + exp(-z))` behave at large `|z|` compared to ReLU on positive inputs?
  a: Sigmoid squashes outputs into `(0, 1)` and saturates toward near-zero slope as `|z|` grows large, whereas ReLU passes positive inputs unchanged with constant slope `1` for `z > 0`.
  why: The slope of sigmoid is `s(z) * (1 - s(z))`, and one of those two factors approaches 0 in each tail.
  cite: cs231n-nn
```
