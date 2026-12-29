---
id: a34d0f6e-123c-528d-bb46-7f460822b2cb
slug: lora-qlora-and-test-time-reasoning
title: LoRA, QLoRA, and test-time reasoning
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/post-training-sft-rlhf-and-dpo/lora-qlora-and-test-time-reasoning
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: lora-2021
    publisher: arXiv / Microsoft
    title: 'LoRA: Low-Rank Adaptation of Large Language Models'
    url: https://arxiv.org/pdf/2106.09685
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "4 Our Method"
  - id: qlora-2023
    publisher: arXiv / University of Washington
    title: 'QLoRA: Efficient Finetuning of Quantized LLMs'
    url: https://arxiv.org/pdf/2305.14314
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "3 QLoRA Finetuning"
  - id: cot-2022
    publisher: arXiv / Google Research
    title: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models
    url: https://arxiv.org/pdf/2201.11903
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: self-consistency-2022
    publisher: arXiv / Google Research
    title: Self-Consistency Improves Chain of Thought Reasoning in Language Models
    url: https://arxiv.org/pdf/2203.11171
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: test-time-compute-2024
    publisher: arXiv / UC Berkeley
    title: Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters
    url: https://arxiv.org/pdf/2408.03314
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: rajbhandari-zero
    publisher: arXiv
    title: 'ZeRO: Memory Optimizations Toward Training Trillion Parameter Models'
    url: https://arxiv.org/pdf/1910.02054
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: hayou-lora-init
    publisher: arXiv
    title: The Impact of Initialization on LoRA Finetuning Dynamics
    url: https://arxiv.org/pdf/2406.08447
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "2.1 Initialization of LoRA Adapters"
  - id: peft-lora
    publisher: Hugging Face
    title: 'PEFT 0.22.0 Documentation: LoRA'
    url: https://huggingface.co/docs/peft/v0.22.0/package_reference/lora
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Initialization
  - id: peft-quantization
    publisher: Hugging Face
    title: 'PEFT Documentation: Quantization'
    url: https://huggingface.co/docs/peft/developer_guides/quantization
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Merging adapters into quantized weights
  - id: trl-peft
    publisher: Hugging Face
    title: 'TRL Documentation: PEFT Integration'
    url: https://huggingface.co/docs/trl/peft_integration
    accessed: "2026-12-25"
    license: Apache-2.0
  - id: pytorch-adamw
    publisher: PyTorch
    title: 'PyTorch 2.16 documentation: AdamW'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.optim.AdamW.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: brown-monkeys
    publisher: arXiv
    title: 'Large Language Monkeys: Scaling Inference Compute with Repeated Sampling'
    url: https://arxiv.org/pdf/2407.21787
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: chen-lm-calls
    publisher: arXiv
    title: Are More LM Calls All You Need? Towards the Scaling Properties of Compound AI Systems
    url: https://arxiv.org/pdf/2403.02419
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
---

# LoRA, QLoRA, and test-time reasoning

## In plain words

Full-parameter mixed-precision fine-tuning of a 70B-parameter model stores FP16 weights, FP16 gradients, FP32 master weights, and FP32 AdamW first and second moments (16 bytes per parameter before activations), which comes to 1,120 GB of GPU memory. [src:rajbhandari-zero] [src:pytorch-adamw] [src:qlora-2023] **Low-Rank Adaptation (LoRA)** freezes each pretrained weight matrix `W_0` of shape `(d_out, d_in)` and injects a trainable low-rank update `W_eff = W_0 + (alpha / r) * B @ A`, where `A` has shape `(r, d_in)` and `B` has shape `(d_out, r)` with `r << min(d_in, d_out)`. `A` starts from random Gaussian draws and `B` starts at all zeros so `B @ A = 0` at step 0, preserving the behavior of the frozen weights initially while cutting trainable parameters from `d_in * d_out` to `r * (d_in + d_out)`. After training, adding `(alpha / r) * B @ A` into `W_0` merges the adapter with zero extra inference matrix multiplications. [src:lora-2021]

