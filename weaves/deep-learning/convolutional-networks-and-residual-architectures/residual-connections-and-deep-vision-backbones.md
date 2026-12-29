---
id: e364d0ac-f596-5e80-957b-2df4d5821c73
slug: residual-connections-and-deep-vision-backbones
title: Residual connections and deep vision backbones
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/convolutional-networks-and-residual-architectures/residual-connections-and-deep-vision-backbones
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-resnet
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Residual Networks (ResNet) and ResNeXt'
    url: https://d2l.ai/chapter_convolutional-modern/resnet.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0 / Apache-2.0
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

# Residual connections and deep vision backbones

## In plain words

Stacking plain convolutional layers deeply empirically encounters the **degradation problem**: training error itself rises on deeper plain networks even though a deeper network contains the shallower network as a special case (extra layers acting as identity maps). Unlike overfitting (where training error falls while validation error rises), degradation raises training error alongside validation error, showing an optimization difficulty because standard nonlinear layers find it numerically hard to approximate an exact identity mapping `H(x) = x`. [src:d2l-resnet] [src:cs231n-cnn]

A **residual block** reformulates the target mapping as `y = F(x) + x`, where `F(x)` is a stack of two or three conv-norm-activation layers (the **residual branch**) and `+ x` is an additive **identity shortcut** (**residual connection**). Pushing the residual weights toward zero immediately recovers the exact identity map `y = x`, so added depth only needs to learn refinements `F(x) = H(x) - x`. [src:d2l-resnet]

During backpropagation, differentiating `y = x + F(x)` gives `dL/dx = dL/dy * (I + dF/dx)`. The additive identity term `I` creates a direct **gradient highway** from the loss back to early layers even when `dF/dx` is small, avoiding pure multiplicative attenuation across dozens or hundreds of blocks. When a stage changes channel count or downsamples by stride 2, the shortcut must align shapes before addition, commonly via a **`1x1` projection shortcut** `P(x) = W_s x` (yielding `y = F(x) + P(x)`), or alternatively via pooling and zero-padding along channels. Deeper backbones such as ResNet-50 use a **bottleneck block** (`1x1` shrink -> `3x3` spatial -> `1x1` expand), while modern ConvNeXt designs pair residual skips with larger depthwise kernels, LayerNorm, and inverted channel bottlenecks. [src:d2l-resnet] [src:pytorch-conv]

## Picture

```quarry-visual
caption: Adding x (or a projection P(x) when shape changes) directly across F(x) gives backward Jacobian I + dF/dx for an identity shortcut and dP/dx + dF/dx for a projection shortcut P. [src:d2l-resnet]
alt: 'A left-to-right flowchart of a residual block where input x splits into two parallel branches: a residual branch of convolution, normalization, and activation layers producing F(x), and a parallel skip branch (identity or projection shortcut P) rejoining at an elementwise addition node to yield y = F(x) + x for the identity shortcut or y = F(x) + P(x) for a projection shortcut P.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X[Input x] --> F1[Conv -> Norm -> Act]
        F1 --> F2[Conv -> Norm]
        F2 --> ADD((+))
        X -- "Identity x or proj P(x)" --> ADD
        ADD --> Y["y = F(x) + x or F(x) + P(x)"]
    title: Residual block with identity or projection shortcut
  alt: 'A left-to-right flowchart of a residual block where input x splits into two parallel branches: a residual branch of convolution, normalization, and activation layers producing F(x), and a parallel skip branch (identity or projection shortcut P) rejoining at an elementwise addition node to yield y = F(x) + x for the identity shortcut or y = F(x) + P(x) for a projection shortcut P.'
```

![A left-to-right flowchart of a residual block where input x splits into two parallel branches: a residual branch of convolution, normalization, and activation layers producing F(x), and a parallel skip branch (identity or projection shortcut P) rejoining at an elementwise addition node to yield y = F(x) + x for the identity shortcut or y = F(x) + P(x) for a projection shortcut P.](./assets/diagrams/residual-connections-and-deep-vision-backbones-picture-1.svg)

