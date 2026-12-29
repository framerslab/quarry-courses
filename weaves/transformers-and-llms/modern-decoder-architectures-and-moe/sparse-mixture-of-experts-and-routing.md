---
id: "330db25a-cc88-5c67-aee3-8274e82346e7"
slug: sparse-mixture-of-experts-and-routing
title: Sparse Mixture of Experts and routing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/modern-decoder-architectures-and-moe/sparse-mixture-of-experts-and-routing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: shazeer-moe
    publisher: ICLR / arXiv
    title: 'Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer'
    url: https://arxiv.org/abs/1701.06538
    accessed: "2026-12-10"
    license: All rights reserved
  - id: fedus-switch
    publisher: JMLR / arXiv
    title: 'Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity'
    url: https://arxiv.org/abs/2101.03961
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch'
    url: https://cs336.stanford.edu/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: hf-docs
    publisher: Hugging Face
    title: 'Transformers Documentation: Mixture of Experts Models'
    url: https://huggingface.co/docs/transformers/index
    accessed: "2026-12-10"
    license: Apache-2.0
---

# Sparse Mixture of Experts and routing

## In plain words

In a dense transformer, every token activates every FFN weight, coupling total parameter capacity `N_total` rigidly to per-token compute FLOPs `N_active`. A **Sparse Mixture of Experts (MoE)** layer replaces the dense FFN with `E` independent expert FFNs `FFN_1, ..., FFN_E` plus a lightweight linear **router** `W_r` of shape `(d_model, E)`. For each token vector `x`, the router computes probabilities `p = softmax(x W_r)`, selects the `k` highest-scoring experts `TopK(p)` (typically `k = 1` or `k = 2`), normalizes their `k` gating weights `g_i`, and computes `y = sum_(i in TopK) g_i * FFN_i(x)`. [src:shazeer-moe] [src:fedus-switch]

Because only `k` out of `E` experts execute per token, an MoE layer holds `E` times as many FFN parameters in memory while performing roughly `k / E` of the FFN FLOPs of an equivalent-parameter dense model (for instance, 8 experts with `k = 2` activates 25% of FFN weights per token). Many recent architectures also include one or more always-active **shared experts** paired with fine-grained routed experts so common features need not be duplicated across routed FFNs. [src:cs336] [src:hf-docs]

Unconstrained learned routing exhibits **routing collapse**: a few experts receive slightly higher initial scores, get updated more frequently, and attract nearly all tokens while remaining experts sit idle. When experts are placed across separate GPUs (expert parallelism), routing collapse concentrates tokens onto the few devices hosting those hot experts, causing load imbalance that leaves other devices underutilized. Training therefore adds a differentiable **auxiliary load-balancing loss** `L_aux = alpha * E * sum_i (f_i * P_i)`, where in the Switch-style top-1 formulation `f_i` is the fraction of batch tokens whose top-1 selected expert is `i` (divided by total batch tokens `T`; top-`k` variants alternatively count all selected assignments normalized by `k * T` or `T`) and `P_i` is the average router probability assigned to expert `i` over the `T` tokens. Under uniform routing (`f_i = P_i = 1 / E`), `E * sum(f_i * P_i)` evaluates to `1.0` (the minimum among matched distributions where `f = P`), whereas collapsed routing onto one expert (`f_0 = 1, P_0 -> 1`) raises `E * sum(f_i * P_i)` toward `E`. In fixed-buffer distributed training, each expert also enforces a **capacity factor** `C`: buffer size `ceil(C * (T * k) / E)` caps tokens per expert, dropping overflow tokens directly to the residual connection. [src:fedus-switch] [src:cs336]

## Picture

```quarry-visual
caption: The router scores all E experts per token, dispatches each token to its top-k experts, and sums their gated outputs back into the residual stream. [src:fedus-switch]
alt: Flowchart showing Token x entering Router softmax(x W_r) which selects Top-k experts among Expert 1, Expert 2, up to Expert E, then multiplies selected expert outputs by normalized gates g_i and sums them into the output y.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        X[Token x] --> R[Router softmax x W_r]
        R --> TK[Top-k gate select]
        TK --> E1[Expert 1 FFN]
        TK --> E2[Expert 2 FFN]
        TK --> EN[Expert E FFN]
        E1 --> SUM[Weighted sum g_i * FFN_i]
        E2 --> SUM
        EN --> SUM
        SUM --> Y[Add to residual]
    title: Top-k Sparse Mixture-of-Experts layer
  alt: Flowchart showing Token x entering Router softmax(x W_r) which selects Top-k experts among Expert 1, Expert 2, up to Expert E, then multiplies selected expert outputs by normalized gates g_i and sums them into the output y.
```

