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
    title: 'Dive into Deep Learning, section 6.1: From Fully Connected Layers to Convolutions'
    url: https://d2l.ai/chapter_convolutional-neural-networks/why-conv.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-padding
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 6.3: Padding, Stride, and Dilation'
    url: https://d2l.ai/chapter_convolutional-neural-networks/padding-and-strides.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-scoring
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.2: Attention Scoring and Masking'
    url: https://d2l.ai/chapter_attention/attention-scoring.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-multihead
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.3: Self-Attention and Multiple Heads'
    url: https://d2l.ai/chapter_attention/multihead-attention.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-positional
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.4: Positional Information'
    url: https://d2l.ai/chapter_attention/positional-information.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-fine-tuning
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 20.2: Fine-Tuning'
    url: https://d2l.ai/chapter_computer-vision/fine-tuning.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: cs231n-convnets
    publisher: Stanford University
    title: 'CS231n Deep Learning for Computer Vision: Convolutional Neural Networks'
    url: https://cs231n.github.io/convolutional-networks/
    accessed: "2026-12-23"
    license: All rights reserved
  - id: alexnet
    publisher: NeurIPS
    title: ImageNet Classification with Deep Convolutional Neural Networks
    url: https://papers.nips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Overall Architecture
  - id: zhang-shift
    publisher: ICML / arXiv
    title: Making Convolutional Networks Shift-Invariant Again
    url: https://arxiv.org/pdf/1904.11486
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: grinsztajn-trees
    publisher: NeurIPS / arXiv
    title: Why do tree-based models still outperform deep learning on tabular data?
    url: https://arxiv.org/html/2207.08815
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: vaswani-2017
    publisher: NeurIPS / arXiv
    title: Attention Is All You Need
    url: https://arxiv.org/pdf/1706.03762
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: hf-fine-tuning
    publisher: Hugging Face
    title: 'Transformers Documentation: Fine-tuning'
    url: https://huggingface.co/docs/transformers/training
    accessed: "2026-12-24"
    license: Apache-2.0
---

# CNNs and self-attention basics

## In plain words

Flattening a `224 × 224 × 3` image into a dense MLP layer requires 150,528 weights per neuron, so 100 neurons already need over 15 million position-specific weights, with no built-in spatial bias. [src:alexnet] [src:cs231n-convnets] [src:d2l] **Convolutional Neural Networks (CNNs)** encode two **spatial inductive biases**: **locality** (small `k × k` kernels inspect neighboring pixels) and **weight sharing / translation equivariance** (sliding the same kernel across every spatial position applies identical weights across the image). [src:d2l] Output spatial width follows `floor((H + 2 P − K) / S) + 1` for input size `H`, padding `P`, kernel `K`, and stride `S`, while **pooling** or strided convolutions downsample maps to widen the receptive field. [src:d2l-padding] [src:cs231n-convnets]

For sequences such as text, audio, code, or token patches, fixed local kernels connect distant positions only through many stacked layers. [src:d2l-multihead] **Scaled dot-product self-attention** (the core operation of **Transformers**) connects *every* token directly to every other token in one matrix operation: project each token embedding into a **Query (`Q`)**, **Key (`K`)**, and **Value (`V`)**, score pairwise relevance via `Q K^T / √d_k`, apply row-wise **softmax** to obtain attention weights summing to 1, and form context vectors `Attention(Q, K, V) = softmax(Q K^T / √d_k) V`. [src:d2l-multihead] [src:d2l-scoring]

When query and key components are mutually independent with zero mean and unit variance, their dot product has variance `d_k`. Dividing by `√d_k` in standard scaled dot-product attention restores unit variance and reduces the risk of softmax saturation and small gradients (other attention formulations can use different scaling or none). [src:d2l-scoring] [src:vaswani-2017] Without a mask, self-attention is permutation-equivariant on its own, so Transformers inject **positional encodings** to represent token order. They also run several attention heads in parallel (**multi-head attention**). [src:d2l-positional] [src:d2l-multihead]

## Picture

