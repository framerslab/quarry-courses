---
id: "435b212c-1e17-5af4-b5f1-de227cee1a12"
slug: weight-initialization-and-gradient-flow
title: Weight initialization and gradient flow
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/neural-foundations-and-backpropagation/weight-initialization-and-gradient-flow
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-init
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Numerical Stability and Initialization'
    url: https://d2l.ai/chapter_multilayer-perceptrons/numerical-stability-and-init.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: pytorch-nn
    publisher: PyTorch Foundation
    title: 'PyTorch 2.16 documentation: torch.nn.init'
    url: https://docs.pytorch.org/docs/2.16/nn.init.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cs231n-init
    publisher: Stanford University
    title: 'CS231n Course Notes: Neural Networks Part 2: Setting up the Data and the Loss'
    url: https://cs231n.github.io/neural-networks-2/
    accessed: "2026-12-24"
    license: MIT
    section: Weight Initialization
  - id: he-2015
    publisher: ICCV / arXiv
    title: 'Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification (arXiv:1502.01852)'
    url: https://arxiv.org/pdf/1502.01852
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2.2 Initialization of Filter Weights for Rectifiers"
  - id: fastai-foundations
    publisher: fast.ai
    title: 'Practical Deep Learning for Coders: A Neural Net from the Foundations'
    url: https://fastai.github.io/fastbook2e/foundations.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cs231n-nn
    publisher: Stanford University
    title: 'CS231n Course Notes: Neural Networks Part 1: Setting up the Architecture'
    url: https://cs231n.github.io/neural-networks-1/
    accessed: "2026-12-23"
    license: MIT
    section: Commonly used activation functions
  - id: hammad-2024
    publisher: arXiv
    title: 'Deep Learning Activation Functions: Fixed-Shape, Parametric, Adaptive, Stochastic, Miscellaneous, Non-Standard, Ensemble (arXiv:2407.11090)'
    url: https://arxiv.org/pdf/2407.11090
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "4.1.2 Dying ReLU problem"
---

# Weight initialization and gradient flow

## In plain words

Initializing every weight of a network to the same constant (such as zero), with equal biases within each layer, creates exact **symmetry**: every neuron in a hidden layer receives identical inputs, produces identical activations, and receives identical gradients, so all hidden units evolve in lockstep like a single neuron. Random initialization breaks symmetry, while the variance of those random weights determines whether signals stay bounded across deep stacks. [src:d2l-init] [src:cs231n-init]

Consider a chain of `L` layers without normalization: each matrix multiplication sums `fan_in` products `w_ij * h_i`, so `Var(z) = fan_in * Var(w) * Var(h)` for independent zero-mean entries. If every layer multiplies the typical size of a signal by a factor `g`, the signal scales as `g^L`. Activations scale this way going forward and gradients going backward: with `g` below 1 gradients shrink toward zero (**vanishing gradient**), and with `g` above 1 they grow (**exploding gradient**) and can overflow floating point. The forward factor depends on `fan_in` and the backward factor on `fan_out`, so the two can differ. [src:d2l-init] [src:fastai-foundations]

**Xavier (Glorot) initialization** sets `Var(w) = 2 / (fan_in + fan_out)` to balance forward and backward variance for linear or symmetric activations like tanh. [src:d2l-init] Because ReLU zeroes roughly half of a symmetric zero-mean pre-activation distribution (`E[ReLU(Z)^2] = E[Z^2] / 2`), cutting its second moment in half at every layer, **Kaiming (He) initialization** sets zero-mean weight variance to `Var(w) = 2 / fan_in` (standard deviation `sqrt(2 / fan_in)`), preserving the expected activation second moment across depth at initialization under standard independence and symmetry assumptions. [src:d2l-init] [src:he-2015]

## Picture

```quarry-visual
caption: Signal decay or growth depends on fan-in and weight variance (each bias-free ReLU layer scales the second moment by fan_in * Var(w) / 2 under standard symmetry and independence assumptions); Kaiming init preserves expected activation second moment, as shown here for a 20-layer width-128 stack. [src:d2l-init]
alt: 'A branching diagram from a unit-std input x into three 20-layer width-128 bias-free ReLU stacks: small weights decay toward vanishing activations and gradients, large weights grow toward exploding activations and gradients, and Kaiming initialization keeps sampled layer-20 activation scale near 1.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        X["Input x (std = 1, width = 128)"] --> S["Small init: std = 0.05"]
        X --> L["Large init: std = 0.30"]
        X --> H["Kaiming init: std = sqrt(2 / fan_in)"]
        S --> S2["L20 std ~ 9e-9 (vanishing)"]
        L --> L2["L20 std ~ 3e+7 (exploding)"]
        H --> H2["L20 std ~ 0.83 (balanced)"]
    title: Variance propagation across a 20-layer width-128 ReLU stack
  alt: 'A branching diagram from a unit-std input x into three 20-layer width-128 bias-free ReLU stacks: small weights decay toward vanishing activations and gradients, large weights grow toward exploding activations and gradients, and Kaiming initialization keeps sampled layer-20 activation scale near 1.'
```

