---
id: af8f5972-cd45-512c-ac08-ab04f13f110e
slug: compute-optimal-chinchilla-scaling-laws
title: Compute-optimal Chinchilla scaling laws
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/compute-optimal-chinchilla-scaling-laws
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: kaplan-scaling
    publisher: OpenAI / arXiv
    title: Scaling Laws for Neural Language Models
    url: https://arxiv.org/pdf/2001.08361
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: hoffmann-chinchilla
    publisher: NeurIPS / arXiv
    title: Training Compute-Optimal Large Language Models
    url: https://arxiv.org/pdf/2203.15556
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3 Estimating the optimal parameter/training tokens allocation"
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.6: Scaling Laws'
    url: https://d2l.ai/chapter_transformers/scaling-laws.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-memory
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 13.4: Memory and Precision'
    url: https://d2l.ai/chapter_computational-performance/memory-precision.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "13.4.3 Activation Checkpointing"
  - id: sardana-inference
    publisher: ICML / arXiv
    title: 'Beyond Chinchilla-Optimal: Accounting for Inference in Language Model Scaling Laws'
    url: https://arxiv.org/pdf/2401.00448
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2 Computational Optimality"
---

# Compute-optimal Chinchilla scaling laws

## In plain words

For a dense decoder-only transformer with `N` non-embedding parameters trained on `D` tokens (when sequence length `T` is modest relative to `d_model`), each matrix-multiply parameter participates in 1 multiply-add (`2` FLOPs) during the forward pass and 2 multiply-adds (`4` FLOPs: one for activation gradients and one for weight gradients) during backpropagation. Baseline training compute therefore approximates `C ~= 6 * N * D` floating-point operations. [src:d2l] [src:kaplan-scaling] Under activation checkpointing, intermediate activations are discarded during the forward pass and recomputed during backpropagation, trading stored activation tensor memory for additional forward recomputation FLOPs (roughly `+2 * N * D` for a full recomputed forward pass, or less under selective checkpointing). [src:d2l-memory]

Across orders of magnitude in scale, final pretraining cross-entropy loss follows an empirical parametric **scaling law** decomposing into irreducible language entropy `E` plus finite-parameter and finite-data power-law terms: `L(N, D) = E + A / N^alpha + B / D^beta`. [src:hoffmann-chinchilla] [src:d2l] Finding the stationary minimum of `L(N, D)` subject to `C = 6 * N * D` yields power-law **compute-optimal allocations** `N*(C) proportional to C^a` and `D*(C) proportional to C^b`, where `a = beta / (alpha + beta)` and `b = alpha / (alpha + beta)`. [src:hoffmann-chinchilla] [src:d2l]

Kaplan et al. (2020) held learning-rate schedules fixed across runs and estimated `a ~= 0.73, b ~= 0.27`, allocating most additional compute to parameter count `N`. [src:kaplan-scaling] [src:d2l] Hoffmann et al. (2022, Chinchilla) matched cosine decay schedules to each run's exact token horizon and measured nearly equal scaling exponents (`a ~= 0.50, b ~= 0.50`), so doubling training compute scales both `N` and `D` by `sqrt(2)` (approximately `20` training tokens per parameter across their iso-FLOP curves, such as 70B parameters on 1.4T tokens). [src:hoffmann-chinchilla] [src:d2l] In deployments with large inference workloads `D_infer`, teams often **overtrain** smaller models beyond the fixed-budget training optimum (to hundreds or thousands of tokens per parameter), trading higher one-time pretraining compute (`6 * N * D_train`) against a smaller deployed parameter count `N` whose dense per-token forward compute approximates `2 * N` FLOPs. [src:d2l] [src:sardana-inference]

## Picture

```quarry-visual
caption: 'Flowchart comparing three allocations at fixed training compute `C = 6 * N * D`: the Chinchilla frontier (`N` and `D` scaling as `C^0.5`) minimizes training loss at budget `C`, whereas an undertrained larger model or an overtrained smaller model yields higher loss at fixed `C` (with the smaller model costing about `2 * N` dense forward FLOPs per token at inference). [src:hoffmann-chinchilla] [src:d2l]'
alt: 'Left-to-right flowchart comparing three allocations at fixed compute C = 6 N D: Undertrained (large N, small D) leads to Higher loss at budget C; Chinchilla Frontier (N and D scaling as C^0.5) leads to Min loss at fixed C = 6 N D; and Overtrained (smaller N, larger D) leads to Higher loss at C with about 2N inference FLOPs per token.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        C[Compute Budget C = 6 N D] --> U[Undertrained: Large N, Small D]
        C --> OPT[Chinchilla Frontier: N and D ~ C^0.5]
        C --> OV[Overtrained: Smaller N, Larger D]
        U --> R1[Higher loss at budget C]
        OPT --> R2[Min loss at fixed C = 6 N D]
        OV --> R3["Higher loss at C; ~2N infer FLOPs/token"]
    title: Training compute allocation vs inference cost
  alt: 'Left-to-right flowchart comparing three allocations at fixed compute C = 6 N D: Undertrained (large N, small D) leads to Higher loss at budget C; Chinchilla Frontier (N and D scaling as C^0.5) leads to Min loss at fixed C = 6 N D; and Overtrained (smaller N, larger D) leads to Higher loss at C with about 2N inference FLOPs per token.'
```

