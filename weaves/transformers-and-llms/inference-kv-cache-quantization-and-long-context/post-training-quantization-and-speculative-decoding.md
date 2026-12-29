---
id: "2a0c9c46-79e7-5871-8ada-3780a37b4a65"
slug: post-training-quantization-and-speculative-decoding
title: Post-training quantization and speculative decoding
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: llmint8-2022
    publisher: arXiv / University of Washington
    title: 'LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale'
    url: https://arxiv.org/abs/2208.07339
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: smoothquant-2022
    publisher: arXiv / MIT
    title: 'SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models'
    url: https://arxiv.org/abs/2211.10438
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: awq-2023
    publisher: arXiv / MIT
    title: 'AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration'
    url: https://arxiv.org/abs/2306.00978
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: speculative-2022
    publisher: arXiv / Google Research
    title: Fast Inference from Transformers via Speculative Decoding
    url: https://arxiv.org/abs/2211.17192
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
---

# Post-training quantization and speculative decoding

## In plain words

**Post-training quantization (PTQ)** maps FP16/BF16 weights or activations onto low-bit integers (INT8, INT4) after training. **Symmetric quantization** centers zero at `0` with scale `s = max(|x|) / q_max` and `q = clamp(round(x / s), -q_max, q_max)` (where `q_max = 127` for INT8 or `7` for signed INT4); **asymmetric affine quantization** shifts skewed ranges `[x_min, x_max]` via scale `s = (x_max - x_min) / (q_max - q_min)` and integer zero-point `z = round(-x_min / s) + q_min`. Computing one scale per small **group** (such as `g = 128` weights) confines large weights to their own group while adding `16 / 128 = 0.125` bits of FP16 scale metadata per weight. [src:awq-2023]

In Transformers above roughly 6B parameters, Dettmers et al. observed **emergent activation outliers** concentrated in a small fraction of feature channels whose magnitudes exceed typical channels by 20x to 100x. Naive per-tensor activation quantization lets those outliers stretch `s` until normal channels collapse onto zero. **Weight-only quantization** (`W4A16`, such as AWQ) keeps activations in FP16 and scales salient weight channels before 4-bit rounding, using one quarter of raw FP16 weight storage before per-group metadata and dequantizing to FP16 on the fly during decode. **Weight-activation quantization** (`W8A8`, such as SmoothQuant) mathematically migrates difficulty from activations `X` into weights `W` via a per-channel diagonal factor `Y = (X diag(s)^-1) (diag(s) W)` so both matrices can run on INT8 tensor cores during compute-bound prefill. [src:llmint8-2022] [src:smoothquant-2022] [src:awq-2023]

Orthogonal to numeric compression, **speculative decoding** addresses decode's sequential memory-bandwidth bottleneck without altering output statistics. A small **draft model** `q` proposes `K` candidate tokens autoregressively, and the large **target model** `p` executes one parallel forward pass that computes `K + 1` next-token distributions: the first `K` distributions verify the `K` draft tokens, and the `(K + 1)`-th supplies a bonus token if all `K` are accepted. Each draft token `x` is accepted with probability `min(1, p(x) / q(x))`; at the first rejection, one replacement token is drawn from the normalized residual distribution `norm(max(0, p(x) - q(x)))`. By construction, the resulting marginal distribution matches `p(x)` identically. [src:speculative-2022]

## Picture

```quarry-visual
caption: Speculative decoding drafts K tokens sequentially with q, runs one target pass of p to compute K+1 distributions (the first K verify the K draft tokens and the last supplies a bonus token if all K are accepted), and resamples on rejection from the exact residual. [src:speculative-2022]
alt: A left-to-right flowchart showing a draft model node feeding a target model scoring node, followed by an acceptance decision diamond that branches either to accepting the drafted tokens with a bonus token or to keeping the accepted prefix and resampling from the normalized positive residual distribution.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        D["Draft q proposes K tokens"] --> V["Target p scores K+1 distributions"]
        V --> T{"u <= p(x)/q(x)"}
        T -->|All K pass| B["Accept K + bonus token"]
        T -->|Reject at j| R["Keep j-1 + sample norm max(0, p-q)"]
    title: Draft-verify speculative decoding loop
  alt: A left-to-right flowchart showing a draft model node feeding a target model scoring node, followed by an acceptance decision diamond that branches either to accepting the drafted tokens with a bonus token or to keeping the accepted prefix and resampling from the normalized positive residual distribution.
```