![A branching diagram from a unit-std input x into three 20-layer width-128 bias-free ReLU stacks: small weights decay toward vanishing activations and gradients, large weights grow toward exploding activations and gradients, and Kaiming initialization keeps sampled layer-20 activation scale near 1.](./assets/diagrams/weight-initialization-and-gradient-flow-picture-1.svg)

## Why it works

Deep networks multiply Jacobian matrices sequentially across every layer. Even a modest mismatch in initial weight standard deviation compounds exponentially with depth, starving early layers of usable updates or overflowing activations before the first optimizer step finishes. [src:d2l-init] [src:fastai-foundations]

## The rule

Break symmetry by sampling weights randomly (biases may start at 0), match the variance formula to the activation (`2 / (fan_in + fan_out)` for linear/tanh, `2 / fan_in` for ReLU, `2 / ((1 + alpha^2) * fan_in)` for Leaky ReLU), [src:d2l-init] [src:cs231n-init] [src:he-2015] and log activation standard deviations and gradient norms at sampled layers across depth (such as first, middle, and last) on the initial forward-backward pass.

## How to do it

1. Determine `fan_in` (input features or `c_in * k * k` for a convolution with `k x k` filters) and `fan_out` for each parameterized layer. [src:d2l-init] [src:he-2015]
2. Select Kaiming initialization (`std = sqrt(2 / fan_in)` for ReLU, or `std = sqrt(2 / ((1 + alpha^2) * fan_in))` for Leaky ReLU with slope `alpha`) and Xavier initialization (`std = sqrt(2 / (fan_in + fan_out))`) for tanh or linear layers. [src:d2l-init] [src:pytorch-nn]
3. Initialize bias vectors to 0 (random weights already break hidden-unit symmetry). [src:cs231n-init]
4. Run one synthetic unit-variance batch forward and backward through the untrained model and inspect both activation standard deviation and gradient norm at the first, middle, and last layers.

## Worked example

```quarry-example
- id: deep-learning/neural-foundations-and-backpropagation/weight-initialization-and-gradient-flow/depth-variance-probe
  title: Measure activation standard deviation and gradient norm at layers 1, 10, and 20
  code: |-
    import numpy as np

    def probe_depth(scale_name, std_fn, depth=20, width=128, batch=64):
        rng = np.random.default_rng(7)
        x = rng.normal(0, 1, size=(batch, width))
        weights = [rng.normal(0, std_fn(width), size=(width, width)) for _ in range(depth)]
        masks = []
        act_stds = {}
        h = x
        for idx, W in enumerate(weights, start=1):
            z = h @ W
            masks.append(z > 0)
            h = np.maximum(0, z)
            if idx in (1, 10, 20):
                act_stds[idx] = float(np.std(h))
        grad = np.ones_like(h) / np.sqrt(h.size)
        grad_norms = {20: float(np.linalg.norm(grad))}
        for idx, (W, mask) in enumerate(zip(reversed(weights), reversed(masks)), start=1):
            grad = (grad * mask) @ W.T
            layer = depth - idx
            if layer in (10, 1):
                grad_norms[layer] = float(np.linalg.norm(grad))
        print(
            f"{scale_name:7s} | std L1={act_stds[1]:.2e} L10={act_stds[10]:.2e} L20={act_stds[20]:.2e} "
            f"| grad L20={grad_norms[20]:.2e} L10={grad_norms[10]:.2e} L1={grad_norms[1]:.2e}"
        )

    probe_depth("small", lambda fan: 0.05)
    probe_depth("large", lambda fan: 0.30)
    probe_depth("he_init", lambda fan: np.sqrt(2 / fan))
  stdin: ""
  output: |
    small   | std L1=3.30e-01 L10=9.12e-05 L20=9.15e-09 | grad L20=1.00e+00 L10=2.70e-04 L1=9.41e-08
    large   | std L1=1.98e+00 L10=5.51e+03 L20=3.35e+07 | grad L20=1.00e+00 L10=1.63e+04 L1=5.73e+07
    he_init | std L1=8.24e-01 L10=8.69e-01 L20=8.32e-01 | grad L20=1.00e+00 L10=2.57e+00 L1=3.42e+00
  text: On a 20-layer width-128 bias-free ReLU stack sampled at layers 1, 10, and 20, fixed `std=0.05` decays activation std to `9.15e-09` and layer-1 gradient norm to `9.41e-08`, fixed `std=0.30` explodes to `3.35e+07` and `5.73e+07`, while Kaiming init (`sqrt(2 / 128) = 0.125`) holds sampled activation std at `0.824`, `0.869`, and `0.832` with gradient norms `3.42`, `2.57`, and `1.00`.
```

