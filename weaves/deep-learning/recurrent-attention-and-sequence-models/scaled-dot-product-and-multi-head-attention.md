---
id: "2cf9bcb9-939a-5d21-bd52-1fae4a6b0d6d"
slug: scaled-dot-product-and-multi-head-attention
title: Scaled dot-product and multi-head attention
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/recurrent-attention-and-sequence-models/scaled-dot-product-and-multi-head-attention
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
    title: Attention Is All You Need (arXiv:1706.03762)
    url: https://arxiv.org/abs/1706.03762
    accessed: "2026-12-10"
    license: All rights reserved
  - id: d2l-attn
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Attention Mechanisms and Transformers'
    url: https://d2l.ai/chapter_attention-mechanisms-and-transformers/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
  - id: cs224n
    publisher: Stanford University
    title: 'CS224n Natural Language Processing with Deep Learning: Attention and Transformers'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-10"
    license: All rights reserved
---

# Scaled dot-product and multi-head attention

## In plain words

**Scaled dot-product attention** maps a matrix of queries `Q` `(L_q, d_k)`, keys `K` `(L_k, d_k)`, and values `V` `(L_k, d_v)` to context vectors via `Attention(Q, K, V) = softmax(Q K^T / sqrt(d_k)) V`. Each row `i` of `Q K^T` computes dot products between query `q_i` and every key `k_j`, and row-wise softmax converts those scores into non-negative weights summing to 1 that form a weighted combination of the value rows `V`. [src:vaswani-2017] [src:d2l-attn]

Dividing by `sqrt(d_k)` directly controls dot-product variance. If entries of `q` and `k` are independent with mean `0` and variance `1`, their inner product `sum_(m=1..d_k) q_m k_m` has mean `0` and variance `d_k` (standard deviation `sqrt(d_k)`). Without scaling, large `d_k` (such as `64` or `128`) produces large logit magnitudes that push softmax into flat regions where Jacobian entries approach zero. Dividing by `sqrt(d_k)` rescales the variance back to `1`. For autoregressive decoding, a **causal mask** adds `-inf` to all upper-triangular entries `j > i` before softmax so `exp(-inf) = 0` zeros future weights while renormalizing strictly over positions `j <= i`. [src:vaswani-2017] [src:d2l-attn]

**Multi-head attention** runs `H` scaled dot-product operations in parallel across distinct learned linear projections of dimension `d_k = d_v = d_model / H`: `head_h = Attention(X W_Q^h, X W_K^h, X W_V^h)`. The `H` head outputs of shape `(L, d_k)` are concatenated back to `(L, d_model)` and mixed by a final linear projection `W_O` `(d_model, d_model)`. Because `H * d_k = d_model`, total projection and matrix-multiply cost stays `O(L^2 * d_model + L * d_model^2)` while allowing different heads to specialize in distinct positional or semantic relations simultaneously. [src:vaswani-2017] [src:cs224n]

## Picture

```quarry-visual
caption: Multi-head causal attention splits d_model into H heads, masks future logits before softmax, multiplies by V, and projects concatenated heads via W_O. [src:vaswani-2017]
alt: 'Four sequential stage tiles showing: 1. Split heads ((B, H, L, d_k)), 2. Score + mask (scale and -inf), 3. Softmax @ V (weights @ V), and 4. Concat @ W_O ((B, L, d_model)).'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Split heads"
      - (B, H, L, d_k)
    - - "2. Score + mask"
      - scale and -inf
    - - "3. Softmax @ V"
      - weights @ V
    - - "4. Concat @ W_O"
      - (B, L, d_model)
  alt: 'Four sequential stage tiles showing: 1. Split heads ((B, H, L, d_k)), 2. Score + mask (scale and -inf), 3. Softmax @ V (weights @ V), and 4. Concat @ W_O ((B, L, d_model)).'
```

![Four sequential stage tiles showing: 1. Split heads ((B, H, L, d_k)), 2. Score + mask (scale and -inf), 3. Softmax @ V (weights @ V), and 4. Concat @ W_O ((B, L, d_model)).](./assets/diagrams/scaled-dot-product-and-multi-head-attention-picture-1.svg)

## Why it works

Recurrent layers require `O(L)` sequential steps to pass information between distant tokens, blocking parallel execution across sequence length. [src:vaswani-2017] Self-attention connects every pair of positions in `O(1)` sequential hops through dense GPU matrix multiplications, trading `O(L^2)` score-matrix memory for full sequence parallelism. [src:d2l-attn]

