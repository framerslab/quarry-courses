---
id: f3e77f48-78b2-56ba-8cba-028174f42836
slug: chunking-and-hybrid-search
title: Chunking and BM25 hybrid search
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd Ed. Draft)'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: reddit-rag
    publisher: Reddit r/LocalLLaMA
    title: 'r/LocalLLaMA: RAG Embeddings Survey: Chunking, BM25 Hybrid Search & Reranker Settings'
    url: https://www.reddit.com/r/LocalLLaMA/comments/1kp558b/rag_embeddings_survey_what_are_your_chunking/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Chunking and BM25 hybrid search

## In plain words

**Structure-aware chunking** splits documents along headings, paragraphs, code blocks, or table boundaries with modest overlap and preserved metadata, indexing complete structural sections instead of fixed character slices. **Hybrid search** runs both **BM25** lexical scoring and dense vector similarity, then merges their ranked candidate lists through **Reciprocal Rank Fusion (RRF)**. [src:huyen-ai-eng] [src:jurafsky-slp3]

Fixed character splits slice right through tables, code functions, and sentences, detaching answers from their section headers. Prepending hierarchical context (such as document title and section heading) onto each chunk attaches document and section scope when a single passage is retrieved in isolation, while an overlap of roughly 10 to 15 percent repeats boundary text across neighboring chunks. [src:huyen-ai-eng] [src:reddit-rag]

Hybrid search executes a BM25 inverted-index query for exact term matches (such as error codes, part numbers, and names) alongside a dense vector query over embeddings, then feeds both ranked lists into one merge step. Because BM25 scores are unbounded while cosine scores lie between -1 and 1, merging raw values is brittle. Reciprocal Rank Fusion sums each candidate's rank scores from both retrievers and orders the merged pool with `sorted(..., reverse=True)`. [src:jurafsky-slp3] [src:reddit-rag]

## Picture

```quarry-visual
caption: BM25 lexical search and dense vector search merge via Reciprocal Rank Fusion. [src:huyen-ai-eng]
alt: 'Left-to-right flowchart: User query branches to BM25 lexical and Vector search; both flow into RRF fusion, which outputs Top-k chunks.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Q[User query] --> BM[BM25 lexical]
        Q --> Vec[Vector search]
        BM --> RRF[RRF fusion]
        Vec --> RRF
        RRF --> Top[Top-k chunks]
    title: BM25 + vector hybrid retrieval
  alt: 'Left-to-right flowchart: User query branches to BM25 lexical and Vector search; both flow into RRF fusion, which outputs Top-k chunks.'
```

![Left-to-right flowchart: User query branches to BM25 lexical and Vector search; both flow into RRF fusion, which outputs Top-k chunks.](./assets/diagrams/chunking-and-hybrid-search-picture-1.svg)

## Why it works

Dense embeddings smooth over exact strings like `ERR_TLS_CERT_EXPIRED` or SKU `AX-904`, whereas BM25 scores only overlapping query terms and assigns zero to documents sharing no tokens with the query. [src:jurafsky-slp3] Running both retrievers and fusing their rank lists with `1 / (60 + rank)` combines candidates using integer rank positions on a common formula rather than adding raw BM25 and cosine scores directly. [src:huyen-ai-eng] [src:reddit-rag]

## The rule

Split documents on structural boundaries (headings, paragraphs, tables) with contextual headers attached to each chunk, run both BM25 and dense retrieval, and combine rankings using Reciprocal Rank Fusion (`sum(1 / (k + rank))` with `k = 60`). [src:huyen-ai-eng] [src:jurafsky-slp3]

## How to do it

