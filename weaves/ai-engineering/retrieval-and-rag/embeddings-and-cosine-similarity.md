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
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd Ed. Draft)'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: fsdl-llm
    publisher: Full Stack Deep Learning
    title: 'Full Stack Deep Learning: LLM Bootcamp'
    url: https://fullstackdeeplearning.com/llm-bootcamp/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Embeddings and cosine similarity

## In plain words

A **dense embedding** maps a sentence or passage into a fixed-length numeric vector where semantically related texts point in similar directions. **Cosine similarity** computes the cosine of the angle between a query vector and each document vector, ranking stored embeddings by directional alignment rather than exact token overlap. [src:jurafsky-slp3] [src:huyen-ai-eng]

Embedding models run the same subword tokenization step before encoding a passage into a fixed-length vector, so text longer than the encoder's context window gets truncated. For two non-zero vectors `u` and `v`, cosine similarity equals `(u . v) / (|u| * |v|)`: `1` means identical direction, `0` means orthogonal, and `-1` means opposite. When both the query vector and all stored vectors are unit-normalized (`|u| = 1` and `|v| = 1`), the denominator equals 1 and cosine similarity simplifies to the dot product `u . v`. [src:jurafsky-slp3]

An exact linear scan compares the query vector against every stored embedding, doubling search work whenever the document collection doubles and motivating approximate nearest-neighbor indexes. Structures such as HNSW (Hierarchical Navigable Small World) graphs or IVF (Inverted File) partitions examine a subset of candidates per query, trading some exact recall for sublinear search work on large collections. Applying metadata filters (such as tenant, date, or access role) inside the index query restricts candidate scoring to records matching the caller's metadata predicate before top-k selection, whereas post-filtering drops unauthorized hits only after selecting the global top-k. [src:huyen-ai-eng] [src:fsdl-llm]

## Picture

```quarry-visual
caption: Query and docA share a small angle theta, giving higher cosine similarity than docB. [src:jurafsky-slp3]
alt: 'Illustrative coordinate vector plane with three sample arrows starting at the origin: query to (4, 3), docA to (5, 1), and docB to (-2, 4), with angle theta marked between query and docA. [src:jurafsky-slp3]'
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
  alt: 'Illustrative coordinate vector plane with three sample arrows starting at the origin: query to (4, 3), docA to (5, 1), and docB to (-2, 4), with angle theta marked between query and docA. [src:jurafsky-slp3]'
```

![Illustrative coordinate vector plane with three sample arrows starting at the origin: query to (4, 3), docA to (5, 1), and docB to (-2, 4), with angle theta marked between query and docA.](./assets/diagrams/embeddings-and-cosine-similarity-picture-1.svg)

## Why it works

Pure keyword search misses paraphrases such as matching "reset billing card" against "update payment method", whereas dense embeddings capture shared meaning across synonyms. [src:jurafsky-slp3] Measuring angle via cosine similarity divides out vector magnitude (`|u| * |v|`) so similarity depends on direction rather than vector length, and ANN indexes inspect a subset of vectors instead of scanning every document linearly as collections grow. [src:huyen-ai-eng]

## The rule

Encode queries and documents with the same embedding model (or a documented space-compatible version), L2-normalize vectors when using dot-product search to compute cosine similarity, and apply tenant and access-control metadata filters inside the retrieval query rather than post-filtering after global top-k selection. [src:huyen-ai-eng] [src:fsdl-llm]

## How to do it

1. Pick one embedding model matched to your language mix and domain, and store its model ID alongside the index. [src:huyen-ai-eng]
2. Check every passage's token length against the embedding model's maximum input limit and split oversized passages before encoding rather than letting the encoder truncate trailing tokens. [src:huyen-ai-eng]
3. L2-normalize document and query vectors if the vector index uses inner-product distance so scores equal cosine similarity. [src:jurafsky-slp3]
4. Attach structured metadata (`doc_id`, `tenant_id`, `updated_at`, `acl`) to every vector so index queries can evaluate tenant and ACL predicates against each candidate record. [src:huyen-ai-eng]
5. Rebuild the entire vector index whenever you upgrade to an incompatible embedding model; independent models learn incompatible vector spaces. [src:huyen-ai-eng]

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
  text: The query `[4, 3]` points close to `docA [5, 1]` (cosine 0.902) and nearly perpendicular to `docB [-2, 4]` (cosine 0.179), placing `docA` first. [src:jurafsky-slp3]
```

## Trace

```quarry-trace
caption: Trace cosine similarity arithmetic for query [4, 3] [src:jurafsky-slp3]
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
  text: Small angle between directions yields a high positive score. [src:jurafsky-slp3]
- cells:
  - '`docB [-2, 4]`'
  - '`4*(-2) + 3*4 = 4`'
  - '`5 * sqrt(20) ~ 22.361`'
  - '`0.179`'
  text: Wide angle yields a low score near zero despite similar magnitude. [src:jurafsky-slp3]
```

## The trap

Mixing query embeddings from an incompatible new model with stored document vectors from an older model breaks similarity scoring (raising a dimension mismatch or degrading ranking) because the two coordinate spaces do not align. Version each vector collection by embedding model ID and re-embed the corpus when migrating to an incompatible model. [src:huyen-ai-eng] [src:fsdl-llm]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/qc-unit-dot
  q: If every document vector and query vector is L2-normalized to length 1, what does cosine similarity reduce to?
  a: The plain dot product `u . v`.
  why: When `|u| = 1` and `|v| = 1`, the denominator `|u| * |v|` equals 1, leaving only the dot product.
  cite: jurafsky-slp3
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/qc-model-mismatch
  q: You switch your query encoder to a newer embedding model without re-indexing your stored documents. How does retrieval behave?
  a: 'Retrieval depends on compatibility: a dimension mismatch prevents scoring, an incompatible embedding space degrades ranking, and only a compatible upgrade preserves retrieval.'
  why: Unless a model upgrade explicitly maintains compatible vector spaces and dimensions, independent encoders map text to unrelated coordinates and require re-embedding the corpus.
  cite: huyen-ai-eng
- id: ai-engineering/retrieval-and-rag/embeddings-and-cosine-similarity/qc-post-filter
  q: Why is filtering by `tenant_id` *after* taking the global top 5 vector hits risky in multi-tenant search?
  a: All 5 global hits can belong to other tenants, leaving zero results even when matching documents exist for the requesting tenant.
  why: Applying permission and tenant filters inside the index query restricts candidate scoring to documents matching the caller's metadata predicate before top-k selection.
  cite: huyen-ai-eng
```
