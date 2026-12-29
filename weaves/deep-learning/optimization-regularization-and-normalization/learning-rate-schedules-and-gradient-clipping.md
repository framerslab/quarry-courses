---
id: d9db6cf2-9916-55ac-83c9-7ee5d0405dad
slug: learning-rate-schedules-and-gradient-clipping
title: Learning rate schedules and gradient clipping
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/optimization-regularization-and-normalization/learning-rate-schedules-and-gradient-clipping
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-lr
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Learning Rate Scheduling'
    url: https://d2l.ai/chapter_optimization/lr-scheduler.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: goodfellow-opt
    publisher: MIT Press
    title: 'Deep Learning (Chapter 8: Optimization for Training Deep Models)'
    url: https://www.deeplearningbook.org/contents/optimization.html
    accessed: "2026-12-10"
    license: All rights reserved (free online HTML edition)
  - id: pytorch-optim
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: torch.optim Optimizers and LR Schedulers'
    url: https://pytorch.org/docs/stable/optim.html
    accessed: "2026-12-10"
    license: BSD-3-Clause
---

# Learning rate schedules and gradient clipping

## In plain words

A fixed **learning rate** applies one constant step-size multiplier from the first update to the last: large values take wide steps across flat plateaus while producing larger step-to-step oscillations around narrow minima, whereas small values move slowly across early plateaus while taking finer steps later. A **learning rate schedule** varies `eta(t)` deterministically as a function of step or epoch `t`. [src:d2l-lr] [src:goodfellow-opt]

Modern runs commonly pair two phases. First, **linear warmup** ramps `eta(t)` linearly from a small initial value up to `lr_max` over an initial prefix of steps while adaptive moment buffers accumulate initial statistics. Second, **cosine annealing** decays `eta(t)` smoothly from `lr_max` down to `lr_min` via `lr_min + 0.5 * (lr_max - lr_min) * (1 + cos(pi * progress))`, avoiding the abrupt step drops of piecewise **step decay**. [src:d2l-lr] [src:pytorch-optim]

Steep cliffs in deep or recurrent loss landscapes can emit a single huge gradient vector that pushes weights far off the manifold. **Gradient clipping** by global L2 norm computes `G = sqrt(sum ||g_i||^2)` across all parameter tensors and multiplies every gradient by `max_norm / G` whenever `G > max_norm`, preserving the direction of the concatenated gradient vector while bounding its Euclidean norm at `max_norm` before the optimizer computes its update. By contrast, elementwise **value clipping** clamps individual coordinates independently and alters the gradient vector's direction. [src:goodfellow-opt] [src:pytorch-optim]

## Picture

```quarry-visual
caption: Linear warmup ramps lr up to peak lr_max before cosine decay tapers it toward lr_min, while norm clipping caps gradient spikes before the optimizer step. [src:d2l-lr] [src:goodfellow-opt]
alt: A flow diagram showing step counter t feeding a Warmup + Cosine LR scheduler to produce lr_t, while raw gradients g pass through a Global L2 Norm Check that scales g by max_norm / ||g|| when ||g|| exceeds max_norm before entering the Optimizer step.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        T[Step t] --> SCH[Warmup -> Cosine LR]
        SCH --> OPT[Optimizer update]
        G[Raw grads g] --> NRM{"||g|| > max_norm?"}
        NRM -- Yes --> SCL["Scale g * max_norm / ||g||"]
        NRM -- No --> OPT
        SCL --> OPT
    title: LR scheduling and global norm clipping in one training step
  alt: A flow diagram showing step counter t feeding a Warmup + Cosine LR scheduler to produce lr_t, while raw gradients g pass through a Global L2 Norm Check that scales g by max_norm / ||g|| when ||g|| exceeds max_norm before entering the Optimizer step.
```

![A flow diagram showing step counter t feeding a Warmup + Cosine LR scheduler to produce lr_t, while raw gradients g pass through a Global L2 Norm Check that scales g by max_norm / ||g|| when ||g|| exceeds max_norm before entering the Optimizer step.](./assets/diagrams/learning-rate-schedules-and-gradient-clipping-picture-1.svg)

