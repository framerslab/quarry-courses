---
id: f198a177-31f9-5292-aa7e-9d5e65ae9f28
slug: rag-reranking-and-context-assembly
title: RAG reranking and context assembly
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly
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
  - id: fsdl-llm
    publisher: Full Stack Deep Learning
    title: 'Full Stack Deep Learning: LLM Bootcamp'
    url: https://fullstackdeeplearning.com/llm-bootcamp/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: berkeley-agents
    publisher: University of California, Berkeley
    title: 'UC Berkeley: Large Language Model Agents MOOC'
    url: https://llmagents-learning.org/f24
    accessed: "2026-12-09"
    license: All rights reserved
  - id: reddit-rag
    publisher: Reddit r/LocalLLaMA
    title: 'r/LocalLLaMA: RAG Embeddings Survey: Chunking, BM25 Hybrid Search & Reranker Settings'
    url: https://www.reddit.com/r/LocalLLaMA/comments/1kp558b/rag_embeddings_survey_what_are_your_chunking/
    accessed: "2026-12-09"
    license: All rights reserved
---

# RAG reranking and context assembly

## In plain words

**Retrieval-Augmented Generation (RAG)** grounds model answers in external documents fetched at query time rather than relying solely on frozen model weights. A production RAG pipeline uses a two-stage funnel (broad first-stage retrieval followed by **cross-encoder reranking**) and packs deduplicated passages within a strict prompt token budget. [src:huyen-ai-eng] [src:jurafsky-slp3]

After hybrid retrieval gathers the top 30 to 50 candidate chunks, a cross-encoder reranker scores each query-chunk pair jointly to rank a smaller shortlist (such as top 5). Because bi-encoder embeddings compress each document separately before seeing the query, subtle negation or constraint matches can be missed; a cross-encoder runs attention directly across query and passage tokens together, adding a second scoring step over that candidate pool to compute pairwise relevance scores. [src:jurafsky-slp3] [src:reddit-rag]

Context assembly separates chunk selection from final prompt ordering. First, drop candidates below a calibrated relevance floor (passing an empty context so the generator follows its abstention rule when every candidate is dropped), deduplicate near-identical overlapping chunks, and walk candidates in descending rank order, counting each chunk's text plus its delimiter and metadata wrapper against the token budget; skip any oversized candidate without mid-sentence truncation while continuing to check smaller ones. Second, reorder the selected chunks for final rendering so the highest-ranked chunks sit at the start and end of the context block (for example, rank 1 first, rank 2 last, and lower-ranked selected chunks in the middle) rather than burying top-ranked chunks in the center of the prompt, wrapping each chunk in named delimiters carrying its chunk ID, source title, and timestamp. [src:huyen-ai-eng] [src:fsdl-llm]

## Picture

```quarry-visual
caption: Illustrative retrieval funnel comparing Recall@5 and Prec@5 across four pipeline stages on a sample evaluation set. [src:huyen-ai-eng]
alt: 'Illustrative grouped bar chart comparing sample Recall@5 and Prec@5 percentages across four stages: BM25 (62 and 41), Vector (68 and 48), Hybrid (82 and 59), and Rerank (91 and 84). [src:huyen-ai-eng]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'RAG funnel: recall vs precision'
      data:
        values:
        - stage: BM25
          pct: 62
          metric: Recall@5
        - stage: Vector
          pct: 68
          metric: Recall@5
        - stage: Hybrid
          pct: 82
          metric: Recall@5
        - stage: Rerank
          pct: 91
          metric: Recall@5
        - stage: BM25
          pct: 41
          metric: Prec@5
        - stage: Vector
          pct: 48
          metric: Prec@5
        - stage: Hybrid
          pct: 59
          metric: Prec@5
        - stage: Rerank
          pct: 84
          metric: Prec@5
      mark: bar
      encoding:
        x:
          field: stage
          type: nominal
          sort: null
          title: Retrieval stage
        "y":
          field: pct
          type: quantitative
          title: Score (%)
        color:
          field: metric
          type: nominal
        xOffset:
          field: metric
          type: nominal
  alt: 'Illustrative grouped bar chart comparing sample Recall@5 and Prec@5 percentages across four stages: BM25 (62 and 41), Vector (68 and 48), Hybrid (82 and 59), and Rerank (91 and 84). [src:huyen-ai-eng]'
```

![Illustrative grouped bar chart comparing sample Recall@5 and Prec@5 percentages across four stages: BM25 (62 and 41), Vector (68 and 48), Hybrid (82 and 59), and Rerank (91 and 84).](./assets/diagrams/rag-reranking-and-context-assembly-picture-1.svg)

## Why it works

Stuffing 40 weakly relevant chunks into a huge context window increases prefill work and fills the prompt with distractors that can trigger the lost-in-the-middle attention drop or conflicting statements. [src:huyen-ai-eng] Separating broad first-stage retrieval from cross-encoder reranking over the first-stage candidate pool bounds how many passages are jointly scored and limits the token count sent to the generator. [src:jurafsky-slp3] [src:berkeley-agents]

## The rule

Retrieve broadly (top 30 to 50), rerank jointly with a cross-encoder, filter out chunks below a minimum relevance cutoff, deduplicate overlaps, greedily select complete chunks (including delimiter overhead) in rank order within the token budget, and arrange selected chunks with top ranks at the edges and explicit chunk IDs. [src:huyen-ai-eng] [src:fsdl-llm]

## How to do it

