# Phase 4 status and AI annotation review

**Snapshot date:** 2026-11-28
**Local repository:** `C:\Projects\statuteradar`
**Candidate reviewed:** `data/golden/cases_reviewed_candidate_20261128_v6.jsonl`

## Work completed in this checkout

- The local Phase 4 branch was fast-forwarded to the fetched `origin/main` commit, bringing the merged Phase 5 and Phase 6 work into this same checkout.
- The two existing annotator packets and the user-provided adjudication file were preserved.
- The v6 candidate validates structurally: 10 cases, 6 adjudicated `INDEPENDENT`, and 4 `NEEDS_REVIEW` (cases 005, 007, 008, and 010). Unresolved cases have no scored split.
- A separate Codex AI second-pass annotation is recorded in `data/golden/annotations/phase4_codex_ai_review_20261128.csv`. It is explicitly marked AI-authored and does not overwrite or impersonate either annotator or the named reviewer.
- The DPDP commencement schedule was checked against official G.S.R. 843(E), G.S.R. 846(E), the G.S.R. 892(E) corrigendum, and MeitY's 14 Nov 2026 PIB release (PRID 2336151). The release states that the other key rights and fiduciary obligations are scheduled for 13 May 2027. The dates support the limited conclusion that cited DPDP s.8, s.9, s.16 and Rules r.15 are not operative on 2026-11-28. This does not resolve GDPR territorial scope or other missing case facts.

## Current result

The v6 candidate is **a structurally valid reviewed candidate, not a finished gold benchmark**. Six date-specific dispositions are adjudicated, while four cases remain explicitly unresolved. The AI packet agrees with those six dispositions and preserves the same four review blockers; it is a separate machine-generated second pass, not independent human verification. The candidate currently has no `gold_predicates` and no `dev`/`test` split.

The A/B label summary records 10 cases, 100% exact label agreement and Cohen's kappa 1.0. This is label-only agreement on a small sample; it does not establish predicate agreement, legal correctness, or benchmark readiness. The adjudicator appropriately changed two cases to `NEEDS_REVIEW` despite A/B consensus because consensus did not resolve missing facts.

## Remaining Phase 4 gates

1. Resolve case 005's GDPR Art. 3 and CCPA business-scope facts and applicable deletion conditions.
2. Decide whether case 007 should be redesigned as a two-jurisdiction scenario or removed from the cross-jurisdiction set; establish exporter/transfer facts.
3. Correct case 008's conflict between its assumed operative restriction and the selected pre-commencement date, then independently verify the relevant restriction if it is meant to be real.
4. Resolve case 010's overlap and both statutes' coverage facts, or rewrite it to state clearly that operations are separate.
5. Jointly freeze a predicate schema before populating `gold_predicates`; the current guide says this must be agreed and no such schema exists in the repository.
6. Expand beyond the 10 seed cases toward the guide's 30–40 cases, then create ID-based development and test splits after the scenario set and labels are frozen. Do not tune on a test split.
7. Have an independent human reviewer verify case facts, citations, commencement status, adjudications and final predicates before calling the dataset gold. An AI pass cannot serve as that independent human review.

## Source links

- [Official commencement notification G.S.R. 843(E)](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf)
- [Official DPDP Rules G.S.R. 846(E)](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf)
- [Official Rules corrigendum G.S.R. 892(E)](https://www.meity.gov.in/static/uploads/2025/12/3c7ebbae0e5456f493f486e6845df86b.pdf)
- [MeitY PIB release, 14 Nov 2026, PRID 2336151](https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=2336151&lang=2&reg=3)
- [GDPR official text on EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
- [California Privacy Protection Agency CCPA FAQ](https://cppa.ca.gov/faq)

This is a research dataset status memo, not legal advice.
