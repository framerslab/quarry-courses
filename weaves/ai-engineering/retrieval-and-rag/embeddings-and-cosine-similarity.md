---
id: f80d9f4d-4ede-5e47-a5fb-b29fae7d71c2
slug: embeddings-and-cosine-similarity
title: Embeddings and cosine similarity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity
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
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 11: Information Retrieval and Retrieval-Augmented Generation'
    url: https://web.stanford.edu/~jurafsky/slp3/11.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Information retrieval with dense vectors
  - id: slp3-embeddings
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 5: Embeddings'
    url: https://web.stanford.edu/~jurafsky/slp3/5.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Cosine for measuring similarity
  - id: sbert-paper
    publisher: arXiv
    title: 'Reimers & Gurevych: Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks'
    url: https://arxiv.org/pdf/1908.10084
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: azure-embeddings
    publisher: Microsoft
    title: 'Azure Architecture Center: Develop a RAG solution, generate embeddings phase'
    url: https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-generate-embeddings
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sbert-embeddings
    publisher: Sentence Transformers
    title: 'Sentence Transformers documentation: Computing embeddings'
    url: https://sbert.net/examples/sentence_transformer/applications/computing-embeddings/README.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: Input sequence length
  - id: azure-chunking
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search) documentation: Chunk documents'
    url: https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents
    accessed: "2026-12-24"
    license: All rights reserved
  - id: hnsw-paper
    publisher: arXiv
    title: 'Malkov & Yashunin: Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs'
    url: https://arxiv.org/pdf/1603.09320
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: azure-vector-ranking
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search) documentation: Relevance in vector search'
    url: https://learn.microsoft.com/en-us/azure/search/vector-search-ranking
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pgvector
    publisher: pgvector
    title: 'pgvector README: Open-source vector similarity search for Postgres'
    url: https://github.com/pgvector/pgvector
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: Indexing
  - id: azure-vector-filters
    publisher: Microsoft
    title: 'Foundry IQ (Azure AI Search) documentation: Add a filter to a vector query'
    url: https://learn.microsoft.com/en-us/azure/search/vector-search-filters
    accessed: "2026-12-24"
    license: All rights reserved
    section: Set the filter mode
  - id: azure-multitenant-rag
    publisher: Microsoft
    title: 'Azure Architecture Center: Design a secure multitenant RAG inferencing solution'
    url: https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mongodb-migrate
    publisher: MongoDB
    title: 'Voyage AI by MongoDB documentation: Migrate to a new embedding model'
    url: https://www.mongodb.com/docs/voyageai/tutorials/migrate-embedding-model/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: neo4j-migrate
    publisher: Neo4j
    title: 'Neo4j Agent Memory documentation: Migrate to a new embedding model'
    url: https://neo4j.com/labs/agent-memory/how-to/migrate-embedding-model/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: qdrant-migrate
    publisher: Qdrant
    title: 'Qdrant documentation: Migrate to a new embedding model'
    url: https://qdrant.tech/documentation/tutorials-operations/embedding-model-migration/
    accessed: "2026-12-24"
    license: All rights reserved
---

# Embeddings and cosine similarity

## In plain words

A **dense embedding** maps a sentence or passage into a fixed-length numeric vector where semantically related texts point in similar directions. [src:sbert-paper] [src:azure-embeddings] **Cosine similarity** computes the cosine of the angle between a query vector and each document vector, ranking stored embeddings by directional alignment rather than exact token overlap. [src:jurafsky-slp3] [src:slp3-embeddings]

An embedding model accepts a limited number of input tokens. Sentence Transformers, for example, cuts off a longer text without a word, [src:sbert-embeddings] while other services can reject it. For two non-zero vectors `u` and `v`, cosine similarity equals `(u . v) / (|u| * |v|)`: `1` means identical direction, `0` means orthogonal, and `-1` means opposite. When both the query vector and all stored vectors are unit-normalized (`|u| = 1` and `|v| = 1`), the denominator equals 1 and cosine similarity simplifies to the dot product `u . v`. [src:slp3-embeddings]

An exact linear scan compares the query vector against every stored embedding, so its work doubles when the collection doubles. [src:hnsw-paper] Approximate indexes, such as HNSW (Hierarchical Navigable Small World) graphs or IVF (Inverted File) partitions, compare the query with only some of the vectors. They do less work per query and can miss a true neighbor. [src:azure-vector-ranking] [src:pgvector] [src:hnsw-paper] A search also needs metadata filters, such as tenant, date, or access role, and engines differ in when they apply one. A pre-filter lets only matching records compete for the top k. A post-filter removes hits after they are selected, so fewer than k can remain. [src:azure-vector-filters]

## Picture

```quarry-visual
caption: Query and docA share a small angle theta, giving higher cosine similarity than docB.
alt: 'Illustrative coordinate vector plane with three sample arrows starting at the origin: query to (4, 3), docA to (5, 1), and docB to (-2, 4), with angle theta marked between query and docA.'
drawing:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 3
      - query
    - - 0
      - 0
      - 5
      - 1
      - docA
    - - 0
      - 0
      - -2
      - 4
      - docB
    guides: []
    angle:
    - - 0
      - 1
      - θ
  alt: 'Illustrative coordinate vector plane with three sample arrows starting at the origin: query to (4, 3), docA to (5, 1), and docB to (-2, 4), with angle theta marked between query and docA.'
```

