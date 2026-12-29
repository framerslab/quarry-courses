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
  - id: qwen-omni
    publisher: arXiv
    title: 'Qwen Team: Qwen2.5-Omni Technical Report'
    url: https://arxiv.org/pdf/2503.20215
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: claude-vision
    publisher: Anthropic
    title: 'Claude Platform Docs: Vision'
    url: https://platform.claude.com/docs/en/build-with-claude/vision
    accessed: "2026-12-24"
    license: All rights reserved
    section: Resolution and token cost
  - id: openai-images
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Images and vision'
    url: https://developers.openai.com/api/docs/guides/images-vision
    accessed: "2026-12-24"
    license: All rights reserved
    section: Tile-based image tokenization
  - id: multimodal-rag-survey
    publisher: arXiv
    title: 'Gao et al.: Scaling Beyond Context: A Survey of Multimodal Retrieval-Augmented Generation for Document Understanding'
    url: https://arxiv.org/pdf/2510.15253
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: google-layout-parser
    publisher: Google Cloud
    title: 'Document AI documentation: Process documents with Gemini layout parser'
    url: https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: azure-multimodal
    publisher: Microsoft
    title: 'Microsoft Learn: Multimodal search in Foundry IQ (Azure AI Search)'
    url: https://learn.microsoft.com/en-us/azure/search/multimodal-search-overview
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pdfbot-paper
    publisher: arXiv
    title: 'Yu, Zhang & Wang: Extracting Body Text from Academic PDF Documents for Text Mining'
    url: https://arxiv.org/pdf/2010.12647
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: pdf-structure-paper
    publisher: arXiv
    title: 'Lin: Revolutionizing Retrieval-Augmented Generation with Enhanced PDF Structure Recognition'
    url: https://arxiv.org/pdf/2401.12599
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: PDF parsing and chunking
  - id: docling-paper
    publisher: arXiv
    title: 'Auer et al.: Docling Technical Report'
    url: https://arxiv.org/pdf/2408.09869
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: m3docrag-paper
    publisher: arXiv
    title: 'Cho et al.: M3DocRAG: Multi-modal Retrieval is What You Need for Multi-page Multi-document Understanding'
    url: https://arxiv.org/pdf/2411.04952
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: aws-transcribe-pii
    publisher: Amazon Web Services
    title: 'Amazon Transcribe Developer Guide: Redacting or identifying PII in a real-time stream'
    url: https://docs.aws.amazon.com/transcribe/latest/dg/pii-redaction-stream.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: openai-voice
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Voice agents'
    url: https://developers.openai.com/api/docs/guides/voice-agents
    accessed: "2026-12-24"
    license: All rights reserved
    section: Build a chained voice workflow
  - id: livekit-pipelines
    publisher: LiveKit
    title: 'LiveKit documentation: Pipeline types'
    url: https://docs.livekit.io/agents/models/pipelines/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: ocr-resolution-paper
    publisher: arXiv
    title: 'Inoue: Context-Independent OCR with Multimodal LLMs: Effects of Image Resolution and Visual Complexity'
    url: https://arxiv.org/pdf/2503.23667
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
---

# Multimodal models and visual RAG

## In plain words

**Multimodal foundation models** take more than one kind of input, such as text with images or audio, and turn the other signals into tokens that the model processes together with the text. [src:qwen-omni] [src:claude-vision] **Multimodal RAG** can combine **layout-aware OCR** for dense tables and text with vision-language models (VLMs) for charts, diagrams, and scanned pages. [src:multimodal-rag-survey] [src:google-layout-parser] [src:azure-multimodal]

The number of tokens for an image depends on its size, the model, and the detail setting. At high detail, GPT-4o shrinks a large image and then counts 170 tokens for each 512 x 512 pixel tile plus a base of 85. Claude models count one token for each 28 x 28 pixel patch, up to a limit that depends on the model. A page image can therefore cost hundreds or thousands of tokens. [src:openai-images] [src:claude-vision] Naive plain-text PDF extraction can read horizontally across column gaps and strip table grid structure, merging unrelated sentences and detaching numbers from their row and column headers. [src:pdfbot-paper] [src:pdf-structure-paper] [src:docling-paper] Layout-aware parsing looks for the reading order, the tables, and the figure captions, and its result depends on the document and the parser. [src:docling-paper] [src:azure-multimodal] [src:pdf-structure-paper]

Visual RAG retrieves candidate page images or structured layout blocks and passes only the top reranked pages into a vision-language model to stay within visual token budgets. [src:multimodal-rag-survey] [src:m3docrag-paper] For voice workflows, transcribing speech to intermediate text first (ASR -> LLM -> TTS) gives a text at each step for PII redaction, policy checks, tool calls, and audit logs [src:aws-transcribe-pii] [src:openai-voice] [src:livekit-pipelines] and makes the pipeline easier to debug, [src:livekit-pipelines] whereas native speech-to-speech models target lower conversational latency when direct audio turns matter most. [src:livekit-pipelines]

## Picture

