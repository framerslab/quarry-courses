---
id: "556d72cb-6c8b-5114-8c7b-ee939f7e6aeb"
slug: mixed-precision-gradient-accumulation-and-memory
title: Mixed precision, gradient accumulation, and memory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/generative-models-and-training-at-scale/mixed-precision-gradient-accumulation-and-memory
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pytorch-amp
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Automatic Mixed Precision (torch.amp)'
    url: https://pytorch.org/docs/stable/amp.html
    accessed: "2026-12-10"
    license: BSD-3-Clause
  - id: pytorch-ckpt
    publisher: PyTorch Foundation
    title: 'PyTorch Documentation: Activation Checkpointing (torch.utils.checkpoint)'
    url: https://pytorch.org/docs/stable/checkpoint.html
    accessed: "2026-12-10"
    license: BSD-3-Clause
  - id: zero-2020
    publisher: SC20 / arXiv
    title: 'ZeRO: Memory Optimizations Toward Training Trillion Parameter Models (arXiv:1910.02054)'
    url: https://arxiv.org/abs/1910.02054
    accessed: "2026-12-10"
    license: All rights reserved
  - id: d2l-perf
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Computational Performance'
    url: https://d2l.ai/chapter_computational-performance/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
---

# Mixed precision, gradient accumulation, and memory

## In plain words

Training memory splits into **static model states** (weights, gradients, optimizer moments) and **dynamic activations** (intermediate tensors saved between forward and backward passes). For a model with `P` parameters trained with **FP32 Adam**, static states consume `16 * P` bytes (`4` bytes weights + `4` bytes gradients + `4` bytes first moment `m` + `4` bytes second moment `v`). **Mixed-precision training** executes matrix multiplications in 16-bit formats (**FP16** or **BF16**) to halve activation bandwidth and engage tensor-core throughput while retaining an **FP32 master copy** of weights and FP32 Adam moments so small parameter updates (`lr * step`) that would fall below half the local floating-point spacing of a 16-bit weight are not lost to rounding. In the mixed-precision Adam layout that stores persistent 16-bit working weights and gradients alongside FP32 master weights and moments, static storage totals `16 * P` bytes (`2` B 16-bit weights + `2` B 16-bit grads + `4` B FP32 master + `8` B FP32 Adam `m, v`); exact static bytes depend on storage layout (for example, PyTorch autocast over FP32 model parameters keeps FP32 weights, FP32 gradients, and FP32 Adam moments without a separate persistent 16-bit parameter copy). [src:pytorch-amp] [src:zero-2020]

IEEE **FP16** allocates `1` sign bit, `5` exponent bits, and `10` mantissa bits (max `65504`, smallest positive normal `~6.1e-5`, smallest subnormal `2^-24 ~= 5.96e-8`), so small gradients readily underflow to zero. **Dynamic loss scaling** multiplies the scalar loss by a factor `S` (such as `2^16 = 65536`) before `.backward()` to shift gradients into FP16's representable range, then divides by `S` in FP32 before clipping and optimizer updates; if any unscaled gradient is `Inf` or `NaN`, the scaler skips that step and halves `S`. **BF16** instead allocates `1` sign bit, `8` exponent bits (matching FP32's dynamic range up to `~3.4e38`), and `7` mantissa bits, matching FP32's exponent floor without loss scaling while giving up 3 bits of mantissa precision relative to FP16. [src:pytorch-amp]

Two orthogonal techniques shrink peak activation memory when a target batch size exceeds GPU RAM. **Gradient accumulation** splits an effective batch of size `K * B_micro` into `K` sequential micro-batches, divides each micro-batch loss by `K`, runs `.backward()` to accumulate summed gradients, and calls `optimizer.step()` + `zero_grad()` once every `K` micro-batches. **Activation checkpointing** (gradient checkpointing) discards intermediate activations inside selected blocks during the forward pass and recomputes them from saved block inputs during backpropagation, trading roughly one extra forward pass of compute for substantially lower activation storage (`O(sqrt(L))` checkpoints for `L` layers instead of `O(L)`). [src:pytorch-ckpt] [src:d2l-perf]

## Picture

```quarry-visual
caption: Mixed-precision training runs eligible forward ops in 16-bit under autocast, uses GradScaler to scale the loss for FP16 (typically computed in FP32), unscales gradients before clipping, and updates FP32 master weights. [src:pytorch-amp]
alt: 'Four sequential stage tiles showing: 1. 16-bit fwd (autocast matmul), 2. Scale + bwd (GradScaler FP16), 3. Unscale grad (grads / S), and 4. Master step (FP32 Adam update).'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. 16-bit fwd"
      - autocast matmul
    - - "2. Scale + bwd"
      - GradScaler FP16
    - - "3. Unscale grad"
      - grads / S
    - - "4. Master step"
      - FP32 Adam update
  alt: 'Four sequential stage tiles showing: 1. 16-bit fwd (autocast matmul), 2. Scale + bwd (GradScaler FP16), 3. Unscale grad (grads / S), and 4. Master step (FP32 Adam update).'
```

