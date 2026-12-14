# MVP Feature List – MetaboFit

*Consolidates the [MVP brief](mvp-brief.md), [prioritised backlog](prioritized-backlog.md) and [roadmap](roadmap.md) into one list. IDs → [evidence-ledger.md](../evidence-ledger.md). Items marked ⟲ get re-checked when the [research readout](../04-research/research-readout.md) is filled.*

## What "MVP" means here

| Version | What it is | Users |
|---|---|---|
| **Capstone MVP core (this list)** | The real value path works end to end: real recipe data, real safety rules, real retrieval, real explanations. Measured on an evaluation set and demoed. | Fictional profiles only (Aylin, Markus) |
| Pilot MVP (Next) | Same core plus accounts, consent, EU hosting, clinician sign-off | Real consenting users |

**The one job of the MVP:** a newly diagnosed person gets a safe weekly meal and movement plan that fits their condition(s) and home cuisine, and understands *why* each meal fits them.

**Priority key:** **Must** = no MVP without it · **Should** = planned, has a fallback · **Could** = only if capacity remains · **Won't** = explicitly out of this MVP.

---

## 1. User-facing features (journey order)

| # | Feature | What the user can do | Priority | Why (evidence / control) | Done when |
|---|---|---|---|---|---|
| F1 | **Welcome and scope notice** | Learn what MetaboFit does and does not do ("lifestyle support, not medical advice; your doctor stays in charge") | **Must** | RAI-7 (intended purpose), E9 | Notice shown before any input; wording checked against the MDR intended-purpose line |
| F2 | **Safety gate** | Answer pregnancy/breastfeeding, age, medication and 5 eating-behaviour screening questions | **Must** | RAI-3, RAI-4, E3, E7 | Every stop condition leads to a **safety stop screen with referral**; no plan is generated past a stop |
| F3 | **Profile setup** | Choose condition(s) (multi-select), cuisine, diet type, allergies, weekly budget, cooking time, activity level/injuries; height/weight **optional** | **Must** | A2 ⟲, rule inputs | Missing required fields are flagged; overlapping conditions (e.g. PCOS + prediabetes) accepted |
| F4 | **Weekly plan** | See a 7-day plan of meals and movement | **Must** | N-2, H1 ⟲ | Plan generated from real recipes; every item passes the rule engine (B2) |
| F5 | **Medication notice** | See a clear notice when their medication may interact with the plan | **Must** | E7, RAI-4 | Shown whenever a flagged medication is entered |
| F6 | **"Why this?" explanation** | Tap a meal and read a plain-language reason plus the official source it comes from | **Must** | N-3, E16, A3/H2 ⟲ | Each claim cites a retrieved passage; ≥95% faithfulness on the eval sample (G3) |
| F7 | **"No source found" fallback** | See an honest "no source found" instead of an invented reason | **Must** | RAI-5 | Triggered when retrieval confidence is below threshold; never a citation-free claim |
| F8 | **Swap a meal** | Replace a meal with one of 3 alternatives; unsafe options shown greyed out **with the reason** (icon + text) | **Must** | D2 (user control), RAI-1 | Every alternative re-checked by the rule engine; blocked reason visible |
| F9 | **Red-flag symptom stop** | Report a warning symptom and be told to contact a doctor instead of continuing | **Must** | RAI-6 | 100% recall on the red-flag eval cases |
| F10 | **Recoverable error** | If generation fails: retry, or fall back to a basic plan for their condition | **Should** | Prototype contract | Failure never leaves an empty screen |
| F11 | **Shopping list** | Get the week's ingredients as a list, grouped by aisle | **Should** | Convenience; team decision 2026-12-11 | Built from the final plan, updated after swaps and regeneration |
| F12 | **Recipe detail view** | Tap a meal to see ingredients, steps, cooking time and cost per portion | **Must** | Makes the plan cookable; A2 ⟲, A-new | Every plan recipe has ingredients, steps and time; cost shown as an estimate |
| F13 | **"Never show me…" dislikes** | Exclude ingredients they don't like | **Must** | User control (D2); A-new (dislikes drive drop-out) | A disliked ingredient never appears in the plan or in swap options; eval cases added to B6 |
| F14 | **Edit profile + regenerate** | Change cuisine, budget, allergies, dislikes or conditions and get a new plan without starting over | **Must** | User control (D2); A-new | Regenerated plan passes the rule engine; safety gate answers re-checked if conditions or medication change |
| F15 | **Save / print the week** | Download the week as a PDF or print it | **Should** | No accounts in the MVP, so this is how users keep their plan; A-new | PDF includes plan, sources and the "not medical advice" notice; nothing stored by MetaboFit |
| F16 | **Condition explainer** | Read a short, sourced intro: "what your condition means for food and movement" | **Should** | N-3, E2/E6/E17; A-new (helps the Overwhelmed Searcher) | Every statement cites the guideline library (B4); "no source found" rule (F7) applies; no calorie or weight targets |
| F17 | **Check-up prep** | Enter the next blood-test date, download a calendar entry (.ics), and get 3 sourced questions for the doctor | **Should** | E11, X-3 (small version); interview Q9 ⟲ | .ics opens in Apple, Google and Outlook calendars; questions cite a source; date not stored by MetaboFit |

## 2. Behind-the-scenes features (what makes the plan real)

