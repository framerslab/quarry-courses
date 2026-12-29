---
id: ba2f34fd-6a5c-5f13-adf0-e2e2fba329ea
slug: batch-layer-and-rms-normalization
title: Batch, layer, and RMS normalization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/optimization-regularization-and-normalization/batch-layer-and-rms-normalization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-bn
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Batch Normalization'
    url: https://d2l.ai/chapter_convolutional-modern/batch-norm.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: pytorch-norm
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Normalization Layers (BatchNorm, LayerNorm, RMSNorm)'
    url: https://pytorch.org/docs/stable/nn.html#normalization-layers
    accessed: "2026-12-10"
    license: BSD-3-Clause
---

# Batch, layer, and RMS normalization

## In plain words

As parameters update across layers, the mean and variance of intermediate activations can drift, making downstream layers chase moving input scales. Normalization layers standardize intermediate tensors along a chosen set of axes and then apply learnable affine parameters **scale (`gamma`)** and **shift (`beta`)** so the layer can still represent any desired range. [src:d2l-bn] [src:pytorch-norm]

**Batch Normalization (BatchNorm)** computes the mean and variance of each feature channel across the mini-batch axis `N` (and spatial axes `H, W` for 2D feature maps): `x_hat = (x - mu_B) / sqrt(var_B + eps)`, followed by `y = gamma * x_hat + beta`. When running-statistics tracking is enabled (the default `track_running_stats=True`), BatchNorm maintains exponential moving averages (**running mean** and **running variance**) during training and substitutes those frozen running stats in `eval()` mode; if `track_running_stats=False`, it computes current batch statistics in both training and evaluation modes. [src:d2l-bn] [src:pytorch-norm]

**Layer Normalization (LayerNorm)** instead computes the mean and variance across the feature dimension `D` of each individual example (or sequence token) independently, so train and eval behavior are identical and small batch sizes (`N = 1`) work without noisy batch estimates. **GroupNorm** splits channels into `G` groups per sample for small-batch vision workloads, while **RMSNorm** omits mean centering and `beta`, dividing by the root mean square `sqrt(mean(x^2) + eps)` times `gamma`, cutting reduction passes in transformer blocks. [src:pytorch-norm] [src:d2l-bn]

## Picture

```quarry-visual
caption: BatchNorm reduces across the batch axis (columns) while LayerNorm and RMSNorm reduce across the feature axis (rows) per example. [src:d2l-bn] [src:pytorch-norm]
alt: 'A diagram contrasting reduction axes on an (N, D) activation matrix: BatchNorm computes mean and variance down each column across all N samples and tracks running stats for eval; LayerNorm computes mean and variance across each row of D features independently per sample; RMSNorm divides each row by its root mean square with no mean subtraction.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        T["Activation tensor X (N, D)"] --> BN["BatchNorm: reduce over N (columns) + running stats"]
        T --> LN["LayerNorm: reduce over D (rows) per sample"]
        T --> RMS["RMSNorm: divide row by sqrt(mean x^2 + eps)"]
    title: Normalization reduction axes across an (N, D) batch
  alt: 'A diagram contrasting reduction axes on an (N, D) activation matrix: BatchNorm computes mean and variance down each column across all N samples and tracks running stats for eval; LayerNorm computes mean and variance across each row of D features independently per sample; RMSNorm divides each row by its root mean square with no mean subtraction.'
```

![A diagram contrasting reduction axes on an (N, D) activation matrix: BatchNorm computes mean and variance down each column across all N samples and tracks running stats for eval; LayerNorm computes mean and variance across each row of D features independently per sample; RMSNorm divides each row by its root mean square with no mean subtraction.](./assets/diagrams/batch-layer-and-rms-normalization-picture-1.svg)

## Why it works

Choosing the wrong normalization axis creates silent failure modes: BatchNorm breaks down when batch size drops to 1 or 2 (noisy batch variance) or when sequence lengths vary across tokens, whereas LayerNorm operates identically at batch size 1 and across variable-length sequences. [src:pytorch-norm] Separately, placing normalization before the sublayer (**pre-norm**) rather than after the residual addition (**post-norm**) keeps an unobstructed identity path for gradients across deep stacks. [src:d2l-bn]

