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
  - id: cs336
    publisher: Stanford University
    title: 'CS336 Assignment 4 (data): Filtering Language Modeling Data'
    url: https://raw.githubusercontent.com/stanford-cs336/assignment4-data/0555bea66369872d912652debf10b115ca0688c8/cs336_assignment4_data.pdf
    accessed: "2026-12-24"
    license: MIT
  - id: fineweb
    publisher: NeurIPS / arXiv
    title: 'The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale'
    url: https://arxiv.org/pdf/2406.17557
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: lee-dedup
    publisher: ACL / arXiv
    title: Deduplicating Training Data Makes Language Models Better
    url: https://arxiv.org/pdf/2107.06499
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "4 Methods for Identifying Duplicates"
  - id: dolma
    publisher: Allen Institute for AI / arXiv
    title: 'Dolma: an Open Corpus of Three Trillion Tokens for Language Model Pretraining Research'
    url: https://arxiv.org/pdf/2402.00159
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: textreuse
    publisher: rOpenSci
    title: 'textreuse documentation: Probability that a candidate pair will be detected with LSH'
    url: https://docs.ropensci.org/textreuse/reference/lsh_probability.html
    accessed: "2026-12-24"
    license: MIT
  - id: lshbloom
    publisher: arXiv
    title: 'LSHBloom: Internet-Scale Text Deduplication'
    url: https://arxiv.org/pdf/2411.04257
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: brown-gpt3
    publisher: NeurIPS / arXiv
    title: Language Models are Few-Shot Learners
    url: https://arxiv.org/pdf/2005.14165
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "2.2 Training Dataset"
  - id: olmo2
    publisher: Allen Institute for AI / arXiv
    title: "2 OLMo 2 Furious"
    url: https://arxiv.org/pdf/2501.00656
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: llama3
    publisher: Meta / arXiv
    title: The Llama 3 Herd of Models
    url: https://arxiv.org/pdf/2407.21783
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.4.3 Annealing"
  - id: krell-packing
    publisher: arXiv
    title: 'Efficient Sequence Packing without Cross-contamination: Accelerating Large Language Models without Impacting Performance'
    url: https://arxiv.org/pdf/2107.02027
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: joulin-fasttext
    publisher: arXiv
    title: Bag of Tricks for Efficient Text Classification
    url: https://arxiv.org/pdf/1607.01759
    accessed: "2026-12-25"
    license: arXiv non-exclusive distribution license 1.0
  - id: pile
    publisher: EleutherAI / arXiv
    title: 'The Pile: An 800GB Dataset of Diverse Text for Language Modeling'
    url: https://arxiv.org/pdf/2101.00027
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Corpus filtering, deduplication, and data mixes

## In plain words

Web-scale pretraining corpora (such as Common Crawl dumps totaling petabytes of HTML) contain navigation boilerplate, machine-generated text, duplicated templates, and sensitive personal information. [src:fineweb] [src:cs336] [src:lee-dedup] A multi-stage **curation pipeline** extracts main text from HTML, runs language identification, applies **heuristic filters** (document length bounds, symbol-to-word ratios, ellipsis/repetition thresholds), removes exact and near-duplicate copies, scrubs PII patterns (emails, phone numbers, IP addresses), and scores remaining documents with lightweight **model-based quality classifiers** (such as fastText classifiers trained on curated reference text). [src:cs336] [src:fineweb]

Web snapshots repeat identical articles, license headers, and template pages thousands of times. [src:cs336] [src:lee-dedup] [src:dolma] **Exact deduplication** matches whole documents by their hashes (often kept in a Bloom filter, which saves memory but now and then drops a unique document as a false match) or repeated substrings with a suffix array, and collapses the identical copies. [src:fineweb] [src:dolma] [src:lee-dedup] **Near-duplicate detection** represents each document as a set of `k`-word n-grams, here called **shingles** (such as `k = 5`), measures overlap via **Jaccard similarity** `J(A, B) = |A cap B| / |A cup B|`, and applies **MinHash Locality-Sensitive Hashing (LSH)** to hash each document's shingle set into `n_h = b * r` minimum hash values, one per independent hash function, with the same functions for every document. They are partitioned into `b` bands of `r` rows (`b * r` hash values for each of `M` documents plus candidate verification, versus all-pairs comparisons, whose number grows with `M^2`). [src:cs336] [src:lee-dedup] [src:lshbloom] Two documents with Jaccard similarity `s` collide in at least one band with probability `P(candidate) = 1 - (1 - s^r)^b`, with heuristic S-curve threshold `(1 / b)^(1 / r)` [src:textreuse] (for `b, r > 1`, the exact inflection point of the curve is `((r - 1) / (b * r - 1))^(1 / r)`).

