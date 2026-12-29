---
id: "9b379afe-720a-5be1-9303-5471d21c051a"
slug: prefill-decode-and-kv-cache-accounting
title: Prefill, decode, and KV cache accounting
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/prefill-decode-and-kv-cache-accounting
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-kv-cache
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.3: The KV Cache and Cache Reduction'
    url: https://d2l.ai/chapter_transformers/kv-cache.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: pope-2022
    publisher: arXiv / Google Research
    title: Efficiently Scaling Transformer Inference
    url: https://arxiv.org/pdf/2211.05102
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: gqa-2023
    publisher: arXiv / Google Research
    title: 'GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints'
    url: https://arxiv.org/pdf/2305.13245
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: pagedattention-2023
    publisher: arXiv / UC Berkeley
    title: Efficient Memory Management for Large Language Model Serving with PagedAttention
    url: https://arxiv.org/pdf/2309.06180
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: scaling-book-inference
    publisher: Google DeepMind / JAX ML
    title: 'How To Scale Your Model: All About Transformer Inference'
    url: https://jax-ml.github.io/scaling-book/inference/
    accessed: "2026-12-24"
    license: MIT
  - id: scaling-book-rooflines
    publisher: Google DeepMind / JAX ML
    title: 'How To Scale Your Model: All About Rooflines'
    url: https://jax-ml.github.io/scaling-book/roofline/
    accessed: "2026-12-24"
    license: MIT
  - id: scaling-book-gpus
    publisher: Google DeepMind / JAX ML
    title: 'How To Scale Your Model: How to Think About GPUs'
    url: https://jax-ml.github.io/scaling-book/gpus/
    accessed: "2026-12-24"
    license: MIT
  - id: sarathi-serve-2024
    publisher: arXiv / Microsoft Research India and Georgia Institute of Technology
    title: Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve
    url: https://arxiv.org/pdf/2403.02310
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: splitwise-2023
    publisher: arXiv / University of Washington and Microsoft
    title: 'Splitwise: Efficient Generative LLM Inference Using Phase Splitting'
    url: https://arxiv.org/pdf/2311.18677
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: hf-llama-config
    publisher: Hugging Face
    title: 'Transformers Documentation: Llama, LlamaConfig'
    url: https://huggingface.co/docs/transformers/model_doc/llama
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: d2l-embedding-layer
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 18.4: Pretraining word2vec'
    url: https://d2l.ai/chapter_natural-language-processing-pretraining/word2vec-pretraining.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "18.4.1.1 Embedding Layer"
---

# Prefill, decode, and KV cache accounting

## In plain words

Autoregressive LLM serving runs in two distinct hardware regimes. During **prefill**, the model processes all `S` prompt tokens in parallel through dense matrix-matrix multiplications (GEMMs), reusing loaded weight tiles across multiple prompt tokens (with actual reuse depending on kernel tiling). [src:d2l-kv-cache] [src:pagedattention-2023] [src:scaling-book-rooflines] This high **arithmetic intensity** (`FLOPs / Bytes` grows about in proportion to `S` while weight reads dominate the traffic) typically saturates GPU tensor-core compute, and with the wait in the queue it sets most of the **Time To First Token (TTFT)**. [src:d2l-kv-cache] [src:scaling-book-inference]

Once prefill finishes, **autoregressive decode** emits one token per sequence per forward step. Instead of recomputing key and value projections for all previous tokens at every step, serving engines store them in a **KV cache** and append one new key-value slice per token. [src:pagedattention-2023] At small batch size `B`, decode executes skinny matrix-vector products (GEMVs) that read all model weights and the entire KV cache from high-bandwidth memory (HBM) to perform only about `2 * P * B` FLOPs on the weights (attention over the cached tokens adds more as the context grows), placing decode of a dense model in the **memory-bandwidth-bound** regime that governs **Inter-Token Latency (ITL)**. [src:d2l-kv-cache] [src:pope-2022] [src:scaling-book-inference]

