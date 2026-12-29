---
id: "68cfa0f5-de0b-56ec-b078-77adf355ab21"
slug: multimodal-llms-vision-encoders-and-tool-tokens
title: Multimodal LLMs, vision encoders, and tool tokens
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: transformers-and-llms/modern-decoder-architectures-and-moe/multimodal-llms-vision-encoders-and-tool-tokens
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: dosovitskiy-vit
    publisher: ICLR / arXiv
    title: 'An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale'
    url: https://arxiv.org/pdf/2010.11929
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: "3.1 Vision Transformer (ViT)"
  - id: liu-llava
    publisher: NeurIPS / arXiv
    title: Visual Instruction Tuning
    url: https://arxiv.org/pdf/2304.08485
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: liu-llava-1-5
    publisher: arXiv
    title: Improved Baselines with Visual Instruction Tuning
    url: https://arxiv.org/pdf/2310.03744
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: vlm-inference-survey
    publisher: ACL Findings / arXiv
    title: 'Efficient Inference for Large Vision-Language Models: Bottlenecks, Techniques, and Prospects'
    url: https://arxiv.org/pdf/2604.05546
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: smolvlm
    publisher: arXiv
    title: 'SmolVLM: Redefining small and efficient multimodal models'
    url: https://arxiv.org/pdf/2504.05299
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: idefics2
    publisher: arXiv
    title: What matters when building vision-language models?
    url: https://arxiv.org/pdf/2405.02246
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: d2l
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.5: Vision Transformer (ViT)'
    url: https://d2l.ai/chapter_transformers/vision-transformer.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-encoder-decoder
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning, section 11.4: Encoders, Decoders, and Cross-Attention'
    url: https://d2l.ai/chapter_transformers/encoders-decoders.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: "11.4.4 Cross-Attention as an Interface: Fixed-Size Latent Bottlenecks"
  - id: pytorch-pixel-unshuffle
    publisher: PyTorch
    title: 'PyTorch 2.16 documentation: PixelUnshuffle'
    url: https://docs.pytorch.org/docs/2.16/generated/torch.nn.PixelUnshuffle.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: hf-docs
    publisher: Hugging Face
    title: 'Transformers Documentation: LLaVa'
    url: https://huggingface.co/docs/transformers/model_doc/llava
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: hf-tokenizer
    publisher: Hugging Face
    title: 'Transformers Documentation: Tokenizer'
    url: https://huggingface.co/docs/transformers/main_classes/tokenizer
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: hf-kv-cache
    publisher: Hugging Face
    title: 'Transformers Documentation: Cache strategies'
    url: https://huggingface.co/docs/transformers/kv_cache
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Iterative generation
  - id: hf-agents-course
    publisher: Hugging Face
    title: 'AI Agents Course, unit 1: Actions: Enabling the Agent to Engage with Its Environment'
    url: https://huggingface.co/learn/agents-course/unit1/actions
    accessed: "2026-12-24"
    license: Apache-2.0
    section: The Stop and Parse Approach
  - id: hf-function-calling
    publisher: Hugging Face
    title: 'AI Agents Course, bonus unit 1: What is Function Calling?'
    url: https://huggingface.co/learn/agents-course/bonus-unit1/what-is-function-calling
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: hermes-2-pro
    publisher: Nous Research
    title: 'Hermes 2 Pro - Llama-3 8B: model page'
    url: https://huggingface.co/NousResearch/Hermes-2-Pro-Llama-3-8B
    accessed: "2026-12-24"
    license: Llama 3 Community License
    section: Prompt Format for Function Calling
---

# Multimodal LLMs, vision encoders, and tool tokens

## In plain words

Vision-language models built on a decoder-only LLM usually project an image into vectors of the decoder's own width, `d_model`, and place them in one token sequence with the text; structured tool calls and their results enter the sequence as text tokens. [src:vlm-inference-survey] [src:hermes-2-pro] A **Vision Transformer (ViT)** splits a preprocessed RGB image of resolution `(H, W, C)` (with `H` and `W` divisible by `P`) into `N_p = (H / P) * (W / P)` non-overlapping square patches of size `P x P`, flattens each patch into a vector of length `P^2 * C`, and applies a linear **patch embedding** plus learned position embeddings before running bidirectional self-attention across all patches. [src:dosovitskiy-vit] [src:d2l]

