---
id: "1f9005b9-a508-5d60-9c2e-195838c07dd3"
slug: overview
title: Inference, KV cache, quantization, and long context
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/inference-kv-cache-quantization-and-long-context
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - prefill-decode-and-kv-cache-accounting
  - sampling-temperature-top-p-and-structured-decoding
  - post-training-quantization-and-speculative-decoding
  - long-context-rope-scaling-and-paged-attention
---

# Inference, KV cache, quantization, and long context

## The story

Account for prefill and decode hardware bottlenecks with exact KV-cache memory formulas, control token sampling with temperature, nucleus truncation, and finite-state grammar masks, reduce weight storage with affine quantization and verify drafted tokens with exact speculative decoding under bandwidth-bound regimes, and extend or manage sequence windows with RoPE frequency scaling, sliding-window attention, PagedAttention, and prefix caching.

## Vocabulary

```quarry-vocab
- id: kv-cache
  term: KV cache
  plain: Stored key and value attention tensors from earlier tokens across all layers so autoregressive decoding reuses past projections instead of recomputing them.
- id: arithmetic-intensity
  term: arithmetic intensity
  plain: The ratio of floating-point operations to memory bytes transferred (FLOPs per byte), which shows whether compute or memory bandwidth sets the lower speed ceiling for a kernel.
- id: nucleus-sampling
  term: nucleus (top-p) sampling
  plain: Truncating the sorted next-token probability distribution to the smallest prefix whose cumulative mass reaches at least p, then renormalizing and sampling.
- id: affine-quantization
  term: affine quantization
  plain: Mapping floating-point values onto low-bit integers with a scale factor s and optional zero-point z via q = clamp(round(x / s) + z, q_min, q_max).
- id: paged-attention
  term: PagedAttention
  plain: Storing each sequence's KV cache in fixed-size non-contiguous GPU memory blocks indexed by a per-sequence block table, mirroring operating-system virtual memory paging.
```
