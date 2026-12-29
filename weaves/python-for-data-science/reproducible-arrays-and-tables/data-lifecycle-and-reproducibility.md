---
id: "9d07c27c-3e59-56c9-81d9-d382b1b19a3f"
slug: data-lifecycle-and-reproducibility
title: Data lifecycle and reproducibility
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/reproducible-arrays-and-tables/data-lifecycle-and-reproducibility
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acm-dstf
    publisher: Association for Computing Machinery (ACM)
    title: Computing Competencies for Undergraduate Data Science Curricula
    url: https://dstf.acm.org/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: timbers-ds
    publisher: CRC Press / Chapman & Hall
    title: 'Data Science: A First Introduction (Python Edition)'
    url: https://python.datasciencebook.ca/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: py-venv
    publisher: Python Software Foundation
    title: 'Python 3 Standard Library: venv - Creation of virtual environments'
    url: https://docs.python.org/3/library/venv.html
    accessed: "2026-12-09"
    license: PSF-2.0
---

# Data lifecycle and reproducibility

## In plain words

The **data science lifecycle** is an iterative loop from framing a question and acquiring raw data to cleaning, exploring, modeling, and communicating results. A **reproducible workflow** keeps raw files read-only, pins package versions in an isolated environment, factors reusable logic into Python modules, and runs every notebook top to bottom from a fresh kernel. [src:acm-dstf] [src:timbers-ds]

Exploratory work fits inside **Jupyter notebooks**, where markdown narrative, code cells, and inline plots sit together. Notebooks accumulate hidden state, however, whenever cells are edited or executed out of order. Moving helper functions into `.py` modules under `src/` and importing them with standard `import` statements lets those functions be reused across notebooks, diffed in version control, and verified with automated tests outside interactive notebook state. [src:timbers-ds]

Reproducible projects separate directories by role: `data/raw/` holds untouched source files with recorded provenance (URL, download date, SHA-256 hash), `data/processed/` holds derived outputs from cleaning scripts, `src/` holds reusable Python modules, `notebooks/` holds numbered analysis steps, and `requirements.txt` or `pyproject.toml` pins exact dependency versions inside a virtual environment (`venv`). Automated assertion checks inspect row counts and schemas before any downstream chart or model runs. [src:acm-dstf] [src:py-venv]

## Picture

```quarry-visual
caption: Keep raw files read-only, move helpers into modules, and run notebooks top to bottom from a fresh kernel. [src:timbers-ds]
alt: Left-to-right flowchart from Raw data to Pinned venv, to src modules, to Notebook run, to Verified output.
text: Read-only inputs, pinned dependencies, and imported modules separate pipeline components. Restarting the kernel gives the notebook a clean namespace before the first cell runs, and later cells share that namespace and can use variables defined by earlier cells without stale state. [src:timbers-ds]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Raw[data/raw] --> Env[Pinned venv]
        Env --> Mod[src/*.py]
        Mod --> Nb[Notebook]
        Nb --> Out[Verified report]
    title: Reproducible analysis pipeline
  alt: Left-to-right flowchart from data/raw to Pinned venv, then src/*.py, then Notebook, then Verified report.
```

