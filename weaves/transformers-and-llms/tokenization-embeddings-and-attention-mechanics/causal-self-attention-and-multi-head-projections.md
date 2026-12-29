---
id: aead22db-cbf9-579a-8e60-7d0aa35fa66b
slug: causal-self-attention-and-multi-head-projections
title: Causal self-attention and multi-head projections
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/causal-self-attention-and-multi-head-projections
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: vaswani-2017
    publisher: NeurIPS / arXiv
    title: Attention Is All You Need
    url: https://arxiv.org/pdf/1706.03762
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: d2l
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
  - id: jurafsky-slp3
    publisher: Daniel Jurafsky and James H. Martin, Stanford University
    title: 'Speech and Language Processing (3rd ed. draft), chapter 7: Transformers and Pretraining'
    url: https://web.stanford.edu/~jurafsky/slp3/7.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch, Assignment 1 (basics): Building a Transformer LM'
    url: https://raw.githubusercontent.com/stanford-cs336/assignment1-basics/a158843b20107949f1a8d7df1b05cd33b9166712/cs336_assignment1_basics.pdf
    accessed: "2026-12-24"
    license: MIT
---

# Causal self-attention and multi-head projections

## In plain words

Given token representations `X` of shape `(T, d_model)`, self-attention builds three linear projections: **queries** `Q = X W_Q`, **keys** `K = X W_K`, and **values** `V = X W_V`. Each query row `q_i` measures compatibility against every key row `k_j` via the scaled inner product `(q_i . k_j) / sqrt(d_k)`. Softmax across keys converts each row of scores into a convex weight distribution `alpha_(i,j)` that sums to 1, and multiplying by `V` returns the weighted sum `sum_j alpha_(i,j) v_j`. [src:jurafsky-slp3] [src:d2l]

In autoregressive language models, position `i` predicts token `i + 1` and may read only positions `j <= i`. A **causal mask** `M` places `0` on and below the main diagonal (`j <= i`) and `-inf` strictly above it (`j > i`). Adding `M` to the pre-softmax logits `(Q K^T) / sqrt(d_k) + M` forces `exp(-inf) = 0`, yielding exact zero attention weight on every future token while allowing all `T` positions to compute in parallel during training. [src:jurafsky-slp3]

Rather than running one wide attention matrix, **Multi-Head Attention (MHA)** partitions `d_model` into `h` parallel heads of width `d_k = d_v = d_model / h`. Each head computes scaled dot-product attention in its own subspace with independent `(W_Q^(r), W_K^(r), W_V^(r))` slices, allowing simultaneous tracking of distinct syntactic, positional, or semantic relations. The `h` head outputs of shape `(T, d_v)` concatenate back to `(T, d_model)` and pass through output projection `W_O` of shape `(d_model, d_model)`. [src:vaswani-2017] [src:cs336]

## Picture

```quarry-visual
caption: Input X projects into Q, K, and V, splits across h heads, applies scaled causal softmax, and recombines through W_O. [src:vaswani-2017]
alt: Top-down flowchart showing X branching into Q, K, and V projections, splitting across h heads, multiplying Q by K transpose divided by sqrt(d_k), adding the causal mask, applying softmax, multiplying by V, concatenating heads, and projecting via W_O.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        X[Input X T x d] --> Q[Q = X W_Q]
        X --> K[K = X W_K]
        X --> V[V = X W_V]
        Q --> HQ[Split Q into h heads]
        K --> HK[Split K into h heads]
        V --> HV[Split V into h heads]
        HQ --> S[Q K^T / sqrt d_k]
        HK --> S
        S --> M[Add causal mask -inf]
        M --> SM[Row softmax]
        SM --> AV[Weights x V]
        HV --> AV
        AV --> C[Concat h heads]
        C --> O[Project W_O]
    title: Causal multi-head self-attention block
  alt: Top-down flowchart showing X branching into Q, K, and V projections, splitting across h heads, multiplying Q by K transpose divided by sqrt(d_k), adding the causal mask, applying softmax, multiplying by V, concatenating heads, and projecting via W_O.
```

