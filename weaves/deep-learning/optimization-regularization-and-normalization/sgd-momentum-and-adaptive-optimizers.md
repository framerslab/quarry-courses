---
id: "8cd7eb2e-f1c8-5938-a727-db320df455e5"
slug: sgd-momentum-and-adaptive-optimizers
title: SGD, momentum, and adaptive optimizers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/optimization-regularization-and-normalization/sgd-momentum-and-adaptive-optimizers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-opt
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.5: Adam and AdamW'
    url: https://d2l.ai/chapter_optimization/adam.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: d2l-landscapes
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.1: Landscapes and Gradient Descent'
    url: https://d2l.ai/chapter_optimization/gd.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-sgd
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.2: Stochastic and Minibatch Gradient Descent'
    url: https://d2l.ai/chapter_optimization/sgd.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-momentum
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.4: Momentum'
    url: https://d2l.ai/chapter_optimization/momentum.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-schedules
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.7: Schedules'
    url: https://d2l.ai/chapter_optimization/lr-scheduler.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
    section: "9.7.3 Learning-Rate Warmup"
  - id: d2l-recipes
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 7.6: Modern Training Recipes for Convnets'
    url: https://d2l.ai/chapter_convolutional-modern/training-recipes.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: pytorch-optim
    publisher: PyTorch Foundation
    title: 'PyTorch 2.16 documentation: AdamW'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.optim.AdamW.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pytorch-embedding
    publisher: PyTorch Foundation
    title: 'PyTorch 2.16 documentation: Embedding'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.Embedding.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: cs231n-opt
    publisher: Stanford University
    title: 'CS231n Course Notes: Neural Networks Part 3 (Learning and Evaluation)'
    url: https://cs231n.github.io/neural-networks-3/
    accessed: "2026-12-10"
    license: MIT
---

# SGD, momentum, and adaptive optimizers

## In plain words

Mini-batch **stochastic gradient descent (SGD)** estimates the full-dataset gradient from a small batch of `B` examples and steps `w <- w - eta * g`. [src:d2l-sgd] Deep loss landscapes typically exhibit **ill-conditioning**: curvature is steep along some parameter axes and nearly flat along others. A single global learning rate `eta` small enough to avoid bouncing across the steep ravine walls moves very slowly along the flat valley floor. [src:d2l-landscapes]

Classical **momentum** keeps a velocity buffer `v <- beta * v + g` (commonly `beta = 0.9`) and updates `w <- w - eta * v`. Alternating signs across a steep wall partially cancel inside this decaying sum, while aligned gradients along the valley floor accumulate; **Nesterov momentum** evaluates the gradient at the look-ahead point `w - eta * beta * v`. [src:d2l-momentum]

Adaptive methods rescale each parameter's step by its recent gradient magnitude. **RMSProp** tracks an exponential moving average of squared gradients `s_t = beta2 * s_prev + (1 - beta2) * g_t^2` and divides updates by `sqrt(s_t) + eps`. [src:d2l-opt] [src:cs231n-opt] **Adam** tracks both the first moment `m_t` and second moment `v_t`, applies **bias correction** `m_hat = m_t / (1 - beta1^t)` and `v_hat = v_t / (1 - beta2^t)` to counter zero initialization on early steps, and steps by `eta * m_hat / (sqrt(v_hat) + eps)`. **AdamW** decouples weight decay from the adaptive denominator by applying `w <- (1 - eta * lambda) * w` separately from the normalized gradient step, keeping shrinkage proportional across parameters regardless of gradient scale. [src:d2l-opt]

## Picture

```quarry-visual
caption: AdamW combines the adaptive moment subtraction -eta * m_hat / (sqrt(v_hat) + eps) with a separate decoupled decay subtraction -eta * lambda * w using pre-update w. [src:d2l-opt] [src:pytorch-optim]
alt: A flowchart showing gradient g_t updating first moment m_t and second moment v_t, dividing by bias-correction factors to get m_hat and v_hat, computing the adaptive subtraction -eta * m_hat / (sqrt(v_hat) + eps), computing the decoupled decay subtraction -eta * lambda * w from pre-update w, and combining them with w to produce w_next = w - eta * m_hat / (sqrt(v_hat) + eps) - eta * lambda * w.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        G[Gradient g_t] --> M[1st moment m_t]
        G --> V[2nd moment v_t]
        M --> MH[Bias-corrected m_hat]
        V --> VH[Bias-corrected v_hat]
        MH --> S["Adaptive: -eta * m_hat / (sqrt v_hat + eps)"]
        VH --> S
        W[Pre-update w] --> D["Decoupled decay: -eta * lambda * w"]
        W --> U["w_next = w - eta * m_hat/(sqrt v_hat + eps) - eta * lambda * w"]
        S --> U
        D --> U
    title: AdamW state and update pathways
  alt: A flowchart showing gradient g_t updating first moment m_t and second moment v_t, dividing by bias-correction factors to get m_hat and v_hat, computing the adaptive subtraction -eta * m_hat / (sqrt(v_hat) + eps), computing the decoupled decay subtraction -eta * lambda * w from pre-update w, and combining them with w to produce w_next = w - eta * m_hat / (sqrt(v_hat) + eps) - eta * lambda * w.
```