## Why it works

In a plain `L`-block stack, the chain rule multiplies `L` Jacobians sequentially (`prod_i J_i`), so average singular values below 1 attenuate early-layer gradients exponentially toward zero. Expanding `prod_i (I + dF_i/dx)` instead sums gradients over `2^L` paths of every length from 0 to `L`, including the unattenuated direct term `dL/dy` itself. [src:d2l-resnet] [src:cs231n-cnn]

## The rule

Keep the skip branch as a parameter-free identity whenever input and output shapes match, use a `1x1` projection shortcut with `stride = 1` when only channel count changes and a matching downsampling stride when spatial dimensions shrink, and note that initializing the final normalization scale `gamma` of each residual branch near 0 with additive bias `beta = 0` makes the pre-activation residual sum close to the shortcut map when normalized activations are bounded (that shortcut map is the identity only for an identity shortcut). [src:d2l-resnet] [src:pytorch-conv]

## How to do it

1. Check whether `F(x)` preserves `(C, H, W)`; if so, add `x` directly (`y = x + F(x)`). [src:d2l-resnet]
2. When only channels change (`C_out != C_in`, same `H` and `W`), route `x` through a `stride = 1` `1x1` projection; when downsampling spatially (`stride = 2`), use a `stride = 2` `1x1` projection (or `AvgPool2d(2)` followed by a `stride = 1` `1x1` conv) before addition. [src:d2l-resnet]
3. For deep backbones (`>= 50` layers), switch basic `3x3 -> 3x3` blocks to bottleneck `1x1 -> 3x3 -> 1x1` blocks to reduce intermediate spatial compute at wide channel counts. [src:d2l-resnet]
4. Log gradient norms at the first and last residual stages on step 1 to verify gradients stay within a consistent order of magnitude across depth. [src:cs231n-cnn]

## Worked example

```quarry-example
- id: deep-learning/convolutional-networks-and-residual-architectures/residual-connections-and-deep-vision-backbones/plain-vs-residual-gradient-highway
  title: Contrast input-layer gradient norm across 12 plain vs 12 residual blocks
  code: |-
    import numpy as np

    def trace_gradients(use_residual, blocks=12, width=16):
        rng = np.random.default_rng(19)
        weights = [rng.normal(0, 0.15, size=(width, width)) for _ in range(blocks)]
        x = rng.normal(0, 1, size=(4, width))
        acts = [x]
        h = x
        for W in weights:
            f = np.tanh(h @ W)
            h = h + f if use_residual else f
            acts.append(h)

        grad = np.ones_like(h) / np.sqrt(h.size)
        top_norm = float(np.linalg.norm(grad))
        for W, h_in in zip(reversed(weights), reversed(acts[:-1])):
            pre = h_in @ W
            dtanh = 1 - np.tanh(pre) ** 2
            df_dh = (grad * dtanh) @ W.T
            grad = grad + df_dh if use_residual else df_dh
        bot_norm = float(np.linalg.norm(grad))
        return top_norm, bot_norm, bot_norm / top_norm

    for label, flag in (("Plain 12-block", False), ("Residual 12-block", True)):
        top, bot, ratio = trace_gradients(flag)
        print(f"{label:18s} | top={top:.3f} | input_grad={bot:.3e} | ratio={ratio:.3e}")
  stdin: ""
  output: |
    Plain 12-block     | top=1.000 | input_grad=1.141e-03 | ratio=1.141e-03
    Residual 12-block  | top=1.000 | input_grad=2.407e+00 | ratio=2.407e+00
  text: Using identical seeded weights (`std = 0.15`), backpropagating a unit-norm top gradient through 12 plain `tanh(h @ W)` blocks attenuates the input gradient norm by nearly 900x (`1.141e-03`), whereas adding the residual shortcut `h + tanh(h @ W)` preserves a unit-order input gradient (`2.407e+00`) via the `grad + df_dh` path. [src:d2l-resnet] [src:cs231n-cnn]
```

