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
    url: https://arxiv.org/pdf/1904.09751
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: ctrl-2019
    publisher: arXiv / Salesforce Research
    title: 'CTRL: A Conditional Transformer Language Model for Controllable Generation'
    url: https://arxiv.org/pdf/1909.05858
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "4.1 Sampling"
  - id: guided-gen-2023
    publisher: arXiv / Normal Computing
    title: Efficient Guided Generation for Large Language Models
    url: https://arxiv.org/pdf/2307.09702
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: xgrammar-2024
    publisher: MLSys / arXiv
    title: 'XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models'
    url: https://arxiv.org/pdf/2411.15100
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: repetition-penalty-sign
    publisher: arXiv / Peter Hollows
    title: 'Gauge dependence and structured-output corruption in sign-branched repetition penalties: measurements across models, inference stacks, and alternative repetition controls'
    url: https://arxiv.org/pdf/2607.09791
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: formal-aspects-lm-2023
    publisher: arXiv / Ryan Cotterell, Anej Svete, Clara Meister, Tianyu Liu, and Li Du
    title: Formal Aspects of Language Modeling
    url: https://arxiv.org/pdf/2311.04329
    accessed: "2026-12-25"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.1.3 Projecting onto the Simplex"
  - id: softmax-sharpness-2024
    publisher: ICML / arXiv
    title: Softmax is not Enough (for Sharp Size Generalisation)
    url: https://arxiv.org/pdf/2410.01104
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Proposition 3.2
  - id: sparsemax-2016
    publisher: arXiv / Unbabel and Instituto Superior Técnico
    title: 'From Softmax to Sparsemax: A Sparse Model of Attention and Multi-Label Classification'
    url: https://arxiv.org/pdf/1602.02068
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: jurafsky-slp3
    publisher: Daniel Jurafsky and James H. Martin, Stanford University
    title: Speech and Language Processing (3rd ed. draft), chapter 7
    url: https://web.stanford.edu/~jurafsky/slp3/7.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "7.6 Decoding"
  - id: hf-generation-utils
    publisher: Hugging Face
    title: 'Transformers Documentation: Utilities for generation'
    url: https://huggingface.co/docs/transformers/internal/generation_utils
    accessed: "2026-12-24"
    license: Apache-2.0
    section: LogitsProcessor
  - id: schema-vs-meaning
    publisher: arXiv / Akash Chavan
    title: Constrained Decoding Eliminates Structural Failures in Small LLMs but Reveals a Scale-Dependent Semantic Gap
    url: https://arxiv.org/pdf/2609.23742
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: format-restrictions
    publisher: arXiv / Appier AI Research and National Taiwan University
    title: Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models
    url: https://arxiv.org/pdf/2408.02442
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Sampling, temperature, top-p, and structured decoding

## In plain words

At each decode step, the language model outputs a raw logit vector `z` over vocabulary size `V`. **Temperature scaling** divides logits by `T > 0` before softmax, `p_i = softmax(z / T)_i`: unless all logits are equal, values `T < 1` sharpen probability mass onto top tokens (converging to deterministic **greedy decoding**, `argmax_i z_i`, as `T -> 0+` when the maximum logit is unique, or uniform over tied maxima), `T = 1` keeps the model's trained distribution, and `T > 1` flattens the distribution and raises entropy. [src:jurafsky-slp3] [src:formal-aspects-lm-2023] [src:softmax-sharpness-2024]

Because an unclipped vocabulary tail assigns non-zero probability to thousands of low-likelihood tokens, decoders truncate candidates before drawing. **Top-k sampling** retains a fixed `k` highest-probability tokens regardless of confidence, whereas **nucleus (top-p) sampling** sorts tokens in descending probability order and keeps the smallest prefix whose cumulative probability reaches at least `p`, then renormalizes. This dynamic nucleus shrinks to a small prefix when the model is confident and widens when many continuations are plausible. [src:nucleus-2019] To discourage verbatim loops, the **CTRL repetition penalty** (`theta > 1`) divides the scores of previously emitted tokens by `theta`. [src:ctrl-2019] Inference libraries apply it in a sign-aware way: positive logits are divided by `theta`, while negative logits are multiplied by `theta` (leaving zero unchanged). [src:repetition-penalty-sign]