![A flowchart showing gradient g_t updating first moment m_t and second moment v_t, dividing by bias-correction factors to get m_hat and v_hat, computing the adaptive subtraction -eta * m_hat / (sqrt(v_hat) + eps), computing the decoupled decay subtraction -eta * lambda * w from pre-update w, and combining them with w to produce w_next = w - eta * m_hat / (sqrt(v_hat) + eps) - eta * lambda * w.](./assets/diagrams/sgd-momentum-and-adaptive-optimizers-picture-1.svg)

## Why it works

Adding L2 penalty `lambda * w` directly to the gradient inside standard Adam mixes it into both moment estimates, so the penalty is rescaled together with the gradient. How much a weight shrinks then depends on its gradients: as a rule, weights with large loss gradients are regularized less than quiet ones. [src:d2l-opt] Separating momentum and per-coordinate scaling explains why SGD with momentum often requires a larger learning rate than Adam (`0.05` against `0.002` for one ResNet-18) while storing half the optimizer state memory. [src:d2l-recipes] [src:d2l-opt] [src:d2l-momentum]

## The rule

Use AdamW for dense gradients with uneven per-parameter scales (such as transformers; note PyTorch AdamW expects dense gradient tensors) [src:d2l-opt] [src:pytorch-embedding] or SGD with momentum for normalized convolutional stacks [src:d2l-recipes], exclude bias vectors and normalization scale parameters from weight decay, and account for optimizer state memory (1 buffer per parameter for momentum, 2 buffers for AdamW). [src:d2l-opt] [src:d2l-momentum]

## How to do it

1. Separate trainable parameters into a decayed group (weight matrices and convolution kernels, which have two or more dimensions) and a non-decayed group (1D biases and normalization scales). [src:d2l-opt]
2. Initialize first-moment (`m`) and second-moment (`v`) state buffers to zero with the exact shape of each parameter tensor. [src:d2l-opt]
3. At step `t >= 1`, update `m` and `v`, divide by `1 - beta1^t` and `1 - beta2^t`, and verify `eps` (commonly `1e-8`) stays non-zero. [src:d2l-opt]
4. Apply the decoupled decay `w = w - lr * wd * w` alongside the adaptive moment step rather than adding `wd * w` into `g`. [src:pytorch-optim]

## Worked example

```quarry-example
- id: deep-learning/optimization-regularization-and-normalization/sgd-momentum-and-adaptive-optimizers/ravine-optimizer-comparison
  title: Compare SGD, momentum, and Adam on an anisotropic quadratic ravine
  code: |-
    import numpy as np

    def loss_and_grad(w):
        loss = 0.5 * (w[0] ** 2 + 40 * w[1] ** 2)
        grad = np.array((w[0], 40 * w[1]))
        return loss, grad

    def run_sgd(lr, steps=60):
        w = np.array((4.0, 2.0))
        for _ in range(steps):
            _, g = loss_and_grad(w)
            w = w - lr * g
        return w, loss_and_grad(w)[0]

    def run_momentum(lr, beta=0.7, steps=60):
        w = np.array((4.0, 2.0))
        v = np.zeros_like(w)
        for _ in range(steps):
            _, g = loss_and_grad(w)
            v = beta * v + g
            w = w - lr * v
        return w, loss_and_grad(w)[0]

    def run_adam(lr, beta1=0.9, beta2=0.999, eps=1e-8, steps=60):
        w = np.array((4.0, 2.0))
        m = np.zeros_like(w)
        v = np.zeros_like(w)
        for t in range(1, steps + 1):
            _, g = loss_and_grad(w)
            m = beta1 * m + (1 - beta1) * g
            v = beta2 * v + (1 - beta2) * (g ** 2)
            m_hat = m / (1 - beta1 ** t)
            v_hat = v / (1 - beta2 ** t)
            w = w - lr * m_hat / (np.sqrt(v_hat) + eps)
        return w, loss_and_grad(w)[0]

    for name, (w, loss) in (
        ("SGD (lr=0.045)", run_sgd(0.045)),
        ("Momentum (lr=0.02)", run_momentum(0.02)),
        ("Adam (lr=0.15)", run_adam(0.15)),
    ):
        print(f"{name:19s} -> w=({w[0]:+.4f}, {w[1]:+.4f}) loss={loss:.6f}")
  stdin: ""
  output: |
    SGD (lr=0.045)      -> w=(+0.2525, +0.0000) loss=0.031878
    Momentum (lr=0.02)  -> w=(+0.0275, -0.0000) loss=0.000379
    Adam (lr=0.15)      -> w=(-0.1655, +0.0079) loss=0.014949
  text: On `0.5 * (w0^2 + 40 * w1^2)` starting at `(4, 2)` with a 40:1 curvature ratio, 60 steps of SGD leave `w0 = +0.2525` (`loss = 0.031878`), momentum damps the steep axis while accelerating along the shallow axis to `loss = 0.000379`, and Adam rescales both coordinates to roughly equal step sizes (`loss = 0.014949`).
```

