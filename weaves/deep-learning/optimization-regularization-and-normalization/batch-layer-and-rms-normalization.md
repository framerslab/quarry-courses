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
    title: 'Dive into Deep Learning, section 7.3: Normalization Layers'
    url: https://d2l.ai/chapter_convolutional-modern/batch-norm.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: d2l-transformer-block
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.1: The Transformer Block'
    url: https://d2l.ai/chapter_transformers/transformer-block.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "11.1.2 Normalization"
  - id: pytorch-norm
    publisher: PyTorch Foundation
    title: 'PyTorch 2.16 documentation: BatchNorm2d'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.BatchNorm2d.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ioffe-2015
    publisher: ICML / arXiv
    title: 'Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift (arXiv:1502.03167)'
    url: https://arxiv.org/pdf/1502.03167
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: ba-2016
    publisher: arXiv
    title: Layer Normalization (arXiv:1607.06450)
    url: https://arxiv.org/pdf/1607.06450
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.1 Layer normalized recurrent neural networks"
---

# Batch, layer, and RMS normalization

## In plain words

As parameters update across layers, the mean and variance of intermediate activations can drift, making downstream layers chase moving input scales. [src:ioffe-2015] Most normalization layers standardize intermediate tensors along a chosen set of axes and then apply learnable affine parameters **scale (`gamma`)** and **shift (`beta`)** so the layer can represent any desired range; RMSNorm, below, only rescales. [src:d2l-bn]

**Batch Normalization (BatchNorm)** computes the mean and variance of each feature channel across the mini-batch axis `N` (and spatial axes `H, W` for 2D feature maps): `x_hat = (x - mu_B) / sqrt(var_B + eps)`, followed by `y = gamma * x_hat + beta`. [src:d2l-bn] When running-statistics tracking is enabled (the default `track_running_stats=True`), BatchNorm maintains exponential moving averages (**running mean** and **running variance**) during training and substitutes those frozen running stats in `eval()` mode; if `track_running_stats=False`, it computes current batch statistics in both training and evaluation modes. [src:pytorch-norm] [src:d2l-bn]

**Layer Normalization (LayerNorm)** instead computes the mean and variance across the feature dimension `D` of each individual example (or sequence token) independently, so train and eval behavior are identical and small batch sizes (`N = 1`) work without noisy batch estimates. [src:d2l-bn] **GroupNorm** splits channels into `G` groups per sample for small-batch vision workloads [src:d2l-bn], while **RMSNorm** omits mean centering and `beta` and computes `gamma * x / sqrt(mean(x^2) + eps)`, so it needs one statistic per token where LayerNorm needs two. [src:d2l-transformer-block]

## Picture

```quarry-visual
caption: BatchNorm takes its statistics down each column, over the N examples, while LayerNorm and RMSNorm take theirs along each row, over the D features. [src:d2l-bn] [src:d2l-transformer-block]
alt: 'A diagram contrasting reduction axes on an (N, D) activation matrix: BatchNorm computes mean and variance down each column across all N samples and tracks running stats for eval; LayerNorm computes mean and variance across each row of D features independently per sample; RMSNorm divides each row by its root mean square with no mean subtraction.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        T["Activation tensor X (N, D)"] --> BN["BatchNorm: statistics per column, over N + running stats"]
        T --> LN["LayerNorm: statistics per row, over D"]
        T --> RMS["RMSNorm: divide row by sqrt(mean x^2 + eps)"]
    title: Normalization reduction axes across an (N, D) batch
  alt: 'A diagram contrasting reduction axes on an (N, D) activation matrix: BatchNorm computes mean and variance down each column across all N samples and tracks running stats for eval; LayerNorm computes mean and variance across each row of D features independently per sample; RMSNorm divides each row by its root mean square with no mean subtraction.'
```

![A diagram contrasting reduction axes on an (N, D) activation matrix: BatchNorm computes mean and variance down each column across all N samples and tracks running stats for eval; LayerNorm computes mean and variance across each row of D features independently per sample; RMSNorm divides each row by its root mean square with no mean subtraction.](./assets/diagrams/batch-layer-and-rms-normalization-picture-1.svg)

## Why it works

Choosing the wrong normalization axis can cause failures. With very small batches, BatchNorm's statistics are noisy, and a fully connected layer has a single value per channel at batch size 1. A recurrent network that stores separate BatchNorm statistics for each time step has none for the extra steps of a test sequence longer than its training sequences. LayerNorm uses only the current example or token, so it computes the same way at any batch size and sequence length. [src:d2l-bn] [src:ba-2016] Separately, placing normalization before the sublayer (**pre-norm**) rather than after the residual addition (**post-norm**) keeps an unobstructed identity path for gradients across deep stacks. [src:d2l-transformer-block]

