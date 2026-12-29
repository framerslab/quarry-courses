---
id: "9ea30a44-7d9a-543a-bc27-5c9f537b2fe9"
slug: next-token-cross-entropy-and-perplexity
title: Next-token cross-entropy and perplexity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Speech and Language Processing (3rd ed.): Language Modeling and Perplexity'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Language Models and Cross-Entropy'
    url: https://d2l.ai/
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch'
    url: https://cs336.stanford.edu/
    accessed: "2026-12-10"
    license: All rights reserved
---

# Next-token cross-entropy and perplexity

## In plain words

An autoregressive language model factorizes the joint probability of token sequence `(x_1, ..., x_T)` via the chain rule: `P(x_1..T) = prod_t P(x_t | x_1, ..., x_(t-1))`. Under **teacher forcing**, the decoder processes the full ground-truth prefix in one parallel forward pass using a causal mask, emitting vocabulary logits `z_t` of shape `(V,)` at every position `t = 1..T-1` to predict the shifted target `y_t = x_(t+1)`. [src:jurafsky-slp3] [src:d2l]

Training minimizes mean **next-token cross-entropy loss** (equivalent to negative log-likelihood in natural log nats): `L = -(1 / T_active) * sum_(t=1..T_active) log P(y_t | x_<=t)`, where `T_active` is the count of non-masked target positions (`T - 1` for an unpadded length-`T` sequence). Computing `log_softmax(z) = (z - m) - log(sum_v exp(z_v - m))` with `m = max(z)` shifts every exponent `z_v - m` into `(-inf, 0]` so each term `exp(z_v - m)` lies in `(0, 1]` while preserving the exact real-valued logarithm. [src:d2l] [src:cs336]

**Perplexity** (PPL) is `exp(L)` when `L` uses the natural logarithm (or `2^H` for base-2 cross-entropy `H`). A uniform model over vocabulary size `V` yields `L = ln(V)` and `PPL = V`; an exact deterministic predictor yields `L = 0` and `PPL = 1`. Because PPL averages nats *per token*, splitting the same string into more tokens at the same total sequence negative log-likelihood lowers per-token loss and PPL. **Bits per byte (BPB)** divides total base-2 negative log-likelihood `(sum_t NLL_t) / ln(2)` by the exact UTF-8 byte length of the raw text, expressing sequence likelihood in bits per raw byte rather than nats per model-specific token. [src:jurafsky-slp3] [src:cs336]

## Picture

```quarry-visual
caption: Teacher forcing shifts ground-truth tokens by one position so logits at step t score target token x_(t+1) in parallel. [src:d2l] [src:jurafsky-slp3]
alt: Left-to-right flowchart showing Input sequence x_1..x_(T-1) entering Causal Decoder to produce Logits z_1..z_(T-1), paired with Shifted targets x_2..x_T inside Log-Softmax Cross-Entropy to output mean loss L, Perplexity exp(L), and Bits per Byte. [src:d2l] [src:jurafsky-slp3]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        IN["Inputs x_1..x_(T-1)"] --> DEC[Causal Decoder]
        DEC --> Z[Logits T-1 x V]
        TGT[Shifted targets x_2..x_T] --> CE[Stable Log-Softmax CE]
        Z --> CE
        CE --> LOSS[Mean NLL L]
        LOSS --> PPL[Perplexity = exp L]
        CE --> BPB[Bits per Byte = total bits / bytes]
    title: Shifted next-token loss, perplexity, and BPB
  alt: Left-to-right flowchart showing Input sequence x_1..x_(T-1) entering Causal Decoder to produce Logits z_1..z_(T-1), paired with Shifted targets x_2..x_T inside Log-Softmax Cross-Entropy to output mean loss L, Perplexity exp(L), and Bits per Byte. [src:d2l] [src:jurafsky-slp3]
```

![Left-to-right flowchart showing Input sequence x_1..x_(T-1) entering Causal Decoder to produce Logits z_1..z_(T-1), paired with Shifted targets x_2..x_T inside Log-Softmax Cross-Entropy to output mean loss L, Perplexity exp(L), and Bits per Byte.](./assets/diagrams/next-token-cross-entropy-and-perplexity-picture-1.svg)

