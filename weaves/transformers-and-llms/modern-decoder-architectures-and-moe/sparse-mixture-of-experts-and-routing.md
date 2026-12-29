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
    url: https://arxiv.org/pdf/1701.06538
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "4 Balancing Expert Utilization"
  - id: fedus-switch
    publisher: JMLR / arXiv
    title: 'Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity'
    url: https://arxiv.org/pdf/2101.03961
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "2 Switch Transformer"
  - id: zoph-st-moe
    publisher: arXiv
    title: 'ST-MoE: Designing Stable and Transferable Sparse Expert Models'
    url: https://arxiv.org/pdf/2202.08906
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: megablocks
    publisher: arXiv
    title: 'MegaBlocks: Efficient Sparse Training with Mixture-of-Experts'
    url: https://arxiv.org/pdf/2211.15841
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: deepseek-v3
    publisher: arXiv
    title: DeepSeek-V3 Technical Report
    url: https://arxiv.org/pdf/2412.19437
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2.1.2 DeepSeekMoE with Auxiliary-Loss-Free Load Balancing"
  - id: d2l-moe
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.7: Mixture of Experts (MoE)'
    url: https://d2l.ai/chapter_transformers/moe.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Sparse Mixture of Experts and routing

## In plain words

In a dense transformer, every token activates every FFN weight, so the total parameter count `N_total` equals the active count `N_active`, which sets the FFN compute per token. A **Sparse Mixture of Experts (MoE)** layer replaces the dense FFN with `E` independent expert FFNs `FFN_1, ..., FFN_E` plus a lightweight linear **router** `W_r` of shape `(d_model, E)`. [src:d2l-moe] For each token vector `x`, the router computes probabilities `p = softmax(x W_r)`, selects the `k` highest-scoring experts `TopK(p)` (`k = 1` in Switch Transformer, `k = 2` in Mixtral), often renormalizes their gating weights `g_i` when `k > 1`, and computes `y = sum_(i in TopK) g_i * FFN_i(x)`. [src:d2l-moe] [src:fedus-switch]

Because only `k` out of `E` experts execute per token, an MoE layer of equal-size experts holds the parameters of `E` experts plus a small router in memory, while performing roughly `k / E` of the FFN FLOPs of a dense model with the same total FFN parameter count (for instance, 8 experts with `k = 2` activates 25% of FFN weights per token). Many recent architectures also include one or more always-active **shared experts** paired with fine-grained routed experts so common features need not be duplicated across routed FFNs. [src:d2l-moe]

Unconstrained learned routing exhibits **routing collapse**: a few experts receive slightly higher initial scores, get updated more frequently, and attract nearly all tokens while remaining experts sit idle. [src:shazeer-moe] [src:d2l-moe] When experts are placed across separate GPUs (expert parallelism), routing collapse concentrates tokens onto the few devices hosting those hot experts, causing load imbalance that leaves other devices underutilized. [src:deepseek-v3] [src:zoph-st-moe] Training therefore adds a differentiable **auxiliary load-balancing loss** `L_aux = alpha * E * sum_i (f_i * P_i)`, where in the Switch-style top-1 formulation `f_i` is the fraction of batch tokens whose top-1 selected expert is `i` (divided by total batch tokens `T`; top-`k` variants alternatively count all selected assignments normalized by `k * T`) and `P_i` is the average router probability assigned to expert `i` over the `T` tokens. Under uniform routing (`f_i = P_i = 1 / E`), `E * sum(f_i * P_i)` evaluates to `1.0` (the minimum among matched distributions where `f = P`), whereas collapsed routing onto one expert (`f_0 = 1, P_0 -> 1`) raises `E * sum(f_i * P_i)` toward `E`. In fixed-buffer distributed training, each expert also enforces a **capacity factor** `C`: buffer size `ceil(C * (T * k) / E)` caps the token assignments per expert and drops the overflowing ones. A token whose every assignment is dropped gets no routed expert output; the residual connection and any shared experts carry it on. [src:fedus-switch] [src:d2l-moe]

## Picture

```quarry-visual
caption: The router scores all E experts per token and selects the top k. Those with room in their buffers process the token, and their gated outputs are summed back into the residual stream. [src:fedus-switch]
alt: Flowchart showing Token x entering Router softmax(x W_r) which selects Top-k experts among Expert 1, Expert 2, up to Expert E, then multiplies selected expert outputs by their gates g_i and sums them into the output y.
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
  alt: Flowchart showing Token x entering Router softmax(x W_r) which selects Top-k experts among Expert 1, Expert 2, up to Expert E, then multiplies selected expert outputs by their gates g_i and sums them into the output y.
```

![Flowchart showing Token x entering Router softmax(x W_r) which selects Top-k experts among Expert 1, Expert 2, up to Expert E, then multiplies selected expert outputs by their gates g_i and sums them into the output y.](./assets/diagrams/sparse-mixture-of-experts-and-routing-picture-1.svg)

## Why it works

Every expert has to be stored even when it is inactive, which creates a direct hardware tradeoff. MoE reduces FLOPs per token relative to total parameter count, but unless a deployment offloads experts to host memory and loads them on demand, it needs enough aggregate VRAM to hold all `E` experts at once (often via Expert Parallelism across GPUs and all-to-all token communication). [src:d2l-moe] [src:deepseek-v3]