When each of the `batch` sequences holds `seq_len` tokens in its own dense cache, KV-cache memory in bytes is `kv_bytes = 2 * n_layers * n_kv_heads * d_head * seq_len * batch * bytes_per_elem`, where the leading factor `2` accounts for separate Key and Value tensors. [src:d2l-kv-cache] Replacing Multi-Head Attention (`n_kv_heads = n_q_heads`) with **Grouped-Query Attention (GQA)** shares each key-value head across multiple query heads, which divides `kv_bytes` by `n_q_heads / n_kv_heads`. Decode reads that many fewer KV bytes too when the attention kernel reads each KV head once for its whole query group. [src:d2l-kv-cache] [src:gqa-2023]

## Picture

```quarry-visual
caption: Grouped-Query Attention (8 KV heads) reduces KV cache GiB by 4x relative to Multi-Head Attention (32 KV heads) across sequence lengths. [src:d2l-kv-cache]
alt: A two-series line chart plotting FP16 KV cache memory in GiB on the vertical axis against sequence length in tokens on the horizontal axis, comparing linear growth curves for MHA and GQA where the MHA line rises with a steeper slope than the GQA line.
drawing:
  kind: vega_lite
  params:
    spec:
      title: FP16 KV cache GiB (32 layers, d_head=128, B=16)
      data:
        values:
        - seq: 1024
          gib: 8
          layout: MHA (32 KV heads)
        - seq: 2048
          gib: 16
          layout: MHA (32 KV heads)
        - seq: 4096
          gib: 32
          layout: MHA (32 KV heads)
        - seq: 8192
          gib: 64
          layout: MHA (32 KV heads)
        - seq: 1024
          gib: 2
          layout: GQA (8 KV heads)
        - seq: 2048
          gib: 4
          layout: GQA (8 KV heads)
        - seq: 4096
          gib: 8
          layout: GQA (8 KV heads)
        - seq: 8192
          gib: 16
          layout: GQA (8 KV heads)
      mark: line
      encoding:
        x:
          field: seq
          type: quantitative
          title: Sequence length (tokens)
        "y":
          field: gib
          type: quantitative
          title: KV cache (GiB)
        color:
          field: layout
          type: nominal
  alt: A two-series line chart plotting FP16 KV cache memory in GiB on the vertical axis against sequence length in tokens on the horizontal axis, comparing linear growth curves for MHA and GQA where the MHA line rises with a steeper slope than the GQA line.
```

![A two-series line chart plotting FP16 KV cache memory in GiB on the vertical axis against sequence length in tokens on the horizontal axis, comparing linear growth curves for MHA and GQA where the MHA line rises with a steeper slope than the GQA line.](./assets/diagrams/prefill-decode-and-kv-cache-accounting-picture-1.svg)

## Why it works

Every GPU has a hardware ridge point equal to `peak_FLOPs / hbm_bandwidth` (about 295 FLOPs per byte in FP16 for an H100 and 281 for a B200): above the ridge point compute is the lower ceiling for a kernel, and below it memory bandwidth is. A real kernel can run slower than both ceilings, so confirm the limit by measurement. [src:scaling-book-rooflines] [src:scaling-book-gpus] Counting weight arithmetic alone, decode has an arithmetic intensity of `2 * P * B / (weight_bytes + kv_bytes)`; attention over the cache adds about `4 * n_layers * n_q_heads * d_head * seq_len * B` FLOPs to the numerator. Increasing batch size `B` multiplies the FLOP numerator across one shared weight read while adding per-sequence KV bytes to the denominator, moving decode closer to the hardware ridge point subject to VRAM capacity for the active KV cache. [src:d2l-kv-cache] [src:pagedattention-2023]

## The rule

Size serving VRAM as weights and activations plus `kv_bytes = 2 * n_layers * n_kv_heads * d_head * seq_len * batch * bytes_per_elem` for a dense cache. [src:d2l-kv-cache] [src:pagedattention-2023] A decode step takes at least `hbm_bytes_read / hbm_bandwidth_bytes_per_sec`; those bytes are `weight_bytes + kv_bytes` when it reads all weights and the whole cache. [src:scaling-book-inference]

