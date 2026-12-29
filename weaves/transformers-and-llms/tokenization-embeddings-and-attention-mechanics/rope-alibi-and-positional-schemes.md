---
id: "223aacd0-0d7f-51f0-95b1-5fdda6230a69"
slug: rope-alibi-and-positional-schemes
title: RoPE, ALiBi, and positional schemes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/rope-alibi-and-positional-schemes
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
  - id: su-rope
    publisher: Neurocomputing / arXiv
    title: 'RoFormer: Enhanced Transformer with Rotary Position Embedding'
    url: https://arxiv.org/pdf/2104.09864
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: press-alibi
    publisher: ICLR / arXiv
    title: 'Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation'
    url: https://arxiv.org/pdf/2108.12409
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.4: Positional Information'
    url: https://d2l.ai/chapter_attention/positional-information.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch, Assignment 1 (basics): Building a Transformer LM'
    url: https://raw.githubusercontent.com/stanford-cs336/assignment1-basics/a158843b20107949f1a8d7df1b05cd33b9166712/cs336_assignment1_basics.pdf
    accessed: "2026-12-24"
    license: MIT
  - id: llama-3
    publisher: arXiv
    title: The Llama 3 Herd of Models
    url: https://arxiv.org/pdf/2407.21783
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.2 Model Architecture"
  - id: leyline-rope-pairing
    publisher: arXiv
    title: 'Leyline: KV Cache Directives for Agentic Inference'
    url: https://arxiv.org/pdf/2606.01065
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: RoPE pairing convention
---

# RoPE, ALiBi, and positional schemes

## In plain words

Unmasked self-attention treats its input as a set: permuting the rows of `X` produces the exact same permutation of outputs. [src:d2l] A causal mask breaks that symmetry, because each position reads only itself and the positions before it, yet the original Transformer and modern open-weights models also inject explicit **positional encodings** so that the model can use token order. [src:d2l] [src:vaswani-2017]

Early transformers added absolute position vectors directly to input embeddings `X + P`: either learned lookup tables bounded by a fixed `max_seq_len`, or **sinusoidal encodings** using geometric angular frequencies `theta_k = base^(-2k / d_model)` (`base = 10000`) with `sin(pos * theta_k)` on even channels and `cos(pos * theta_k)` on odd channels. Because `theta_k` decreases geometrically with index `k`, lower-index channel pairs oscillate or rotate through larger angles per position step than higher-index pairs. [src:d2l] Because additive embeddings mix content and absolute index once at layer 0, many modern decoders shifted to relative schemes applied inside every attention layer. [src:d2l] [src:press-alibi]

**Rotary Position Embedding (RoPE)** groups each query and key head vector of width `d_k` into `d_k / 2` two-dimensional coordinate pairs and rotates pair `k` at position `m` by angle `m * theta_k` via a 2x2 orthogonal rotation matrix `R(m * theta_k)`. Because `R(m * theta_k)^T R(n * theta_k) = R((n - m) * theta_k)`, the inner product `(R_m q)^T (R_n k)` depends on the two positions only through the relative offset `(m - n)`, and each rotation preserves the length of its vector. [src:su-rope] [src:d2l] **Attention with Linear Biases (ALiBi)** omits position vectors from embeddings and `Q`/`K` altogether, instead adding a head-specific non-positive linear distance bias `-m_h * (i - j)` (equivalently subtracting `m_h * (i - j)`) directly to pre-softmax scaled attention scores `q_i . k_j / sqrt(d_k)` where slopes `m_h > 0` follow a geometric progression across heads. [src:press-alibi] [src:d2l]

## Picture

```quarry-visual
caption: Absolute schemes add P at layer 0, RoPE rotates Q and K inside every attention block, and ALiBi adds a distance matrix to scaled logits. [src:su-rope] [src:press-alibi]
alt: 'Flowchart comparing three branches from token embeddings X: Additive sinusoidal or learned P before projections and scaled dot-product Q K^T / sqrt(d_k), RoPE applying 2D rotation R_m to Q and R_n to K before scaled dot-product (R_m Q) dot (R_n K) / sqrt(d_k), and ALiBi adding -m_h times distance to scaled scores Q K^T / sqrt(d_k), all feeding into Causal Softmax.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X[Embeddings X] --> A[Additive: X + P]
        X --> R[RoPE: rotate Q, K]
        X --> B[ALiBi: raw Q, K]
        A --> L1[Q K^T / sqrt d_k]
        R --> L2[R_m Q dot R_n K / sqrt d_k]
        B --> L3[Q K^T / sqrt d_k - m_h dist]
        L1 --> S[Causal Softmax]
        L2 --> S
        L3 --> S
    title: Where positional signals enter attention
  alt: 'Flowchart comparing three branches from token embeddings X: Additive sinusoidal or learned P before projections and scaled dot-product Q K^T / sqrt(d_k), RoPE applying 2D rotation R_m to Q and R_n to K before scaled dot-product (R_m Q) dot (R_n K) / sqrt(d_k), and ALiBi adding -m_h times distance to scaled scores Q K^T / sqrt(d_k), all feeding into Causal Softmax.'
```

