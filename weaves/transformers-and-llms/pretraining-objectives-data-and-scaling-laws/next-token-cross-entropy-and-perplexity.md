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
    publisher: Daniel Jurafsky and James H. Martin, Stanford University
    title: 'Speech and Language Processing (3rd ed. draft), chapter 7: Transformers and Pretraining'
    url: https://web.stanford.edu/~jurafsky/slp3/7.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "7.7 Pretraining Transformer LLMs"
  - id: jurafsky-slp3-ngrams
    publisher: Daniel Jurafsky and James H. Martin, Stanford University
    title: 'Speech and Language Processing (3rd ed. draft), chapter 3: N-gram Language Models'
    url: https://web.stanford.edu/~jurafsky/slp3/3.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "3.7 Advanced: Perplexity’s Relation to Entropy"
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 8.3: Language Models'
    url: https://d2l.ai/chapter_recurrent-neural-networks/language-model.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-gpt
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.2: Decoder-Only Language Models (GPT)'
    url: https://d2l.ai/chapter_transformers/gpt.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "11.2.2.1 The Autoregressive Objective"
  - id: d2l-softmax
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 3.3: Softmax Regression Implementation'
    url: https://d2l.ai/chapter_linear-classification/softmax-regression-scratch.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-numerics
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 5.5: Numerical Formats'
    url: https://d2l.ai/chapter_builders-guide/numerics.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: pytorch-cross-entropy
    publisher: PyTorch
    title: 'PyTorch 2.16 documentation: CrossEntropyLoss'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.CrossEntropyLoss.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pile
    publisher: EleutherAI / arXiv
    title: 'The Pile: An 800GB Dataset of Diverse Text for Language Modeling'
    url: https://arxiv.org/pdf/2101.00027
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: crosslingual-metrics
    publisher: arXiv
    title: Apples to Apples? Towards Comparable Crosslingual Language Model Evaluation
    url: https://arxiv.org/pdf/2608.25089
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "3 Existing Intrinsic Metrics & Their Potential Confounds"
---

# Next-token cross-entropy and perplexity

## In plain words

An autoregressive language model factorizes the joint probability of token sequence `(x_1, ..., x_T)` via the chain rule: `P(x_1..T) = prod_t P(x_t | x_1, ..., x_(t-1))`. [src:d2l] Under **teacher forcing**, the decoder processes the full ground-truth prefix in one parallel forward pass using a causal mask, emitting vocabulary logits `z_t` of shape `(V,)` at every position `t = 1..T-1` to predict the shifted target `y_t = x_(t+1)`. [src:jurafsky-slp3] [src:d2l-gpt]

Training minimizes mean **next-token cross-entropy loss** (equivalent to negative log-likelihood in natural log nats): `L = -(1 / T_active) * sum_(active t) log P(y_t | x_<=t)`, where `T_active` is the count of non-masked target positions (`T - 1` for an unpadded length-`T` sequence). [src:jurafsky-slp3] [src:d2l-gpt] [src:pytorch-cross-entropy] Computing `log_softmax(z) = (z - m) - log(sum_v exp(z_v - m))` with `m = max(z)` shifts every exponent `z_v - m` into `(-inf, 0]` so no exponential can overflow, and in exact arithmetic it leaves the logarithm unchanged. [src:d2l-softmax]

**Perplexity** (PPL) is `exp(L)` when `L` uses the natural logarithm (or `2^H` for base-2 cross-entropy `H`). [src:jurafsky-slp3] [src:jurafsky-slp3-ngrams] A uniform model over vocabulary size `V` yields `L = ln(V)` and `PPL = V`; an exact deterministic predictor yields `L = 0` and `PPL = 1`. [src:d2l] [src:d2l-gpt] Because PPL averages nats *per token*, splitting the same string into more tokens at the same total sequence negative log-likelihood above zero lowers per-token loss and PPL. [src:crosslingual-metrics] **Bits per byte (BPB)** divides total base-2 negative log-likelihood `(sum_t NLL_t) / ln(2)` by the exact UTF-8 byte length of the raw text, expressing sequence likelihood in bits per raw byte rather than nats per model-specific token. [src:d2l] [src:pile]

## Picture

```quarry-visual
caption: Teacher forcing shifts ground-truth tokens by one position so logits at step t score target token x_(t+1) in parallel. [src:d2l-gpt] [src:jurafsky-slp3]
alt: Left-to-right flowchart showing Input sequence x_1..x_(T-1) entering Causal Decoder to produce Logits z_1..z_(T-1), paired with Shifted targets x_2..x_T inside Log-Softmax Cross-Entropy to output mean loss L, Perplexity exp(L), and Bits per Byte.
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
  alt: Left-to-right flowchart showing Input sequence x_1..x_(T-1) entering Causal Decoder to produce Logits z_1..z_(T-1), paired with Shifted targets x_2..x_T inside Log-Softmax Cross-Entropy to output mean loss L, Perplexity exp(L), and Bits per Byte.
```

![Left-to-right flowchart showing Input sequence x_1..x_(T-1) entering Causal Decoder to produce Logits z_1..z_(T-1), paired with Shifted targets x_2..x_T inside Log-Softmax Cross-Entropy to output mean loss L, Perplexity exp(L), and Bits per Byte.](./assets/diagrams/next-token-cross-entropy-and-perplexity-picture-1.svg)

## Why it works

Perplexity follows directly from the training loss, so it is a cheap way to compare checkpoints that share one tokenizer. It cannot rank models whose tokenizers differ: a model can report a lower PPL only because its tokenizer cuts the same text into more pieces. [src:jurafsky-slp3] [src:crosslingual-metrics]

## The rule

