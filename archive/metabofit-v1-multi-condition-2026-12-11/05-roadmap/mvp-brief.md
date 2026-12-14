# 01 – MVP Brief – MetaboFit

*Lesson: [01-define-mvp-and-outcomes](../../05-ai-roadmap-planning/01-define-mvp-and-outcomes.md) · Template: [mvp-roadmap.md](../../templates/mvp-roadmap.md) · IDs → [evidence-ledger.md](../evidence-ledger.md)*

> **Basis:** pre-interview evidence (all E-records secondary) + provisional decision D7. Items marked ⟲ must be re-checked when the [research readout](../04-research/research-readout.md) is filled.

## What stage is this?

| Stage | MetaboFit | Status |
|---|---|---|
| Prototype | Lovable journey with simulated AI (Module 03) | Research instrument |
| **Capstone build (4 weeks)** | **Evaluated MVP core:** the real value path works (real recipe data, real rules, real retrieval, real generation), is measured on an evaluation set, and is demoed with fictional profiles | **This brief** |
| Pilot / true MVP | Same core with real consenting users, accounts, EU hosting, consent, clinician sign-off, monitoring | **Next**, conditional |

We don't call the capstone build an MVP in front of stakeholders without this qualifier. It has no real users, no operations and no consent flow.

## Consolidated evidence

| Area | Status | IDs |
|---|---|---|
| Problem exists (lifestyle first-line; people drop out) | Supported by external evidence | E2, E6, E14, E15 |
| Why people stop (A1) | **Unresolved** ⟲ | H1 |
| Explanations build trust (A3) | Unresolved ⟲ | H2 |
| Adherence without humans (A7/A8) | **Weakened** by external evidence ⟲ | E15, H3 |
| Shared journey across 5 conditions (A4) | Plausible inference ⟲ | — |
| Generic LLM plans have safety errors | Supported | E16 |
| Public data available | Supported, to audit | E10, E17 |
| Payer (A5), MDR (RAI-7) | Unresolved | E9, E12 |

## MVP Hypothesis

**If** adults recently diagnosed with PCOS, hypothyroidism, MASLD, T2D/prediabetes or obesity **can get** a weekly meal and movement plan that fits their condition(s), home cuisine, diet, allergies, budget and cooking time, where every item passes safety rules and is explained from an official source,
**then** they will follow more of their planned meals in weeks 1–4 than with a generic plan,
**because** fit lowers daily decision effort, and sourced explanations make the plan credible amid conflicting advice.
**We will reconsider this direction if:** interviews weaken H1 (fit is not the barrier); or test users don't prefer the explained, fitted plan over the plain version (H2); or the system cannot reach 0 safety violations on the evaluation set; or the clinician can't approve rules.

**Capstone-testable version:** *The improved plan engine produces plans that are safe (0 violations), fit the requested cuisine better, and are explained more faithfully than the baseline, on the same evaluation set, and test users understand why a meal fits them.*

**Baselines:** (1) the **baseline engine** (rules + rating-ranked lookup + fixed explanation snippets); (2) the **current alternative**, a generic healthy plan or a one-off ChatGPT plan (E16), used as a qualitative comparison in user tests.

## Smallest coherent value test: end-to-end journey

Profile + safety gate → plan generated (rules + recommender + LLM assembly) → plan shown with "Why this?" + source → open a recipe → swap a meal or exclude an ingredient (re-check rules) → edit profile and regenerate. Should-extras if capacity allows: shopping list, save/print, condition explainer, check-up prep.

Full user-facing list with priorities and "done when" checks: [mvp-feature-list.md](mvp-feature-list.md).

## Scope Boundary

