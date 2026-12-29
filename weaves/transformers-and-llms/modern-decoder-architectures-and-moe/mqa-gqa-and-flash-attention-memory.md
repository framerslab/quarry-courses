---
id: ceb2cb1c-8463-5f59-8b7f-746589419eea
slug: mqa-gqa-and-flash-attention-memory
title: MQA, GQA, and FlashAttention memory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/modern-decoder-architectures-and-moe/mqa-gqa-and-flash-attention-memory
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ainslie-gqa
    publisher: EMNLP / arXiv
    title: 'GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints'
    url: https://arxiv.org/pdf/2305.13245
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: dao-flash
    publisher: NeurIPS / arXiv
    title: 'FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness'
    url: https://arxiv.org/pdf/2205.14135
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: dao-flash-2
    publisher: arXiv
    title: 'FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning'
    url: https://arxiv.org/pdf/2307.08691
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: d2l-multihead
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.3: Self-Attention and Multiple Heads'
    url: https://d2l.ai/chapter_attention/multihead-attention.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-kv-cache
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.3: The KV Cache and Cache Reduction'
    url: https://d2l.ai/chapter_transformers/kv-cache.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-attention-cost
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 10.5: The Cost of Attention'
    url: https://d2l.ai/chapter_attention/attention-at-scale.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: pytorch-attention
    publisher: PyTorch
    title: 'PyTorch 2.16 documentation: torch.nn.functional.scaled_dot_product_attention'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.functional.scaled_dot_product_attention.html
    accessed: "2026-12-24"
    license: All rights reserved
---

# MQA, GQA, and FlashAttention memory

## In plain words

Standard Multi-Head Attention (MHA) projects `d_model` inputs through `W_Q` of shape `(d_model, n_q * d_head)` and `W_K`, `W_V` of shape `(d_model, n_kv * d_head)` with `n_kv = n_q`, storing one key vector and one value vector per attention head at every layer. [src:d2l-multihead] [src:d2l-kv-cache] During autoregressive decoding, reading the cached KV tensor from GPU High-Bandwidth Memory (HBM) on every generated token requires memory capacity and read bandwidth proportional to `n_kv`. **Multi-Query Attention (MQA)** shares a single key head and single value head across all `n_q` query heads (`n_kv = 1`), shrinking KV cache size by a factor of `n_q`. **Grouped-Query Attention (GQA)** interpolates between MHA and MQA by dividing `n_q` query heads into `n_kv` groups of size `g = n_q / n_kv`, where each group shares one key head and one value head, reducing KV cache bytes by exact factor `g = n_q / n_kv`. [src:ainslie-gqa] [src:d2l-kv-cache]

Even during parallel training or prompt prefill, naive attention materializes the `N x N` score matrix `S = Q K^T / sqrt(d_k)` and probability matrix `P = softmax(S)` in GPU HBM, requiring `O(N^2)` HBM reads and writes alongside the `O(N^2 d_k)` arithmetic operations. [src:dao-flash] [src:d2l-attention-cost] [src:d2l-kv-cache]

**FlashAttention** rewrites exact attention as a tiled, IO-aware kernel executing inside small, high-bandwidth on-chip **SRAM**. It partitions `Q`, `K`, and `V` into blocks sized to fit in SRAM, computes block scores `S_ij` on chip, and maintains per-row **online softmax** running statistics: the running maximum `m_i` and running exponential denominator `l_i`. [src:dao-flash] [src:d2l-attention-cost] When a new key block arrives with maximum `m_new = max(m_i, max(S_ij))`, both `l_i` and the accumulated output `acc` rescale by `exp(m_i - m_new)` before adding the new block's contribution. After scanning all key blocks, dividing `acc / l_i` produces the exact same mathematical result as full-matrix attention while using `O(N)` HBM memory instead of `O(N^2)` and saving only the output `O` and per-row log-sum-exp `L_i = m_i + log(l_i)` (equivalently `(m_i, l_i)`) in HBM. [src:d2l-attention-cost] [src:dao-flash-2] During the backward pass, FlashAttention streams `Q`, `K`, `V`, `O`, and upstream gradients back into SRAM in tiles, recomputes each score tile `S_ij = Q_i K_j^T / sqrt(d_k)`, masks it as in the forward pass, and reconstructs the exact probability tile `P_ij = exp(S_ij - L_i)` on SRAM from `S_ij` and the saved `L_i` to compute input gradients without ever storing `P` in HBM. It skips fully masked rows, where both terms are `-inf`. [src:dao-flash] [src:dao-flash-2]

## Picture

