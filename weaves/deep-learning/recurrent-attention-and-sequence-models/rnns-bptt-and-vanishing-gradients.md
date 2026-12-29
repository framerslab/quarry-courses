---
id: "7087291b-c608-5ccc-b049-e21a60884d6b"
slug: rnns-bptt-and-vanishing-gradients
title: RNNs, BPTT, and vanishing gradients
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/recurrent-attention-and-sequence-models/rnns-bptt-and-vanishing-gradients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-rnn
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Recurrent Neural Networks'
    url: https://d2l.ai/chapter_recurrent-neural-networks/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
  - id: goodfellow-dl
    publisher: MIT Press
    title: 'Deep Learning: Chapter 10: Sequence Modeling: Recurrent and Recursive Nets'
    url: https://www.deeplearningbook.org/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs224n
    publisher: Stanford University
    title: 'CS224n Natural Language Processing with Deep Learning: RNNs and Language Models'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-10"
    license: All rights reserved
---

# RNNs, BPTT, and vanishing gradients

## In plain words

A **Recurrent Neural Network (RNN)** processes an ordered sequence `x_1, ..., x_T` by maintaining a hidden state vector `h_t` that updates at each step using the same shared weight matrices: `h_t = tanh(x_t W_xh + h_(t-1) W_hh + b)` and output `y_t = h_t W_hy + c`. Unrolling this recurrence across `T` time steps turns the loop into a directed acyclic computational graph of depth `T` where `W_xh` and `W_hh` are reused at every node. [src:d2l-rnn] [src:goodfellow-dl]

Training an unrolled RNN uses **backpropagation through time (BPTT)**. Because `W_hh` feeds into every step `t = 1..T`, reverse-mode differentiation sums its local contributions across all steps: `dL / dW_hh = sum_t (dL / dh_t) (dh_t / dW_hh)`, where each upstream term `dL / dh_t` pulls sensitivity backward from future losses `L_k` (`k >= t`) through the chain product `prod_(j=t+1..k) (dh_j / dh_(j-1))`. Each step Jacobian equals `diag(1 - tanh^2(a_j)) W_hh^T`. [src:goodfellow-dl] [src:cs224n]

Multiplying `T` recurrent Jacobians whose step norms are bounded by `lambda` bounds the product norm by `lambda^T`. When `lambda < 1` (compounded by `1 - tanh^2(a_j) <= 1`, which approaches `0` when `|a_j|` is large in the saturated tails of `tanh`), gradients from distant steps decay exponentially toward zero (**vanishing gradients**). When `lambda > 1`, the bound permits exponential growth along expanding directions (**exploding gradients**). **Global L2 gradient clipping** leaves `g` unchanged when `||g||_2 <= theta` and sets `g <- theta * g / ||g||_2` when `||g||_2 > theta` (for `theta > 0`), capping the clipped gradient norm at `theta` without changing direction, while **truncated BPTT** stops gradient propagation after `K` steps to bound graph depth and activation memory. [src:d2l-rnn] [src:goodfellow-dl]

## Picture

```quarry-visual
caption: Unrolling an RNN over three steps exposes the repeated W_hh chain traversed backward by BPTT. [src:d2l-rnn]
alt: A left-to-right diagram showing initial state h_0 feeding cell h_1 with input x_1, then h_2 with x_2, then h_3 with x_3, each sharing recurrent weight W_hh and emitting outputs y_1, y_2, y_3.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        H0((h_0)) -->|W_hh| H1[h_1 tanh]
        X1((x_1)) -->|W_xh| H1
        H1 -->|W_hh| H2[h_2 tanh]
        X2((x_2)) -->|W_xh| H2
        H2 -->|W_hh| H3[h_3 tanh]
        X3((x_3)) -->|W_xh| H3
        H1 --> Y1((y_1))
        H2 --> Y2((y_2))
        H3 --> Y3((y_3))
    title: Unrolled RNN forward graph across three time steps
  alt: A left-to-right diagram showing initial state h_0 feeding cell h_1 with input x_1, then h_2 with x_2, then h_3 with x_3, each sharing recurrent weight W_hh and emitting outputs y_1, y_2, y_3.
```

