---
id: "7c7dd389-e768-5cb8-9b13-a374480394a2"
slug: pretraining-stability-lr-schedules-and-parallelism
title: Pretraining stability, LR schedules, and parallelism
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/pretraining-stability-lr-schedules-and-parallelism
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rajbhandari-zero
    publisher: SC20 / arXiv
    title: 'ZeRO: Memory Optimizations Toward Training Trillion Parameter Models'
    url: https://arxiv.org/pdf/1910.02054
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3 Where Did All the Memory Go?"
  - id: shoeybi-megatron
    publisher: NVIDIA / arXiv
    title: 'Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism'
    url: https://arxiv.org/pdf/1909.08053
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3 Model Parallel Transformers"
  - id: megatron-clusters
    publisher: SC21 / arXiv
    title: Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM
    url: https://arxiv.org/pdf/2104.04473
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.2 Tensor and Pipeline Model Parallelism"
  - id: gpipe
    publisher: NeurIPS / arXiv
    title: 'GPipe: Easy Scaling with Micro-Batch Pipeline Parallelism'
    url: https://arxiv.org/pdf/1811.06965
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: chimera
    publisher: SC21 / arXiv
    title: 'Chimera: Efficiently Training Large-Scale Neural Networks with Bidirectional Pipelines'
    url: https://arxiv.org/pdf/2107.06925
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2 Background and Related Work"
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.10: Practice'
    url: https://d2l.ai/chapter_optimization/practice.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-schedules
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 9.7: Schedules'
    url: https://d2l.ai/chapter_optimization/lr-scheduler.html
    accessed: "2026-12-23"
    license: CC BY-SA 4.0
  - id: d2l-gpt
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.2: Decoder-Only Language Models (GPT)'
    url: https://d2l.ai/chapter_transformers/gpt.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "11.2.2.2 The Training Recipe (LMOptimizer)"
  - id: d2l-numerics
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 5.5: Numerical Formats'
    url: https://d2l.ai/chapter_builders-guide/numerics.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-sharding
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 13.7: Sharding the Training State'
    url: https://d2l.ai/chapter_computational-performance/sharding.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "13.7.1 Partitioning the Optimizer State, Gradients, and Weights"
  - id: hf-docs
    publisher: Hugging Face
    title: 'Transformers Documentation: GPU memory usage'
    url: https://huggingface.co/docs/transformers/model_memory_anatomy
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: pytorch-amp
    publisher: PyTorch
    title: 'PyTorch 2.16 documentation: Automatic Mixed Precision package - torch.amp'
    url: https://docs.pytorch.org/docs/2.16/amp.html
    accessed: "2026-12-24"
    license: All rights reserved
---

# Pretraining stability, LR schedules, and parallelism

## In plain words

Large transformer pretraining relies on **AdamW** (Adam with decoupled weight decay, typically `beta_1 = 0.9, beta_2 = 0.95, weight_decay = 0.1`), paired with a **linear learning-rate warmup** from `0` to `lr_max` followed by **cosine decay** down to `~0.1 * lr_max`, or a **Warmup-Stable-Decay (WSD)** schedule that holds `lr_max` constant across a stable plateau before entering a decay phase so intermediate checkpoints on the plateau can branch into decay runs without fixing the total step count before training starts. [src:d2l] [src:d2l-schedules] **Global L2 gradient norm clipping** (commonly `max_norm = 1.0`) rescales the entire gradient vector by `max_norm / ||g||_2` whenever `||g||_2 > max_norm`. Under AdamW this protects the second-moment estimate from a sudden gradient spike rather than bounding the step itself. [src:d2l]

Mixed-precision training runs forward and backward matrix multiplications in **BF16** (1 sign bit, 8 exponent bits, 7 mantissa bits) while maintaining **FP32** master weights and optimizer moments. [src:d2l-numerics] [src:rajbhandari-zero] Because BF16 shares FP32's 8-bit exponent range (`~1e-38` to `~3.4e38`) instead of FP16's narrow 5-bit exponent (`max 65,504`), BF16 operates without dynamic loss scaling. [src:d2l-numerics] Counting bytes per parameter `N` under mixed-precision AdamW gives `16 * N` bytes of static model state: `2` bytes BF16 weights + `2` bytes BF16 gradients + `4` bytes FP32 master weights + `4` bytes FP32 first moment `m` + `4` bytes FP32 second moment `v` (or `18 * N` if FP32 gradients are retained). [src:rajbhandari-zero] [src:d2l-numerics] [src:hf-docs]

