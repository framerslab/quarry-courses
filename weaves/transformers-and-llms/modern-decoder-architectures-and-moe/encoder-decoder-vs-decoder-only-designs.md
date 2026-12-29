---
id: "1280f92b-34c1-57b6-a600-e1d8258f6240"
slug: encoder-decoder-vs-decoder-only-designs
title: Encoder-decoder vs decoder-only designs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/modern-decoder-architectures-and-moe/encoder-decoder-vs-decoder-only-designs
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
    url: https://arxiv.org/abs/1706.03762
    accessed: "2026-12-10"
    license: All rights reserved
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Speech and Language Processing (3rd ed.): Transformer Architectures'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Encoder-Decoder Transformers'
    url: https://d2l.ai/
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
  - id: cs224n
    publisher: Stanford University
    title: 'CS224n: Pretraining Architectures and Decoder-Only LLMs'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: hf-docs
    publisher: Hugging Face
    title: 'Transformers Documentation: Model Architectures Overview'
    url: https://huggingface.co/docs/transformers/index
    accessed: "2026-12-10"
    license: Apache-2.0
---

# Encoder-decoder vs decoder-only designs

## In plain words

Transformer model families share the same core attention and FFN primitives while differing in which tokens may attend to which others. **Encoder-only** models (such as BERT) apply a full bidirectional mask (`T^2` visible pairs) and train on masked language modeling over selected token positions (replacing most with `[MASK]`, some with a random token, and leaving some unchanged), producing contextual representations for classification, retrieval, and tagging. [src:jurafsky-slp3] [src:hf-docs]

**Encoder-decoder** models (such as the original 2017 Transformer and T5) split source and target processing across two stacks. The encoder applies bidirectional self-attention over `S` source tokens to emit memory states `H_enc` of shape `(S, d_model)`. Each decoder block runs causal self-attention over `T` target tokens, followed by a **cross-attention** sublayer where `Q = H_dec W_Q` has shape `(T, d_k)` while `K = H_enc W_K` and `V = H_enc W_V` have shape `(S, d_k)`, yielding a rectangular `(T, S)` attention matrix. [src:vaswani-2017] [src:d2l]

**Decoder-only** models (such as GPT and Llama) concatenate prompt and completion into one sequence processed under a single causal lower-triangular mask (`T(T + 1) / 2` visible pairs). A hybrid **Prefix-LM** keeps a single parameter stack while allowing bidirectional attention inside the first `p` prefix tokens (`i < p, j < p`) and causal masking across generated positions (`i >= p`). In batched attention, a padding mask sets `pad` key columns to `-inf` across every query row (with `0` on valid keys), while a causal mask sets future positions `j > i` to `-inf` (with `0` for `j <= i`); adding these two additive `0 / -inf` masks to the scaled scores before `softmax` zeroes all disallowed weights. [src:cs224n] [src:hf-docs] [src:d2l]

## Picture

```quarry-visual
caption: Encoder-decoder splits bidirectional source encoding from causal target decoding via cross-attention, while decoder-only uses one causal stack. [src:vaswani-2017] [src:hf-docs]
alt: 'Flowchart comparing two paths: left path shows Source into Bidirectional Encoder into Cross-Attention inside Causal Decoder; right path shows Prompt plus Completion into a single Causal Decoder-Only stack.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        subgraph ED[Encoder-Decoder]
          S[Source 1..S] --> ENC[Bidirectional Encoder]
          TGT[Target 1..T] --> CDEC[Causal Self-Attn]
          ENC --> XATT[Cross-Attn K,V from Enc]
          CDEC --> XATT
          XATT --> Y1[Next target logits]
        end
        subgraph DO[Decoder-Only]
          PC[Prompt + Target] --> DSTACK[Single Causal Stack]
          DSTACK --> Y2[Next token logits]
        end
    title: Encoder-decoder vs decoder-only topology
  alt: 'Flowchart comparing two paths: left path shows Source into Bidirectional Encoder into Cross-Attention inside Causal Decoder; right path shows Prompt plus Completion into a single Causal Decoder-Only stack.'
```