## Trace

```quarry-trace
caption: Match initialization schemes to their target activations and variance formulas
columns:
- Scheme
- Weight variance
- Intended activation
rows:
- cells:
  - All zeros
  - "0"
  - None (preserves symmetry among identically initialized units)
  text: Setting all weights and biases to zero gives hidden units identical initial parameters, outputs, and gradients. [src:cs231n-init]
- cells:
  - Xavier / Glorot
  - "2 / (fan_in + fan_out)"
  - Linear, tanh
  text: A compromise between the weight variance that keeps forward signals steady (1 / fan_in) and the one that keeps backward signals steady (1 / fan_out), for activations with slope near 1 around zero. [src:d2l-init]
- cells:
  - Kaiming / He
  - "2 / fan_in"
  - ReLU (or 2 / ((1 + a^2) * fan_in) for Leaky ReLU)
  text: Factor of 2 compensates for ReLU halving the second moment when the pre-activation distribution is symmetric about zero. [src:d2l-init]
```

## The trap

Reusing Xavier initialization (`std = sqrt(1 / fan_in)` when `fan_in == fan_out`) in a deep ReLU network without normalization halves the expected second moment of the activations at every layer when pre-activations are symmetric about 0, so their root-mean-square size shrinks by `2^(-L/2)` across `L` layers. [src:d2l-init] [src:he-2015] Separately, initializing ReLU biases to large negative numbers or taking an oversized initial gradient step can push units permanently to `Z <= 0` (dead ReLUs) where the standard ReLU backward convention (`Z > 0`) assigns derivative 0 on all training examples. [src:cs231n-nn] [src:hammad-2024] [src:d2l-init]

## Quick checks

```quarry-quick
- id: deep-learning/neural-foundations-and-backpropagation/weight-initialization-and-gradient-flow/zero-weight-symmetry
  q: What happens if you initialize all weights and all biases of a 3-layer MLP to zero?
  a: Every neuron in each hidden layer produces the exact same output and receives the exact same gradient on every step, so hidden units never specialize into distinct features.
  why: Two hidden units that start equal and receive equal gradients get equal updates, so they are equal again after every step.
  cite: d2l-init
- id: deep-learning/neural-foundations-and-backpropagation/weight-initialization-and-gradient-flow/he-factor-of-two
  q: Why does Kaiming (He) initialization use variance `2 / fan_in` rather than `1 / fan_in` for ReLU layers?
  a: For a symmetric zero-mean pre-activation `Z`, ReLU halves the second moment (`E[ReLU(Z)^2] = E[Z^2] / 2`); with independent zero-mean weights, setting `Var(w) = 2 / fan_in` compensates for that factor and preserves the expected activation second moment across layers at initialization.
  why: Because `E[ReLU(Z)] > 0`, the halving applies strictly to the second moment rather than centered variance; without the factor of 2, the activation second moment decays roughly as `(1/2)^L` with depth `L`.
  cite: d2l-init
- id: deep-learning/neural-foundations-and-backpropagation/weight-initialization-and-gradient-flow/dead-relu-diagnosis
  q: On a single validation batch, 90% of a ReLU layer's outputs equal `0`. What does this imply for backpropagation on that batch, and why does it not by itself prove the units are permanently dead?
  a: Under the standard backpropagation convention (derivative `0` at `z <= 0`), those zero outputs contribute zero gradient on that batch; however, one validation batch cannot prove those units stay `<= 0` across all training examples or that future weight updates cannot reactivate them.
  why: A ReLU unit is dead only if its pre-activation stays `<= 0` across every training example so no training example supplies a non-zero gradient.
  cite: cs231n-nn
```
