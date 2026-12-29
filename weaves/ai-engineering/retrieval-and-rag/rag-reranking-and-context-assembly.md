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
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 11: Information Retrieval and Retrieval-Augmented Generation'
    url: https://web.stanford.edu/~jurafsky/slp3/11.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Retrieval-Augmented Generation (RAG)
  - id: azure-rag-retrieval
    publisher: Microsoft
    title: 'Azure Architecture Center: Develop a RAG solution, information-retrieval phase'
    url: https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-information-retrieval
    accessed: "2026-12-24"
    license: All rights reserved
    section: Use reranking
  - id: sbert-rerank
    publisher: Sentence Transformers
    title: 'Sentence Transformers documentation: Retrieve & Re-Rank'
    url: https://sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: sbert-cross-encoders
    publisher: Sentence Transformers
    title: 'Sentence Transformers documentation: Cross-encoder pretrained models'
    url: https://sbert.net/docs/cross_encoder/pretrained_models.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: MS MARCO
  - id: nevir-paper
    publisher: arXiv
    title: 'Weller, Lawrie & Van Durme: NevIR: Negation in Neural Information Retrieval'
    url: https://arxiv.org/pdf/2305.07614
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: context-bubble-paper
    publisher: arXiv
    title: 'Khurshid & Sehgal: Structure and Diversity Aware Context Bubble Construction for Enterprise Retrieval Augmented Systems'
    url: https://arxiv.org/pdf/2601.10681
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
    section: Problem formulation and the proposed algorithm
  - id: openai-qa
    publisher: OpenAI
    title: 'OpenAI Cookbook: Question answering using embeddings-based search'
    url: https://developers.openai.com/cookbook/examples/question_answering_using_embeddings
    accessed: "2026-12-24"
    license: All rights reserved
  - id: lost-in-the-middle
    publisher: arXiv
    title: 'Liu et al.: Lost in the Middle: How Language Models Use Long Contexts'
    url: https://arxiv.org/pdf/2307.03172
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: haystack-ranker
    publisher: deepset
    title: 'Haystack documentation: LostInTheMiddleRanker'
    url: https://docs.haystack.deepset.ai/docs/lostinthemiddleranker
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-citations
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Citation formatting'
    url: https://developers.openai.com/api/docs/guides/citation-formatting
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nvidia-metrics
    publisher: NVIDIA
    title: 'NVIDIA NIM LLM benchmarking documentation: Metrics'
    url: https://docs.nvidia.com/nim/benchmarking/llm/metrics
    accessed: "2026-12-24"
    license: All rights reserved
    section: Time to first token
---

# RAG reranking and context assembly

## In plain words

**Retrieval-Augmented Generation (RAG)** grounds model answers in external documents fetched at query time rather than on the model's weights alone. [src:jurafsky-slp3] A common pipeline retrieves broadly, scores the results again with **cross-encoder reranking**, and packs passages without duplicates into a fixed prompt token budget. [src:sbert-rerank] [src:context-bubble-paper]

After hybrid retrieval gathers the top 20 to 50 candidate chunks, a cross-encoder reranker scores each query-chunk pair jointly to rank a smaller shortlist (such as top 5). [src:azure-rag-retrieval] Because bi-encoder embeddings compress each document separately before seeing the query, a negation can be missed; a cross-encoder runs attention directly across query and passage tokens together, adding a second scoring step over that candidate pool to compute pairwise relevance scores. [src:jurafsky-slp3] [src:nevir-paper] [src:sbert-rerank]

Context assembly first selects chunks and then orders them. Selection leaves out weak and near-identical chunks and fills a fixed token budget. [src:context-bubble-paper] The order matters because models tend to use the start and the end of a long context better than its middle. [src:haystack-ranker] [src:lost-in-the-middle]

## Picture

```quarry-visual
caption: Illustrative funnel on a sample evaluation set. Recall@5 is the share of the relevant chunks that reach the top five; Prec@5 is the share of the top five that is relevant.
alt: 'Illustrative grouped bar chart comparing sample Recall@5 and Prec@5 percentages across four stages: BM25 (62 and 41), Vector (68 and 48), Hybrid (82 and 59), and Rerank (91 and 68).'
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
          pct: 68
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
  alt: 'Illustrative grouped bar chart comparing sample Recall@5 and Prec@5 percentages across four stages: BM25 (62 and 41), Vector (68 and 48), Hybrid (82 and 59), and Rerank (91 and 68).'
```

![Illustrative grouped bar chart comparing sample Recall@5 and Prec@5 percentages across four stages: BM25 (62 and 41), Vector (68 and 48), Hybrid (82 and 59), and Rerank (91 and 68).](./assets/diagrams/rag-reranking-and-context-assembly-picture-1.svg)

