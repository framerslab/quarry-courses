---
id: bc71056d-7261-56da-9a22-cac5036aa0ba
slug: corpus-filtering-deduplication-and-data-mixes
title: Corpus filtering, deduplication, and data mixes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: lee-dedup
    publisher: ACL / arXiv
    title: Deduplicating Training Data Makes Language Models Better
    url: https://arxiv.org/abs/2107.06499
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs336
    publisher: Stanford University
    title: 'CS336: Language Modeling from Scratch'
    url: https://cs336.stanford.edu/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs224n
    publisher: Stanford University
    title: 'CS224n: Pretraining Data and Evaluation Lecture Notes'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: hf-llm-course
    publisher: Hugging Face
    title: 'Hugging Face LLM Course: Datasets and Pretraining Curations'
    url: https://huggingface.co/learn/llm-course
    accessed: "2026-12-10"
    license: Apache-2.0
---

# Corpus filtering, deduplication, and data mixes

## In plain words

Web-scale pretraining corpora (such as Common Crawl dumps totaling petabytes of HTML) contain navigation boilerplate, machine-generated spam, duplicated templates, and sensitive personal information. A multi-stage **curation pipeline** extracts main text from HTML, runs language identification, applies **heuristic filters** (document length bounds, symbol-to-word ratios, ellipsis/repetition thresholds), removes exact and near-duplicate copies, scrubs PII patterns (emails, phone numbers, IP addresses), and scores remaining documents with lightweight **model-based quality classifiers** (such as fastText classifiers trained on curated reference text). [src:cs336] [src:cs224n]

Web snapshots repeat identical articles, license headers, and template pages thousands of times. **Exact deduplication** hashes normalized documents or sliding substrings (using suffix arrays or Bloom filters) to collapse identical copies. **Near-duplicate detection** represents each document as a set of `k`-word **shingles** (such as `k = 5`), measures overlap via **Jaccard similarity** `J(A, B) = |A cap B| / |A cup B|`, and applies **MinHash Locality-Sensitive Hashing (LSH)** to hash each document's shingle set into `n_h = b * r` minimum hash values partitioned into `b` bands of `r` rows (`O(M * b * r)` signature hashing plus candidate verification across `M` documents, versus `O(M^2)` all-pairs comparisons). Two documents with Jaccard similarity `s` collide in at least one band with probability `P(candidate) = 1 - (1 - s^r)^b`, with heuristic S-curve threshold `(1 / b)^(1 / r)` (for `b, r > 1`, the exact inflection point of the curve is `((r - 1) / (b * r - 1))^(1 / r)`). [src:lee-dedup] [src:cs336]

After filtering and deduplication, pretraining combines sources (web text, source code, math, academic articles, books) according to an explicit **data mixture** weight vector, often shifting the training sampling mixture over a phase (**mid-training annealing**), commonly increasing weights on selected high-density technical, code, math, or long-context corpora as the learning rate falls (such as during the final decay steps). [src:cs336] [src:hf-llm-course]

## Picture

```quarry-visual
caption: Raw web crawls pass through text extraction, language and heuristic filtering, exact and MinHash LSH deduplication, PII redaction and classifier scoring, and domain mixture sampling. [src:cs336] [src:lee-dedup]
alt: 'Left-to-right pipeline flowchart: Raw HTML Crawl -> Text Extract -> Language ID and Heuristics -> Exact and MinHash LSH Dedup -> PII Scrub and Quality Classifier -> Domain Mix Packing. [src:cs336] [src:lee-dedup]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Raw HTML Crawl] --> B[Text Extraction]
        B --> C[Lang ID + Heuristics]
        C --> D[Exact + MinHash LSH Dedup]
        D --> E[PII Scrub + Classifier]
        E --> F[Domain Mix Packing]
    title: Pretraining corpus curation pipeline
  alt: 'Left-to-right pipeline flowchart: Raw HTML Crawl -> Text Extract -> Language ID and Heuristics -> Exact and MinHash LSH Dedup -> PII Scrub and Quality Classifier -> Domain Mix Packing. [src:cs336] [src:lee-dedup]'
```