## Why it works

Validation perplexity divides total negative log-likelihood by the number of scored tokens produced by a model's tokenizer, so raw PPL changes whenever the scored token count changes even at fixed sequence probability. Dividing total base-2 negative log-likelihood by raw UTF-8 byte count normalizes likelihood by a shared text-length denominator (`num_bytes`) rather than a tokenizer-dependent token count. [src:cs336] [src:jurafsky-slp3]

## The rule

Align input slice `tokens[:-1]` with target slice `tokens[1:]`, mask padding and ignored target indices (`ignore_index = -100`) out of both the loss sum and token denominator, and report bits per byte (`BPB = total_nats / (ln(2) * num_bytes)`) whenever comparing across distinct tokenizers. [src:cs336] [src:d2l]

## How to do it

1. Slice each packed sequence into inputs `X = seq[:, :-1]` and targets `Y = seq[:, 1:]` so position `t` predicts `seq[t + 1]`. [src:d2l]
2. Cast logits `Z` of shape `(B, T - 1, V)` to FP32 before the vocabulary-axis log-softmax reduction so accumulation uses 23-bit FP32 mantissas rather than 7-bit BF16 mantissas. [src:cs336]
3. Subtract `max(Z)` per token row to form `shifted = Z - max(Z)`, compute `log_denom = log(sum(exp(shifted)))`, and subtract `log_denom` from `shifted` (`log_prob = shifted - log_denom`) so exponentials stay within `(0, 1]`. [src:d2l]
4. Gather `-log_prob[t, Y[t]]` across all non-masked target positions, divide by the count of active targets `T_active` for mean loss `L`, and compute `PPL = exp(L)`. [src:jurafsky-slp3]
5. Sum total nats across the evaluation corpus, divide by `ln(2)` to obtain bits, and divide by raw UTF-8 byte count for BPB. [src:cs336]

## Worked example

```quarry-example
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/shifted-ce-ppl-and-bpb
  title: Compute stable log-softmax loss, perplexity, and byte-normalized BPB in NumPy
  code: |
    import numpy as np

    logits = np.array([
        [2.0, 1.0, 0.0, 0.0],
        [0.0, 2.0, 1.0, -1.0],
        [-1.0, 0.0, 2.0, 0.0],
        [0.0, -1.0, 1.0, 3.0],
    ], dtype=np.float64)
    targets = np.array([0, 1, 2, 3])

    shifted = logits - np.max(logits, axis=-1, keepdims=True)
    exp_sum = np.sum(np.exp(shifted), axis=-1, keepdims=True)
    log_probs = shifted - np.log(exp_sum)
    nll = -log_probs[np.arange(len(targets)), targets]
    mean_loss = float(np.mean(nll))
    ppl = float(np.exp(mean_loss))
    total_nats = float(np.sum(nll))

    n_bytes = 20
    bpb_4tok = (total_nats / np.log(2.0)) / n_bytes
    ppl_8tok = float(np.exp(total_nats / 8.0))
    bpb_8tok = (total_nats / np.log(2.0)) / n_bytes

    print("Row exp sums:", [round(float(x), 4) for x in exp_sum.ravel()])
    print("Per-token NLL (nats):", [round(float(x), 4) for x in nll])
    print(f"4-token view: mean_loss={mean_loss:.4f}, PPL={ppl:.4f}, BPB={bpb_4tok:.4f}")
    print(f"8-token view: mean_loss={total_nats/8.0:.4f}, PPL={ppl_8tok:.4f}, BPB={bpb_8tok:.4f}")
  stdin: ""
  output: |
    Row exp sums: [1.6386, 1.553, 1.3205, 1.2034]
    Per-token NLL (nats): [0.4938, 0.4402, 0.278, 0.1852]
    4-token view: mean_loss=0.3493, PPL=1.4181, BPB=0.1008
    8-token view: mean_loss=0.1746, PPL=1.1908, BPB=0.1008
  text: Using prealigned targets with no padding mask, the 4-token sequence has total NLL `1.3972` nats (`mean_loss = 0.3493`, `PPL = 1.4181`). Comparing a 4-token view against an 8-token view of the exact same 20-byte text with identical total sequence likelihood drops `PPL` from `1.4181` to `1.1908`, while byte-normalized `BPB` remains `0.1008` bits per byte because both views share the same total NLL and UTF-8 byte count. [src:jurafsky-slp3] [src:cs336]
```

