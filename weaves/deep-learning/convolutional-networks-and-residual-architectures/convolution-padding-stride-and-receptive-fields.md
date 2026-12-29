---
id: a4922d93-b572-5454-8de4-b6d9c4d62b8c
slug: convolution-padding-stride-and-receptive-fields
title: Convolution, padding, stride, and receptive fields
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/convolutional-networks-and-residual-architectures/convolution-padding-stride-and-receptive-fields
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-conv
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Convolutions, Padding, Stride, and Multiple Channels'
    url: https://d2l.ai/chapter_convolutional-neural-networks/channels.html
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

# Convolution, padding, stride, and receptive fields

## In plain words

Flattening a `224 x 224 x 3` RGB image into a dense vector creates `150,528` input entries; connecting that to `1,000` hidden units requires over `150` million weights in a single affine layer and discards 2D neighborhood structure. A **2D convolutional layer** slides a small weight tensor (a **kernel**) across height `H` and width `W`, sharing the exact same weights at every spatial coordinate. Weight sharing enforces **translation equivariance** (shifting a pattern in the image shifts its activation in the output feature map) and focuses each unit on local patches. [src:goodfellow-cnn] [src:d2l-conv]

Deep learning libraries implement **cross-correlation** (sliding the unflipped kernel across patches) on 4D tensors shaped `(N, C_in, H, W)` with kernel shape `(C_out, C_in, K_h, K_w)`. Each of the `C_out` output channels sums the elementwise products across all `C_in` input channels within the `K_h x K_w` window plus one scalar bias per output channel. [src:d2l-conv] [src:pytorch-conv]

Three integer hyperparameters govern output spatial geometry: **padding (`P`)** appends border pixels (usually zeros) so boundary pixels participate fully, **stride (`S`)** steps the window by `S` pixels to downsample, and **dilation (`D`)** spaces kernel taps apart to widen coverage without adding parameters. For kernel size `K`, the output height is `floor((H + 2*P - D*(K - 1) - 1) / S) + 1` (which simplifies to `floor((H + 2*P - K) / S) + 1` when `D = 1`). Stacking layers grows the **receptive field** linearly with depth (two `3x3` stride-1 layers cover a `5x5` patch using `18` weights per channel pair instead of `25` in one `5x5` kernel). [src:cs231n-cnn] [src:pytorch-conv]

## Picture

```quarry-visual
caption: A multi-channel kernel of shape (C_out, C_in, K, K) slides across the padded tensor of shape (N, C_in, H + 2P, W + 2P) (from input shape (N, C_in, H, W)) with stride S to produce (N, C_out, H_out, W_out). [src:d2l-conv] [src:cs231n-cnn]
alt: A left-to-right flowchart showing an input tensor passing through a zero-padding step, entering a sliding multi-channel kernel with stride, and producing an output feature map tensor.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        IN["Input (N, C_in, H, W)"] --> PAD["Zero pad P"]
        PAD --> CONV["Slide kernel (C_out, C_in, K, K) stride S"]
        CONV --> OUT["Output (N, C_out, H_out, W_out)"]
    title: Multi-channel 2D convolution tensor pipeline
  alt: A left-to-right flowchart showing an input tensor passing through a zero-padding step, entering a sliding multi-channel kernel with stride, and producing an output feature map tensor.
```

![A left-to-right flowchart showing an input tensor passing through a zero-padding step, entering a sliding multi-channel kernel with stride, and producing an output feature map tensor.](./assets/diagrams/convolution-padding-stride-and-receptive-fields-picture-1.svg)

## Why it works

An exact spatial shape mismatch (off by 1 pixel when padding or stride is chosen carelessly) causes downstream concatenation, residual addition, or decoder upsampling layers to fail with shape errors or misaligned coordinates. [src:cs231n-cnn] Separating kernel weight count (`C_out * C_in * K_h * K_w`, with biases counted separately) from per-image spatial MACs (`kernel_weights * H_out * W_out`) shows why early high-resolution layers dominate FLOPs while late high-channel layers dominate parameter storage. [src:d2l-conv]

