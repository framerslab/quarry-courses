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
  - id: hf-quantization-concepts
    publisher: Hugging Face
    title: 'Transformers Documentation: Quantization concepts'
    url: https://huggingface.co/docs/transformers/quantization/concept_guide
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: wu-2020-integer-quantization
    publisher: arXiv / NVIDIA
    title: 'Integer Quantization for Deep Learning Inference: Principles and Empirical Evaluation'
    url: https://arxiv.org/pdf/2004.09602
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.1.2 Scale Quantization"
  - id: dettmers-4bit-2022
    publisher: arXiv / University of Washington
    title: 'The case for 4-bit precision: k-bit Inference Scaling Laws'
    url: https://arxiv.org/pdf/2212.09720
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: llmint8-2022
    publisher: arXiv / University of Washington
    title: 'LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale'
    url: https://arxiv.org/pdf/2208.07339
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: smoothquant-2022
    publisher: arXiv / MIT
    title: 'SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models'
    url: https://arxiv.org/pdf/2211.10438
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: awq-2023
    publisher: arXiv / MIT
    title: 'AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration'
    url: https://arxiv.org/html/2306.00978v5
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: speculative-2022
    publisher: arXiv / Google Research
    title: Fast Inference from Transformers via Speculative Decoding
    url: https://arxiv.org/pdf/2211.17192
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: turbospec-2024
    publisher: arXiv / UC Berkeley
    title: 'TurboSpec: Closed-loop Speculation Control System for Optimizing LLM Serving Goodput'
    url: https://arxiv.org/pdf/2406.14066
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Post-training quantization and speculative decoding

## In plain words

**Post-training quantization (PTQ)** maps FP16/BF16 weights or activations onto low-bit integers (INT8, INT4) after training. [src:hf-quantization-concepts] **Symmetric quantization** centers zero at `0` with scale `s = max(|x|) / q_max` and `q = clamp(round(x / s), -q_max, q_max)` (where `q_max = 127` for INT8 or `7` for signed INT4); **asymmetric affine quantization** takes a skewed range `[x_min, x_max]`, widened to include 0 if necessary, via scale `s = (x_max - x_min) / (q_max - q_min)` and integer zero-point `z = round(-x_min / s) + q_min`. An all-zero group leaves no range, so set `s = 1` there instead of dividing by zero. [src:smoothquant-2022] [src:wu-2020-integer-quantization] [src:hf-quantization-concepts] Computing one scale per small **group** (such as `g = 128` weights) confines large weights to their own group while adding `16 / 128 = 0.125` bits of FP16 scale metadata per weight. [src:hf-quantization-concepts] [src:dettmers-4bit-2022]

In Transformers above roughly 6B parameters, Dettmers et al. observed **emergent activation outliers** concentrated in a small fraction of feature channels, with magnitudes up to 20x those of other channels; the SmoothQuant authors measured outliers about 100x larger than most activation values. [src:llmint8-2022] [src:smoothquant-2022] Naive per-tensor activation quantization lets those outliers stretch `s` until normal channels have only a few integer levels left and many of their values round to zero. [src:llmint8-2022] [src:smoothquant-2022] **Weight-only quantization** (`W4A16`) stores 4-bit weights, one quarter of the raw FP16 size before per-group metadata, keeps activations in FP16, and dequantizes the weights to FP16 on the fly during decode. [src:hf-quantization-concepts] AWQ, one such method, also scales salient weight channels up before rounding, with the inverse scale on the matching activations. [src:awq-2023] **Weight-activation quantization** (`W8A8`) puts both matrices in 8 bits, so they can run on INT8 tensor cores during compute-bound prefill. [src:hf-quantization-concepts] SmoothQuant prepares a model for it by moving difficulty from the activations `X` into the weights `W` with a per-channel factor, `Y = (X diag(s)^-1) (diag(s) W)`. [src:smoothquant-2022]