## The rule

Verify `d_model % H == 0`, divide raw `Q K^T` logits by `sqrt(d_k)`, apply causal and padding masks with `-inf` strictly *before* softmax, and subtract each row's maximum logit only when that masked row contains at least one finite entry (handling fully masked rows separately). [src:vaswani-2017] [src:d2l-attn]

## How to do it

1. Project input `X` `(B, L, d_model)` into `Q`, `K`, and `V`, reshape to `(B, L, H, d_k)`, and transpose to `(B, H, L, d_k)` for batched matmul. [src:d2l-attn]
2. Compute scaled logits `S = (Q @ K.transpose(-2, -1)) / sqrt(d_k)` with shape `(B, H, L, L)`. [src:vaswani-2017]
3. Fill masked positions (future indices `j > i` for causal decoding, or padded key indices) with `-inf` before softmax. [src:d2l-attn]
4. For each row that keeps at least one finite entry after masking, compute numerically stable row-wise softmax `exp(S - max(S)) / sum(exp(S - max(S)))` (handling any fully masked row separately so `-inf - (-inf)` never produces `NaN`) and multiply by `V` to obtain `(B, H, L, d_k)`. [src:cs224n]
5. Transpose back to `(B, L, H, d_k)`, reshape to `(B, L, d_model)`, and multiply by `W_O` `(d_model, d_model)`. [src:vaswani-2017]

## Worked example

```quarry-example
- id: deep-learning/recurrent-attention-and-sequence-models/scaled-dot-product-and-multi-head-attention/causal-multihead-attention-numpy
  title: Verify dot-product variance scaling and 2-head causal attention with W_O in NumPy
  code: |-
    import numpy as np

    # 1) Exact dot-product variance identity for independent zero-mean, unit-variance q, k of dimension d_k=64:
    # Var(sum_{i=1}^{d_k} q_i k_i) = sum_{i=1}^{d_k} Var(q_i) Var(k_i) = d_k; dividing by sqrt(d_k) scales variance to 1.0.
    d_k = 64
    raw_var_theory = float(d_k)
    scaled_var_theory = raw_var_theory / d_k
    print(f"d_k={d_k} exact variance: raw={raw_var_theory:.1f}, scaled={scaled_var_theory:.1f}")

    # 2) Causal multi-head attention (L=3, d_model=4, H=2, head_dim=2) + W_O
    Q = np.array([
        [1.0, 0.0, 0.0, 1.0],
        [1.0, 1.0, 1.0, 0.0],
        [0.0, 1.0, 1.0, 1.0],
    ])
    K = Q.copy()
    V = np.array([
        [1.0, 0.0, 10.0, 0.0],
        [0.0, 2.0, 0.0, 20.0],
        [3.0, 3.0, 30.0, 30.0],
    ])
    W_O = np.array([
        [1.0, 0.0, 0.5, 0.0],
        [0.0, 1.0, 0.0, 0.5],
        [0.1, 0.0, 1.0, 0.0],
        [0.0, 0.1, 0.0, 1.0],
    ])

    L, d_model = Q.shape
    H = 2
    assert d_model % H == 0, "d_model must be divisible by H"
    head_dim = d_model // H

    def causal_head(Qh, Kh, Vh):
        scores = (Qh @ Kh.T) / np.sqrt(Qh.shape[-1])
        mask = np.triu(np.ones((L, L), dtype=bool), k=1)
        scores = np.where(mask, -np.inf, scores)
        shifted = scores - scores.max(axis=-1, keepdims=True)
        weights = np.exp(shifted) / np.sum(np.exp(shifted), axis=-1, keepdims=True)
        return weights, weights @ Vh

    weights_list, outs = [], []
    for h in range(H):
        sl = slice(h * head_dim, (h + 1) * head_dim)
        wh, oh = causal_head(Q[:, sl], K[:, sl], V[:, sl])
        weights_list.append(wh)
        outs.append(oh)

    concat_out = np.concatenate(outs, axis=-1)
    proj_out = concat_out @ W_O
    print("Head 0 causal weights:", np.round(weights_list[0], 3).tolist())
    print("Head 1 causal weights:", np.round(weights_list[1], 3).tolist())
    print("Concat row 2:", np.round(concat_out[2], 3).tolist())
    print("Projected row 2:", np.round(proj_out[2], 3).tolist())
  stdin: ""
  output: |
    d_k=64 exact variance: raw=64.0, scaled=1.0
    Head 0 causal weights: [[1.0, 0.0, 0.0], [0.33, 0.67, 0.0], [0.198, 0.401, 0.401]]
    Head 1 causal weights: [[1.0, 0.0, 0.0], [0.33, 0.67, 0.0], [0.248, 0.248, 0.503]]
    Concat row 2: [1.401, 2.006, 17.587, 20.07]
    Projected row 2: [3.16, 4.013, 18.288, 21.073]
  text: For independent zero-mean, unit-variance coordinates with `d_k = 64`, the raw dot-product variance equals `64.0`, whereas dividing by `sqrt(64) = 8` scales variance back to `1.0`. After checking `d_model % H == 0` (`4 % 2 == 0`, `head_dim = 2`), both causal heads set future logits (`j > i`) to `-inf` before softmax so their post-softmax attention weights become `0.0` while each row sums to `1.0` (at position 2, Head 1 scores `[1, 1, 2] / sqrt(2)` give weights `[0.248, 0.248, 0.503]`); concatenating Head 0 and Head 1 yields `[1.401, 2.006, 17.587, 20.07]` at position 2, and applying `W_O` mixes both heads into `[3.16, 4.013, 18.288, 21.073]`. [src:vaswani-2017] [src:d2l-attn]
```

