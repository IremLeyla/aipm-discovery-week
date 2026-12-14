# Module 01 Showcase – Scoping Decision Pack: MetaboFit

*One page for the session showcase. Details: [product direction](product-direction.md) · [team charter](team-charter.md) · [business model](business-model-canvas.md) · [responsible-AI review](responsible-ai-review.md) · [discovery brief](discovery-brief.md) · [evidence ledger](../evidence-ledger.md)*

## The opportunity
After a diagnosis of **PCOS, hypothyroidism, fatty liver, type 2 diabetes/prediabetes or obesity**, the doctor says "change your diet and exercise", and the patient is left alone with it. Lifestyle change is the first-line treatment (E2, E6), and these conditions affect large populations (PCOS 10–13% of women of reproductive age E1; 16% of adults live with obesity E4; 14% with diabetes E5; ~30–40% with fatty liver E6).

**Problem statement (C1):** Newly diagnosed adults struggle to turn lifestyle advice into daily meals and movement that fit their condition, culture and schedule, and they give up within weeks.

## Why this, and not the alternatives
| Option | Verdict |
|---|---|
| **C1 Multi-condition adaptive coach** | **Selected** (61/80): highest learning value and AI rationale |
| C3 PCOS-only coach | Close second (59/80) → **fallback** if journeys differ too much |
| C2 Monitoring/reminder companion | 53/80, mostly solvable without AI → kept as a supporting feature |
| C0 Doctor leaflet + generic apps + ChatGPT | **Baseline** we compare against |

## Business logic (fragile points)
User ≠ buyer. Possible payers: user, insurer (DiGA → needs medical-device route), or employer. **No payer evidence yet (A5).** The biggest cost is clinician review time and evaluation, not the LLM.

## The responsible-AI constraint that changed our scope
- AI only **recommends**; a **rule layer outside the LLM** blocks unsafe plans (calorie floor, allergens, medication notices, red flags).
- **Food-photo judgement deferred.** Lab-value interpretation and medication advice removed.
- **No calorie numbers by default + eating-disorder screen.** People with PCOS have higher eating-disorder odds (E3).
- A condition is **dropped** if the clinician can't approve a minimum rule set.
- MDR/AI-Act classification flagged for specialist review (E9).

## What discovery must answer
1. **Q1:** Why do people actually stop after diagnosis? Is it "no fitting plan" (A1), or motivation, time or money?
2. **Q2:** Is the journey shared across the 5 conditions (A4)?
3. **Q4:** What is safe condition-aware advice, according to our clinician?

**We stop or reframe if** <50% of participants name fit as a main barrier, if the journeys don't overlap, or if the clinician can't approve safe rules.

## Showcase checklist
- [x] Why now: large groups, lifestyle is first-line, generic tools ignore the condition (to be tested)
- [x] Problem understandable without the feature
- [x] Target group reachable (network + clinician)
- [x] Current alternative represented (C0)
- [x] Responsible-AI constraints changed scope (photo, calories, meds, rule layer)
- [x] Discovery ends in a real decision (prototype / research first / reframe / stop)