## Why it works

Stuffing 40 weakly relevant chunks into a huge context window increases prefill work and fills the prompt with distractors that can trigger the lost-in-the-middle accuracy drop. [src:nvidia-metrics] [src:azure-rag-retrieval] [src:lost-in-the-middle] Separating broad first-stage retrieval from cross-encoder reranking over the first-stage candidate pool bounds how many passages are jointly scored and limits the token count sent to the generator. [src:azure-rag-retrieval]

## The rule

Retrieve broadly (top 20 to 50), rerank with a cross-encoder, and drop chunks below a relevance cutoff set on your own test queries. [src:azure-rag-retrieval] Remove duplicates, then take complete chunks in rank order while they fit the token budget, wrappers included. [src:context-bubble-paper] [src:openai-qa] Put the top ranks at the edges and label each chunk with its ID. [src:haystack-ranker] [src:openai-citations]

## How to do it

1. Fetch a high-recall candidate pool (20 to 50 chunks) from hybrid search before invoking the reranker. [src:azure-rag-retrieval]
2. Score every `(query, chunk)` pair with a cross-encoder reranker and sort candidates by relevance score descending. [src:sbert-rerank]
3. Drop candidates whose score falls below a calibrated relevance floor. [src:azure-rag-retrieval] When none is left, return the abstention message from application code: a model given an empty context can still invent an answer.
4. Remove near-identical chunks, then select complete chunks in rank order, counting each one with its delimiters and metadata against the prompt token budget. Skip a chunk that does not fit and check the smaller ones after it. [src:context-bubble-paper] [src:openai-qa]
5. Order the selected chunks with the highest ranks at the edges (rank 1 first, rank 2 last, the others between them), and wrap each chunk with its `chunk_id`, document title, and update timestamp inside delimited blocks. [src:haystack-ranker] [src:openai-citations]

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
  text: Counting 15 wrapper tokens per chunk, selection keeps `c4` (195) and `c1` (225) for 420 tokens, skips `c9` (175 would reach 595 > 500), and keeps `c2` (75) for 495 total tokens. The placement pass then puts the first selected chunk (`c4`) at the start, the second (`c1`) at the end, and the third (`c2`) between them.
```

## Trace

```quarry-trace
caption: Trace greedy context packing (15 wrapper tokens per chunk) against a 500-token budget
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
  text: The highest score takes the first place in the prompt.
- cells:
  - '`c1`'
  - "0.89"
  - "210 (+15 = 225)"
  - Keep (used 420 / 500)
  text: "80 tokens are left, too few for most chunks. In the prompt `c1` goes last, at the other edge."
- cells:
  - '`c9`'
  - "0.72"
  - "160 (+15 = 175)"
  - Skip (420 + 175 > 500)
  text: A chunk cut to fit could lose the sentence that holds the answer, so it is left out whole.
- cells:
  - '`c2`'
  - "0.68"
  - "60 (+15 = 75)"
  - Keep (used 495 / 500)
  text: A smaller chunk uses the room that `c9` could not. It lands in the middle of the prompt.
```

## The trap

Running a cross-encoder directly over the entire 100,000-chunk corpus can take minutes per query because a cross-encoder has to read every query-chunk pair after the query arrives. [src:jurafsky-slp3] [src:sbert-cross-encoders] Keep bi-encoder plus BM25 as the fast first stage, and rerank the top 20 to 50 candidates. [src:azure-rag-retrieval]

## Quick checks

```quarry-quick
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/qc-bi-vs-cross
  q: How does a cross-encoder score a query and candidate chunk differently from a bi-encoder?
  a: A cross-encoder runs attention jointly across the concatenated query and chunk tokens, whereas a bi-encoder encodes the query and each chunk independently into separate vectors.
  why: The bi-encoder made the document's vector before it saw the query, so a detail that this query depends on can be lost. The cross-encoder reads both texts at once.
  cite: jurafsky-slp3
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/qc-score-cutoff
  q: What happens if a RAG pipeline injects the top 5 chunks even when all 5 reranker scores are below the calibrated relevance cutoff?
  a: Passages that probably do not answer the question enter the prompt, and the model can build a wrong answer on them.
  why: The cutoff would have dropped all five. With nothing left, application code can return the abstention message without calling the generator.
  cite: azure-rag-retrieval
- id: ai-engineering/retrieval-and-rag/rag-reranking-and-context-assembly/qc-why-not-all-chunks
  q: Why should you not skip retrieval and dump every company document into a million-token context window on every user query?
  a: Every request pays for all corpus tokens again, and the few relevant passages sit among many that do not matter.
  why: Models can overlook a passage in the middle of a long context. A shortlist also has an upper limit that does not grow with the corpus.
  cite: lost-in-the-middle
```
