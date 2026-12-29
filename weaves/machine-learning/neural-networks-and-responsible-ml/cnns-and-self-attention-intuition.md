---
id: "50ecd633-0e19-5037-b450-dde96143002c"
slug: cnns-and-self-attention-intuition
title: CNNs and self-attention basics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: CNNs and Attention Mechanisms'
    url: https://d2l.ai/
    accessed: "2026-12-09"
    license: CC BY-SA 4.0
  - id: fastai
    publisher: fast.ai
    title: 'Practical Deep Learning for Coders: Computer Vision and Transfer Learning'
    url: https://course.fast.ai/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: google-mlcc
    publisher: Google Developers
    title: 'Google Machine Learning Crash Course: Transformers and Attention'
    url: https://developers.google.com/machine-learning/crash-course
    accessed: "2026-12-09"
    license: CC BY 4.0
---

# CNNs and self-attention basics

## In plain words

Flattening a `224 × 224 × 3` image into a dense MLP layer requires 150,528 inputs per neuron, producing millions of position-specific weights with no built-in spatial bias. **Convolutional Neural Networks (CNNs)** encode two **spatial inductive biases**: **locality** (small `k × k` kernels inspect neighboring pixels) and **weight sharing / translation equivariance** (sliding the same kernel across every spatial position applies identical weights across the image). Output spatial width follows `floor((H + 2 P − K) / S) + 1` for input size `H`, padding `P`, kernel `K`, and stride `S`, while **pooling** or strided convolutions downsample maps to widen the receptive field. [src:d2l] [src:fastai]

For sequences such as text, audio, code, or token patches, fixed local kernels connect distant positions only through many stacked layers. **Scaled dot-product self-attention** (the core operation of **Transformers**) connects *every* token directly to every other token in one matrix operation: project each token embedding into a **Query (`Q`)**, **Key (`K`)**, and **Value (`V`)**, score pairwise relevance via `Q K^T / √d_k`, apply row-wise **softmax** to obtain attention weights summing to 1, and form context vectors `Attention(Q, K, V) = softmax(Q K^T / √d_k) V`. [src:d2l] [src:google-mlcc]

When query and key components are mutually independent with zero mean and unit variance, their dot product has variance `d_k`. Dividing by `√d_k` in standard scaled dot-product attention restores unit variance and reduces the risk of softmax saturation and small gradients (other attention formulations can use different scaling or none). Because self-attention is permutation-equivariant on its own, Transformers inject **positional encodings** to represent token order, and run **multi-head attention** in parallel. [src:d2l]

## Picture

```quarry-visual
caption: Scaled dot-product attention scores Q against K, normalizes via softmax, and mixes V. [src:d2l]
alt: A left-to-right flowchart showing Queries and Keys entering a scaled dot-product scoring box, passing through a Softmax weights box, and combining with Values in a Weighted sum box.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Q[Queries Q] --> S[QK^T / sqrt d]
        K[Keys K] --> S
        S --> W[Softmax wts]
        W --> O[Weighted sum]
        V[Values V] --> O
    title: Scaled dot-product attention
  alt: A left-to-right flowchart showing Queries and Keys entering a scaled dot-product scoring box, passing through a Softmax weights box, and combining with Values in a Weighted sum box.
```

![A left-to-right flowchart showing Queries and Keys entering a scaled dot-product scoring box, passing through a Softmax weights box, and combining with Values in a Weighted sum box.](./assets/diagrams/cnns-and-self-attention-intuition-picture-1.svg)

## Why it works

Architectural inductive bias matches layer structure to data geometry, including trees for tabular rows, CNNs for spatial grids, and attention for long-range sequences. [src:d2l] Writing scaled dot-product attention as a NumPy matrix multiplication shows the exact tensor operations inside Transformer layers. [src:google-mlcc]

## The rule

Use CNNs when local spatial structure and weight sharing match the data, use self-attention when direct all-pairs sequence interactions are needed, divide `Q K^T` by `√d_k` in standard scaled dot-product attention (other attention formulations can use different scaling or none), and consider fine-tuning pretrained backbones on small vision or language datasets. [src:d2l] [src:fastai]

## How to do it

