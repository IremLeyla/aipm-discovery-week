# Pattern Table, Bias Audit and Hypotheses – MetaboFit

*Lesson: [02-analyse-patterns-and-bias](../../04-ai-user-research/02-analyse-patterns-and-bias.md)*

> **Status:** structure + current secondary/synthetic signals. Real records (R#, X#) are added after the interviews. Evidence types are kept in **separate columns** so synthetic material can never pass as user evidence.

## Pattern table

| Pattern or tension | Supporting records | Contradicting records | Evidence type | Confidence | Research need |
|---|---|---|---|---|---|
| P-1 People drop lifestyle apps/programmes within weeks | E14, E15 | — | External research | Medium (that it happens) | **Why** → R-records, guide Q4 |
| P-2 Reason for stopping is lack of fit (A1) | — | (S2 suggests disruption, *synthetic, not evidence*) | Assumption only | **Low** | Guide Q4 + probes |
| P-3 Human involvement keeps people going | E15 | — | External research | Medium | Guide Q6 |
| P-4 Generic LLM diet plans are fine in general but error-prone when personalised | E16 | — | External research | Medium | Supports rule layer; no user research needed |
| P-5 Journey is shared across conditions (A4) | Inference from E2, E6, E7 | — | Team inference | Low–Medium | Mix of conditions in sample |
| P-6 Explanation is skipped by some users | — (HR-2 from rehearsal, *synthetic*) | — | Hypothesis only | Low | Task metrics: opened "Why this?" |
| P-7 Eating-related screening may feel intrusive | — (HR-4, *synthetic*) | E3 says screening is clinically recommended | Hypothesis vs. external research | Low | Probe after the task |
| *[Add real patterns: R-IDs]* |  |  | Direct observation / participant statement |  |  |

### Confidence dimensions (use for each real pattern)
Source quality · Repetition across *independent* participants · Consequence (even 1 safety case matters) · Contradictions · Coverage (who's missing?) · Triangulation (does E-evidence agree?)

**Unit-of-evidence rule:** one participant repeating a point = 1 record. An AI summary of notes + the notes + a slide = 1 source, not 3.

## Bias and missing-context audit

| Risk | Where it could enter | Mitigation |
|---|---|---|
| Overly positive responses | Friends/family participants (`rel=close`) | Behaviour-first questions; flag rel; compare rel vs. non-rel |
| Our hypothesis planted | Old guide Q3/Q4 | Removed in v2; explanation observed, not asked about |
| Stereotypes in personas | "Turkish home cooking", "Family-Kitchen Juggler" | Personas are behavioural; check if real participants with these cuisines actually cook that way |
| Missing groups | Low digital literacy, non-German/English speakers, men (relevant for 4 of the 5 conditions; our network may skew female), older adults (55+), lower income | Record sample gaps; don't generalise; Later: recruit via patient groups |
| Power/accessibility | Visual impairment, cognitive load from medical language | Accessibility check in prototype; note it as a gap if untested |
| Synthetic contamination | S1/S2 fluency feels like evidence | S-records live only in the synthetic file; never in the pattern "Supporting records" column |
| Flattened contradictions | AI clustering | Manual comparison; contradiction column is mandatory |

## AI clustering prompt (only anonymised records with IDs)

```
Cluster these records by behaviour, friction, expectation, and contradiction. Preserve every record ID and keep synthetic, direct, and inferred material separate. Show negative cases. Do not estimate prevalence or add motivations that are not present in the records.
```
Log: clusters **merged / split / rejected** by the team after the manual check → [ai-collaboration-log](../ai-collaboration-log.md).

## Three prioritised hypotheses for real research

| # | Hypothesis | Observed in (so far) | Supported if… | Weakened if… |
|---|---|---|---|---|
| **H1** (highest: core mechanism) | In the weeks after diagnosis, newly diagnosed adults may stop their lifestyle change **because they don't know what fits their condition and daily life**, rather than only because of disruption or motivation. | A1 (assumption), E14 (dropout exists) | ≥ half of participants name "not knowing what to eat/do for me" among their reasons for stopping, unprompted | Most stories centre on disruption, time, motivation or no one noticing (→ HR-1, HR-5); then reframe to M4/M5 |
| **H2** (trust in explanation) | When shown an adapted plan, newly diagnosed users may trust and intend to follow it more **when each item explains why with a source**, because conflicting online advice made them unsure what's credible. | A3, E16 | Most participants open "Why this?" unprompted or can restate a reason, and prefer M3 citing the explanation | Most skip the explanation, or prefer M2 for simplicity (→ HR-2); then explanations on demand only |
| **H3** (adherence without humans) | A low-effort check-in with visible adaptation may keep people engaged **without human contact**, because the plan responds to their real week. | A7, A8; contradicted by E15 | Participants describe past tools that stopped *because they didn't adapt*, and react to "What changed" as useful | Past successes involved a person (E15, HR-5) and past trackers stopped regardless of adaptation (HR-3); then add a human element (M4) or doctor checkpoint (M5) |
