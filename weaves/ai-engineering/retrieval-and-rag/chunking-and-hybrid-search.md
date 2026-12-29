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
  - id: langchain-chunking
    publisher: LangChain
    title: 'LangChain documentation: Chunk documents for retrieval'
    url: https://docs.langchain.com/oss/python/langchain/chunking
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-layout-rag
    publisher: Microsoft
    title: 'Azure Document Intelligence documentation: Retrieval-augmented generation'
    url: https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/retrieval-augmented-generation?view=doc-intel-4.0.0
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-layout
    publisher: Google Cloud
    title: 'Document AI documentation: Process documents with Gemini layout parser'
    url: https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: azure-chunking
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search) documentation: Chunk documents'
    url: https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents
    accessed: "2026-12-24"
    license: All rights reserved
  - id: cast-paper
    publisher: arXiv
    title: 'Zhang et al.: cAST: Enhancing Code Retrieval-Augmented Generation with Structural Chunking via Abstract Syntax Tree'
    url: https://arxiv.org/pdf/2506.15655
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: azure-hybrid
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search) documentation: Hybrid search overview'
    url: https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-rrf
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search) documentation: Relevance scoring in hybrid search using Reciprocal Rank Fusion (RRF)'
    url: https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-rag-retrieval
    publisher: Microsoft
    title: 'Azure Architecture Center: Develop a RAG solution, information-retrieval phase'
    url: https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-information-retrieval
    accessed: "2026-12-24"
    license: All rights reserved
    section: Use reranking
  - id: opensearch-normalization
    publisher: OpenSearch Project
    title: 'OpenSearch documentation: Normalization processor'
    url: https://docs.opensearch.org/latest/search-plugins/search-pipelines/normalization-processor/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: anthropic-contextual
    publisher: Anthropic
    title: Contextual retrieval in AI systems
    url: https://www.anthropic.com/research/contextual-retrieval
    accessed: "2026-12-24"
    license: All rights reserved
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 11: Information Retrieval and Retrieval-Augmented Generation'
    url: https://web.stanford.edu/~jurafsky/slp3/11.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Efficiently finding documents: the inverted index'
  - id: slp3-embeddings
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 5: Embeddings'
    url: https://web.stanford.edu/~jurafsky/slp3/5.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Cosine for measuring similarity
---

# Chunking and BM25 hybrid search

## In plain words

**Structure-aware chunking** splits documents along headings, paragraphs, code blocks, or table boundaries with modest overlap and preserved metadata, so that chunks follow the document's own sections instead of fixed character slices. [src:langchain-chunking] [src:azure-layout-rag] **Hybrid search** runs both **BM25** lexical scoring and dense vector similarity, then merges their ranked lists, often with **Reciprocal Rank Fusion (RRF)**. [src:azure-hybrid]

Fixed-size splits can cut through code functions and sentences, [src:cast-paper] [src:azure-layout-rag] and can separate a paragraph from its section heading. [src:google-layout] Prepending hierarchical context (such as document title and section heading) onto each chunk attaches document and section scope when a single passage is retrieved in isolation, [src:google-layout] [src:azure-chunking] while an overlap of roughly 10 to 15 percent repeats boundary text across neighboring chunks. [src:azure-chunking] [src:langchain-chunking]

Hybrid search executes a BM25 inverted-index query for exact term matches (such as names, and error codes or part numbers that index and query both keep as one term) alongside a dense vector query over embeddings, then feeds both ranked lists into one merge step. [src:azure-hybrid] [src:anthropic-contextual] Because BM25 scores are unbounded while cosine scores lie between -1 and 1, merging raw values is brittle. [src:azure-rrf] [src:slp3-embeddings] [src:opensearch-normalization] Reciprocal Rank Fusion adds up `1 / (k + rank)` for each candidate over both lists and sorts the sums in descending order. [src:azure-rrf]

## Picture