![Flowchart comparing two paths: left path shows Source into Bidirectional Encoder into Cross-Attention inside Causal Decoder; right path shows Prompt plus Completion into a single Causal Decoder-Only stack.](./assets/diagrams/encoder-decoder-vs-decoder-only-designs-picture-1.svg)

## Why it works

Every token in a decoder-only sequence contributes a next-token training gradient during pretraining, whereas masked-token objectives compute loss only on a selected subset of positions (commonly 15%) and encoder-decoder models partition parameters across two separate stacks. [src:cs224n] Conversely, encoder-decoder cross-attention keeps encoder KV states static across all decoding steps and attends bidirectionally across the entire source input. [src:vaswani-2017]

## The rule

Match the attention mask and stack topology to the task interface: use bidirectional self-attention for fixed-input encoding, cross-attention `(T x S)` when source and target live in distinct spaces, and a single causal decoder stack for general autoregressive completion and uniform KV-cache reuse across multi-turn prompts. [src:hf-docs] [src:cs224n]

## How to do it

1. Inspect whether every input position needs bidirectional access to later input positions (encoder or prefix-LM) or strict left-to-right causality (decoder-only). [src:jurafsky-slp3]
2. Construct the `(T, T)` visibility matrix: all ones for encoder-only, lower triangle for decoder-only, or upper-left `p x p` ones plus lower triangle for Prefix-LM. [src:cs224n]
3. In an encoder-decoder cross-attention layer, verify `Q` carries target length `T` while `K` and `V` carry source length `S`, producing attention weights of shape `(h, T, S)`. [src:vaswani-2017]
4. For causal decoder-only self-attention (and for the generated suffix `i >= p` of a Prefix-LM), combine padding masks (setting `pad` key columns to `-inf` and valid keys to `0`) with the causal lower-triangular mask (`j > i` set to `-inf`, `j <= i` set to `0`) by adding both additive `0 / -inf` masks to the scaled scores before `softmax` so both padded and future positions receive zero weight; for encoder-only self-attention and the `p x p` prefix block of a Prefix-LM, apply only the padding mask so bidirectional visibility stays intact. [src:d2l]
5. Account for parameter allocation: a matched-depth encoder-decoder splits total weights across encoder self-attention, decoder self-attention, and cross-attention, whereas a decoder-only model devotes all layers to one causal stack. [src:hf-docs]

## Worked example

```quarry-example
- id: transformers-and-llms/modern-decoder-architectures-and-moe/encoder-decoder-vs-decoder-only-designs/mask-and-cross-attention-shapes
  title: Compare visibility pair counts across masks and trace rectangular cross-attention shapes
  code: |
    import numpy as np

    T = 4
    bidir = np.ones((T, T), dtype=int)
    causal = np.tril(np.ones((T, T), dtype=int))
    prefix_len = 2
    prefix_lm = causal.copy()
    prefix_lm[:prefix_len, :prefix_len] = 1

    print("Bidirectional visible pairs:", int(bidir.sum()))
    print("Causal visible pairs       :", int(causal.sum()))
    print("Prefix-LM (p=2) pairs      :", int(prefix_lm.sum()))
    print("Prefix-LM mask rows:")
    for r in range(T):
        print(f"  q={r}:", prefix_lm[r].tolist())

    S, T_dec, d_k = 3, 2, 4
    rng = np.random.default_rng(5)
    Q_dec = rng.normal(size=(T_dec, d_k))
    K_enc = rng.normal(size=(S, d_k))
    V_enc = rng.normal(size=(S, d_k))

    logits = (Q_dec @ K_enc.T) / np.sqrt(d_k)
    w = np.exp(logits - logits.max(axis=-1, keepdims=True))
    w = w / w.sum(axis=-1, keepdims=True)
    cross_out = w @ V_enc
    print("Cross-attention weights shape:", w.shape, "output shape:", cross_out.shape)
    print("Row sums:", np.round(w.sum(axis=-1), 4).tolist())
  stdin: ""
  output: |
    Bidirectional visible pairs: 16
    Causal visible pairs       : 10
    Prefix-LM (p=2) pairs      : 11
    Prefix-LM mask rows:
      q=0: [1, 1, 0, 0]
      q=1: [1, 1, 0, 0]
      q=2: [1, 1, 1, 0]
      q=3: [1, 1, 1, 1]
    Cross-attention weights shape: (2, 3) output shape: (2, 4)
    Row sums: [1.0, 1.0]
  text: For length `T = 4`, bidirectional attention exposes 16 pairs, causal exposes 10, and Prefix-LM with `p = 2` exposes 11 (allowing `q=0` to attend to `k=1`). In cross-attention with `S = 3` source states and `T_dec = 2` target queries, the weight matrix has rectangular shape `(2, 3)` with each row summing to `1.0`, and the output matches decoder shape `(2, 4)`. [src:vaswani-2017] [src:cs224n]
```

