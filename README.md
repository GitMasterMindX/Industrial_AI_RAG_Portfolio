# Industrial AI RAG Assistant

**Public Portfolio | v0.1.0-portfolio-rc3 | Pre-release**

Industrial AI RAG Assistant is an engineering R&D project that explores how to
answer questions about industrial equipment using evidence from technical
documentation. The pipeline design covers document retrieval, query routing,
evidence validation, and the decision to answer or abstain.

## Walk through an example

The [fictional FD-100 drive manual](demo/synthetic/fictional_drive_manual.md)
defines ALM-202 as a loss of communication between the controller and the drive.
The [sample queries](demo/synthetic/demo_questions.json) map an ALM-202 question
to that section. A question about an exact replacement part number has no
support in the manual, so the intended behavior is to report insufficient
evidence. These examples illustrate the design using synthetic data.

| To review | Start here |
| --- | --- |
| How the pipeline decides whether it can answer | [Architecture overview](#architecture-overview) |
| Historical safety routing and regression results | [500-case development benchmark](#historical-safety-routing-and-policy-regression--2026-10-10-to-2026-10-12) |
| Desktop application and manual RAG evaluation | [GUI screenshots](#desktop-application--gui-screenshots) |
| How the semantic verification experiment performed | [Results on 24 synthetic cases](benchmarks/public/gh07h_report.json) |
| Which validation steps still need evidence | [Validation status](docs/VALIDATION_STATUS.md) and [full-system release gate](docs/GH07_RELEASE_GATE.md) |

## Repository purpose

This repository is a **public portfolio package**, not the
complete implementation of the Industrial AI RAG Assistant.

It contains selected technical documentation, synthetic
demonstration materials, benchmark scenarios, and
experimental validation results.

The full retrieval engine, implementation details,
operational assets, indexes, and proprietary components
are intentionally excluded.

## Architecture overview

Conceptual processing flow:

1. Technical question
2. Query analysis and routing
3. Retrieval of relevant documentation
4. Evidence assessment
5. Answerability and safety checks
6. Evidence-grounded response or abstention

This is an architectural description, not a claim that
the complete pipeline is executable from this repository.

## Public / Proprietary boundary

**Public Portfolio**
- Selected architecture and validation documentation
- Synthetic technical manual and example questions
- Benchmark scenarios and experimental results
- Release and security information
- Redacted historical desktop application screenshots

**Proprietary Core — Restricted**
- Full source implementation and internal algorithms
- Retrieval engine and operational integrations
- Models, embeddings, and persistent vector indexes
- Production/customer documentation and credentials
- Backups and internal infrastructure configuration

## Validation summary

### Historical safety routing and policy regression — 2026-10-10 to 2026-10-12

Historical private checkpoint results (STEP233 and 3C.23 recovery archive; retrospective analysis, not a new test execution):

| Metric | Recorded result |
|---|---:|
| Routing benchmark cases | 500 |
| Unique normalized questions | 403 |
| Overall routing accuracy | 457/500 (91.4%) |
| Question-level safety routing recall | 137/137 (100%) |
| Safety routing precision | 137/138 (99.28%) |
| Binary safety routing accuracy | 499/500 (99.8%) |
| Missed safety-routing cases | 0 |
| Safety policy regression | 26/26 PASS |
| Core integration regression | 38/38 PASS |

On the same 500-case development set, routing accuracy improved from 420/500 (84.0%) to 457/500 (91.4%). The historical audits targeted fail-closed routing, evidence provenance, answerability, dependency reconciliation and reproducible recovery.

These are scoped development-set and regression results, not independent held-out evaluation or end-to-end answer accuracy. The development set contains repeated questions and some conflicting labels. Safety recall measures detection of the need for safety verification, not the safety of generated instructions. The independent held-out protocol was documented but execution was not established in these checkpoints. No private test questions, manufacturer documentation, models or implementation assets are published. **Production release remains HOLD.**

### Local FAT — full private staging environment

A previously recorded local offline test run reported
**216/216 pytest tests passing** in an isolated staging copy.

This result relates to the full internal project staging,
not to tests executable from this public portfolio.

The complete test suite and its implementation are not
included in this repository.

### GH07H — experimental semantic verification

The included GH07H report documents an experiment using
`cross-encoder/nli-MiniLM2-L6-H768` on 24 frozen,
synthetic challenge cases.

Reported metrics:

- Overall accuracy: **75%**
- Decisive coverage: **53.85%**
- Wrong confident assertions: **0**
- Decision threshold: **0.8**
- Margin: **0.2**

The experimental stage reported PASS for its own
execution criteria, but **semantic capability did not
pass the release gate**.

The report explicitly records `semantic_capability_pass:
false` and `release_decision: HOLD`.

### GH07I — deterministic multi-claim verification and answer release

Validation milestone: 2026-11-19 (private Windows staging, Python 3.12.10).

- **84/84 targeted regression tests passed**, including 47 new GH07I tests and 10 offline end-to-end scenarios.
- Claim-level evidence scoping, SHA-256 evidence integrity and identifier coverage checks.
- Fail-closed, all-or-nothing publication of reviewed synthetic propositions: contradictory claims are blocked; missing evidence or incomplete coverage causes abstention.
- Hybrid retrieval and reciprocal rank fusion using deterministic demonstration adapters.
- Identical rankings and outputs across 10 repetitions of one selected multi-alarm scenario.
- Recovery checkpoint verified against 50 payload hashes; restored code passed all 84 targeted tests using the existing isolated environment.

The offline scenarios used synthetic documentation and explicitly supplied candidate claims. They did not validate BM25Okapi, SentenceTransformer, ChromaDB, free-form LLM generation or general semantic verification in the integrated GH07I path. Selected Polish and English routing scenarios passed; this does not qualify multilingual semantic verification. Clean-machine environment reconstruction was not tested.

These results are from private staging, not an executable public demo. They are distinct from the historical 216-test FAT and GH07H NLI experiment; the counts must not be added together. **Production release remains HOLD.**

### Runtime qualification — 2026-11-24

Private offline staging milestone (operator-reported validation):

- **23,809/23,809 runtime files** matched the pre/post integrity snapshot.
- **51/51 installed distributions** passed RECORD and wheel-member parity checks.
- **22 engineering checkpoints**, comprising 245 evidence files and 245 verified restore counterparts (including the latest 7/7 restore check).
- Scoped CPU eager numerical qualification: 8/8 historical numerical checks passed.
- Tokenizer functional checks: 4/4; tensor serialization and malformed-input checks: 6/6 passed.
- Static classification of 51 dependency namespaces completed; runtime provenance reconciliation remains in progress.

These are private staging integrity and scoped functional results, not counts of end-to-end RAG tests. Full Transformers qualification, secure model loading and real-corpus retrieval regression remain pending. Semantic and production release gates remain **HOLD**. No private implementation or manufacturer documentation is included in this update.

### Functional Testing Workbench — 2026-11-25

Implemented a desktop frontend for interactive functional testing of the Industrial AI RAG Assistant in a private Windows environment.

Key capabilities:

- Interactive technical queries against a real industrial documentation corpus containing 1,820 indexed text chunks.
- Persistent AI backend with single model initialization per session.
- Live hybrid retrieval with ranked evidence and source references.
- Human-in-the-loop evaluation with structured feedback and JSON report export.
- Controlled application lifecycle and reproducible regression testing.

The workbench also demonstrates practical AI application engineering: a Windows desktop GUI integrated with a persistent retrieval backend, replay-based and live retrieval testing, manual evidence assessment and structured test reporting. Historical screenshots show explicit `EXTRACTIVE_PREVIEW` and `NOT_IN_REPLAY_SCOPE` states, as well as live evidence candidates. Semantic verification and work authorization were explicitly disabled in these GUI sessions. The interface was an internal evaluation tool, not a production-qualified assistant.

Reported integration results:

| Validation area | Result |
|---|---:|
| Corpus row mapping | 1,820/1,820 |
| Live retrieval tests | 8/8 PASS |
| Baseline regression | 3/3 PASS |
| IPC protocol tests | 7/7 PASS |
| GUI smoke tests | 5/5 PASS |
| Runtime file integrity | 27,521/27,521 |

Initial manual testing confirmed live evidence retrieval and identified opportunities for improving multilingual retrieval, document extraction quality and evidence selection.

The workbench is an internal engineering evaluation tool, not a production-ready assistant. Historical configuration reconciliation and semantic qualification remain in progress.

Source code, operational assets and manufacturer documentation remain private. **Production release: HOLD.**

#### Desktop application — GUI screenshots

Historical screenshots from 2026-11-25, redacted to protect private source material. Click any image to inspect it at full size.

**Live retrieval — interactive frontend and retrieval backend**

[![Historical live retrieval workbench](assets/screenshots/ftw_live_retrieval.png)](assets/screenshots/ftw_live_retrieval.png)

*Live evidence candidates for manual inspection; not a semantically verified answer.*

| Extractive preview — evidence inspection | Replay scope — explicit scope restriction |
| --- | --- |
| [![Historical extractive preview](assets/screenshots/ftw_extractive_preview.png)](assets/screenshots/ftw_extractive_preview.png) | [![Historical replay scope restriction](assets/screenshots/ftw_partial_evidence.png)](assets/screenshots/ftw_partial_evidence.png) |
| Replay-based evidence presentation. | `NOT_IN_REPLAY_SCOPE` demonstrates explicit handling of unsupported replay requests. |

These screenshots document the internal engineering workbench, not an executable public demo or production-qualified application.

### Important limitations

- The model confidence scores are not calibrated.
- Polish-language questions were not assessed in the published GH07H experiment. GH07I routing tests do not establish Polish semantic verification.
- Claim-generation integration was not demonstrated.
- Production documentation was not validated.
- Real retrieval FAT has not been confirmed.
- The public portfolio does not contain an executable
  end-to-end RAG application.

For details, see `docs/VALIDATION_STATUS.md` and
`benchmarks/public/gh07h_report.json`.

## Synthetic demonstration materials

The `demo/synthetic/` directory contains a fictional
industrial drive manual and sample questions.

These files are intended to illustrate the evaluation
context and are not manufacturer instructions.

No executable RAG demo is distributed in this release.

## Repository structure

```text
Industrial_AI_RAG_Portfolio/
├── README.md
├── SECURITY.md
├── CHANGELOG.md
├── NOTICE.md
├── docs/
│   └── VALIDATION_STATUS.md
├── assets/
│   └── screenshots/
├── demo/
│   └── synthetic/
└── benchmarks/
    └── public/
```

Additional selected documents are located under
`docs/` and `benchmarks/`.

## Safety and release status

This project is experimental engineering software.

It must not be used as the sole basis for decisions
affecting machinery, personnel safety, industrial
operations, or equipment protection.

**Production readiness: NOT ESTABLISHED.**

**Full-system release decision: HOLD.**

Portfolio publication approval is a separate decision
and does not imply production approval.

## Intellectual property and licensing

All rights reserved.

No open-source license is granted by this repository.
Third-party rights remain with their respective owners.

See `NOTICE.md` and `SECURITY.md`.
