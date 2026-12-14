# MVP Investment Recommendation – MetaboFit (Module 05 showcase)

*One connected story for the final Discovery Week presentation. Answers the handout's eight final-review questions. Items marked ⟲ are updated once real interviews are in.*

## Recommendation
**Invest in a 4-week capstone build of the evaluated MVP core:** safe, culture-aware weekly plans with sourced explanations for 5 conditions, measured baseline vs. improved on one evaluation set. **Do not** build the adaptation loop, reminders, photo check or a real-user pilot yet; each has a named condition to move forward.

## The eight questions

**1. What problem and context did we investigate?**
Adults recently diagnosed with PCOS, hypothyroidism, fatty liver, type 2 diabetes/prediabetes or obesity, who are told to "change your lifestyle" and are then left to work out what that means in their kitchen, culture and week (E2, E6, E11).

**2. Which evidence changed our understanding most?**
- **E2:** there is no special "PCOS diet", so the value is *fit and adherence*, not a secret diet.
- **E15/E14:** app-only programmes lose people, and human support matters, so we moved adaptation to "Next" and put human support on the roadmap.
- **E3:** higher eating-disorder risk in PCOS, so no calorie numbers by default, an eating screen, and neutral language.
- ⟲ [Interview finding that changed the direction]

**3. What alternatives did we consider?**
Current: doctor advice + generic apps + ChatGPT + obesity DiGAs (E12, E13, E16). Simpler: a static dietitian-written plan library (M2, kept as the comparison and the baseline). Others: human-coached hybrid (M4), doctor-checkpoint (M5), family plan (M6). Rejected: grocery automation, photo check (for now).

**4. What did the prototype and research reveal?**
- Synthetic rehearsal: our guide was leading, and 6 of 7 questions were revised (it told us nothing about users).
- ⟲ Prototype sessions: comprehension of "Why this?", preference for M3 vs. M2, check-in reactions.
- ⟲ Clinician review: rule approval per condition.

**5. MVP hypothesis and measurement**
If newly diagnosed people get a plan that fits their condition, cuisine and life, is safety-checked and explained with sources, they'll follow more of it than a generic plan.
Capstone measures: **G1** 0 safety violations and 100% red-flag recall · **G2** improved > baseline on cuisine match per cuisine · **G3** ≥95% explanation faithfulness · **G4** ≥4/5 test users can explain why a meal fits them. Adherence itself needs a pilot (Next).

**6. Committed now vs. options**
- **Committed (Now):** safety layer, culture-aware recommender (baseline → improved), cited explanations, demo.
- **Options (Next):** adaptation loop, real-user pilot, doctor-visit reminders.
- **Options (Later):** human coaching, photo check, more conditions/languages, payer route.

**7. Which responsible-AI constraint materially changed the product?**
Three did:
- **Recommend-only + a rule layer outside the LLM** (generic LLM plans contain unsafe items, E16).
- **No calorie numbers + eating screen** (E3).
- **Photo check and lab interpretation removed** (accuracy and medical-device risk, E9).

**8. What important uncertainty remains?**
Whether *fit* is really why people stop (H1 ⟲); whether people keep going without a human (H3, already weakened by E15); whether a payer exists (A5); whether the product would be a medical device (RAI-7).

## What would change this recommendation
- H1 weakened → reframe the MVP toward human support (M4) or the doctor checkpoint (M5), **keeping the plan engine**.
- A condition's rules aren't approved → drop that condition.
- Journeys differ by condition → PCOS-only (C3).
- G1 can't reach 0 → deterministic assembly, fewer conditions, or stop.

## Capstone mapping (07-capstone-requirements)

| Requirement | Where it comes from |
|---|---|
| 1 Problem & value proposition | [Scoping decision pack](../01-scoping/scoping-decision-pack.md), [discovery synthesis](../02-discovery/discovery-synthesis-and-prototype-brief.md) |
| 2 Feasibility (data / model / ethics) | [WBS + spikes + risks](technical-wbs-and-risks.md), [RAI review](../01-scoping/responsible-ai-review.md) |
| 3 Scope & roadmap (2–3 goals, 3–5 opportunities, 3–5 initiatives) | [Roadmap](roadmap.md): G1–G4 (G3 bundled with G2 in the roadmap goals), 5 opportunities, 4 Now + 3 Next initiatives |
| 4 One data-powered feature, baseline → improved | D3.1 → D3.2/D3.3 + D4, evaluated in D5 |
| 5 Minimal backend | Cleaned recipe table + guideline vector index + scripts (D1, D4.1) |
| 6 Demo interface | Streamlit (D6) |
| 7 GitHub repo | D7 |
| 8 Presentation | D9 + this document |

## Done-means check (handout)
- [x] All deliverables describe the same direction
- [x] Claims trace to E/A/D IDs or carry an uncertainty label
- [ ] Prototype supports one complete journey → **after the Lovable build**
- [x] Research evidence separated from synthetic material
- [~] MVP and roadmap respond to learning: yes for secondary evidence; ⟲ interviews
- [x] Delivery includes controls and operational responsibilities (D2, D5, D10)
- [x] AI log has accepted, edited and rejected contributions
- [ ] The group can defend the recommendation and say what would change it → **rehearse**
