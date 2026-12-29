---
id: d67b5694-2790-598f-94fe-b0f42767d5a7
slug: bpe-wordpiece-and-subword-tokenization
title: BPE, WordPiece, and subword tokenization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/bpe-wordpiece-and-subword-tokenization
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
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch, Assignment 1 (basics): Building a Transformer LM'
    url: https://raw.githubusercontent.com/stanford-cs336/assignment1-basics/a158843b20107949f1a8d7df1b05cd33b9166712/cs336_assignment1_basics.pdf
    accessed: "2026-12-24"
    license: MIT
  - id: cs336-lecture-3
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch, Lecture 3: Everything you didn''t want to know about LM architecture and hyperparameters'
    url: https://raw.githubusercontent.com/stanford-cs336/lectures/de53a9f979a6ee35f7d13a5e1aadee5ea1afc58e/lecture_03.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: What are typical vocabulary sizes?
  - id: sennrich-bpe
    publisher: ACL / arXiv
    title: Neural Machine Translation of Rare Words with Subword Units
    url: https://arxiv.org/pdf/1508.07909
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "3.2 Byte Pair Encoding (BPE)"
  - id: kudo-unigram
    publisher: ACL / arXiv
    title: 'Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates'
    url: https://arxiv.org/pdf/1804.10959
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.2 Unigram language model"
  - id: hf-docs
    publisher: Hugging Face
    title: 'Transformers Documentation: Tokenization algorithms'
    url: https://huggingface.co/docs/transformers/tokenizer_summary
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: hf-llm-course
    publisher: Hugging Face
    title: 'LLM Course, chapter 2: Behind the pipeline'
    url: https://huggingface.co/learn/llm-course/chapter2/2
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Preprocessing with a tokenizer
  - id: hf-llm-course-normalization
    publisher: Hugging Face
    title: 'LLM Course, chapter 6: Normalization and pre-tokenization'
    url: https://huggingface.co/learn/llm-course/chapter6/4
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 8.2: From Text to Tokens'
    url: https://d2l.ai/chapter_recurrent-neural-networks/text-sequence.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-kv-cache
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.3: The KV Cache and Cache Reduction'
    url: https://d2l.ai/chapter_transformers/kv-cache.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-softmax-cost
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 18.2: Approximate Training'
    url: https://d2l.ai/chapter_natural-language-processing-pretraining/approx-training.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# BPE, WordPiece, and subword tokenization

## In plain words

Language models operate on integer sequences rather than raw strings. Character vocabularies keep the table small while producing long sequences; whole-word vocabularies shorten sequences while leaving unseen words out-of-vocabulary. [src:d2l] **Subword tokenization** balances sequence length and vocabulary size `V` (often 32,000 to 256,000 entries) by keeping common words intact and splitting rare strings into reusable pieces. [src:d2l] [src:hf-docs] [src:cs336-lecture-3]

Three subword training algorithms are in common use. **Byte-Pair Encoding (BPE)** initializes with base characters or all 256 byte values and repeatedly merges the most frequent adjacent symbol pair until reaching target size `V`; byte-level BPE encodes any UTF-8 byte sequence without unknown tokens. **WordPiece** uses a similar greedy merge loop, and Hugging Face's documentation scores each candidate pair `(a, b)` by `count(ab) / (count(a) * count(b))`, which favors strongly co-occurring pieces. [src:hf-docs] **Unigram LM** starts with a large candidate seed vocabulary and iteratively prunes entries that yield the smallest increase in corpus negative log-likelihood under an Expectation-Maximization model, selecting segmentations via Viterbi decoding. [src:kudo-unigram]

After mapping a string to token IDs `t_1, ..., t_T`, the model performs a row lookup into an **embedding matrix** `E` of shape `(V, d_model)`, producing input tensor `X` of shape `(T, d_model)`. At the output layer, a linear **unembedding** projection `W_U` of shape `(d_model, V)` maps final hidden states to vocabulary logits; many architectures set `W_U = E^T` (**weight tying**) to share `V * d_model` parameters between input lookup and output projection. [src:jurafsky-slp3]

## Picture