## The rule

Compute `H_out = floor((H + 2*P - D*(K - 1) - 1) / S) + 1` before writing each convolutional stage, use `P = D * (K - 1) // 2` for odd `K` and `S = 1` to preserve spatial dimensions (`P = (K - 1) // 2` is the `D = 1` case), and compute per-image spatial MACs from kernel weights alone (`C_out * C_in * K_h * K_w * H_out * W_out`), counting bias parameters (`+ C_out`) separately. [src:pytorch-conv] [src:cs231n-cnn]

## How to do it

1. Confirm the tensor layout (`NCHW` in PyTorch vs `NHWC` in some mobile or TPU runtimes) before computing output shapes. [src:pytorch-conv]
2. Pick odd kernel sizes (typically `3x3`) with `padding = D * (K - 1) // 2` to keep height and width constant at `stride = 1` (`padding = (K - 1) // 2` when `D = 1`). [src:cs231n-cnn] [src:pytorch-conv]
3. Set `stride = 2` (with `padding = 1` for `3x3`, `D = 1`) to downsample between network stages (halving height and width cleanly for even `H` and `W`, or mapping odd `H` to `(H + 1) // 2`). [src:d2l-conv]
4. Verify parameter count `C_out * C_in * K_h * K_w` (+ `C_out` if bias is enabled), MAC count `C_out * C_in * K_h * K_w * H_out * W_out`, and output spatial dimensions on a dummy tensor before training. [src:d2l-conv]

## Worked example

```quarry-example
- id: deep-learning/convolutional-networks-and-residual-architectures/convolution-padding-stride-and-receptive-fields/conv2d-shape-and-params
  title: Run multi-channel 2D cross-correlation at valid and strided-padded settings
  code: |-
    import numpy as np

    def conv2d(x, kernel, stride=1, padding=0):
        c_in, h, w = x.shape
        c_out, _, kh, kw = kernel.shape
        x_pad = np.pad(x, ((0, 0), (padding, padding), (padding, padding)))
        out_h = (h + 2 * padding - kh) // stride + 1
        out_w = (w + 2 * padding - kw) // stride + 1
        out = np.zeros((c_out, out_h, out_w))
        for oc in range(c_out):
            for i in range(out_h):
                for j in range(out_w):
                    patch = x_pad[:, i * stride : i * stride + kh, j * stride : j * stride + kw]
                    out[oc, i, j] = np.sum(patch * kernel[oc])
        return out

    x = np.arange(1, 51, dtype=float).reshape(2, 5, 5)
    k = np.zeros((2, 2, 3, 3))
    k[0, 0, 1, 1] = 1
    k[0, 1, 1, 1] = -0.5
    k[1, :, :, :] = 1 / 18

    y_valid = conv2d(x, k, stride=1, padding=0)
    y_down = conv2d(x, k, stride=2, padding=1)

    conv_params = k.size
    conv_macs = k.size * y_valid.shape[1] * y_valid.shape[2]
    dense_params = x.size * y_valid.size
    print("valid shape:", y_valid.shape, "downsampled shape:", y_down.shape)
    print("conv params, MACs vs dense params:", conv_params, conv_macs, "vs", dense_params)
    print("valid ch0 center:", f"{y_valid[0, 1, 1]:.2f}")
    print("down ch1 row 0:", np.round(y_down[1, 0], 2).tolist())
  stdin: ""
  output: |
    valid shape: (2, 3, 3) downsampled shape: (2, 3, 3)
    conv params, MACs vs dense params: 36 324 vs 900
    valid ch0 center: -6.00
    down ch1 row 0: [7.33, 12.0, 8.67]
  text: On a `(2, 5, 5)` input with a `(2, 2, 3, 3)` kernel, `stride=1, padding=0` gives `(2, 3, 3)` and `stride=2, padding=1` also gives `floor((5 + 2 - 3) / 2) + 1 = 3` (`(2, 3, 3)`), using `36` shared kernel weights and `324` MACs (`36 * 3 * 3`) per setting compared to `900` weights for an equivalent dense layer mapping `50` inputs to `18` outputs. [src:d2l-conv] [src:cs231n-cnn]
```

