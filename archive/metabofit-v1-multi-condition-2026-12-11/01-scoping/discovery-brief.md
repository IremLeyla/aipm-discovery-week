# 04 – Discovery Brief – MetaboFit

*Lesson: [04-bound-discovery-scope](../../01-ai-product-scoping/04-bound-discovery-scope.md) · Template: [discovery-brief.md](../../templates/discovery-brief.md)*

This brief defines the decision we need to make and the evidence that could change it. It is not a requirements document.

## Product Hypothesis

**We believe** adults diagnosed in the last 12 months with PCOS, hypothyroidism, fatty liver, type 2 diabetes/prediabetes or obesity **experience** a gap between "change your lifestyle" and what to actually cook and do each day, **in the weeks after the diagnosis appointment**. **If we enable** a weekly plan that fits their condition, home cuisine, budget and time, adapts to their check-ins, and explains each recommendation with an official source, **they will** follow the plan on most days for at least 4 weeks (vs. their current approach), **because** fit removes daily decision effort and explanations build the trust to keep going.

**We will reconsider this direction if:**
- fewer than half of interviewed diagnosed people describe "not knowing what to eat/do for *my* condition and life" as a main reason for stopping (→ the barrier is motivation, time or money: reframe toward habit/coaching or stop);
- the post-diagnosis journeys differ so much between conditions that no shared flow exists (→ fall back to C3, PCOS-only);
- the clinician/dietitian judges that safe condition-specific advice cannot be given without individual professional assessment (→ reframe as a "prepare for your dietitian" tool or stop).

## Scope

- **Primary user and context:** Adults 18–55 in Germany, diagnosed ≤12 months ago with one of the 5 conditions, told to change diet/exercise, cooking at home at least sometimes.
- **Decision this discovery must support:** *Prototype* the shared adaptive-plan journey, *research first*, *reframe* (narrow to PCOS or to monitoring), or *stop*.
- **In scope:** The post-diagnosis journey (first 8 weeks); current alternatives; trust in AI health advice; cultural food fit; check-in willingness; minimum safe rule set per condition.
- **Out of scope:** Food-photo recognition (D3); lab-value interpretation; medication advice; hypertension; pregnancy; under-18s; production architecture; pricing experiments.
- **Constraints:** ~1 week for discovery; no real health data in AI tools; one clinician contact; public data only.
- **Known responsible-AI boundaries:** Automation level *Recommend*; rule layer outside the LLM; no calorie numbers by default; safety stops (see [responsible-ai-review.md](responsible-ai-review.md)).
- **Decision deadline:** End of Discovery Week (genuine, course schedule).

## Current Evidence

| Claim | Evidence or source | Confidence | Limitation |
|---|---|---|---|
| The 5 conditions affect large populations | E1, E4, E5, E6, E8 | High | Size ≠ demand |
| Lifestyle change is first-line care | E2 (PCOS), E6 (MASLD) | High | Guidelines don't prescribe one specific diet (E2) |
| Safety interactions exist (ED, medication) | E3, E7 | Medium–High | Thresholds need a clinician |
| Monitoring is ongoing after diagnosis | E11 | Medium | Team knowledge only |
| Users stop because the plan doesn't fit | A1 | **Low** | Untested, the core risk |
| Public recipe and rating data exists | E10 | Medium | US-centric |

## Discovery Questions

| # | Question | Why it matters | Method | Decision criterion |
|---|---|---|---|---|
| Q1 | What happened in the first 8 weeks after your diagnosis, and when and why did you stop or change what you tried? | Tests A1 (core mechanism) | 6–8 recent-behaviour interviews (≥1 per condition) | ≥50% name "not knowing what fits me" as a main barrier → continue |
| Q2 | Which steps of the journey are shared across conditions, and which differ? | Tests A4 (one core) | Interviews + experience map per condition | Shared journey for ≥4 of 5 conditions → keep multi-condition |
| Q3 | What do people use today (apps, ChatGPT, family, dietitian), and what's missing? | Defines baseline C0 | Interviews + review of 3–5 competitor apps | Clear unmet need vs. alternatives |
| Q4 | What does safe "condition-aware" advice mean per condition, and what must never be said? | Safety + feasibility | 1 structured clinician/dietitian interview + draft rule matrix | Clinician approves a minimum rule set for each kept condition |
| Q5 | Would people do a short daily check-in, and what did they do with past trackers? | Tests A7 | Interviews (past behaviour, not intentions) | Evidence of ≥4 weeks of past tracking in ≥half of participants |
| Q6 | Does a "why + source" explanation change trust or intention? | Tests A3 | Prototype comprehension test (Module 03/04) | Participants can restate the reason; more prefer it with the explanation |

## Learning Sequence

| Priority | Assumption | Smallest credible test | Evidence expected | Owner |
|---|---|---|---|---|
| 1 | A1 – barrier is lack of fit | Recent-behaviour interviews | Stories of stopping + stated reasons | Research lead |
| 2 | Safety feasibility (RAI-1, 3, 4, 6) | Clinician interview with draft rule matrix | Approved/rejected rules per condition | Safety lead |
| 3 | A4 – shared core | Experience map comparison | Overlapping steps | Research lead |
| 4 | A7 – check-in adherence | Interview questions on past tracking | Past behaviour | Research lead |
| 5 | A3 – explanations matter | Prototype test | Comprehension, preference | Prototype lead |
| 6 | A5 – who pays | 2 questions in interviews + DiGA desk research | Payer signals | Weekly PM |

## Responsible-AI Constraints

- **Data boundaries:** Fictional personas in all AI tools and prototypes; interviews anonymised (participant codes P1…); no health records collected.
- **Human oversight:** User decides; clinician approves the rule sets; any team member can veto on safety grounds.
- **Material risks:** RAI-1 to RAI-10 (unsafe intake, allergens, ED trigger, medication, hallucinated sources, delayed care, MDR, data, cultural bias, rule conflicts).
- **Required controls or specialist review:** Clinician (rules, ED screen, red flags); regulatory/GDPR specialist before any real launch.

## Decision Record

- **Current direction:** C1 multi-condition adaptive lifestyle coach (D1), automation level Recommend (D2), photo check deferred (D3).
- **Alternatives retained:** C3 PCOS-only (fallback); C2 monitoring reminders (supporting feature); C0 static plans + reminders (baseline).
- **Open questions:** Q1–Q6; who pays (A5); MDR classification.
- **Next review trigger:** After the first 4 interviews and the clinician interview.

## Handoff to Product Discovery (Module 02)

- **Evidence ledger location:** [`deliverables/evidence-ledger.md`](../evidence-ledger.md)
- **First user or market question:** Q1.
- **First prototype question, if already justified:** Not yet. Candidate: *"Can a newly diagnosed person understand and accept their first adapted weekly plan, and do they trust why it fits them?"*
- **Conditions that would stop or reframe the work:** See "We will reconsider this direction if" above.