## How to do it

1. Read `num_hidden_layers`, `num_key_value_heads`, and `head_dim` from the model config (when `head_dim` is missing, use `hidden_size / num_attention_heads`) and plug them into `2 * n_layers * n_kv_heads * d_head * bytes_per_elem` to obtain the KV bytes per cached token. [src:hf-llama-config] [src:d2l-kv-cache]
2. Multiply KV bytes per token by peak concurrent `batch * seq_len` and reserve headroom for activations and other run-time data before setting serving concurrency limits. [src:pagedattention-2023]
3. Estimate decode arithmetic intensity as `2 * P * B / (weight_bytes + kv_bytes)`, add the FLOPs of attention over the cache when the context is long, and compare with the target GPU's FP16/BF16 ridge point to see which ceiling is lower. Then check against a measured step time. [src:d2l-kv-cache]
4. Measure TTFT and ITL separately in load tests rather than reporting total end-to-end latency alone, because prompt length drives TTFT while, at small batch sizes, the weight and KV-cache bytes read at each step drive ITL. [src:splitwise-2023] [src:scaling-book-inference]
5. Use a scheduler that admits and removes requests after every decode step (continuous batching) instead of holding a static batch. Split long prompt prefills into bounded chunks between those steps, trading extra chunk passes against long prefill stalls. [src:sarathi-serve-2024]

## Worked example

```quarry-example
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/prefill-decode-and-kv-cache-accounting/kv-cache-and-roofline-numpy
  title: Calculate exact MHA vs GQA KV cache memory and prefill vs decode arithmetic intensity
  code: |-
    def kv_bytes(n_layers, n_kv_heads, d_head, seq_len, batch, bytes_per_elem):
        return 2 * n_layers * n_kv_heads * d_head * seq_len * batch * bytes_per_elem

    mha_b = kv_bytes(32, 32, 128, 4096, 16, 2)
    gqa_b = kv_bytes(32, 8, 128, 4096, 16, 2)
    gib = 1024 ** 3
    print(f"KV cache (seq=4096, B=16, FP16): MHA={mha_b / gib:.2f} GiB | GQA(8 kv)={gqa_b / gib:.2f} GiB")

    # 7B FP16 weight-dominated roofline on 400 TFLOP/s FP16 and 2000 GB/s HBM (ridge = 200.0 FLOP/B)
    params = 7e9
    weight_bytes = 2 * params
    peak_flops, hbm_bw = 400e12, 2000e9
    ridge = peak_flops / hbm_bw
    prefill_ai = (2 * params * 512) / weight_bytes
    decode_kv_b1 = kv_bytes(32, 8, 128, 4096, 1, 2)
    decode_ai_b1 = (2 * params * 1) / (weight_bytes + decode_kv_b1)
    itl_ms = ((weight_bytes + decode_kv_b1) / hbm_bw) * 1000.0
    print(f"Ridge={ridge:.1f} FLOP/B | prefill(S=512)={prefill_ai:.1f} FLOP/B | decode(B=1)={decode_ai_b1:.3f} FLOP/B | min ITL={itl_ms:.2f} ms")
  stdin: ""
  output: |
    KV cache (seq=4096, B=16, FP16): MHA=32.00 GiB | GQA(8 kv)=8.00 GiB
    Ridge=200.0 FLOP/B | prefill(S=512)=512.0 FLOP/B | decode(B=1)=0.963 FLOP/B | min ITL=7.27 ms
  text: At `seq_len = 4096` and `batch = 16` in FP16, reducing `n_kv_heads` from `32` (MHA) to `8` (GQA) drops KV storage from `32.00 GiB` to `8.00 GiB`. For a `7B` FP16 model on an example GPU with `400 TFLOP/s` FP16 throughput and `2000 GB/s` HBM bandwidth (hardware ridge point `200.0 FLOP/B`), prefill over `512` tokens reaches `512.0 FLOP/B` (above the `200.0 FLOP/B` ridge point, compute-bound), while single-stream decode sits at `0.963 FLOP/B` (weight arithmetic alone; attention over the cache would add about 15%), far below the ridge point and so bandwidth-bound, with a modeled bandwidth floor of `7.27 ms` per token.
```