## Trace

```quarry-trace
caption: Trace output spatial size on a 32x32 input across common kernel, padding, stride, and dilation settings [src:pytorch-conv] [src:cs231n-cnn]
columns:
- Config (K, P, S, D)
- Formula
- Output H_out x W_out
rows:
- cells:
  - K=3, P=0, S=1, D=1
  - (32 + 0 - 3)/1 + 1
  - "30 x 30 (valid conv)"
  text: Border shrinks by K - 1 = 2 pixels on each axis when no padding is added. [src:cs231n-cnn]
- cells:
  - K=3, P=1, S=1, D=1
  - (32 + 2 - 3)/1 + 1
  - "32 x 32 (same size)"
  text: Standard building block that keeps spatial dimensions unchanged across depth. [src:d2l-conv]
- cells:
  - K=3, P=1, S=2, D=1
  - floor((32 + 2 - 3)/2) + 1
  - "16 x 16 (2x downsample)"
  text: Halves height and width cleanly for even input sizes while cutting spatial compute 4x. [src:cs231n-cnn]
- cells:
  - K=3, P=2, S=1, D=2
  - (32 + 4 - 2*2 - 1)/1 + 1
  - "32 x 32 (effective 5x5 RF)"
  text: Dilation 2 expands the single-layer span to 5x5 with only 9 weights per channel pair. [src:pytorch-conv]
```

## The trap

Assuming that a `3x3` convolution has only `9` weights ignores the input and output channel dimensions: a `3x3` conv from `256` channels to `512` channels actually allocates `512 * 256 * 3 * 3 = 1,179,648` weights. Separately, stacking many `stride = 2` convolutions without padding on odd spatial dimensions drops the rightmost and bottommost edge pixels asymmetrically. [src:cs231n-cnn] [src:pytorch-conv]

## Quick checks

```quarry-quick
- id: deep-learning/convolutional-networks-and-residual-architectures/convolution-padding-stride-and-receptive-fields/output-shape-calc
  q: A `(1, 64, 28, 28)` feature map passes through a `Conv2d` with `C_out = 128`, `K = 5`, `P = 2`, `S = 2`, `D = 1`. What is the output tensor shape?
  a: '`(1, 128, 14, 14)`, because `floor((28 + 2*2 - 5) / 2) + 1 = floor(27 / 2) + 1 = 13 + 1 = 14`.'
  why: Integer floor division handles the odd numerator `27`, producing a clean 2x spatial downsampling to `14 x 14`.
  cite: pytorch-conv
- id: deep-learning/convolutional-networks-and-residual-architectures/convolution-padding-stride-and-receptive-fields/conv-param-count
  q: How many trainable parameters (weights plus biases) are in an ungrouped (`groups=1`) 2D convolutional layer with `C_in = 32`, `C_out = 64`, `K = 3`, and `bias=True`?
  a: '`64 * 32 * 3 * 3 + 64 = 18,432 + 64 = 18,496` trainable parameters.'
  why: Each of the 64 output channels owns a `32 x 3 x 3` kernel tensor plus one scalar bias, independent of spatial height `H` and width `W`.
  cite: d2l-conv
- id: deep-learning/convolutional-networks-and-residual-architectures/convolution-padding-stride-and-receptive-fields/stacked-receptive-field
  q: What is the receptive field of two consecutive ungrouped `3x3` stride-1 convolutions with dilation 1, and how does their weight count compare to one `5x5` layer with the same channel count `C`?
  a: The receptive field is `5x5`, using `2 * (9 * C^2) = 18 * C^2` weights versus `25 * C^2` weights for one `5x5` layer (28% fewer weights; with biases, `18 * C^2 + 2*C` vs `25 * C^2 + C`).
  why: Each pixel in layer 2 reads a `3x3` window of layer 1 cells, whose outer edges span `3 + (3 - 1) = 5` input pixels.
  cite: cs231n-cnn
```