Align input slice `tokens[:-1]` with target slice `tokens[1:]`, [src:d2l-gpt] mask padding and ignored target indices (`ignore_index = -100`) out of both the loss sum and token denominator, [src:pytorch-cross-entropy] and report bits per byte (`BPB = total_nats / (ln(2) * num_bytes)`) whenever comparing across distinct tokenizers. [src:pile]

## How to do it

1. Slice each packed sequence into inputs `X = seq[:, :-1]` and targets `Y = seq[:, 1:]` so position `t` of sequence `b` predicts `seq[b, t + 1]`. [src:d2l-gpt]
2. Cast logits `Z` of shape `(B, T - 1, V)` to FP32 before the vocabulary-axis log-softmax reduction so accumulation uses 23-bit FP32 mantissas rather than 7-bit BF16 mantissas. [src:d2l-numerics]
3. Subtract `max(Z)` per token row to form `shifted = Z - max(Z)`, compute `log_denom = log(sum(exp(shifted)))`, and subtract `log_denom` from `shifted` (`log_prob = shifted - log_denom`) so no exponential exceeds 1; a very small one may round to 0 without harm. [src:d2l-softmax]
4. Gather `-log_prob[b, t, Y[b, t]]` across all non-masked target positions of every sequence `b`, divide by the count of active targets `T_active` for mean loss `L`, and compute `PPL = exp(L)`. [src:jurafsky-slp3] [src:pytorch-cross-entropy]
5. Start each evaluation text with a beginning-of-sequence token so that its first real token is scored too. Sum total nats across the evaluation corpus, divide by `ln(2)` to obtain bits, and divide by raw UTF-8 byte count for BPB. [src:pile] [src:d2l]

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
  text: Using prealigned targets with no padding mask, the 4-token sequence has total NLL `1.3972` nats (`mean_loss = 0.3493`, `PPL = 1.4181`). Comparing a 4-token view against an 8-token view of the exact same 20-byte text with identical total sequence likelihood drops `PPL` from `1.4181` to `1.1908`, while byte-normalized `BPB` remains `0.1008` bits per byte because both views share the same total NLL and UTF-8 byte count.
```

## Trace

```quarry-trace
caption: Distinguish sequence-level likelihood metrics used in language modeling
columns:
- Metric
- Formula
- Tokenizer invariant?
rows:
- cells:
  - Mean NLL (nats/token)
  - -(1 / T_active) * sum over active t of log P(y_t | x_<=t)
  - No; changes with scored token count
  text: Direct optimization objective used for backpropagation during pretraining. [src:jurafsky-slp3]
- cells:
  - Perplexity (PPL)
  - exp(mean NLL)
  - No; at equal sequence probability 0 < P < 1, more scored tokens give lower PPL
  text: Valid for comparing checkpoints or ablations that share the exact same tokenizer. Two tokenizations show equal perplexity when they score equally many tokens, or when `P = 1`. [src:jurafsky-slp3] [src:crosslingual-metrics]
- cells:
  - Bits per Byte (BPB)
  - (sum NLL / ln 2) / UTF-8 bytes
  - Invariant for the same text at equal sequence probability; byte-normalized
  text: Normalizes total base-2 negative log-likelihood by raw UTF-8 byte count; changing the tokenizer still changes BPB when the model assigns a different sequence probability. [src:d2l]
```

## The trap

Comparing raw validation perplexity across different tokenizers on the same text is invalid because splitting into more scored tokens lowers perplexity at equal sequence probability `0 < P < 1`, conflating token count with model quality; [src:d2l] [src:crosslingual-metrics] bits per byte (BPB) divides total sequence NLL by the shared UTF-8 byte count (`NLL_total / (N_bytes * ln(2))`), yielding equal BPB whenever total sequence NLL is equal. [src:d2l] [src:pile]

## Quick checks

```quarry-quick
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/uniform-model-ppl
  q: At random initialization with zero logits (`z_v = 0` for all `v`) over vocabulary size `V = 50,000`, what are the expected initial cross-entropy loss `L` and perplexity `PPL`?
  a: '`L = ln(50,000) ~= 10.82` nats and `PPL = exp(ln(50,000)) = 50,000`.'
  why: Uniform probabilities assign `1 / V` to every target token, making `-ln(1 / V) = ln(V)` and `exp(L) = V`, which serves as a standard sanity check at training step 0.
  cite: d2l-gpt
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/ppl-vs-bpb-comparison
  q: Model A (32k vocab) achieves validation PPL 9.0 while Model B (128k vocab) achieves validation PPL 11.0 on the same raw text corpus. Can you conclude Model A assigns higher probability to the text?
  a: No. Vocabulary sizes alone do not establish each model's scored token count on the corpus. Compare each model's total NLL (`scored_tokens * ln(PPL)`), or divide those totals by the same raw UTF-8 byte count times `ln(2)` to obtain BPB; lower BPB corresponds to higher likelihood for the scored encoding.
  why: Perplexity equals `exp(total_NLL / scored_tokens)`, so two models with different scored token counts can order differently on raw PPL than on total sequence NLL or BPB.
  cite: jurafsky-slp3
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/next-token-cross-entropy-and-perplexity/teacher-forcing-parallelism
  q: Why can a causal decoder compute all `T - 1` next-token losses in a single forward pass during training, unlike autoregressive inference?
  a: Teacher forcing supplies all ground-truth prefix tokens up front and uses a lower-triangular causal mask so each position `t` attends only to `<= t` simultaneously.
  why: During inference, token `x_(t+1)` is unknown until step `t` finishes, forcing sequential one-token-at-a-time generation.
  cite: jurafsky-slp3
```
