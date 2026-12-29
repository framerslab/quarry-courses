---
id: "4f9bbf02-b0ee-5cab-adab-d5bf2af41a97"
slug: pre-ln-rmsnorm-swiglu-and-residual-streams
title: Pre-LN, RMSNorm, SwiGLU, and residual streams
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: xiong-preln
    publisher: ICML / arXiv
    title: On Layer Normalization in the Transformer Architecture
    url: https://arxiv.org/pdf/2002.04745
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: zhang-rmsnorm
    publisher: NeurIPS / arXiv
    title: Root Mean Square Layer Normalization
    url: https://arxiv.org/pdf/1910.07467
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: shazeer-glu
    publisher: arXiv
    title: GLU Variants Improve Transformer
    url: https://arxiv.org/pdf/2002.05202
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch, Assignment 1 (basics): Building a Transformer LM'
    url: https://raw.githubusercontent.com/stanford-cs336/assignment1-basics/a158843b20107949f1a8d7df1b05cd33b9166712/cs336_assignment1_basics.pdf
    accessed: "2026-12-24"
    license: MIT
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.1: The Transformer Block'
    url: https://d2l.ai/chapter_transformers/transformer-block.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-normalization
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 7.3: Normalization Layers'
    url: https://d2l.ai/chapter_convolutional-modern/batch-norm.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: gemm-sizing
    publisher: arXiv
    title: The Case for Co-Designing Model Architectures with Hardware
    url: https://arxiv.org/html/2401.14489
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: VI-B Analysis and VII-B SwiGLU Activation Functions
---

# Pre-LN, RMSNorm, SwiGLU, and residual streams

## In plain words

A transformer block alternates an attention sublayer and a position-wise feed-forward network (FFN) wrapped in residual connections and normalization. The 2017 **Post-LN** layout placed normalization on the residual sum: `x_(l+1) = Norm(x_l + Sublayer(x_l))`. Modern LLMs adopt **Pre-LN**: `x_(l+1) = x_l + Sublayer(Norm(x_l))`, with one final normalization layer right before the output unembedding projection. [src:xiong-preln] [src:cs336] Pre-LN keeps an unscaled identity path through the **residual stream**, so backpropagated gradients have a direct path to early layers that bypasses the sublayers and their normalization. [src:d2l]

Transformers normalize across the hidden dimension `d_model` of each individual token rather than across the batch axis, so a token is treated the same at every batch size, down to batch size 1 decoding, and sequences may vary in length. [src:d2l-normalization] [src:zhang-rmsnorm] **LayerNorm** centers each vector by subtracting mean `mu`, divides by `sqrt(sigma^2 + eps)`, and applies learned gain `g` and bias `b`. [src:d2l-normalization] **RMSNorm** drops mean centering and bias, computing `x / sqrt((1 / d_model) sum(x_i^2) + eps) * g`; this needs one statistic per token instead of two, and multiplying `x` by a positive factor leaves the output almost unchanged as long as the mean square is far larger than `eps`. [src:d2l] [src:zhang-rmsnorm]

Classic transformer FFNs apply two linear maps around ReLU (as in the original 2017 Transformer) or GELU with hidden width `d_ff = 4 * d_model`, holding `8 * d_model^2` weights (bias vectors are left out here and below). Modern decoders replace this with **SwiGLU**, a gated linear unit using three matrices: `FFN_SwiGLU(x) = (SiLU(x W_gate) * (x W_up)) W_down`, where `SiLU(z) = z * sigmoid(z)` and `*` is element-wise multiplication. [src:d2l] To match the budget of `8 * d_model^2` weights across three matrices instead of two, SwiGLU sets `d_ff` near `(8 / 3) * d_model` (rounded in practice to a multiple such as 64 to suit the hardware). [src:d2l] [src:cs336]

## Picture