![A left-to-right flowchart showing a draft model node feeding a target model scoring node, followed by an acceptance decision diamond that branches either to accepting the drafted tokens with a bonus token or to keeping the accepted prefix and resampling from the normalized positive residual distribution.](./assets/diagrams/post-training-quantization-and-speculative-decoding-picture-1.svg)

## Why it works

In bandwidth-bound small-batch decode, storing weights in 4-bit `W4A16` replaces 16-bit weight storage with 4 bits plus per-group metadata (at the cost of on-the-fly FP16 dequantization and potential quantization error), while speculative decoding evaluates `K + 1` candidate positions in one target forward pass instead of `K + 1` sequential passes, shortening step latency only when expected emitted tokens per cycle `(1 - alpha^(K + 1)) / (1 - alpha)` (accepted draft tokens plus the final bonus or resampled token) outweigh the draft model's `K` sequential steps and spare compute headroom exists. [src:awq-2023] [src:speculative-2022] In compute-bound prefill, invoking INT8 matrix units requires both operands in 8-bit (`W8A8`), which avoids severe activation quantization error only after emergent outlier channels are decomposed in FP16 (`LLM.int8()`) or rescaled into weights (`SmoothQuant`). [src:llmint8-2022] [src:smoothquant-2022]

## The rule

Use group-wise `W4A16` (with salient-channel scaling) when HBM weight bandwidth limits decode, use outlier-handled `W8A8` (`X diag(s)^-1 * diag(s) W`) when tensor-core compute limits prefill, and in speculative decoding accept each draft token `x` with probability `min(1, p(x) / q(x))` and resample rejections from `norm(max(0, p - q))` so the output distribution equals `p` exactly. [src:smoothquant-2022] [src:awq-2023] [src:speculative-2022]

## How to do it

1. Choose symmetric quantization for zero-centered weights (`q_max = 7` for INT4, `127` for INT8) and asymmetric affine quantization when activations are one-sided (such as post-ReLU tensors). [src:awq-2023]
2. Set quantization group size `g` along the input channel dimension (commonly `64` or `128`), where one FP16 scale per group adds `16 / g` bits per weight (`0.25` bits at `g = 64` and `0.125` bits at `g = 128`) plus any zero-point metadata for asymmetric schemes. [src:awq-2023]
3. Profile activation channel maxima on a small calibration set before `W8A8` deployment; apply `SmoothQuant` migration factors `s_j = max(|X_j|)^alpha / max(|W_j|)^(1 - alpha)` (often `alpha = 0.5`) to equalize dynamic ranges. [src:smoothquant-2022]
4. In speculative decoding, measure empirical acceptance rate `alpha` and draft-to-target latency ratio `c` to select lookahead depth `K`, since expected emitted tokens per cycle (accepted drafts plus the final replacement or bonus token) scale as `(1 - alpha^(K + 1)) / (1 - alpha)`. [src:speculative-2022]
5. Verify quantized checkpoints on held-out perplexity and task evaluations, and confirm speculative decoding reproduces exact target-model statistics on stochastic sampling tests. [src:llmint8-2022] [src:speculative-2022]

## Worked example

```quarry-example
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/quantization-and-speculative-numpy
  title: Compare per-tensor vs group-wise INT4 quantization error and verify exact speculative decoding
  code: |-
    import numpy as np

    # 8-element weight vector with one outlier in group 1
    w = np.array([0.12, -0.25, 0.31, -0.18, 0.09, -0.22, 0.15, 4.80])

    def sym_int4(arr):
        scale = np.max(np.abs(arr)) / 7.0
        q = np.clip(np.round(arr / scale), -7, 7)
        return q * scale

    w_tensor = sym_int4(w)
    w_group = np.concatenate([sym_int4(w[:4]), sym_int4(w[4:])])
    err_tensor = np.abs(w[:4] - w_tensor[:4])
    err_group = np.abs(w[:4] - w_group[:4])
    print(f"Group-0 INT4 error (non-outlier half): per-tensor max={err_tensor.max():.4f} | group(g=4) max={err_group.max():.4f}")

    # Speculative decoding marginal probability identity across 4 tokens
    p_tgt = np.array([0.50, 0.30, 0.15, 0.05])
    q_dft = np.array([0.35, 0.40, 0.20, 0.05])
    acc_prob = np.minimum(1.0, p_tgt / q_dft)
    alpha = float(np.sum(q_dft * acc_prob))
    residual = np.maximum(0.0, p_tgt - q_dft)
    residual = residual / np.sum(residual)
    p_spec = q_dft * acc_prob + (1.0 - alpha) * residual
    print(f"Speculative acceptance alpha={alpha:.4f} | max |p_spec - p_tgt|={np.max(np.abs(p_spec - p_tgt)):.1e}")
  stdin: ""
  output: |
    Group-0 INT4 error (non-outlier half): per-tensor max=0.3100 | group(g=4) max=0.0157
    Speculative acceptance alpha=0.8500 | max |p_spec - p_tgt|=0.0e+00
  text: Under one per-tensor INT4 scale (`4.80 / 7 = 0.6857`), every element in the non-outlier half `w[:4]` rounds to `0`, leaving a max error of `0.3100`; splitting into groups of `g = 4` isolates `4.80` to group 1 and cuts group-0 max error to `0.0157`. In speculative decoding, acceptance rate `alpha = 0.8500` combines accepted draft mass `min(p, q)` with resampled residual mass `max(0, p - q)` to recover `p_tgt` with `0.0e+00` discrepancy. [src:awq-2023] [src:speculative-2022]
```