To connect a pretrained vision encoder (width `d_vis`) to a pretrained text LLM (width `d_llm`), **vision-language models (VLMs)** insert a trainable **connector** (such as a two-layer MLP projector in LLaVA-1.5, spatial pooling or pixel unshuffle, or a Perceiver cross-attention resampler) [src:liu-llava-1-5] [src:smolvlm] [src:idefics2] that maps `(N_p, d_vis)` features to `(N_vis, d_llm)` visual embeddings. [src:vlm-inference-survey] [src:liu-llava-1-5] Those visual vectors replace `<image>` placeholder slots inside the text token sequence, so text and visual tokens enter the exact same causal decoder layers and share one KV cache. [src:hf-docs] [src:vlm-inference-survey]

External actions (calculator calls, code execution, database queries) follow the same token-stream abstraction. [src:hf-agents-course] Many tool-calling protocols reserve dedicated **special control tokens** (such as `<tool_call>`, `</tool_call>`, `<tool_response>`, `</tool_response>`) whose embeddings sit inside `E`. [src:hf-function-calling] [src:hermes-2-pro] [src:hf-tokenizer] During generation, the serving runtime or application detects and parses the emitted tool call (for example upon a protocol-specific closing stop token), pauses autoregressive decoding, executes the external function using the parsed arguments, formats and tokenizes the returned payload in the model's expected response format, feeds those response tokens through the decoder so it computes and caches their KV entries, and resumes generation. [src:hf-agents-course] [src:hermes-2-pro] [src:hf-kv-cache]

## Picture

```quarry-visual
caption: Image patches pass through a vision encoder and connector into d_llm embeddings, interleaving with text and tool-delimiter tokens inside one decoder stream. [src:smolvlm] [src:hermes-2-pro]
alt: Flowchart showing Image going through Patch Split, Vision Encoder, and MLP Projector to visual embeddings, while Text and Tool tokens pass through Embedding Table E; both concatenate into one Interleaved Sequence entering the Causal LLM Decoder.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        IMG[Image H x W x C] --> PATCH[Patch split P x P]
        PATCH --> VIT[Vision Encoder d_vis]
        VIT --> PROJ[MLP Projector -> d_llm]
        TXT[Text + Tool tokens] --> EMB[Embedding table E -> d_llm]
        PROJ --> CAT[Interleaved Sequence T x d_llm]
        EMB --> CAT
        CAT --> DEC[Causal LLM Decoder]
    title: Unified multimodal and tool-token stream
  alt: Flowchart showing Image going through Patch Split, Vision Encoder, and MLP Projector to visual embeddings, while Text and Tool tokens pass through Embedding Table E; both concatenate into one Interleaved Sequence entering the Causal LLM Decoder.
```

![Flowchart showing Image going through Patch Split, Vision Encoder, and MLP Projector to visual embeddings, while Text and Tool tokens pass through Embedding Table E; both concatenate into one Interleaved Sequence entering the Causal LLM Decoder.](./assets/diagrams/multimodal-llms-vision-encoders-and-tool-tokens-picture-1.svg)

## Why it works

Every visual token that the connector outputs occupies a full sequence position inside the LLM decoder, adding to quadratic prefill attention compute (`O(T^2)`) and linear KV-cache memory (`O(T)`) alongside text tokens. [src:vlm-inference-survey] An image that arrives as `576` visual tokens uses as much context as `576` tokens of text.

## The rule