```quarry-visual
caption: A modern Pre-RMSNorm decoder block keeps an unbroken identity residual stream across causal attention and SwiGLU FFN sublayers. [src:cs336]
alt: Top-down flowchart showing residual stream x entering RMSNorm then Causal Attention, adding back to x at a residual sum node, then entering a second RMSNorm and SwiGLU FFN, and adding back to the residual stream.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        X[Residual stream x] --> N1[RMSNorm]
        N1 --> ATT[Causal Attention + RoPE]
        X --> ADD1((+))
        ATT --> ADD1
        ADD1 --> N2[RMSNorm]
        N2 --> FFN[SwiGLU FFN]
        ADD1 --> ADD2((+))
        FFN --> ADD2
        ADD2 --> OUT[Next block input]
    title: Pre-RMSNorm SwiGLU decoder block
  alt: Top-down flowchart showing residual stream x entering RMSNorm then Causal Attention, adding back to x at a residual sum node, then entering a second RMSNorm and SwiGLU FFN, and adding back to the residual stream.
```

![Top-down flowchart showing residual stream x entering RMSNorm then Causal Attention, adding back to x at a residual sum node, then entering a second RMSNorm and SwiGLU FFN, and adding back to the residual stream.](./assets/diagrams/pre-ln-rmsnorm-swiglu-and-residual-streams-picture-1.svg)

## Why it works

In Post-LN, expected gradient norms near the output layer scale larger than those near the input at initialization, making deep training sensitive to learning-rate warmup. [src:xiong-preln] Modern decoders combine Pre-LN, RMSNorm, and SwiGLU: the identity path brings the gradient to every block, RMSNorm computes one statistic per token where LayerNorm computes two and reached comparable quality in its authors' experiments, and SwiGLU reached lower perplexity than ReLU or GELU at matched size. [src:d2l] [src:zhang-rmsnorm] [src:shazeer-glu]

## The rule

Wire each block as `x = x + Attention(RMSNorm(x))` followed by `x = x + SwiGLU(RMSNorm(x))`, place one final `RMSNorm` before `W_U`, and size SwiGLU `d_ff` near `(8 / 3) * d_model` rounded to a hardware tile multiple (such as 128 or 256). [src:cs336] [src:gemm-sizing]

## How to do it

1. Normalize each token across the last axis (`d_model`) by dividing `x` by its root mean square `sqrt(mean(x^2) + eps)` and multiplying by the learned gain vector `g` (yielding the normalized vector `x_norm`). [src:cs336]
2. Pass the normalized tensor into causal attention, then add the unnormalized input `x` back to the attention output. [src:cs336]
3. Apply a second `RMSNorm` to the updated residual stream before entering the FFN, producing `x_ffn`. [src:cs336]
4. Compute two parallel projections `SiLU(x_ffn @ W_gate)` and `x_ffn @ W_up` of width `d_ff`, multiply them element-wise into the gated hidden vector, project through `W_down`, and add to the residual stream. [src:cs336]
5. Apply one final `RMSNorm` to the final residual hidden states after the last transformer block before multiplying by `W_U` to produce vocabulary logits. [src:cs336]

## Worked example

```quarry-example
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/rmsnorm-and-swiglu-block
  title: Compare LayerNorm vs RMSNorm and trace a Pre-RMSNorm SwiGLU residual update
  code: |
    import numpy as np

    x = np.array([2.0, -1.0, 0.5, 3.5])
    eps = 1e-6

    ln = (x - x.mean()) / np.sqrt(x.var() + eps)
    rms = x / np.sqrt(np.mean(x ** 2) + eps)

    print("LayerNorm:", np.round(ln, 4).tolist())
    print("RMSNorm  :", np.round(rms, 4).tolist())

    rng = np.random.default_rng(3)
    d_model = 4
    d_ff_swiglu = 6
    W_gate = rng.normal(0.0, 0.4, size=(d_model, d_ff_swiglu))
    W_up = rng.normal(0.0, 0.4, size=(d_model, d_ff_swiglu))
    W_down = rng.normal(0.0, 0.4, size=(d_ff_swiglu, d_model))

    def silu(z):
        return z / (1.0 + np.exp(-z))

    h = silu(rms @ W_gate) * (rms @ W_up)
    y = x + (h @ W_down)
    print("Pre-RMSNorm SwiGLU residual:", np.round(y, 4).tolist())

    d_ref = 4096
    std_params = 2 * d_ref * (4 * d_ref)
    d_ff_match = int(round((8 / 3) * d_ref / 256) * 256)
    swiglu_params = 3 * d_ref * d_ff_match
    print(f"d=4096 std FFN params: {std_params:,}, SwiGLU (d_ff={d_ff_match}) params: {swiglu_params:,}")
  stdin: ""
  output: |
    LayerNorm: [0.4472, -1.3416, -0.4472, 1.3416]
    RMSNorm  : [0.9562, -0.4781, 0.239, 1.6733]
    Pre-RMSNorm SwiGLU residual: [2.0291, -1.3704, 0.5903, 3.8099]
    d=4096 std FFN params: 134,217,728, SwiGLU (d_ff=11008) params: 135,266,304
  text: LayerNorm shifts `x` to zero mean (`sum = 0`), whereas RMSNorm rescales solely by root-mean-square magnitude while preserving signs. At `d_model = 4096`, a 3-matrix SwiGLU with `d_ff = 11008` holds `135,266,304` weights, closely matching the `134,217,728` weights of a 2-matrix `4 * d_model` FFN.
```

