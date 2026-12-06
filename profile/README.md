<!-- OpenLumeo | GitHub organization profile -->
<p align="center">
  <a href="https://www.openlumeo.com/">
    <img src="assets/openlumeo-header.svg" alt="OpenLumeo: open-source symbolic verification, benchmarks and open-weight models for verifiable numerical reasoning, by Lumeo Labs. A model proposes a plan and executable checks; the Open Books kernel verifies that debits minus credits equal zero; the result is released as proven JSON or refused with the exact delta." width="100%" />
  </a>
</p>

<h1 align="center">OpenLumeo</h1>
<p align="center"><strong>Open-source symbolic verification, benchmarks and open-weight models for verifiable numerical reasoning.</strong></p>
<p align="center">The open research and verification ecosystem of <strong>Lumeo Labs</strong>.</p>
<p align="center">
  <a href="https://www.openlumeo.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://books.openlumeo.com/">Open Books docs</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/company/openlumeo/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://x.com/openlumeo">X / Twitter</a>
</p>

---

## Never ship an unverified number from an LLM.

General-purpose language models predict text. They split digits into arbitrary tokens, flatten tables
into sentences and produce numbers that look right. In a ledger, a reconciliation or a tax return,
looking right is not enough: the books either balance or they do not.

OpenLumeo builds the open pieces of a different approach: **neuro-symbolic verification**. A model
proposes a structured plan and executable checks (`<exec_decimal>`, `<exec_sql>`); a deterministic
symbolic kernel verifies the conservation laws in exact fixed-point arithmetic before anything is
released. Every number carries its provenance, or the output is refused with a typed diagnostic and
the exact delta.

```text
MODEL  ──>  plan + <exec_decimal> / <exec_sql>  ──>  OPEN BOOKS KERNEL:  Σ debits − Σ credits = 0 ?
                                                                │
                                         ┌──────────────────────┴──────────────────────┐
                                         │                                             │
                                     RELEASE                                        REFUSE
                         proven JSON + page/row/cell provenance        typed diagnostic + the exact delta
```

## 01 / What we build