## Why it works

An oversized initial step before optimizer variance estimates accumulate can push activations into saturated regions or overflow FP16/FP32 arithmetic into `NaN`. [src:goodfellow-opt] Logging both the scheduled learning rate and the pre-clip global gradient norm every few steps records whether a loss spike coincided with a schedule transition or an oversized gradient vector. [src:pytorch-optim]

## The rule

Advance per-step schedulers once per optimizer update (not once per micro-batch under gradient accumulation), clip gradients by global L2 norm after backward and before `optimizer.step()`, and inspect pre-clip norms to distinguish isolated spikes from sustained gradient growth. [src:pytorch-optim] [src:goodfellow-opt]

## How to do it

1. Choose `total_steps` equal to total optimizer updates across the full run and set `warmup_steps` to roughly 2% to 10% of `total_steps` (for example, 5 warmup steps in a 100-step run). [src:d2l-lr]
2. Compute `lr(t)` linearly during warmup and via the cosine half-wave with `progress = (step - warmup_steps) / (total_steps - 1 - warmup_steps)` so the final step `total_steps - 1` reaches `lr_min`. [src:d2l-lr]
3. After backpropagation completes, compute the global L2 norm across all parameter gradients as one concatenated vector. [src:pytorch-optim]
4. If `raw_norm > max_norm`, scale every gradient tensor by `max_norm / raw_norm` (leaving gradients untouched whenever `raw_norm <= max_norm`) and log the pre-clip norm before stepping the optimizer. [src:goodfellow-opt]

## Worked example

```quarry-example
- id: deep-learning/optimization-regularization-and-normalization/learning-rate-schedules-and-gradient-clipping/warmup-cosine-and-norm-clip
  title: Compute warmup + cosine LR values and clip a spiking gradient by global L2 norm
  code: |-
    import numpy as np

    def lr_schedule(step, total_steps, warmup_steps, lr_max, lr_min):
        if step < warmup_steps:
            return lr_max * (step + 1) / warmup_steps
        progress = (step - warmup_steps) / (total_steps - 1 - warmup_steps)
        return lr_min + 0.5 * (lr_max - lr_min) * (1 + np.cos(np.pi * progress))

    def clip_grad_norm(grads, max_norm):
        total_norm = float(np.sqrt(sum(np.sum(g ** 2) for g in grads)))
        scale = max_norm / total_norm if total_norm > max_norm else 1.0
        return [g * scale for g in grads], total_norm, scale

    for s in (0, 2, 4, 52, 99):
        lr = lr_schedule(s, total_steps=100, warmup_steps=5, lr_max=1e-3, lr_min=1e-5)
        print(f"step {s:2d}: lr={lr:.6f}")

    spike_grads = (np.array((3.0, 4.0)), np.array((12.0, 0.0)))
    clipped, raw_norm, scale = clip_grad_norm(spike_grads, max_norm=5.0)
    clipped_norm = float(np.sqrt(sum(np.sum(g ** 2) for g in clipped)))
    print(f"raw_norm={raw_norm:.3f}, scale={scale:.4f}, clipped_norm={clipped_norm:.3f}")
    print("clipped vec 0:", np.round(clipped[0], 4).tolist())
  stdin: ""
  output: |
    step  0: lr=0.000200
    step  2: lr=0.000600
    step  4: lr=0.001000
    step 52: lr=0.000505
    step 99: lr=0.000010
    raw_norm=13.000, scale=0.3846, clipped_norm=5.000
    clipped vec 0: [1.1538, 1.5385]
  text: Across 100 steps with 5% warmup (`warmup_steps = 5`), the learning rate ramps linearly across steps 0 to 4 from `0.000200` to `0.001000`, passes `0.000505` at step 52, and reaches `lr_min = 0.000010` at step 99. The two-tensor gradient `(3, 4)` and `(12, 0)` has global L2 norm `sqrt(9 + 16 + 144) = 13.000`; scaling by `5 / 13 = 0.3846` bounds its global norm at `5.000` while preserving the exact `3:4` direction in vector 0 (`[1.1538, 1.5385]`). [src:d2l-lr] [src:pytorch-optim]
```