```quarry-visual
caption: Raw UTF-8 text passes through pre-tokenization, subword segmentation, integer vocabulary IDs, and an embedding table lookup. [src:hf-docs] [src:cs336]
alt: Left-to-right flowchart from UTF-8 text to Pre-tokenize, BPE or Unigram segmentation, Token IDs t_1..t_T, and Embedding matrix E of shape V by d_model yielding X of shape T by d_model.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[UTF-8 text] --> B[Pre-tokenize]
        B --> C[BPE or Unigram]
        C --> D[Token IDs t_1..t_T]
        D --> E[Lookup E V x d]
        E --> F[Tensor X T x d]
    title: Text to embedding tensor pipeline
  alt: Left-to-right flowchart from UTF-8 text to Pre-tokenize, BPE or Unigram segmentation, Token IDs t_1..t_T, and Embedding matrix E of shape V by d_model yielding X of shape T by d_model.
```

![Left-to-right flowchart from UTF-8 text to Pre-tokenize, BPE or Unigram segmentation, Token IDs t_1..t_T, and Embedding matrix E of shape V by d_model yielding X of shape T by d_model.](./assets/diagrams/bpe-wordpiece-and-subword-tokenization-picture-1.svg)

## Why it works

Longer token sequences raise attention compute (`O(T^2)`) and KV-cache memory (`O(T)`). A larger vocabulary adds a row of `d_model` parameters per entry to `E` and a column to an untied `W_U`, and every output softmax does `O(V)` work. [src:jurafsky-slp3] [src:d2l-kv-cache] [src:d2l-softmax-cost]

## The rule

Freeze the trained tokenizer: keep its vocabulary, segmentation rules or scores (for example BPE merge tables or Unigram piece scores), and special-token IDs (`<bos>`, `<eos>`, role delimiters) the same from pretraining to inference, and budget `V * d_model` parameters for each untied embedding table. [src:d2l] [src:hf-llm-course] [src:jurafsky-slp3]

## How to do it

1. Cut out reserved control markers such as `<bos>` first, so that each stays one token. Normalize the text between them if your design calls for it (for example with NFKC), and apply a regex pre-tokenizer that bounds merges at whitespace, punctuation, and digit runs. A byte-level tokenizer then encodes each resulting piece as UTF-8 bytes. [src:cs336] [src:hf-llm-course-normalization] [src:d2l]
2. Give the control markers fixed IDs outside the merge loop, so that training never merges them with ordinary text. [src:cs336]
3. Count adjacent symbol pair frequencies across the training corpus, replace occurrences of the highest-frequency pair `(a, b)` with merged symbol `ab`, record `(a, b) -> ab` in an ordered merge table, and recount pairs iteratively until reaching vocabulary size `V`. [src:sennrich-bpe] [src:cs336]
4. Measure the tokenizer's fertility (average tokens per word) and its bytes per token across English, non-Latin scripts, and source code before locking `V`. [src:d2l]
5. Apply the frozen merge table (or segmentation model) to split input text into subword pieces, map each piece to its integer vocabulary ID in `0..V-1`, and index embedding matrix `E` of shape `(V, d_model)` with those IDs to produce input matrix `X` of shape `(T, d_model)`. [src:d2l] [src:jurafsky-slp3]

## Worked example

