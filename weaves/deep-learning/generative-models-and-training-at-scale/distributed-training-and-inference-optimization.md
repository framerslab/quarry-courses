---
id: "089120e4-ce17-5aa1-b5c0-d8a5b5a3bcaa"
slug: distributed-training-and-inference-optimization
title: Distributed training and inference optimization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/generative-models-and-training-at-scale/distributed-training-and-inference-optimization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pytorch-ddp
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Distributed Data Parallel (DDP)'
    url: https://pytorch.org/docs/stable/notes/ddp.html
    accessed: "2026-12-10"
    license: BSD-3-Clause
  - id: pytorch-fsdp
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: FullyShardedDataParallel (FSDP)'
    url: https://pytorch.org/docs/stable/fsdp.html
    accessed: "2026-12-10"
    license: BSD-3-Clause
  - id: zero-2020
    publisher: SC20 / arXiv
    title: 'ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (arXiv:1910.02054)'
    url: https://arxiv.org/abs/1910.02054
    accessed: "2026-12-10"
    license: All rights reserved
  - id: pytorch-quant
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Quantization'
    url: https://pytorch.org/docs/stable/quantization.html
    accessed: "2026-12-10"
    license: BSD-3-Clause
  - id: d2l-perf
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Computational Performance and Multi-GPU Training'
    url: https://d2l.ai/chapter_computational-performance/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
---

# Distributed training and inference optimization

## In plain words

**Distributed Data Parallel (DDP)** replicates all model parameters, gradients, and optimizer states on every GPU (`16 * P` bytes per rank for mixed-precision Adam), splits each global batch across `N` GPUs, and runs bucketed **AllReduce** collectives during backpropagation so all ranks receive identical averaged gradients and stay synchronized. **ZeRO** (and PyTorch **FSDP**) removes static replication by partitioning states across `N` data-parallel ranks: **ZeRO-1** shards optimizer and master states (`(2 + 2 + 12/N) * P` bytes/GPU), **ZeRO-2** also shards gradients (`(2 + 14/N) * P`), and **ZeRO-3 / FSDP** shards parameters as well (`16 * P / N`), running AllGather to gather full parameters before each layer's forward and backward passes (freeing unowned gathered parameters after each pass) and ReduceScatter during the backward pass to average and shard gradients across ranks. [src:pytorch-ddp] [src:zero-2020] [src:pytorch-fsdp]

When a single layer's parameters or activations exceed one device even with FSDP, models combine data parallelism with model-parallel axes. **Tensor parallelism** splits individual matrix multiplications (attention heads and FFN columns/rows) across high-bandwidth intra-node GPU interconnects, requiring AllReduce or ReduceScatter synchronizations inside every Transformer block. **Pipeline parallelism** assigns contiguous groups of layers to separate GPUs and feeds sequential micro-batches through the stages so devices stay busy while leaving a scheduling fraction known as the **pipeline bubble**. [src:zero-2020] [src:d2l-perf]

At inference time, autoregressive Transformer decoding runs in two distinct phases: **prefill** processes all prompt tokens in parallel (compute-bound matrix-matrix multiplies), while **decode** generates one token per step (memory-bandwidth-bound matrix-vector reads of weights plus cached history). **Post-training quantization** maps floating-point weights to lower bit-widths such as **INT8** (`q = clip(round(w / s), -127, 127)`, 2x smaller than FP16) or **INT4** (4x smaller than FP16) to reduce static memory and weight-transfer traffic at the cost of rounding error. Storing past attention Keys and Values in a **KV cache** avoids recomputing earlier tokens at every decode step, with exact cache memory `2 * L_layers * B * S * H_kv * d_head * bytes_per_elem`, which grows linearly with batch size `B` and sequence length `S`. [src:pytorch-quant] [src:d2l-perf]

## Picture

```quarry-visual
caption: For a 7B mixed-precision Adam model, DDP keeps 104.31 GiB/GPU flat while ZeRO-1 and ZeRO-3 scale down across GPUs. [src:zero-2020]
alt: 'A three-series line chart of per-GPU static model-state memory against GPU count: DDP remains flat across all GPU counts, ZeRO-1 drops steeply at first and levels toward its unsharded parameter-and-gradient floor, and ZeRO-3 / FSDP decreases inversely with GPU count.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: "7B mixed-precision Adam static memory per GPU (GiB)"
      data:
        values:
        - gpus: 1
          gib: 104.31
          strategy: DDP
        - gpus: 2
          gib: 104.31
          strategy: DDP
        - gpus: 4
          gib: 104.31
          strategy: DDP
        - gpus: 8
          gib: 104.31
          strategy: DDP
        - gpus: 1
          gib: 104.31
          strategy: ZeRO-1
        - gpus: 2
          gib: 65.19
          strategy: ZeRO-1
        - gpus: 4
          gib: 45.63
          strategy: ZeRO-1
        - gpus: 8
          gib: 35.86
          strategy: ZeRO-1
        - gpus: 1
          gib: 104.31
          strategy: ZeRO-3 / FSDP
        - gpus: 2
          gib: 52.15
          strategy: ZeRO-3 / FSDP
        - gpus: 4
          gib: 26.08
          strategy: ZeRO-3 / FSDP
        - gpus: 8
          gib: 13.04
          strategy: ZeRO-3 / FSDP
      mark: line
      encoding:
        x:
          field: gpus
          type: quantitative
          title: Number of GPUs (N)
        "y":
          field: gib
          type: quantitative
          title: Static model state per GPU (GiB)
        color:
          field: strategy
          type: nominal
  alt: 'A three-series line chart of per-GPU static model-state memory against GPU count: DDP remains flat across all GPU counts, ZeRO-1 drops steeply at first and levels toward its unsharded parameter-and-gradient floor, and ZeRO-3 / FSDP decreases inversely with GPU count.'
```