## Trace

```quarry-trace
caption: Compare learning rate schedule shapes and gradient clipping modes [src:d2l-lr] [src:pytorch-optim]
columns:
- Mechanism
- Formula or rule
- Effect on training dynamics
rows:
- cells:
  - Linear warmup
  - lr_max * (step + 1) / warmup (0-based step)
  - Starts with a small learning rate and increases it linearly while optimizer moment buffers build up.
  text: Ramps step sizes linearly from lr_max / warmup up to lr_max over the initial prefix of zero-based updates. [src:d2l-lr]
- cells:
  - Step decay
  - lr * gamma every K epochs
  - Drops step size abruptly at fixed milestones.
  text: Produces a stair-stepped learning-rate schedule; validation metrics may respond to the drops in different ways. [src:d2l-lr]
- cells:
  - Cosine annealing
  - lr_min + 0.5*(lr_max-lr_min)*(1+cos(pi*p))
  - Decays smoothly without sharp discontinuities.
  text: Spends the middle of training at moderate lr and tapers gently toward lr_min. [src:pytorch-optim]
- cells:
  - Global L2 norm clip
  - 'if ||g|| > max_norm: g *= max_norm / ||g||'
  - Caps global gradient L2 norm at max_norm while keeping the gradient vector's direction.
  text: Rescales all parameter gradients by one common scalar before the optimizer computes its parameter update. [src:goodfellow-opt]
```

## The trap

Stepping an epoch-based scheduler inside the inner mini-batch loop collapses a 50-epoch schedule into the first 50 batches, driving the learning rate to `lr_min` almost immediately. Separately, if a gradient already contains `NaN` or `Inf`, `clip_grad_norm` cannot recover finite numbers because `max_norm / inf` or `nan` propagates invalid weights into the next step. [src:pytorch-optim] [src:goodfellow-opt]

## Quick checks

```quarry-quick
- id: deep-learning/optimization-regularization-and-normalization/learning-rate-schedules-and-gradient-clipping/norm-vs-value-clip
  q: Why is global L2 norm clipping usually chosen over elementwise value clipping when taming gradient spikes?
  a: Global norm clipping multiplies every component by the same scalar factor `max_norm / ||g||`, keeping the gradient's exact direction, whereas elementwise clipping truncates only large coordinates and alters the gradient direction.
  why: Clamping coordinates independently changes the relative proportions among parameter gradients, so the clipped vector no longer aligns with the original gradient direction.
  cite: goodfellow-opt
- id: deep-learning/optimization-regularization-and-normalization/learning-rate-schedules-and-gradient-clipping/clip-order-in-step
  q: In a training loop, should gradient norm clipping run before `loss.backward()`, between `loss.backward()` and `optimizer.step()`, or after `optimizer.step()`?
  a: Strictly after `loss.backward()` has populated parameter gradients and before `optimizer.step()` consumes them.
  why: Clipping before backward sees stale or zero gradients, and clipping after `step()` occurs after the oversized update already corrupted the weights.
  cite: pytorch-optim
- id: deep-learning/optimization-regularization-and-normalization/learning-rate-schedules-and-gradient-clipping/scheduler-cadence-bug
  q: A cosine schedule configured with `T_max = 100` (intended for 100 epochs) is mistakenly stepped once per batch on a 500-batch epoch. By which batch does the cosine schedule reach `lr_min`?
  a: It completes its cosine decay and reaches `lr_min` by batch 100 (only one-fifth of the way through epoch 1) instead of tapering across 100 epochs.
  why: Scheduler step units (batches vs epochs) must match the unit used to specify `T_max` so the decay progresses over the intended training horizon.
  cite: d2l-lr
```
