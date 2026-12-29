---
id: dd505f48-f32b-5635-bcdd-4d377087895a
slug: lstms-grus-and-gated-memory
title: LSTMs, GRUs, and gated memory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: deep-learning/recurrent-attention-and-sequence-models/lstms-grus-and-gated-memory
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: d2l-modern-rnn
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: Modern Recurrent Neural Networks'
    url: https://d2l.ai/chapter_recurrent-modern/index.html
    accessed: "2026-12-10"
    license: CC BY-SA 4.0
  - id: goodfellow-dl
    publisher: MIT Press
    title: 'Deep Learning: Chapter 10: Sequence Modeling: Recurrent and Recursive Nets'
    url: https://www.deeplearningbook.org/
    accessed: "2026-12-10"
    license: All rights reserved
  - id: cs224n
    publisher: Stanford University
    title: 'CS224n Natural Language Processing with Deep Learning: LSTM, GRU, and Seq2Seq'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-10"
    license: All rights reserved
---

# LSTMs, GRUs, and gated memory

## In plain words

A **Long Short-Term Memory (LSTM)** cell splits recurrent state into a short-term hidden vector `h_t` and a dedicated **cell state** `c_t`, controlled by three sigmoid gates in `(0, 1)` and one `tanh` candidate: input gate `i_t = sigmoid(x_t W_xi + h_(t-1) W_hi + b_i)`, forget gate `f_t = sigmoid(x_t W_xf + h_(t-1) W_hf + b_f)`, output gate `o_t = sigmoid(x_t W_xo + h_(t-1) W_ho + b_o)`, and candidate `g_t = tanh(x_t W_xg + h_(t-1) W_hg + b_g)`. The cell state updates elementwise as `c_t = f_t * c_(t-1) + i_t * g_t`, and the exposed hidden state is `h_t = o_t * tanh(c_t)`. Because `c_t` adds `i_t * g_t` onto `f_t * c_(t-1)` without passing `c_(t-1)` through another dense matrix multiply, the direct partial derivative `dc_t / dc_(t-1)` equals `f_t` elementwise. [src:d2l-modern-rnn] [src:goodfellow-dl]

A **Gated Recurrent Unit (GRU)** merges `c_t` and `h_t` into a single state vector `h_t` and uses two gates instead of three: a **reset gate** `r_t = sigmoid(x_t W_xr + h_(t-1) W_hr + b_r)` and an **update gate** `z_t = sigmoid(x_t W_xz + h_(t-1) W_hz + b_z)`. The candidate state `h_tilde = tanh(x_t W_xh + (r_t * h_(t-1)) W_hh + b_h)` uses `r_t` to gate how much past state enters the candidate, and `h_t = (1 - z_t) * h_(t-1) + z_t * h_tilde` interpolates linearly between carrying forward `h_(t-1)` and writing `h_tilde`. This structure uses 3/4 the affine projections (3 vs 4: two gates plus one candidate, versus three gates plus one candidate) of an LSTM of identical hidden width `H`. [src:d2l-modern-rnn] [src:cs224n]

Two architectural patterns wrap gated cells for full sequences. A **bidirectional RNN** runs one recurrent pass left-to-right (`h_fwd_t`) and an independent pass right-to-left (`h_bwd_t`), concatenating `[h_fwd_t; h_bwd_t]` so every position incorporates both past and future tokens (requiring the complete input sequence before step 1). A **sequence-to-sequence (encoder-decoder) RNN** encodes a source sequence into a fixed-length final state vector `c` and decodes target tokens from `c`; compressing an arbitrary-length input into one vector of fixed dimension `H` creates an **information bottleneck** whose fixed capacity does not grow with source length. [src:d2l-modern-rnn] [src:cs224n]

## Picture

