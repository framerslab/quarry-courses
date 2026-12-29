---
id: b4311761-bd7d-54be-b4b5-69359cf4538c
slug: long-context-rope-scaling-and-paged-attention
title: Long context, RoPE scaling, and PagedAttention
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/long-context-rope-scaling-and-paged-attention
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: roformer-2021
    publisher: arXiv / Zhuiyi Technology
    title: 'RoFormer: Enhanced Transformer with Rotary Position Embedding'
    url: https://arxiv.org/abs/2104.09864
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: yarn-2023
    publisher: arXiv / Nous Research
    title: 'YaRN: Efficient Context Window Extension of Large Language Models'
    url: https://arxiv.org/abs/2309.00071
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: mistral-2023
    publisher: arXiv / Mistral AI
    title: Mistral 7B
    url: https://arxiv.org/abs/2310.06825
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: pagedattention-2023
    publisher: arXiv / UC Berkeley
    title: Efficient Memory Management for Large Language Model Serving with PagedAttention
    url: https://arxiv.org/abs/2309.06180
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: sglang-2024
    publisher: arXiv / UC Berkeley
    title: 'SGLang: Efficient Execution of Structured Language Model Programs'
    url: https://arxiv.org/abs/2312.07104
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
---

# Long context, RoPE scaling, and PagedAttention

## In plain words

Modern Transformers encode token order with **Rotary Position Embedding (RoPE)**, rotating each 2D pair `(2i, 2i+1)` of query and key vectors at position `m` by angle `m * theta_i`, where `theta_i = base^(-2*i / d)`. Because dot products of rotated pairs depend solely on `(m - n) * theta_i`, attention scores encode relative distance directly. Extending context length by factor `s = L_target / L_train` without modifying frequencies pushes long-wavelength pairs into unseen phase angles. **Linear Position Interpolation (PI)** divides every position by `s` (`m / s`), crowding neighboring local tokens together; **NTK-aware scaling** instead raises the RoPE base to `base' = base * s^(d / (d - 2))`, stretching low-frequency dimensions while preserving high-frequency local resolution; and **YaRN** partitions dimensions by wavelength (leaving short wavelengths unscaled, interpolating long wavelengths, and blending the middle band) alongside an attention logit temperature factor `sqrt(1 / t) = 0.1 * ln(s) + 1`. [src:roformer-2021] [src:yarn-2023]

To bound per-layer attention memory on long streams, **Sliding-Window Attention (SWA)** (used in Mistral 7B) restricts each token at layer `l` to attend to at most `W` positions (itself and the preceding `W - 1` tokens), capping each layer's KV ring buffer at `W` slots regardless of total stream length. Across `N` stacked layers, each layer extends reach by `W - 1` earlier positions for a maximum receptive field of `1 + N * (W - 1)` tokens, trading verbatim single-hop recall of distant tokens for constant `O(W)` cache size per layer. [src:mistral-2023]

Even with full attention, naive serving engines pre-allocate a contiguous KV buffer of length `max_seq_len` per request, causing **internal fragmentation** (reserved future slots never reached before `[EOS]` when actual lengths vary), while contiguous reservations of differing sizes introduce **external fragmentation** (unusable gaps between variable-length buffers). **PagedAttention** (vLLM) divides each sequence's KV cache into fixed-size blocks (for example `B = 16` tokens) stored non-contiguously in a GPU block pool and indexed via a logical-to-physical **block table**, capping internal waste at `B - 1` tokens per sequence. Because blocks are addressed indirectly, **prefix caching** (such as vLLM block hashing and SGLang **RadixAttention**) maps identical leading system prompts or shared few-shot prefixes from multiple requests onto the same read-only physical KV blocks via copy-on-write, skipping redundant prefill compute and duplicate KV storage. [src:pagedattention-2023] [src:sglang-2024]

## Picture

```quarry-visual
caption: PagedAttention maps logical sequence blocks onto non-contiguous physical GPU blocks and shares immutable prefix blocks across requests. [src:pagedattention-2023] [src:sglang-2024]
alt: 'A left-to-right flowchart in which arrows directly connect logical sequence blocks to physical KV blocks: both requests'' logical prefix blocks point to one shared physical KV block, while each request''s logical unique block points to its own separate physical KV block.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A0[Req A: Logical prefix blk] --> PS[Shared phys KV blk]
        B0[Req B: Logical prefix blk] --> PS
        A1[Req A: Logical unique blk] --> PA[Phys KV blk A]
        B1[Req B: Logical unique blk] --> PB[Phys KV blk B]
    title: PagedAttention logical-to-physical block mapping with shared prefix
  alt: 'A left-to-right flowchart in which arrows directly connect logical sequence blocks to physical KV blocks: both requests'' logical prefix blocks point to one shared physical KV block, while each request''s logical unique block points to its own separate physical KV block.'
```