Apart from numeric compression, **speculative decoding** addresses decode's sequential memory-bandwidth bottleneck without altering output statistics. A small **draft model** `q` proposes `K` candidate tokens autoregressively, and the large **target model** `p` executes one parallel forward pass that computes `K + 1` next-token distributions: the first `K` distributions verify the `K` draft tokens, and the `(K + 1)`-th supplies a bonus token if all `K` are accepted. Each draft token `x` is accepted with probability `min(1, p(x) / q(x))`; at the first rejection, one replacement token is drawn from the normalized residual distribution `norm(max(0, p(x) - q(x)))`. By construction, the resulting marginal distribution matches `p(x)` identically. [src:speculative-2022]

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

In bandwidth-bound small-batch decode, storing weights in 4-bit `W4A16` replaces 16-bit weight storage with 4 bits plus per-group metadata (at the cost of on-the-fly FP16 dequantization and potential quantization error) [src:hf-quantization-concepts] [src:awq-2023], while speculative decoding evaluates `K + 1` candidate positions in one target forward pass instead of `K + 1` sequential passes, lowering latency per token only when the expected emitted tokens per cycle outweigh the draft model's `K` sequential steps and spare compute headroom exists. [src:speculative-2022] In compute-bound prefill, invoking INT8 matrix units requires both operands in 8-bit (`W8A8`), where activation quantization error becomes much smaller once emergent outlier channels are decomposed in FP16 (`LLM.int8()`) or rescaled into weights (`SmoothQuant`). [src:hf-quantization-concepts] [src:smoothquant-2022] [src:llmint8-2022]

## The rule

Use group-wise `W4A16` when the weight bytes read from HBM limit decode. [src:hf-quantization-concepts] [src:awq-2023] Use `W8A8` with its activation outliers handled when tensor-core compute limits prefill. [src:hf-quantization-concepts] [src:smoothquant-2022] In speculative decoding, accept a draft token `x` with probability `min(1, p(x) / q(x))` and resample a rejection from `norm(max(0, p - q))`, which keeps the output distribution equal to `p`. [src:speculative-2022]

## How to do it

1. Choose symmetric quantization for zero-centered weights (`q_max = 7` for INT4, `127` for INT8) and asymmetric affine quantization when activations are one-sided (such as post-ReLU tensors). [src:wu-2020-integer-quantization] [src:hf-quantization-concepts] [src:llmint8-2022]
2. Set quantization group size `g` (for example `64` or `128` consecutive weights), where one FP16 scale per group adds `16 / g` bits per weight (`0.25` bits at `g = 64` and `0.125` bits at `g = 128`) plus any zero-point metadata for asymmetric schemes. [src:dettmers-4bit-2022] [src:hf-quantization-concepts] [src:awq-2023]
3. Profile activation channel maxima on a small calibration set before `W8A8` deployment; apply `SmoothQuant` migration factors `s_j = max(|X_j|)^alpha / max(|W_j|)^(1 - alpha)` (often `alpha = 0.5`) to equalize dynamic ranges, with a small positive floor in place of any maximum that is 0. [src:smoothquant-2022]
4. In speculative decoding, measure the acceptance rate `alpha` and the draft-to-target latency ratio `c` to select lookahead depth `K`. If each draft token is accepted with the same probability `alpha < 1` once all before it were accepted, a cycle emits `(1 - alpha^(K + 1)) / (1 - alpha)` tokens on average, counting the final replacement or bonus token. If acceptance varies by position or context, measure emitted tokens per cycle directly. [src:speculative-2022]
5. Verify quantized checkpoints on held-out perplexity and task evaluations, and compare the token frequencies of speculative decoding with those of the target model. The acceptance and residual formulas make it exact; the sampling test catches errors in the code. [src:llmint8-2022] [src:speculative-2022]

## Worked example

```quarry-example
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/quantization-and-speculative-numpy
  title: Compare per-tensor vs group-wise INT4 quantization error and verify exact speculative decoding
  code: |-
    import numpy as np

    # 8-element weight vector with one outlier in group 1
    w = np.array([0.12, -0.25, 0.31, -0.18, 0.09, -0.22, 0.15, 4.80])

    def sym_int4(arr):
        scale = np.max(np.abs(arr)) / 7.0 or 1.0  # an all-zero group keeps scale 1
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
  text: Under one per-tensor INT4 scale (`4.80 / 7 = 0.6857`), every element in the non-outlier half `w[:4]` rounds to `0`, leaving a max error of `0.3100`; splitting into groups of `g = 4` isolates `4.80` to group 1 and cuts group-0 max error to `0.0157`. In speculative decoding, acceptance rate `alpha = 0.8500` combines accepted draft mass `min(p, q)` with resampled residual mass `max(0, p - q)` to recover `p_tgt` with `0.0e+00` discrepancy.
```

