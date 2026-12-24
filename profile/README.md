<!-- OpenLumeo | GitHub organization profile -->
<p align="center">
  <a href="https://openlumeo.com/" target="_blank" rel="noopener noreferrer">
    <img src="assets/openlumeo-header.png" alt="Lumeo / OpenLumeo: AI research lab in India building open, mathematically verified compilers, financial verifiers, document engines, and local-first models." width="100%" />
  </a>
</p>

<h1 align="center">OpenLumeo</h1>
<p align="center"><strong>Building a future where anyone can make a model of their own.</strong></p>
<p align="center">Open, mathematically verified compilers, financial verifiers, document engines, and local-first models from <strong>Lumeo</strong> (AI Research Lab in India).</p>
<p align="center">
  <a href="https://openlumeo.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://nytro.openlumeo.com/">Nytro</a> &nbsp;·&nbsp;
  <a href="https://books.openlumeo.com/">Open Books</a> &nbsp;·&nbsp;
  <a href="https://openlumeo.com/research">Research</a> &nbsp;·&nbsp;
  <a href="https://discord.gg/tBz9fPC3V">Discord</a> &nbsp;·&nbsp;
  <a href="https://x.com/Lumeo_hq">X</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/company/lumeo-hq">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:info@openlumeo.com">info@openlumeo.com</a>
</p>

---

## Never ship an unverified number or an unproved binary.

General-purpose language models predict text, and unchecked native code trades safety for speed. In finance, tax reconciliation, ML inference, and systems software, "looks right" is not enough: balances either close to zero or they do not, and a compiled kernel is either mathematically proved safe or it is refused before it runs.

OpenLumeo builds two complementary pillars of **verifiable computing**:

1. **Proof-Carrying Native Compilation (`No Proof, No Binary`):** **[Nytro](https://nytro.openlumeo.com/)** compiles typed Python to C11, Apple Metal, and zero-SDK NVIDIA PTX speed only after discharging 22 formal safety rules and live Z3 SMT proofs, audited pre-`dlopen` by a standalone 384 KiB checker (`nytro-check`) in 130 µs.
2. **Neuro-Symbolic Numerical Verification (`Σ = 0, or Refuse`):** **[Open Books](https://books.openlumeo.com/)**, **[Lumeo Office](https://openlumeo.com/blogs/introducing-lumeo-office)**, and **[Folio 1 Nano](https://openlumeo.com/blogs/folio-1-nano)** pair models that read messy documents with deterministic kernels that verify exact arithmetic and source provenance before releasing proven JSON or atomic file edits.

```text
CODE PATH:       Python @verified  ──>  22 Rules + Z3 SMT  ──>  nytro-check (130 µs)  ──>  Native C11 / Metal / PTX
                                                                       │ (1-bit tamper or proof failure -> REJECT)

DOCUMENT PATH:   Financial File    ──>  Parse + Normalize  ──>  Open Books (Σ = 0 ?)  ──>  Proven JSON + Provenance
                                                                       │ (arithmetic mismatch -> REFUSE + exact delta)
```

---

## 01 / What we build

| Product / Artifact | Category | What it does | Status & License |
| :--- | :--- | :--- | :--- |
| **[Nytro (`v3.0.0`)](https://github.com/openlumeo/nytro)** | Formally verified Python compiler & MCP server | Compiles `@verified` Python to bounds-elided C11, Apple Metal, and zero-SDK NVIDIA PTX 8.0 with 22 formal safety rules, live Z3 SMT (`1,397/1,397 unsat`), a 384 KiB standalone auditor (`nytro-check`), and a built-in MCP 2025-03-26 server (`nytro-mcp`). **461× faster than Python** (100K-tick fixed-point VWAP), **7.27× faster than PyTorch CUDA** (1M FP64 options on NVIDIA A100), **130 µs** 1-bit tamper audit, zero runtime dependencies. | **Released (`v3.0.0`).** `pip install nytro` · [Website](https://nytro.openlumeo.com/) · [Docs](https://nytro.openlumeo.com/docs) · [Paper](https://nytro.openlumeo.com/research/nytro-paper) · [PyPI](https://pypi.org/project/nytro/). **Free for non-commercial research**; commercial use requires permission/license from `info@openlumeo.com`. |
| **[Open Books](https://github.com/openlumeo/OpenBooks)** | Financial verification kernel & MCP server | Deterministic release gate for bank statements, payment settlements, and tax documents. Extracts into exact fixed-point records and releases source-traced JSON only when the arithmetic balances (`Detect → Parse → Normalise → Balance`), or refuses with a typed diagnostic and exact delta. | **Released.** `npm i -g @lumeo_hq/openbooks` · [Workspace & Docs](https://books.openlumeo.com/) · [MCP Server](https://books.openlumeo.com/docs/mcp) · [npm](https://www.npmjs.com/package/@lumeo_hq/openbooks). Apache-2.0. |
| **[Folio 1 Nano](https://github.com/openlumeo/folio-1-nano)** | Compact local-first model (`33.5M` params) | Classifies 263 US and Indian tax forms offline on a laptop CPU. Achieved **96.1%** accuracy on 616 held-out pages with $0 API cost and zero cloud upload. | **Released.** [Hugging Face](https://huggingface.co/open-lumeo/folio-1-nano) · [Write-up](https://openlumeo.com/blogs/folio-1-nano). PolyForm Noncommercial 1.0.0. |
| **Lumeo Office**: [lumeo-docx](https://github.com/openlumeo/lumeo-docx) · [lumeo-xlsx](https://github.com/openlumeo/lumeo-xlsx) · [lumeo-pptx](https://github.com/openlumeo/lumeo-pptx) | Agent-safe Office editing (CLI, Python, MCP) | Lets AI agents edit existing Word, Excel, and PowerPoint files through atomic JSON operations: every change logged in a receipt, untouched parts preserved byte for byte, unsafe edits refused cleanly. On Paper Instruments' 61 Office tasks (5 models): **293/305 passed** vs 286/305 with **69% fewer tokens** and **62% lower cost**. | **Released (`0.1.0`).** `pip install lumeo-docx` / `lumeo-xlsx` / `lumeo-pptx` · [Write-up](https://openlumeo.com/blogs/introducing-lumeo-office). MIT or Apache-2.0. |
| **[lumeo-taxdoc-bench](https://github.com/openlumeo/lumeo-taxdoc-bench)** | Benchmark & per-page predictions | The 2,055-page tax-document classification benchmark and evaluation predictions behind *Beyond the Form Number*. | **Released.** [Hugging Face Dataset](https://huggingface.co/datasets/open-lumeo/lumeo-taxdoc-bench) · [Study](https://openlumeo.com/blogs/beyond-the-form-number). |
| **OpenDB · OpenNS · ReconBench** | Private-cloud databases, neuro-symbolic models & benchmarks | Linked-record verification databases, private-cloud models checked against client rules before release, and contamination-controlled multi-table reconciliation benchmarks. | **In build.** Published with measured evaluations upon release. |

---

## 02 / Latest research & technical publications

| Date | Publication | Focus |
| :--- | :--- | :--- |
| **Dec 2026** | **[Nytro: Formally Verified, Proof-Carrying Native Python Compilation](https://nytro.openlumeo.com/research/nytro-paper)** | 22-rule static verification, live Z3 SMT proofs, 384 KiB independent TCB (`nytro-check`), zero-SDK NVIDIA PTX 8.0, Apple Metal, and Free-Threaded Python 3.13t safety. |
| **Dec 2026** | **[Folio 1 Nano](https://openlumeo.com/blogs/folio-1-nano)** | Compact 33.5M-parameter tax-form classifier running offline on a laptop CPU across 263 US and Indian tax forms (96.1% accuracy on 616 held-out pages). |
| **Dec 2026** | **[Introducing Lumeo Office](https://openlumeo.com/blogs/introducing-lumeo-office)** | Atomic, receipt-backed Office editing engines for agents: 69% fewer tokens and 62% lower cost across 61 public Office tasks. |
| **Nov 2026** | **[Beyond the Form Number](https://openlumeo.com/blogs/beyond-the-form-number)** | Page-by-page cost and accuracy evaluation of tax-document classifiers on 2,055 pages (`lumeo-taxdoc-bench`). |
| **Nov 2026** | **[Introducing Open Books](https://openlumeo.com/blogs/introducing-open-books)** | Fail-closed financial statement extraction with exact fixed-point arithmetic and cell-level provenance. |

---

## 03 / What we hold ourselves to

1. **No Proof, No Binary (and `Σ = 0`, or Refuse).** Whether compiling Python to native C11/GPU code or reconciling a bank statement, outputs are released only when formal constraints hold. Violations are refused with exact counterexamples or exact numerical deltas.
2. **Independent, tiny trusted computing bases.** Proofs and conservation checks are auditable independently of the model or compiler that proposed them (`nytro-check` is 384 KiB with zero external Rust crates; Open Books binds every figure to its source page and row).
3. **Honest measurement and reproducible receipts.** Every headline number carries its exact workload, comparison baseline, hardware, and reproducible script or dataset. Coverage and refusal rates are reported side by side with accuracy.
4. **Clear licensing and ownership.** Research artifacts, benchmarks, and verifiers ship with explicit licenses so teams know exactly what is free for research and when a commercial license applies.

---

## 04 / Licensing & commercial inquiries

Each repository states its exact license in its `LICENSE` file:
- **Open Books** (`Apache-2.0`) and **Lumeo Office** (`MIT OR Apache-2.0`) are permissively licensed.
- **Nytro** (`Nytro Non-Commercial Research License v1.0`) and **Folio 1 Nano** (`PolyForm Noncommercial 1.0.0`) are **free for non-commercial research, academic, educational, and personal use**. Any commercial use or production business deployment requires prior written permission and a commercial license from OpenLumeo.

For commercial licenses, enterprise deployments, or research collaborations, email **[info@openlumeo.com](mailto:info@openlumeo.com)**.

---

## 05 / Get involved

- Try **[Nytro](https://nytro.openlumeo.com/docs)** (`pip install nytro` + `nytro mcp install`) or **[Open Books](https://books.openlumeo.com/docs/quickstart)** (`npm i -g @lumeo_hq/openbooks`) and open an issue if you find an edge case.
- Join the community on **[Discord](https://discord.gg/tBz9fPC3V)**.
- Follow along: **[openlumeo.com](https://openlumeo.com/)** · **[X (@Lumeo_hq)](https://x.com/Lumeo_hq)** · **[LinkedIn](https://www.linkedin.com/company/lumeo-hq)** · **[info@openlumeo.com](mailto:info@openlumeo.com)**

---

<p align="center">
  <img src="assets/openlumeo-mark.svg" alt="OpenLumeo mark" width="44" />
</p>
<p align="center"><strong>OpenLumeo</strong> · Lumeo AI Research Lab, India<br /><sub>Propose. Prove. Release, or refuse.</sub></p>