## Trace

```quarry-trace
caption: Distinguish sequence-level likelihood metrics used in language modeling [src:jurafsky-slp3] [src:cs336]
columns:
- Metric
- Formula
- Tokenizer invariant?
rows:
- cells:
  - Mean NLL (nats/token)
  - -(1 / T_active) * sum log P(y_t | x_<=t)
  - No; changes with scored token count
  text: Direct optimization objective used for backpropagation during pretraining. [src:d2l]
- cells:
  - Perplexity (PPL)
  - exp(mean NLL)
  - No; at equal sequence probability 0 < P < 1, more scored tokens give lower PPL
  text: Valid for comparing checkpoints or ablations that share the exact same tokenizer. At equal sequence probability `0 < P < 1`, the tokenization with more scored tokens has lower perplexity; equal scored token counts give equal perplexity, and if `P = 1` perplexity is `1` for either. [src:jurafsky-slp3]
- cells:
  - Bits per Byte (BPB)
  - (sum NLL / ln 2) / UTF-8 bytes
  - Invariant for the same text at equal sequence probability; byte-normalized
  text: Normalizes total base-2 negative log-likelihood by raw UTF-8 byte count; changing the tokenizer still changes BPB when the model assigns a different sequence probability. [src:cs336]
```

## The trap

Comparing raw validation perplexity across different tokenizers on the same text is invalid because splitting into more scored tokens lowers perplexity at equal sequence probability `0 < P < 1`, conflating token count with model quality; bits per byte (BPB) divides total sequence NLL by the shared UTF-8 byte count (`NLL_total / (N_bytes * ln(2))`), yielding equal BPB whenever total sequence NLL is equal. [src:cs336] [src:jurafsky-slp3]

## Quick checks

```quarry-quick
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/uniform-model-ppl
  q: At random initialization with zero logits (`z_v = 0` for all `v`) over vocabulary size `V = 50,000`, what are the expected initial cross-entropy loss `L` and perplexity `PPL`?
  a: '`L = ln(50,000) ~= 10.82` nats and `PPL = exp(ln(50,000)) = 50,000`.'
  why: Uniform probabilities assign `1 / V` to every target token, making `-ln(1 / V) = ln(V)` and `exp(L) = V`, which serves as a standard sanity check at training step 0.
  cite: cs336
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/ppl-vs-bpb-comparison
  q: Model A (32k vocab) achieves validation PPL 9.0 while Model B (128k vocab) achieves validation PPL 11.0 on the same raw text corpus. Can you conclude Model A assigns higher probability to the text?
  a: No. Vocabulary sizes alone do not establish each model's scored token count on the corpus. Compare each model's total NLL (`scored_tokens * ln(PPL)`), or divide those totals by the same raw UTF-8 byte count times `ln(2)` to obtain BPB; lower BPB corresponds to higher likelihood for the scored encoding.
  why: Perplexity equals `exp(total_NLL / scored_tokens)`, so two models with different scored token counts can order differently on raw PPL than on total sequence NLL or BPB.
  cite: jurafsky-slp3
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/teacher-forcing-parallelism
  q: Why can a causal decoder compute all `T - 1` next-token losses in a single forward pass during training, unlike autoregressive inference?
  a: Teacher forcing supplies all ground-truth prefix tokens up front and uses a lower-triangular causal mask so each position `t` attends only to `<= t` simultaneously.
  why: During inference, token `x_(t+1)` is unknown until step `t` finishes, forcing sequential one-token-at-a-time generation.
  cite: d2l
```