After filtering and deduplication, pretraining combines sources (web text, source code, math, academic articles, books) according to an explicit **data mixture** weight vector, [src:brown-gpt3] [src:dolma] [src:llama3] often shifting the training sampling mixture over a phase (**mid-training annealing**), commonly increasing weights on selected high-quality code, math, or technical text as the learning rate falls to zero at the end of the run. [src:olmo2] [src:llama3]

## Picture

```quarry-visual
caption: Raw web crawls pass through text extraction, language and heuristic filtering, exact and MinHash LSH deduplication, PII redaction and classifier scoring, and domain mixture sampling. [src:fineweb] [src:cs336] [src:brown-gpt3]
alt: 'Left-to-right pipeline flowchart: Raw HTML Crawl -> Text Extract -> Language ID and Heuristics -> Exact and MinHash LSH Dedup -> PII Scrub and Quality Classifier -> Domain Mix Packing.'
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
  alt: 'Left-to-right pipeline flowchart: Raw HTML Crawl -> Text Extract -> Language ID and Heuristics -> Exact and MinHash LSH Dedup -> PII Scrub and Quality Classifier -> Domain Mix Packing.'
```

![Left-to-right pipeline flowchart: Raw HTML Crawl -> Text Extract -> Language ID and Heuristics -> Exact and MinHash LSH Dedup -> PII Scrub and Quality Classifier -> Domain Mix Packing.](./assets/diagrams/corpus-filtering-deduplication-and-data-mixes-picture-1.svg)

## Why it works

Repeated documents spend training time on duplicate token sequences, raise the rate at which a model emits memorized text, and leave some kinds of text over-represented. [src:lee-dedup] Once the copies are gone, the sampling schedule decides how often each source repeats: GPT-3 read two of its datasets less than once and the other three between 1.9 and 3.4 times. [src:brown-gpt3]

## The rule

Run extraction, language ID, and rule-based heuristic filters before deduplication and model classifiers, [src:fineweb] select MinHash LSH `(b, r)` parameters from candidate probability `1 - (1 - s^r)^b` and heuristic threshold `(1 / b)^(1 / r)`, [src:textreuse] and remove documents containing held-out benchmark exact or n-gram overlaps from training shards. [src:brown-gpt3] [src:dolma]

## How to do it

1. Strip HTML markup and filter by language probability and fast rule checks (word counts, mean word length, lines that end in an ellipsis). [src:cs336]
2. Remove exact URL and document-hash duplicates, plus repeated boilerplate substrings across documents. [src:dolma] [src:llama3]
3. Tokenize documents into `k`-shingles, compute `b * r` MinHash values per document with the same `b * r` independent hash functions for all of them, hash each band of `r` values into buckets, compute exact Jaccard similarity on colliding candidate pairs first, and when a pair exceeds the similarity cutoff, keep one document of each cluster of duplicates and remove the others. [src:cs336]
4. Redact structured PII strings (emails, phone numbers, IP addresses) and score remaining documents with a fast linear/n-gram quality classifier. [src:cs336] [src:joulin-fasttext]
5. Run benchmark decontamination (checking exact and n-gram overlap against held-out evaluation sets) to remove contaminated documents before training. [src:brown-gpt3] [src:dolma]
6. Sample tokenized shards into fixed-length context packs separated by `<eos>` delimiters with block-diagonal attention masks at document boundaries according to configured domain weights, and track per-domain epoch counts. When documents are to be trained independently, also leave out of the loss the target that would predict the first token of the next document. [src:krell-packing] [src:brown-gpt3] [src:cs336]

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
  text: Changing one word between documents A and B reduces exact 3-shingle Jaccard overlap to `0.5000`, while unrelated document C has `0.0000` overlap. With `b = 20` bands of `r = 5` hashes (`100` total hashes, heuristic threshold `(1/20)^(1/5) ~= 0.55`, exact inflection `(4/99)^(1/5) ~= 0.53`), LSH surfaces a pair at `s = 0.8` with probability `0.9996`, a pair at `s = 0.5` with `0.4701`, and a pair at `s = 0.2` with `0.0064`.