![Left-to-right pipeline flowchart: Raw HTML Crawl -> Text Extract -> Language ID and Heuristics -> Exact and MinHash LSH Dedup -> PII Scrub and Quality Classifier -> Domain Mix Packing.](./assets/diagrams/corpus-filtering-deduplication-and-data-mixes-picture-1.svg)

## Why it works

Repeated documents allocate training FLOPs to duplicate token sequences, raise verbatim repetition rates of boilerplate text, and alter effective per-domain sampling frequencies relative to nominal shard weights; deduplicating before mixture sampling ties each domain's repetition count to the configured sampling schedule rather than crawl duplication. [src:lee-dedup] [src:cs336]

## The rule

Run extraction, language ID, and rule-based heuristic filters before deduplication and model classifiers, select MinHash LSH `(b, r)` parameters from candidate probability `1 - (1 - s^r)^b` and heuristic threshold `(1 / b)^(1 / r)` (exact inflection `((r - 1) / (b * r - 1))^(1 / r)` for `b, r > 1`), and remove documents containing held-out benchmark exact or n-gram overlaps from training shards. [src:lee-dedup] [src:cs336]

## How to do it

1. Strip HTML markup and filter by language probability and fast rule checks (word counts, mean word length, duplicate line ratios). [src:cs336]
2. Remove exact URL and document-hash duplicates, plus repeated boilerplate substrings across documents. [src:lee-dedup]
3. Tokenize documents into `k`-shingles, compute `b * r` MinHash values per document, hash each band of `r` values into buckets, compute exact Jaccard similarity on colliding candidate pairs first, and when a pair exceeds the similarity cutoff, retain one canonical document (for example the earliest crawl timestamp or longest non-boilerplate copy, since classifier quality scoring runs in the next stage) and remove the duplicate copies. [src:cs336]
4. Redact structured PII strings (emails, phone numbers, IP addresses) and score remaining documents with a fast linear/n-gram quality classifier. [src:cs336]
5. Run benchmark decontamination (checking exact and n-gram overlap against held-out evaluation sets) to remove contaminated documents before model subword tokenization. [src:cs336]
6. Sample tokenized shards into fixed-length context packs separated by `<eos>` delimiters with block-diagonal attention masks at document boundaries according to configured domain weights, and track per-domain epoch counts. [src:hf-llm-course]

## Worked example

```quarry-example
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/shingle-jaccard-and-lsh-curve
  title: Compute 3-shingle Jaccard overlap and MinHash LSH band collision probabilities
  code: |
    import numpy as np

    def shingles(text, k=3):
        words = text.lower().split()
        return {tuple(words[i:i + k]) for i in range(len(words) - k + 1)}

    doc_a = "the transformer decoder applies causal self attention to every token position"
    doc_b = "the transformer decoder applies causal self attention to each token position"
    doc_c = "gradient descent updates model weights along the negative loss gradient"

    sa, sb, sc = shingles(doc_a), shingles(doc_b), shingles(doc_c)
    j_ab = len(sa & sb) / len(sa | sb)
    j_ac = len(sa & sc) / len(sa | sc)

    print(f"Exact 3-shingle Jaccard(A, B) = {j_ab:.4f}")
    print(f"Exact 3-shingle Jaccard(A, C) = {j_ac:.4f}")

    b, r = 20, 5
    print(f"LSH candidate probability (b={b}, r={r}, b*r={b*r} hashes):")
    for s in [0.2, 0.5, 0.8]:
        p_cand = 1.0 - (1.0 - s ** r) ** b
        print(f"  Jaccard s={s:.1f} -> P(candidate) = {p_cand:.4f}")
  stdin: ""
  output: |
    Exact 3-shingle Jaccard(A, B) = 0.5000
    Exact 3-shingle Jaccard(A, C) = 0.0000
    LSH candidate probability (b=20, r=5, b*r=100 hashes):
      Jaccard s=0.2 -> P(candidate) = 0.0064
      Jaccard s=0.5 -> P(candidate) = 0.4701
      Jaccard s=0.8 -> P(candidate) = 0.9996
  text: Changing one word between documents A and B reduces exact 3-shingle Jaccard overlap to `0.5000`, while unrelated document C has `0.0000` overlap. With `b = 20` bands of `r = 5` hashes (`100` total hashes, heuristic threshold `(1/20)^(1/5) ~= 0.55`, exact inflection `(4/99)^(1/5) ~= 0.53`), LSH surfaces a pair at `s = 0.8` with probability `0.9996`, a pair at `s = 0.5` with `0.4701`, and a pair at `s = 0.2` with `0.0064`. [src:lee-dedup] [src:cs336]
```