![A three-series line chart of per-GPU static model-state memory against GPU count: DDP remains flat across all GPU counts, ZeRO-1 drops steeply at first and levels toward its unsharded parameter-and-gradient floor, and ZeRO-3 / FSDP decreases inversely with GPU count.](./assets/diagrams/distributed-training-and-inference-optimization-picture-1.svg)

## Why it works

Single-GPU RAM caps unsharded mixed-precision Adam training around a few billion parameters, and single-request autoregressive serving is bounded by memory bandwidth rather than peak FLOPS. [src:zero-2020] Sizing DDP/FSDP shards, quantized weight footprints, and KV caches from first principles turns hardware capacity planning into exact arithmetic. [src:pytorch-fsdp]

## The rule

Start with DDP when static states plus activations fit one GPU, move to ZeRO-1/2 or FSDP (ZeRO-3) as model state grows, keep tensor parallelism inside high-bandwidth intra-node links, and budget serving VRAM as quantized weights plus `2 * L * B * S * H_kv * d_head * bytes` for the KV cache. [src:pytorch-ddp] [src:pytorch-fsdp] [src:pytorch-quant]

## How to do it

1. Calculate per-GPU static state for DDP (`16 * P`), ZeRO-1 (`(4 + 12/N) * P`), ZeRO-2 (`(2 + 14/N) * P`), and ZeRO-3 / FSDP (`16 * P / N`) before launching a cluster job. [src:zero-2020]
2. When combining DDP with gradient accumulation, wrap both the forward and backward passes of each non-final micro-batch in `model.no_sync()` so AllReduce runs once on the final micro-batch per optimizer step. [src:pytorch-ddp]
3. Assign parallelism axes to interconnect bandwidth: tensor parallelism inside one multi-GPU node (over a high-bandwidth intra-node GPU interconnect), data/FSDP or pipeline parallelism across nodes. [src:d2l-perf]
4. Estimate symmetric INT8/INT4 post-training quantization footprint (`1` B or `0.5` B per weight plus group scales) and validate task metrics on a calibration set before deployment. [src:pytorch-quant]
5. Compute worst-case KV-cache VRAM (`2 * L_layers * B_max * S_max * H_kv * d_head * bytes_per_elem`) and combine it with model weights, activations, and runtime overhead when setting concurrency limits. [src:d2l-perf]

## Worked example

```quarry-example
- id: deep-learning/generative-models-and-training-at-scale/distributed-training-and-inference-optimization/zero-sharding-quantization-and-kv-cache
  title: Budget 7B ZeRO memory, symmetric INT8 quantization error, and FP16 KV-cache size
  code: |-
    import numpy as np

    # 1) Per-GPU static memory (GiB) for 7B mixed-precision Adam (2B w, 2B g, 12B fp32 opt+master)
    P = 7_000_000_000
    gib = 1024 ** 3
    N = 8
    ddp = P * 16 / gib
    zero1 = P * (2 + 2 + 12 / N) / gib
    zero2 = P * (2 + (2 + 12) / N) / gib
    zero3 = P * (16 / N) / gib
    print(f"7B on {N} GPUs (GiB/GPU): DDP={ddp:.2f}, ZeRO-1={zero1:.2f}, ZeRO-2={zero2:.2f}, ZeRO-3={zero3:.2f}")

    # 2) Symmetric per-tensor INT8 quantization
    w = np.array([-1.27, -0.354, 0.0, 0.624, 1.27])
    scale = float(np.max(np.abs(w)) / 127.0)
    q = np.clip(np.round(w / scale), -127, 127).astype(np.int8)
    w_hat = q.astype(np.float64) * scale
    max_err = float(np.max(np.abs(w - w_hat)))
    print(f"INT8 scale={scale:.4f}, q={q.tolist()}, max_err={max_err:.6f}")

    # 3) KV-cache memory: 2 (K,V) * layers * batch * seq_len * kv_heads * head_dim * 2 bytes (FP16)
    layers, batch, seq_len, kv_heads, head_dim, dtype_bytes = 32, 1, 4096, 8, 128, 2
    kv_mib = (2 * layers * batch * seq_len * kv_heads * head_dim * dtype_bytes) / (1024 ** 2)
    print(f"KV cache (32L, 8 KV heads, d=128, L=4096, FP16): {kv_mib:.1f} MiB")
  stdin: ""
  output: "7B on 8 GPUs (GiB/GPU): DDP=104.31, ZeRO-1=35.86, ZeRO-2=24.45, ZeRO-3=13.04\nINT8 scale=0.0100, q=[-127, -35, 0, 62, 127], max_err=0.004000\nKV cache (32L, 8 KV heads, d=128, L=4096, FP16): 512.0 MiB\n"
  text: Across 8 GPUs, sharding a 7B model's mixed-precision Adam states cuts static per-GPU memory from `104.31 GiB` (DDP) to `35.86 GiB` (ZeRO-1), `24.45 GiB` (ZeRO-2), and `13.04 GiB` (ZeRO-3). Symmetric INT8 quantization maps `w` using `scale = 0.0100` with max absolute error `0.004000`, and a single 4096-token sequence on a 32-layer grouped-query model (`8` KV heads, `d_head = 128`) occupies `512.0 MiB` of FP16 KV cache. [src:zero-2020] [src:pytorch-quant]
```