## The rule

Match the normalization layer to the tensor structure (BatchNorm or GroupNorm for fixed-grid CNNs, LayerNorm or RMSNorm for sequence and transformer models) [src:d2l-bn] [src:d2l-transformer-block], omit a preceding bias only when it is constant over the axes being centered (for example, a per-channel `Conv2d` bias is canceled by `BatchNorm2d`'s batch mean subtraction, whereas a per-feature `Linear` bias before `LayerNorm` varies across the centered feature axis and is not fully canceled) [src:d2l-bn], and switch standard BatchNorm (`track_running_stats=True`) to `eval()` before inference so evaluation uses stored running statistics. [src:pytorch-norm] [src:d2l-bn]

## How to do it

1. Inspect which axes hold independent examples (`N`) versus channels or features (`C` or `D`) before picking a normalization layer. [src:d2l-bn]
2. For BatchNorm, initialize `gamma = 1`, `beta = 0`, `running_mean = 0`, and `running_var = 1`, updating running stats only during training steps. [src:d2l-bn]
3. For LayerNorm on `(N, T, D)` sequence tensors, standardize (center and scale) over the trailing feature axis `D`; for RMSNorm, rescale each token over axis `D` by its root mean square without mean centering, independently of other batch items and sequence positions. [src:d2l-bn] [src:d2l-transformer-block]
4. Verify that in `eval()` mode, with running statistics frozen, single-item and batched inference agree within a small numerical tolerance. [src:d2l-bn]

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
  text: On the `(4, 3)` batch, BatchNorm zeroes every column mean (`[0.0, 0.0, 0.0]`), gives row 0 three values that all round to `-1.3416` (before the small `eps`, each entry sits at the same z-score within its column), and moves `running_mean` 10% toward `[4, 16, 1]` to `[0.4, 1.6, 0.1]`. LayerNorm instead normalizes row 0 across its 3 features (`[-0.3922, 1.3728, -0.9806]`), while RMSNorm rescales row 0 without centering (`[0.169, 1.6903, -0.3381]`).
```

## Trace

```quarry-trace
caption: Compare normalization layers by reduction axes and batch dependence
columns:
- Layer
- Normalized axes
- Batch-size sensitive?
rows:
- cells:
  - BatchNorm
  - Batch N (and H, W for 2D)
  - Yes; eval uses running stats when tracking is enabled
  text: 'Running statistics lag: with the default momentum of 0.1, one update moves them only 10% of the way to the batch statistics, so a network trained for a few steps can score badly in `eval()` mode. [src:pytorch-norm]'
- cells:
  - LayerNorm
  - Feature D per sample/token
  - No; identical train and eval
  text: A token gets the same output alone as in a batch of 64 sequences. [src:ba-2016]
- cells:
  - GroupNorm
  - Groups of channels + H, W per sample
  - No; identical train and eval
  text: Divides C channels into G groups per image, serving small-batch object detection and segmentation. [src:d2l-bn]
- cells:
  - RMSNorm
  - Feature D root-mean-square only
  - No; omits mean subtraction and beta
  text: On `(1, 10, -2)` it keeps every sign, while LayerNorm turns the `1` into a negative value.
```

## The trap

Forgetting `model.eval()` on a network with standard BatchNorm (`track_running_stats=True`) causes evaluation predictions for one image to depend on which other images happen to sit in the same test batch, and a fully connected layer cannot normalize a batch of one, because each channel has only one value. [src:d2l-bn] [src:pytorch-norm] Separately, keeping a learnable per-channel bias in a `Conv2d` layer immediately before `BatchNorm2d` wastes parameters because subtracting the per-channel batch mean cancels any constant channel offset (unlike a per-feature `Linear` bias before `LayerNorm`, which varies across features). [src:d2l-bn]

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
  why: With BatchNorm, the output for one token would depend on the other sequences in the training batch and on stored statistics at inference.
  cite: d2l-bn
- id: deep-learning/optimization-regularization-and-normalization/batch-layer-and-rms-normalization/bn-train-eval-mismatch
  q: A trained CNN (with no dropout layers) using default BatchNorm (`track_running_stats=True`) scores 92% accuracy on validation batches of size 64 while accidentally left in `train()` mode, but drops to 12% when switched to `eval()` mode. What should you suspect first?
  a: A mismatch between BatchNorm's stored `running_mean` and `running_var` and the statistics of the validation batches, because `train()` mode uses each batch's own mean and variance and `eval()` mode uses the stored values. Check for badly estimated buffers, and for validation data distributed unlike the training data.
  why: The weights are the same in both modes and there is no dropout, so only the statistics that BatchNorm applies have changed.
  cite: pytorch-norm
```
