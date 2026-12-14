# 03 – Responsible-AI Review – MetaboFit

*Lesson: [03-review-responsible-ai](../../01-ai-product-scoping/03-review-responsible-ai.md) · Template: [responsible-ai-review.md](../../templates/responsible-ai-review.md)*

> Legal points below are **questions for qualified review**, not legal advice.

## System Function

- **Proposed AI function:**
  1. *Generate* a weekly meal + movement plan from a user profile (LLM + recipe recommender).
  2. *Adapt* the next week's plan from check-in data (agent loop).
  3. *Explain* each recommendation with a cited passage from official guidelines (RAG).
  4. *(Deferred, D3)* Judge a food photo.
- **Inputs and data sources:** Body data (height, weight, waist, age, sex), diagnosed condition(s), fitness level, injuries, diet type, allergies, cuisine, budget, time; daily check-in (meals eaten, energy, steps); recipe/nutrient data (Food.com, USDA, Open Food Facts); guideline corpus.
- **Outputs:** Weekly plan, shopping list, check-in feedback, explanation with source, reminders ("next blood test due – ask your doctor"), safety stops.
- **Possible actions:** Shows content only. **No actions outside the app.** No messages to doctors, no ordering, no medication changes.
- **Decisions that remain human:** Diagnosis; medication and dosage; whether to follow the plan; when to see the doctor; lab-test schedule (the app reminds based on the date the *user/doctor* entered, and does not decide it).
- **Non-AI alternative:** Fixed, dietitian-written plan templates per condition + calendar reminders (kept as baseline C0/C2).

**Level of automation: _Recommend_.** The AI proposes; the user decides. A **deterministic rule layer** checks every AI output *before* the user sees it and can block it (D2).

## Data and Provider Boundaries

| Data or context | Purpose | Sensitivity | Processing location or provider | Retention | Access |
|---|---|---|---|---|---|
| Diagnosed condition(s) | Choose rule set | **Special category (GDPR Art. 9)** | EU-hosted backend | Until account deletion | User only |
| Weight, height, waist | Progress, energy needs | Health data (Art. 9) | EU backend; **not sent to LLM as raw history** (only the derived values needed) | Until deletion | User |
| Medication (yes/no + name) | Trigger interaction rules + safety notice | Art. 9, high | EU backend; rules only, not LLM | Until deletion | User |
| Pregnancy / breastfeeding status | Safety stop | Art. 9, high | Onboarding gate only. **Not stored** beyond the stop decision | Not retained | — |
| Allergies, diet type, cuisine, budget | Plan filtering | Medium (religion can be inferred from halal etc.) | EU backend + LLM prompt | Until deletion | User |
| Check-ins (meals, energy, steps) | Adaptation | Health data | EU backend; summarised before sending to LLM | Rolling 12 weeks [As] | User |
| Guideline corpus | RAG explanations | Public | Vector store | Versioned | Team |
| Food photos | *Deferred (D3)* | High (may show people/places) | — | — | — |

**Prototype/research rule:** the discovery prototype uses **fictional personas only**. No real participant health data is entered into any AI tool.

## Affected People

| Group | Expected benefit | Possible harm | Ability to challenge or opt out |
|---|---|---|---|
| Newly diagnosed user | Fitting, explained plan; better adherence | Wrong/unsafe advice; disordered-eating trigger; false reassurance that delays a doctor visit; data leak | Edit/skip any meal; "this doesn't fit" feedback; delete account and data |
| Users with eating-disorder history (over-represented in PCOS, E3) | Gentle structure | Calorie/weight focus worsens ED | ED screen at onboarding → routed to professional help; no calorie numbers by default |
| Users on medication (metformin, levothyroxine, etc.) | Plan that respects timing | Interaction (e.g. levothyroxine with coffee/calcium/iron, E7) | Rule-based notice: "confirm with your doctor/pharmacist" |
| Pregnant / breastfeeding people | — | Inappropriate calorie restriction | **Safety stop:** not supported, referral to doctor |
| People with low digital/health literacy or non-German speakers | Culture-aware meals | Misread explanations | Plain-language explanations; language choice [Next] |
| Users of non-Western cuisines | Home cuisine | Recommender biased toward US recipes (E10) | Cuisine coverage test per cuisine (fairness test) |
| Treating doctor | Better-prepared patient | Conflicting advice from app | App always defers to doctor; shareable summary [Later] |
| Family members | Household-friendly meals | — | — |

## Material Risks and Controls

Each risk is written as a scenario: *Because [condition], [person] may experience [consequence], leading to [impact].*

