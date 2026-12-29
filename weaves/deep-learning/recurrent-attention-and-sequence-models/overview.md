---
id: "298e7b02-6f6b-572f-917b-c9f365ddf75f"
slug: overview
title: Recurrent, attention, and sequence models
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/recurrent-attention-and-sequence-models
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - rnns-bptt-and-vanishing-gradients
  - lstms-grus-and-gated-memory
  - scaled-dot-product-and-multi-head-attention
  - transformer-blocks-and-positional-encoding
---

# Recurrent, attention, and sequence models

## The story

Unroll recurrent networks through time to trace gradient decay and clipping, inspect gated cell paths in LSTMs and GRUs, compute scaled multi-head attention with causal masks, and assemble Transformer blocks with positional encodings and residual normalization.

## Vocabulary

```quarry-vocab
- id: bptt
  term: backpropagation through time (BPTT)
  plain: Reverse-mode automatic differentiation applied to an unrolled recurrent network, summing parameter gradients across every time step where shared weights appear.
- id: cell-state
  term: LSTM cell state
  plain: A dedicated memory vector updated elementwise through forget and input gates (c_t = f_t * c_(t-1) + i_t * g_t), giving gradients an additive path across time steps.
- id: causal-mask
  term: causal attention mask
  plain: An upper-triangular mask added as negative infinity to attention logits before softmax so token i assigns zero probability weight to future positions j > i.
- id: multi-head-attention
  term: multi-head attention
  plain: Parallel execution of H scaled dot-product attention projections over d_k = d_model / H head dimensions, followed by concatenation and an output linear map W_O.
- id: rope
  term: rotary position embedding (RoPE)
  plain: A positional encoding that rotates pairs of query and key dimensions by position-proportional angles so the positional factor in their dot product depends only on relative token offset m - n.
```
