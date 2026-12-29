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
    url: https://arxiv.org/abs/2002.04745
    accessed: "2026-12-10"
    license: All rights reserved
  - id: zhang-rmsnorm
    publisher: NeurIPS / arXiv
    title: Root Mean Square Layer Normalization
    url: https://arxiv.org/abs/1910.07467
    accessed: "2026-12-10"
    license: All rights reserved
  - id: shazeer-glu
    publisher: arXiv
    title: GLU Variants Improve Transformer
    url: https://arxiv.org/abs/2002.05202
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch'
    url: https://cs336.stanford.edu/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: stats-se-ln
    publisher: Stack Exchange (stats.stackexchange.com)
    title: Why Do Transformers Use Layer Norm Instead of Batch Norm
    url: https://stats.stackexchange.com/questions/474440/why-do-transformers-use-layer-norm-instead-of-batch-norm
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
---

# Pre-LN, RMSNorm, SwiGLU, and residual streams

## In plain words

A transformer block alternates an attention sublayer and a position-wise feed-forward network (FFN) wrapped in residual connections and normalization. The 2017 **Post-LN** layout placed normalization on the residual sum: `x_(l+1) = Norm(x_l + Sublayer(x_l))`. Modern LLMs adopt **Pre-LN**: `x_(l+1) = x_l + Sublayer(Norm(x_l))`, with one final normalization layer right before the output unembedding projection. Pre-LN keeps an unscaled identity path through the **residual stream**, so backpropagated gradients flow directly from the loss to early layers without passing through stacked normalization Jacobians. [src:xiong-preln] [src:cs336]

Transformers normalize across the hidden dimension `d_model` of each individual token rather than across the batch axis, keeping behavior identical across variable sequence lengths, padding masks, and batch size 1 decoding. **LayerNorm** centers each vector by subtracting mean `mu`, divides by `sqrt(sigma^2 + eps)`, and applies learned gain `g` and bias `b`. **RMSNorm** drops mean centering and bias, computing `x / sqrt((1 / d_model) sum(x_i^2) + eps) * g`; this removes the mean reduction pass and halves normalization statistics while preserving scale invariance. [src:zhang-rmsnorm] [src:stats-se-ln]

Classic transformer FFNs apply two linear maps around ReLU (as in the original 2017 Transformer) or GELU with hidden width `d_ff = 4 * d_model`, holding `8 * d_model^2` parameters. Modern decoders replace this with **SwiGLU**, a gated linear unit using three matrices: `FFN_SwiGLU(x) = (SiLU(x W_gate) * (x W_up)) W_down`, where `SiLU(z) = z * sigmoid(z)` and `*` is element-wise multiplication. To match the `8 * d_model^2` parameter budget across three matrices instead of two, SwiGLU sets `d_ff` near `(8 / 3) * d_model` (often rounded to a multiple of 256 for tensor-core alignment). [src:shazeer-glu] [src:cs336]

## Picture

```quarry-visual
caption: A modern Pre-RMSNorm decoder block keeps an unbroken identity residual stream across causal attention and SwiGLU FFN sublayers. [src:xiong-preln] [src:shazeer-glu]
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

In Post-LN, expected gradient norms near the output layer scale larger than those near the input at initialization, making deep training sensitive to learning-rate warmup. Modern frontier decoders combine Pre-LN, RMSNorm, and SwiGLU because gradient stability across dozens of layers, lower normalization overhead on memory-bandwidth-bound hardware, and higher quality per FLOP compound directly at multi-billion-parameter scale. [src:xiong-preln] [src:zhang-rmsnorm] [src:shazeer-glu]

## The rule

Wire each block as `x = x + Attention(RMSNorm(x))` followed by `x = x + SwiGLU(RMSNorm(x))`, place one final `RMSNorm` before `W_U`, and size SwiGLU `d_ff` near `(8 / 3) * d_model` rounded to a hardware tile multiple (such as 128 or 256). [src:cs336] [src:shazeer-glu]

## How to do it

1. Normalize each token across the last axis (`d_model`) by dividing `x` by its root mean square `sqrt(mean(x^2) + eps)` and multiplying by the learned gain vector `g` (yielding the normalized vector `x_norm`). [src:zhang-rmsnorm]
2. Pass the normalized tensor into causal attention, then add the unnormalized input `x` back to the attention output. [src:xiong-preln]
3. Apply a second `RMSNorm` to the updated residual stream before entering the FFN, producing `x_ffn`. [src:cs336]
4. Compute two parallel projections `SiLU(x_ffn @ W_gate)` and `x_ffn @ W_up` of width `d_ff`, multiply them element-wise into the gated hidden vector, project through `W_down`, and add to the residual stream. [src:shazeer-glu]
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
  text: LayerNorm shifts `x` to zero mean (`sum = 0`), whereas RMSNorm rescales solely by root-mean-square magnitude while preserving signs. At `d_model = 4096`, a 3-matrix SwiGLU with `d_ff = 11008` holds `135,266,304` weights, closely matching the `134,217,728` weights of a 2-matrix `4 * d_model` FFN. [src:zhang-rmsnorm] [src:shazeer-glu]
```