| ID | Risk | Scenario and consequence | Proposed control (P = preventive, D = detective, C = corrective) | Evidence required | Owner |
|---|---|---|---|---|---|
| RAI-1 | Unsafe energy intake | Because the LLM optimises for weight loss, a user may receive a plan below a safe minimum, leading to fatigue, nutrient deficiency and loss of trust. | P: hard calorie/protein floor in the rule layer (values set with the dietitian). D: every generated plan is validated, and blocked plans are logged. | 0 floor violations on the evaluation set across all conditions | Safety lead |
| RAI-2 | Allergen / diet violation | Because recipe data has incomplete ingredient tags, a user with a nut allergy or halal diet may receive a non-compliant recipe, leading to an allergic reaction or a violated religious practice. | P: hard filter on ingredients (not LLM judgement). Unknown tags are excluded. C: "report a problem" button. | 0 violations on the evaluation set; tag-coverage audit | Data lead |
| RAI-3 | Disordered eating trigger | Because PCOS users have higher ED odds (E3), weight/calorie framing may trigger or worsen disordered eating, leading to serious harm. | P: short validated ED screen at onboarding (instrument chosen with the clinician). If positive: no plan, referral. No calorie numbers by default. No "good/bad food" language. D: flag rapid weight loss (>1 kg/week for 3 weeks [As, clinician to set]) or skipped meals → pause + referral. | Clinician sign-off on screen + thresholds; prototype test of the language | Safety lead |
| RAI-4 | Medication interaction | Because the user takes levothyroxine/metformin/other drugs, meal timing or foods may interfere (E7), leading to reduced treatment effect. | P: medication question → rule-based notice; the app never advises on dosage. C: "ask your doctor/pharmacist" text. | Clinician review of the interaction rule list | Safety lead |
| RAI-5 | Hallucinated or wrong explanation | Because the LLM may cite a guideline that doesn't say this, the user may trust a false claim, leading to bad decisions and undermined credibility. | P: explanations generated *only* from retrieved passages; show the quote + link. D: evaluation of faithfulness (does the quote support the claim?). If no passage is found, say "no source found" rather than inventing one. | ≥95% faithfulness on the evaluation set [As target] | Data lead |
| RAI-6 | Delayed medical care | Because the app feels like a coach, a user with worsening symptoms may rely on it instead of the doctor, leading to late treatment. | P: red-flag symptom list in the check-in (chest pain, fainting, very low/high glucose readings, etc.) → immediate "see a doctor / call 112" stop. Persistent disclaimer. | Clinician-approved red-flag list; 100% recall on red-flag test cases | Safety lead |
| RAI-7 | Regulatory misclassification | Because the app makes condition-specific, patient-specific recommendations, it may qualify as a medical device under EU MDR (E9) and be high-risk under the EU AI Act, leading to an illegal launch. | P: capstone intended purpose = "general lifestyle support". No diagnosis, no treatment or dosing claims. Wording reviewed. **Specialist review before any real launch.** | Documented intended-purpose statement; specialist opinion (open) | Weekly PM |
| RAI-8 | Health-data breach / misuse | Because health data goes to an LLM provider, it may be stored or used for training, leading to a GDPR violation and harm to users. | P: data minimisation; EU hosting; provider with no-training terms + DPA; pseudonymised prompts; explicit Art. 9 consent. | Provider terms checked; data-flow diagram | Data lead |
| RAI-9 | Cultural bias | Because Food.com is US-centric (E10), Turkish/Indian/German users may get poor-fit plans, leading to unequal value and drop-off. | D: measure the share of plans that match the requested cuisine, per cuisine. P: add cuisine-specific recipe sources. | Cuisine-match rate per cuisine (target set in Module 04) | Data lead |
| RAI-10 | Conflicting condition rules | Because users often have several conditions (e.g. PCOS + prediabetes + obesity), rule sets may conflict, leading to incoherent or unsafe plans. | P: rule precedence (strictest wins) + clinician-reviewed combination cases. D: combo cases in the evaluation set. | Evaluation set includes ≥2 combinations | Safety lead |

## Human Oversight

| Decision or action | AI role | Human role | Escalation or appeal path | Audit evidence |
|---|---|---|---|---|
| Weekly plan | Proposes | User accepts, edits, skips; rule layer blocks unsafe | "This doesn't fit me" + report | Plan version + rule-check log |
| Plan adaptation | Proposes change + reason | User confirms | Revert to previous week | Adaptation log |
| Safety stop (ED, pregnancy, red flags) | None. **Rules only** | Doctor/clinician | Referral text + emergency number | Stop event log (no content) |
| Condition rule sets | None | Clinician/dietitian approves | Team review on new evidence | Versioned rule matrix with reviewer name |
| Lab-test / doctor reminders | None (date-based) | User/doctor sets the schedule | User edits | — |

*Human-in-the-loop is only meaningful here because the user can actually reject the output, and the clinician reviews rules (not individual plans).* The clinician does **not** review every plan. That is not realistic, so the rule layer must carry the safety load.

## Scope Consequences (what this review changed)

- **Removed / deferred:** Food-photo judgement (D3, A6: high error risk, hard to explain). Any medication or dosage advice. Lab-value interpretation ("your TSH is too high"). The app only reminds, it does not interpret. Hypertension (D1).
- **Changed:** No calorie numbers by default (RAI-3). Explanations only from retrieved sources (RAI-5).
- **Added:** Onboarding safety gate (pregnancy, ED screen, red flags, under-18). Rule layer outside the LLM. "No source found" state.
- **Questions requiring specialist advice:** MDR/AI-Act classification (RAI-7); Art. 9 consent wording (RAI-8); ED screening instrument + thresholds (RAI-3); calorie floors per condition (RAI-1).
- **Stop or escalation conditions:** If the clinician cannot approve a minimum rule set for a condition, **that condition is dropped from the capstone** rather than shipped without review. If any evaluation run shows a floor/allergen violation, the build is stopped until fixed.

## Review Decision

- **Decision: Proceed with conditions.**
- **Reason:** Value is plausible and controls are proportionate *for a discovery prototype with fictional data*. Real-user deployment needs specialist review.
- **Owner accepting the remaining risk:** [TEAM TO FILL – Safety lead]
- **Evidence required before the next decision:** Clinician review of the onboarding safety gate + red-flag list; ED-safe language tested in the prototype; provider data terms checked.