![Flowchart showing Token x entering Router softmax(x W_r) which selects Top-k experts among Expert 1, Expert 2, up to Expert E, then multiplies selected expert outputs by normalized gates g_i and sums them into the output y.](./assets/diagrams/sparse-mixture-of-experts-and-routing-picture-1.svg)

## Why it works

Every expert lives in device VRAM even when inactive, creating a direct hardware tradeoff: MoE reduces FLOPs per token relative to total parameter count while requiring enough aggregate VRAM (often via Expert Parallelism across GPUs and all-to-all token communication) to hold all `E` experts simultaneously. [src:fedus-switch] [src:cs336]

## The rule

Track `N_total` (which estimates weight storage alongside precision, placement, and runtime buffers) and `N_active` (which helps estimate per-token FFN compute alongside routing and attention) separately by measuring VRAM and FLOPs independently, log per-expert dispatch fractions `f_i` and dropped-token rates every step, and pair top-`k` routing with load-balancing regularization (`L_aux` or bias-update balancing). [src:fedus-switch] [src:cs336]

## How to do it

1. Compute router logits `z = X @ W_r` of shape `(T, E)` in FP32 so router softmax accumulates in 23-bit FP32 mantissas rather than 7-bit BF16 mantissas. [src:fedus-switch]
2. Apply softmax over experts, select the top-`k` indices per token, and renormalize the `k` selected weights so they sum to `1.0`. [src:hf-docs]
3. Dispatch each token to its selected experts (respecting expert buffer capacity `ceil(C * T * k / E)` if fixed-shape tensors are used) and compute the gated sum of expert FFN outputs. [src:fedus-switch]
4. Compute batch dispatch fraction `f_i` (in the Switch-style top-1 formulation, the count of tokens with `argmax(p) == i` divided by batch size `T`, a non-differentiable indicator average; or across all top-`k` assignments normalized by `k * T`) and mean router probability `P_i` over the `T` tokens (differentiable), then add `L_aux = alpha * E * sum(f_i * P_i)` to the main cross-entropy loss. [src:fedus-switch]
5. Monitor expert utilization histograms and router z-loss (`mean(log(sum(exp(z)))^2)`) to detect logit explosion or collapse early in training. [src:cs336]

## Worked example

```quarry-example
- id: transformers-and-llms/modern-decoder-architectures-and-moe/sparse-mixture-of-experts-and-routing/moe-top2-router-and-aux-loss
  title: Trace top-2 MoE gating weights and compare balanced vs collapsed auxiliary loss
  code: |
    import numpy as np

    def softmax(z):
        s = z - np.max(z, axis=-1, keepdims=True)
        e = np.exp(s)
        return e / np.sum(e, axis=-1, keepdims=True)

    def aux_loss(probs, top1_idx, n_experts, alpha=0.01):
        f = np.array([np.mean(top1_idx == i) for i in range(n_experts)])
        P = np.mean(probs, axis=0)
        return float(alpha * n_experts * np.sum(f * P)), f, P

    E, k = 4, 2
    logits = np.array([
        2.0, 0.5, 1.2, -0.3,
        -0.2, 2.1, 0.4, 1.1,
        0.3, -0.4, 2.2, 1.0,
        1.0, 0.2, -0.5, 2.3,
    ]).reshape(4, 4)
    probs = softmax(logits)

    top_k_idx = np.argsort(-probs, axis=-1)[:, :k]
    top_k_raw = np.take_along_axis(probs, top_k_idx, axis=-1)
    top_k_gates = top_k_raw / np.sum(top_k_raw, axis=-1, keepdims=True)

    loss_bal, f_bal, P_bal = aux_loss(probs, top_k_idx[:, 0], E)
    collapsed = np.tile(np.array([0.94, 0.02, 0.02, 0.02]), (4, 1))
    loss_col, f_col, P_col = aux_loss(collapsed, np.zeros(4, dtype=int), E)

    print("Token 0 top-2 experts:", top_k_idx[0].tolist(), "gates:", np.round(top_k_gates[0], 4).tolist())
    print(f"Balanced routing : f={np.round(f_bal, 3).tolist()}, L_aux={loss_bal:.5f}")
    print(f"Collapsed routing: f={np.round(f_col, 3).tolist()}, L_aux={loss_col:.5f}")
  stdin: ""
  output: |
    Token 0 top-2 experts: [0, 2] gates: [0.69, 0.31]
    Balanced routing : f=[0.25, 0.25, 0.25, 0.25], L_aux=0.01000
    Collapsed routing: f=[1.0, 0.0, 0.0, 0.0], L_aux=0.03760
  text: Token 0 selects experts `[0, 2]` with renormalized top-2 weights `[0.69, 0.31]` (rounded to two decimals). Using the Switch-style top-1 `argmax` auxiliary loss formulation (`f_i` counting first-choice assignments divided by `T = 4`, paired with mean router probability `P_i`; counting all eight top-2 selections instead would give `[0.25, 0.125, 0.25, 0.375]`), uniform top-1 assignment (`f = [0.25, 0.25, 0.25, 0.25]`) gives `L_aux = 0.01000`, whereas collapsing all four top-1 assignments onto expert 0 (`f = [1.0, 0.0, 0.0, 0.0]`) raises `L_aux` to `0.03760` (`3.76` times the balanced loss, rounded to four decimals). [src:fedus-switch] [src:cs336]
```