## Trace

```quarry-trace
caption: Compare classic 2017 transformer block choices against modern decoder defaults
columns:
- Component
- "2017 Transformer"
- Modern LLM default
rows:
- cells:
  - Norm placement
  - 'Post-LN: Norm(x + F(x))'
  - 'Pre-LN: x + F(Norm(x)) per sublayer; one final Norm after block stack'
  text: Xiong et al. could remove the warmup stage for their Pre-LN Transformers, while Post-LN training depended on it. [src:xiong-preln]
- cells:
  - Norm operator
  - LayerNorm (mean + var + gain + bias)
  - RMSNorm (root mean square + gain)
  text: On `(2, -1, 0.5, 3.5)` it keeps every sign, while LayerNorm turns `0.5` into `-0.4472`.
- cells:
  - FFN activation
  - Two matrices, ReLU, d_ff = 4d
  - Three matrices, SwiGLU, d_ff ~= (8/3)d
  text: 'The third matrix is paid for by a narrower hidden layer: `11,008` units instead of `16,384` at `d_model = 4096`.'
```

## The trap

Omitting the final normalization layer before `W_U` in a Pre-LN stack hands the unembedding badly scaled inputs, because at initialization the scale of the residual stream grows with depth `L`. [src:xiong-preln] [src:cs336] Similarly, keeping `d_ff = 4 * d_model` when switching to 3-matrix SwiGLU increases the FFN's weight count and FLOPs by 50%. [src:shazeer-glu]

## Quick checks

```quarry-quick
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/swiglu-width-ratio
  q: Why does a SwiGLU FFN set `d_ff` near `(8 / 3) * d_model` instead of `4 * d_model`?
  a: SwiGLU uses three matrices (`W_gate`, `W_up`, `W_down`) instead of two, so `3 * d_model * (8/3 * d_model) = 8 * d_model^2` matches the weight count of a standard `4 * d_model` two-matrix FFN, bias vectors left out.
  why: Keeping the parameter count matched isolates the effect of multiplicative gating from raw model size.
  cite: shazeer-glu
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/layernorm-vs-batchnorm
  q: Why do transformer decoders normalize across the feature axis of each token (LayerNorm/RMSNorm) rather than across the batch axis (BatchNorm)?
  a: Per-token normalization keeps padding tokens, other sequences, and the batch size out of each token's statistics, so it behaves the same in batch training and in single-token autoregressive decoding.
  why: The mean and the scale come only from the token's own `d_model` features. Attention and the loss need their own padding masks.
  cite: d2l-normalization
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/rmsnorm-operation
  q: Which statistic present in LayerNorm does RMSNorm omit when normalizing vector `x`?
  a: The sample mean `mu` (and the additive shift parameter `b`); RMSNorm divides `x` directly by `sqrt(mean(x^2) + eps)`.
  why: The mean square of `x` is the only statistic that RMSNorm needs per token, where LayerNorm needs a mean and a variance.
  cite: zhang-rmsnorm
```