```quarry-visual
caption: BM25 lexical search and dense vector search merge via Reciprocal Rank Fusion. [src:azure-hybrid]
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

Dense embeddings can blur exact strings like `ERR_TLS_CERT_EXPIRED` or SKU `AX-904`, whereas BM25 can match them exactly if the index and the query both keep such a string as one term. [src:anthropic-contextual] [src:jurafsky-slp3] With both retrievers, a passage that either one ranks well can reach the merged list. [src:azure-hybrid]

## The rule

Split documents on structural boundaries (headings, paragraphs, tables) and attach the title and heading to each chunk. [src:langchain-chunking] [src:azure-layout-rag] [src:google-layout] Run both BM25 and dense retrieval. Merge the rankings with Reciprocal Rank Fusion, `sum(1 / (k + rank))`, for example with `k = 60`. [src:azure-hybrid] [src:azure-rrf]

## How to do it

1. Parse source files by structure (markdown headings, HTML sections, PDF layout blocks) rather than by a fixed character count. [src:langchain-chunking] [src:google-layout]
2. Start with coherent chunks (for example 256 to 512 tokens with 10 to 15 percent overlap), and tune both numbers on your own queries. [src:langchain-chunking] [src:azure-chunking]
3. Prepend document title and section breadcrumb text into each chunk [src:google-layout] [src:azure-chunking] and store `doc_id`, `chunk_id`, and `section` in metadata. [src:langchain-chunking]
4. Query both a BM25 inverted index and a dense vector index for a combined pool of 20 to 50 chunks. [src:azure-rag-retrieval] [src:azure-hybrid] Check that text analysis keeps error codes and part numbers as one term, both in the BM25 index and in the query.
5. For each chunk ID, add `1 / (60 + rank)` for every list that holds it, with ranks counted from 1; a list without it adds nothing. Sort by the total, highest first. [src:azure-rrf]

## Worked example

```quarry-example
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/rrf-hybrid-merge
  title: Fuse BM25 and vector rankings with Reciprocal Rank Fusion
  code: |-
    bm25 = ["err_c2", "api_c1", "faq_c4"]
    dense = ["faq_c4", "err_c2", "blog_c1"]
    k = 60

    scores: dict[str, float] = {}
    for ranked in (bm25, dense):
        for rank, chunk_id in enumerate(ranked, start=1):
            scores[chunk_id] = scores.get(chunk_id, 0.0) + 1.0 / (k + rank)

    ordered = sorted(scores.items(), key=lambda pair: pair[1], reverse=True)
    merged = [(chunk_id, round(val, 4)) for chunk_id, val in ordered]
    print(merged)
  stdin: ""
  output: |
    [('err_c2', 0.0325), ('faq_c4', 0.0323), ('api_c1', 0.0161), ('blog_c1', 0.0159)]
  text: The two chunks that both retrievers returned (`err_c2` and `faq_c4`) take the top places. `err_c2` leads because rank 1 plus rank 2 (`0.0325`) beats rank 3 plus rank 1 (`0.0323`).
```

## Trace

```quarry-trace
caption: Trace RRF contributions (`k = 60`) across BM25 and vector ranks
columns:
- Chunk
- BM25 rank
- Vector rank
- RRF total
rows:
- cells:
  - '`err_c2`'
  - "1 (`1/61`)"
  - "2 (`1/62`)"
  - '`0.0325`'
  text: The vector search put another chunk first, and two good places add up to more than that.
- cells:
  - '`faq_c4`'
  - "3 (`1/63`)"
  - "1 (`1/61`)"
  - '`0.0323`'
  text: A first place in one list does not quite make up for third place in the other.
- cells:
  - '`api_c1`'
  - "2 (`1/62`)"
  - Absent
  - '`0.0161`'
  text: A chunk found by one retriever gets about half of a two-list score, even from rank 2.
- cells:
  - '`blog_c1`'
  - Absent
  - "3 (`1/63`)"
  - '`0.0159`'
  text: First place in one list alone would give `1/61` (`0.0164`), still below both two-list chunks.
```

## The trap

Adding raw BM25 scores directly to cosine similarity scores can break the ranking because BM25 has no upper limit while cosine values cap at 1, so a high BM25 score can drown out the vector hits. [src:azure-rrf] [src:slp3-embeddings] Use Reciprocal Rank Fusion or calibrated score normalization instead. [src:azure-rag-retrieval] [src:opensearch-normalization]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/qc-why-hybrid
  q: A user searches for the error code `E_QUOTA_429`, which the BM25 index and the query both keep as one term. Why might pure vector search miss the right page while hybrid search finds it?
  a: Dense embeddings can blur rare literal tokens like error codes, whereas BM25 looks up the exact term.
  why: Few chunks contain a rare code, so BM25 gives it a high weight, and the merge keeps a chunk that only one retriever found.
  cite: anthropic-contextual
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/qc-chunk-headers
  q: Why should chunking prepend the document title and section heading to each split paragraph?
  a: A retrieved chunk without its heading can lose which product, year, or policy section a word like "it" refers to.
  why: The heading text is embedded with the chunk and shown to the generator, so it helps both the search and the answer.
  cite: google-layout
- id: ai-engineering/retrieval-and-rag/chunking-and-hybrid-search/qc-rrf-benefit
  q: Why does Reciprocal Rank Fusion use rank positions rather than raw BM25 and cosine similarity scores?
  a: BM25 and cosine similarity have incompatible numerical scales, while ranks share a uniform scale across retrievers.
  why: Ranks need no calibration of either scale. The price is that a narrow lead and a wide lead over the next document count the same.
  cite: azure-rag-retrieval
```