```quarry-visual
caption: The LSTM cell state c_t runs along an additive top path gated elementwise by f_t and i_t. [src:d2l-modern-rnn]
alt: 'A left-to-right diagram of an LSTM cell: c_(t-1) passes through multiply-by-f_t and add-(i_t * g_t) along the top lane to produce c_t, while inputs x_t and h_(t-1) feed gates f_t, i_t, g_t, and o_t, and tanh(c_t) multiplied by o_t yields h_t.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Cprev((c_t-1)) --> MulF[x f_t]
        MulF --> AddC[+ i_t*g_t]
        AddC --> Ct((c_t))
        In[x_t and h_t-1] --> F[f_t sigmoid]
        In --> IG[i_t and g_t]
        In --> O[o_t sigmoid]
        F --> MulF
        IG --> AddC
        Ct --> Tanh[tanh]
        Tanh --> MulO[x o_t]
        O --> MulO
        MulO --> Ht((h_t))
    title: LSTM cell state highway and gate connections
  alt: 'A left-to-right diagram of an LSTM cell: c_(t-1) passes through multiply-by-f_t and add-(i_t * g_t) along the top lane to produce c_t, while inputs x_t and h_(t-1) feed gates f_t, i_t, g_t, and o_t, and tanh(c_t) multiplied by o_t yields h_t.'
```

![A left-to-right diagram of an LSTM cell: c_(t-1) passes through multiply-by-f_t and add-(i_t * g_t) along the top lane to produce c_t, while inputs x_t and h_(t-1) feed gates f_t, i_t, g_t, and o_t, and tanh(c_t) multiplied by o_t yields h_t.](./assets/diagrams/lstms-grus-and-gated-memory-picture-1.svg)

## Why it works

Plain RNNs rewrite the entire hidden state through one shared matrix multiply at every step, coupling memory retention and output readout together. [src:goodfellow-dl] Gated recurrences decouple retention from writing through elementwise gates, while the encoder-decoder bottleneck directly motivated adding attention over all encoder states. [src:cs224n]

## The rule

Initialize LSTM forget-gate bias `b_f` positive (commonly `1` to `2`) to favor retention at initialization (with zero input and recurrent contributions, `b_f = 1` gives `sigmoid(1) ~= 0.731` and `b_f = 2` gives `sigmoid(2) ~= 0.881`), reserve bidirectional layers for offline encoding where future tokens are available, and add attention rather than relying on one final hidden vector for long source sequences. [src:d2l-modern-rnn] [src:cs224n]

## How to do it

1. Count parameter cost before choosing width `H`: an LSTM layer uses `4 * ((d_in + H) * H + H)` weights and biases (4 affine projections: 3 gates plus 1 candidate), whereas a GRU uses `3 * ((d_in + H) * H + H)` (3 affine projections: 2 gates plus 1 candidate). [src:d2l-modern-rnn]
2. Initialize the forget-gate bias slice `b_f` to `1` so that when input and recurrent contributions sum to zero, `sigmoid(1) ~= 0.731` favors retention across early steps. [src:goodfellow-dl]
3. Pack the four LSTM affine projections (`i, f, o, g`) into one matrix multiply of width `4 * H` (`[x_t, h_(t-1)] @ W + b`), then slice into four `(B, H)` tensors. [src:d2l-modern-rnn]
4. Use bidirectional wrapping only on encoders with full-sequence visibility; keep autoregressive decoders strictly unidirectional. [src:cs224n]
5. When implementing seq2seq, feed ground-truth previous tokens during training (**teacher forcing**) and verify inference decoding against the model's own generated tokens. [src:d2l-modern-rnn]

## Worked example

```quarry-example
- id: deep-learning/recurrent-attention-and-sequence-models/lstms-grus-and-gated-memory/lstm-and-gru-single-step-numpy
  title: Trace one LSTM cell update and one GRU interpolation step in NumPy
  code: |-
    import numpy as np

    def sigmoid(z):
        return 1.0 / (1.0 + np.exp(-z))

    # Single-step LSTM cell (1D state) showing additive cell path dc_t/dc_(t-1) = f_t
    c_prev = 2.0
    i_t = sigmoid(0.8)
    f_t = sigmoid(2.2)
    o_t = sigmoid(0.5)
    g_t = np.tanh(0.4)
    c_t = f_t * c_prev + i_t * g_t
    h_lstm = o_t * np.tanh(c_t)
    print(f"LSTM gates: i={i_t:.4f}, f={f_t:.4f}, o={o_t:.4f}, g={g_t:.4f}")
    print(f"LSTM state: c_t={c_t:.4f}, h_t={h_lstm:.4f}, dc_t/dc_prev={f_t:.4f}")

    # Single-step GRU interpolation h_t = (1 - z_t) * h_prev + z_t * h_tilde
    h_prev = 1.5
    z_t = sigmoid(-0.7)
    r_t = sigmoid(0.3)
    h_tilde = np.tanh(0.6 + 0.5 * (r_t * h_prev))
    h_gru = (1.0 - z_t) * h_prev + z_t * h_tilde
    print(f"GRU gates: z={z_t:.4f}, r={r_t:.4f}, h_tilde={h_tilde:.4f} -> h_t={h_gru:.4f}")
  stdin: ""
  output: |
    LSTM gates: i=0.6900, f=0.9002, o=0.6225, g=0.3799
    LSTM state: c_t=2.0627, h_t=0.6027, dc_t/dc_prev=0.9002
    GRU gates: z=0.3318, r=0.5744, h_tilde=0.7742 -> h_t=1.2592
  text: With forget gate `f_t = 0.9002`, the LSTM retains `90.02%` of `c_prev = 2.0` and adds `i_t * g_t = 0.2622`, yielding `c_t = 2.0627` with direct cell-path derivative `dc_t / dc_prev = 0.9002`. In the GRU, update gate `z_t = 0.3318` blends `66.82%` of `h_prev = 1.5` with `33.18%` of candidate `h_tilde = 0.7742` to yield `h_t = 1.2592`. [src:d2l-modern-rnn]
```