| Artifact | Category | What it does | Status |
| :--- | :--- | :--- | :--- |
| **[Open Books](https://github.com/openlumeo/OpenBooks)** | Symbolic verification kernel & MCP server | A deterministic release gate: parses financial files (bank statements, payment-gateway exports, Indian tax documents, Excel workpapers) into fixed-point records, and releases one proven JSON document only when the file's own arithmetic balances (`Detect → Parse → Normalise → Balance`). Otherwise it refuses with a typed reason. | **Early release.** `npm i -g @lumeo_hq/openbooks` or `pip install openbooks`; [docs](https://books.openlumeo.com/), [MCP server](https://books.openlumeo.com/docs/mcp). Trained and tested on synthetic data only. |
| **[lumeo-taxdoc-bench](https://github.com/openlumeo/lumeo-taxdoc-bench)** | Benchmark & predictions | The benchmark and per-page predictions behind *Beyond the Form Number*: tax-document classification measured page by page. | **Released.** |
| **Lumeo Office**: [lumeo-xlsx](https://github.com/openlumeo/lumeo-xlsx) · [lumeo-docx](https://github.com/openlumeo/lumeo-docx) · [lumeo-pptx](https://github.com/openlumeo/lumeo-pptx) | Agent-safe Office editing (CLI, MCP server, Python) | Lets AI agents edit existing Excel, Word and PowerPoint files through JSON ops: all or nothing, every change in a receipt, untouched parts kept byte for byte, unsafe edits refused with ready-to-run fixes. On Paper Instruments' published Office evals (61 tasks, 5 models): 293/305 vs 286/305 for Paper's own libraries, with 69% fewer tokens. | **Released (0.1.0).** `pip install lumeo-xlsx` / `lumeo-docx` / `lumeo-pptx`, or a binary from each repo's releases. |
| **ReconBench** | Benchmark & hybrid dataset | A contamination-controlled benchmark for zero-residual numerical reasoning: multi-table reconciliation, fee and FX decomposition, tamper refusal and cell-level provenance. | **In development.** Results will be published with the release. |
| **Lumeo-Recon v1** | Open-weight reasoning model | A compact model post-trained with RLVR to emit executable decimal and SQL checks and verified reconciliation plans for bipartite and multi-hop ledger matching. | **In development.** Weights, evaluations and limitations will be published with the release. |

Every release is documented with its actual evaluation results, its data (synthetic or real), its
limitations and its license. A listing above is not a claim about performance until those results
are published.

## 02 / What we hold ourselves to

1. **Neuro-symbolic verification (`Σ = 0`).** Models propose; a deterministic kernel decides. An output
   is released only when explicit conservation laws hold: `opening + Σ transactions = closing`,
   `gross − fees − tax = net`, `Σ debits − Σ credits = 0`.
2. **Zero-residual, audit-grade precision.** Amounts are exact decimals or fixed-point minor units, never
   IEEE-754 floats. Every figure is bound to its page, row or cell, and at least one check must rest on evidence
   printed in the source rather than on the parser's own arithmetic. If it cannot be proven, it is
   refused with the exact difference, never silently "fixed".
3. **Industry-agnostic by construction.** Numerical work comes in three universal shapes:
   double-entry event streams, multi-table relational models and high-frequency temporal series.
   We build verification and benchmarks for those shapes, not for one vertical.
4. **Open and owned.** Kernels, benchmarks and weights are released openly with clear licenses, so
   anyone can run the checks on their own data and on their own infrastructure.

## 03 / An illustrative check

Given an opening balance of 1,250.00, credits of 480.25 and debits of 199.75:

```text
Expected closing balance = 1,250.00 + 480.25 − 199.75
                         = 1,530.50

Candidate A: 1,530.50  -> RELEASE
Candidate B: 1,530.05  -> REFUSE (delta: 0.45)
```

The check uses exact decimal arithmetic, so a plausible explanation cannot rescue Candidate B.
Passing it establishes that this constraint holds; it does not by itself prove that the input is
authentic or that the reasoning was sound, which is why the kernel also binds each figure to its
source and requires independent evidence.

## 04 / How we measure

We report several dimensions rather than one headline number.

| Dimension | Measurement |
| :--- | :--- |
| Correctness | Exact match, or a task-defined numerical tolerance. |
| Zero residual | Fraction of outputs whose balances close exactly. |
| Refusal quality | Tampered or inconsistent inputs refused, with the right reason and delta. |
| Provenance | Fraction of released figures traced to the correct page, row or cell. |
| Coverage and false acceptance | Outputs accepted, and incorrect outputs among them, reported side by side. |
| Generalization | Accuracy on held-out formats, scales and compositions. |
| Reproducibility | Versioned data, settings and model weights; results others can repeat. |

```text
Verified accuracy = correct, accepted outputs / tasks
Coverage          = accepted outputs / tasks
False acceptance  = incorrect, accepted outputs / accepted outputs
```

Coverage is always reported with accuracy, so abstaining cannot inflate a score. A rate with a zero
denominator is reported as undefined, not as zero.

## 05 / OpenLumeo and Lumeo Labs

> **Lumeo Labs** is the foundational AI lab; **OpenLumeo** is its open-source verification kernel,
> benchmark suite and open-weight model ecosystem.

| | Role | Speaks in |
| :--- | :--- | :--- |
| **OpenLumeo** (this organization) | Open verification and research: Open Books, ReconBench, Lumeo-Recon | Code, proofs, benchmarks and weights |
| **Lumeo Labs** | The foundational AI lab: quantitative base models for private fine-tuning and enterprise infrastructure where numbers must be exact | Foundation architectures, VPC deployment and enterprise SLAs |

## 06 / Get involved

We work with researchers, ML engineers, mathematicians, systems engineers and builders who want
machine-produced numbers to be checkable. If your work is in numerical reasoning, RLVR, symbolic
execution, data engineering or evaluation, we want ideas that become experiments and experiments
that become evidence.

- Try [Open Books](https://books.openlumeo.com/docs/quickstart) and tell us where it refuses wrongly or releases something it should not.
- Open an issue on any repository.
- Follow along: [Website](https://www.openlumeo.com/) · [LinkedIn](https://www.linkedin.com/company/openlumeo/) · [X / Twitter](https://x.com/openlumeo)

---

<p align="center">
  <img src="assets/openlumeo-mark.svg" alt="OpenLumeo mark" width="48" />
</p>
<p align="center"><strong>OpenLumeo</strong> · by Lumeo Labs<br />Verifiable numerical reasoning, in the open.<br /><sub>Propose. Verify. Release, or refuse.</sub></p>
