---
id: "710603d5-77cc-5ba4-91aa-5fe2428ba57d"
slug: mlps-activations-and-forward-pass
title: MLPs and nonlinear activations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/neural-networks-and-responsible-ml/mlps-activations-and-forward-pass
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
    title: 'Dive into Deep Learning, section 4.1: Multilayer Perceptrons'
    url: https://d2l.ai/chapter_multilayer-perceptrons/mlp.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: d2l-init
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 4.4: Numerical Stability and Initialization'
    url: https://d2l.ai/chapter_multilayer-perceptrons/numerical-stability-and-init.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: d2l-softmax
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 3.3: Softmax Regression Implementation'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression-scratch.html#sec-softmax-concise
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: A Stable Cross-Entropy Loss
  - id: d2l-transformer-block
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.1: The Transformer Block'
    url: https://d2l.ai/chapter_transformers/transformer-block.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: cs229
    publisher: Stanford University
    title: CS229 Lecture Notes
    url: https://cs229.stanford.edu/main_notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Support vector machines: Margins: Intuition'
  - id: cs231n-init
    publisher: Stanford University
    title: 'CS231n Deep Learning for Computer Vision: Neural Networks Part 2: Setting up the Data and the Loss'
    url: https://cs231n.github.io/neural-networks-2/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Weight Initialization
  - id: cs231n-training
    publisher: Stanford University
    title: 'CS231n Deep Learning for Computer Vision: Neural Networks Part 3: Learning and Evaluation'
    url: https://cs231n.github.io/neural-networks-3/
    accessed: "2026-12-23"
    license: All rights reserved
    section: 'Before learning: sanity checks Tips/Tricks'
  - id: cs231n-convnets
    publisher: Stanford University
    title: 'CS231n Deep Learning for Computer Vision: Convolutional Neural Networks'
    url: https://cs231n.github.io/convolutional-networks/
    accessed: "2026-12-23"
    license: All rights reserved
    section: ConvNet Architectures
  - id: sinusoidal-init
    publisher: NeurIPS / arXiv
    title: Sinusoidal Initialization, Time for a New Start
    url: https://arxiv.org/html/2505.12909v3
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: pytorch-bce-logits
    publisher: PyTorch Foundation
    title: 'PyTorch documentation: BCEWithLogitsLoss'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.BCEWithLogitsLoss.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
---

# MLPs and nonlinear activations

## In plain words

A single linear classifier `z = w^T x + b` can only cut feature space with one flat hyperplane, making even the two-bit **XOR** pattern (`(0,0)→0, (0,1)→1, (1,0)→1, (1,1)→0`) impossible to separate. Stacking two linear layers without a nonlinearity changes nothing, because `W₂ (W₁ x + b₁) + b₂ = (W₂ W₁) x + (W₂ b₁ + b₂)` collapses back into a single affine map. [src:d2l] [src:cs229]

A **Multilayer Perceptron (MLP)** solves this by inserting an elementwise **nonlinear activation function** between affine layers: `h = φ(X W₁ + b₁)`, `y_hat = h W₂ + b₂`. Common hidden activations are **ReLU** (`max(0, z)`, derivative `1` for positive inputs and `0` for negative inputs) and **GELU** (`z · Phi(z)`, where `Phi` is the standard normal cumulative distribution; smooth around zero and common in Transformers), replacing older saturating **sigmoid** or **tanh** hidden units, whose small derivatives can shrink gradients across depth. [src:d2l]

Geometrically, hidden ReLU layers can fold the feature space again and again; such a layer can map non-separable inputs to a representation where a final linear layer separates the classes. By the **universal approximation theorem**, even a single sufficiently wide hidden layer with a continuous, non-polynomial activation can approximate any continuous function on a closed and bounded domain arbitrarily closely, though deeper networks can express many functions with far fewer parameters. [src:d2l]

## Picture

```quarry-visual
caption: An MLP passes inputs through affine weights and ReLU activations to build nonlinear outputs. [src:d2l]
alt: A left-to-right feedforward network diagram showing inputs x1 and x2 connecting to hidden ReLU neurons h1 and h2, which combine into output y_hat.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X1((x1)) --> H1[h1 ReLU]
        X1 --> H2[h2 ReLU]
        X2((x2)) --> H1
        X2 --> H2
        H1 --> Y((y_hat))
        H2 --> Y
    title: Two-layer MLP forward pass
  alt: A left-to-right feedforward network diagram showing inputs x1 and x2 connecting to hidden ReLU neurons h1 and h2, which combine into output y_hat.
```

![A left-to-right feedforward network diagram showing inputs x1 and x2 connecting to hidden ReLU neurons h1 and h2, which combine into output y_hat.](./assets/diagrams/mlps-activations-and-forward-pass-picture-1.svg)

## Why it works

Deep architectures, including computer vision networks, plain MLPs, and Transformer feed-forward blocks, repeat this affine-plus-activation building block across layers. [src:d2l] [src:cs231n-convnets] [src:d2l-transformer-block] Tracing a small NumPy forward pass writes out the exact matrix multiplications and elementwise functions behind a two-layer network.