![A left-to-right flowchart in which arrows directly connect logical sequence blocks to physical KV blocks: both requests' logical prefix blocks point to one shared physical KV block, while each request's logical unique block points to its own separate physical KV block.](./assets/diagrams/long-context-rope-scaling-and-paged-attention-picture-1.svg)

## Why it works

In Kwon et al.'s serving experiments, contiguous `max_seq_len` KV pre-allocation left 60% to 80% of allocated KV-cache memory unused under variable-length workloads, directly capping concurrent batch throughput. [src:pagedattention-2023] On the positional-encoding side, uniform linear position interpolation compresses high-frequency pairs too aggressively and blurs fine local token order, whereas separating scaling by wavelength preserves local resolution while bringing long-range rotations back inside trained phase bounds. [src:yarn-2023]

## The rule

Compute RoPE angles via `m * base^(-2*i / d)` and extend beyond `L_train` with NTK base scaling `base' = base * s^(d / (d - 2))` or YaRN wavelength-band interpolation plus attention temperature `sqrt(1 / t) = 0.1 * ln(s) + 1`; manage KV memory in fixed `B`-token paged blocks indexed by per-sequence block tables, hashing immutable prefix blocks for cross-request sharing. [src:roformer-2021] [src:yarn-2023] [src:pagedattention-2023]

## How to do it

1. Compute each RoPE pair's wavelength `lambda_i = 2 * pi / theta_i` against `L_train` to partition dimensions into YaRN's three bands: short wavelengths that complete many cycles (unscaled), long wavelengths spanning partial cycles (interpolated by `s`), and intermediate wavelengths (linearly blended between the two). [src:yarn-2023]
2. When deploying Sliding-Window Attention with window `W`, implement a fixed-size rolling KV ring buffer of length `W` per layer using modulo indexing `pos % W` so memory stays `O(W)` on long streams. [src:mistral-2023]
3. Choose a PagedAttention block size `B` (commonly `16` or `32` tokens) balancing low internal fragmentation (`<= B - 1` wasted slots per sequence) against GPU block-table lookup and kernel coalescing overhead. [src:pagedattention-2023]
4. Place deterministic, byte-identical static system instructions and shared documents before per-request variables so prefix caches (block-hash tables or radix trees) can match and share those leading KV blocks across requests with identical prefixes. [src:sglang-2024]
5. Evaluate long-context models with needle-in-a-haystack retrieval across all depths and context positions, not average perplexity alone, because sliding-window or poorly scaled RoPE layers can show smooth perplexity while missing distant facts. [src:yarn-2023] [src:mistral-2023]

## Worked example

```quarry-example
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/long-context-rope-scaling-and-paged-attention/rope-yarn-and-paged-kv-numpy
  title: Compare RoPE Linear PI vs NTK angles and calculate contiguous vs paged+prefix KV slots
  code: |-
    import numpy as np

    # RoPE rotation angles at m=4096 for d=8, base=10000, extension scale s=4
    d, base, scale = 8, 10000.0, 4.0
    i = np.arange(0, d, 2)
    theta_std = base ** (-i / d)
    base_ntk = base * (scale ** (d / (d - 2)))
    theta_ntk = base_ntk ** (-i / d)
    pos = 4096.0
    print("Angles at m=4096 (rad) | Std:", np.round(pos * theta_std, 2).tolist())
    print("Angles at m=4096 (rad) | PI :", np.round((pos / scale) * theta_std, 2).tolist())
    print("Angles at m=4096 (rad) | NTK:", np.round(pos * theta_ntk, 2).tolist())

    # KV slot allocation for 4 requests sharing a 256-token system prefix
    lens = [300, 520, 1024, 380]
    max_len, block_sz, prefix = 4096, 16, 256
    contig_slots = len(lens) * max_len
    used_slots = sum(lens)
    paged_blocks = sum((L + block_sz - 1) // block_sz for L in lens)
    paged_slots = paged_blocks * block_sz
    shared_prefix_blocks = prefix // block_sz
    unique_blocks = sum(((L - prefix) + block_sz - 1) // block_sz for L in lens)
    prefix_slots = (shared_prefix_blocks + unique_blocks) * block_sz
    print(f"KV slots: actual={used_slots} | contig={contig_slots} | paged(B=16)={paged_slots} | paged+prefix={prefix_slots}")
  stdin: ""
  output: |
    Angles at m=4096 (rad) | Std: [4096.0, 409.6, 40.96, 4.1]
    Angles at m=4096 (rad) | PI : [1024.0, 102.4, 10.24, 1.02]
    Angles at m=4096 (rad) | NTK: [4096.0, 258.03, 16.25, 1.02]
    KV slots: actual=2224 | contig=16384 | paged(B=16)=2240 | paged+prefix=1472
  text: At position `m = 4096`, Linear PI compresses every RoPE frequency by `4x` (shrinking the highest-frequency pair from `4096.0` to `1024.0` rad), whereas NTK-aware scaling keeps the highest-frequency local pair at `4096.0` rad while compressing the lowest-frequency pair to `1.02` rad, matching PI at the long-wavelength end. Across the 4 requests (`2224` total tokens), contiguous `max_seq_len = 4096` allocation reserves `16384` slots, PagedAttention (`B = 16`) uses `2240` slots (only `16` wasted slots total), and sharing the 256-token system prefix drops physical slots to `1472`. [src:yarn-2023] [src:pagedattention-2023] [src:sglang-2024]
```