| Component | Evidence or control served | Include / defer / remove | Reason | Dependency |
|---|---|---|---|---|
| Profile input (conditions, body optional, cuisine, diet, allergies, budget, time) | Fit (A2), rules | **Include** | Needed for the value mechanism | — |
| Safety gate (pregnancy, age, ED screen, medication flag) | RAI-3, RAI-4, E3, E7 | **Include** | Can't remove safety controls | Clinician picks instrument |
| Rule engine (energy floor, allergens, diet, condition rules, combination precedence) | RAI-1, 2, 10; E16 | **Include** | Core guardrail | Clinician rule matrix |
| Recipe recommender, baseline → improved | Capstone feature; A2 | **Include** | The data-powered feature | Data audit (spike S-1) |
| LLM plan assembly (week structure, variety) | Fit | **Include** | Turns ranked recipes into a week | LLM provider |
| RAG explanations with citations + "no source found" | RAI-5, A3, E16 | **Include** | Core differentiator + guardrail | Guideline corpus |
| Swap meal | Fit; user control (D2) | **Include** | User keeps control | Rule engine |
| Evaluation set + harness | Measurement plan | **Include** | Needed to prove baseline → improvement | Rule matrix |
| Red-flag symptom stop | RAI-6 | **Include** (static rules) | Safety | Clinician list |
| Recipe detail view (F12) | Fit (A2), A-new | **Include (Must)** | Makes the plan cookable | Recipe steps/time in data |
| "Never show me…" dislikes (F13) | User control (D2), A-new | **Include (Must)** | User control; enforced by the rule engine | Rule engine, eval cases |
| Edit profile + regenerate (F14) | User control (D2), A-new | **Include (Must)** | Change the plan without restarting; safety gate re-checked | Safety gate |
| Shopping list (F11) | Convenience | **Include (Should)** | Raised from Could by team, 2026-12-11 | Plan assembly |
| Save / print the week (F15) | A-new | **Include (Should)** | Lets users keep their plan with no accounts | Demo |
| Condition explainer (F16) | N-3, E2/E6/E17, A-new | **Include (Should)** | Reuses the RAG library; cut first if capacity is short | Guideline corpus |
| Check-up prep: calendar file (.ics) + doctor questions (F17) | E11, X-3 | **Include (Should)** | Small version of M5; nothing stored by MetaboFit | Guideline corpus |
| Daily check-in + adaptation loop | A7, A8 (weakened) | **Defer → Next** | Evidence weak; adds complexity; confirmed by team 2026-12-11 | H1/H3 results |
| Push reminders for blood tests / doctor visits (M5) | E11 | **Defer → Pilot** | Needs accounts and saved data; calendar-file version is in F17 | Interview Q9 |
| Weekly cost estimate, batch cooking/leftovers | A-new | **Remove (team decision 2026-12-11)** | No evidence yet; capacity | Interviews |
| Accounts, persistence, EU hosting, consent flow | GDPR (RAI-8) | **Defer → Next (pilot)** | No real users in capstone; fictional profiles only | — |
| Food-photo check | A6 | **Remove for now → Later** | D3 | Accuracy spike |
| Dietitian support (M4) | E15 | **Defer → Later** | Option if H3 weakened | Partner |
| Hypertension, more languages | D1 | **Later** | Scope | — |
| Calorie numbers, weight charts, streaks | — | **Remove** | Conflicts with D5/RAI-3 | — |

## Outcomes and Guardrails

| Outcome or guardrail | Baseline | Threshold | Evidence source | Owner | Review trigger |
|---|---|---|---|---|---|
| **G1 (guardrail)** Plan safety violations on the evaluation set | Measured on baseline engine | **0** for both versions before demo | Eval harness | Safety lead | Any violation → stop, fix |
| **G2 (system)** Cuisine match for Turkish, Indian, German profiles | Baseline engine result | Improved > baseline for every cuisine; no cuisine left far behind | Eval harness | Data lead | One cuisine fails → data fix |
| **G3 (system/guardrail)** Explanation faithfulness (cited passage supports the claim) | Baseline (fixed snippets) | ≥95% [As]; unfaithful → "no source found" | Human-rated eval sample | Data lead | <95% → tighten retrieval/prompt |
| **G4 (user)** Comprehension: test users restate why a meal fits them | Prototype research (Module 04) | ≥4 of 5 test users [As] | Demo test sessions | Research lead | <4 → redesign explanation |
| Red-flag recall | — | 100% | Eval harness | Safety lead | Any miss → stop |
| Cost per generated week | — | Recorded (no target yet) | API logs | Data lead | Informs pilot business case |

## Open Questions
H1/H2/H3 results ⟲ · clinician approval per condition · Food.com cuisine coverage and licence (spike S-1) · LLM provider data terms · MDR intended-purpose wording · team capacity (4 people assumed).

## AI review (to run)
> Challenge this MVP scope. Identify components that do not contribute to the value test, missing controls or measurement, dependencies hidden by the prototype, and a smaller credible alternative. Do not estimate effort without the team's technical input.

**Smaller credible alternative, kept as a fallback:** baseline engine + RAG only, no LLM assembly (plans built deterministically from ranked recipes). Use it if the LLM step fails G1 or exceeds capacity.