![Top-down flowchart showing X branching into Q, K, and V projections, splitting across h heads, multiplying Q by K transpose divided by sqrt(d_k), adding the causal mask, applying softmax, multiplying by V, concatenating heads, and projecting via W_O.](./assets/diagrams/causal-self-attention-and-multi-head-projections-picture-1.svg)

## Why it works

If the components of `q` and `k` are independent with zero mean and unit variance, their unscaled inner product `q . k` has variance `d_k` and standard deviation `sqrt(d_k)`. As `d_k` grows (such as 64 or 128), large raw logits push softmax into flat saturation regions where gradients approach zero; dividing by `sqrt(d_k)` restores unit logit variance. [src:vaswani-2017] [src:d2l]

## The rule

Apply the `-inf` upper-triangular causal mask after dividing by `sqrt(d_k)` and strictly before softmax, subtract each row's maximum logit before exponentiating so shifted logits lie in `[-inf, 0]` (masked entries remain at `-inf` while finite entries lie in `(-inf, 0]`, and exponentiation maps `-inf` to `0`), and verify `h * d_k = h * d_v = d_model` with total MHA projection weights (excluding biases) equal to `4 * d_model^2`. [src:cs336] [src:d2l-multihead]

## How to do it

1. Project `X` of shape `(T, d_model)` into `Q`, `K`, and `V` via `(d_model, d_model)` matrices, reshape each `(T, d_model)` tensor to `(T, h, d_k)` first, and then transpose axes `(0, 1)` to `(h, T, d_k)`. [src:d2l-multihead]
2. Compute raw compatibility scores `(Q @ K^T) / sqrt(d_k)` of shape `(h, T, T)`. [src:vaswani-2017] [src:d2l-multihead]
3. Construct an upper-triangular mask with `-inf` for indices `j > i` and `0` for `j <= i`, and add it to the score tensor. [src:jurafsky-slp3]
4. Subtract the row maximum along the key axis, exponentiate, and normalize rows to sum to 1 to obtain causal attention weights. [src:cs336]
5. Multiply weights by `V`, transpose and reshape from `(h, T, d_k)` to `(T, d_model)`, and multiply by `W_O`. [src:d2l-multihead]

## Worked example

```quarry-example
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/causal-self-attention-and-multi-head-projections/numpy-causal-mha
  title: Compute 2-head causal scaled dot-product attention in NumPy
  code: |
    import numpy as np

    X = np.array([
        1.0, 0.0, 1.0, 0.0,
        0.0, 1.0, 0.0, 1.0,
        1.0, 1.0, 0.0, 0.0,
        0.0, 0.0, 1.0, 1.0,
    ]).reshape(4, 4)

    rng = np.random.default_rng(12)
    W_Q = rng.normal(0.0, 0.5, size=(4, 4))
    W_K = rng.normal(0.0, 0.5, size=(4, 4))
    W_V = rng.normal(0.0, 0.5, size=(4, 4))
    W_O = rng.normal(0.0, 0.5, size=(4, 4))

    T, d_model, n_heads = 4, 4, 2
    d_k = d_model // n_heads
    Q = (X @ W_Q).reshape(T, n_heads, d_k).transpose(1, 0, 2)
    K = (X @ W_K).reshape(T, n_heads, d_k).transpose(1, 0, 2)
    V = (X @ W_V).reshape(T, n_heads, d_k).transpose(1, 0, 2)

    mask = np.triu(np.full((T, T), -np.inf), k=1)
    scores = (Q @ K.transpose(0, 2, 1)) / np.sqrt(d_k) + mask
    shifted = scores - np.max(scores, axis=-1, keepdims=True)
    weights = np.exp(shifted) / np.sum(np.exp(shifted), axis=-1, keepdims=True)
    heads_out = weights @ V
    concat = heads_out.transpose(1, 0, 2).reshape(T, d_model)
    Y = concat @ W_O

    print("head 0 causal weights:")
    for r in range(T):
        print(f"  t={r}:", np.round(weights[0, r], 4).tolist())
    print("upper-triangle max weight:", float(np.max(np.triu(weights[0], k=1))))
    print("output shape:", Y.shape)
    print("row 3 output:", np.round(Y[3], 4).tolist())
  stdin: ""
  output: |
    head 0 causal weights:
      t=0: [1.0, 0.0, 0.0, 0.0]
      t=1: [0.4084, 0.5916, 0.0, 0.0]
      t=2: [0.2564, 0.3788, 0.3649, 0.0]
      t=3: [0.3688, 0.1541, 0.2472, 0.2299]
    upper-triangle max weight: 0.0
    output shape: (4, 4)
    row 3 output: [-0.231, 0.2547, -0.2883, -0.3477]
  text: Position `t=0` places weight `1.0` on itself, each subsequent row distributes probability strictly across `0..t`, upper-triangle entries equal exact `0.0`, and concatenating both heads through `W_O` preserves shape `(4, 4)`.
```

