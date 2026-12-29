---
id: "71e95927-bb4b-50c2-8485-45dee1178721"
slug: transformer-blocks-and-positional-encoding
title: Transformer blocks and positional encoding
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/recurrent-attention-and-sequence-models/transformer-blocks-and-positional-encoding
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
  - id: su-2021-rope
    publisher: arXiv
    title: 'RoFormer: Enhanced Transformer with Rotary Position Embedding (arXiv:2104.09864)'
    url: https://arxiv.org/abs/2104.09864
    accessed: "2026-12-10"
    license: All rights reserved
  - id: xiong-2020-preln
    publisher: ICML / arXiv
    title: On Layer Normalization in the Transformer Architecture (arXiv:2002.04745)
    url: https://arxiv.org/abs/2002.04745
    accessed: "2026-12-10"
    license: All rights reserved
  - id: d2l-attn
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Attention Mechanisms and Transformers'
    url: https://d2l.ai/chapter_attention-mechanisms-and-transformers/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
---

# Transformer blocks and positional encoding

## In plain words

Unmasked self-attention and position-wise feed-forward networks treat their input rows symmetrically: without positional encodings or a causal mask, permuting the input token rows produces the exact same permutation of output rows (**permutation equivariance**). To inject token order, Transformers add or apply **positional encodings**. **Sinusoidal positional encoding** adds fixed waves `PE(pos, 2i) = sin(pos / 10000^(2i / d_model))` and `PE(pos, 2i+1) = cos(pos / 10000^(2i / d_model))` across dimension pairs `i = 0, ..., d_model/2 - 1` (wavelengths `2 * pi * 10000^(2i / d_model)` spanning a geometric progression from `2 * pi` upward toward, and strictly below, `10000 * 2 * pi`) to token embeddings, where any fixed offset `PE(pos + k)` is a linear rotation of `PE(pos)`. Modern decoder stacks widely use **Rotary Position Embeddings (RoPE)**, which apply a 2D rotation matrix `R(m * theta_i)` to each coordinate pair of `q_m` and `R(n * theta_i)` to each coordinate pair of `k_n` inside attention so that `(R(m * theta) q)^T (R(n * theta) k) = q^T R((n - m) * theta) k`, making the positional contribution to attention scores depend only on relative distance `m - n` alongside the vectors `q` and `k`. [src:vaswani-2017] [src:su-2021-rope]

Each **Transformer block** stacks two sublayers wrapped in residual connections and Layer Normalization: multi-head attention (which mixes information *across* tokens) followed by a **position-wise feed-forward network (FFN)** (which transforms each token independently via `FFN(x) = act(x W_1 + b_1) W_2 + b_2`, expanding `d_model` to an inner width typically `4 * d_model` or gated SwiGLU width `(8/3) * d_model`). The original 2017 Transformer used **Post-LN** (`y = LN(x + Sublayer(x))`), placing LayerNorm on the residual trunk itself, whereas most deep Transformers use **Pre-LN** (`y = x + Sublayer(LN(x))`), leaving an unobstructed identity skip path from input to output plus one final LayerNorm after the last block. [src:xiong-2020-preln] [src:d2l-attn]

Three high-level layouts assemble these blocks for different tasks. **Encoder-only** models (such as BERT) apply bidirectional self-attention across all input tokens for classification or retrieval embeddings. **Decoder-only** models (such as GPT-family autoregressive models) stack causal self-attention blocks to predict the next token from a prefix. **Encoder-decoder** models (such as T5 and the original translation Transformer) run a bidirectional encoder over the source sequence and add a cross-attention sublayer inside each causal decoder block where queries `Q` come from the decoder hidden states and keys `K` and values `V` come from the encoder outputs. [src:d2l-attn] [src:vaswani-2017]

## Picture

```quarry-visual
caption: Pre-LN keeps an unmodified residual identity trunk x -> (+), while Post-LN normalizes after every residual sum. [src:xiong-2020-preln]
alt: 'Two side-by-side residual block diagrams: on the left, Pre-LN sends x directly to an addition node while a parallel branch runs LayerNorm then Sublayer into the addition node; on the right, Post-LN sends x and Sublayer(x) into an addition node followed by LayerNorm on the main path.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        subgraph PreLN[Pre-LN block]
          X1((x)) --> LN1[LayerNorm]
          LN1 --> Sub1[Attn or FFN]
          X1 --> Add1((+))
          Sub1 --> Add1
          Add1 --> Y1((y))
        end
        subgraph PostLN[Post-LN block]
          X2((x)) --> Sub2[Attn or FFN]
          X2 --> Add2((+))
          Sub2 --> Add2
          Add2 --> LN2[LayerNorm]
          LN2 --> Y2((y))
        end
    title: Pre-LN versus Post-LN Transformer residual sublayer
  alt: 'Two side-by-side residual block diagrams: on the left, Pre-LN sends x directly to an addition node while a parallel branch runs LayerNorm then Sublayer into the addition node; on the right, Post-LN sends x and Sublayer(x) into an addition node followed by LayerNorm on the main path.'
```

