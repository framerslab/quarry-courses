---
id: e3b8fb46-768e-599f-b535-79c9065a1ccc
slug: multimodal-models-and-rag
title: Multimodal models and visual RAG
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag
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
  - id: stanford-cs224n
    publisher: Stanford University
    title: 'Stanford CS 224N: Natural Language Processing with Deep Learning'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: berkeley-agents
    publisher: University of California, Berkeley
    title: 'UC Berkeley: Large Language Model Agents MOOC'
    url: https://llmagents-learning.org/f24
    accessed: "2026-12-09"
    license: All rights reserved
---

# Multimodal models and visual RAG

## In plain words

**Multimodal foundation models** process images, audio, and text inside one architecture by converting non-text signals into visual patch tokens or audio frame tokens alongside language tokens. **Multimodal RAG** combines **layout-aware OCR** for dense tables and text with vision-language models (VLMs) for charts, diagrams, and scanned pages. [src:huyen-ai-eng] [src:stanford-cs224n]

Vision encoders slice high-resolution images into fixed-size tiles (commonly 512 x 512 pixels) and project each tile into hundreds of visual tokens, so passing raw multi-megapixel screenshots consumes context and money rapidly. Naive plain-text PDF extraction reads horizontally across column gaps and strips table grid structure, merging unrelated sentences and detaching numbers from their row and column headers. Multimodal document ingestion uses layout-aware parsing, which is designed to extract reading order, tables, and figure captions alongside text chunks inside the same hybrid index, depending on the document and parser. [src:huyen-ai-eng]

Visual RAG retrieves candidate page images or structured layout blocks and passes only the top reranked pages into a vision-language model to stay within visual token budgets. For voice workflows, transcribing speech to intermediate text first (ASR -> LLM -> TTS) exposes explicit text boundaries for PII redaction, deterministic tool validation, audit logs, guardrails, and regression evaluations, whereas native speech-to-speech models target lower conversational latency when direct audio turns matter most. [src:huyen-ai-eng] [src:berkeley-agents]

## Picture

```quarry-visual
caption: Multimodal RAG indexes layout-parsed blocks and visual embeddings, then passes top retrieved pages or layout blocks to a vision-language model to generate an answer. [src:huyen-ai-eng]
alt: 'Left-to-right flowchart: PDF / Image branches into Layout + OCR and Vision encoder; both write to a Hybrid index database, which supplies top-k candidate pages or layout blocks to a Vision-language model (VLM) that produces a Grounded answer.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Doc[PDF / Image] --> Parse[Layout + OCR]
        Doc --> Enc[Vision encoder]
        Parse --> Idx[(Hybrid index)]
        Enc --> Idx
        Idx -->|Top-k pages / blocks| VLM[Vision-language model]
        VLM --> Ans[Grounded answer]
    title: Multimodal document RAG pipeline
  alt: 'Left-to-right flowchart: PDF / Image branches into Layout + OCR and Vision encoder; both write to a Hybrid index database, which supplies top-k candidate pages or layout blocks to a Vision-language model (VLM) that produces a Grounded answer.'
```

![Left-to-right flowchart: PDF / Image branches into Layout + OCR and Vision encoder; both write to a Hybrid index database, which supplies top-k candidate pages or layout blocks to a Vision-language model (VLM) that produces a Grounded answer.](./assets/diagrams/multimodal-models-and-rag-picture-1.svg)

## Why it works

Real enterprise knowledge lives in PDF reports, financial tables, wiring schematics, slide decks, and call recordings rather than clean markdown files. [src:huyen-ai-eng] Naive text extraction can read horizontally across column gaps, lose table grids, and omit visual chart information, whereas layout-aware parsing can preserve numbers and headers depending on the document and parser, and targeted VLM inspection is designed to read visual relationships within bounded token budgets. [src:stanford-cs224n] [src:berkeley-agents]

## The rule

Resize images deliberately to fit visual tile budgets, use layout-aware parsing to preserve tables and columns during ingestion, and retrieve only the top candidate pages or figure crops before invoking a vision-language model. [src:huyen-ai-eng]

## How to do it