![Left-to-right flowchart comparing three allocations at fixed compute C = 6 N D: Undertrained (large N, small D) leads to Higher loss at budget C; Chinchilla Frontier (N and D scaling as C^0.5) leads to Min loss at fixed C = 6 N D; and Overtrained (smaller N, larger D) leads to Higher loss at C with about 2N inference FLOPs per token.](./assets/diagrams/compute-optimal-chinchilla-scaling-laws-picture-1.svg)

## Why it works

Training a state-of-the-art model can cost millions of dollars. [src:sardana-inference] Fitting empirical iso-FLOP curves on smaller proxy runs (`6e18` to `3e21` FLOPs in Hoffmann et al.) with horizon-matched schedules yields parametric loss models `L(N, D)` that enter both fixed-budget allocation (`C ~= 6 * N * D`) and combined training-plus-inference FLOP accounting (`6 * N * D_train + 2 * N * D_infer`). [src:hoffmann-chinchilla] [src:sardana-inference]

## The rule

Estimate baseline dense pretraining FLOPs as `C ~= 6 * N * D` [src:d2l] and add the FLOPs actually recomputed when activation checkpointing is enabled (roughly `+2 * N * D` for a full extra forward pass, and less under selective checkpointing), [src:d2l-memory] match each pilot run's learning-rate decay horizon to its exact token budget `D`, [src:hoffmann-chinchilla] and include an explicit inference workload `D_infer` in `6 * N * D_train + 2 * N * D_infer` when optimizing combined lifecycle compute rather than fixed-budget training loss alone. [src:sardana-inference]

## How to do it

1. Count non-embedding parameters `N` across attention and FFN layers and compute training FLOP budget `C = 6 * N * D`. [src:kaplan-scaling] [src:d2l]
2. Run small iso-FLOP sweeps across several distinct compute budgets `C_1 < C_2 < ...`, holding `C` fixed across enough `(N, D)` pairs per budget to show a clear minimum and setting each run's cosine decay length equal to its own `D`. [src:hoffmann-chinchilla]
3. Fit `L(N, D) = E + A / N^alpha + B / D^beta` (or fit parabolic minima per iso-FLOP curve) to estimate exponents `a` and `b`. [src:hoffmann-chinchilla]
4. When using the full parametric fit `(A, B, alpha, beta)`, compute `N* = G * (C / 6)^a` and `D* = (1 / G) * (C / 6)^b` with `G = (alpha * A / (beta * B))^(1 / (alpha + beta))`; when fitting iso-FLOP curve minima directly, extrapolate the fitted power laws `N*(C) = c_N * C^a` and `D*(C) = c_D * C^b`. [src:hoffmann-chinchilla]
5. When an inference workload `D_infer` is specified, evaluate combined lifecycle compute `6 * N * D_train + 2 * N * D_infer` across `(N, D_train)` pairs reaching the target loss to select `D_train / N`. [src:sardana-inference]

## Worked example

```quarry-example
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/compute-optimal-chinchilla-scaling-laws/chinchilla-isoflop-lagrange
  title: Compute the Chinchilla parametric loss minimum and sweep iso-FLOP D/N ratios in NumPy
  code: |
    import numpy as np

    E, A, B, alpha, beta = 1.69, 406.4, 410.7, 0.34, 0.28
    C = 1.0e21  # total training FLOPs

    def chinchilla_loss(N, D):
        return E + A / (N ** alpha) + B / (D ** beta)

    G = (alpha * A / (beta * B)) ** (1.0 / (alpha + beta))
    a = beta / (alpha + beta)
    b = alpha / (alpha + beta)
    N_star = G * ((C / 6.0) ** a)
    D_star = (1.0 / G) * ((C / 6.0) ** b)
    L_star = chinchilla_loss(N_star, D_star)

    print(f"Budget C = {C:.1e} FLOPs (C = 6*N*D)")
    print(f"Closed-form minimum: N*={N_star/1e9:.2f}B, D*={D_star/1e9:.1f}B (D*/N*={D_star/N_star:.1f}), L={L_star:.4f}")
    for r in [5, 20, 50, 150]:
        N = np.sqrt(C / (6.0 * r))
        D = r * N
        L = chinchilla_loss(N, D)
        print(f"  D/N={r:3d}: N={N/1e9:5.2f}B, D={D/1e9:6.1f}B tokens, L={L:.4f}")
  stdin: ""
  output: |
    Budget C = 1.0e+21 FLOPs (C = 6*N*D)
    Closed-form minimum: N*=1.82B, D*=91.4B (D*/N*=50.1), L=2.3289
      D/N=  5: N= 5.77B, D=  28.9B tokens, L=2.3688
      D/N= 20: N= 2.89B, D=  57.7B tokens, L=2.3352
      D/N= 50: N= 1.83B, D=  91.3B tokens, L=2.3289
      D/N=150: N= 1.05B, D= 158.1B tokens, L=2.3382
  text: Using Hoffmann et al.'s rounded table coefficients (`E=1.69, A=406.4, B=410.7, alpha=0.34, beta=0.28`) [src:hoffmann-chinchilla] at fixed training budget `C = 1.0e21` FLOPs, the Lagrange-multiplier minimum sits at `N* = 1.82B`, `D* = 91.4B` (`D*/N* = 50.1`, `L = 2.3289`). Along the same iso-FLOP sweep, `D/N = 5` gives `L = 2.3688`, `D/N = 20` gives `L = 2.3352`, `D/N = 50` gives `L = 2.3289`, and `D/N = 150` (`N = 1.05B`, `D = 158.1B`) gives `L = 2.3382` (`+0.0093` nats above `L*` at `0.58x` the parameter count of `N*`). These rounded coefficients put the minimum near 50 tokens per parameter rather than the 20 read off the iso-FLOP curves, but the loss is almost flat between the two.
```

