# Phase 4 status and remaining work

**Status checked:** 2026-12-05
**Repository:** `thunderbolt3-14/statuteradar`, branch `main` at commit `3f043bb` before this status correction

## Verified repository state

- `data/golden/cases.jsonl` contains 10 draft cases. Their canonical scenario dates and labels are null, and `gold_predicates` are empty.
- `data/golden/annotations/annotator_a.csv` and `annotator_b.csv` each contain 10 case rows, but neither has completed labels or rationales. The current files do not establish independent annotation or inter-annotator agreement.
- `data/golden/annotations/phase4_codex_ai_review_20261128.csv` is a separate 10-row AI research pass. It identifies the AI authorship and explicitly does not substitute for human annotation.
- A locally supplied `adjudication_20261128.csv` is present in the workspace but is not tracked by Git. It has 8 rows (cases 001–004, 006, and 008–010), omits cases 005 and 007, and identifies Codex as reviewer. It cannot be used to finalize the current blank annotator packets or treated as independent human review.
- The candidate named in an earlier version of this memo, `data/golden/cases_reviewed_candidate_20261128_v6.jsonl`, is not present in the current repository. The earlier claims of six adjudicated records, four `NEEDS_REVIEW` records, 100% label agreement, and Cohen's kappa 1.0 are not supported by the tracked files in this checkout and are withdrawn.
- `python scripts/validate_golden_dataset.py` reports 10 draft scenarios and 1 unreviewed conflict candidate. It does not count draft labels as gold.

## Date and legal-source check

The working date in the annotation packets is provisional; the canonical cases still have no date. Official MeitY notifications G.S.R. 843(E) and G.S.R. 846(E) place the relevant DPDP Act sections and Rules into an 18-month commencement group. MeitY's PIB release dated 14 November 2026 says the other key rights, fiduciary obligations, and Board inquiry and penalty provisions are scheduled to take effect on 13 May 2027. For a provisional 28 November 2026 scenario date, the cited DPDP sections 8, 9, and 16 and Rule 15 are therefore scheduled after that date. This does not settle GDPR or CCPA coverage, establish a case label, or replace legal review. The date must be frozen and source status checked again when the annotation set is finalized.

Official sources:

- [DPDP Act commencement notification, G.S.R. 843(E)](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)
- [DPDP Rules notification, G.S.R. 846(E)](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf)
- [MeitY PIB release, 14 November 2026, Release ID 2336151](https://www.pib.gov.in/PressReleaseIframePage.aspx?Lang=1&PRID=2336151&Reg=3)
- [GDPR, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
- [MeitY DPDP documents list](https://www.meity.gov.in/documents/act-and-policies)

## Case-level work still required

- **Cases 001–004, 006, and 009:** establish GDPR territorial scope and the specific obligation, record, actor, purpose, or transfer facts. For cases 002 and 004, identify the retention law and verify whether GDPR Article 17(3)(b) applies to the exact record and purpose. For case 009, provide the child's age, Member State, service context, and consent basis.
- **Case 005:** establish GDPR scope, CCPA business coverage, deletion grounds and exceptions, and whether both laws govern the same person, record, and operation.
- **Case 007:** establish the actual exporter, roles, data flow, and transfer mechanism, and identify the second jurisdictional obligation or remove/redesign the case.
- **Case 008:** reconcile the assumed DPDP restriction with the provisional pre-commencement date and verify the restriction's actual source and scope.
- **Case 010:** establish CCPA coverage, GDPR scope, and whether the same actor, person, data, purpose, and operation are covered by both.

## Completion steps

1. Have the reviewer select and freeze one scenario date, verify the current official sources, and resolve or explicitly retain the case-level missing facts.
2. Agree on the predicate schema before adding any `gold_predicates`.
3. Have two annotators independently complete all 10 dated packets without sharing labels. Preserve their original packets.
4. Compare the completed packets, report agreement, and adjudicate disagreements with a documented rationale. Do not treat an AI review pass as an independent annotator.
5. Generate a new reviewed candidate from the completed packets and adjudication file; validate it. Keep unresolved cases out of scored evaluation.
6. Expand toward the project's 30–40 case target and freeze case-ID-based development/test splits before model tuning.
7. Obtain independent human review of case facts, citations, commencement status, adjudications, and predicates before describing the dataset as gold.

Until those steps are completed, Phase 4 remains **in progress**. The 10 records are drafts, not a gold benchmark, and must not be used to claim model accuracy.