```quarry-visual
caption: Scaled dot-product attention scores Q against K, normalizes via softmax, and mixes V. [src:d2l-scoring]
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

Architectural inductive bias matches layer structure to data geometry, including trees for tabular rows, CNNs for spatial grids, and attention for long-range sequences. [src:d2l] [src:grinsztajn-trees] [src:d2l-multihead] Writing scaled dot-product attention as a NumPy matrix multiplication shows the exact tensor operations inside Transformer layers.

## The rule

Use CNNs when local spatial structure matters, and self-attention when every position must reach every other directly. [src:d2l] [src:d2l-multihead] Divide `Q K^T` by `√d_k` in scaled dot-product attention. [src:d2l-scoring] [src:vaswani-2017] Consider a pretrained backbone when labeled data are few. [src:d2l-fine-tuning] [src:hf-fine-tuning]

## How to do it

1. Check output dimensions of a 2D convolution using `out = (H + 2 * P - K) // S + 1` before wiring linear heads. [src:d2l-padding]
2. Notice parameter efficiency: a `5 × 5` filter over 3 channels uses only `75` weights and one bias across an entire image, whatever its resolution. [src:cs231n-convnets] [src:d2l]
3. Implement scaled dot-product attention in 3 lines of NumPy, for two-dimensional `Q`, `K`, and `V` and `d_k = K.shape[-1]`: `scores = Q @ K.T / np.sqrt(d_k)`, `e = np.exp(scores - scores.max(axis=-1, keepdims=True))`, `out = (e / e.sum(axis=-1, keepdims=True)) @ V`. The second line and the division are the row-wise softmax. [src:d2l-scoring]
4. Add causal masking (`−∞` above the main diagonal before softmax) when predicting the next token so positions cannot peek ahead. [src:vaswani-2017] [src:d2l-scoring]
5. Consider fine-tuning a pretrained CNN or Transformer backbone when your labeled image or text dataset is small. [src:d2l-fine-tuning] [src:hf-fine-tuning]

## Worked example

```quarry-example
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/conv2d-and-attention-numpy
  title: Compute a 2D convolution output and scaled dot-product attention in NumPy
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
  text: Sliding the `2 × 2` diagonal kernel across the `3 × 3` input produces a `2 × 2` feature map `[[2, 5], [1, 1]]`. In attention, scaling `[4.0, 0.0]` by `1 / √4 = 0.5` yields logits `[2.0, 0.0]` and softmax weights `[0.881, 0.119]`, pulling context `[8.81, 1.19]` strongly toward the matching key's value.
```

## Trace

```quarry-trace
caption: Match architectural inductive bias to data modality
columns:
- Architecture
- Core operation
- Primary strength and cost
rows:
- cells:
  - MLP (Dense)
  - Full matrix multiply
  - General vectors; no built-in spatial or sequence bias
  text: Position-specific weights let a dense MLP tell input positions apart, but its parameter count grows quickly on high-resolution images. [src:d2l] [src:cs231n-convnets]
- cells:
  - CNN
  - Shared local k×k kernels
  - Shift equivariance (unit-stride; aligned if strided); `O(N)` for fixed kernel/channels [src:zhang-shift] [src:d2l-multihead]
  text: Unit-stride convolution is translation equivariant where boundary handling preserves shifts. Strided layers preserve it only for shifts that line up with the stride. [src:d2l] [src:zhang-shift] [src:d2l-multihead]
- cells:
  - Self-Attention
  - softmax(Q K^T / √d_k) V
  - Direct all-pairs context; quadratic `O(L²)` in length [src:d2l-multihead]
  text: Connects distant tokens in one hop. A stored score matrix takes memory that grows with `L²`. [src:d2l-multihead] [src:d2l-scoring]
```

## The trap

Omitting the `1 / √d_k` scale factor in standard scaled dot-product attention when `d_k` is large (such as 64 or 128) can inflate dot-product magnitudes until softmax puts almost all its weight on one key, which shrinks the gradients. [src:d2l-scoring] [src:d2l-multihead] Also remember that unmasked self-attention sees a bag of vectors unless positional information is added. [src:d2l-positional]

## Quick checks

```quarry-quick
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/conv-weight-sharing
  q: Why does a convolutional layer need far fewer parameters than a dense layer on a `64 × 64` grayscale image?
  a: For a grayscale image, each `k × k` convolutional filter shares `k²` weights across spatial positions, whereas a dense layer on the flattened `64 × 64` image learns 4,096 weights per output neuron (excluding biases).
  why: A `5 × 5` filter has 25 weights here, so 100 such filters have 2,500, fewer than one dense neuron.
  cite: d2l
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/why-scale-sqrt-dk
  q: Why does scaled dot-product attention divide `Q K^T` by `√d_k` before applying softmax?
  a: If query and key components are mutually independent with zero mean and unit variance, their dot product has variance `d_k`. Dividing by `√d_k` restores unit variance and reduces the risk of softmax saturation and small gradients.
  why: With `d_k = 64`, for example, the unscaled dot product has standard deviation 8, so large gaps between scores are common.
  cite: d2l-scoring
- id: machine-learning/neural-networks-and-responsible-ml/cnns-and-self-attention-intuition/attention-complexity
  q: How do pairwise attention compute and score-matrix memory of standard materialized full self-attention scale as sequence length `L` doubles?
  a: With fixed head dimensions, doubling `L` quadruples pairwise attention compute and the memory for an explicitly stored `L × L` score matrix (`O(L²)`), because `Q K^T` computes pairwise similarity between all `L` queries and all `L` keys.
  why: The score matrix holds one number per query-key pair, and `(2L)² = 4 L²`.
  cite: d2l-multihead
```