## Trace

```quarry-trace
caption: Compare the three transformer architecture families on mask, loss, and serving cache [src:jurafsky-slp3] [src:hf-docs]
columns:
- Architecture
- Attention mask
- Pretraining objective
rows:
- cells:
  - Encoder-only (BERT)
  - Full bidirectional (T x T)
  - Masked language modeling on selected tokens ([MASK], random, or unchanged)
  text: Cannot generate open-ended sequences autoregressively without external decoding wrappers. [src:jurafsky-slp3]
- cells:
  - Encoder-decoder (T5)
  - Bidirectional enc + causal dec + cross-attn
  - Span corruption or sequence-to-sequence likelihood
  text: Cross-attention caches source K, V once per input while decoder self-attention grows with output length. [src:vaswani-2017]
- cells:
  - Decoder-only (GPT/Llama)
  - Lower-triangular causal across full sequence
  - Predict the next token at every position with a valid target
  text: A position without a successor supplies no next-token loss; during multi-turn serving, new tokens extend the cached KV prefix without re-encoding earlier turns. [src:hf-docs]
```

## The trap

Re-running a Prefix-LM bidirectional prefix mask across new turns in a multi-turn conversation invalidates the cached keys and values of earlier tokens because later prefix tokens become visible to earlier positions, forcing full prompt recomputation instead of incremental KV-cache reuse. [src:cs224n] [src:hf-docs]

## Quick checks

```quarry-quick
- id: transformers-and-llms/modern-decoder-architectures-and-moe/encoder-decoder-vs-decoder-only-designs/cross-attention-matrix-shape
  q: In an encoder-decoder model with `h = 8` heads, encoder source length `S = 50`, and decoder target length `T = 12`, what is the shape of the cross-attention weight tensor?
  a: '`(8, 12, 50)`: `h` heads, `T` decoder query rows, and `S` encoder key columns.'
  why: Each of the `T = 12` decoder queries computes a softmax distribution over all `S = 50` encoder keys.
  cite: vaswani-2017
- id: transformers-and-llms/modern-decoder-architectures-and-moe/encoder-decoder-vs-decoder-only-designs/causal-visible-pairs
  q: For sequence length `T = 8`, how many `(query, key)` pairs are unmasked in causal self-attention compared to bidirectional self-attention?
  a: '`8 * 9 / 2 = 36` pairs in causal self-attention versus `8 * 8 = 64` pairs in bidirectional self-attention.'
  why: Causal masking allows `i + 1` keys for zero-indexed query `i`, summing to `T(T + 1) / 2`.
  cite: d2l
- id: transformers-and-llms/modern-decoder-architectures-and-moe/encoder-decoder-vs-decoder-only-designs/cross-attention-masking
  q: Does the cross-attention sublayer inside a transformer decoder apply a causal lower-triangular mask over encoder outputs?
  a: No; every decoder position may attend to all non-padding encoder positions because the entire source sequence is already given.
  why: Causality applies only to decoder self-attention over target tokens being generated; cross-attention applies only the source padding mask.
  cite: vaswani-2017
```