When `16 * N` bytes plus activations exceed one GPU's VRAM, **3D parallelism** combines three axes: **Data Parallelism (DP) with ZeRO / FSDP** shards optimizer states (ZeRO-1: `12 / dp`), adds gradient sharding (ZeRO-2: `+ 2 / dp`), and adds parameter sharding (ZeRO-3: all `16 / dp`) across `dp` ranks; [src:megatron-clusters] [src:rajbhandari-zero] [src:d2l-sharding] **Tensor Parallelism (TP)** splits each FFN and MHA pair column-wise on the first projection (so each rank works on its own slice without communication: the element-wise activation in the FFN, its own group of heads in attention) and row-wise on the second projection (so each rank computes a partial sum combined by one all-reduce), requiring two all-reduces per transformer layer in the forward pass and two more in the backward pass across `tp` GPUs over a high-bandwidth intra-node interconnect; [src:shoeybi-megatron] [src:megatron-clusters] and **Pipeline Parallelism (PP)** partitions layers into `p` sequential stages fed by `m` micro-batches, incurring an idle **pipeline bubble fraction** `(p - 1) / (p - 1 + m)` in standard GPipe/1F1B schedules. [src:chimera] [src:megatron-clusters]

## Picture

```quarry-visual
caption: "3D parallelism distributes model state and compute across Data/ZeRO replicas, intra-node Tensor Parallel weight shards, and inter-node Pipeline Parallel layer stages (where `p` stages and `m` micro-batches give bubble fraction `(p - 1) / (m + p - 1)` under the standard balanced non-interleaved schedule). [src:megatron-clusters] [src:rajbhandari-zero] [src:chimera]"
alt: 'Top-down flowchart showing a Multi-Node GPU Cluster partitioned along three axes: Data Parallel with ZeRO stages 1, 2, and 3 (sharding optimizer state in stage 1, adding gradients in stage 2, and adding weights in stage 3 across dp ranks), Tensor Parallelism splitting columns then rows with an intra-node all-reduce per sublayer in the forward pass and again in the backward pass, and Pipeline Parallelism chaining p layer stages with m micro-batches, giving bubble fraction (p - 1) / (m + p - 1) for the standard balanced non-interleaved schedule.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        CL[Multi-Node GPU Cluster] --> DP[Data Parallel + ZeRO 1/2/3]
        CL --> TP[Tensor Parallel: Column then Row split]
        CL --> PP[Pipeline Parallel: p layer stages]
        DP --> M1[Z1: opt, Z2: +grad, Z3: +weights / dp]
        TP --> M2[Intra-node all-reduce per sublayer, forward and backward]
        PP --> M3["m micro-batches: standard balanced non-interleaved bubble (p - 1) / (m + p - 1)"]
    title: "3D distributed pretraining parallelism axes"
  alt: 'Top-down flowchart showing a Multi-Node GPU Cluster partitioned along three axes: Data Parallel with ZeRO stages 1, 2, and 3 (sharding optimizer state in stage 1, adding gradients in stage 2, and adding weights in stage 3 across dp ranks), Tensor Parallelism splitting columns then rows with an intra-node all-reduce per sublayer in the forward pass and again in the backward pass, and Pipeline Parallelism chaining p layer stages with m micro-batches, giving bubble fraction (p - 1) / (m + p - 1) for the standard balanced non-interleaved schedule.'
```

![Top-down flowchart showing a Multi-Node GPU Cluster partitioned along three axes: Data Parallel with ZeRO stages 1, 2, and 3 (sharding optimizer state in stage 1, adding gradients in stage 2, and adding weights in stage 3 across dp ranks), Tensor Parallelism splitting columns then rows with an intra-node all-reduce per sublayer in the forward pass and again in the backward pass, and Pipeline Parallelism chaining p layer stages with m micro-batches, giving bubble fraction (p - 1) / (m + p - 1) for the standard balanced non-interleaved schedule.](./assets/diagrams/pretraining-stability-lr-schedules-and-parallelism-picture-1.svg)

## Why it works

A 7B parameter model requires `104.31 GiB` of static mixed-precision AdamW state (`16 * N` bytes) before storing activations, exceeding an 80 GiB accelerator's memory capacity. [src:rajbhandari-zero] [src:megatron-clusters] Tensor Parallelism executes blocking all-reduces inside every transformer sublayer, whereas Pipeline Parallelism transfers boundary activations between stages and ZeRO exchanges gradient or parameter shards across data-parallel ranks; placing TP on high-bandwidth intra-node interconnects and PP or ZeRO across inter-node links aligns higher-frequency collectives with higher-bandwidth links. [src:megatron-clusters] [src:shoeybi-megatron] [src:rajbhandari-zero]

## The rule