![Left-to-right flowchart from data/raw to Pinned venv, then src/*.py, then Notebook, then Verified report.](./assets/diagrams/data-lifecycle-and-reproducibility-picture-1.svg)

## Why it works

Hidden notebook state and unpinned library upgrades are common causes of analyses that behave differently when run on another machine or at a later date. [src:timbers-ds] Keeping raw data read-only, pinning package versions, and checking derived outputs with automated assertions record the inputs, environment, and intermediate expectations needed to rerun a pipeline from scratch. [src:acm-dstf]

## The rule

Never overwrite `data/raw/`, write cleaned outputs to `data/processed/`, pin library versions in a virtual environment, factor reusable functions into imported `.py` modules, and run Restart Kernel and Run All Cells before sharing a notebook. [src:timbers-ds] [src:py-venv]

## How to do it

1. Create an isolated environment with `python3 -m venv .venv`, install pinned packages from `requirements.txt`, and record package versions. [src:py-venv]
2. Store raw downloaded files untouched inside `data/raw/` with recorded provenance, and reserve `data/processed/` for derived outputs produced by your cleaning scripts. [src:acm-dstf]
3. Place reusable loading, cleaning, and validation functions in `src/` modules and import them into notebooks or CLI scripts. [src:acm-dstf]
4. Write explicit assertions (`assert`) checking expected columns, non-empty row counts, and key uniqueness at each pipeline boundary. [src:acm-dstf]
5. Before committing or sharing a notebook, clear outputs and run Restart Kernel and Run All Cells to check for dependencies on stale kernel state. [src:timbers-ds]

## Worked example

```quarry-example
- id: python-for-data-science/reproducible-arrays-and-tables/data-lifecycle-and-reproducibility/repro-check-script
  title: Hash raw data provenance and check cleaned pipeline output
  code: |-
    import hashlib

    def sha256_hex(payload: bytes) -> str:
        return hashlib.sha256(payload).hexdigest()

    def load_and_check(rows: list[dict]) -> list[dict]:
        clean = [r for r in rows if r["revenue"] >= 0]
        assert len(clean) > 0, "expected at least one valid row"
        assert len({r["order_id"] for r in clean}) == len(clean), "duplicate ids"
        return clean

    raw_csv = b"order_id,revenue\n101,45\n102,80\n"
    digest = sha256_hex(raw_csv)
    sample_rows = [{"order_id": 101, "revenue": 45}, {"order_id": 102, "revenue": 80}]
    checked = load_and_check(sample_rows)
    print("digest_hex_len:", len(digest))
    print("digest_matches_repeat:", digest == sha256_hex(raw_csv))
    print("valid_rows:", len(checked))
  stdin: ""
  output: |
    digest_hex_len: 64
    digest_matches_repeat: True
    valid_rows: 2
  text: Computing a SHA-256 hex digest produces a 64-character fingerprint of the exact raw input bytes, and `load_and_check` (defined inline here, and placed in a `src/` module in a multi-file project) asserts that at least one row survives filtering and that order IDs are unique before returning cleaned records. [src:acm-dstf] [src:timbers-ds]
```

## Trace

```quarry-trace
caption: Compare ad-hoc notebook habits against reproducible project practices [src:timbers-ds]
columns:
- Artifact
- Fragile habit
- Reproducible practice
rows:
- cells:
  - Raw input file
  - Edited manually in spreadsheet
  - Read-only in `data/raw/` with hash
  text: Undocumented manual edits can break the audit trail from source to chart. [src:acm-dstf]
- cells:
  - Dependencies
  - Global system Python install
  - Project `venv` + pinned versions
  text: Library upgrades can change defaults or numeric formatting silently. [src:py-venv]
- cells:
  - Notebook execution
  - Run cells in order 1, 5, 3, 2
  - Restart Kernel and Run All top-down
  text: Out-of-order execution can hide dependencies on variables left in memory after the cells that defined them were edited or removed. [src:timbers-ds]
- cells:
  - Helper logic
  - Copy-pasted across three notebooks
  - Imported from `src/` module with tests
  text: Importing a shared helper from `src/` calls one function definition instead of maintaining separate copies across notebooks. [src:acm-dstf]
```

## The trap

Deleting a cell that defined `cutoff = 10` does not erase `cutoff` from the active Jupyter kernel. Downstream cells continue using the cached binding until the notebook is run from a fresh kernel and hits a `NameError`. Run Restart Kernel and Run All Cells before sharing a notebook. [src:timbers-ds]

## Quick checks

```quarry-quick
- id: python-for-data-science/reproducible-arrays-and-tables/data-lifecycle-and-reproducibility/qc-hidden-state
  q: A Jupyter notebook works on your laptop, but fails with `NameError` when a colleague opens it and runs cells from top to bottom. What most likely happened?
  a: You ran cells out of order or deleted a cell whose variable stayed in kernel memory (hidden state).
  why: Jupyter kernels persist variables in memory even after a defining cell is edited or removed; running every cell top to bottom from a fresh kernel raises a `NameError` when execution reaches a cell that references an undefined variable.
  cite: timbers-ds
- id: python-for-data-science/reproducible-arrays-and-tables/data-lifecycle-and-reproducibility/qc-raw-immutable
  q: Why should cleaning scripts write outputs to `data/processed/` instead of overwriting files inside `data/raw/`?
  a: Writing derived outputs to `data/processed/` keeps the original source bytes in `data/raw/` intact so cleaning scripts can be rerun from the raw files or checked against recorded provenance.
  why: Once raw data is overwritten in place, the original source bytes and any rows dropped by an earlier script are no longer on disk.
  cite: acm-dstf
- id: python-for-data-science/reproducible-arrays-and-tables/data-lifecycle-and-reproducibility/qc-module-vs-notebook
  q: When should a data-cleaning function move out of a notebook cell and into a `.py` module under `src/`?
  a: When it is reused across notebooks or scripts, or when it needs version-controlled diffs and automated unit tests outside interactive notebook state.
  why: Python modules can be imported across notebooks, diffed in version control, and run under automated test checks outside interactive notebook state.
  cite: acm-dstf
```