```quarry-visual
caption: FlashAttention streams Q, K, and V blocks from HBM into on-chip SRAM and updates online softmax state without writing an N x N matrix to HBM. [src:dao-flash]
alt: Flowchart showing Q, K, V blocks in HBM streaming into on-chip SRAM where block Q_i K_j^T, running max m_i, running sum l_i, and rescaled accumulator update in a loop before writing final output O back to HBM.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        HBM[(GPU HBM: Q, K, V)] --> LOAD[Load blocks Q_i, K_j, V_j]
        subgraph SRAM[On-Chip SRAM]
          LOAD --> SCORE[Block S_ij = Q_i K_j^T / sqrt d_k]
          SCORE --> STAT[Update m_i, l_i online]
          STAT --> ACC["Rescale acc + exp(S_ij - m_new) V_j"]
          ACC --> NEXT{More K,V blocks?}
          NEXT -->|Yes| LOAD
        end
        NEXT -->|No| WRITE[(Write O_i = acc / l_i to HBM)]
    title: Tiled online-softmax FlashAttention loop
  alt: Flowchart showing Q, K, V blocks in HBM streaming into on-chip SRAM where block Q_i K_j^T, running max m_i, running sum l_i, and rescaled accumulator update in a loop before writing final output O back to HBM.
```

![Flowchart showing Q, K, V blocks in HBM streaming into on-chip SRAM where block Q_i K_j^T, running max m_i, running sum l_i, and rescaled accumulator update in a loop before writing final output O back to HBM.](./assets/diagrams/mqa-gqa-and-flash-attention-memory-picture-1.svg)

## Why it works

A modern GPU has to perform many arithmetic operations per byte it reads from HBM to keep its compute units busy, and naive attention performs few. [src:d2l-attention-cost] Materializing `N x N` intermediate tensors requires `O(N^2)` HBM reads and writes during prefill, and MHA's `n_q` KV heads require `O(n_q * N)` cached KV reads per decoded token; GQA divides KV tensor size by `n_q / n_kv`, while tiled SRAM fusion computes exact softmax attention with `O(N)` HBM intermediate storage. [src:d2l-attention-cost] [src:d2l-kv-cache]

## The rule

Compute per-sequence KV cache bytes as `2 * L * N * n_kv * d_head * bytes_per_elem`, verify `n_q % n_kv == 0` in GQA, [src:d2l-kv-cache] [src:pytorch-attention] and in an unnormalized tiled online-softmax accumulator rescale both `l_i` and `acc` by `exp(m_old - m_new)` whenever a block raises `m_i` (alternative tiled kernels maintain a running normalized output alongside the running maximum and denominator or log-sum-exp). [src:d2l-attention-cost] [src:dao-flash] [src:dao-flash-2]

## How to do it

1. Choose `n_kv` dividing `n_q` (such as `n_q = 32, n_kv = 8`, group size `g = 4`) and project `K` and `V` to shape `(T, n_kv * d_head)` instead of `(T, n_q * d_head)`. [src:d2l-kv-cache] [src:pytorch-attention]
2. Map query head index `r` to KV head index `r // g` during score computation and value aggregation without physically duplicating cached KV tensors in HBM. [src:dao-flash-2] [src:d2l-kv-cache]
3. In tiled attention, initialize per-query state `m_i = -inf`, `l_i = 0`, and `acc = 0` inside SRAM. [src:dao-flash-2]
4. For each `(K_b, V_b)` tile, compute `s_b` and skip the tile if every key in it is masked for this query, because `-inf - (-inf)` would give `NaN`. Otherwise compute `m_new = max(m_i, max(s_b))`, set `alpha = exp(m_i - m_new)`, update `l_i = l_i * alpha + sum(exp(s_b - m_new))`, update `acc = acc * alpha + exp(s_b - m_new) @ V_b`, and set `m_i = m_new` for the next tile. [src:d2l-attention-cost]
5. After the final block, divide `acc` by `l_i` in every row that had a visible key (a fully masked padding row has `l_i = 0`, so set its output to 0 and its log-sum-exp to `-inf`) and store `O_i` along with log-sum-exp `m_i + log(l_i)` in HBM for the backward pass. [src:dao-flash-2]

## Worked example