## Trace

```quarry-trace
caption: Contrast hardware characteristics of prefill versus autoregressive decode
columns:
- Property
- Prefill (prompt phase)
- Decode (generation phase)
rows:
- cells:
  - Core linear kernel
  - Dense GEMM over S prompt tokens
  - Skinny GEMV/GEMM over B new tokens
  text: 'In a prompt of `512` tokens, all of them reuse the same weights, at best from a single read per weight; the kernel''s tiling decides how close it gets. An embedding lookup is an exception: it reads only the rows of its tokens. [src:d2l-embedding-layer]'
- cells:
  - Primary bottleneck
  - Typically GPU compute for sufficiently large prefills (short prefills can be bandwidth-bound)
  - HBM memory bandwidth (bytes/s) at small B
  text: At `2000 GB/s`, reading `14 GB` of weights and `0.54 GB` of KV cache takes at least `7.27 ms` per step.
- cells:
  - User latency metric
  - Time To First Token (TTFT)
  - Inter-Token Latency (ITL)
  text: 'Long prompts raise TTFT: in one study of two large models it rose in near proportion to prompt length. [src:splitwise-2023]'
- cells:
  - KV cache action
  - Writes S key-value vectors per layer
  - Reads all prior KV vectors and appends 1
  text: At very long sequence lengths, KV reads can rival or exceed the weight reads. [src:d2l-kv-cache] [src:scaling-book-inference]
```

## The trap

Budgeting GPU memory solely from model weight bytes (`2 * P` for FP16) while ignoring KV cache growth can cause sudden out-of-memory errors under concurrent long-context traffic: in the example above, `32.00 GiB` of MHA KV cache at `B = 16, S = 4096` exceeds the entire `14 GB` weight footprint of a 7B model by more than 2x. [src:scaling-book-inference] [src:pagedattention-2023]

## Quick checks

```quarry-quick
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/prefill-decode-and-kv-cache-accounting/kv-bytes-formula-gqa
  q: For a model with `32` layers, `8` KV heads, `d_head = 128`, FP16 (`2` bytes), and `batch = 1`, how many bytes does each additional token add to the KV cache?
  a: '`2 * 32 * 8 * 128 * 1 * 1 * 2 = 131,072` bytes (`128 KiB`) per token.'
  why: Every layer stores both a Key and a Value tensor of size `n_kv_heads * d_head * bytes_per_elem` for each token.
  cite: d2l-kv-cache
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/prefill-decode-and-kv-cache-accounting/decode-bandwidth-bound
  q: Why is batch-size-1 autoregressive decode in a dense FP16 model streaming full weights and KV cache from HBM typically limited by HBM memory bandwidth rather than GPU compute?
  a: 'With batch size 1 there is minimal weight reuse within a decode step: each 2-byte FP16 weight participates in roughly 2 FLOPs (about 1 FLOP/byte before KV cache traffic), far below a typical GPU ridge point, so HBM bandwidth limits tensor-core utilization.'
  why: Under the roofline model, a kernel is memory-bandwidth-bound whenever its arithmetic intensity (for the weights, `2 * P * B / (weight_bytes + kv_bytes)`) sits below the hardware ridge point (`peak FLOP/s / HBM bytes/s`), and raising batch size `B` amortizes weight reads across more tokens.
  cite: d2l-kv-cache
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/prefill-decode-and-kv-cache-accounting/ttft-vs-itl
  q: Which serving latency metric is governed primarily by prompt length `S`, and which is governed by per-step memory reads during generation?
  a: Prompt length `S` governs Time To First Token (TTFT) during prefill, whereas per-step weight and KV-cache HBM reads govern Inter-Token Latency (ITL) during small-batch decode.
  why: Prefill processes all prompt tokens before emitting token 1; decode steps emit one token per memory sweep.
  cite: splitwise-2023
```