## Trace

```quarry-trace
caption: Track what each curation stage removes and its computational scaling [src:cs336] [src:lee-dedup]
columns:
- Pipeline stage
- Target artifact removed
- Compute scaling
rows:
- cells:
  - Heuristic + Lang ID filters
  - Non-target languages, gibberish, extreme line repetition
  - One pass over M documents (scales with scanned text length)
  text: Runs before deduplication and classifier stages, reducing the number of documents entering later stages. [src:cs336]
- cells:
  - Exact + MinHash LSH dedup
  - Identical mirrors, syndicated articles, near-duplicate templates
  - O(M * b * r) band hashing of precomputed signatures (plus text scan, signature creation, and candidate checks)
  text: '`O(M * b * r)` counts hashing the `b` bands of `r`-row precomputed signatures into buckets rather than comparing all `M(M - 1) / 2` pairs; total deduplication cost also includes reading text, computing signatures, and checking candidates, which can degrade if many documents collide in one bucket. [src:lee-dedup]'
- cells:
  - Model quality scoring + Decontamination
  - Low-signal web pages and overlapping test-set n-grams
  - One pass over M documents (classifier + n-gram lookup)
  text: Shapes the final domain mix and audits evaluation-benchmark overlap. [src:cs336]
```

## The trap

Fitting a quality classifier against a narrow single source (such as Wikipedia alone) silently discards valid source code, dialogue, math proofs, and regional dialects whose surface statistics differ from encyclopedia prose. Packing multiple unrelated documents into one sequence requires `<eos>` delimiters to mark document endings and cross-document attention mask resets (block-diagonal document masks) to block causal attention across document boundaries, because `<eos>` tokens alone do not mask attention to preceding documents. [src:cs336] [src:cs224n]

## Quick checks

```quarry-quick
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/lsh-band-probability
  q: In MinHash LSH with `b = 10` bands and `r = 4` rows per band, what is the probability that two documents with Jaccard similarity `s = 0.5` become a candidate pair?
  a: '`1 - (1 - 0.5^4)^10 = 1 - (1 - 0.0625)^10 = 1 - (0.9375)^10 ~= 0.4755`.'
  why: All `r = 4` hashes in one band agree with probability `s^r = 0.0625`, so at least one of `b = 10` independent bands matches with probability `1 - (1 - s^r)^b`.
  cite: cs336
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/dedup-exact-vs-fuzzy
  q: Why do pretraining pipelines combine exact substring deduplication with MinHash LSH instead of using exact document hashing alone?
  a: Exact document hashing misses syndicated pages differing by a timestamp, banner, or comment count, whereas MinHash catches near-duplicates and substring deduplication removes repeated headers shared inside otherwise distinct pages.
  why: Web pages frequently share large verbatim spans while differing by small metadata edits.
  cite: lee-dedup
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/midtraining-annealing-purpose
  q: What is mid-training data annealing in a pretraining schedule?
  a: Changing the training sampling mixture over a phase, commonly increasing the proportion of selected high-density technical, code, math, or long-context corpora as the learning rate falls (with the final decay steps as one common schedule).
  why: Reweighting during learning-rate decay shifts late-stage parameter updates toward selected target distributions without retraining from scratch.
  cite: cs336
```