```quarry-example
- id: transformers-and-llms/modern-decoder-architectures-and-moe/mqa-gqa-and-flash-attention-memory/tiled-online-softmax-and-kv-budget
  title: Verify exact 2-block online softmax tiling and compute MHA/GQA/MQA KV cache sizes
  code: |
    import numpy as np

    rng = np.random.default_rng(21)
    N, d_k = 6, 4
    Q = rng.normal(size=(N, d_k))
    K = rng.normal(size=(N, d_k))
    V = rng.normal(size=(N, d_k))

    scores = (Q @ K.T) / np.sqrt(d_k)
    p = np.exp(scores - scores.max(axis=-1, keepdims=True))
    p = p / p.sum(axis=-1, keepdims=True)
    O_exact = p @ V

    block = 3
    O_tiled = np.zeros_like(O_exact)
    for i in range(N):
        m_i = -np.inf
        l_i = 0.0
        acc = np.zeros(d_k)
        for start in range(0, N, block):
            Kb = K[start:start + block]
            Vb = V[start:start + block]
            s_b = (Q[i] @ Kb.T) / np.sqrt(d_k)
            m_new = max(m_i, float(np.max(s_b)))
            alpha = np.exp(m_i - m_new)
            p_b = np.exp(s_b - m_new)
            l_i = l_i * alpha + float(np.sum(p_b))
            acc = acc * alpha + (p_b @ Vb)
            m_i = m_new
        O_tiled[i] = acc / l_i

    print(f"Max abs diff (tiled vs exact): {np.max(np.abs(O_exact - O_tiled)):.2e}")

    layers, seq_len, n_q, d_head, elem_bytes = 32, 4096, 32, 128, 2
    for name, n_kv in [("MHA", 32), ("GQA-8", 8), ("MQA", 1)]:
        kv_mb = (2 * layers * seq_len * n_kv * d_head * elem_bytes) / (1024 ** 2)
        print(f"{name:5s} (n_kv={n_kv:2d}): {kv_mb:6.1f} MiB per sequence")
  stdin: ""
  output: |
    Max abs diff (tiled vs exact): 1.67e-16
    MHA   (n_kv=32): 2048.0 MiB per sequence
    GQA-8 (n_kv= 8):  512.0 MiB per sequence
    MQA   (n_kv= 1):   64.0 MiB per sequence
  text: In this NumPy implementation, the tiled online-softmax loop matches naive full-matrix attention to `1.67e-16` max absolute difference (exact in real arithmetic, with rounding error depending on implementation). For a 32-layer, `N = 4096`, `d_head = 128` BF16 model (`2` bytes/element), MHA (`n_kv = 32`) requires `2048.0 MiB` per sequence, GQA-8 (`n_kv = 8`) requires `512.0 MiB`, and MQA (`n_kv = 1`) requires `64.0 MiB`.
```

## Trace

```quarry-trace
caption: Compare attention KV head layouts and their KV cache sizes
columns:
- Variant
- KV heads per layer
- KV cache ratio vs MHA
rows:
- cells:
  - MHA
  - n_kv = n_q
  - "1x (baseline)"
  text: 'The most cache memory of the three: `2048.0 MiB` per sequence in the example above. [src:d2l-kv-cache]'
- cells:
  - GQA
  - "1 < n_kv < n_q (n_kv | n_q)"
  - n_kv / n_q (for example 1/4 or 1/8)
  text: 'A trained MHA checkpoint can be converted: average the KV heads of each group, then train a little further. [src:ainslie-gqa]'
- cells:
  - MQA
  - n_kv = 1
  - "1 / n_q"
  text: The smallest cache of the three, `64.0 MiB` in the example above, but it can lower model quality, which is why GQA was proposed. [src:ainslie-gqa]
```

## The trap

Expanding GQA keys and values via `repeat_interleave` into a materialized `(n_q, N, d_head)` tensor in HBM before calling attention allocates the full MHA tensor size in HBM instead of the `n_q / n_kv` reduced GQA footprint. [src:pytorch-attention] [src:dao-flash-2] Similarly, forgetting to rescale `acc` alongside `l_i` when `m_new > m_i` in an unnormalized online-softmax accumulator leaves that row's output wrong. [src:d2l-attention-cost]

## Quick checks

```quarry-quick
- id: transformers-and-llms/modern-decoder-architectures-and-moe/mqa-gqa-and-flash-attention-memory/flash-attention-exactness
  q: Is FlashAttention a sparse or low-rank approximation of scaled dot-product attention?
  a: No; it computes the exact same mathematical softmax attention output (up to floating-point rounding) by reordering tile operations and maintaining running softmax statistics in SRAM.
  why: Multiplying the previous running denominator and accumulator by `exp(m_i - m_new)` shifts all earlier blocks to the new maximum `m_new`, while the incoming block computes `exp(s_b - m_new)` directly in that same shifted basis.
  cite: dao-flash
- id: transformers-and-llms/modern-decoder-architectures-and-moe/mqa-gqa-and-flash-attention-memory/gqa-kv-projection-params
  q: In a layer with `d_model = 4096`, `n_q = 32`, `n_kv = 8`, and `d_head = 128`, what are the shapes of `W_Q` and `W_K`?
  a: '`W_Q` has shape `(4096, 4096)` (`32 * 128`), while `W_K` (and `W_V`) has shape `(4096, 1024)` (`8 * 128`).'
  why: Only `n_kv` key and value heads are projected, cutting both `W_K`/`W_V` weight matrices and the KV cache by factor `n_q / n_kv = 4`.
  cite: ainslie-gqa
- id: transformers-and-llms/modern-decoder-architectures-and-moe/mqa-gqa-and-flash-attention-memory/flash-backward-recompute
  q: If FlashAttention never saves the `N x N` probability matrix `P` in HBM, how does the backward pass compute gradients?
  a: It stores the output `O` and per-row softmax normalization statistics (`(m, l)` or log-sum-exp `L`) in `O(N)` HBM, then loads `Q`, `K`, `V`, `O`, and the upstream gradient in tiles to reconstruct probability tiles `P` on-chip in SRAM and compute input gradients.
  why: Recomputing `S` and `P` tiles on-chip in SRAM eliminates storing an `O(N^2)` probability matrix in HBM between the forward and backward passes.
  cite: dao-flash
```