![Four sequential stage tiles showing: 1. 16-bit fwd (autocast matmul), 2. Scale + bwd (GradScaler FP16), 3. Unscale grad (grads / S), and 4. Master step (FP32 Adam update).](./assets/diagrams/mixed-precision-gradient-accumulation-and-memory-picture-1.svg)

## Why it works

A 1-billion-parameter model needs `14.90 GiB` for static Adam states alone before storing a single activation tensor, so GPU memory ceilings quickly block naive FP32 training. [src:zero-2020] Accounting for exact bytes per parameter, floating-point exponent limits, micro-batch accumulation, and checkpoint recomputation lets engineers fit large runs onto fixed hardware predictably. [src:pytorch-amp]

## The rule

Use BF16 autocast without a loss scaler on hardware with native BF16 support, pair FP16 autocast with `GradScaler`, budget static mixed-precision Adam memory according to its storage layout (`16 * P` bytes when storing persistent 16-bit weights and gradients alongside FP32 master and moments) before activations, and apply gradient accumulation or activation checkpointing when activation tensors dominate memory. [src:pytorch-amp] [src:pytorch-ckpt]

## How to do it

1. Budget static GPU memory first from your storage layout: for the persistent 16-bit weight/gradient plus FP32 master/moments Adam layout, multiply parameter count `P` by `16` bytes (`2` B 16-bit weights + `2` B 16-bit grads + `12` B FP32 master/moments) and divide by `1024^3` for GiB. [src:zero-2020]
2. When activations exceed free VRAM, wrap selected Transformer blocks with `torch.utils.checkpoint` before running the forward pass so per-block activations are recomputed during `.backward()`. [src:pytorch-ckpt]
3. Wrap forward and loss computation in autocast (`BF16` if supported; `FP16` with `GradScaler` otherwise), keeping reductions such as softmax and LayerNorm in FP32. [src:pytorch-amp]
4. For `K`-step gradient accumulation, divide each micro-batch loss by `K` (under FP16, pass `loss / K` through `scaler.scale(...)` before `.backward()`); on step `k % K == 0`, call `optimizer.step()` and `zero_grad()` on BF16, or `scaler.step(optimizer)`, `scaler.update()`, and `zero_grad()` on FP16. [src:pytorch-amp]
5. Profile peak allocated memory after 2 training steps to separate static state footprint from dynamic activation and fragmentation overhead. [src:d2l-perf]

## Worked example

```quarry-example
- id: deep-learning/generative-models-and-training-at-scale/mixed-precision-gradient-accumulation-and-memory/precision-limits-and-adam-memory-budget
  title: Demonstrate FP16 underflow vs loss scaling, gradient accumulation, and 1B Adam memory
  code: |-
    import numpy as np

    # 1) FP16 underflow below 2^-24 (~5.96e-8) vs loss scaling (S = 65536)
    tiny_grad = np.float32(1e-8)
    fp16_raw = np.float16(tiny_grad)
    scale = np.float32(65536.0)
    fp16_scaled = np.float16(tiny_grad * scale)
    fp32_unscaled = np.float32(fp16_scaled) / scale
    print(f"raw fp16={float(fp16_raw):.10f}, scaled->unscaled={float(fp32_unscaled):.10f}")

    # 2) Gradient accumulation: 1 batch of 4 vs 2 micro-batches of 2 for L = mean((w*x - y)^2)
    x = np.array([1.0, 2.0, 3.0, 4.0])
    y = np.array([2.0, 5.0, 8.0, 11.0])
    w = 2.0
    grad_full = float(np.mean(2.0 * (w * x - y) * x))
    grad_m1 = float(np.mean(2.0 * (w * x[:2] - y[:2]) * x[:2]))
    grad_m2 = float(np.mean(2.0 * (w * x[2:] - y[2:]) * x[2:]))
    grad_accum = 0.5 * (grad_m1 + grad_m2)
    print(f"grad full={grad_full:.4f}, accum={grad_accum:.4f}")

    # 3) Static model-state memory for 1e9 parameters in mixed-precision Adam (GiB)
    params = 1_000_000_000
    gib = 1024 ** 3
    bytes_per_param = 2 + 2 + 4 + 4 + 4  # fp16 w, fp16 g, fp32 master, fp32 m, fp32 v
    total_gib = params * bytes_per_param / gib
    print(f"1B mixed-precision Adam: {bytes_per_param} bytes/param -> {total_gib:.2f} GiB")
  stdin: ""
  output: |
    raw fp16=0.0000000000, scaled->unscaled=0.0000000100
    grad full=-10.0000, accum=-10.0000
    1B mixed-precision Adam: 16 bytes/param -> 14.90 GiB
  text: Casting `1e-8` directly to FP16 underflows completely to `0.0000000000`, whereas multiplying by `S = 65536` before FP16 storage and dividing by `S` in FP32 recovers `0.0000000100`. Averaging two size-2 micro-batch gradients matches the full size-4 batch gradient (`-10.0000`) identically, and static mixed-precision Adam state for `10^9` parameters totals `16` bytes/param (`14.90 GiB`). [src:pytorch-amp] [src:zero-2020]
```

