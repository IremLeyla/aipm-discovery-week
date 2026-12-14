# 02 – Draft Business Model Canvas – MetaboFit

*Lesson: [02-draft-business-model](../../01-ai-product-scoping/02-draft-business-model.md) · Template: [business-model-canvas.md](../../templates/business-model-canvas.md)*

Tags: **[Ev]** evidence · **[Inf]** inference · **[As]** assumption · **[Dec]** decision.
This canvas is a map of hypotheses, not a proven business.

## Four lenses: where is it fragile?

| Lens | Current state | Fragility |
|---|---|---|
| Desirability | Large affected groups (E1, E4–E6), but the actual barrier is unknown (A1) | **High** |
| Viability | No payer evidence (A5) | **High** |
| Feasibility | Public data exists (E10), and rules + RAG are buildable; 5 rule sets is a lot (A4) | Medium |
| Responsibility | Health data, ED risk (E3), medication (E7), medical-device question (E9) | Medium–High, manageable with scope cuts |

## Canvas

| Canvas block | Current hypothesis | Support or source | Confidence |
|---|---|---|---|
| **Customer segments** | *User:* adults ≤12 months after diagnosis of PCOS, hypothyroidism, MASLD, T2D/prediabetes or obesity, told to change their lifestyle. *Possible buyers (separate!):* the user (B2C), statutory insurers via DiGA (Germany's prescribable digital health apps), employers' health programmes, clinics/dietitian practices. *Affected non-users:* family members who cook; the treating doctor. | E1, E4–E6 [Ev] for size; buyer [As] A5 | Low for buyers |
| **Value propositions** | "After your diagnosis, get a week of meals and movement that fits your condition, your kitchen and your life. It adjusts as you go, and every suggestion says why, with an official source." Outcome: user keeps the lifestyle change long enough to see improvement at the next check-up. | Guidelines put lifestyle first (E2, E6) [Ev]; preference for fit/explanation A2, A3 [As] | Low |
| **Channels** | Recommendation at the moment of diagnosis (doctor/dietitian hands it over); PCOS/diabetes patient communities; app stores; (later) DiGA prescription. | [As] Doctor referral as channel untested | Low |
| **Customer relationships** | Self-service weekly loop (plan → check-in → adapt); safety escalation to the user's doctor; optional shareable summary for the next appointment. | [Dec] D2 | Medium |
| **Revenue or value capture** | Options: B2C freemium subscription (~€5–10/month [As], no evidence); insurer reimbursement (needs medical-device route, E9); B2B employer licence. *Value for the healthcare system:* better adherence → fewer complications (long-term, hard to prove). | [As] A5 | Low |
| **Key activities** | Maintain condition rule sets with a clinician; curate RAG sources; recipe/nutrient data pipeline; recommender training; **evaluation** of plans against the rules; safety monitoring; user support. | [Inf] | Medium |
| **Key resources** | Condition rule matrix; curated guideline corpus (WHO, DGE, PCOS guideline E2, MASLD E6); recipe + nutrient data (E10, USDA); LLM provider; clinical advisor. | E10 [Ev, to verify] | Medium |
| **Key partners** | Clinician/dietitian advisor (we have one contact); LLM provider; data sources (USDA, Open Food Facts, Food.com); later: insurers, patient associations. | [As] | Medium |
| **Cost structure** | LLM + embedding calls per weekly plan and check-in; data cleaning and licensing; **clinical review time**; evaluation runs after every rule/model change; GDPR-compliant EU hosting for health data; security; regulatory assessment (E9); support. | [Inf] | Medium |

## Making AI economics visible

| Cost driver | Why it matters for MetaboFit |
|---|---|
| Per-user LLM calls | Weekly plan + daily check-in feedback = ~30+ calls/user/month. Use a smaller model for check-ins and a larger one only for plan generation [Inf]. |
| Evaluation | Each rule or prompt change needs re-testing on the same evaluation set (all 5 conditions × allergies × diets). |
| Human review | Clinician time is the scarcest and most expensive resource. Keep the rule matrix small and reviewable. |
| Cost of wrong output | A wrong recommendation (e.g. a grapefruit/medication interaction, too few calories, a trigger for disordered eating) costs trust and can cause harm. This is why safety rules sit *outside* the LLM. |
| Hosting/compliance | Health data → EU hosting, encryption, DPA with LLM provider; may rule out some providers. |

## Value Chain Check

| Actor | Gives | Receives | Why they participate | Evidence or assumption |
|---|---|---|---|---|
| Newly diagnosed user | Health profile, daily check-ins, time | Fitting plan, explanations, progress | Wants to improve before the next check-up | A1 [As] |
| Treating doctor | Diagnosis, referral, lab values | Patient arriving better prepared; adherence summary | Little time for lifestyle coaching | E11 [As] |
| Dietitian | Rule review, content | Scalable support for patients between sessions | — | [As] |
| Insurer / employer | Payment | Lower long-term costs | Prevention economics | A5 [As] |
| Family cook | Cooks meals | Recipes that work for the household | — | [As] |

## Current Alternative

- **How the problem is handled today:** A leaflet or verbal advice from the doctor; generic apps (calorie counters, fitness apps, cycle trackers); social media / PCOS influencers; a one-off ChatGPT chat; a dietitian if available and affordable. *[To verify in interviews.]*
- **Why people tolerate that alternative:** Free, familiar, no setup. *[As]*
- **Evidence of willingness to change:** None yet. **Key interview question.**

## Assumption Register (top 5 to validate)

| # | Assumption | Impact if wrong | Uncertainty | How to investigate |
|---|---|---|---|---|
| 1 | A1: The barrier is the lack of a fitting, adaptive plan (not motivation, money or time) | Critical: the mechanism is wrong | High | Recent-behaviour interviews with diagnosed people |
| 2 | A4: One core fits 5 conditions | High: scope explodes | Medium | Dietitian review of a draft rule matrix; compare journeys in interviews |
| 3 | A7: Users will check in daily for 4+ weeks | High: no data for adaptation | High | Ask about past tracking behaviour; prototype test |
| 4 | A5: Someone pays (user, insurer or employer) | High for the business, low for the capstone | High | 2–3 willingness-to-pay questions; desk research on DiGA requirements |
| 5 | A3: A "why + source" explanation increases trust and action | Medium: RAG is less valuable | Medium | Prototype A/B: plan with vs. without explanation |

## Contradictions and Decisions

| Tension or contradiction | Why it matters | Current decision | Revisit when |
|---|---|---|---|
| Insurer payment (DiGA) needs medical-device status, but staying a wellness app avoids regulation (E9) | Business model vs. regulatory burden | Capstone = non-device "lifestyle support" intended purpose, with no diagnostic or treatment claims [Dec] | Before any real launch |
| Personalisation needs rich health data, but minimisation is safer | Privacy vs. value | Collect only what a rule actually uses (see RAI review) | After rule matrix is final |
| Calorie targets help weight loss, but can trigger disordered eating (E3) | Harm vs. outcome | No calorie numbers by default; plate/portion framing; ED screen [Dec] | After dietitian review |

## AI review prompt used
> "Review this Business Model Canvas as a skeptical product and operations partner…" (see the lesson). Result logged in [ai-collaboration-log.md](../ai-collaboration-log.md).