Count visual tokens from the actual patch grid `(H_grid, W_grid)` after image preprocessing (`(H / P) * (W / P)` when `H` and `W` are divisible by `P`; non-overlapping stride-`s` spatial pooling or pixel unshuffle yields `N_p / s^2` tokens when both grid dimensions are divisible by `s`, giving one quarter for `2 x 2` on even grid dimensions) before concatenating into the context window, [src:d2l] [src:smolvlm] [src:pytorch-pixel-unshuffle] and keep the model's own delimiter protocol: where it defines atomic special tokens for images and tools, keep their trained IDs and exclude them from BPE merges. [src:hf-tokenizer]

## How to do it

1. Resize or tile the input image into resolutions divisible by patch size `P` (such as `P = 14` or `16`) and count total visual tokens `N_p` across all tiles. [src:dosovitskiy-vit] [src:d2l] [src:liu-llava-1-5]
2. Encode patches with the vision encoder to obtain `(N_p, d_vis)` features and optionally apply non-overlapping stride-2 `2 x 2` spatial pooling or pixel unshuffle (when both patch-grid dimensions are even) to yield one quarter as many visual tokens. [src:vlm-inference-survey] [src:smolvlm] [src:pytorch-pixel-unshuffle]
3. Project the visual feature tensor (shape `(N_vis, d_vis)` without pixel unshuffle, or `(N_vis, s^2 * d_vis)` such as `(N_vis, 4 * d_vis)` after `2 x 2` pixel unshuffle) through the trained connector into the decoder's residual width `d_llm`: an MLP projector preserves the token count `(N_vis, d_llm)`, whereas a Perceiver/Q-Former resampler outputs a fixed count `(M, d_llm)` set by its `M` learned queries. [src:pytorch-pixel-unshuffle] [src:vlm-inference-survey] [src:idefics2]
4. Splice projected visual rows into the decoder sequence: when starting from a text embedding tensor containing `k` single-token `<image>` placeholders and replacing each placeholder with its `N_(vis,j)` projected visual rows, total sequence length becomes `T_text - k + sum_j N_(vis,j)` (or `T_text - 1 + N_vis` for a single image); when concatenating separate text, projected visual, and tool embedding blocks directly without placeholder slots, total sequence length equals the sum of the block lengths.
5. Configure the inference runtime with the model's protocol-specific tool-call parser or stop token IDs so returned tool payloads are formatted, tokenized, and fed through the decoder before resuming generation. [src:hf-agents-course] [src:hermes-2-pro]

## Worked example

```quarry-example
- id: transformers-and-llms/modern-decoder-architectures-and-moe/multimodal-llms-vision-encoders-and-tool-tokens/patch-projector-and-sequence-concat
  title: Calculate ViT patch token counts and assemble an interleaved text-vision-tool sequence
  code: |
    import numpy as np

    H, W, C, P = 224, 224, 3, 16
    n_patches = (H // P) * (W // P)
    patch_raw_dim = P * P * C

    print(f"Image {H}x{W}x{C}, patch {P}x{P} -> {n_patches} visual tokens (raw dim {patch_raw_dim})")

    rng = np.random.default_rng(4)
    n_vis_demo, d_v, d_l = 4, 6, 8
    vis_feats = rng.normal(size=(n_vis_demo, d_v))
    W1 = rng.normal(0.0, 0.3, size=(d_v, d_l))
    W2 = rng.normal(0.0, 0.3, size=(d_l, d_l))
    proj = np.maximum(0.0, vis_feats @ W1) @ W2

    text_prefix = rng.normal(size=(3, d_l))
    tool_call_tok = rng.normal(size=(2, d_l))
    seq = np.concatenate([text_prefix, proj, tool_call_tok], axis=0)

    T_seq = seq.shape[0]
    print("Projected visual shape:", proj.shape)
    print("Combined decoder sequence shape:", seq.shape)
    print("Full attention matrix size (T^2):", T_seq ** 2)
    print("Causal visible pairs T(T+1)/2:", T_seq * (T_seq + 1) // 2)
  stdin: ""
  output: |
    Image 224x224x3, patch 16x16 -> 196 visual tokens (raw dim 768)
    Projected visual shape: (4, 8)
    Combined decoder sequence shape: (9, 8)
    Full attention matrix size (T^2): 81
    Causal visible pairs T(T+1)/2: 45
  text: A `224 x 224 x 3` image with `16 x 16` patches yields `14 * 14 = 196` visual tokens (each flattening `16 * 16 * 3 = 768` raw values). In this tensor-shape trace (random vectors stand in for real embeddings), projecting 4 visual features through a 2-layer ReLU MLP into `d_l = 8` and concatenating 3 text prefix tokens plus 2 tool-call tokens yields a single `(9, 8)` decoder tensor whose full attention matrix has `81` entries (`9^2`), of which `45` pairs are visible under a causal mask.
```