## Trace

```quarry-trace
caption: Compare floating-point formats used in deep learning training [src:pytorch-amp]
columns:
- Format
- Bits (sign / exp / mantissa)
- Dynamic range and training note
rows:
- cells:
  - FP32
  - "1 / 8 / 23 (32 bits)"
  - Max ~3.4e38; standard for master weights and optimizer states
  text: Its 23 mantissa bits reduce rounding error, though an update smaller than half the local floating-point spacing can round to zero. [src:pytorch-amp]
- cells:
  - FP16
  - "1 / 5 / 10 (16 bits)"
  - Max 65504, min normal ~6.1e-5; dynamic loss scaling commonly used
  text: Narrow 5-bit exponent risks overflow above 65504 and gradient underflow; dynamic loss scaling is commonly used to mitigate underflow, while fixed scaling can also work and some workloads need no scaling. [src:pytorch-amp]
- cells:
  - BF16
  - "1 / 8 / 7 (16 bits)"
  - Max ~3.4e38; matches FP32 exponent range without loss scaling
  text: Trades 3 mantissa bits relative to FP16 for FP32's full 8-bit exponent range. [src:pytorch-amp]
```

## The trap

Accumulating gradients across `K` small micro-batches reproduces the exact full-batch gradient for linear layers and LayerNorm, *not* for BatchNorm: each micro-batch computes BatchNorm mean and variance over only `B_micro` samples rather than `K * B_micro`. Likewise, calling `clip_grad_norm_` *before* `scaler.unscale_(optimizer)` clips the `S`-scaled gradients against threshold `theta`, shrinking real parameter updates by `1 / S`. [src:pytorch-amp]

## Quick checks

```quarry-quick
- id: deep-learning/generative-models-and-training-at-scale/mixed-precision-gradient-accumulation-and-memory/bf16-vs-fp16-bit-layout
  q: Why does FP16 training commonly use dynamic loss scaling while BF16 training typically does not?
  a: FP16 has only 5 exponent bits (smallest positive normal `~6.1e-5`, max `65504`), so small gradients underflow to zero unless scaled; BF16 allocates 8 exponent bits matching FP32's dynamic range (`~3.4e38`).
  why: Exponent width controls representable magnitude range, whereas mantissa width controls relative precision.
  cite: pytorch-amp
- id: deep-learning/generative-models-and-training-at-scale/mixed-precision-gradient-accumulation-and-memory/mixed-precision-adam-byte-accounting
  q: In the persistent 16-bit weight/gradient mixed-precision Adam layout, why does static model state total `16` bytes per parameter?
  a: That layout stores 16-bit working weights (`2` B) and 16-bit gradients (`2` B) alongside an FP32 master weight copy (`4` B) and FP32 Adam first and second moments `m, v` (`4 + 4` B), totaling `16` bytes per parameter (other layouts, such as FP32 model parameters under autocast without a persistent 16-bit weight copy, keep weights and gradients in FP32).
  why: "16-bit matmuls cut activation storage and compute bandwidth, while FP32 master weights reduce rounding loss on small parameter updates and FP32 Adam moments track first and second gradient moments."
  cite: zero-2020
- id: deep-learning/generative-models-and-training-at-scale/mixed-precision-gradient-accumulation-and-memory/activation-checkpointing-tradeoff
  q: What resource does activation checkpointing save, and what cost does it pay in return?
  a: It lowers peak GPU activation memory by discarding intermediate tensors inside checkpointed blocks, paying extra compute to recompute those forward activations during the backward pass.
  why: Recomputing one checkpointed block adds roughly a second forward pass over that block while avoiding storing every inner tensor across all layers.
  cite: pytorch-ckpt
```