## Trace

```quarry-trace
caption: Compare recurrent cell architectures and sequence wrappers [src:d2l-modern-rnn]
columns:
- Architecture
- State vectors and gates
- Relative params (vs plain RNN)
rows:
- cells:
  - Plain tanh RNN
  - "1 state (h_t), 0 gates"
  - "1x"
  text: Each step recomputes `h_t = tanh(x_t W_xh + h_(t-1) W_hh + b)` with no elementwise retention gate. [src:d2l-modern-rnn]
- cells:
  - GRU
  - "1 state (h_t), 2 gates (r_t, z_t)"
  - "3x"
  text: Couples forgetting and writing through complementary weights `(1 - z_t)` and `z_t`. [src:d2l-modern-rnn]
- cells:
  - LSTM
  - "2 states (c_t, h_t), 3 gates (i_t, f_t, o_t)"
  - "4x"
  text: Separates internal cell memory `c_t` from exposed hidden state `h_t` via output gate `o_t`. [src:goodfellow-dl]
- cells:
  - Bidirectional encoder
  - Forward + backward cells concatenated
  - "2x single-direction cell"
  text: Reads both directions for fixed inputs; incompatible with causal left-to-right decoding. [src:cs224n]
```

## The trap

Placing a bidirectional LSTM or GRU inside a causal language model or decoder leaks future target tokens directly into earlier positions through the backward pass. Validation perplexity then drops artificially during teacher-forced evaluation while autoregressive generation collapses because future tokens do not exist at inference time. [src:cs224n]

## Quick checks

```quarry-quick
- id: deep-learning/recurrent-attention-and-sequence-models/lstms-grus-and-gated-memory/lstm-cell-state-highway
  q: In an LSTM update `c_t = f_t * c_(t-1) + i_t * g_t`, what is the direct partial derivative `dc_t / dc_(t-1)` along the cell-state lane?
  a: It equals the elementwise forget gate `f_t`, bypassing dense recurrent weight matrix multiplication along that direct path.
  why: When `f_t` stays near `1`, gradients travel backward across multiple steps with minimal attenuation along the additive cell path.
  cite: d2l-modern-rnn
- id: deep-learning/recurrent-attention-and-sequence-models/lstms-grus-and-gated-memory/gru-vs-lstm-structure
  q: How does a GRU simplify the internal structure of an LSTM cell?
  a: A GRU merges cell and hidden state into one vector `h_t` and replaces three gates with two gates (reset `r_t` and update `z_t`), cutting per-layer affine projections (gates plus candidate) from 4 to 3.
  why: Using `(1 - z_t)` and `z_t` ties memory retention and new-candidate writing to a single interpolation weight.
  cite: d2l-modern-rnn
- id: deep-learning/recurrent-attention-and-sequence-models/lstms-grus-and-gated-memory/seq2seq-fixed-bottleneck
  q: What architectural bottleneck occurs in a plain encoder-decoder RNN without attention?
  a: The entire source sequence of arbitrary length `L` must be compressed into a single fixed-dimensional context vector (the encoder's final state) before decoding begins.
  why: A fixed vector capacity cannot scale proportionally with input length, losing fine-grained detail from early tokens.
  cite: cs224n
```
