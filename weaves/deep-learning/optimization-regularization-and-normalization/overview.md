---
id: "17d3418c-792c-5de4-bf01-def618a0578a"
slug: overview
title: Optimization, regularization, and normalization
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/optimization-regularization-and-normalization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - sgd-momentum-and-adaptive-optimizers
  - learning-rate-schedules-and-gradient-clipping
  - regularization-dropout-and-early-stopping
  - batch-layer-and-rms-normalization
---

# Optimization, regularization, and normalization

## The story

Navigate ill-conditioned loss surfaces with momentum and AdamW, vary learning rates with schedules and cap gradient norms with clipping, modify training capacity and targets with weight decay, inverted dropout, and label smoothing, and standardize hidden activations across batch or feature axes with BatchNorm, LayerNorm, and RMSNorm.

## Vocabulary

```quarry-vocab
- id: momentum
  term: momentum
  plain: An optimizer state vector that keeps an exponentially decaying sum of past gradients, which can damp oscillations across high-curvature axes and build speed along consistent slopes.
- id: adamw
  term: AdamW
  plain: An adaptive optimizer combining bias-corrected first and second gradient moments with decoupled weight decay applied directly to parameters rather than inside the adaptive gradient scaling.
- id: gradient-clipping
  term: gradient clipping
  plain: Rescaling the concatenated parameter gradient vector whenever its global L2 norm exceeds a threshold so its direction stays intact while the gradient norm that reaches the optimizer stays bounded.
- id: inverted-dropout
  term: inverted dropout
  plain: Zeroing random hidden activations with probability p during training while dividing surviving activations by (1 - p) so inference requires no rescaling.
- id: batch-normalization
  term: Batch Normalization
  plain: A layer that normalizes each channel across the mini-batch during training, applies optional learnable scale gamma and shift beta, and uses exponential moving average running statistics during evaluation when tracking is enabled.
- id: layer-normalization
  term: Layer Normalization
  plain: A layer that normalizes across all feature dimensions of each individual example or token independently, making its computation invariant to mini-batch size.
```