## Trace

```quarry-trace
caption: Compare classic 2017 transformer block choices against modern decoder defaults [src:xiong-preln] [src:zhang-rmsnorm] [src:shazeer-glu]
columns:
- Component
- "2017 Transformer"
- Modern LLM default
rows:
- cells:
  - Norm placement
  - 'Post-LN: Norm(x + F(x))'
  - 'Pre-LN: x + F(Norm(x)) per sublayer; one final Norm after block stack'
  text: Because sublayer outputs add directly into the residual stream without post-addition normalization, deep Pre-LN models train stably without aggressive warmup tuning. [src:xiong-preln]
- cells:
  - Norm operator
  - LayerNorm (mean + var + gain + bias)
  - RMSNorm (root mean square + gain)
  text: Drops the mean-computation reduction pass per token vector, cutting normalization latency while keeping a single learned gain vector of size `d_model`. [src:zhang-rmsnorm]
- cells:
  - FFN activation
  - Two matrices, ReLU, d_ff = 4d
  - Three matrices, SwiGLU, d_ff ~= (8/3)d
  text: Adds a learned gating projection (`W_gate`) multiplied elementwise with the up-projection (`W_up`) before projecting back down with `W_down`. [src:shazeer-glu]
```

## The trap

Omitting the final normalization layer before `W_U` in a Pre-LN stack allows residual stream norms to grow with depth `L`, producing large output logits and unstable cross-entropy gradients. Similarly, keeping `d_ff = 4 * d_model` when switching to 3-matrix SwiGLU increases FFN parameter count and FLOPs by 50%. [src:xiong-preln] [src:shazeer-glu] [src:cs336]

## Quick checks

```quarry-quick
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/swiglu-width-ratio
  q: Why does a SwiGLU FFN set `d_ff` near `(8 / 3) * d_model` instead of `4 * d_model`?
  a: SwiGLU uses three matrices (`W_gate`, `W_up`, `W_down`) instead of two, so `3 * d_model * (8/3 * d_model) = 8 * d_model^2` matches the parameter count of a standard `4 * d_model` two-matrix FFN.
  why: Keeping the parameter count matched isolates the effect of multiplicative gating from raw model size.
  cite: shazeer-glu
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/layernorm-vs-batchnorm
  q: Why do transformer decoders normalize across the feature axis of each token (LayerNorm/RMSNorm) rather than across the batch axis (BatchNorm)?
  a: Per-token normalization ignores padding tokens, variable sequence lengths, and tiny batch sizes, behaving identically during batch training and single-token autoregressive decoding.
  why: Per-token normalization computes statistics solely across each token's own feature axis `d_model`, avoiding cross-sequence coupling across padding slots or varying batch sizes.
  cite: stats-se-ln
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/pre-ln-rmsnorm-swiglu-and-residual-streams/rmsnorm-operation
  q: Which statistic present in LayerNorm does RMSNorm omit when normalizing vector `x`?
  a: The sample mean `mu` (and the additive shift parameter `b`); RMSNorm divides `x` directly by `sqrt(mean(x^2) + eps)`.
  why: Omitting mean centering removes one reduction pass over `d_model` while maintaining rescaling invariance.
  cite: zhang-rmsnorm
```