![Two side-by-side residual block diagrams: on the left, Pre-LN sends x directly to an addition node while a parallel branch runs LayerNorm then Sublayer into the addition node; on the right, Post-LN sends x and Sublayer(x) into an addition node followed by LayerNorm on the main path.](./assets/diagrams/transformer-blocks-and-positional-encoding-picture-1.svg)

## Why it works

Every major language, vision, and multimodal Transformer shares this repeated attention-plus-FFN residual template. [src:d2l-attn] Choosing between Pre-LN and Post-LN directly governs gradient magnitude at initialization and warmup sensitivity, while choosing encoder-only, decoder-only, or encoder-decoder determines whether attention is bidirectional, causal, or cross-conditioned. [src:xiong-2020-preln]

## The rule

Use Pre-LN (`x + Sublayer(LN(x))`) with a final LayerNorm before the output head for deep stacks, inject positional information before or inside attention (sinusoidal or RoPE), and pick the layout matching your masking requirement (bidirectional, causal, or cross-conditioned). [src:xiong-2020-preln] [src:su-2021-rope]

## How to do it

1. Match layout to task first: encoder-only for full-context embeddings, decoder-only for unified prefix-to-continuation generation, or encoder-decoder when source and target sequences use separate vocabularies or lengths. [src:d2l-attn]
2. Size the FFN inner dimension before instantiating the block (`d_ff = 4 * d_model` for standard GELU/ReLU FFN); in single-attention encoder-only or decoder-only blocks, FFN weights (`8 * d_model^2`) account for roughly two-thirds of non-embedding block parameters alongside `4 * d_model^2` for attention (whereas encoder-decoder decoder blocks add a second `4 * d_model^2` cross-attention sublayer, making FFN weights roughly half of `16 * d_model^2`). [src:vaswani-2017]
3. Inside each attention sublayer, after projecting `Q`, `K`, and `V` per head and before computing attention scores, apply RoPE rotations exclusively to projected `Q` and `K` (never to `V`), verifying `dot(R(m) q, R(n) k) == dot(R(m - n) q, k)` in a unit test. [src:su-2021-rope]
4. Assemble each Pre-LN block as residual updates: `h = x + MHA(LN_1(x))`, plus a cross-attention residual update `h = h + CrossAttn(LN_cross(h), enc_out)` in encoder-decoder decoder blocks, followed by `y = h + FFN(LN_2(h))`. [src:xiong-2020-preln] [src:vaswani-2017]
5. Append one final `LayerNorm` after the last Pre-LN block before multiplying by the vocabulary unembedding matrix. [src:xiong-2020-preln]

## Worked example

```quarry-example
- id: deep-learning/recurrent-attention-and-sequence-models/transformer-blocks-and-positional-encoding/sinusoidal-rope-and-preln-block
  title: Compute sinusoidal encodings, RoPE relative-offset invariance, and a Pre-LN FFN step
  code: |-
    import numpy as np

    # 1) Sinusoidal positional encoding for pos=0,1,2 and d_model=4
    d_model = 4
    for pos in range(3):
        freqs = 10000.0 ** (np.arange(0, d_model, 2) / d_model)
        pe = np.zeros(d_model)
        pe[0::2] = np.sin(pos / freqs)
        pe[1::2] = np.cos(pos / freqs)
        print(f"PE(pos={pos}): {np.round(pe, 4).tolist()}")

    # 2) RoPE relative-offset invariance in 2D: dot(R(m*th)q, R(n*th)k) == dot(R((m-n)*th)q, k)
    def rot2d(vec, angle):
        c, s = np.cos(angle), np.sin(angle)
        return np.array([c * vec[0] - s * vec[1], s * vec[0] + c * vec[1]])

    q = np.array([1.2, -0.5])
    k = np.array([0.4, 0.9])
    theta = 0.7
    lhs = float(np.dot(rot2d(q, 3 * theta), rot2d(k, 1 * theta)))
    rhs = float(np.dot(rot2d(q, (3 - 1) * theta), k))
    print(f"RoPE dot(m=3, n=1)={lhs:.6f} vs relative(m-n=2)={rhs:.6f}")

    # 3) Pre-LN residual feed-forward step: y = x + FFN(LayerNorm(x))
    x = np.array([2.0, 4.0, 6.0, 8.0])
    ln = (x - x.mean()) / np.sqrt(x.var() + 1e-5)
    W1 = np.array([[0.5, -0.5], [0.5, 0.5], [-0.5, 0.5], [0.5, 0.5]])
    W2 = np.array([[0.2, 0.0, -0.2, 0.4], [0.0, 0.3, 0.1, -0.1]])
    ffn = np.maximum(0.0, ln @ W1) @ W2
    y = x + ffn
    print("Pre-LN output:", np.round(y, 4).tolist())
  stdin: ""
  output: |
    PE(pos=0): [0.0, 1.0, 0.0, 1.0]
    PE(pos=1): [0.8415, 0.5403, 0.01, 1.0]
    PE(pos=2): [0.9093, -0.4161, 0.02, 0.9998]
    RoPE dot(m=3, n=1)=1.266475 vs relative(m-n=2)=1.266475
    Pre-LN output: [2.0, 4.4025, 6.1342, 7.8658]
  text: The sinusoidal encoding varies rapidly in dimensions `(0, 1)` (wavelength `2 * pi`) and slowly in dimensions `(2, 3)` (wavelength `200 * pi`). Rotating `q` by `3 * theta` and `k` by `1 * theta` yields `1.266475`, matching rotating `q` by the relative offset `(3 - 1) * theta` against unrotated `k` to six decimal places. In the Pre-LN step, LayerNorm scales `x` before the ReLU FFN while the unnormalized residual `x` adds directly into `[2.0, 4.4025, 6.1342, 7.8658]`. [src:vaswani-2017] [src:su-2021-rope] [src:xiong-2020-preln]
```