1. Parse source files by structure (markdown headings, HTML sections, PDF layout blocks) rather than slicing raw characters blindly. [src:huyen-ai-eng]
2. Target coherent chunk sizes (commonly 250 to 500 tokens depending on query granularity) with 10 to 15 percent overlap at paragraph boundaries. [src:reddit-rag]
3. Prepend document title and section breadcrumb text into each chunk and store `doc_id`, `chunk_id`, and `section` in metadata. [src:huyen-ai-eng]
4. Query both a BM25 inverted index and a dense vector index for the top 30 to 50 candidates each. [src:jurafsky-slp3]
5. Compute `score[d] += 1 / (60 + rank)` across both ranked lists and sort candidates in descending score order. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/rrf-hybrid-merge
  title: Fuse BM25 and vector rankings with Reciprocal Rank Fusion
  code: |-
    bm25 = ["doc_err", "doc_api", "doc_faq"]
    dense = ["doc_faq", "doc_err", "doc_blog"]
    k = 60

    scores: dict[str, float] = {}
    for ranked in (bm25, dense):
        for rank, doc_id in enumerate(ranked, start=1):
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank)

    ordered = sorted(scores.items(), key=lambda pair: pair[1], reverse=True)
    merged = [(doc_id, round(val, 4)) for doc_id, val in ordered]
    print(merged)
  stdin: ""
  output: |
    [('doc_err', 0.0325), ('doc_faq', 0.0323), ('doc_api', 0.0161), ('doc_blog', 0.0159)]
  text: Documents surfaced by both retrievers (`doc_err` and `doc_faq`) rise cleanly to the top, with `doc_err` edging ahead because rank 1 plus rank 2 (`0.0325`) beats rank 3 plus rank 1 (`0.0323`). [src:huyen-ai-eng]
```

## Trace

```quarry-trace
caption: Trace RRF contributions (`k = 60`) across BM25 and vector ranks [src:huyen-ai-eng]
columns:
- Document
- BM25 rank
- Vector rank
- RRF total
rows:
- cells:
  - '`doc_err`'
  - "1 (`1/61`)"
  - "2 (`1/62`)"
  - '`0.0325`'
  text: Strong lexical and semantic match wins top slot. [src:huyen-ai-eng]
- cells:
  - '`doc_faq`'
  - "3 (`1/63`)"
  - "1 (`1/61`)"
  - '`0.0323`'
  text: Top semantic match plus lexical hit places second. [src:huyen-ai-eng]
- cells:
  - '`doc_api`'
  - "2 (`1/62`)"
  - Absent
  - '`0.0161`'
  text: Appearing at rank 2 in only one list contributes `1/62` (`0.0161`), roughly half of a two-list score near `0.032`. [src:huyen-ai-eng]
- cells:
  - '`doc_blog`'
  - Absent
  - "3 (`1/63`)"
  - '`0.0159`'
  text: Lowest single-list rank finishes fourth. [src:huyen-ai-eng]
```

## The trap

Adding raw BM25 scores directly to cosine similarity scores breaks ranking because BM25 values routinely reach 12 or 25 while cosine values cap at 1, letting BM25 drown out vector hits completely. Use Reciprocal Rank Fusion or calibrated score normalization instead. [src:huyen-ai-eng] [src:jurafsky-slp3]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/qc-why-hybrid
  q: A user searches for exact error code `E_QUOTA_429` inside technical docs. Why might pure vector search miss it while hybrid search finds it?
  a: Dense embeddings blur rare literal tokens like error codes, whereas BM25 scores exact term matches highly.
  why: BM25 scores exact term occurrences from an inverted index while dense retrieval scores vector similarity between query and document embeddings, and RRF merges candidates from both ranked lists.
  cite: jurafsky-slp3
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/qc-chunk-headers
  q: Why should chunking prepend the document title and section heading to each split paragraph?
  a: A retrieved chunk stripped of its heading loses which product, year, or policy section pronouns like "it" refer to.
  why: Embedding and displaying contextual breadcrumbs inside each chunk attaches the document title and section heading to isolated text for both indexing and generation.
  cite: huyen-ai-eng
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/qc-rrf-benefit
  q: Why does Reciprocal Rank Fusion use rank positions rather than raw BM25 and cosine similarity scores?
  a: BM25 and cosine similarity have incompatible numerical scales, while ranks share a uniform scale across retrievers.
  why: Summing `1 / (k + rank)` takes integer rank positions from each retriever as its only inputs, rather than weighting raw BM25 and cosine score magnitudes.
  cite: huyen-ai-eng
```
