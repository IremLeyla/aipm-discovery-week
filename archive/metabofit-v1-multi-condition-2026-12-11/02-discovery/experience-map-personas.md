# 02 – Experience Map, Provisional Personas, Pain Points – MetaboFit

*Lesson: [02-investigate-users-and-problems](../../02-ai-product-discovery/02-investigate-users-and-problems.md) · IDs → [evidence-ledger.md](../evidence-ledger.md)*

> ⚠️ **Status: provisional.** Built from secondary evidence (E-IDs) and team knowledge only. Every row tagged **[As]** is a research question, not a finding. Emotions are not filled in; they need real interviews (R-IDs) to replace the assumptions.

## 1. Current experience map: "From diagnosis to the next check-up"

| Stage | Trying to achieve | Does / uses | Receives | Friction, workaround, risk | Evidence | Open question |
|---|---|---|---|---|---|---|
| **1. Diagnosis appointment** | Understand what's wrong and what to do | Talks to GP/specialist | Diagnosis, maybe medication, "lose weight / eat healthier / move more" | Advice is general; short appointment time [As] | E2, E6 (lifestyle first-line), E11 | How specific is the advice really? Do they get a referral to a dietitian? |
| **2. First days: searching** | Find out what "healthy for my condition" means | Google, Instagram/TikTok, forums, ChatGPT, family | Lots of conflicting advice | Information overload; contradictory diets (e.g. "no carbs for PCOS") [As] | E2 (no single PCOS diet), E16 (ChatGPT fine for general advice) | Which sources do they trust, and why? |
| **3. First attempt (week 1–2)** | Start eating/moving differently | Downloads an app, tries a diet, cooks separately | Generic plans, calorie targets | Plans ignore home cuisine, family meals, budget, medication timing (E7) [As] | E13 (existing apps, mostly US) | Do they cook for others? What did they try first? |
| **4. Daily life collision (week 2–6)** | Keep it up despite work, family, cravings | Skips tracking, improvises | Little feedback; scale changes slowly | Effort > visible progress → motivation drops [As]; disordered-eating risk (E3) | E14 (~43% app dropout), E15 | **Q1: at what point and why do they stop?** |
| **5. Drop-off or plateau** | Decide whether it's worth continuing | Stops app; returns to old habits; "will try again later" | — | Guilt; no one notices they stopped [As] | E14, E15 (human support matters) | Did anyone (doctor, family) notice? |
| **6. Follow-up test / doctor visit** | Show improvement; adjust treatment | Blood test, weighing, appointment | Lab values, new advice or medication | Forgotten tests; little to report; doctor escalates medication [As] | E11 | How often? Do they prepare? Who schedules? |
| **7. Restart or maintain** | Try again or keep going | New app/diet, or keeps a routine | — | Restart cycle [As] | — | What made the people who maintained it succeed? |

**Beyond the interface:** stages 1, 6 and the family kitchen (3–4) happen outside any app. A pure app only touches stages 3–5. *Implication:* MetaboFit should connect to the doctor visit (stage 6) and to household cooking, even if only via a summary or reminder.

## 2. Does the journey differ by condition? (tests A4)

| | PCOS | Hypothyroidism | MASLD (fatty liver) | T2D / prediabetes | Obesity |
|---|---|---|---|---|---|
| Typical lifestyle goal | Insulin sensitivity, symptoms, sometimes fertility | Weight/energy management while medicated | ≥5% weight loss, 7–10% for fibrosis; avoid alcohol (E6) | Glucose control, weight | Weight loss, health gain |
| Diet specifics | No specific diet (E2) | Levothyroxine timing vs. food/coffee/calcium/iron (E7) | Hypocaloric diet, no alcohol (E6) | Carb quality/distribution [As, needs a source] | Energy deficit |
| Monitoring | Hormones, glucose (varies) | TSH checks | Liver values, imaging | HbA1c, glucose | Weight, comorbidities |
| Special safety | **ED risk (E3)** | Medication timing | Alcohol | Hypoglycaemia with some meds [As, clinician] | Weight stigma; ED risk [As] |
| Existing app alternative | US PCOS apps (E13) | [unknown] | [unknown] | Many [to research] | DiGAs zanadio/Oviva (E12) |

