---
id: "017cff25-f505-5edb-92f6-c51fb5988b6e"
slug: overview
title: Retrieval and RAG pipelines
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/retrieval-and-rag
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - embeddings-and-cosine-similarity
  - chunking-and-hybrid-search
  - rag-reranking-and-context-assembly
  - citations-and-faithfulness-checks
---

# Retrieval and RAG pipelines

## The story

Turn raw documents into searchable knowledge: encode passages as dense vectors, split text along structural boundaries, combine BM25 keyword search with vector similarity, rerank top candidates into a token-budgeted prompt, and verify citations and faithfulness.

## Vocabulary

```quarry-vocab
- id: dense-embedding
  term: dense embedding
  plain: A fixed-length list of floating-point numbers produced by an encoder model, trained so that passages with similar meaning tend to point in nearby directions.
- id: cosine-similarity
  term: cosine similarity
  plain: The dot product of two vectors divided by the product of their magnitudes, measuring the cosine of the angle between them from -1 to 1.
- id: bm25
  term: BM25
  plain: A probabilistic lexical ranking formula that scores documents by exact term frequency with saturation, inverse document frequency, and length normalization.
- id: reciprocal-rank-fusion
  term: Reciprocal Rank Fusion (RRF)
  plain: A rank-based merging formula that sums 1 / (k + rank) across retrievers so lexical and vector rankings combine without normalizing incompatible raw scores.
- id: cross-encoder-reranker
  term: cross-encoder reranker
  plain: A second-stage relevance model that reads the query and a candidate passage together through full cross-attention to score fine-grained relevance.
- id: faithfulness
  term: faithfulness (groundedness)
  plain: The degree to which the factual claims in a generated answer are supported by the retrieved context rather than invented.
```
