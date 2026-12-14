# 01 – Product Direction Record

*Lesson: [01-select-product-direction](../../01-ai-product-scoping/01-select-product-direction.md) · Evidence IDs refer to [evidence-ledger.md](../evidence-ledger.md)*

## 1. Separate the levels first

Our raw ideas mixed problems, solutions and features. Sorted:

| Level | MetaboFit item |
|---|---|
| Problem signal | People are told "change your diet and exercise" after a diagnosis, and then are left alone with it (E11, A1). |
| Opportunity | Help newly diagnosed adults turn a doctor's lifestyle advice into daily routines they can sustain. |
| Solution hypothesis | A plan that adapts to their condition, culture, life and progress, and explains why. |
| Features | Weekly meal/exercise plan, shopping list, daily check-in, food-photo check, blood-test reminders, RAG explanations. |

The food-photo check and blood-test reminders are **features**, not separate directions. We compare at the problem/opportunity level only.

## 2. Candidate problem statements

| # | Problem statement |
|---|---|
| **C1** | Adults newly diagnosed with a lifestyle-related condition (PCOS, hypothyroidism, fatty liver, type 2 diabetes/prediabetes, obesity) struggle to **turn "change your lifestyle" into daily meals and movement** that fit their condition, culture and schedule, which leads to giving up within weeks and no improvement at the next check-up. |
| **C2** | The same people struggle to **keep track of ongoing monitoring** (blood tests, lab values, doctor follow-ups), which leads to missed tests and late adjustment of treatment. |
| **C3** | Women recently diagnosed with **PCOS only** struggle to find diet and exercise guidance that fits their symptoms and home cuisine, which leads to confusion from conflicting online advice and giving up. |
| **C0** (baseline) | *Do nothing new:* patients use the doctor's leaflet, generic apps (calorie counters, fitness apps), a dietitian if available, or ask ChatGPT once. |

## 3. Scoring (1 = weak, 5 = strong)

| Criterion | Weight | C1 Multi-condition lifestyle coach | C2 Monitoring companion | C3 PCOS-only coach |
|---|---|---|---|---|
| User relevance | 3 | 4 (E1, E4–E6: large groups; need assumed A1) | 3 (E11, team only) | 4 (E1, E2) |
| Consequence | 2 | 4 (no improvement → disease progression, E6) | 4 (late detection) | 4 |
| Access | 2 | 4 (we can reach people with these conditions + a clinician/dietitian) | 3 | 4 |
| AI rationale | 2 | 4 (personalisation across many variables; RAG explanation) | 2 (reminders are mostly rules/calendar) | 4 |
| Feasibility (4 weeks) | 2 | 3 (5 rule sets is a lot) | 4 | 4 |
| Responsible use | 3 | 3 (health data, ED risk E3, medication E7) | 4 (lower harm) | 3 (ED risk E3) |
| Learning value | 2 | 5 (tests the core shared-journey assumption A4) | 3 | 3 |
| **Weighted total (/80)** | | **61** | **53** | **59** |

### Reading the score, not obeying it
- **Weakest evidence:** "User relevance" for C1 rests on prevalence (E1, E4–E6), which shows the groups are *large*, not that they *struggle in the way we think* (A1). Prevalence ≠ demand.
- **Sensitivity:** If Feasibility were weighted 3 instead of 2, the gap shrinks to 1 point (C1 64 vs. C3 63). The C1–C3 choice is **close**: C3 is our fallback if 5 conditions prove too broad.
- **Hidden constraint:** C1 and C3 both carry eating-disorder risk (E3) and medical-device risk (E9). Not a blocker, but it shapes scope (see Responsible-AI review).
- **Are we picking the easiest build?** No. C2 is the easiest; we did not pick it.

## 4. Decision

**Selected: C1, the multi-condition lifestyle coach (D1),** with the monitoring needs of C2 kept as one supporting part of the journey (e.g. "next blood test due" reminder), not as the core.

| Alternative | Why not selected now |
|---|---|
| C2 Monitoring companion | Lower AI rationale; reminders can be solved with a calendar. Kept as a small supporting feature. |
| C3 PCOS-only | Close second. Rejected because the team explicitly wants a reusable core across conditions for the capstone. **Fallback if research shows the 5 journeys differ too much.** |
| C0 Do nothing / generic tools | Kept as the **comparison baseline** in every test. |

**Remaining disagreement / open point:** whether 5 conditions in 4 weeks is realistic. Agreed resolution: one shared journey, condition as a profile setting; rule depth per condition proportional to evidence.

## 5. Pre-mortem: "It's 6 months later and MetaboFit failed. Why?"

*[TEAM TO FILL: each member writes 1 reason independently, before reading the list below.]* AI-suggested starter reasons, clustered:

| Cluster | Plausible failure reason |
|---|---|
| User need | People don't lack plans; they lack motivation/time. A better plan changes nothing (A1). |
| Adoption | Daily check-ins feel like a chore; drop-off after week 1 (A7). |
| Data | No reliable culture-specific recipe data with nutrient values for Turkish/Indian home cooking (E10 is US-centric). |
| Feasibility | Rule sets for 5 conditions + overlaps (PCOS + prediabetes + obesity) become contradictory (A4). |
| Business model | Nobody pays: users expect free, insurers need medical-device status (A5, E9). |
| Operations | No clinician available to review rules and content. |
| Harm | Calorie-focused plan triggers disordered eating (E3), or plan conflicts with medication (E7). |

**Most consequential uncertain reason → first discovery question:** *User need (A1).* If the real barrier isn't "no fitting plan", the whole product mechanism is wrong.

## 6. One-page record (deliverable)

1. **Problem statement:** C1 above.
2. **Primary user:** Adults (18–55) in Germany diagnosed within the last ~12 months with one of the 5 conditions, told by a doctor to change diet and exercise, not pregnant, not under specialist nutrition therapy.
3. **Evidence today:** Large affected populations (E1, E4–E6); guidelines put lifestyle first-line (E2, E6); safety-relevant interactions (E3, E7). **No direct user evidence yet.**
4. **Riskiest assumptions:** A1 (real barrier), A4 (one core fits 5 conditions), A7 (check-in adherence), A5 (who pays).
5. **Why this over alternatives:** Highest learning value and AI rationale. Fits the capstone's need for one deep data-powered feature. C3 kept as fallback.
6. **First discovery question:** *What actually happens in the first 8 weeks after diagnosis, and at what point and why do people stop following lifestyle advice?*

## Quality Gate check
- [x] Problem understandable without the feature
- [x] Target group specific enough to recruit
- [x] Evidence and assumptions visibly separated (E vs. A IDs)
- [x] AI rationale explained; simpler option (C0, C2) kept open
- [x] Largest unresolved uncertainty named (A1)