1. Check output dimensions of a 2D convolution using `out = (H + 2 * P - K) // S + 1` before wiring linear heads. [src:d2l]
2. Notice parameter efficiency: a `3 × 3` filter over 3 channels uses only `27` weights across an entire image regardless of resolution. [src:d2l]
3. Implement scaled dot-product attention in 3 lines of NumPy: `scores = Q @ K.T / np.sqrt(d_k)`, `weights = softmax(scores)`, `out = weights @ V`. [src:d2l]
4. Add causal masking (`−∞` above the main diagonal before softmax) when predicting the next token so positions cannot peek ahead. [src:d2l]
5. Fine-tune a pretrained CNN or Transformer backbone whenever your labeled image or text dataset is small. [src:fastai]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/conv2d-and-attention-numpy
  title: Compute a 2D convolution output and scaled dot-product attention in NumPy [src:d2l]
  code: |-
    import numpy as np

    # 3x3 image with 2x2 diagonal filter (stride=1, padding=0 -> 2x2 output)
    img = np.array([[1, 2, 0], [0, 1, 3], [2, 1, 0]])
    ker = np.array([[1, 0], [0, 1]])
    conv_out = [[int(np.sum(img[r:r+2, c:c+2] * ker)) for c in range(2)] for r in range(2)]
    print("2D conv output:", conv_out)

    # Scaled dot-product attention with d_k=4 (sqrt(d_k)=2.0)
    q = np.array([[2.0, 0.0, 0.0, 0.0]])
    K = np.array([[2.0, 0.0, 0.0, 0.0], [0.0, 2.0, 0.0, 0.0]])
    V = np.array([[10.0, 0.0], [0.0, 10.0]])
    scores = (q @ K.T) / np.sqrt(K.shape[1])
    shifted = scores - scores.max(axis=-1, keepdims=True)
    weights = np.exp(shifted) / np.sum(np.exp(shifted), axis=-1, keepdims=True)
    context = weights @ V
    print("Attention weights:", np.round(weights[0], 3).tolist(), "context:", np.round(context[0], 2).tolist())
  stdin: ""
  output: "2D conv output: [[2, 5], [1, 1]]\nAttention weights: [0.881, 0.119] context: [8.81, 1.19]\n"
  text: Sliding the `2 × 2` diagonal kernel across the `3 × 3` input produces a `2 × 2` feature map `[[2, 5], [1, 1]]`. In attention, scaling `[4.0, 0.0]` by `1 / √4 = 0.5` yields logits `[2.0, 0.0]` and softmax weights `[0.881, 0.119]`, pulling context `[8.81, 1.19]` strongly toward the matching key's value. [src:d2l]
```

## Trace

```quarry-trace
caption: Match architectural inductive bias to data modality [src:d2l]
columns:
- Architecture
- Core operation
- Primary strength and cost
rows:
- cells:
  - MLP (Dense)
  - Full matrix multiply
  - General vectors; no built-in spatial or sequence bias
  text: A dense MLP can distinguish input positions through position-specific weights, though it lacks a built-in bias for spatial locality or sequence structure and its parameter count grows quickly on high-resolution images. [src:d2l]
- cells:
  - CNN
  - Shared local k×k kernels
  - Shift equivariance (unit-stride; aligned if strided); `O(N)` for fixed kernel/channels [src:d2l]
  text: Shared local kernels reuse the same `k × k` weights across all spatial positions; unit-stride convolution is translation equivariant where boundary handling preserves shifts (strided layers preserve it only for aligned shifts), with `O(N)` cost for fixed kernel size and channel counts. [src:fastai]
- cells:
  - Self-Attention
  - softmax(Q K^T / √d_k) V
  - Direct all-pairs context; quadratic `O(L²)` in length [src:d2l]
  text: Connects distant tokens in one hop, trading quadratic score-matrix memory for global reach. [src:d2l]
```

## The trap

Omitting the `1 / √d_k` scale factor in standard scaled dot-product attention when `d_k` is large (such as 64 or 128) inflates dot-product magnitudes so softmax concentrates almost 100% weight on a single key, shrinking gradients for other tokens. Also remember that self-attention alone sees a bag of vectors unless positional information is added. [src:d2l]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/conv-weight-sharing
  q: Why does a convolutional layer need far fewer parameters than a dense layer on a `64 × 64` grayscale image?
  a: For a grayscale image, each `k × k` convolutional filter shares `k²` weights across spatial positions, whereas a dense layer on the flattened `64 × 64` image learns 4,096 weights per output neuron (excluding biases).
  why: Weight sharing reuses the same `k × k` kernel across every spatial position, encoding translation equivariance.
  cite: d2l
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/why-scale-sqrt-dk
  q: Why does scaled dot-product attention divide `Q K^T` by `√d_k` before applying softmax?
  a: If query and key components are mutually independent with zero mean and unit variance, their dot product has variance `d_k`. Dividing by `√d_k` restores unit variance and reduces the risk of softmax saturation and small gradients.
  why: Keeping pre-softmax logits at unit variance avoids pushing softmax into extreme regions where gradients shrink.
  cite: d2l
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/attention-complexity
  q: How do pairwise attention compute and score-matrix memory of standard materialized full self-attention scale as sequence length `L` doubles?
  a: With fixed head dimensions, doubling `L` quadruples pairwise attention compute and the memory for an explicitly stored `L × L` score matrix (`O(L²)`), because `Q K^T` computes pairwise similarity between all `L` queries and all `L` keys.
  why: This quadratic scaling is why context length directly drives Transformer memory consumption.
  cite: google-mlcc
```