![Flowchart comparing three branches from token embeddings X: Additive sinusoidal or learned P before projections and scaled dot-product Q K^T / sqrt(d_k), RoPE applying 2D rotation R_m to Q and R_n to K before scaled dot-product (R_m Q) dot (R_n K) / sqrt(d_k), and ALiBi adding -m_h times distance to scaled scores Q K^T / sqrt(d_k), all feeding into Causal Softmax.](./assets/diagrams/rope-alibi-and-positional-schemes-picture-1.svg)

## Why it works

Learned absolute position tables have no row for a position at or beyond their capacity `max_seq_len`, and additive signals mix with content once at layer 0. [src:d2l] [src:press-alibi] Rotating `Q` and `K` via orthogonal matrices or adding linear distance biases to scaled logits injects relative distance at every attention layer with zero learned position parameters. [src:su-rope] [src:press-alibi] [src:cs336]

## The rule

Apply RoPE to `Q` and `K` and leave `V` unrotated, use the same pairing convention (adjacent `(2k, 2k+1)` vs split-half `(k, k + d_k/2)`) in training and in KV-cache inference, keep the trained frequency base `base` unless a context-extension method such as NTK-aware scaling raises it, and apply ALiBi biases before masking and softmax. [src:cs336] [src:leyline-rope-pairing] [src:d2l]

## How to do it

1. Compute inverse frequencies `inv_freq[k] = base^(-2k / d_k)` for `k = 0, ..., d_k/2 - 1` (commonly `base = 10000` or `500000` for extended context). [src:d2l] [src:llama-3]
2. For each sequence position `m`, form angle vector `m * inv_freq` and cache its cosine and sine tables. [src:cs336]
3. Rotate each 2D coordinate pair `(x_even, x_odd)` of `Q` and `K` to `(x_even cos - x_odd sin, x_even sin + x_odd cos)`. [src:d2l]
4. Verify invariance by testing that `(R_m q) . (R_n k)` matches `(R_(m+c) q) . (R_(n+c) k)` to floating-point precision for any integer shift `c`. [src:d2l]
5. For ALiBi instead of RoPE, assign geometric slopes `m_h = 2^(-8h / n_heads)` for `h = 1, ..., n_heads` (the schedule for head counts that are a power of two) and add `-m_h * (i - j)` to causal logits for `j <= i`. [src:press-alibi]

## Worked example

```quarry-example
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/rope-alibi-and-positional-schemes/rope-relative-and-alibi
  title: Verify RoPE shift invariance and compute ALiBi head biases in NumPy
  code: |
    import numpy as np

    def apply_rope(vec, pos, base=10000.0):
        d = len(vec)
        idx = np.arange(0, d, 2, dtype=float)
        theta = pos / (base ** (idx / d))
        cos_t, sin_t = np.cos(theta), np.sin(theta)
        even, odd = vec[0::2], vec[1::2]
        out = np.empty_like(vec, dtype=float)
        out[0::2] = even * cos_t - odd * sin_t
        out[1::2] = even * sin_t + odd * cos_t
        return out

    q = np.array([0.8, -0.4, 0.5, 0.2])
    k = np.array([0.3, 0.9, -0.6, 0.7])

    dot_2_5 = float(np.dot(apply_rope(q, 2), apply_rope(k, 5)))
    dot_10_13 = float(np.dot(apply_rope(q, 10), apply_rope(k, 13)))
    dot_2_6 = float(np.dot(apply_rope(q, 2), apply_rope(k, 6)))

    print(f"RoPE dot(m=2, n=5)   = {dot_2_5:.6f}")
    print(f"RoPE dot(m=10, n=13) = {dot_10_13:.6f}")
    print(f"abs diff (offset -3) = {abs(dot_2_5 - dot_10_13):.2e}")
    print(f"RoPE dot(m=2, n=6)   = {dot_2_6:.6f}")

    n_heads = 4
    slopes = np.array([2.0 ** (-8.0 * h / n_heads) for h in range(1, n_heads + 1)])
    distances = np.arange(4)
    alibi_bias = -slopes[:, None] * distances[None, :]
    print("ALiBi slopes:", np.round(slopes, 4).tolist())
    print("Head 0 bias at distances 0..3:", np.round(alibi_bias[0] + 0.0, 4).tolist())
  stdin: ""
  output: |
    RoPE dot(m=2, n=5)   = -0.173768
    RoPE dot(m=10, n=13) = -0.173768
    abs diff (offset -3) = 1.11e-16
    RoPE dot(m=2, n=6)   = 0.535484
    ALiBi slopes: [0.25, 0.0625, 0.0156, 0.0039]
    Head 0 bias at distances 0..3: [0.0, -0.25, -0.5, -0.75]
  text: Shifting both indices by `+8` from `(2, 5)` to `(10, 13)` leaves the rotated inner product unchanged at `-0.173768` up to floating-point rounding (`1.11e-16` in this run), whereas changing the offset to `-4` at `(2, 6)` changes the dot product to `0.535484`. For 4 heads, ALiBi assigns geometric slopes `[0.25, 0.0625, 0.0156, 0.0039]`.
```