## The rule

Count `N_total` (for weight storage, alongside precision, placement, and runtime buffers) and `N_active` (for per-token FFN compute, alongside routing and attention) separately from the architecture, check them against measured VRAM and FLOPs, log per-expert dispatch fractions `f_i` and dropped-token rates every step, and pair top-`k` routing with load-balancing regularization (`L_aux` or bias-update balancing). [src:d2l-moe] [src:deepseek-v3]

## How to do it

1. Compute the router logits `z = X @ W_r` of shape `(T, E)` and their softmax in FP32, so the probabilities accumulate with FP32's 23 fraction bits rather than BF16's 7. [src:fedus-switch] [src:zoph-st-moe]
2. From these probabilities, select the top-`k` experts per token, and, when `k > 1`, renormalize the `k` selected weights so they sum to `1.0`; at `k = 1` keep the raw probability, or the router gets no gradient from the task loss. [src:d2l-moe]
3. Dispatch each token to its selected experts (respecting expert buffer capacity `ceil(C * T * k / E)` if fixed-shape tensors are used) and compute the gated sum of expert FFN outputs. [src:d2l-moe]
4. Compute batch dispatch fraction `f_i` (in the Switch-style top-1 formulation, the count of tokens with `argmax(p) == i` divided by batch size `T`, a non-differentiable indicator average; or across all top-`k` assignments normalized by `k * T`) and mean router probability `P_i` over the `T` tokens (differentiable), then add `L_aux = alpha * E * sum(f_i * P_i)` to the main cross-entropy loss. [src:fedus-switch] [src:d2l-moe]
5. Monitor expert utilization histograms and router z-loss (`mean(log(sum(exp(z)))^2)`) to detect logit explosion or collapse early in training. [src:zoph-st-moe] [src:deepseek-v3]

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
  text: Token 0 selects experts `[0, 2]` with renormalized top-2 weights `[0.69, 0.31]`. Using the Switch-style top-1 `argmax` auxiliary loss formulation (`f_i` counting first-choice assignments divided by `T = 4`, paired with mean router probability `P_i`; counting all eight top-2 selections instead would give `[0.25, 0.125, 0.25, 0.375]`), uniform top-1 assignment (`f = [0.25, 0.25, 0.25, 0.25]`) gives `L_aux = 0.01000`, whereas collapsing all four top-1 assignments onto expert 0 (`f = [1.0, 0.0, 0.0, 0.0]`) raises `L_aux` to `0.03760` (`3.76` times the balanced loss).
```

## Trace

```quarry-trace
caption: Audit key MoE design levers and their exact system tradeoffs
columns:
- Parameter
- Role
- Observed tradeoff
rows:
- cells:
  - Active experts k
  - Experts selected per token (executed count can be lower when capacity limits drop assignments)
  - Executing more expert assignments increases FFN FLOPs for equal-size experts, while all-to-all traffic depends on how many assignments cross devices and how dispatch is implemented
  text: Common configurations select `k = 1` (Switch) or `k = 2` (Mixtral) or fine-grained `k = 4..8` of `128..256` small experts. [src:fedus-switch] [src:d2l-moe]
- cells:
  - Aux loss weight alpha
  - Scales L_aux penalty
  - Too small permits collapse; too large competes with language-modeling loss
  text: Switch Transformer settled on `alpha = 0.01` after trying powers of ten from `0.1` down to `0.00001`. [src:fedus-switch]
- cells:
  - Capacity factor C
  - Scales the nominal token assignments per expert `(T * k / E)` to set the fixed per-expert buffer size
  - A low capacity factor can drop expert assignments exceeding an expert's buffer (under top-k > 1 routing a token can still use its other selected experts; under top-1 routing it gets no routed expert output); a higher capacity factor enlarges buffers and can increase padded memory and compute
  text: Dropless kernels (MegaBlocks) execute variable-length expert assignments with block-sparse matmuls rather than fixed-capacity token buffers. [src:megablocks]
```

## The trap

Sizing the memory of an MoE model by `N_active` instead of `N_total` understates what it needs at deployment, because without offloading all `E` experts stay in VRAM even when a single request activates only `k` experts per token. [src:d2l-moe]

## Quick checks

```quarry-quick
- id: transformers-and-llms/modern-decoder-architectures-and-moe/sparse-mixture-of-experts-and-routing/aux-loss-minimum
  q: With `E = 8` experts and `alpha = 0.01`, what is the value of `L_aux = alpha * E * sum(f_i * P_i)` under perfectly uniform routing (`f_i = P_i = 1/8`) versus complete collapse onto expert 0 (`f_0 = 1, P_0 = 1`)?
  a: '`0.01` under uniform routing (`0.01 * 8 * 8 * (1/64) = 0.01`) versus `0.08` under complete collapse (`0.01 * 8 * 1 * 1 = 0.08`).'
  why: Under uniform routing each product `f_i * P_i` is `1 / E^2` and the `E` of them add up to `1 / E`, so the factor `E` makes the balanced value `1` for any number of experts.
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
  cite: d2l-moe
```
