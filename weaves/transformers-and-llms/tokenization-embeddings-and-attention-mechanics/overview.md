---
id: "0181a2da-4ad1-56cc-9a79-057331d04dfb"
slug: overview
title: Tokenization, embeddings, and attention mechanics
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - bpe-wordpiece-and-subword-tokenization
  - causal-self-attention-and-multi-head-projections
  - rope-alibi-and-positional-schemes
  - pre-ln-rmsnorm-swiglu-and-residual-streams
---

# Tokenization, embeddings, and attention mechanics

## The story

Convert raw UTF-8 strings into integer token IDs and dense embedding vectors, derive causal multi-head scaled dot-product attention, encode sequence order with RoPE and ALiBi, and assemble a modern Pre-RMSNorm SwiGLU transformer block.

## Vocabulary

```quarry-vocab
- id: subword-tokenization
  term: subword tokenization
  plain: A mapping that turns UTF-8 text into integer IDs from a fixed vocabulary of frequent byte sequences and character pieces, and turns IDs back into text.
- id: causal-mask
  term: causal mask
  plain: An upper-triangular matrix that adds negative infinity to attention scores for positions j > i so softmax assigns zero weight to future tokens.
- id: scaled-dot-product-attention
  term: scaled dot-product attention
  plain: An attention operator that computes softmax((Q K^T) / sqrt(d_k)) V, dividing raw inner products by the square root of head width d_k.
- id: rotary-position-embedding
  term: Rotary Position Embedding (RoPE)
  plain: A positional scheme that rotates paired coordinates of query and key vectors by angles proportional to token index so positions enter their inner products only through the relative offset (m - n).
- id: residual-stream
  term: residual stream
  plain: The additive vector pathway x_(l+1) = x_l + F(Norm(x_l)) carried through every transformer block from input embeddings to the output unembedding matrix.
```
