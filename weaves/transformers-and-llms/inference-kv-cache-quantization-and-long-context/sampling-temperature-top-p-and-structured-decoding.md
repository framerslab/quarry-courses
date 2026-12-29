---
id: "72e6467c-8e87-5a51-a401-69e00f61b319"
slug: sampling-temperature-top-p-and-structured-decoding
title: Sampling, temperature, top-p, and structured decoding
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: nucleus-2019
    publisher: arXiv / University of Washington
    title: The Curious Case of Neural Text Degeneration
    url: https://arxiv.org/abs/1904.09751
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: ctrl-2019
    publisher: arXiv / Salesforce Research
    title: 'CTRL: A Conditional Transformer Language Model for Controllable Generation'
    url: https://arxiv.org/abs/1909.05858
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
  - id: guided-gen-2023
    publisher: arXiv / Normal Computing
    title: Efficient Guided Generation for Large Language Models
    url: https://arxiv.org/abs/2307.09702
    accessed: "2026-12-10"
    license: arXiv perpetual non-exclusive license
---

# Sampling, temperature, top-p, and structured decoding

## In plain words

At each decode step, the language model outputs a raw logit vector `z` over vocabulary size `V`. **Temperature scaling** divides logits by `T > 0` before softmax, `p_i = softmax(z / T)_i`: values `T < 1` sharpen probability mass onto top tokens (converging to deterministic **greedy decoding**, `argmax_i z_i`, as `T -> 0+` when the maximum logit is unique, or uniform over tied maxima), `T = 1` keeps the model's trained distribution, and `T > 1` flattens the distribution and raises entropy. [src:nucleus-2019]

Because an unclipped vocabulary tail assigns non-zero probability to thousands of low-likelihood tokens, decoders truncate candidates before drawing. **Top-k sampling** retains a fixed `k` highest-probability tokens regardless of confidence, whereas **nucleus (top-p) sampling** sorts tokens in descending probability order and keeps the smallest prefix whose cumulative probability reaches at least `p`, then renormalizes. This dynamic nucleus shrinks to a small prefix when the model is confident and widens when many continuations are plausible. To discourage verbatim loops, the **CTRL repetition penalty** (`theta > 1`) shrinks logits of previously emitted tokens in a sign-aware way: positive logits are divided by `theta`, while negative logits are multiplied by `theta` (leaving zero unchanged). [src:nucleus-2019] [src:ctrl-2019]

When downstream software requires strict syntactic compliance (such as a valid JSON object matching a schema), **grammar- or finite-state-constrained decoding** compiles the target regular expression or context-free grammar into a finite-state machine (or pushdown automaton) indexed over the tokenizer vocabulary. At each generation step, the engine reads the current parser state, masks out every disallowed vocabulary token by setting its logit to `-inf` prior to softmax, and advances the state after sampling. [src:guided-gen-2023]

## Picture

```quarry-visual
caption: Decoding transforms raw logits sequentially through temperature scaling, FSM masking, truncation, and renormalized sampling. [src:nucleus-2019] [src:guided-gen-2023]
alt: 'Four sequential stage tiles showing: 1. Raw logits (z in R^V), 2. Temp + mask (z/T, FSM -inf), 3. Top-p cut (cum_p >= p), and 4. Renorm draw (sample next id).'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Raw logits"
      - z in R^V
    - - "2. Temp + mask"
      - z/T, FSM -inf
    - - "3. Top-p cut"
      - cum_p >= p
    - - "4. Renorm draw"
      - sample next id
  alt: 'Four sequential stage tiles showing: 1. Raw logits (z in R^V), 2. Temp + mask (z/T, FSM -inf), 3. Top-p cut (cum_p >= p), and 4. Renorm draw (sample next id).'
```

![Four sequential stage tiles showing: 1. Raw logits (z in R^V), 2. Temp + mask (z/T, FSM -inf), 3. Top-p cut (cum_p >= p), and 4. Renorm draw (sample next id).](./assets/diagrams/sampling-temperature-top-p-and-structured-decoding-picture-1.svg)

## Why it works