## Trace

```quarry-trace
caption: Compare attention variants by source tensors and masking [src:d2l-attn]
columns:
- Attention mode
- Source of Q, K, V
- Mask pattern and use
rows:
- cells:
  - Bidirectional self-attention
  - All from same sequence X
  - Padding mask only; encoder representations
  text: Each non-padding token can attend to every non-padding position in `0..L-1` in one layer. [src:vaswani-2017]
- cells:
  - Causal self-attention
  - All from target sequence Y
  - Upper-triangular -inf + padding; autoregressive decoders
  text: Restricts position `i` to attend only to `0..i` so next-token training matches left-to-right generation. [src:d2l-attn]
- cells:
  - Cross-attention
  - Q from decoder; K, V from encoder
  - Source padding mask; seq2seq conditioning
  text: Replaces the fixed seq2seq bottleneck vector by letting each decoder step query all encoder states. [src:cs224n]
```

## The trap

Applying a causal or padding mask *after* softmax (multiplying probabilities by `0` and `1`) leaves future or padded logits inside the softmax denominator, so remaining row weights fail to sum to `1`. Conversely, if a padding mask sets an entire row of logits to `-inf`, `softmax([-inf, ..., -inf])` evaluates `0 / 0 = NaN` and corrupts gradients across the batch. [src:d2l-attn]

## Quick checks

```quarry-quick
- id: deep-learning/recurrent-attention-and-sequence-models/scaled-dot-product-and-multi-head-attention/sqrt-dk-variance-derivation
  q: If `q` and `k` have independent zero-mean unit-variance entries of length `d_k`, what is the variance of `q . k` before and after dividing by `sqrt(d_k)`?
  a: The unscaled dot product has variance `d_k`; dividing by `sqrt(d_k)` divides variance by `(sqrt(d_k))^2 = d_k`, restoring variance to `1`.
  why: Unit-variance pre-softmax logits keep attention distributions out of flat saturated regions where softmax derivatives vanish.
  cite: vaswani-2017
- id: deep-learning/recurrent-attention-and-sequence-models/scaled-dot-product-and-multi-head-attention/causal-mask-minus-inf
  q: Why must a causal mask place `-inf` on entries `j > i` *before* softmax instead of zeroing attention weights *after* softmax?
  a: Placing `-inf` before softmax forces `exp(-inf) = 0` inside both numerator and denominator so the surviving weights for `j <= i` renormalize cleanly to sum to `1`.
  why: Zeroing entries after softmax omits the masked probabilities from the row total and distorts the remaining weights.
  cite: d2l-attn
- id: deep-learning/recurrent-attention-and-sequence-models/scaled-dot-product-and-multi-head-attention/multihead-projection-dimensions
  q: How does setting each head dimension to `d_k = d_model / H` affect total compute compared to single-head attention of width `d_model`?
  a: With matching total projection widths (`H * d_k = d_model`), projection parameter counts are identical and total `Q K^T` multiply-add count is `H * L^2 * d_k = L^2 * d_model`, while softmax runs separately per head across `H` learned projections (which may capture distinct or overlapping subspaces).
  why: Splitting width across `H` heads keeps total projection parameters and `Q K^T` multiply-adds fixed at width `d_model` while adding separate per-head softmax maps.
  cite: vaswani-2017
```