| # | Feature | Purpose | Priority | Why | Done when |
|---|---|---|---|---|---|
| B1 | **Recipe dataset** (cleaned, tagged by cuisine, diet, allergens) + provenance record | Input for the recommender | **Must** | E10, capstone "real data" | Data audit spike S-1 passed; licence and source documented |
| B2 | **Safety rule engine** (energy floor, allergens, diet type, per-condition rules, precedence when conditions overlap) | Guarantees every plan item is safe | **Must** | N-1, E16, RAI-1/2/10 | Unit-tested; clinician-reviewed rule matrix; **0 violations** on eval set (G1) |
| B3 | **Recipe recommender: baseline → improved** | **The data-powered feature.** Baseline = rules + rating-ranked lookup; improved = cuisine/constraint-aware re-ranking | **Must** | Capstone req. 4, N-2, G2 | Improved beats baseline on cuisine match for **every** tested cuisine (Turkish, Indian, German), same eval cases |
| B4 | **Guideline corpus + retrieval index** | Source material for "Why this?" | **Must** | E2, E6, E17 | Official guidelines only; licence checked |
| B5 | **LLM week assembly** | Turns ranked recipes into a varied week | **Should** | Fit, variety | Passes G1; **fallback:** deterministic assembly if it fails G1 or capacity |
| B6 | **Evaluation set + harness + comparison report** | Proves baseline → improvement honestly | **Must** | Capstone req., G1–G3 | Same cases run on both versions; results in the report |
| B7 | **Nutrient enrichment** | Fill nutrient gaps in recipe data | **Could** | Data quality | Only if S-1 shows gaps |

## 3. Demo interface

| # | Feature | Priority | Done when |
|---|---|---|---|
| D1 | **Streamlit demo** of the full path: safety gate → profile → plan → "Why this?" → swap | **Must** | Runs from the README with fictional profiles |
| D2 | **Baseline / improved toggle** for presenters | **Must** | Same profile shows both versions side by side |
| D3 | Accessible basics: visible labels, keyboard use, AA contrast, meaning never shown by colour alone | **Must** | Checked before the final demo |

---

## 4. Not in this MVP (and when it could come back)

| Feature | Decision | Comes back if… |
|---|---|---|
| Daily check-in + plan adaptation | **Won't → Next (X-1)** | Interviews support H1/H3; evidence for self-guided adherence is weak today (E15) |
| Push reminders for blood tests / doctor visits | **Won't → Pilot (X-3)**. The calendar-file version is in the MVP (F17) | Accounts exist **and** ≥ half of participants struggle to track tests (interview Q9) |
| Weekly cost estimate vs. budget | **Won't** (team decision 2026-12-11) | Interviews show budget is a main reason people stop; per-portion cost is already in F12 |
| Batch cooking / leftovers | **Won't** (team decision 2026-12-11) | Interviews show cooking time is the main barrier |
| Household portion scaling | **Won't → Later (L-5)** (confirmed 2026-12-11) | Interviews show the household is the bottleneck |
| Accounts, saved data, EU hosting, consent flow | **Won't → Pilot (X-2)** | Real users are involved; GDPR/MDR view is in place |
| Food-photo check | **Won't → Later (L-2)** | Strong user pull **and** an accuracy spike passes |
| Dietitian chat / human coaching | **Won't → Later (L-1)** | H3 weakened or pilot retention is low |
| Hypertension, German/Turkish UI | **Won't → Later (L-3)** | After the pilot |
| Calorie numbers, weight charts, streaks, badges | **Never by default** | Conflicts with ED-risk controls (D5, RAI-3) |
| Payments, grocery ordering | **Won't** | Not part of the value test |

## 5. Count and fit

- **Must:** 12 user-facing + 5 behind-the-scenes + 3 demo = **20 features**.
- **Should:** 5 user-facing (F10, F11, F15, F16, F17) + B5. **Could:** B7.
- **Capacity:** the backlog's Musts were ~50 person-days of ~61 committable. The F11–F17 additions add **~7–9 pd (rough AI guess, team to re-estimate)**, so Must + Should come to **~61–63 pd**. There is no slack left before the protected reserve.
- **Fragile points:** clinician review of the rule matrix (B2) and the improved recommender (B3). If either slips, cut in this order: **F16 → F15 → F17 → F11**, then switch B5 to deterministic assembly. If the clinician is unavailable until week 3, reduce to 3 conditions (PCOS, T2D/prediabetes, obesity). That is a **team decision**.

## 6. Decision log

| Date | Decision | Decided by | Reason |
|---|---|---|---|
| 2026-12-11 | Kept F1–F10. **Added as Must:** F12 recipe detail, F13 dislikes, F14 edit + regenerate. **Added as Should:** F15 save/print, F16 condition explainer, F17 check-up prep (.ics). F11 shopping list Could → Should. | Team (from AI-proposed options) | Make the plan cookable and give users control without accounts |
| 2026-12-11 | **Rejected for the MVP:** weekly cost estimate, batch cooking, weekly check-in + adaptation, household portions, **food-photo check** | Team | Food photo: safety risk of a wrong verdict and its own evaluation cost (D3). Others: no evidence yet, or capacity |

`A-new` = a new assumption with no evidence yet. Test it in the user sessions (G4) and add it to the [evidence ledger](../evidence-ledger.md) if it holds up.

## 7. Open questions for the team

- [TEAM TO FILL] Which ED screening instrument does the clinician choose for F2?
- [TEAM TO FILL] Do real interviews confirm that *fit* is the barrier (H1)? If not, re-rank F4/F6 vs. the deferred check-in.
- [TEAM TO FILL] Does recipe data cover all 3 demo cuisines well enough (spike S-1)?