## Trace

```quarry-trace
caption: Match compression and decoding methods to their hardware bottleneck and tradeoff
columns:
- Method
- Primary bottleneck addressed
- Precision and runtime tradeoff
rows:
- cells:
  - W4A16 (group-wise PTQ)
  - Decode HBM weight bandwidth and VRAM
  - Raw 4-bit weights use one quarter of FP16 storage before scale/zero-point metadata; dequantizes to FP16 on the fly; accuracy loss depends on model, quantization settings, and task and can be substantial
  text: 'AWQ is one `W4A16` method. It protects the roughly 1% of weights that matter most: it finds their channels from activation magnitudes and scales them up before rounding, with the inverse scale on the activations. [src:awq-2023]'
- cells:
  - W8A8 (SmoothQuant / LLM.int8)
  - Prefill compute and weight memory
  - Uses INT8 tensor cores; handling the outliers cuts activation error, but ranges that the calibration data missed remain a risk
  text: When a linear or normalization layer comes directly before, SmoothQuant folds the activation scaling into its parameters, so the scaling adds no work at run time. [src:smoothquant-2022]
- cells:
  - Speculative decoding
  - Sequential decode memory sweeps
  - Zero distribution drift from p; latency depends on draft acceptance rate alpha and draft cost c
  text: With `K = 4` and every draft token accepted at a rate of `0.8`, a cycle emits about `3.36` tokens on average. [src:speculative-2022]
```

## The trap

Quantizing activations per-tensor without checking for emergent outlier channels can collapse most normal activations onto zero and sharply raise perplexity. [src:llmint8-2022] [src:smoothquant-2022] Similarly, deploying speculative decoding at large batch sizes `B` where the target model is already compute-bound adds `K` extra parallel token verifications without spare compute headroom, which can raise latency instead of lowering it. [src:speculative-2022] [src:turbospec-2024]

## Quick checks

```quarry-quick
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/smoothquant-identity
  q: How does SmoothQuant transfer quantization difficulty from outlier activation channels into weight matrices without changing the algebraic matrix product `Y = X W` before quantization?
  a: It inserts an inverse diagonal pair `Y = (X diag(s)^-1) (diag(s) W)`, shrinking outlier columns of `X` by `s_j` and multiplying corresponding rows of `W` by `s_j` before INT8 rounding.
  why: '`diag(s)^-1 @ diag(s) = I`, so the real-valued product is unchanged. The activation outliers shrink while the matching weight rows can grow, which moves the difficulty to the weights.'
  cite: smoothquant-2022
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/w4a16-vs-w8a8
  q: Why does weight-only `W4A16` target small-batch decode while `W8A8` targets compute-bound prefill?
  a: While weights are most of the bytes read, small-batch decode is bound by HBM weight traffic (where 4-bit weights use one quarter of raw FP16 weight storage before per-group metadata even when compute runs in FP16), whereas compute-bound prefill requires both operands in INT8 (`W8A8`) to invoke higher-throughput integer matrix units.
  why: FP16 matrix cores cannot increase peak FLOPs from 4-bit weights alone once arithmetic intensity exceeds the hardware ridge point.
  cite: hf-quantization-concepts
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/post-training-quantization-and-speculative-decoding/speculative-exact-proof
  q: In speculative decoding, if draft probability `q(x) = 0.40` and target probability `p(x) = 0.30`, what is the acceptance probability for `x`, and what residual mass does `x` receive upon rejection?
  a: Acceptance probability is `min(1, 0.30 / 0.40) = 0.75`, contributing `0.40 * 0.75 = 0.30 = p(x)` directly, and `max(0, 0.30 - 0.40) = 0.0` residual mass upon rejection, so total probability of emitting `x` equals `0.30` exactly.
  why: Every token receives `min(p(x), q(x))` on acceptance and `max(0, p(x) - q(x))` on rejection, which sums identically to `p(x)`.
  cite: speculative-2022
```