Budget `16 * N` bytes of unsharded mixed-precision AdamW state, [src:rajbhandari-zero] keep weight decay off 1D normalization gains and biases, clip global L2 gradient norm before the optimizer step, [src:d2l-gpt] [src:d2l] confine Tensor Parallelism inside high-bandwidth intra-node links, [src:megatron-clusters] and keep pipeline micro-batches `m >= 4 * p` to bound bubble fraction. [src:gpipe] [src:chimera]

## How to do it

1. Compute static state memory (`16 * N` bytes unsharded) and choose ZeRO stage 1, 2, or 3 (FSDP) to divide state memory across `dp` ranks. [src:rajbhandari-zero] [src:d2l-sharding]
2. When the model does not fit on one GPU, add intra-node Tensor Parallelism (`tp <= 8`) and inter-node Pipeline Parallelism with sufficient micro-batches `m` (such as `m >= 4 * p`, keeping `(p - 1) / (m + p - 1)` below `0.2`). [src:megatron-clusters] [src:gpipe] [src:chimera]
3. Use BF16 for forward/backward matmuls with FP32 master weights, FP32 AdamW moments, and FP32 softmax/RMSNorm reductions. [src:d2l-numerics] [src:pytorch-amp]
4. Configure linear warmup over the first steps, typically 1% to 5% of the total (500 to 8,000 steps in four published runs), followed by cosine decay to `0.1 * lr_max` (or WSD if checkpoint continuation is planned). [src:d2l] [src:d2l-schedules]
5. At each optimizer step, compute the global L2 gradient norm across all parameters before stepping AdamW and, only when `g_norm > max_norm`, scale all gradients by `max_norm / g_norm`. [src:d2l]

## Worked example

```quarry-example
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/pretraining-stability-lr-schedules-and-parallelism/lr-clip-zero-and-pipeline-bubble
  title: Trace cosine LR schedule, global gradient clipping, ZeRO memory per GPU, and pipeline bubbles
  code: |
    import numpy as np

    def lr_schedule(step, warmup, total, lr_max=3e-4, lr_min=3e-5):
        if step < warmup:
            return lr_max * (step + 1) / warmup
        progress = (step - warmup) / max(1, total - warmup)
        return lr_min + 0.5 * (lr_max - lr_min) * (1.0 + np.cos(np.pi * progress))

    for s in [0, 9, 20, 510, 1000]:
        print(f"step {s:4d}: lr = {lr_schedule(s, 20, 1000):.6f}")

    grads = np.array([3.0, 4.0, 0.0, 0.0])
    max_norm = 1.0
    g_norm = float(np.linalg.norm(grads))
    scale = max_norm / g_norm if g_norm > max_norm else 1.0
    clipped = grads * scale
    print(f"grad norm={g_norm:.2f} -> clipped norm={float(np.linalg.norm(clipped)):.2f}, vec={np.round(clipped, 4).tolist()}")

    N_params = 7_000_000_000
    dp = 8
    for stage, b_per_param in [
        ("ZeRO-0 (no shard)", 16.0),
        ("ZeRO-1 (opt shard)", 4.0 + 12.0 / dp),
        ("ZeRO-2 (opt+grad)", 2.0 + 14.0 / dp),
        ("ZeRO-3 (all shard)", 16.0 / dp),
    ]:
        gb = (N_params * b_per_param) / (1024 ** 3)
        print(f"{stage:18s}: {gb:5.2f} GiB/GPU (dp={dp})")

    p = 4
    for m in [4, 16]:
        bubble = (p - 1) / (p - 1 + m)
        print(f"Pipeline p={p}, m={m:2d} micro-batches -> bubble fraction = {bubble:.3f}")
  stdin: ""
  output: |
    step    0: lr = 0.000015
    step    9: lr = 0.000150
    step   20: lr = 0.000300
    step  510: lr = 0.000165
    step 1000: lr = 0.000030
    grad norm=5.00 -> clipped norm=1.00, vec=[0.6, 0.8, 0.0, 0.0]
    ZeRO-0 (no shard) : 104.31 GiB/GPU (dp=8)
    ZeRO-1 (opt shard): 35.86 GiB/GPU (dp=8)
    ZeRO-2 (opt+grad) : 24.45 GiB/GPU (dp=8)
    ZeRO-3 (all shard): 13.04 GiB/GPU (dp=8)
    Pipeline p=4, m= 4 micro-batches -> bubble fraction = 0.429
    Pipeline p=4, m=16 micro-batches -> bubble fraction = 0.158
  text: With 20 warmup steps out of 1,000 (2%) and 0-indexed update steps (`lr_max * (step + 1) / warmup` for `step < 20`), the learning rate ramps linearly from `0.000015` at step 0 (`1/20` of peak) through `0.000150` at step 9, first reaches peak `0.000300` at step 19 (and starts cosine decay from `0.000300` at step 20), passes `0.000165` at midpoint step 510, and reaches the cosine floor `0.000030` at the schedule boundary `step = 1000` (after the 1,000 zero-indexed updates `0..999`). Clipping vector `[3, 4, 0, 0]` (`norm = 5.0`) to `max_norm = 1.0` preserves direction at `[0.6, 0.8, 0.0, 0.0]`. For a 7B model across `dp = 8` GPUs, static state evaluates to `104.31 GiB/GPU` (ZeRO-0), `35.86 GiB/GPU` (ZeRO-1), `24.45 GiB/GPU` (ZeRO-2), and `13.04 GiB/GPU` (ZeRO-3), while increasing micro-batches from `m = 4` to `m = 16` across `p = 4` pipeline stages changes the bubble fraction from `0.429` to `0.158`.
```