## Trace

```quarry-trace
caption: Compare the three Transformer architecture layouts [src:d2l-attn]
columns:
- Layout
- Attention sublayers
- Typical tasks
rows:
- cells:
  - Encoder-only
  - Bidirectional self-attention
  - Classification, retrieval embeddings, token tagging
  text: Sees full input context in both directions; cannot directly sample left-to-right continuations. [src:d2l-attn]
- cells:
  - Decoder-only
  - Causal self-attention
  - Autoregressive text/code generation, prompt completion
  text: Processes prompt and generated tokens in one uniform causal stack with KV caching. [src:d2l-attn]
- cells:
  - Encoder-decoder
  - Bidirectional encoder + causal decoder + cross-attention
  - Translation, summarization, sequence transduction
  text: Separates bidirectional source encoding from autoregressive target generation via cross-attention. [src:vaswani-2017]
```

## The trap

In a Pre-LN Transformer stack, omitting the final LayerNorm after the last block passes the accumulated unnormalized sum of all `N` residual branches directly into the output linear head. As depth `N` grows, residual activation variance grows linearly with `N`, skewing initial logit scales and destabilizing cross-entropy gradients. [src:xiong-2020-preln]

## Quick checks

```quarry-quick
- id: deep-learning/recurrent-attention-and-sequence-models/transformer-blocks-and-positional-encoding/rope-relative-offset-property
  q: How does Rotary Position Embedding (RoPE) encode relative token distance inside attention without adding a separate bias matrix?
  a: RoPE multiplies each 2D pair of `q_m` and `k_n` by rotation matrices `R(m * theta)` and `R(n * theta)` so their inner product equals `q_m^T R((n - m) * theta) k_n`, where the positional rotation factor depends only on offset `m - n` alongside the vectors `q_m` and `k_n`.
  why: Orthogonal rotation matrices satisfy `R(a)^T R(b) = R(b - a)`, collapsing absolute positions into their difference.
  cite: su-2021-rope
- id: deep-learning/recurrent-attention-and-sequence-models/transformer-blocks-and-positional-encoding/preln-vs-postln-residual-path
  q: How does the placement of LayerNorm differ between Pre-LN and Post-LN Transformer blocks?
  a: Pre-LN computes `x + Sublayer(LN(x))`, keeping an unmodified identity skip connection across blocks, whereas Post-LN computes `LN(x + Sublayer(x))`, placing LayerNorm directly on the residual trunk.
  why: In Post-LN, backpropagated gradients must pass through every block's LayerNorm Jacobian along the residual path, increasing sensitivity to learning-rate warmup.
  cite: xiong-2020-preln
- id: deep-learning/recurrent-attention-and-sequence-models/transformer-blocks-and-positional-encoding/transformer-layout-choices
  q: Which attention sublayers appear in an encoder-decoder Transformer architecture that do not appear in a decoder-only Transformer?
  a: An encoder-decoder architecture adds bidirectional self-attention in its encoder blocks and a cross-attention sublayer in its decoder blocks where `Q` comes from the decoder and `K, V` come from encoder outputs.
  why: Decoder-only models use causal self-attention exclusively over one concatenated token stream.
  cite: vaswani-2017
```
