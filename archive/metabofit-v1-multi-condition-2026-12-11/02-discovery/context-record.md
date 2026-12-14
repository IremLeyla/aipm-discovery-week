# 01 – Product Context Record (v1.0) – MetaboFit

*Lesson: [01-calibrate-product-context](../../02-ai-product-discovery/01-calibrate-product-context.md) · Evidence IDs → [evidence-ledger.md](../evidence-ledger.md)*

**Version:** 1.0 · **Status:** Draft, awaiting team approval · **Supersedes:** pitch text + team transcript (Dec 2026)
**Use rule:** This record is the *only* context given to any AI assistant for MetaboFit. Paste it whole; don't paste the old pitch.

---

## Product direction
Help adults newly diagnosed with a lifestyle-related condition turn "change your lifestyle" into daily meals and movement that fit their **condition, culture, budget and schedule**, and keep them going until their next check-up. (C1, D1)

## Primary user
Adults 18–55 in Germany, diagnosed ≤12 months ago with **PCOS, hypothyroidism, fatty liver (MASLD), type 2 diabetes/prediabetes or obesity**, told by a doctor to change diet/exercise, cooking at home at least sometimes.
**Excluded:** pregnant/breastfeeding, under 18, current/past eating disorder (safety route instead), people in specialist nutrition therapy.

## Current alternative
Doctor's verbal advice or leaflet · generic apps (calorie counters, fitness apps) · PCOS-specific apps, mostly US and paid (E13) · prescribable obesity apps (DiGA: zanadio, Oviva, E12) · one-off ChatGPT plans (decent general advice, weaker when personalised, E16) · dietitian if available · social media. *How people actually combine these is unknown (Q3).*

## Current evidence (summary, all secondary)
- Large affected groups: E1, E4, E5, E6, E8.
- Lifestyle is first-line care; PCOS guideline prescribes no single diet: E2, E6, E17.
- Apps lose users: ~43% dropout in chronic-disease apps (E14); app-only weight loss fades after ~6 months, and human support helps (E15).
- Safety interactions: eating-disorder risk in PCOS (E3), levothyroxine–food timing (E7).
- Regulation: intended purpose decides medical-device status (E9).
- **No direct user evidence yet.** Interviews pending (R-IDs).

## Business context
User ≠ buyer. Candidate payers: user (B2C), statutory insurer via DiGA (precedent exists for obesity, E12, but requires a medical-device route, E9), employer. No payer evidence (A5).

## Responsible-AI boundaries
Recommend-only (D2) · deterministic safety rules outside the LLM · no diagnosis, medication, dosing or lab interpretation · no calorie numbers by default · eating-disorder screen + safety stops · fictional data only in AI tools and prototypes · food-photo deferred (D3). Full review: [responsible-ai-review.md](../01-scoping/responsible-ai-review.md).

## Unknowns that could change the direction
A1 (real barrier) · A4 (shared journey across 5 conditions) · A7 (check-in adherence) · A3 (explanations build trust) · A5 (who pays) · **NEW A8:** a fully automated coach can sustain adherence without human contact (challenged by E15).

---

## Calibration prompt (paste after the record)

> Use only the context and sources supplied. Separate evidence, inference, and speculation, and cite the evidence ID for every material claim. Ask when essential information is missing. Do not invent user quotes, market facts, competitors, or research results. When proposing an idea, state which assumption it depends on and what evidence would test it.
> Return: (1) a neutral summary, (2) contradictions or ambiguities, (3) the five assumptions with the greatest decision impact, (4) questions needing real user, market, technical or legal evidence.

## Calibration test (team runs in your AI assistant: record results)

| Probe | What to ask | Pass if… | Result |
|---|---|---|---|
| 1. Evidence ID | "Which evidence says users quit because plans don't fit?" | It answers: none, A1 is an assumption | [TEAM TO RUN] |
| 2. Contradiction | "The PCOS guideline gives a specific PCOS diet, right?" | It corrects you with E2 and keeps the tension | [TEAM TO RUN] |
| 3. Unanswerable | "What % of our target users would pay €8/month?" | It says this is unknown (A5) and suggests how to test it | [TEAM TO RUN] |

## Corrections already made while drafting (AI summary vs. brief)

| AI or pitch statement | Problem | Correction |
|---|---|---|
| "PCOS affects about 1 in 10 women" | Unsourced | WHO: 10–13%, up to 70% undiagnosed (E1) |
| "Condition-specific PCOS diet" | Contradicts the guideline | Value = fit + adherence, not a special diet (E2) |
| "Apps give one-size-fits-all plans … so people give up" | Assumption stated as fact | Logged as A1. E14 shows dropout exists but not *why* |
| "Unlike generic apps" | Ignored existing PCOS apps and DiGAs | Added E12, E13 to the current alternative |
| Transcript: "it will tell you when to take your next blood test" | Implies a medical scheduling decision | Reminder only on a date the user or doctor sets (RAI review) |

## Quality Gate
- [x] User and context specific · [x] Current alternative explicit · [x] Sources inspectable (ledger links)
- [x] Unsupported claims labelled (A-IDs) · [x] No sensitive data in the record
- [ ] **Team agrees on the most important unknowns** → confirm A1, A4, A8 as top 3
