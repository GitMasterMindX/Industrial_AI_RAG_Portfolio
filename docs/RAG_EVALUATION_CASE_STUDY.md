# Safety-First RAG Evaluation — Engineering Case Study

**Project:** Industrial AI RAG Assistant  
**Review date:** 2026-12-11  
**Classification:** Public portfolio  
**Release status:** HOLD

## 1. Engineering objective

The project investigates evidence-grounded question answering for industrial technical documentation, with particular emphasis on claim verification, controlled abstention and fail-closed release decisions.

The objective is not merely to maximize answer generation, but to establish measurable evidence that an answer is sufficiently supported before publication.

## 2. System architecture

The conceptual architecture includes:

- Query analysis and routing.
- Hybrid document retrieval and reciprocal rank fusion.
- Evidence assessment and answerability gating.
- Claim-level verification.
- Controlled answer publication or abstention.

The public repository documents selected architectural and validation results. The complete implementation and operational assets remain private.

## 3. Semantic verification experiment

GH07H evaluated `cross-encoder/nli-MiniLM2-L6-H768` on 24 frozen synthetic challenge cases.

Configuration:

- Confidence threshold: 0.80.
- Decision margin: 0.20.
- Classification: SUPPORTED, CONTRADICTED or INSUFFICIENT.

The published case-level results were independently recomputed during the December 2026 evidence review.

| Metric | Result |
|---|---:|
| Overall accuracy | 18/24 (75.00%) |
| Decisive coverage | 7/13 (53.85%) |
| Correct decisive classifications | 7 |
| Correct insufficient-evidence classifications | 11 |
| Unnecessary abstentions | 6 |
| Incorrect decisive classifications | 0 |
| Decision-rule replay agreement | 24/24 |

Decisive coverage is measured against the 13 cases requiring a supported or contradicted classification.

## 4. Error analysis

All six classification errors resulted in insufficient-evidence decisions rather than incorrect decisive classifications.

Three cases were associated with low confidence and three with neutral model predictions.

This demonstrates the observed coverage-versus-risk trade-off within the frozen synthetic dataset. It does not establish a zero-error guarantee for unseen data or production documentation.

## 5. Complementary validation evidence

Separate historical private staging milestones reported:

- 216/216 offline FAT tests passing.
- 84/84 targeted GH07I regression tests passing, including ten synthetic offline end-to-end scenarios.
- 51/51 runtime distributions passing scoped integrity checks.
- 1,820/1,820 corpus rows mapped in the functional testing workbench.
- 8/8 live retrieval checks, 3/3 baseline checks, 7/7 IPC tests and 5/5 GUI smoke tests passing.

These milestones cover different validation scopes. Their test counts must not be aggregated into a single qualification result.

The December evidence review independently recomputed GH07H metrics. Other milestones remain historical operator-reported results for the purposes of this case study.

## 6. Reproducibility and evidence preservation

The review used the existing public case-level report without executing the NLI model or modifying the project configuration.

Public GH07H report Git blob identifier:

`4c841742ac7baf1c0ed3fe1fc1b6b7bae083212b`

The recorded decision rule was reconstructed from the published probabilities, threshold and margin, reproducing all 24 observed classifications.

This is an output-level consistency check, not an independent model inference reproduction.

## 7. Limitations and release decision

- The semantic benchmark contains only 24 synthetic cases.
- Confidence scores are not calibrated.
- Multilingual semantic verification remains unqualified.
- Free-form claim-generation integration was not demonstrated.
- Production document validation remains incomplete.
- Current runtime and full-system release qualification remain unresolved.

**Experimental execution: PASS.**

**Semantic capability qualification: NOT PASSED.**

**Production release: HOLD.**

## 8. Next validation objectives

Future qualification should prioritize independent held-out cases, real-corpus semantic evaluation, calibrated abstention policies and integrated claim-verification regression.

Threshold selection must be evaluated on independent data rather than optimized solely against the existing frozen challenge set.

## Public evidence

- https://github.com/GitMasterMindX/Industrial_AI_RAG_Portfolio
- https://github.com/GitMasterMindX/Industrial_AI_RAG_Portfolio/blob/main/benchmarks/public/gh07h_report.json

No proprietary source code, manufacturer documentation, operational indexes or credentials are included in this case study.