```quarry-example
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/bpe-wordpiece-and-subword-tokenization/bpe-merge-and-lookup
  title: Run three BPE merges on a toy corpus and look up token embeddings
  code: |
    import numpy as np
    from collections import Counter

    words = ["low", "low", "lower", "lowest", "newer", "wider"]
    seqs = [list(w) + ["</w>"] for w in words]
    vocab = sorted({tok for seq in seqs for tok in seq})

    for step in range(1, 4):
        pairs = Counter()
        for seq in seqs:
            for i in range(len(seq) - 1):
                pairs[(seq[i], seq[i + 1])] += 1
        best_pair, count = max(pairs.items(), key=lambda kv: (kv[1], kv[0]))
        merged = best_pair[0] + best_pair[1]
        vocab.append(merged)
        new_seqs = []
        for seq in seqs:
            out, i = [], 0
            while i < len(seq):
                if i + 1 < len(seq) and (seq[i], seq[i + 1]) == best_pair:
                    out.append(merged)
                    i += 2
                else:
                    out.append(seq[i])
                    i += 1
            new_seqs.append(out)
        seqs = new_seqs
        print(f"step {step}: merge {best_pair} -> {repr(merged)} (count={count})")

    vocab = sorted(vocab)
    tok_to_id = {tok: idx for idx, tok in enumerate(vocab)}
    ids = [tok_to_id[tok] for tok in seqs[2]]
    rng = np.random.default_rng(7)
    E = np.round(rng.normal(0.0, 0.5, size=(len(vocab), 4)), 3)
    print("lower tokens:", seqs[2])
    print("lower ids:", ids)
    print("embedding table shape:", E.shape, "lookup shape:", E[ids].shape)
  stdin: ""
  output: |
    step 1: merge ('o', 'w') -> 'ow' (count=4)
    step 2: merge ('l', 'ow') -> 'low' (count=4)
    step 3: merge ('r', '</w>') -> 'r</w>' (count=3)
    lower tokens: ['low', 'e', 'r</w>']
    lower ids: [5, 2, 10]
    embedding table shape: (14, 4) lookup shape: (3, 4)
  text: Starting from the 11-symbol base alphabet, the loop merges three pairs and appends `'ow'`, `'low'`, and `'r</w>'`, which grows the vocabulary to 14 entries, reducing `'lower'` from six symbols to three tokens `['low', 'e', 'r</w>']` mapped to IDs `[5, 2, 10]` and a `(3, 4)` embedding slice.
```

## Trace

```quarry-trace
caption: Compare the three standard subword tokenization algorithms [src:hf-docs]
columns:
- Algorithm
- Selection criterion
- Encoding or segmentation rule
rows:
- cells:
  - Byte-level BPE
  - Highest adjacent pair frequency
  - Replay ordered merge rules greedily
  text: 'Merge order is deterministic at inference: omitting an early merge rule can force later merges to fall back to shorter pieces. [src:d2l]'
- cells:
  - WordPiece
  - Maximizes count(ab) / (count(a) * count(b))
  - Longest-match-first from left to right
  text: In Hugging Face's description, the score favors pairs whose joint frequency exceeds what independent frequencies predict. [src:hf-docs]
- cells:
  - Unigram LM
  - Prunes tokens with lowest NLL increase
  - Viterbi highest-probability segmentation
  text: Assigns probabilities to subwords and supports subword regularization by sampling splits. [src:kudo-unigram]
```

## The trap

Applying BPE without digit-splitting or whitespace regex rules can merge multi-digit numbers (`202` + `6` vs `20` + `26`) inconsistently and learn tokens that run across word boundaries (`'of the '`). [src:d2l] Do not switch or edit the tokenizer after pretraining: new text has to be split and numbered as the pretraining text was, and each row of `E` belongs to one token of that vocabulary. [src:hf-llm-course] [src:jurafsky-slp3]

## Quick checks

```quarry-quick
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/bpe-wordpiece-and-subword-tokenization/embedding-param-count
  q: A decoder model has vocabulary size `V = 50,000`, hidden width `d_model = 4,096`, and untied input and output embeddings. How many parameters do `E` and `W_U` hold together?
  a: '`2 * 50,000 * 4,096 = 409,600,000` parameters (409.6 million).'
  why: Each matrix has shape `(V, d_model)` or `(d_model, V)`, so untied input and output projections store `2 * V * d_model` weights.
  cite: cs336
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/bpe-wordpiece-and-subword-tokenization/byte-bpe-unk
  q: Why does byte-level BPE require no `<unk>` token when given unseen Unicode emoji or rare scripts?
  a: Its base alphabet covers all 256 single-byte values, so any valid UTF-8 byte stream decomposes into known base tokens.
  why: Even when no multi-byte merge applies, the tokenizer falls back to raw UTF-8 byte tokens present in the initial vocabulary.
  cite: hf-docs
- id: transformers-and-llms/tokenization-embeddings-and-attention-mechanics/bpe-wordpiece-and-subword-tokenization/bpe-vs-unigram-direction
  q: How does Unigram LM vocabulary construction move in the opposite direction of BPE?
  a: BPE builds bottom-up by merging pairs from a small base alphabet, whereas Unigram LM prunes top-down from a large initial candidate vocabulary.
  why: Unigram LM drops subwords whose removal causes the smallest corpus log-likelihood loss until reaching size `V`.
  cite: hf-docs
```