## Trace

```quarry-trace
caption: Audit key MoE design levers and their exact system tradeoffs [src:fedus-switch] [src:cs336]
columns:
- Parameter
- Role
- Observed tradeoff
rows:
- cells:
  - Active experts k
  - Experts selected per token (executed count can be lower when capacity limits drop assignments)
  - Executing more expert assignments increases FFN FLOPs for equal-size experts, while all-to-all traffic depends on how many assignments cross devices and how dispatch is implemented
  text: Common configurations select `k = 1` (Switch) or `k = 2` (Mixtral) or fine-grained `k = 6..8` of `64+` small experts. [src:fedus-switch]
- cells:
  - Aux loss weight alpha
  - Scales L_aux penalty
  - Too small permits collapse; too large competes with language-modeling loss
  text: Typical values sit near `alpha = 0.01` to `0.02` in Switch-style loss formulations. [src:fedus-switch]
- cells:
  - Capacity factor C
  - Scales the nominal token assignments per expert `(T * k / E)` to set the fixed per-expert buffer size
  - A low capacity factor can drop expert assignments exceeding an expert's buffer (under top-k > 1 routing a token can still use its other selected experts; under top-1 routing expert computation is skipped); a higher capacity factor enlarges buffers and can increase padded memory and compute
  text: Dropless kernels (MegaBlocks) execute variable-length expert assignments with block-sparse matmuls rather than fixed-capacity token buffers. [src:cs336]
```

## The trap

Evaluating an MoE model's memory requirement using only `N_active` instead of `N_total` leads to out-of-memory failures at deployment, because all `E` experts must remain resident in VRAM even when a single request activates only `k` experts per token. [src:cs336] [src:hf-docs]

## Quick checks

```quarry-quick
- id: transformers-and-llms/modern-decoder-architectures-and-moe/sparse-mixture-of-experts-and-routing/aux-loss-minimum
  q: With `E = 8` experts and `alpha = 0.01`, what is the value of `L_aux = alpha * E * sum(f_i * P_i)` under perfectly uniform routing (`f_i = P_i = 1/8`) versus complete collapse onto expert 0 (`f_0 = 1, P_0 = 1`)?
  a: '`0.01` under uniform routing (`0.01 * 8 * 8 * (1/64) = 0.01`) versus `0.08` under complete collapse (`0.01 * 8 * 1 * 1 = 0.08`).'
  why: The normalized factor `E * sum(f_i * P_i)` evaluates to `1` under uniform routing (`f_i = P_i = 1 / E`) and rises to `E` under complete collapse onto one expert (`f_0 = P_0 = 1`).
  cite: fedus-switch
- id: transformers-and-llms/modern-decoder-architectures-and-moe/sparse-mixture-of-experts-and-routing/moe-differentiability
  q: In `L_aux = alpha * E * sum(f_i * P_i)`, `f_i` comes from discrete `argmax` counts and has zero gradient. When dispatch fractions `f_i` are nonuniform, how does `L_aux` still provide a gradient to router weights `W_r`?
  a: 'Through the continuous average router probability `P_i`: in `L_aux = alpha * E * sum(f_i * P_i)`, each constant dispatch fraction `f_i` acts as the coefficient multiplying `dP_i / dW_r` in the gradient contribution `alpha * E * f_i * dP_i / dW_r`.'
  why: When `f_i` is nonuniform, experts with higher `f_i` receive larger downward gradient pressure on `P_i`, pushing router logits toward under-utilized experts (when `f_i = 1/E` is uniform across all experts, `sum(f_i * P_i) = 1/E` is constant and the gradient through `P_i` is zero).
  cite: fedus-switch
- id: transformers-and-llms/modern-decoder-architectures-and-moe/sparse-mixture-of-experts-and-routing/moe-capacity-buffer
  q: A batch holds `T = 1024` tokens routed with `k = 2` across `E = 8` experts using capacity factor `C = 1.25`. How many token slots does each expert buffer allocate?
  a: '`ceil(1.25 * (1024 * 2) / 8) = 320` token slots per expert.'
  why: Uniform expected load is `(T * k) / E = 256` tokens per expert; multiplying by `C = 1.25` adds 25% slack.
  cite: cs336
```