1. Inspect your corpus first: separate text-heavy pages, structured tables, charts/diagrams, and scanned pages. [src:huyen-ai-eng]
2. Run layout-aware OCR or document parsing to convert tables into markdown or JSON with preserved row and column headers. [src:huyen-ai-eng]
3. Generate concise text summaries or multimodal page embeddings for figures and charts so they are searchable alongside text chunks. [src:huyen-ai-eng]
4. Compute image tile counts and downscale oversized scans before sending page images to a VLM so visual token budgets stay bounded. [src:huyen-ai-eng]
5. Cite page numbers and bounding-box regions (for example `report.pdf#page=4`) so users can verify extracted numbers visually. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/image-tile-token-budget
  title: Estimate vision token cost across tiled page images
  code: |-
    import math

    def vision_tokens(width: int, height: int, tile: int = 512, per_tile: int = 170, base: int = 85) -> int:
        cols = math.ceil(width / tile)
        rows = math.ceil(height / tile)
        return base + cols * rows * per_tile

    pages = [("slide_1", 1024, 512), ("scan_2", 1500, 1000)]
    total = 0
    for name, w, h in pages:
        toks = vision_tokens(w, h)
        total += toks
        print(f"{name}: {toks} tokens")
    print("Total visual tokens:", total)
  stdin: ""
  output: |
    slide_1: 425 tokens
    scan_2: 1105 tokens
    Total visual tokens: 1530
  text: Under this 512 x 512 tile formula, the 1500 x 1000 scan maps to 3 x 2 = 6 tiles (1,105 tokens), whereas the 1024 x 512 slide maps to 2 x 1 = 2 tiles (425 tokens). [src:huyen-ai-eng]
```

## Trace

```quarry-trace
caption: Compare three strategies for querying complex PDF documents [src:huyen-ai-eng]
columns:
- Approach
- Tables and charts
- Token cost
- Best fit
rows:
- cells:
  - Plain PDF text dump
  - Can mix columns and lose table structure (depending on PDF and extractor); cannot recover chart information conveyed only through graphics [src:huyen-ai-eng]
  - Depends on how much extracted text is sent to the model [src:huyen-ai-eng]
  - Simple, text-heavy PDFs without complex tables or charts, where the extractor preserves reading order [src:huyen-ai-eng]
  text: Best suited to simple, text-heavy PDFs whose layout the extractor preserves in reading order; complex multi-column layouts and tables depend on PDF structure and extractor behavior, and sending the full extracted document can exceed the token count of retrieving a few relevant pages. [src:huyen-ai-eng]
- cells:
  - Layout OCR + hybrid RAG
  - Layout-aware OCR can preserve table structure and headings, depending on the document and parser; text-only retrieval omits information conveyed solely by plot graphics [src:huyen-ai-eng]
  - Bounded by retrieved text chunk budget [src:huyen-ai-eng]
  - Text + structured financial tables [src:huyen-ai-eng]
  text: Parses columns and tables into structured chunks indexed for text retrieval, with accuracy depending on document quality and parser behavior; visual information conveyed solely by plot graphics is omitted from text-only retrieval. [src:huyen-ai-eng]
- cells:
  - Hybrid index + top-k VLM pages
  - Reads charts, diagrams, and scans [src:huyen-ai-eng]
  - Bounded by retrieved page count and image tile budget [src:huyen-ai-eng]
  - Slide decks, diagrams, mixed PDFs [src:huyen-ai-eng]
  text: Retrieves only the top 2 to 4 relevant page images for VLM synthesis. [src:huyen-ai-eng]
```

## The trap

Downscaling a dense table or fine-print invoice screenshot too aggressively makes digits like `3`, `8`, and `6` illegible to the vision encoder, causing silent numeric misreads. Validate OCR/VLM numeric extraction on a small set of real documents at your chosen resolution and cross-check row totals programmatically. [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/qc-tile-cost
  q: Using a 512 x 512 tile grid with 85 base tokens and 170 tokens per tile, how many visual tokens does a 1024 x 1024 chart image take?
  a: "765 tokens (`85 + 2 * 2 * 170`)."
  why: A 1024 x 1024 image splits into 2 columns by 2 rows (4 tiles), giving `85 + 680 = 765` visual tokens.
  cite: huyen-ai-eng
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/qc-pdf-flatten
  q: Why does naive plain-text PDF extraction often fail on two-column research papers and financial statements?
  a: It reads horizontally across column gaps and strips table grid structure, merging unrelated sentences and detaching numbers from headers.
  why: Layout-aware parsing is designed to detect columns and table regions before chunking so it can preserve reading order and table headers, depending on the document and parser.
  cite: huyen-ai-eng
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/qc-audio-pipeline
  q: When building a customer support voice assistant that needs strict compliance logging and tool checks, why do teams often choose an ASR -> LLM -> TTS pipeline over pure audio-to-audio?
  a: Intermediate text transcripts expose explicit text boundaries where PII redaction, deterministic tool validation, audit logging, and regression evaluations can run between speech steps.
  why: Explicit text boundaries let existing text guardrails and eval harnesses inspect every turn.
  cite: huyen-ai-eng
```