## Trace

```quarry-trace
caption: Compare classic and modern convolutional vision backbone designs [src:d2l-resnet] [src:cs231n-cnn]
columns:
- Backbone family
- Core block
- Key structural idea
rows:
- cells:
  - VGG
  - Stacked 3x3 conv + 2x2 pool
  - Uniform small kernels replacing large 7x7/11x11 layers; no skips.
  text: Standard VGG variants reach 19 weight layers and allocate most parameters to large dense classification heads. [src:cs231n-cnn]
- cells:
  - ResNet (Basic / Bottleneck)
  - Conv-BN-ReLU + identity skip
  - Additive y = F(x) + x highway; 1x1-3x3-1x1 bottleneck for deep nets.
  text: Trains stably to 50-152+ layers with GAP head and projection shortcuts at stage boundaries. [src:d2l-resnet]
- cells:
  - DenseNet
  - Channel concatenation of all prior layers
  - Reuses earlier feature maps explicitly along channel axis instead of summing.
  text: Strong feature reuse with compact weights, trading higher activation memory for concatenation. [src:d2l-resnet]
- cells:
  - ConvNeXt
  - "7x7 depthwise + LayerNorm + inverted 1x1 MLP + skip"
  - Modernized residual CNN adopting transformer macro-design choices.
  text: Pairs large depthwise receptive fields and GELU with pure convolutional structure. [src:d2l-resnet]
```

## The trap

Putting a ReLU or non-invertible squashing function directly onto the identity skip path itself (rather than inside the residual branch) blocks negative values from flowing unobstructed through the shortcut, weakening the gradient highway in very deep networks. Another common bug is using a stride-2 `1x1` projection shortcut on odd-sized feature maps without verifying that the main branch and shortcut produce the exact same `(H_out, W_out)` before elementwise addition. [src:d2l-resnet]

## Quick checks

```quarry-quick
- id: deep-learning/convolutional-networks-and-residual-architectures/residual-connections-and-deep-vision-backbones/degradation-vs-overfitting
  q: A 56-layer plain CNN has higher training error AND higher validation error than a 20-layer plain CNN on the same dataset. Is this overfitting?
  a: No; overfitting lowers training error while raising validation error. Higher training error on a deeper plain network is the optimization degradation problem addressed by residual connections.
  why: Because the 56-layer model strictly includes the 20-layer function class, higher training error proves the optimizer failed to fit the training set.
  cite: d2l-resnet
- id: deep-learning/convolutional-networks-and-residual-architectures/residual-connections-and-deep-vision-backbones/residual-gradient-term
  q: If `y = x + F(x)` and every weight inside `F` is near zero so `dF/dx ~= 0`, what is `dL/dx` in terms of `dL/dy`?
  a: '`dL/dx ~= dL/dy`, because `dL/dx = dL/dy * (I + dF/dx)` reduces to `dL/dy * I`.'
  why: The additive identity shortcut passes the upstream gradient back cleanly without multiplying it by zero.
  cite: d2l-resnet
- id: deep-learning/convolutional-networks-and-residual-architectures/residual-connections-and-deep-vision-backbones/projection-shortcut-when
  q: When can a residual block not use a direct `y = F(x) + x` identity shortcut, and how does a `1x1` projection shortcut align shapes?
  a: A direct identity sum requires compatible channel counts and spatial dimensions; whenever `F(x)` changes channels or downsamples `(H, W)`, the skip path must align shapes, commonly with a strided `1x1` projection `P(x)` (or alternatively with pooling and channel zero-padding).
  why: Elementwise addition requires matching tensor shapes; a learned `1x1` projection with matching `C_out` and `stride` is one standard way to align both channels and resolution.
  cite: d2l-resnet
```