**QLoRA** compresses the frozen base weights `W_0` further into **4-bit NormalFloat (NF4)**, a quantile-spaced 4-bit datatype matched to zero-mean Gaussian weight distributions, paired with **double quantization** (quantizing the per-block FP32 quantization scales themselves to FP8) and **paged optimizers** (transferring optimizer state pages to CPU memory during gradient checkpoint spikes). During each forward and backward pass, NF4 blocks dequantize on the fly to BF16 while gradients update only the BF16 LoRA matrices `A` and `B`. [src:qlora-2023]

Beyond weight updates at training time, **test-time compute scaling** allocates additional inference tokens per query. [src:test-time-compute-2024] **Chain-of-thought (CoT)** generation writes intermediate reasoning steps before emitting a final answer [src:cot-2022]; **self-consistency (majority voting)** samples `K` independent CoT paths and selects the modal final answer, which chooses a valid answer only when it is the most frequent outcome among the `K` samples [src:self-consistency-2022]; and **verifier-guided search** uses a process or outcome reward verifier to score and rerank candidate trajectories or steer tree search, which can pick a right answer that few samples reached if the verifier scores it highest. How well that works depends on whether any sample is right, on the quality of the verifier, and on the difficulty of the question. [src:test-time-compute-2024] [src:brown-monkeys]

## Picture

```quarry-visual
caption: LoRA and QLoRA keep the base weights W_0 frozen and update only the low-rank factors A and B; gradients still pass back through W_0 to earlier layers. [src:lora-2021] [src:qlora-2023]
alt: 'A left-to-right flowchart where input x splits into two branches: the top branch passes through frozen W_0 (FP16 for LoRA or NF4 dequantized to BF16 for QLoRA), the bottom branch passes through trainable A, trainable B, and scaling by alpha/r, and both branches sum into output h.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X[Input x] --> W0["Frozen W_0: FP16 or NF4 to BF16"]
        X --> A[Trainable A r x d_in]
        A --> B[Trainable B d_out x r]
        B --> SC[Scale alpha / r]
        W0 --> SUM((+))
        SC --> SUM
        SUM --> H[Output h]
    title: LoRA and QLoRA parallel adapter branch
  alt: 'A left-to-right flowchart where input x splits into two branches: the top branch passes through frozen W_0 (FP16 for LoRA or NF4 dequantized to BF16 for QLoRA), the bottom branch passes through trainable A, trainable B, and scaling by alpha/r, and both branches sum into output h.'
```

![A left-to-right flowchart where input x splits into two branches: the top branch passes through frozen W_0 (FP16 for LoRA or NF4 dequantized to BF16 for QLoRA), the bottom branch passes through trainable A, trainable B, and scaling by alpha/r, and both branches sum into output h.](./assets/diagrams/lora-qlora-and-test-time-reasoning-picture-1.svg)

## Why it works

Freezing `W_0` and training only low-rank factors `r * (d_in + d_out)` under LoRA reduces gradient and optimizer-state bytes in proportion to the trainable parameter ratio, and storing frozen `W_0` in 4-bit NF4 under QLoRA shrinks raw base-weight storage to one quarter of FP16 before quantization metadata, at the tradeoff of on-the-fly BF16 dequantization compute during training and rank-`r` constrained updates. [src:lora-2021] [src:qlora-2023] Test-time methods change no weights, but their cost returns with every query: `K` sampled answers generate about `K` times the tokens of one.

## The rule

Compute the LoRA forward map as `h = W_0 x + (alpha / r) * B (A x)` with random `A` and zero-initialized `B`. [src:lora-2021] Under QLoRA, store the frozen `W_0` in NF4 and dequantize it to BF16 for computation. [src:qlora-2023] At test time, choose the number of samples and majority voting or a verifier by the difficulty of the question and the latency you can accept. [src:test-time-compute-2024]

## How to do it