![A left-to-right diagram showing initial state h_0 feeding cell h_1 with input x_1, then h_2 with x_2, then h_3 with x_3, each sharing recurrent weight W_hh and emitting outputs y_1, y_2, y_3.](./assets/diagrams/rnns-bptt-and-vanishing-gradients-picture-1.svg)

## Why it works

Parameter sharing across time lets an RNN consume arbitrary sequence lengths with fixed parameter count, unlike a dense layer tied to a fixed window size. [src:goodfellow-dl] Understanding the repeated-Jacobian product explains why plain tanh RNNs struggle to propagate credit across dozens of steps and motivates both gated recurrences and direct attention links. [src:cs224n]

## The rule

Bound recurrent step size with global L2 gradient clipping (`||g||_2 <= theta`), monitor gradient norms alongside loss, and detach hidden states at chunk boundaries when using truncated BPTT. [src:d2l-rnn] [src:cs224n]

## How to do it

1. Check tensor dimensions across the recurrence: `x_t` of shape `(B, d_in)` and `h_(t-1)` of shape `(B, H)` map through `W_xh` `(d_in, H)` and `W_hh` `(H, H)` to `h_t` `(B, H)`. [src:d2l-rnn]
2. Unroll the forward loop for `K` steps and retain hidden activations `h_1..h_K` for the backward pass. [src:d2l-rnn]
3. Compute gradients via reverse-mode autodiff across the `K`-step graph, summing contributions into shared `W_xh` and `W_hh`. [src:goodfellow-dl]
4. Compute the global L2 norm across all parameter gradients and scale every gradient tensor by `theta / ||g||_2` whenever `||g||_2 > theta`. [src:d2l-rnn]
5. Detach the final hidden state (`h_K.detach()`) before passing it as the initial state of the next truncated BPTT window. [src:cs224n]

## Worked example

```quarry-example
- id: deep-learning/recurrent-attention-and-sequence-models/rnns-bptt-and-vanishing-gradients/bptt-spectral-scaling-and-clipping
  title: Measure 10-step spectral scaling, a tanh RNN step, and L2 gradient clipping in NumPy
  code: |-
    import numpy as np

    # Spectral scaling across T=10 steps in a linear recurrence h_t = w_hh * h_(t-1)
    T = 10
    for w_hh in (0.5, 1.5):
        grad_factor = w_hh ** T
        print(f"w_hh={w_hh}: (w_hh)^10 = {grad_factor:.6f}")

    # One tanh RNN step: h_1 = tanh(x_1 @ W_xh + h_0 @ W_hh + b)
    x_1 = np.array([1.0, -0.5])
    h_0 = np.array([0.2, -0.4])
    W_xh = np.array([[0.6, -0.2], [0.4, 0.8]])
    W_hh = np.array([[0.5, 0.1], [-0.3, 0.4]])
    b = np.array([0.1, -0.1])
    h_1 = np.tanh(x_1 @ W_xh + h_0 @ W_hh + b)
    print("h_1:", np.round(h_1, 4).tolist())

    # Global L2 gradient clipping with threshold theta=1.0
    g = np.array([3.0, 4.0])
    norm = float(np.linalg.norm(g))
    theta = 1.0
    g_clip = g if norm <= theta else g * (theta / norm)
    print(f"grad norm={norm:.1f} -> clipped={np.round(g_clip, 4).tolist()} (norm={np.linalg.norm(g_clip):.1f})")
  stdin: ""
  output: |
    w_hh=0.5: (w_hh)^10 = 0.000977
    w_hh=1.5: (w_hh)^10 = 57.665039
    h_1: [0.6169, -0.6858]
    grad norm=5.0 -> clipped=[0.6, 0.8] (norm=1.0)
  text: Over 10 steps, `w_hh = 0.5` attenuates the gradient factor to `0.000977` while `w_hh = 1.5` amplifies it to `57.665039`. The single tanh RNN update produces `h_1 = [0.6169, -0.6858]`, and global L2 clipping rescales the gradient `[3.0, 4.0]` (norm `5.0`) down to `[0.6, 0.8]` (norm `1.0`) along the same direction. [src:d2l-rnn] [src:goodfellow-dl]
```