```

## Trace

```quarry-trace
caption: Track what each curation stage removes and its computational scaling
columns:
- Pipeline stage
- Target artifact removed
- Compute scaling
rows:
- cells:
  - Heuristic + Lang ID filters
  - Non-target languages, gibberish, extreme line repetition
  - One pass over M documents (scales with scanned text length)
  text: Runs before deduplication and classifier stages, reducing the number of documents entering later stages. [src:fineweb]
- cells:
  - Exact + MinHash LSH dedup
  - Identical mirrors, syndicated articles, near-duplicate templates
  - O(M * b * r) band hashing of precomputed signatures (plus text scan, signature creation, and candidate checks)
  text: '`O(M * b * r)` counts hashing the `b` bands of `r` values in each precomputed signature into buckets rather than comparing all `M(M - 1) / 2` pairs; [src:cs336] [src:lshbloom] total deduplication cost also includes reading text, computing signatures, and checking candidates, whose number depends on how many documents collide. [src:cs336]'
- cells:
  - Model quality scoring + Decontamination
  - Low-signal web pages and overlapping test-set n-grams
  - One pass over M documents (classifier + n-gram lookup)
  text: Shapes the final domain mix and audits evaluation-benchmark overlap. [src:fineweb] [src:brown-gpt3]
```

## The trap

Fitting a quality filter to a narrow single source (such as Wikipedia alone) discards text that differs too much from that source, which severely limits the diversity of the corpus. [src:pile] When packed documents are to be trained independently, `<eos>` delimiters are not enough: they mark where a document ends but do not mask attention to the documents before it, which takes block-diagonal document masks. Those masks in turn do not remove the target that asks one document to predict the first token of the next; the loss mask has to do that. [src:krell-packing] [src:cs336]

## Quick checks

```quarry-quick
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/lsh-band-probability
  q: In MinHash LSH with `b = 10` bands and `r = 4` rows per band, what is the probability that two documents with Jaccard similarity `s = 0.5` become a candidate pair?
  a: '`1 - (1 - 0.5^4)^10 = 1 - (1 - 0.0625)^10 = 1 - (0.9375)^10 ~= 0.4755`.'
  why: All `r = 4` hashes in one band agree with probability `s^r = 0.0625`, so at least one of `b = 10` independent bands matches with probability `1 - (1 - s^r)^b`.
  cite: textreuse
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/dedup-exact-vs-fuzzy
  q: Why do pretraining pipelines combine exact substring deduplication with MinHash LSH instead of using exact document hashing alone?
  a: Exact document hashing misses syndicated pages differing by a timestamp, banner, or comment count, whereas MinHash catches near-duplicates and substring deduplication removes repeated headers shared inside otherwise distinct pages.
  why: Web pages frequently share large verbatim spans while differing by small metadata edits.
  cite: lee-dedup
- id: transformers-and-llms/pretraining-objectives-data-and-scaling-laws/corpus-filtering-deduplication-and-data-mixes/midtraining-annealing-purpose
  q: What is mid-training data annealing in a pretraining schedule?
  a: Changing the training sampling mixture over a phase, commonly increasing the proportion of selected high-quality code, math, or technical text as the learning rate falls to zero at the end of the run.
  why: Reweighting during learning-rate decay shifts late-stage parameter updates toward selected target distributions without retraining from scratch.
  cite: olmo2
```