## Trace

```quarry-trace
caption: Compare positional encoding schemes across parameters, location, and length behavior
columns:
- Scheme
- Injection point
- Relative distance mechanism
rows:
- cells:
  - Learned absolute
  - Added to X at layer 0
  - None built-in; fixed table up to max_seq_len
  text: Used by GPT-2 and BERT; the table holds one trained row per position up to a fixed maximum length, so it cannot reach past that length. [src:d2l]
- cells:
  - Sinusoidal
  - Added to X at layer 0
  - Linear shift identities across sin/cos pairs
  text: Fixed geometric wavelengths give a position vector at any index `m`, with nothing to learn. [src:d2l]
- cells:
  - RoPE
  - Rotates Q and K per layer
  - Orthogonal rotation R_m^T R_n = R_(n-m)
  text: Applied inside every attention block directly to `Q` and `K` before dot products, leaving value vectors `V` unrotated. [src:d2l] [src:press-alibi]
- cells:
  - ALiBi
  - Added to scaled Q K^T logits
  - Linear bias -m_h * (i - j) per head
  text: With slope `0.25`, a token 3 positions back loses `0.75` from its score; with slope `0.0039` it loses about `0.012`. [src:press-alibi]
```

## The trap

Do not rotate `V` in standard RoPE: leaving it unrotated is what keeps a layer's output the same when every position shifts by the same amount. [src:d2l] Mixing adjacent-pair indexing `(2k, 2k+1)` with split-half indexing `(k, k + d_k/2)` between model checkpoints and inference kernels corrupts the rotated vectors. When a cached key is moved to a new position, the error is zero at shift 0, so a test there misses it, and it can be large from a shift of one token on. [src:leyline-rope-pairing]

## Quick checks

```quarry-quick
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/rope-alibi-and-positional-schemes/rope-norm-preservation
  q: Does applying RoPE change the Euclidean norm `||q||_2` of a query vector?
  a: No; each 2x2 block is an orthogonal rotation matrix, so `||R_m q||_2 = ||q||_2` exactly.
  why: Orthogonal matrices satisfy `R^T R = I`, so `(R q) . (R q) = q^T R^T R q = q . q`.
  cite: su-rope
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/rope-alibi-and-positional-schemes/rope-relative-offset
  q: Under RoPE, why does `(R_12 q)^T (R_17 k)` equal `(R_2 q)^T (R_7 k)`?
  a: Both pairs share relative offset `n - m = 5`, and `R_m^T R_n = R_(n - m)` depends solely on the index difference.
  why: Adding a constant shift to both `m` and `n` cancels inside the combined rotation angle `(n - m) * theta_k`.
  cite: su-rope
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/rope-alibi-and-positional-schemes/alibi-head-diversity
  q: Why does ALiBi assign a different geometric slope `m_h` to each attention head rather than one shared slope?
  a: Steep slopes penalize distant tokens heavily, which biases those heads toward nearby positions. Shallow slopes penalize distance lightly, so other heads can give distant tokens weight when their content matches.
  why: The slopes `2^(-8h / n_heads)` are fixed rather than learned, so this spread of distance penalties adds no parameters.
  cite: press-alibi
```