![Illustrative coordinate vector plane with three sample arrows starting at the origin: query to (4, 3), docA to (5, 1), and docB to (-2, 4), with angle theta marked between query and docA.](./assets/diagrams/embeddings-and-cosine-similarity-picture-1.svg)

## Why it works

Keyword search can miss a paraphrase, such as "update payment method" for "reset billing card", whereas dense embeddings can match the two by meaning. [src:jurafsky-slp3] A raw dot product also favors long vectors; cosine similarity divides the lengths out, so direction decides. [src:slp3-embeddings]

## The rule

Encode queries and documents with the same embedding model, or a documented compatible version. [src:mongodb-migrate] L2-normalize vectors when an inner-product search has to rank by cosine similarity. [src:jurafsky-slp3] Apply tenant and access filters in a mode that acts before the top k is selected. [src:azure-vector-filters]

## How to do it

1. Pick one embedding model matched to your language mix and domain, [src:azure-embeddings] and store its model ID alongside the index.
2. Check every passage's token length against the embedding model's input limit, and split oversized passages before encoding. [src:azure-chunking] [src:sbert-embeddings]
3. L2-normalize document and query vectors if the vector index uses the inner product, which then equals cosine similarity. Check the sign of the returned score: pgvector's `<#>` operator returns the negative inner product. [src:jurafsky-slp3] [src:pgvector]
4. Attach structured metadata (`doc_id`, `tenant_id`, `updated_at`, `acl`) to every vector, and choose the engine's pre-filter mode for tenant and access rules. [src:azure-vector-filters] [src:azure-multitenant-rag]
5. Re-embed the whole corpus when you move to an incompatible embedding model; independently trained models learn different vector spaces. [src:mongodb-migrate]

## Worked example

```quarry-example
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/cosine-rank-two-docs
  title: Rank two document vectors by cosine similarity
  code: |-
    import math

    def cosine(u: list[float], v: list[float]) -> float:
        dot = sum(a * b for a, b in zip(u, v))
        norm_u = math.sqrt(sum(a * a for a in u))
        norm_v = math.sqrt(sum(b * b for b in v))
        return round(dot / (norm_u * norm_v), 3)

    query = [4, 3]
    doc_a = [5, 1]
    doc_b = [-2, 4]
    print("docA:", cosine(query, doc_a))
    print("docB:", cosine(query, doc_b))
  stdin: ""
  output: |
    docA: 0.902
    docB: 0.179
  text: The query `[4, 3]` points close to `docA [5, 1]` (cosine 0.902) and nearly perpendicular to `docB [-2, 4]` (cosine 0.179), placing `docA` first.
```

## Trace

```quarry-trace
caption: Trace cosine similarity arithmetic for query [4, 3]
columns:
- Candidate
- Dot product
- Norm product
- Cosine score
rows:
- cells:
  - '`docA [5, 1]`'
  - '`4*5 + 3*1 = 23`'
  - '`5 * sqrt(26) ~ 25.495`'
  - '`0.902`'
  text: A cosine of 0.902 is an angle of about 26 degrees.
- cells:
  - '`docB [-2, 4]`'
  - '`4*(-2) + 3*4 = 4`'
  - '`5 * sqrt(20) ~ 22.361`'
  - '`0.179`'
  text: This angle is about 80 degrees. The two document vectors have similar lengths, so direction makes the difference.
```

## The trap

Mixing query embeddings from an incompatible new model with stored document vectors from an older model breaks similarity search (with a dimension error or a poor ranking) because the two coordinate spaces do not align. [src:mongodb-migrate] [src:neo4j-migrate] Version each vector collection by embedding model ID and re-embed the corpus when migrating to an incompatible model. [src:qdrant-migrate]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/qc-unit-dot
  q: If every document vector and query vector is L2-normalized to length 1, what does cosine similarity reduce to?
  a: The plain dot product `u . v`.
  why: The lengths appear only in the denominator, and `1 * 1 = 1` leaves the numerator as it is.
  cite: jurafsky-slp3
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/qc-model-mismatch
  q: You switch your query encoder to a newer embedding model without re-indexing your stored documents. How does retrieval behave?
  a: 'Retrieval depends on compatibility: a dimension mismatch prevents scoring, an incompatible embedding space degrades ranking, and only a compatible upgrade preserves retrieval.'
  why: Independently trained encoders map the same text to unrelated coordinates, so a stored vector says nothing useful about a query from the other model.
  cite: mongodb-migrate
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/qc-post-filter
  q: Why is filtering by `tenant_id` *after* taking the global top 5 vector hits risky in multi-tenant search?
  a: All 5 global hits can belong to other tenants, leaving zero results even when matching documents exist for the requesting tenant.
  why: A filter that acts before the top 5 are selected leaves only the requesting tenant's records to rank, so its matching documents can take those places.
  cite: azure-vector-filters
```
