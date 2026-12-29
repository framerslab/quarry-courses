---
id: b768be66-f1a3-5eb5-8110-b75f5ae2aa1f
slug: pooling-modern-cnn-blocks-and-efficiency
title: Pooling, modern CNN blocks, and efficiency
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/convolutional-networks-and-residual-architectures/pooling-modern-cnn-blocks-and-efficiency
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-pool
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Pooling and Network in Network (NiN)'
    url: https://d2l.ai/chapter_convolutional-neural-networks/pooling.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
  - id: goodfellow-cnn
    publisher: MIT Press
    title: 'Deep Learning (Chapter 9: Convolutional Networks)'
    url: https://www.deeplearningbook.org/contents/convnets.html
    accessed: "2026-12-10"
    license: All rights reserved (free online HTML edition)
  - id: cs231n-cnn
    publisher: Stanford University
    title: 'CS231n Course Notes: Convolutional Neural Networks for Visual Recognition'
    url: https://cs231n.github.io/convolutional-networks/
    accessed: "2026-12-10"
    license: MIT
  - id: pytorch-conv
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Convolution and Pooling Layers'
    url: https://pytorch.org/docs/stable/nn.html#convolution-layers
    accessed: "2026-12-10"
    license: BSD-3-Clause
---

# Pooling, modern CNN blocks, and efficiency

## In plain words

Spatial **pooling** aggregates local `K x K` windows independently inside each channel with zero learnable weights: **max pooling** outputs the largest activation in each window (emphasizing the strongest local detector response) while **average pooling** computes the arithmetic mean. At the end of a convolutional backbone, **global average pooling (GAP)** averages each channel across its entire remaining `H x W` map, collapsing `(N, C, H, W)` to `(N, C)` so a small `C -> K` linear classifier replaces millions of flattened fully connected weights. [src:d2l-pool] [src:goodfellow-cnn]

A **`1x1` pointwise convolution** applies the same `C_in -> C_out` affine projection at every `(h, w)` pixel independently without mixing neighboring spatial locations. Architectures use `1x1` layers as channel **bottlenecks** to compress `C_in` before an expensive `3x3` spatial filter and expand channels back afterward. [src:d2l-pool] [src:cs231n-cnn]

To reduce multiply-accumulate operations (MACs) and parameter counts further, a **depthwise separable convolution** splits a standard `K x K` multi-channel convolution into two stages: a **depthwise convolution** (`groups = C_in`) that applies one `K x K` spatial filter per channel (`C_in * K^2` weights) followed by a `1x1` pointwise convolution (`C_out * C_in` weights) that mixes channels. The parameter and MAC ratio relative to a standard convolution is `(1 / C_out) + (1 / K^2)`, which approaches `1 / 9` for `3x3` kernels at large `C_out`, trading some cross-channel spatial coupling for much lower arithmetic cost. [src:pytorch-conv] [src:d2l-pool]

## Picture

```quarry-visual
caption: Depthwise separable blocks split spatial filtering (per channel) from channel mixing (1x1 pointwise) before GAP collapses spatial axes. [src:d2l-pool] [src:pytorch-conv]
alt: A left-to-right flowchart showing an input feature map entering a depthwise convolution stage, passing into a pointwise convolution stage that changes channel count, and ending at global average pooling into a channel vector.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X["Input (C_in, H, W)"] --> DW["3x3 Depthwise (groups=C_in)"]
        DW --> PW["1x1 Pointwise (C_in -> C_out)"]
        PW --> GAP["Global Avg Pool -> (C_out,)"]
    title: Depthwise separable block and global average pooling
  alt: A left-to-right flowchart showing an input feature map entering a depthwise convolution stage, passing into a pointwise convolution stage that changes channel count, and ending at global average pooling into a channel vector.
```

![A left-to-right flowchart showing an input feature map entering a depthwise convolution stage, passing into a pointwise convolution stage that changes channel count, and ending at global average pooling into a channel vector.](./assets/diagrams/pooling-modern-cnn-blocks-and-efficiency-picture-1.svg)

## Why it works

Early CNNs such as VGG-16 placed over 85% of their total parameters inside flattened fully connected layers at the classification head, which also locked the network to one fixed input resolution. [src:d2l-pool] Replacing flattened heads with GAP decouples the backbone from fixed input height and width, while factorized convolutions lower arithmetic cost on edge and mobile budgets, at the tradeoff of extra memory-bandwidth reads between the depthwise and pointwise stages on wide GPUs. [src:pytorch-conv]

## The rule

Use global average pooling instead of large flattened dense heads unless exact spatial coordinates must be preserved, use a `1x1` convolution with `stride = 1` and `padding = 0` to adjust channel depth without altering `(H, W)`, and weigh MAC savings from depthwise separable convolutions against memory-bandwidth overhead on the target hardware. [src:d2l-pool] [src:pytorch-conv]

## How to do it

1. Compute the standard convolution cost `C_out * C_in * K^2` parameters and multiply by `H_out * W_out` for total MACs. [src:d2l-pool]
2. When building a depthwise separable block, set `groups = C_in` on the `K x K` spatial conv followed immediately by a `1x1` conv (`groups = 1`) mapping `C_in -> C_out`. [src:pytorch-conv]
3. At the classifier head, apply `mean(axis=(2, 3))` (global average pooling) to convert `(N, C_out, H_out, W_out)` into `(N, C_out)` before the final `Linear(C_out, num_classes)`. [src:d2l-pool]
4. Profile real latency alongside theoretical MACs because depthwise layers have low arithmetic intensity (few FLOPs per byte read from memory). [src:pytorch-conv]

## Worked example