## Trace

```quarry-trace
caption: Compare visual-to-LLM connector designs on token count and spatial detail
columns:
- Connector type
- Output visual tokens
- Architectural tradeoff
rows:
- cells:
  - Linear / 2-layer MLP (LLaVA)
  - All N_p patch tokens
  - Preserves every spatial grid cell while growing decoder sequence length with image resolution
  text: Maps each vision patch vector directly into `d_llm` via linear or MLP layers; high-resolution multi-tile inputs can exceed thousands of visual tokens. [src:liu-llava] [src:vlm-inference-survey]
- cells:
  - Spatial pooling / pixel unshuffle
  - N_p / s^2 when grid dims are divisible by s
  - Spatial pooling aggregates each s x s neighborhood; pixel unshuffle rearranges each s x s neighborhood into channels before projection
  text: For example, the `576` patches of a `24 x 24` grid become `144` tokens at `s = 2`. [src:pytorch-pixel-unshuffle] [src:smolvlm]
- cells:
  - Cross-attention resampler (Q-Former)
  - Fixed M learned queries
  - Caps decoder visual tokens at constant M regardless of input image patch count
  text: Fixed `M` bounds the decoder's visual-token count and its associated decoder cost while compressing fine spatial text or small details into `M` vectors; vision encoding and resampler cross-attention still grow with input patch count. [src:vlm-inference-survey] [src:d2l-encoder-decoder]
```

## The trap

Downscaling dense document or chart screenshots to a single `224 x 224` tile can lose the small text the model has to read, while splitting high-resolution images into many unpooled tiles without budgeting `N_vis` can use up the model's context window and KV cache. [src:idefics2] [src:smolvlm] [src:vlm-inference-survey]

## Quick checks

```quarry-quick
- id: transformers-and-llms/modern-decoder-architectures-and-moe/multimodal-llms-vision-encoders-and-tool-tokens/vit-patch-count
  q: A vision encoder with patch size `P = 14` encodes a `336 x 336` image with neither spatial pooling nor pixel unshuffle applied after the encoder and before the projector. How many visual patch tokens enter the projector?
  a: '`(336 / 14) * (336 / 14) = 24 * 24 = 576` visual tokens.'
  why: Each `14 x 14` non-overlapping square becomes one patch embedding token.
  cite: dosovitskiy-vit
- id: transformers-and-llms/modern-decoder-architectures-and-moe/multimodal-llms-vision-encoders-and-tool-tokens/vlm-projector-purpose
  q: Why does a LLaVA-style multimodal model place an MLP projector between the vision encoder and the text LLM?
  a: To map the vision encoder's output dimension `d_vis` and feature space into the text decoder's embedding dimension `d_llm` and semantic space.
  why: Pretrained vision encoders and text LLMs are trained independently with different hidden widths and coordinate spaces.
  cite: liu-llava
- id: transformers-and-llms/modern-decoder-architectures-and-moe/multimodal-llms-vision-encoders-and-tool-tokens/tool-token-runtime-loop
  q: When a model emits a `<tool_call>` block during generation, does the transformer itself execute the external tool inside its forward pass?
  a: No; the serving runtime or application parses the generated tool call (for example upon a protocol-specific closing stop token), executes the external tool, formats and tokenizes the returned value in the model's expected response format, and feeds those tokens back through the decoder.
  why: The LLM only predicts token distributions; orchestration software parses emitted calls, executes external functions, and passes formatted results back into the decoder to compute their KV entries.
  cite: hermes-2-pro
```