1. Fetch a high-recall candidate pool (30 to 50 chunks) from hybrid search before invoking the reranker. [src:huyen-ai-eng]
2. Score every `(query, chunk)` pair with a cross-encoder reranker and sort candidates by relevance score descending. [src:jurafsky-slp3]
3. Drop candidates whose score falls below a calibrated relevance floor so sub-threshold passages are excluded from the prompt; when zero candidates survive, pass an empty context so the generator follows its abstention rule. [src:huyen-ai-eng]
4. Deduplicate near-identical overlapping chunks, then greedily select complete chunks in descending rank order, counting each chunk's text plus its delimiter and metadata wrapper against the prompt token budget and skipping oversized chunks while checking smaller candidates. [src:fsdl-llm]
5. Reorder the selected chunks for final rendering with the highest-ranked chunks at the edges (for example, rank 1 first, rank 2 last, and remaining selected chunks in the middle) and wrap each chunk with its `chunk_id`, document title, and update timestamp inside delimited blocks. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/token-budget-context-packer
  title: Pack reranked chunks inside a fixed token budget and arrange edges
  code: |-
    ranked_chunks = [
        {"id": "c4", "score": 0.94, "tokens": 180},
        {"id": "c1", "score": 0.89, "tokens": 210},
        {"id": "c9", "score": 0.72, "tokens": 160},
        {"id": "c2", "score": 0.68, "tokens": 60},
    ]
    budget = 500
    min_score = 0.65
    wrapper_tokens = 15

    selected, used = [], 0
    for ch in ranked_chunks:
        if ch["score"] < min_score:
            continue
        cost = ch["tokens"] + wrapper_tokens
        if used + cost <= budget:
            selected.append(ch["id"])
            used += cost

    left, right = [], []
    for idx, cid in enumerate(selected):
        (left if idx % 2 == 0 else right).append(cid)
    prompt_order = left + list(reversed(right))

    print("Selected:", selected, "Tokens used:", used)
    print("Prompt order:", prompt_order)
  stdin: ""
  output: |
    Selected: ['c4', 'c1', 'c2'] Tokens used: 495
    Prompt order: ['c4', 'c2', 'c1']
  text: 'Counting 15 wrapper tokens per chunk, selection keeps `c4` (195) and `c1` (225) for 420 tokens, skips `c9` (175 would reach 595 > 500), and keeps `c2` (75) for 495 total tokens. The placement pass then arranges the three selected chunks by their position in `selected`: first selected (`c4`) at the start, second selected (`c1`) at the end, and third selected (`c2`, fourth in the reranked input before `c9` was skipped) in the middle, yielding `[''c4'', ''c2'', ''c1'']`. [src:huyen-ai-eng]'
```

## Trace

```quarry-trace
caption: Trace greedy context packing (15 wrapper tokens per chunk) against a 500-token budget [src:huyen-ai-eng]
columns:
- Chunk
- Score
- Tokens (+wrapper)
- Decision
rows:
- cells:
  - '`c4`'
  - "0.94"
  - "180 (+15 = 195)"
  - Keep (used 195 / 500)
  text: Top reranked passage fits inside budget; placed first in final prompt. [src:huyen-ai-eng]
- cells:
  - '`c1`'
  - "0.89"
  - "210 (+15 = 225)"
  - Keep (used 420 / 500)
  text: Second passage fits with 80 tokens left; placed last in final prompt. [src:huyen-ai-eng]
- cells:
  - '`c9`'
  - "0.72"
  - "160 (+15 = 175)"
  - Skip (420 + 175 > 500)
  text: Exceeds remaining budget; skipped without mid-sentence truncation. [src:huyen-ai-eng]
- cells:
  - '`c2`'
  - "0.68"
  - "60 (+15 = 75)"
  - Keep (used 495 / 500)
  text: Clears minimum score and fits remaining budget; placed in the middle. [src:huyen-ai-eng]
```

## The trap

Running a cross-encoder directly over the entire 100,000-chunk corpus takes minutes per query because cross-encoders cannot precompute document vectors. Always keep bi-encoder plus BM25 as the fast first stage and reserve cross-encoder reranking for the top 20 to 50 candidates. [src:jurafsky-slp3] [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/qc-bi-vs-cross
  q: How does a cross-encoder score a query and candidate chunk differently from a bi-encoder?
  a: A cross-encoder runs attention jointly across the concatenated query and chunk tokens, whereas a bi-encoder encodes the query and each chunk independently into separate vectors.
  why: Because a bi-encoder compresses each document into a single vector before seeing the query, it cannot compute token-to-token cross-attention between query and passage terms; a cross-encoder computes pairwise attention across both sequences together.
  cite: jurafsky-slp3
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/qc-score-cutoff
  q: What happens if a RAG pipeline always injects the top 5 chunks even when all 5 reranker scores are near zero?
  a: Low-scoring passages enter the prompt as distractors instead of being dropped to pass an empty context for abstention.
  why: A relevance threshold compares each reranker score against a numeric cutoff and drops passages below it; when all passages are dropped, the empty context triggers the pipeline's abstention path.
  cite: huyen-ai-eng
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/qc-why-not-all-chunks
  q: Why should you not skip retrieval and dump every company document into a million-token context window on every user query?
  a: Full-corpus prompts send all corpus tokens into prefill on every request and pack the context window with distractor passages.
  why: Two-stage retrieval plus reranking selects a bounded shortlist of chunks that fits a fixed prompt token budget instead of concatenating the full corpus into every generator call.
  cite: fsdl-llm
```