1. Freeze the base weights and attach LoRA adapters across all linear projections (attention Q, K, V, O and MLP gate, up, down) rather than attention Q and V alone, using rank `r` (such as `8` to `64`) and scaling ratio `alpha / r`. [src:trl-peft] [src:qlora-2023] [src:lora-2021]
2. Initialize `A` with Kaiming uniform or Gaussian weights and `B` with exact zeros so step-0 outputs match those of the frozen base exactly. Under QLoRA that base is the quantized one, whose outputs can already differ a little from the original checkpoint's. [src:peft-lora]
3. Under QLoRA, quantize frozen base layers to NF4 with 64-weight blocks and double quantization, set compute dtype to BF16, and use a paged optimizer to handle memory spikes. [src:qlora-2023]
4. After FP16/BF16 LoRA training, fold `(alpha / r) * B @ A` into `W_0` before serving (or keep adapters unmerged when serving many tenant adapters over one shared base). [src:lora-2021]
5. For test-time scaling on math or code, compare single-pass decoding against `K`-sample majority voting and verifier-ranked search over the same `K` samples on a validation split to measure accuracy versus total generated tokens.

## Worked example

```quarry-example
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/lora-qlora-and-test-time-reasoning/lora-qlora-and-majority-vote-numpy
  title: Verify LoRA step-0 identity, weight merging, parameter ratio, and majority-vote math in NumPy
  code: |-
    import numpy as np
    from math import comb

    W0 = np.array([
        [1.0, 0.5, -0.2, 0.1],
        [0.0, 1.2, 0.3, -0.4],
        [-0.3, 0.2, 0.8, 0.5],
        [0.4, -0.1, 0.2, 1.0],
    ])
    A = np.array([
        [0.2, -0.1, 0.3, 0.0],
        [-0.1, 0.4, 0.1, 0.2],
    ])
    B_init = np.zeros((4, 2))
    B_trained = np.array([
        [0.5, -0.2],
        [0.1, 0.3],
        [-0.4, 0.2],
        [0.2, 0.1],
    ])
    x = np.array([1.0, 2.0, -1.0, 0.5])
    r, alpha = 2, 4.0
    scale = alpha / r

    y_base = x @ W0.T
    y_step0 = y_base + scale * ((x @ A.T) @ B_init.T)
    y_split = y_base + scale * ((x @ A.T) @ B_trained.T)
    W_merged = W0 + scale * (B_trained @ A)
    y_merged = x @ W_merged.T
    print(f"Step-0 max diff={np.max(np.abs(y_step0 - y_base)):.1e} | Split-vs-merged max diff={np.max(np.abs(y_split - y_merged)):.1e}")

    d_in, d_out, rank = 4096, 4096, 16
    full_p = d_in * d_out
    lora_p = rank * (d_in + d_out)
    print(f"4096x4096 params: full={full_p}, lora(r=16)={lora_p} ({100.0 * lora_p / full_p:.3f}%)")

    # Exact binomial majority-vote rate for single-sample accuracy p=0.65
    p = 0.65
    rates = []
    for k in (1, 3, 5, 9):
        maj = sum(comb(k, j) * (p ** j) * ((1.0 - p) ** (k - j)) for j in range(k // 2 + 1, k + 1))
        rates.append(f"K={k}:{maj:.4f}")
    print("Majority vote (p=0.65):", ", ".join(rates))
  stdin: ""
  output: |
    Step-0 max diff=0.0e+00 | Split-vs-merged max diff=1.1e-16
    4096x4096 params: full=16777216, lora(r=16)=131072 (0.781%)
    Majority vote (p=0.65): K=1:0.6500, K=3:0.7183, K=5:0.7648, K=9:0.8283
  text: Zero-initialized `B_init` keeps step-0 output identical to `W_0` (`0.0e+00` difference), and folding `scale * (B_trained @ A)` into `W_0` is algebraically identical to the split branch, with a residual of `1.1e-16` in this run from floating-point evaluation order. On a frozen `4096 x 4096` base layer (`16,777,216` base parameters), a rank-`16` LoRA adapter adds `131,072` trainable adapter parameters, equal to `0.781%` of the base parameter count. For independent binary reasoning samples with `p = 0.65`, the binomial majority-vote rate is `0.6500` at `K = 1`, `0.7183` at `K = 3`, `0.7648` at `K = 5`, and `0.8283` at `K = 9`, costing `9x` the generated tokens when all nine rollouts have equal length.
```

## Trace