## Trace

```quarry-trace
caption: Compare BPTT regimes and gradient-norm controls [src:d2l-rnn]
columns:
- Mechanism
- Graph depth / operation
- Primary cost and limit
rows:
- cells:
  - Full BPTT
  - Unroll entire sequence length T
  - Activation memory and backward time grow linearly with T
  text: Gradients across `k` steps involve products of `k` recurrent Jacobians; if each step Jacobian norm is bounded by `lambda`, the product norm is at most `lambda^k`, which decays for `lambda < 1` and permits growth for `lambda > 1`. [src:goodfellow-dl]
- cells:
  - Truncated BPTT (window K)
  - Backpropagate K steps, detach h_K
  - Bounds memory to O(K) but cuts off gradients beyond K steps
  text: Hidden state carries forward across chunks even though gradients stop at the boundary. [src:d2l-rnn]
- cells:
  - Global L2 gradient clipping
  - g if ||g||_2 <= theta else theta*g/||g||_2
  - Caps clipped gradient norm at theta (> 0); does not reverse decay
  text: Clipping caps the gradient norm at `theta` (for plain SGD with learning rate `eta`, the update norm is at most `eta * theta`) without restoring gradients that already decayed toward zero. [src:cs224n]
```

## The trap

When implementing truncated BPTT across sequential mini-batches, carrying `h_K` into the next chunk without calling `.detach()` leaves the entire previous autograd graph attached. Each step then backpropagates all the way back to step 0, causing memory usage and step latency to grow monotonically until an out-of-memory crash. [src:d2l-rnn]

## Quick checks

```quarry-quick
- id: deep-learning/recurrent-attention-and-sequence-models/rnns-bptt-and-vanishing-gradients/bptt-shared-weight-gradient
  q: In backpropagation through time (BPTT), how is the total gradient `dL / dW_hh` assembled for the shared recurrent matrix `W_hh`?
  a: Reverse-mode differentiation sums the local gradient contributions `dL / dW_hh` from every time step `t = 1..T` where `W_hh` was applied.
  why: A shared parameter acts as a fan-out node in the unrolled computational graph, so gradients from all outgoing uses add together.
  cite: goodfellow-dl
- id: deep-learning/recurrent-attention-and-sequence-models/rnns-bptt-and-vanishing-gradients/spectral-radius-vanishing-exploding
  q: Why does backpropagating through `T` recurrent steps cause gradients to vanish or explode as `T` grows?
  a: Each backward step multiplies by a recurrent Jacobian involving `W_hh^T`; if each step Jacobian norm is bounded by `lambda`, the `T`-step product norm is at most `lambda^T`, which forces exponential decay toward `0` when `lambda < 1` and permits exponential growth along expanding directions when `lambda > 1`.
  why: Repeated matrix multiplication shrinks norms exponentially below `1` and permits exponential amplification when singular values exceed `1`.
  cite: goodfellow-dl
- id: deep-learning/recurrent-attention-and-sequence-models/rnns-bptt-and-vanishing-gradients/gradient-clipping-direction
  q: How does global L2 gradient clipping transform a gradient vector `g` whose norm `||g||_2` exceeds threshold `theta`?
  a: It multiplies every component of `g` by the scalar `theta / ||g||_2`, setting the resulting norm to `theta` while keeping the vector's direction unchanged.
  why: Scaling all parameter gradients by one shared scalar preserves the relative ratios between coordinate updates.
  cite: d2l-rnn
```