```quarry-example
- id: deep-learning/convolutional-networks-and-residual-architectures/pooling-modern-cnn-blocks-and-efficiency/depthwise-separable-vs-standard
  title: Compare standard 3x3 vs depthwise separable parameter and MAC counts with GAP
  code: |-
    import numpy as np

    c_in, c_out, h, w, k = 8, 16, 6, 6, 3
    out_h, out_w = h - k + 1, w - k + 1

    std_params = c_out * c_in * k * k
    std_macs = std_params * out_h * out_w

    dw_params = c_in * k * k
    pw_params = c_out * c_in * 1 * 1
    sep_params = dw_params + pw_params
    sep_macs = (dw_params + pw_params) * out_h * out_w

    rng = np.random.default_rng(3)
    feat = rng.normal(0, 1, size=(c_out, out_h, out_w))
    gap = feat.mean(axis=(1, 2))

    print(f"Standard 3x3: params={std_params}, MACs={std_macs}")
    print(f"Depthwise-sep: params={sep_params} ({dw_params}+{pw_params}), MACs={sep_macs}")
    print(f"Param ratio (sep/std): {sep_params / std_params:.3f}")
    print("GAP shape:", gap.shape, "first 4:", np.round(gap[:4], 3).tolist())
  stdin: ""
  output: |
    Standard 3x3: params=1152, MACs=18432
    Depthwise-sep: params=200 (72+128), MACs=3200
    Param ratio (sep/std): 0.174
    GAP shape: (16,) first 4: [-0.228, 0.263, -0.039, -0.158]
  text: Mapping `8 -> 16` channels on a `6x6` grid (`4x4` valid output), a standard `3x3` conv uses `1,152` parameters and `18,432` MACs, whereas a depthwise separable block uses `72 + 128 = 200` parameters and `3,200` MACs (`0.174x`, matching `1/16 + 1/9 = 0.1736`), and GAP reduces `(16, 4, 4)` cleanly to a `(16,)` feature vector. [src:d2l-pool] [src:pytorch-conv]
```

## Trace

```quarry-trace
caption: Compare CNN spatial and channel primitives by weights, spatial span, and role [src:d2l-pool] [src:pytorch-conv]
columns:
- Primitive
- Parameters (no bias)
- What it mixes
rows:
- cells:
  - Max / Avg Pool
  - "0"
  - Local KxK pixels within each channel separately
  text: Can downsample feature maps depending on window size, stride, and padding; in backward pass, max pooling routes each output gradient to a maximizing input selected by the implementation when maxima tie. [src:d2l-pool]
- cells:
  - Global Avg Pool
  - "0"
  - All H*W spatial cells per channel into one scalar
  text: Produces a fixed C-length vector regardless of input resolution and can replace a large flattened fully connected head. [src:d2l-pool]
- cells:
  - "1x1 Pointwise Conv"
  - C_out * C_in
  - All input channels at each single pixel independently
  text: Compresses or expands channel width cleanly inside bottleneck and separable blocks. [src:d2l-pool]
- cells:
  - Depthwise Conv
  - C_in * m * K * K (m = depthwise multiplier, 1 by default)
  - Local KxK neighborhood inside each channel independently
  text: Performs spatial filtering with m filters per input channel without cross-channel interaction; paired with 1x1 conv for full mixing. [src:pytorch-conv]
```

## The trap

Applying global average pooling on a task that depends on exact object location (such as keypoint coordinates or dense segmentation) discards spatial coordinates completely. Separately, assuming a 5x drop in MACs from depthwise separable convolutions yields a 5x wall-clock speedup on a datacenter GPU ignores memory bandwidth limits, because depthwise layers perform far fewer arithmetic operations per memory fetch than dense `3x3` or `1x1` convolutions. [src:d2l-pool] [src:pytorch-conv]

## Quick checks

```quarry-quick
- id: deep-learning/convolutional-networks-and-residual-architectures/pooling-modern-cnn-blocks-and-efficiency/gap-parameter-reduction
  q: A backbone outputs a `(N, 512, 7, 7)` feature map for a 10-class classifier. Compare the classifier-layer weight count when flattening directly into a linear layer versus using global average pooling first.
  a: Flattening needs `512 * 7 * 7 * 10 = 250,880` weights (and locks inputs to one size), whereas GAP + Linear needs `512 * 10 = 5,120` weights (49x fewer) and accepts variable image sizes.
  why: GAP averages away the `7 * 7 = 49` spatial positions per channel before the linear projection.
  cite: d2l-pool
- id: deep-learning/convolutional-networks-and-residual-architectures/pooling-modern-cnn-blocks-and-efficiency/separable-ratio
  q: For `C_in = 64`, `C_out = 128`, and `K = 3`, approximately what fraction of standard `3x3` parameters does a depthwise separable block use?
  a: '`(1 / 128) + (1 / 9) ~= 0.119`, or roughly 12% (`576 + 8,192 = 8,768` vs `73,728` parameters).'
  why: Factoring `(C_in * K^2 + C_in * C_out) / (C_in * C_out * K^2)` simplifies directly to `1 / C_out + 1 / K^2`.
  cite: pytorch-conv
- id: deep-learning/convolutional-networks-and-residual-architectures/pooling-modern-cnn-blocks-and-efficiency/max-pool-backward
  q: During backpropagation through a `2x2` max pooling window that has a unique maximum entry, which of the four input pixels receives the upstream gradient?
  a: Only the single pixel that attained the unique maximum value in the forward pass receives the upstream gradient; the other three pixels receive 0.
  why: Small changes to non-maximal entries do not change `max(...)`, so their local partial derivatives are 0.
  cite: goodfellow-cnn
```