**Reading:** Stages 1–7 look **shared** (inference). The differences sit in *rule content* and *monitoring cadence*, not in the journey shape. This supports A4 **as an inference only**. It must be confirmed by interviews across ≥3 conditions.

## 3. Provisional behavioural personas (not demographic)

| | **A – The Overwhelmed Searcher** | **B – The Family-Kitchen Juggler** | **C – The Restart Cycler** |
|---|---|---|---|
| Context | Just diagnosed, no clear plan, consumes lots of online advice | Cooks home-cuisine meals (e.g. Turkish, Indian) for a household; can't cook separately | Has tried diets/apps several times, loses momentum after weeks |
| Job to be done | "Tell me what *I* should eat and do, safely, so I can stop searching." | "Help me adapt the food my family already eats so I don't cook twice." | "Help me keep going when life gets in the way, and restart without starting over." |
| Current behaviour / alternative | Google, social media, ChatGPT | Family recipes, a little restriction | Calorie counters, fitness apps, DiGA |
| Constraints | Low trust in conflicting sources | Time, budget, cultural food, household acceptance | Motivation dips, guilt, time |
| Decision criteria | Credibility, simplicity | Fits existing dishes and budget | Low effort, flexibility after lapses |
| Evidence | E2, E16 (inference) | Pitch idea, no evidence [As] (A2) | E14, E15 (dropout is real) |
| Key assumption to validate | A3 (sources build trust) | A2 (home cuisine raises adherence) | A1/A7/A8 (adaptation keeps people going) |

**Safety segment (not a target persona):** *People with a current or past eating disorder* (E3). The product must detect them and route them to professional help, not optimise for them.

**Minority experience to keep visible:** people with **2+ conditions** (e.g. PCOS + obesity + prediabetes). Possibly the majority, not a minority [As], and it stresses the rule-conflict risk RAI-10.

## 4. Ranked pain-point hierarchy

Ranked by consequence × confidence in evidence. Frequency is **unknown** until interviews, so no percentages.

| Rank | Pain point (consequence + context) | Type | Evidence | Confidence |
|---|---|---|---|---|
| 1 | After weeks 2–6, people stop the lifestyle change, so no improvement by the next check-up, so medication may escalate | Functional + workaround cost | E14, E15 (apps); cause **unknown** | Medium that it happens, **low on why** |
| 2 | Conflicting online advice leaves people unsure what is safe for *their* condition, so they do nothing or follow harmful trends | Trust | E2, E16 | Medium–Low |
| 3 | Generic plans don't fit home cuisine, household or budget, so extra cooking effort, so they give up | Functional / social | A2 only | Low |
| 4 | Plans ignore medication and condition specifics (e.g. levothyroxine timing), so reduced treatment effect | Functional / safety | E7 | Medium (that the interaction exists) |
| 5 | Weight-focused tools trigger guilt or disordered eating in some users, so harm | Emotional / safety | E3 | Medium–High (PCOS) |
| 6 | Follow-up tests and visits are forgotten or unprepared, so late treatment adjustment | Functional | E11 | Low |

**Competing explanations for #1 (keep all open until evidence distinguishes):**
lack of a fitting plan (A1) · lack of time · cost of food · no visible progress · no human accountability (E15) · mental load or stress · symptoms like fatigue (hypothyroidism) · family resistance.

## 5. Quick problem interview (run now, 15 min, ≥1 person per condition if possible)

Ask about **past behaviour**, never "would you use an app that…".
1. Tell me about the appointment where you got the diagnosis. What were you told to do?
2. What did you do in the first two weeks after? Where did you look for information?
3. What did you actually change? What did you stop, and when? What was happening then?
4. What do you use today (apps, people, ChatGPT)? What's the last thing you looked up?
5. When is your next blood test or doctor visit? How do you keep track?

**Capture** (anonymised; no names or exact diagnoses details beyond the condition):

| Record | Participant code | Condition | Observation or direct quote | Interpretation | Supports / weakens |
|---|---|---|---|---|---|
| R1 | P1 | [TEAM TO FILL] |  |  | A1 / A2 / A4 / A7 / A8 |

## Quality review
- [x] Segments differ by behaviour/constraint, not demographics
- [x] Map extends beyond the app (doctor, kitchen, family)
- [x] Pain points state a consequence + context
- [x] Contradictions/minorities visible (multi-condition, ED segment)
- [x] Open questions written where evidence is missing