## Trace

```quarry-trace
caption: Compare optimizer state requirements, update formulas, and typical behavior
columns:
- Optimizer
- State per param
- Core update mechanism
rows:
- cells:
  - SGD
  - "0 extra buffers"
  - w -= lr * g
  text: On `0.5 * (w0^2 + 40 * w1^2)` plain SGD converges only with a rate below `2 / 40 = 0.05`, so `w0` shrinks by less than 5% per step.
- cells:
  - SGD + Momentum
  - "1 buffer (v)"
  - v = beta*v + g; w -= lr * v
  text: Accumulates velocity along persistent directions and can damp zig-zag oscillations across ravines depending on the learning rate, momentum coefficient, and curvature. [src:d2l-momentum]
- cells:
  - RMSProp
  - "1 buffer (s)"
  - s = beta2*s + (1-beta2)*g^2; w -= lr*g/(sqrt(s)+eps)
  text: 'This form has no momentum: the current gradient alone decides whether a weight goes up or down, and `s` sets only how far. [src:d2l-opt]'
- cells:
  - AdamW
  - "2 buffers (m, v)"
  - Bias-corrected m_hat/(sqrt(v_hat)+eps) + decoupled decay
  text: Holds twice the optimizer state of momentum, in exchange for a step size of its own for every parameter. [src:d2l-opt]
```

## The trap

Copying an SGD learning rate (such as `0.1`) directly into Adam or AdamW can wreck the initial weights on the very first step, because Adam divides by `sqrt(v_hat)`, so that even a small gradient gives a first step of size approximately `lr`, as long as it is much larger than `eps`. [src:d2l-opt] [src:d2l-schedules] Conversely, Adam's default `lr = 1e-3` can be far too small for plain SGD: one small language model needed `lr = 0.5` under SGD, more than a hundred times the rate used with Adam. [src:d2l-opt] [src:pytorch-optim]

## Quick checks

```quarry-quick
- id: deep-learning/optimization-regularization-and-normalization/sgd-momentum-and-adaptive-optimizers/adam-bias-correction
  q: In Adam, `m_0 = 0` and `v_0 = 0` with `beta2 = 0.999`. What happens on step `t = 1` if you omit the `1 / (1 - beta2^t)` bias correction?
  a: '`v_1 = 0.001 * g_1^2` is underestimated by a factor of 1000. If the first moment is corrected and `eps` is negligible, dividing by `sqrt(v_1)` makes the first step about `sqrt(1000) ~= 31.6x` too large.'
  why: The weights inside `v_t` sum to `1 - beta2^t`, which is only `0.001` at step 1 and still about `0.632` at step 1,000.
  cite: d2l-opt
- id: deep-learning/optimization-regularization-and-normalization/sgd-momentum-and-adaptive-optimizers/adam-vs-adamw-decay
  q: How does AdamW differ mathematically from Adam with an L2 penalty added to the loss?
  a: Adam with L2 adds `lambda * w` into `g` before adaptive scaling by `1 / sqrt(v_hat)`, whereas AdamW subtracts `lr * lambda * w` directly from `w` outside the adaptive denominator.
  why: Decoupling makes the decay term remove the same fraction `lr * lambda` of every decayed parameter per step.
  cite: pytorch-optim
- id: deep-learning/optimization-regularization-and-normalization/sgd-momentum-and-adaptive-optimizers/optimizer-memory-cost
  q: A model has 100 million FP32 parameters (400 MB). How much extra memory do AdamW's `m` and `v` state buffers require in FP32?
  a: "800 MB (two FP32 buffers of 400 MB each), bringing weights plus optimizer states alone to 1.2 GB before gradients or activations."
  why: AdamW stores both a first-moment tensor and a second-moment tensor matching the shape of every trainable parameter.
  cite: d2l-opt
```