When downstream software requires strict syntactic compliance (such as a valid JSON object matching a schema), **grammar- or finite-state-constrained decoding** compiles a regular expression into a finite-state machine (FSM), or a context-free grammar such as nested JSON into a pushdown automaton, and indexes it over the tokenizer vocabulary. [src:guided-gen-2023] At each generation step, the engine reads the current parser state, masks out every disallowed vocabulary token by setting its logit to `-inf` prior to softmax, and advances the state after sampling. [src:xgrammar-2024]

## Picture

```quarry-visual
caption: Decoding transforms raw logits sequentially through temperature scaling, FSM masking, truncation, and renormalized sampling.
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

Holtzman et al. documented that pure greedy or beam search over open-ended text frequently collapses into repetitive high-probability loops, whereas unconstrained sampling from the full tail emits incoherent off-distribution tokens. [src:nucleus-2019] For programmatic tool calls and structured API outputs, prompt instructions alone give no guarantee: in one study small models still broke the schema in some outputs (a price as a string, a missing field) [src:schema-vs-meaning]; logit-level masking keeps every step inside the grammar, and with an FSM the allowed tokens are an `O(1)` lookup once the vocabulary index is precompiled. The object is complete only if generation reaches an accepting state within its token limit. [src:guided-gen-2023] [src:xgrammar-2024]

## The rule

Apply sign-aware repetition penalties (`z / theta` if `z > 0` else `z * theta`), scale logits by `1 / T`, set grammar-disallowed logits to `-inf` before softmax, truncate to the smallest sorted prefix with cumulative mass `>= p` (or fixed `k`), and renormalize over surviving tokens before sampling. [src:repetition-penalty-sign] [src:xgrammar-2024] [src:nucleus-2019]

## How to do it

1. Constrain only the format that your code has to parse, and place the reasoning field before the answer field: in one study stricter format limits lowered scores on reasoning tasks, and an answer key written before the reason key removed the step-by-step reasoning. [src:format-restrictions]
2. Precompile the regex or JSON schema into a token mask index once, so decode steps look up allowed tokens by parser state rather than scanning all `V` vocabulary strings at runtime. An FSM table is enough for a regex; unbounded nesting also needs a parser stack. A rule outside the grammar, such as unique array items, needs a check on the finished output. [src:guided-gen-2023] [src:xgrammar-2024]
3. At each decode step, apply any sign-aware repetition penalty, scale logits by `1 / T` (for stochastic sampling with `T > 0`), and apply the precompiled grammar mask so disallowed tokens receive `-inf`. [src:repetition-penalty-sign] [src:ctrl-2019] [src:xgrammar-2024]
4. Immediately after masking (and before `argmax` or `softmax`), verify that at least one token remains unmasked in the current parser state.
5. For deterministic decoding take explicit `argmax` (commonly exposed as `T = 0`), because in exact arithmetic any positive temperature `T > 0` gives every unmasked token a nonzero probability; [src:jurafsky-slp3] [src:hf-generation-utils] [src:sparsemax-2016] for stochastic sampling apply `softmax` to the masked scaled logits and then truncate with `top-p` (for example `0.95`), retaining the top-1 surviving token even if its single probability already exceeds `p`. [src:nucleus-2019] [src:hf-generation-utils]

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
  text: Raising temperature from `0.5` to `2.0` drops top-1 probability from `0.7947` to `0.3688` while lifting Shannon entropy from `0.915` to `2.257` bits. Nucleus sampling at `p = 0.85` retains the top 3 tokens `[0, 1, 2]` and renormalizes them to `[0.5979, 0.2687, 0.1334]`. The sign-aware repetition penalty reduces both the positive logit (`3.00 -> 2.50`) and negative logit (`-0.50 -> -0.60`), while the FSM mask assigns exact `0.0` probability to every disallowed token.
```