## Trace

```quarry-trace
caption: Compare distributed parallelism strategies by partitioned axis and communication [src:zero-2020]
columns:
- Strategy
- Partitioned axis
- Collective communication pattern
rows:
- cells:
  - DDP
  - Mini-batch across N ranks
  - Gradient AllReduce overlapped with backward pass
  text: DDP synchronizes gradients across ranks while replicating full model state on each GPU; its communication overhead relative to other strategies depends on workload, model size, and interconnect topology. [src:pytorch-ddp]
- cells:
  - ZeRO-3 / FSDP
  - Batch + params + grads + optimizer states
  - Per-layer AllGather (fwd/bwd) + ReduceScatter (bwd)
  text: Scales static memory as `1/N` at the cost of roughly 1.5x DDP communication volume. [src:zero-2020] [src:pytorch-fsdp]
- cells:
  - Tensor Parallelism
  - Rows/columns inside each matrix multiply
  - AllReduce, ReduceScatter, or AllGather around sharded ops
  text: Collectives occur around sharded operations as required by the sharding layout, with placement and frequency depending on how layers are partitioned across high-bandwidth intra-node links. [src:d2l-perf]
- cells:
  - Pipeline Parallelism
  - Contiguous layer stages across GPUs
  - Point-to-point activation transfers between adjacent stages
  text: Low cross-node bandwidth demand, traded against micro-batch pipeline bubble idle time. [src:d2l-perf]
```

## The trap

Under DDP with `K`-step gradient accumulation, running non-final micro-batch forward and backward passes outside `model.no_sync()` triggers a full AllReduce synchronization across all GPUs `K` times per optimizer step instead of once, multiplying network traffic by `K`. Similarly, budgeting inference GPU RAM from quantized weights alone while ignoring KV-cache growth (`B * S`) can exhaust memory once concurrent long-context prompts arrive. [src:pytorch-ddp]

## Quick checks

```quarry-quick
- id: deep-learning/generative-models-and-training-at-scale/distributed-training-and-inference-optimization/zero-stages-memory-formulas
  q: For a mixed-precision Adam model (`2` B weights, `2` B grads, `12` B FP32 optimizer+master) across `N` GPUs, how does per-GPU static memory compare across DDP, ZeRO-1, ZeRO-2, and ZeRO-3?
  a: DDP stores `16 * P`, ZeRO-1 stores `(4 + 12/N) * P`, ZeRO-2 stores `(2 + 14/N) * P`, and ZeRO-3 / FSDP stores `16 * P / N` bytes per GPU.
  why: Each successive ZeRO stage partitions one additional state component (optimizer, then gradients, then parameters) across the `N` ranks.
  cite: zero-2020
- id: deep-learning/generative-models-and-training-at-scale/distributed-training-and-inference-optimization/data-tensor-pipeline-parallelism
  q: Which dimension does each of Data Parallelism, Tensor Parallelism, and Pipeline Parallelism partition?
  a: Data Parallelism partitions the mini-batch, Tensor Parallelism partitions weight matrices inside individual layers, and Pipeline Parallelism partitions contiguous groups of layers into sequential device stages.
  why: Each axis matches a different hardware communication pattern (bucketed gradient AllReduce overlapped with backpropagation in DDP, intra-layer high-bandwidth intra-node sync, or inter-stage activation handoff).
  cite: d2l-perf
- id: deep-learning/generative-models-and-training-at-scale/distributed-training-and-inference-optimization/kv-cache-memory-formula
  q: What formula gives the exact byte size of an autoregressive Transformer's KV cache, and which two runtime parameters make it grow dynamically?
  a: '`2 * L_layers * B * S * H_kv * d_head * bytes_per_elem`; it scales linearly with concurrent batch size `B` and sequence length `S`.'
  why: Every active sequence stores both Key and Value projections for every prior token across every layer and KV head.
  cite: d2l-perf
```