## The rule

Match the normalization layer to the tensor structure (BatchNorm or GroupNorm for fixed-grid CNNs, LayerNorm or RMSNorm for sequence and transformer models), omit a preceding bias only when it is constant over the axes being centered (for example, a per-channel `Conv2d` bias is canceled by `BatchNorm2d`'s batch mean subtraction, whereas a per-feature `Linear` bias before `LayerNorm` varies across the centered feature axis and is not fully canceled), and switch standard BatchNorm (`track_running_stats=True`) to `eval()` before inference so evaluation uses stored running statistics. [src:d2l-bn] [src:pytorch-norm]

## How to do it

1. Inspect which axes hold independent examples (`N`) versus channels or features (`C` or `D`) before picking a normalization layer. [src:pytorch-norm]
2. For BatchNorm, initialize `gamma = 1`, `beta = 0`, `running_mean = 0`, and `running_var = 1`, updating running stats only during training steps. [src:d2l-bn]
3. For LayerNorm on `(N, T, D)` sequence tensors, standardize (center and scale) over the trailing feature axis `D`; for RMSNorm, rescale each token over axis `D` by its root mean square without mean centering, independently of other batch items and sequence positions. [src:pytorch-norm]
4. Verify `eval()` outputs match single-item and batched inference identically once running statistics are frozen. [src:d2l-bn]

## Worked example

```quarry-example
- id: deep-learning/optimization-regularization-and-normalization/batch-layer-and-rms-normalization/batchnorm-layernorm-rmsnorm-compare
  title: Compare BatchNorm, LayerNorm, and RMSNorm outputs on the same (4, 3) batch
  code: |-
    import numpy as np

    X = np.array((
        (1.0, 10.0, -2.0),
        (3.0, 14.0, 0.0),
        (5.0, 18.0, 2.0),
        (7.0, 22.0, 4.0),
    ))
    eps = 1e-5

    bn_mean = X.mean(axis=0, keepdims=True)
    bn_var = X.var(axis=0, keepdims=True)
    bn_out = (X - bn_mean) / np.sqrt(bn_var + eps)

    running_mean = np.zeros((1, 3))
    running_var = np.ones((1, 3))
    momentum = 0.1
    running_mean = (1 - momentum) * running_mean + momentum * bn_mean
    running_var = (1 - momentum) * running_var + momentum * X.var(axis=0, ddof=1, keepdims=True)

    ln_mean = X.mean(axis=1, keepdims=True)
    ln_var = X.var(axis=1, keepdims=True)
    ln_out = (X - ln_mean) / np.sqrt(ln_var + eps)

    rms = np.sqrt(np.mean(X ** 2, axis=1, keepdims=True) + eps)
    rms_out = X / rms

    print("BatchNorm col means:", np.round(bn_out.mean(axis=0), 4).tolist())
    print("BatchNorm row 0:", np.round(bn_out[0], 4).tolist())
    print("Running mean after 1 step:", np.round(running_mean[0], 4).tolist())
    print("LayerNorm row 0:", np.round(ln_out[0], 4).tolist())
    print("RMSNorm row 0:", np.round(rms_out[0], 4).tolist())
  stdin: ""
  output: |
    BatchNorm col means: [0.0, 0.0, 0.0]
    BatchNorm row 0: [-1.3416, -1.3416, -1.3416]
    Running mean after 1 step: [0.4, 1.6, 0.1]
    LayerNorm row 0: [-0.3922, 1.3728, -0.9806]
    RMSNorm row 0: [0.169, 1.6903, -0.3381]
  text: On the `(4, 3)` batch, BatchNorm zeroes every column mean (`[0.0, 0.0, 0.0]`), gives identical normalized values `[-1.3416, -1.3416, -1.3416]` across row 0 (each entry sits at the same z-score within its column), and moves `running_mean` 10% toward `[4, 16, 1]` to `[0.4, 1.6, 0.1]`. LayerNorm instead normalizes row 0 across its 3 features (`[-0.3922, 1.3728, -0.9806]`), while RMSNorm rescales row 0 without centering (`[0.169, 1.6903, -0.3381]`). [src:d2l-bn] [src:pytorch-norm]
```

## Trace

```quarry-trace
caption: Compare normalization layers by reduction axes, batch dependence, and parameters [src:pytorch-norm] [src:d2l-bn]
columns:
- Layer
- Normalized axes
- Batch-size sensitive?
rows:
- cells:
  - BatchNorm
  - Batch N (and H, W for 2D)
  - Yes; eval uses running stats when tracking is enabled
  text: Uses running statistics at eval when track_running_stats=True (default); with tracking disabled, uses current batch statistics in both training and evaluation. [src:d2l-bn] [src:pytorch-norm]
- cells:
  - LayerNorm
  - Feature D per sample/token
  - No; identical train and eval
  text: Independent of batch size and sequence length; standard in transformers and MLPs. [src:pytorch-norm]
- cells:
  - GroupNorm
  - Groups of channels + H, W per sample
  - No; identical train and eval
  text: Divides C channels into G groups per image, serving small-batch object detection and segmentation. [src:pytorch-norm]
- cells:
  - RMSNorm
  - Feature D root-mean-square only
  - No; omits mean subtraction and beta
  text: Rescales by RMS and gamma alone, reducing elementwise passes in large language models. [src:pytorch-norm]
```

## The trap

Forgetting `model.eval()` on a network with standard BatchNorm (`track_running_stats=True`) causes evaluation predictions for one image to depend on which other images happen to sit in the same test batch, and crashes or returns zeros on batch size 1 because single-item variance is zero. Separately, keeping a learnable per-channel bias in a `Conv2d` layer immediately before `BatchNorm2d` wastes parameters because subtracting the per-channel batch mean cancels any constant channel offset (unlike a per-feature `Linear` bias before `LayerNorm`, which varies across features). [src:d2l-bn] [src:pytorch-norm]

## Quick checks

```quarry-quick
- id: deep-learning/optimization-regularization-and-normalization/batch-layer-and-rms-normalization/bn-bias-cancellation
  q: Why do CNN blocks typically set `bias=False` on a `Conv2d` layer placed immediately before `BatchNorm2d`?
  a: BatchNorm subtracts the per-channel batch mean `(x - mu_B)`, which cancels any constant per-channel bias added by the convolution, while BatchNorm's own learnable `beta` supplies the channel shift when affine parameters are enabled.
  why: Adding a constant channel bias `b` shifts both `x` and its per-channel batch mean `mu_B` by `b`, so `(x + b) - (mu_B + b) = x - mu_B`.
  cite: d2l-bn
- id: deep-learning/optimization-regularization-and-normalization/batch-layer-and-rms-normalization/layernorm-small-batch
  q: Why do transformer architectures use LayerNorm or RMSNorm instead of BatchNorm?
  a: LayerNorm and RMSNorm compute statistics across the feature axis of each individual token independently, avoiding batch-size dependence and running-statistics tracking across variable-length sequences.
  why: Per-token normalization uses each token's own features and executes identically during training and single-example inference.
  cite: pytorch-norm
- id: deep-learning/optimization-regularization-and-normalization/batch-layer-and-rms-normalization/bn-train-eval-mismatch
  q: A trained CNN (with no dropout layers) using default BatchNorm (`track_running_stats=True`) scores 92% accuracy on validation batches of size 64 while accidentally left in `train()` mode, but drops to 12% when switched to `eval()` mode. What does this mode-switch drop point to?
  a: Inaccurate or uncalibrated BatchNorm `running_mean` and `running_var` buffers, because default BatchNorm uses the validation batch's own mean and variance in `train()` mode and substitutes the stored running statistics in `eval()` mode.
  why: Switching from `train()` to `eval()` changes which normalization statistics default BatchNorm applies, isolating the mismatch to the stored running buffers.
  cite: pytorch-norm
```
