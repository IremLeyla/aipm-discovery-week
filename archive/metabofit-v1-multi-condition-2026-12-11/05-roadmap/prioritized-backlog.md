# 04 – Estimates and Prioritised Backlog – MetaboFit Capstone

*Lesson: [04-estimate-and-prioritize](../../05-ai-roadmap-planning/04-estimate-and-prioritize.md)*

> ⚠️ **The ranges below are AI-proposed starting points, not estimates.** The lesson is clear that the people doing the work estimate it. Re-estimate together (three-point, in person-days) in the first capstone planning session, then replace this table and log the change.

## Estimation context

- **Team and capacity [As]:** 4 people × 4 weeks × 5 days = **80 person-days (pd)**. [TEAM: adjust if your team size differs.]
- **Overhead:** weekly PM check-ins, standups, midpoint prep, bootcamp sessions ≈ 10% → **72 pd**.
- **Protected reserve:** integration, evaluation re-runs, accessibility, security, review, uncertainty ≈ 15% → **~11 pd**.
- **Committable capacity: ~61 pd.**
- **Definition of done:** in the repo; reproducible from the README; tested (unit tests or eval run); reviewed by a second person; any guardrail result recorded.
- **Shared assumptions:** fictional profiles only; one LLM provider with acceptable terms; clinician session in weeks 1–2; Python/Streamlit skills in the team.

## Eligibility gates (before prioritising)
An item can't be committed if it: violates a guardrail (e.g. calorie numbers by default) · depends on something unavailable within 4 weeks (e.g. DiGA, real users) · lies outside the MVP boundary · has no evidence ID, control or necessary-deliverable link.
→ **Not eligible:** food-photo check, accounts/hosting/consent flow, adaptation loop (evidence weak), dietitian chat, grocery ordering.

## Estimate and Priority Record (MoSCoW, three-point in pd: optimistic / most likely / pessimistic)