```quarry-trace
caption: Compare parameter-efficient adaptation and test-time compute strategies
columns:
- Strategy
- Memory and compute profile
- Documented tradeoff
rows:
- cells:
  - Full SFT
  - "16 bytes for each of the P parameters: weights, gradients, master weights, and two Adam moments"
  - Full-rank update capacity; highest GPU memory requirement
  text: For a model of 7 billion parameters, 16 bytes each come to 112 GB before activations. [src:rajbhandari-zero] [src:pytorch-adamw]
- cells:
  - LoRA
  - Frozen FP16/BF16 W_0 + optimizer states only for r*(d_in+d_out)
  - Merges into W_0 with zero extra inference matrix multiplications and identical layer shape; update has rank at most r
  text: Multiple task adapters can swap dynamically over one shared base weight copy. [src:lora-2021]
- cells:
  - QLoRA (NF4)
  - Frozen 4-bit NF4 W_0 + double quant + paged AdamW
  - Raw 4-bit base weights use one quarter of FP16 storage before scale metadata; adds BF16 dequantization overhead during training
  text: To merge an adapter back into a quantized checkpoint, the PEFT library first dequantizes the base weights, then adds the adapter, then quantizes the sum again. [src:peft-quantization]
- cells:
  - CoT + voting / search
  - Zero weight changes; K rollouts of inference tokens plus optional verifier compute
  - Spends extra tokens and verifier compute on a choice among samples; with two possible answers and independent samples, a majority vote helps only when p > 0.5 [src:chen-lm-calls]
  text: Snell et al. find that the best way to spend test-time compute depends on the difficulty of the question. [src:test-time-compute-2024]
```

## The trap

Initializing both LoRA matrices `A` and `B` to zeros leaves `dL/dA = (alpha / r) * B^T G = 0` and `dL/dB = (alpha / r) * G A^T = 0` (where `G = dL/dW_eff`), trapping the adapter at zero forever; conversely, initializing both randomly adds a nonzero perturbation to `W_0` at step 0. [src:hayou-lora-init] [src:peft-lora] In test-time majority voting, sampling `K` paths when a model's single-sample accuracy is below `0.5` on a binary decision concentrates votes onto the wrong answer as `K` grows. [src:chen-lm-calls]

## Quick checks

```quarry-quick
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/lora-qlora-and-test-time-reasoning/lora-init-symmetry
  q: In LoRA `W_0 + (alpha / r) * B @ A`, why is `A` initialized randomly while `B` is initialized to zeros?
  a: Zero `B` sets `Delta W = 0` at step 0 so training starts from the exact pretrained function. With `G = dL/dW_eff`, the step-1 gradients are `dL/dA = (alpha / r) * B^T G = 0` and `dL/dB = (alpha / r) * G A^T`, so nonzero random `A` lets `B` receive a gradient on the first backward pass whenever `G A^T != 0`.
  why: If `B` were random too, the adapter would change the model's outputs before any training.
  cite: lora-2021
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/lora-qlora-and-test-time-reasoning/qlora-nf4-dtype
  q: During QLoRA backpropagation, in what numeric precision are frozen base weights stored versus computed?
  a: Frozen base weights are stored in 4-bit NormalFloat (NF4) with double-quantized scales and dequantized on the fly to BF16 for forward and backward matrix multiplications, while only the LoRA adapters have stored gradients and optimizer states.
  why: NF4 saves memory while a layer waits. The multiplications here run in BF16, so the base weights are expanded whenever their own branch runs, forward or backward.
  cite: qlora-2023
- id: transformers-and-llms/post-training-sft-rlhf-and-dpo/lora-qlora-and-test-time-reasoning/test-time-majority-limit
  q: Under what condition can verifier-ranked search over `K` samples select a valid answer when unweighted majority voting fails?
  a: When at least one valid reasoning path is present among the `K` samples in a minority (less frequent than a wrong mode) and the verifier ranks that valid path highest, whereas majority voting always picks the most frequent answer.
  why: If 3 of 10 samples are right and 5 share one wrong answer, the vote returns the wrong answer, while a verifier that scores a right sample highest returns that sample.
  cite: test-time-compute-2024
```