## Trace

```quarry-trace
caption: Compare ZeRO memory sharding stages across dp data-parallel ranks (16 bytes/param total) [src:rajbhandari-zero]
columns:
- ZeRO stage
- Sharded tensors
- Static bytes per param per GPU
rows:
- cells:
  - ZeRO-0 (DDP)
  - None (replicated)
  - "16 bytes (2w + 2g + 12opt)"
  text: For 7 billion parameters that is `104.31 GiB` on every GPU, however many take part. [src:rajbhandari-zero]
- cells:
  - ZeRO-1
  - FP32 master weights + moments (12 B)
  - "4 + 12 / dp bytes"
  text: At `dp = 8`, static state evaluates to `4 + 12 / 8 = 5.5` bytes/param (`35.86 GiB` for 7B versus `104.31 GiB` unsharded), with the same total communication volume as standard DDP. [src:rajbhandari-zero]
- cells:
  - ZeRO-2
  - Optimizer state + gradients (14 B)
  - "2 + 14 / dp bytes"
  text: Replaces all-reduce with reduce-scatter on gradients so each rank holds only its gradient shard. [src:rajbhandari-zero]
- cells:
  - ZeRO-3 (FSDP)
  - Optimizer + gradients + weights (16 B)
  - "16 / dp bytes"
  text: All-gathers each layer's weights right before forward/backward and frees them immediately after, adding about 50% to DDP's communication volume when both passes gather all parameters. [src:rajbhandari-zero] [src:d2l-sharding]
```

## The trap

Applying Tensor Parallelism across lower-bandwidth inter-node network links stalls every attention and FFN sublayer on blocking all-reduce synchronizations, [src:megatron-clusters] [src:shoeybi-megatron] whereas running FP16 without loss scaling can lose small gradients: below `~6e-5` FP16 values are subnormal and lose precision, and values far below its smallest subnormal, `~6e-8`, round to zero. [src:d2l-numerics]

## Quick checks

```quarry-quick
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/pretraining-stability-lr-schedules-and-parallelism/bf16-vs-fp16-exponent
  q: Why does BF16 training usually run without the loss scaling that FP16 training commonly uses?
  a: BF16 allocates 8 bits to the exponent (matching FP32's dynamic range up to `~3.4e38`), whereas FP16 allocates only 5 exponent bits (largest finite value `65,504`) and lets small gradients underflow.
  why: Matching FP32's exponent range keeps gradients inside representable exponents at the cost of fewer mantissa bits (7 vs 10).
  cite: d2l-numerics
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/pretraining-stability-lr-schedules-and-parallelism/zero-static-memory-breakdown
  q: Under standard mixed-precision AdamW (`16` bytes/param), how do the `16` bytes break down across weights, gradients, and optimizer states?
  a: '`2` bytes BF16 parameters + `2` bytes BF16 gradients + `4` bytes FP32 master weights + `4` bytes FP32 first moment `m` + `4` bytes FP32 second moment `v`.'
  why: FP32 master copies and moments preserve tiny weight updates that can round to zero in 7-bit BF16 mantissas.
  cite: rajbhandari-zero
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/pretraining-stability-lr-schedules-and-parallelism/megatron-tp-allreduce-savings
  q: In Megatron-LM Tensor Parallelism, why does an MLP split its first projection column-wise and its second projection row-wise?
  a: The element-wise activation applies directly to each GPU's local column slice with zero communication, and the row-wise second matmul produces partial sums combined by a single all-reduce.
  why: The slice of activations on each GPU is exactly the input slice that its row shard of the second matrix multiplies, so nothing has to move in between.
  cite: shoeybi-megatron
```