```quarry-visual
caption: Multimodal RAG indexes layout-parsed blocks and visual embeddings, then passes top retrieved pages or layout blocks to a vision-language model to generate an answer. [src:multimodal-rag-survey] [src:m3docrag-paper]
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

Professional documents are often PDFs, and they can hold important information in figures, charts, screenshots, and scanned forms rather than in clean text. [src:pdf-structure-paper] [src:m3docrag-paper] [src:azure-multimodal] A text-only pipeline leaves that part out, so an answer about a chart has nothing to stand on. [src:m3docrag-paper]

## The rule

Resize images deliberately, and check the token cost against the model's own rules. [src:openai-images] [src:claude-vision] Use layout-aware parsing for tables and columns during ingestion. [src:docling-paper] [src:pdf-structure-paper] Retrieve the top candidate pages or figure crops before calling a vision-language model. [src:multimodal-rag-survey] [src:m3docrag-paper]

## How to do it

1. Inspect your corpus first: separate text-heavy pages, structured tables, charts/diagrams, and scanned pages.
2. Run layout-aware OCR or document parsing to convert tables into markdown or JSON with their row and column headers, and spot-check the result. [src:docling-paper]
3. Generate concise text summaries or multimodal page embeddings for figures and charts so they are searchable alongside text chunks. [src:azure-multimodal]
4. Compute the image tokens with the rules of your model and detail setting, resizing included, and downscale oversized scans before sending page images to a VLM. [src:openai-images] [src:claude-vision]
5. Cite the page and the region, with the unit and the origin of the coordinates, for example `{"url": "report.pdf#page=4", "box": [72, 310, 540, 402], "unit": "pt", "origin": "top-left"}`, so users can check extracted numbers against the page. [src:azure-multimodal] [src:multimodal-rag-survey]

## Worked example

```quarry-example
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/image-tile-token-budget
  title: Estimate GPT-4o image tokens at high detail
  code: |-
    import math

    def vision_tokens(width: int, height: int, tile: int = 512, per_tile: int = 170, base: int = 85) -> int:
        scale = min(1, 2048 / max(width, height))
        width, height = int(width * scale), int(height * scale)
        scale = min(1, 768 / min(width, height))
        width, height = int(width * scale), int(height * scale)
        return base + math.ceil(width / tile) * math.ceil(height / tile) * per_tile

    pages = [("slide_1", 1024, 512), ("scan_2", 1500, 1000), ("photo_3", 4000, 3000)]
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
    photo_3: 765 tokens
    Total visual tokens: 2295
  text: The function first fits the image into 2048 x 2048 pixels, then brings the shortest side down to 768, and counts the tiles of what is left. [src:openai-images] The photo of 4000 x 3000 pixels becomes 1024 x 768, which is 2 x 2 tiles, fewer than the 3 x 2 tiles of the scan at 1152 x 768. The numbers hold for GPT-4o; another model needs its own table.
```

## Trace

```quarry-trace
caption: Compare three strategies for querying complex PDF documents
columns:
- Approach
- Tables and charts
- Token cost
- Best fit
rows:
- cells:
  - Plain PDF text dump
  - Can mix columns and lose table structure; leaves out what only a graphic shows [src:pdfbot-paper] [src:pdf-structure-paper] [src:m3docrag-paper]
  - Depends on how much text is sent
  - Text-heavy PDFs in one column
  text: 'Its cost can also surprise: a whole document sent as text can take more tokens than a few retrieved pages. [src:multimodal-rag-survey]'
- cells:
  - Layout OCR + hybrid RAG
  - Can keep table structure and headings; leaves out what only a graphic shows [src:google-layout-parser] [src:pdf-structure-paper] [src:m3docrag-paper]
  - Limited by the chunk budget
  - Text with structured tables
  text: A number found together with its row and column header can be quoted; a bare number cannot. How often that works depends on the parser. [src:pdf-structure-paper]
- cells:
  - Hybrid index + top-k VLM pages
  - Can read charts, diagrams, and scans [src:azure-multimodal]
  - Limited by the number and size of page images
  - Slide decks, diagrams, mixed PDFs
  text: 'The page count is the lever on cost: the M3DocRAG experiments passed up to 4 pages to the model. [src:m3docrag-paper]'
```

## The trap

Downscaling a dense table or fine-print invoice screenshot too aggressively can make the model misread digits: in one test of multimodal LLMs, character recognition fell sharply below about 150 ppi. [src:claude-vision] [src:ocr-resolution-paper] Validate OCR/VLM numeric extraction on a small set of real documents at your chosen resolution and cross-check row totals programmatically.

## Quick checks

```quarry-quick
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/qc-tile-cost
  q: At high detail, GPT-4o shrinks a 1024 x 1024 chart image to 768 x 768 pixels, then counts 512 x 512 tiles at 170 tokens each plus a base of 85. How many visual tokens is that?
  a: "765 tokens (`85 + 2 * 2 * 170`)."
  why: "768 pixels need 2 tiles in each direction, so there are 4 tiles: `85 + 680 = 765`."
  cite: openai-images
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/qc-pdf-flatten
  q: Why can naive plain-text PDF extraction fail on two-column research papers and financial statements?
  a: It can read across the gap between columns and lose the table grid, which merges unrelated sentences and detaches numbers from their headers.
  why: A PDF can store text as pieces with positions rather than as columns and tables, so the extractor has to work out what belongs together.
  cite: docling-paper
- id: ai-engineering/tools-agents-and-multimodal/multimodal-models-and-rag/qc-audio-pipeline
  q: Why might a team choose an ASR -> LLM -> TTS pipeline over a speech-to-speech model for a support line that needs compliance logs and tool checks?
  a: The transcript gives a text that can be redacted, checked, and logged before the next step runs, and it makes the pipeline easier to debug.
  why: Each stage adds delay, so a team that needs the shortest response time may choose the other way.
  cite: openai-voice
```
