# 03 – Opportunity Portfolio and Experiments – MetaboFit

*Lesson: [03-generate-and-test-opportunities](../../02-ai-product-discovery/03-generate-and-test-opportunities.md) · IDs → [evidence-ledger.md](../evidence-ledger.md)*

## 1. Opportunity questions (no solution inside)

- **HMW-1 (Searcher, A):** How might we help newly diagnosed adults know what is safe and sensible for *their* condition, without having to search conflicting sources, while keeping their doctor as the authority?
- **HMW-2 (Juggler, B):** How might we help people adapt the meals their household already eats to their condition, without cooking twice or abandoning their food culture?
- **HMW-3 (Restart Cycler, C):** How might we help people keep the lifestyle change going through weeks 2–6 and restart after a lapse, without guilt, calorie obsession or harmful restriction?

## 2. Mechanisms generated (generation first, evaluation below)

| # | Category | Mechanism | Who does the work | Key assumption | Failure mode |
|---|---|---|---|---|---|
| M0 | Current alternative | Doctor advice + generic apps + ChatGPT + DiGA (obesity) | User alone | Already "good enough" | Drop-off (E14) |
| M1 | Process, no build | Doctor refers to a dietitian group course; printed culture-adapted handout per condition | Dietitian | Users can access and afford it [As] | Waiting lists, cost, one-off |
| M2 | Rules / guidance | **Static plan library:** dietitian-written weekly plans per condition × cuisine × diet type, selected by rules; calendar reminders for tests | Rules + content team | Fit matters more than adaptation | Gets stale; can't handle real life |
| M3 | AI-augmented | **MetaboFit adaptive coach:** LLM + recommender generate a weekly plan within a rule safety layer; check-ins adapt it; RAG explains every item with a source | AI + rules; user decides | A1, A3, A7 | Hallucination (RAI-5), check-in fatigue |
| M4 | Hybrid human + AI | M3, plus a dietitian reviews flagged cases and does a short weekly check-in message | AI drafts; human coaches | Human contact drives adherence (E15) | Cost; dietitian capacity |
| M5 | Workflow redesign | **"Bring it to your doctor":** app turns the next appointment into the checkpoint (pre-visit summary, questions to ask) instead of daily tracking | User + doctor | Doctor visit is the real motivator [As] | Doctors ignore it |
| M6 | Household redesign | **Family plan:** plan the household's meals with condition-safe tweaks per person, rather than an individual plan | AI + rules | Household cooking is the bottleneck (A2) | Complexity of multiple profiles |
| ~~M7~~ | Bounded automation | Auto-order groceries from the plan | — | — | **Rejected:** convenience, not the core problem; adds partners and payments |

*M3, M4, M5 and M6 change **how** value is created. Different chat UIs would not count as different mechanisms.*

## 3. Compare existing and proposed options

| Option | User value | Supporting evidence | Feasibility (4 weeks) | Risk | Differentiation | Test |
|---|---|---|---|---|---|---|
| **M0 Current** | Free, familiar; DiGA reimbursed for obesity | E12, E13, E16 | — | Generic; drop-off E14 | — | Interviews: what's missing? |
| **M2 Static plan library (simpler)** | Fit to condition + cuisine, safe by construction | E2, E17 (guidelines) | High: content + rules | Low | Culture-aware | Same prototype, adaptation and explanation switched off |
| **M3 Adaptive AI coach** | Fit + adapts to real life + explains why | A1, A3, A7 (untested); E15 says app-only effects fade | Medium | RAI-1–10 | Multi-condition, culture, explanations | Prototype task + comprehension test |
| **M4 Hybrid** | Adds human accountability | **E15** (human component key) | Low for capstone (needs a dietitian) | Cost | Like Oviva-style coaching (E12, not verified) | Ask the clinician about the effort per user |
| **M6 Family plan** | Removes double cooking | A2 only | Medium | Profile complexity | Strong, if A2 holds | Interview: who cooks? |

**Competitor snapshot (checked Dec 2026, store listings, not independent reviews):** Allara (clinician-led, US, paid); Cysterhood (dietitian-led coaching, meal plans); Briom, PCOS Polly, Ovara (paid PCOS tools); zanadio and Oviva Direkt für Adipositas (German prescribable obesity apps with study evidence). **Gap (inference):** none found that is *multi-condition + culture-aware + explains with sources* for the German market. This must be checked more thoroughly before claiming it in the pitch.

## 4. Experiment cards

| Element | EX-1 Problem interviews | EX-2 Prototype: explanation + adaptation | EX-3 Clinician rule review |
|---|---|---|---|
| Assumption | A1 (lack of fit is a main barrier), A4 (shared journey) | A3 (why + source → trust); A7 (check-in acceptable) | Safe rules exist for each condition (RAI-1/3/4/6) |
| Riskiest consequence | Wrong mechanism: build a plan tool for a motivation problem | RAG adds cost without value | Unsafe advice, or condition must be dropped |
| Method | 6–8 recent-behaviour interviews, ≥3 conditions | Task-based test: plan **with** vs. **without** explanation (M3 vs. M2 view), within subjects | 60-min structured review of a draft rule matrix + red flags + ED screen |
| Sample / data | Diagnosed ≤12 months (or ≤24 if recruitment is hard) | Same participants after the interview | Our clinician/dietitian contact |
| Threshold | **Continue** if ≥half name fit or "not knowing what to eat for me" as a main reason; **reframe** to M4/M5 if most name accountability or motivation | **Keep RAG** if most participants can restate *why* and prefer the explained version; **drop to M2** if the explanation is ignored | **Keep condition** if minimum rules are approved; **drop** if not |
| Limitation | Small, network-based sample; says nothing about prevalence | Stated preference ≠ behaviour over weeks | One expert's view |

## 5. Recommendation

**Prototype M3 (adaptive AI coach)** for one shared journey, **with M2 (static library) built into the same prototype as a comparison view**: same plan, no adaptation and no explanation. EX-1 interviews run **before** the prototype task in each session.

- **Simpler alternative kept:** M2 is a full fallback product if EX-2 shows explanation/adaptation adds little.
- **Watch list:** M4 (human support, E15) and M6 (family plan, A2). If interviews point there, reframe.
- **Rejected:** M7 grocery automation.
