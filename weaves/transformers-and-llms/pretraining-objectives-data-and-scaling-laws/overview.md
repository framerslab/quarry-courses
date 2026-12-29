---
id: "4fa03c50-a685-59a9-8172-be06c86c35b6"
slug: overview
title: Pretraining objectives, data, and scaling laws
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - next-token-cross-entropy-and-perplexity
  - corpus-filtering-deduplication-and-data-mixes
  - compute-optimal-chinchilla-scaling-laws
  - pretraining-stability-lr-schedules-and-parallelism
---

# Pretraining objectives, data, and scaling laws

## The story

Derive shifted next-token cross-entropy, perplexity, and tokenizer-independent bits per byte, engineer multi-stage filtering and MinHash LSH deduplication pipelines, allocate compute via 6ND Chinchilla scaling laws, and configure AdamW, learning-rate schedules, mixed precision, and 3D parallelism.

## Vocabulary

```quarry-vocab
- id: perplexity
  term: perplexity
  plain: The exponentiated mean next-token negative log-likelihood exp(L), measuring the effective branching factor of a model's token predictions under its own tokenizer.
- id: minhash-deduplication
  term: MinHash LSH deduplication
  plain: A near-duplicate detection method that hashes document k-shingles into compact signatures and compares only documents whose signature bands match, so few pairs need checking when few documents collide.
- id: compute-optimal-frontier
  term: compute-optimal frontier
  plain: The parameter count N*(C) and token count D*(C) that minimize pretraining cross-entropy loss for a fixed training FLOP budget C ~= 6 * N * D.
- id: weight-decay
  term: decoupled weight decay (AdamW)
  plain: Multiplying weights by (1 - lr * lambda) directly during parameter updates rather than adding L2 gradient terms into Adam's adaptive moment denominators.
- id: tensor-parallelism
  term: Tensor Parallelism (TP)
  plain: Sharding individual weight matrices across GPUs along column and row axes so multiple accelerators jointly execute one layer's matrix multiplications via all-reduce collectives.
```