## Trace

```quarry-trace
caption: Track tensor shapes through a causal multi-head attention layer
columns:
- Operation
- Output shape
- FLOPs (leading term)
rows:
- cells:
  - Q, K, V projections
  - (T, d_model) each
  - "6 * T * d_model^2"
  text: Each of the three matrix products takes `2 * T * d_model^2` FLOPs. [src:cs336]
- cells:
  - Score matmul Q K^T
  - (h, T, T)
  - "2 * T^2 * d_model"
  text: Scales quadratically in sequence length T; the weight-value matmul also costs `2 * T^2 * d_model` FLOPs, so the two attention matmuls together cost `4 * T^2 * d_model` FLOPs and exceed the `8 * T * d_model^2` projection cost of the four dense projections when `T > 2 * d_model` under dense computation accounting. [src:d2l-multihead]
- cells:
  - Mask + Softmax + Weight*V
  - (h, T, d_k)
  - "2 * T^2 * d_model"
  text: At common head widths such as 64 or 128, the softmax costs little beside the product with `V`. [src:d2l]
- cells:
  - Concat + Output projection W_O
  - (T, d_model)
  - "2 * T * d_model^2"
  text: Mixes information across all h heads back into the shared residual stream dimension. [src:d2l-multihead]
```

## The trap

Future tokens have to be excluded before the softmax normalizes. Zeroing their entries *after* softmax, or setting their logits to `0` instead of `-inf`, leaves them in the denominator, so training leaks information about later tokens that the model will not have when it generates text. [src:d2l] [src:cs336]

## Quick checks

```quarry-quick
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/causal-self-attention-and-multi-head-projections/sqrt-dk-variance
  q: If entries of `q` and `k` are independent with mean `0` and variance `1` in dimension `d_k = 64`, what is the standard deviation of the unscaled dot product `q . k`?
  a: '`sqrt(64) = 8`.'
  why: Each product `q_i k_i` has variance `1`, summing to variance `d_k = 64` across 64 independent terms, so dividing by `sqrt(d_k) = 8` returns unit variance.
  cite: vaswani-2017
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/causal-self-attention-and-multi-head-projections/zero-mask-bug
  q: What happens if an implementation sets upper-triangular mask entries to `0.0` instead of `-inf` before softmax?
  a: Adding `0.0` leaves each future score `s_(i,j)` unchanged (and even replacing future scores with `0.0` yields `exp(0.0) = 1.0`), so `exp(s_(i,j)) > 0` assigns strictly positive softmax probability to every future position and leaks future tokens into current hidden states.
  why: In exact arithmetic `exp(z) > 0` for every finite logit `z`, so `-inf` is the value that is sure to give exact `0`.
  cite: d2l
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/causal-self-attention-and-multi-head-projections/mha-weight-count
  q: How many projection weight parameters (ignoring biases) sit inside one standard MHA block with `d_model = 2048` and `h = 16` heads?
  a: '`4 * 2048^2 = 16,777,216` parameters, independent of `h`.'
  why: Splitting `d_model` across `h` heads partitions the `W_Q`, `W_K`, and `W_V` matrices into `h` blocks of size `(d_model, d_model / h)` whose total area equals `3 * d_model^2`, plus `d_model^2` for `W_O`.
  cite: cs336
```