## Trace

```quarry-trace
caption: Compare decoding rules, candidate selection, and documented tradeoffs
columns:
- Decoding rule
- Candidate selection
- Documented behavior and tradeoff
rows:
- cells:
  - Greedy (argmax)
  - Single highest-logit token
  - Deterministic; can fall into repetitive loops on open-ended text [src:nucleus-2019]
  text: Commits permanently to each local argmax without backtracking, so a single suboptimal early token cannot be revised by higher-probability continuations downstream. [src:jurafsky-slp3]
- cells:
  - Top-k
  - Fixed k highest-probability tokens
  - Fixed cutoff can truncate valid words on flat distributions or include noise on peaked ones
  text: With `k = 3`, probabilities `0.56`, `0.25`, `0.12`, `0.04`, and smaller keep 93% of the mass, but ten equally likely tokens keep only 30%.
- cells:
  - Nucleus (top-p)
  - Smallest prefix with cumulative prob >= p
  - Adapts set size to model confidence; drops low-probability tail tokens
  text: With probabilities `0.56`, `0.25`, `0.12`, `0.04`, and smaller, `p = 0.85` keeps three tokens; the top token is kept even when it alone exceeds `p`. [src:hf-generation-utils]
- cells:
  - FSM / grammar mask
  - Valid vocabulary tokens for current parser state
  - Keeps output inside the schema's syntax, though a token limit can cut it short; adds precompilation and mask lookup cost
  text: Enforces syntax only, not semantic factual correctness inside string fields. [src:schema-vs-meaning]
```

## The trap

Implementing repetition penalty by dividing every previously seen logit by `theta > 1` regardless of sign backfires on negative logits: dividing `-2.0` by `1.2` produces `-1.67`, moving the penalized token closer to zero and raising its relative probability. Always branch on sign: divide positive logits by `theta` and multiply negative logits by `theta`. [src:repetition-penalty-sign]

## Quick checks

```quarry-quick
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/nucleus-vs-topk-entropy
  q: How does nucleus (`top-p`) sampling behave differently from fixed `top-k` when a token position has a very flat versus very peaked distribution?
  a: 'Nucleus sampling adapts its candidate count to the distribution and cutoff `p`: it shrinks to a small prefix (as few as the top-1 token when a single token reaches `p`) on sharply peaked distributions and widens to retain more candidates when probability spreads across many plausible continuations, whereas `top-k` keeps the fixed count `k` in both regimes.'
  why: How many tokens it takes to reach `p` depends on how the probability is spread over the top tokens, which a fixed rank cutoff ignores.
  cite: nucleus-2019
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/ctrl-negative-logit-rule
  q: Under the sign-aware form of the CTRL repetition penalty with `theta = 1.25`, how should a seen token with raw logit `-0.8` be modified?
  a: Multiply by `theta` to get `-0.8 * 1.25 = -1.0`, pushing the negative logit further down instead of dividing it toward zero.
  why: Dividing a negative number by `theta > 1` makes it less negative and increases its softmax probability.
  cite: repetition-penalty-sign
- id: transformers-and-llms/inference-kv-cache-quantization-and-long-context/sampling-temperature-top-p-and-structured-decoding/fsm-masking-stage
  q: Where in the decoding step does a finite-state-constrained decoder apply its schema mask, and what value does it write to disallowed tokens?
  a: It writes `-inf` onto the logits of every vocabulary token disallowed in the current parser state prior to softmax, forcing their post-softmax probability to exact `0.0`.
  why: Zeroing probabilities via `-inf` logits before softmax automatically renormalizes mass over the valid subset.
  cite: xgrammar-2024
```