## Trace

```quarry-trace
caption: Match compression and decoding methods to their hardware bottleneck and tradeoff [src:smoothquant-2022] [src:awq-2023] [src:speculative-2022]
columns:
- Method
- Primary bottleneck addressed
- Precision and runtime tradeoff
rows:
- cells:
  - W4A16 (group-wise PTQ)
  - Decode HBM weight bandwidth and VRAM
  - Raw 4-bit weights use one quarter of FP16 storage before scale/zero-point metadata; dequantizes to FP16 on the fly; accuracy loss depends on model, quantization settings, and task and can be substantial
  text: AWQ protects ~1% salient channels based on activation magnitudes before rounding. [src:awq-2023]
- cells:
  - W8A8 (SmoothQuant / LLM.int8)
  - Prefill compute and weight memory
  - Uses INT8 tensor cores; requires outlier smoothing or mixed-precision outlier decomposition
  text: Diagonal channel scaling keeps Y = X W mathematically invariant prior to quantization. [src:llmint8-2022] [src:smoothquant-2022]
- cells:
  - Speculative decoding
  - Sequential decode memory sweeps
  - Zero distribution drift from p; latency depends on draft acceptance rate alpha and draft cost c
  text: When alpha is low or batch size B is already compute-bound, extra verification FLOPs can raise latency. [src:speculative-2022]
```

## The trap

Quantizing activations per-tensor without checking for emergent outlier channels collapses most normal activations onto zero and causes sharp perplexity spikes. Similarly, deploying speculative decoding at large batch sizes `B` where the target model is already compute-bound adds `K` extra parallel token verifications without spare compute headroom, increasing step latency rather than reducing it. [src:llmint8-2022] [src:speculative-2022]

## Quick checks

```quarry-quick
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/smoothquant-identity
  q: How does SmoothQuant transfer quantization difficulty from outlier activation channels into weight matrices without changing the algebraic matrix product `Y = X W` before quantization?
  a: It inserts an inverse diagonal pair `Y = (X diag(s)^-1) (diag(s) W)`, shrinking outlier columns of `X` by `s_j` and multiplying corresponding rows of `W` by `s_j` before INT8 rounding.
  why: '`diag(s)^-1 @ diag(s) = I`, so the exact real-valued matrix product is algebraically unchanged before INT8 rounding while both factors have smoother ranges.'
  cite: smoothquant-2022
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/w4a16-vs-w8a8
  q: Why does weight-only `W4A16` target small-batch decode while `W8A8` targets compute-bound prefill?
  a: Small-batch decode is bound by HBM weight traffic (where 4-bit weights use one quarter of raw FP16 weight storage before per-group metadata even when compute runs in FP16), whereas compute-bound prefill requires both operands in INT8 (`W8A8`) to invoke higher-throughput integer matrix units.
  why: FP16 matrix cores cannot increase peak FLOPs from 4-bit weights alone once arithmetic intensity exceeds the hardware ridge point.
  cite: awq-2023
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/speculative-exact-proof
  q: In speculative decoding, if draft probability `q(x) = 0.40` and target probability `p(x) = 0.30`, what is the acceptance probability for `x`, and what residual mass does `x` receive upon rejection?
  a: Acceptance probability is `min(1, 0.30 / 0.40) = 0.75`, contributing `0.40 * 0.75 = 0.30 = p(x)` directly, and `max(0, 0.30 - 0.40) = 0.0` residual mass upon rejection, so total probability of emitting `x` equals `0.30` exactly.
  why: Every token receives `min(p(x), q(x))` on acceptance and `max(0, p(x) - q(x))` on rejection, which sums identically to `p(x)`.
  cite: speculative-2022
```