## Trace

```quarry-trace
caption: Compare KV cache memory layouts and long-context mechanisms [src:mistral-2023] [src:pagedattention-2023] [src:sglang-2024]
columns:
- Mechanism
- KV memory layout
- Primary constraint or tradeoff
rows:
- cells:
  - Contiguous max_seq_len buffer
  - One flat slice of max_seq_len per request
  - Reserving equally sized max_seq_len slices causes high internal fragmentation when actual lengths vary; external fragmentation arises when contiguous reservation sizes vary
  text: Simple pointer arithmetic, though Kwon et al.'s experiments measured 60% to 80% unused space within allocated KV-cache memory. [src:pagedattention-2023]
- cells:
  - Sliding-Window Attention
  - Fixed rolling ring buffer of W slots per layer
  - Constant O(W) per-layer KV memory; indirect multi-hop recall beyond W tokens
  text: Information older than W tokens must be compressed into intermediate hidden states and relayed hop by hop across stacked layers, which degrades exact verbatim recall compared to direct full-context attention. [src:mistral-2023]
- cells:
  - PagedAttention
  - Non-contiguous B-token blocks + block table
  - Bounds internal waste to `<= B - 1` tokens per request; adds block-table indirection in attention kernel
  text: Removes external fragmentation because every physical block has identical size. [src:pagedattention-2023]
- cells:
  - Prefix caching / RadixAttention
  - Reference-counted shared prefix blocks (copy-on-write)
  - Reuses KV blocks and skips prefill for shared prefixes; requires byte-identical prefix tokens
  text: Differing timestamps or user IDs prevent KV block reuse from the first differing token onward (any identical cacheable prefix before that token can still hit). [src:sglang-2024]
```

## The trap

Placing a per-request timestamp, UUID, or user-specific variable at the start of a system prompt prevents prefix caching from sharing subsequent blocks: because autoregressive attention is causal, changing token `0` alters every subsequent key-value vector even when the remaining thousands of prompt tokens are identical. [src:sglang-2024]

## Quick checks

```quarry-quick
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/long-context-rope-scaling-and-paged-attention/ntk-yarn-vs-linear-pi
  q: Why do NTK-aware scaling and YaRN scale low-frequency RoPE dimensions more heavily than high-frequency dimensions when extending context length?
  a: High-frequency dimensions complete many full rotations within `L_train` and encode fine local token distances, so scaling them uniformly crowds nearby tokens; low-frequency dimensions span the full window and are the pairs that hit out-of-distribution angles past `L_train`.
  why: Partitioning scaling by wavelength preserves local position resolution while keeping global phases inside the trained range.
  cite: yarn-2023
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/long-context-rope-scaling-and-paged-attention/swa-receptive-field
  q: In a 32-layer Transformer where every layer uses Sliding-Window Attention with window `W = 4096` (including the current token), what is the maximum per-layer KV buffer size and the maximum multi-layer receptive field?
  a: Each layer stores at most `W = 4096` token slots in its rolling KV buffer. Because each layer attends to the current token plus `W - 1 = 4095` earlier positions, stacking 32 layers gives a maximum receptive field of `1 + 32 * (4096 - 1) = 131,041` tokens.
  why: Each of the 32 layers extends reach by `W - 1 = 4095` earlier positions from the previous layer's hidden states, plus 1 for the current position.
  cite: mistral-2023
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/long-context-rope-scaling-and-paged-attention/paged-internal-waste-bound
  q: With PagedAttention using block size `B = 16`, what is the maximum number of unused KV token slots wasted per active sequence, and why is external fragmentation zero?
  a: At most `B - 1 = 15` slots are unused in the sequence's final partially filled block; external fragmentation is zero because all physical blocks in the pool are fixed, uniform size `B` and need not be contiguous.
  why: Fixed-size block paging allocates any free physical block to any sequence's logical block table.
  cite: pagedattention-2023
```
