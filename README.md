<!-- OpenLumeo | GitHub organization profile -->
<p align="center">
  <a href="https://www.openlumeo.com/">
    <img src="profile/assets/openlumeo-header.svg" alt="OpenLumeo — Intelligence, measured. AI models judged by arithmetic." width="100%" />
  </a>
</p>

<h1 align="center">OpenLumeo</h1>
<p align="center"><strong>Building intelligence that can be measured, tested, and trusted.</strong></p>
<p align="center">
  <a href="https://www.openlumeo.com/">Website</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/company/openlumeo/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://x.com/openlumeo">X / Twitter</a>
</p>

---

## Intelligence should answer to arithmetic.

OpenLumeo is an AI research lab building models whose capabilities are judged by arithmetic, not the fluency of their responses.

We are interested in a foundational question: **can a model produce results that withstand independent verification?**

Arithmetic is our starting point because it makes failure observable. A calculation either satisfies its specified constraints or it does not. From numerical reasoning to structured data and computational systems, we aim to develop models that can be tested against explicit ground truth, rather than judged solely by how convincing their outputs appear.

Our ambition is not simply to build models that sound intelligent. It is to build models whose intelligence can be measured.

## 01 / Research agenda

Our research direction spans the model, the data it learns from, the systems that execute it, and the evidence used to evaluate it.

| Research direction | What we aim to investigate |
| :--- | :--- |
| **Arithmetic & numerical reasoning** | Exact calculation, numerical consistency, multi-step computation, and generalization to unfamiliar problems. |
| **Verifiable model architectures** | Architectures and training objectives that improve checkable reasoning and constraint satisfaction. |
| **Data-centric learning** | High-quality datasets, synthetic tasks with known solutions, contamination control, and curriculum design. |
| **Structured intelligence** | Schema-constrained outputs, document understanding, data extraction, and preservation of numerical relationships. |
| **Efficient learning & inference** | The trade-offs between model size, training compute, inference cost, latency, and verified accuracy. |
| **Evaluation science** | Reproducible benchmarks, independent verifiers, failure taxonomies, and honest measurement of uncertainty. |

## 02 / The arithmetic-first principle

Fluent language is useful. Confidence is useful when calibrated. Neither is proof of correctness.

For tasks with a computable reference answer or explicit constraints, we favor independent checks over model self-assessment. For tasks without a definitive answer, we use evaluation methods appropriate to the task and report their limitations. Arithmetic is a foundation for our research, not a claim that all intelligence can be reduced to a single numerical score.

```text
INPUT  ──>  MODEL  ──>  CANDIDATE OUTPUT  ──>  INDEPENDENT CHECK
                                                     │
                                  ┌──────────────────┴─────────────────┐
                                  │                                    │
                           VERIFIED RESULT                      FAILED / UNKNOWN
                           + evidence                           + failure reason
```

An evaluation loop should make it possible to distinguish what the model gets right, what it gets wrong, and what cannot yet be established.

### An illustrative task

Given an opening balance of 1,250.00, credits of 480.25, and debits of 199.75:

```text
Expected closing balance = 1,250.00 + 480.25 - 199.75
                         = 1,530.50

Candidate A: 1,530.50  -> PASS
Candidate B: 1,530.05  -> FAIL (difference: 0.45)
```

The check uses exact decimal arithmetic. A plausible explanation cannot rescue Candidate B. Passing the check establishes numerical consistency for this constraint; it does not, by itself, establish that the input data is authentic or that the model used a valid reasoning process.

## 03 / How we intend to measure progress

We aim to evaluate models across several dimensions, rather than optimizing a single headline metric.

| Dimension | Measurement |
| :--- | :--- |
| Correctness | Exact-match accuracy or task-defined numerical tolerance. |
| Consistency | Fraction of applicable constraints satisfied. |
| Generalization | Accuracy on held-out problem families, scales, and compositions. |
| Reliability | False acceptance rate, calibration, and accuracy at different coverage levels. |
| Robustness | Performance under perturbations, distractors, malformed inputs, and distribution shifts. |
| Efficiency | Verified correct outputs per unit of compute, time, and cost. |
| Reproducibility | Documented datasets, evaluation settings, model versions, and independently repeatable results. |

For an evaluation set with known answers, our basic verified accuracy metric is:

```text
Verified accuracy = number of correct, accepted outputs / number of tasks
Coverage          = number of accepted outputs / number of tasks
False acceptance  = number of incorrect, accepted outputs / number of accepted outputs
```

We distinguish a verifier passing an output from an output actually being correct. We report coverage alongside accuracy so that abstention cannot silently inflate performance. When denominators are zero, the corresponding rate is undefined rather than reported as zero.

## 04 / Our research philosophy

- **Evidence over confidence.** A claim should be supported by a test, a derivation, or observable evidence.
- **Correctness over appearance.** A polished response is not a substitute for a correct result.
- **Data quality over blind scale.** Dataset provenance, diversity, and integrity matter as much as volume.
- **Failure as information.** Failed experiments and error distributions are useful research outcomes.
- **Efficiency with accountability.** Compute and cost improvements should not come at the expense of verified reliability.
- **Openness with responsibility.** We aim to share reproducible research artifacts where appropriate, with clear licenses, limitations, and release boundaries.

## 05 / What we are building toward

Our long-term direction is an ecosystem of models, datasets, evaluation tools, and learning systems built around verifiable intelligence.

| Research artifact | Intended role |
| :--- | :--- |
| Model families | Learn numerical, structured, and compositional tasks. |
| Evaluation suites | Test correctness, generalization, and failure modes. |
| Training infrastructure | Enable controlled and reproducible experiments. |
| Verification tools | Independently validate outputs against defined constraints. |
| Research notes | Document methods, trade-offs, negative results, and findings. |

This is our research agenda, not a catalogue of shipped models. Public releases will be documented individually with their actual evaluation results, availability, limitations, and licensing terms.

## 06 / Work with OpenLumeo

We welcome conversations with researchers, ML engineers, mathematicians, systems engineers, and builders interested in making machine intelligence more measurable and dependable.

Whether your work is in training, numerical methods, data engineering, model evaluation, or efficient inference, we are interested in ideas that can be turned into experiments and experiments that can be turned into evidence.

Follow our research and connect with us:

- [Website](https://www.openlumeo.com/)
- [LinkedIn](https://www.linkedin.com/company/openlumeo/)
- [X / Twitter](https://x.com/openlumeo)

---

<p align="center">
  <img src="profile/assets/openlumeo-mark.svg" alt="OpenLumeo mark" width="48" />
</p>
<p align="center"><strong>OpenLumeo</strong><br />Intelligence, measured.<br /><sub>Learn. Reason. Verify.</sub></p>