Holtzman et al. documented that pure greedy or beam search over open-ended text frequently collapses into repetitive high-probability loops, whereas unconstrained sampling from the full tail emits incoherent off-distribution tokens. [src:nucleus-2019] For programmatic tool calls and structured API outputs, prompt instructions alone leave non-zero probability on syntax errors (missing quotes or extra keys); logit-level FSM masking enforces syntactic validity with `O(1)` per-token state lookup once the vocabulary index is precompiled. [src:guided-gen-2023]

## The rule

Apply sign-aware repetition penalties (`z / theta` if `z > 0` else `z * theta`), scale logits by `1 / T`, set grammar-disallowed logits to `-inf` before softmax, truncate to the smallest sorted prefix with cumulative mass `>= p` (or fixed `k`), and renormalize over surviving tokens before sampling. [src:nucleus-2019] [src:ctrl-2019] [src:guided-gen-2023]

## How to do it

1. Keep schema constraints tight to syntax rather than forcing overly rigid field ordering if the model's reasoning depends on emitting fields naturally before final classifications. [src:guided-gen-2023]
2. Precompile the JSON schema or regex into a token-indexed FSM mask table once per schema so decode steps look up allowed tokens by parser state rather than scanning all `V` vocabulary strings at runtime. [src:guided-gen-2023]
3. At each decode step, apply any sign-aware repetition penalty, scale logits by `1 / T` (for stochastic sampling with `T > 0`), and apply the precompiled FSM grammar mask so disallowed tokens receive `-inf`. [src:ctrl-2019] [src:guided-gen-2023]
4. Immediately after masking (and before `argmax` or `softmax`), verify that at least one token remains unmasked at the current FSM state. [src:guided-gen-2023]
5. For deterministic decoding take explicit `argmax` (commonly exposed as `T = 0`), because any positive temperature `T > 0` assigns nonzero probability to every unmasked token (multiple tokens whenever more than one token survives masking); for stochastic sampling apply `softmax` to the masked scaled logits and then truncate with `top-p` (for example `0.9` to `0.95`), retaining the top-1 surviving token even if its single probability already exceeds `p`. [src:nucleus-2019]

## Worked example

```quarry-example
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/sampling-top-p-rep-fsm-numpy
  title: Trace temperature entropy, nucleus truncation, CTRL repetition penalty, and FSM masking in NumPy
  code: |-
    import numpy as np

    def softmax(z):
        s = z - np.max(z)
        e = np.exp(s)
        return e / np.sum(e)

    logits = np.array([3.0, 2.2, 1.5, 0.4, -0.5, -1.2])
    for temp in (0.5, 1.0, 2.0):
        p = softmax(logits / temp)
        ent = float(-np.sum(p * np.log2(p + 1e-12)))
        print(f"T={temp:.1f}: top1={p[0]:.4f}, entropy={ent:.3f} bits")

    # Nucleus (top-p = 0.85) truncation at T=1.0
    p1 = softmax(logits)
    order = np.argsort(-p1)
    cum = np.cumsum(p1[order])
    keep_n = int(np.searchsorted(cum, 0.85) + 1)
    kept_idx = order[:keep_n]
    renorm = p1[kept_idx] / np.sum(p1[kept_idx])
    print("Top-p(0.85) kept indices:", kept_idx.tolist(), "renorm probs:", np.round(renorm, 4).tolist())

    # CTRL sign-aware repetition penalty (theta=1.2) on seen indices [0, 4]
    rep = logits.copy()
    theta = 1.2
    for idx in (0, 4):
        rep[idx] = rep[idx] / theta if rep[idx] > 0 else rep[idx] * theta
    print(f"Rep penalty (theta=1.2): z[0] {logits[0]:.2f}->{rep[0]:.2f}, z[4] {logits[4]:.2f}->{rep[4]:.2f}")

    # FSM schema mask allowing only tokens 1 and 3
    valid = np.array([0, 1, 0, 1, 0, 0], dtype=bool)
    masked_logits = np.where(valid, logits, -np.inf)
    p_fsm = softmax(masked_logits)
    print("FSM-masked probs:", np.round(p_fsm, 4).tolist())
  stdin: ""
  output: |
    T=0.5: top1=0.7947, entropy=0.915 bits
    T=1.0: top1=0.5581, entropy=1.692 bits
    T=2.0: top1=0.3688, entropy=2.257 bits
    Top-p(0.85) kept indices: [0, 1, 2] renorm probs: [0.5979, 0.2687, 0.1334]
    Rep penalty (theta=1.2): z[0] 3.00->2.50, z[4] -0.50->-0.60
    FSM-masked probs: [0.0, 0.8581, 0.0, 0.1419, 0.0, 0.0]
  text: Raising temperature from `0.5` to `2.0` drops top-1 probability from `0.7947` to `0.3688` while lifting Shannon entropy from `0.915` to `2.257` bits. Nucleus sampling at `p = 0.85` retains the top 3 tokens `[0, 1, 2]` and renormalizes them to `[0.5979, 0.2687, 0.1334]`. The sign-aware repetition penalty reduces both the positive logit (`3.00 -> 2.50`) and negative logit (`-0.50 -> -0.60`), while the FSM mask assigns exact `0.0` probability to every disallowed token. [src:nucleus-2019] [src:ctrl-2019] [src:guided-gen-2023]
```