## The rule

Put a nonlinear activation such as ReLU or GELU between affine layers. [src:d2l] Start weights from scaled random values, and return raw logits from the final classification layer for a stable loss. [src:d2l-init] [src:d2l-softmax]

## How to do it

1. Track tensor shapes explicitly at every layer: batch `X` of shape `(B, d_in)` times `W₁` of shape `(d_in, H)` gives hidden matrix `(B, H)`. [src:d2l]
2. Use ReLU (`np.maximum(0, Z)`) or GELU in hidden layers rather than sigmoid, whose small derivatives can shrink gradients layer after layer. [src:d2l]
3. Initialize weights randomly (He init for ReLU, Xavier/Glorot for tanh) and biases to zero so hidden neurons learn distinct features. [src:d2l-init] [src:cs231n-init]
4. Return raw unnormalized logits from the final layer and fuse softmax/sigmoid into the cross-entropy loss function. [src:d2l-softmax] [src:pytorch-bce-logits]
5. Verify a new network by checking that it can overfit a tiny batch (such as 20 rows) to near-zero loss before training on full data. [src:cs231n-training]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/mlps-activations-and-forward-pass/mlp-solves-xor-numpy
  title: XOR with a hidden ReLU layer
  code: |-
    import numpy as np

    X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]], dtype=float)
    W1 = np.array([[1.0, 1.0], [1.0, 1.0]])
    b1 = np.array([0.0, -1.0])
    w2 = np.array([1.0, -2.0])

    h = np.maximum(0.0, X @ W1 + b1)
    y_hat = h @ w2

    for row, hid, out in zip(X.astype(int), h.astype(int), y_hat.astype(int)):
        print(f"x={row.tolist()} -> h={hid.tolist()} -> xor={out}")
  stdin: ""
  output: |
    x=[0, 0] -> h=[0, 0] -> xor=0
    x=[0, 1] -> h=[1, 0] -> xor=1
    x=[1, 0] -> h=[1, 0] -> xor=1
    x=[1, 1] -> h=[2, 1] -> xor=0
  text: The hidden ReLU units map `(0, 1)` and `(1, 0)` to the same hidden point `[1, 0]` while lifting `(1, 1)` onto `[2, 1]`. The linear readout `h₁ − 2 h₂` outputs `[0, 1, 1, 0]`, solving XOR where no single linear layer can. [src:d2l]
```

## Trace

```quarry-trace
caption: Compare standard neural activation functions and their trade-offs
columns:
- Activation
- Formula
- Where used
rows:
- cells:
  - ReLU
  - max(0, z)
  - Default hidden layer; fast, non-saturating for z > 0
  text: Can suffer dead neurons if the weights shift so that `z < 0` on every training input. [src:d2l]
- cells:
  - GELU
  - z · Phi(z)
  - Modern Transformer MLPs; smooth near 0
  text: Smoothly gates small negative inputs instead of hard zeroing at `z = 0`. [src:d2l]
- cells:
  - Sigmoid / Softmax
  - "1/(1+e^-z); exp(z_i) / sum_j exp(z_j)"
  - Output probability layers (avoid in deep hidden layers)
  text: Saturating tails shrink hidden gradients toward zero across many layers. [src:d2l]
```

## The trap

Initializing hidden units in symmetric configurations (such as setting every weight matrix and bias to zero) causes hidden units in a layer to compute identical activations and receive identical gradients under gradient descent, keeping them identical (**symmetry trap**). [src:d2l-init] [src:cs231n-init] Scaled random weight initialization (or distinct deterministic initializations) breaks that symmetry. [src:cs231n-init] [src:sinusoidal-init]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/mlps-activations-and-forward-pass/why-nonlinear-needed
  q: What happens if you stack five fully connected layers with no activation function between them?
  a: The five layers compose into a single affine map `W_eff x + b_eff` (linear only when `b_eff = 0`) and add no nonlinear expressive power.
  why: Two layers multiply out to `(W₂ W₁) x + (W₂ b₁ + b₂)`, and the same step absorbs each further layer.
  cite: d2l
- id: machine-learning/neural-networks-and-responsible-ml/mlps-activations-and-forward-pass/zero-init-symmetry
  q: Why does initializing every weight and bias of an MLP to `0.0`, output layer included, stall hidden-unit specialization under gradient descent?
  a: Hidden units starting in symmetric configurations receive identical activations and identical gradients at every gradient-descent step and remain identical; scaled random initialization (or distinct deterministic initializations) breaks that symmetry.
  why: Asymmetric initial parameters allow different hidden units to receive distinct gradients and specialize.
  cite: d2l-init
- id: machine-learning/neural-networks-and-responsible-ml/mlps-activations-and-forward-pass/relu-vs-sigmoid-hidden
  q: Why did ReLU replace sigmoid in deep hidden layers?
  a: ReLU has derivative `1` at positive inputs (`0` at negative inputs), so active units avoid the gradient attenuation caused by sigmoid's small derivatives.
  why: Sigmoid's derivative is at most `0.25`, so multiplying by it at layer after layer can shrink gradients exponentially.
  cite: d2l
```
