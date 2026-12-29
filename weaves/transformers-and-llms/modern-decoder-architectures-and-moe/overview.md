---
id: b76f3206-8ac4-594a-b584-f311afd9e767
slug: overview
title: Modern decoder architectures and Mixture of Experts
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/modern-decoder-architectures-and-moe
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - encoder-decoder-vs-decoder-only-designs
  - mqa-gqa-and-flash-attention-memory
  - sparse-mixture-of-experts-and-routing
  - multimodal-llms-vision-encoders-and-tool-tokens
---

# Modern decoder architectures and Mixture of Experts

## The story

Compare encoder-only, encoder-decoder, and decoder-only attention masks, derive Grouped-Query Attention and tiled online-softmax FlashAttention, analyze Sparse Mixture-of-Experts routing and load-balancing losses, and integrate vision patch projectors with tool tokens.

## Vocabulary

```quarry-vocab
- id: cross-attention
  term: cross-attention
  plain: An attention layer whose queries project from decoder hidden states while keys and values project from a separate encoder output sequence.
- id: grouped-query-attention
  term: Grouped-Query Attention (GQA)
  plain: An attention layout that assigns n_q query heads to n_kv key-value head groups (1 < n_kv < n_q) so g = n_q / n_kv query heads share each key and value head.
- id: online-softmax
  term: online softmax
  plain: A single-pass tiled algorithm that tracks a running maximum m_i and running denominator l_i across key blocks so attention outputs match exact full-matrix softmax without storing the N x N score matrix.
- id: mixture-of-experts
  term: Sparse Mixture of Experts (MoE)
  plain: A transformer block that replaces a dense FFN with E parallel expert networks and a learned router dispatching each token to only its top-k experts.
- id: patch-embedding
  term: patch embedding
  plain: A linear projection mapping each P x P x C flattened image tile into a single d_vis vector so visual inputs enter a transformer as a sequence of tokens.
```