## Trace

```quarry-trace
caption: Compare decoding rules, candidate selection, and documented tradeoffs [src:nucleus-2019] [src:guided-gen-2023]
columns:
- Decoding rule
- Candidate selection
- Documented behavior and tradeoff
rows:
- cells:
  - Greedy (argmax)
  - Single highest-logit token
  - Deterministic; prone to repetitive loops on open-ended generation
  text: Commits permanently to each local argmax without backtracking, so a single suboptimal early token cannot be revised by higher-probability continuations downstream. [src:nucleus-2019]
- cells:
  - Top-k
  - Fixed k highest-probability tokens
  - Fixed cutoff can truncate valid words on flat distributions or include noise on peaked ones
  text: Does not adapt candidate count to per-step distribution entropy. [src:nucleus-2019]
- cells:
  - Nucleus (top-p)
  - Smallest prefix with cumulative prob >= p
  - Adapts set size to model confidence; drops low-probability tail tokens
  text: Always keeps at least the top-1 token before renormalizing. [src:nucleus-2019]
- cells:
  - FSM / grammar mask
  - Valid vocabulary tokens for current parser state
  - Enforces exact syntactic schema compliance; adds precompilation and mask lookup cost
  text: Enforces syntax only, not semantic factual correctness inside string fields. [src:guided-gen-2023]
```

## The trap

Implementing repetition penalty by dividing every previously seen logit by `theta > 1` regardless of sign backfires on negative logits: dividing `-2.0` by `1.2` produces `-1.67`, moving the penalized token closer to zero and raising its relative probability. Always branch on sign: divide positive logits by `theta` and multiply negative logits by `theta`. [src:ctrl-2019]

## Quick checks

```quarry-quick
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/nucleus-vs-topk-entropy
  q: How does nucleus (`top-p`) sampling behave differently from fixed `top-k` when a token position has a very flat versus very peaked distribution?
  a: 'Nucleus sampling adapts its candidate count to the distribution and cutoff `p`: it shrinks to a small prefix (as few as the top-1 token when a single token reaches `p`) on sharply peaked distributions and widens to retain more candidates when probability spreads across many plausible continuations, whereas `top-k` keeps the fixed count `k` in both regimes.'
  why: Cumulative probability mass tracks local entropy rather than an arbitrary rank cutoff.
  cite: nucleus-2019
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/ctrl-negative-logit-rule
  q: Under CTRL repetition penalty with `theta = 1.25`, how should a seen token with raw logit `-0.8` be modified?
  a: Multiply by `theta` to get `-0.8 * 1.25 = -1.0`, pushing the negative logit further down instead of dividing it toward zero.
  why: Dividing a negative number by `theta > 1` makes it less negative and increases its softmax probability.
  cite: ctrl-2019
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/fsm-masking-stage
  q: Where in the decoding step does a finite-state-constrained decoder apply its schema mask, and what value does it write to disallowed tokens?
  a: It writes `-inf` onto the logits of every vocabulary token disallowed in the current parser state prior to softmax, forcing their post-softmax probability to exact `0.0`.
  why: Zeroing probabilities via `-inf` logits before softmax automatically renormalizes mass over the valid subset.
  cite: guided-gen-2023
```