| Item | O / M / P | Confidence | Value evidence / link | Risk or dependency | Priority | Rationale |
|---|---|---|---|---|---|---|
| S-1 Data audit spike | 1 / 1 / 1.5 | High | Gate for N-2 | — | **Must** | Cheap; de-risks the whole feature |
| D1.1 Recipe table | 2 / 3 / 5 | Medium | N-2, E10 | S-1; tag quality | **Must** | Feature input |
| D1.3 Guideline corpus | 1 / 2 / 3 | Medium | N-3, E2/E6/E17 | Licence, clinician | **Must** | RAG input |
| D1.4 Provenance record | 0.5 / 0.5 / 1 | High | Repo requirement | — | **Must** | Capstone: no unauthorised data |
| D2.1 Rule matrix (+ clinician) | 2 / 3 / 5 | **Low** | N-1, G1 | **Clinician (external)** | **Must** | Critical path; can't ship without it |
| D2.2 Rule engine + tests | 2 / 3 / 5 | Medium | G1 | D2.1 | **Must** | Core guardrail |
| D2.3 Safety gate + red flags | 1 / 1.5 / 2 | Medium | RAI-3/6 | ED instrument | **Must** | Can't remove safety |
| D5.1 Eval set | 2 / 3 / 4 | Medium | Capstone req. (same cases) | D2.1 | **Must** | Needed to show the improvement honestly |
| D5.2 Harness | 1 / 2 / 3 | Medium | G1–G3 | D5.1 | **Must** | |
| D3.1 Baseline engine | 1 / 2 / 3 | High | Capstone baseline | D1.1, D2.2 | **Must** | Required iteration 1 |
| D3.2 Improved recommender | 3 / 5 / 8 | **Low** | Capstone iteration 2, G2 | Rating signal (T-3) | **Must** | Required iteration 2; wide range = unfamiliar technique |
| D4.1 Retrieval index | 1 / 2 / 3 | Medium | N-3 | D1.3 | **Must** | |
| D4.2 Cited explanations | 2 / 3 / 5 | Medium | G3, H2 | D4.1, LLM | **Must** | Differentiator |
| D4.3 No-source fallback | 0.5 / 0.5 / 1 | High | RAI-5 | D4.2 | **Must** | Guardrail |
| D5.3 Comparison report | 1 / 2 / 3 | Medium | Capstone req. | D3, D4 | **Must** | |
| D6 Streamlit demo | 3 / 5 / 7 | Medium | Capstone req., N-4 | D2–D4 | **Must** | |
| D7 Repo + README | 1 / 2 / 3 | High | Capstone req. | — | **Must** | |
| D8 Research (readout + 5-person test) | 3 / 4 / 6 | Medium | G4, H1–H3 | Recruiting | **Must** | Evidence for the story |
| D9 Presentations | 3 / 4 / 5 | High | Capstone req. | — | **Must** | |
| D10 RAI evidence pack | 1 / 1.5 / 2 | High | RAI-7/8 | — | **Must** | |
| D3.3 LLM week assembly | 2 / 3 / 5 | Medium | Variety, fit | S-2, provider | **Should** | Deterministic fallback exists |
| F11 / D3.4 Shopping list | 0.5 / 1 / 1.5 | High | Convenience | D3.3 | **Should** | Raised from Could by team, 2026-12-11 |
| F12 Recipe detail view | 0.5 / 1 / 1.5 *(AI-proposed, team to re-estimate)* | Medium | A2, A-new | D1.1 (steps/time in data) | **Must** | Makes the plan cookable |
| F13 "Never show me…" dislikes | 0.5 / 1 / 2 *(AI-proposed)* | Medium | D2, A-new | D2.2 rule engine, D5.1 eval cases | **Must** | User control; new rule input |
| F14 Edit profile + regenerate | 0.5 / 1 / 2 *(AI-proposed)* | Medium | D2, A-new | D2.3 safety gate re-check | **Must** | User control without restart |
| F15 Save / print the week | 0.5 / 1 / 1.5 *(AI-proposed)* | High | A-new | D6 | **Should** | Replaces persistence in the MVP |
| F16 Condition explainer | 1 / 1.5 / 2 *(AI-proposed)* | Medium | N-3, A-new | D4.1, D4.3 | **Should** | Reuses RAG; cut first if capacity is short |
| F17 Check-up prep (.ics + doctor questions) | 0.5 / 1 / 1.5 *(AI-proposed)* | Medium | E11, X-3 | D4.1 | **Should** | Small version of X-3; nothing stored |
| D1.2 Nutrient enrichment | 1 / 2 / 4 | Low | Data quality | S-1 result | **Could** | Only if S-1 shows gaps |
| X-1 Adaptation loop | — | — | A7/A8 weak | Evidence | **Won't (this capstone)** | Next horizon |

## Capacity view

| Bucket | Most likely (pd) | Pessimistic (pd) |
|---|---|---|
| Must (incl. S-1, research, presentations) | **50** | 75.5 |
| Should (D3.3 + S-2 spike 1 pd) | 4 | 6 |
| Could (D3.4, D1.2) | 3 | 5.5 |
| **Committable capacity** | **~61** | |

**Reading:** Must + Should fit at the most-likely values (54 of 61 pd), leaving ~7 pd before the protected reserve is touched. At pessimistic values the Musts alone exceed capacity, so the plan is **fragile** in two places: **D2.1 (clinician)** and **D3.2 (recommender)**.

## Sensitivity test
- If D3.2 goes to pessimistic (+3 pd) **and** D2.1 slips a week → drop D3.3 (use deterministic assembly) and the Coulds. The Musts still fit.
- If the clinician is unavailable until week 3 → reduce to **3 conditions** (PCOS, T2D/prediabetes, obesity: most public guidance) and document the exclusion. This changes the story, so it's a **team decision**, not a silent cut.
- If the rating signal is weak (T-3) → the "improved" iteration = constraint and cuisine re-ranking + better explanation retrieval. Still an honest improvement on the same eval set.

## Explicit exclusions (this capstone)
Adaptation loop · reminders · accounts, persistence, hosting · real user data · food photos · dietitian chat · hypertension · translations · calorie displays · payments.

## Rationale for committed scope
The committed scope is exactly what the capstone requires (a baseline → improved data feature on the same evaluation cases, a minimal backend, a demo, a repo, research evidence) **plus the safety layer**, which is non-negotiable for a health product (E16, RAI review). Everything that depends on unproven adherence assumptions (A7/A8) or on real users waits for evidence.