## Trace

```quarry-trace
caption: Compare scaling-law regimes across training tokens per parameter
columns:
- Regime
- Typical D / N ratio
- Primary optimization target
rows:
- cells:
  - Kaplan (2020) regime
  - D / N well below 20
  - Early fixed-schedule scaling heavily favoring parameter count N
  text: Losses read off before the learning rate has decayed make training on fewer tokens look worse than it is. With each schedule matched to its own token count, Hoffmann et al. found nearly equal exponents instead of Kaplan et al.'s `0.73` for `N`. [src:hoffmann-chinchilla] [src:d2l]
- cells:
  - Chinchilla (2022) frontier
  - D / N ~= 20 (iso-FLOP empirical curves)
  - Minimum validation loss at a fixed training FLOP budget C ~= 6*N*D
  text: With both exponents at `0.5`, four times the compute doubles both `N` and `D`, so their ratio stays the same. [src:hoffmann-chinchilla] [src:d2l]
- cells:
  - Inference-aware overtraining
  - D / N from 150 to 2,000 and more
  - Smaller parameter count N and ~2N forward FLOPs/token for a target loss
  text: At `D / N = 1,000`, inference has cost as many FLOPs as training (`6 * N * D`) once `3,000 * N` tokens are served at `2 * N` each. [src:sardana-inference]
```

## The trap

Truncating a long cosine learning-rate schedule early when comparing runs of different token counts `D` keeps the learning rate artificially high at the end of shorter runs, biasing iso-FLOP fits away from the true loss minimum. [src:hoffmann-chinchilla] [src:d2l] Extrapolating `C ~= 6 * N * D` blindly to ultra-long contexts (`T >> d_model`) also undercounts the quadratic `O(L * T^2 * d_model)` attention FLOPs. [src:kaplan-scaling] [src:d2l]

## Quick checks

```quarry-quick
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/compute-optimal-chinchilla-scaling-laws/six-nd-flop-accounting
  q: In the dense training approximation `C ~= 6 * N * D`, where do the factors of `2` and `4` come from?
  a: Each dense multiply-add weight uses `2` FLOPs in the forward pass (`2 * N * D`) and `4` FLOPs in the backward pass (`2` for activation gradients plus `2` for weight gradients, `4 * N * D`), summing to `6 * N * D`.
  why: 'Backpropagation through `Y = X W` requires two matrix multiplications of the same size as the forward pass: `dX = dY W^T` and `dW = X^T dY`.'
  cite: kaplan-scaling
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/compute-optimal-chinchilla-scaling-laws/chinchilla-100x-compute
  q: Under Chinchilla's equal-exponent rule (`a = 0.5, b = 0.5`), if your training compute budget `C` increases by `100x`, by what factor do compute-optimal `N*` and `D*` each scale?
  a: Each scales by `sqrt(100) = 10x`, giving `C_new = 6 * (10 N) * (10 D) = 100 C`.
  why: The two exponents add up to 1 because compute is proportional to `N * D`, so equal exponents must each be `0.5`.
  cite: hoffmann-chinchilla
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/compute-optimal-chinchilla-scaling-laws/overtraining-rationale
  q: Why do some open-weight 7B to 8B models train on 10T to 15T tokens (`D / N > 1,000`) instead of stopping at the Chinchilla ~160B token mark?
  a: Chinchilla minimizes validation loss at a fixed training compute budget `C ~= 6 * N * D`. Training a fixed 7B to 8B model on additional tokens (`D / N > 1,000`) expends extra one-time pretraining compute to reduce loss while holding its deployed parameter footprint fixed and keeping dense serving compute near `2 * N` FLOPs per token.
  why: Under the dense approximation, serving compute per generated token scales with parameter count `N` (`~2 * N`) rather than training token count `D`.
  cite: d2l
```
