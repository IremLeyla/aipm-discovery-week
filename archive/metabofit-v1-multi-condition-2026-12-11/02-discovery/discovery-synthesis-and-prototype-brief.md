# 04 – Discovery Synthesis, Stress Test and Prototype Brief – MetaboFit

*Lesson: [04-synthesize-and-stress-test](../../02-ai-product-discovery/04-synthesize-and-stress-test.md) · Module 02 showcase artifact · IDs → [evidence-ledger.md](../evidence-ledger.md)*

## Decision memo (for someone who wasn't in the room)

**Decision supported:** Should we prototype the adaptive post-diagnosis coach, research first, reframe, or stop?

**Recommendation: PROTOTYPE, conditional.** The prototype is a *research instrument* for Module 04, **paired with problem interviews in the same session**. Our evidence is still all secondary. If the problem interviews fail the threshold, we reframe before building anything further.

### 1. Users and context
Adults diagnosed ≤12 months ago with PCOS, hypothyroidism, MASLD, T2D/prediabetes or obesity, in the weeks after being told to change their lifestyle. Primary persona for the prototype: **A – Overwhelmed Searcher**, with B (Family-Kitchen Juggler) as secondary.

### 2. What we know (insights)
| # | Insight (observed → interpretation → implication → still to test) | Evidence |
|---|---|---|
| I-1 | Lifestyle change is first-line, but guidelines don't prescribe one condition diet → the value isn't a "secret PCOS diet" but **turning general guidance into a personal, doable week** → MetaboFit must be framed as fit + adherence → test whether "fit" is the barrier (A1). | E2, E6, E17 |
| I-2 | Health apps lose ~40% of users, and app-only weight effects fade after ~6 months while human support helps → **adherence is the real battleground, and pure automation is weak** → design for lapses and restarts, and keep a human link (doctor checkpoint, M5) → test A8. | E14, E15 |
| I-3 | General LLM diet advice is OK, but personalised plans show calorie errors and contraindicated foods → **ChatGPT is a real competitor for general advice; our edge must be safety rules + adaptation + sources** → rule layer is a must, not a nice-to-have. | E16 |
| I-4 | Journeys look shared across the 5 conditions; differences are in rule content and monitoring → one core may work (A4) → test with ≥3 conditions in interviews. | Inference from E2, E6, E7 |
| I-5 | Obesity apps already get reimbursed in Germany → a payer path exists, but only with medical-device evidence → for the capstone, stay "lifestyle support", and note the DiGA path as Later. | E9, E12 |

### 3. Contradictions we are keeping visible
- E15 (human support matters) **vs.** our automated concept: may push us toward M4.
- E3 (eating-disorder risk) **vs.** daily food check-ins (A7): check-in must avoid calorie and weight focus.
- E12 (DiGAs exist for obesity) **vs.** "nobody serves these users": we are not first for obesity; our differentiation is multi-condition + culture + explanation.

### 4. Alternatives considered
M0 current (doctor + generic apps + ChatGPT + DiGA) · **M2 static plan library (simpler, kept as comparison)** · M3 adaptive AI coach (selected) · M4 hybrid with dietitian (watch) · M5 doctor-checkpoint redesign (partly absorbed: reminder + visit summary) · M6 family plan (watch) · M7 grocery automation (rejected). See [opportunity-portfolio.md](opportunity-portfolio.md).

### 5. Risks that could invalidate the direction
A1 (wrong barrier) · A8 (automation can't sustain adherence) · A4 (journeys differ) · RAI-3 (ED harm) · RAI-7 (medical-device classification) · A5 (no payer).

## Stress test: critical review panel

AI-generated questions, answered **only** with evidence we have. Ranked by how much the answer could change the decision.

| Rank | Perspective | Hardest question | Our evidence-based answer |
|---|---|---|---|
| 1 | Skeptical user | "I know what to eat. I just don't have the energy. Why would a plan help?" | **Unknown.** Exactly A1. EX-1 decides. |
| 2 | Decision maker preferring current | "Why not prescribe zanadio/Oviva or send people to ChatGPT?" | DiGAs cover obesity only (E12); ChatGPT is weak on personalised safety (E16). Need user evidence that the multi-condition, cultural fit matters (A2). |
| 3 | Technical lead | "Can you maintain 5 condition rule sets + combinations safely?" | Not yet known. EX-3; drop conditions without clinician approval. |
| 4 | Privacy/legal reviewer | "Patient-specific recommendations from health data: isn't that a medical device?" | Possibly (E9). Capstone keeps a lifestyle-support purpose; specialist review before launch. |
| 5 | Affected non-user (family cook) | "Who cooks these meals?" | Unknown (A2, M6). Interview question. |
| 6 | Operator | "Who handles a user who reports chest pain or rapid weight loss?" | Rule-based safety stop routes to doctor/112. No human operator. Acceptable only because the app takes no clinical role. |
| 7 | Finance | "Who pays, and how much does a user cost per month?" | Unknown (A5). LLM cost estimate in Module 05. |

## Recommendation and change triggers

- **Prototype** the journey below as a research instrument.
- **Switch to "research first"** if, by the end of this week, we can't run ≥4 problem interviews.
- **Reframe** to M4 (human support) or M5 (doctor checkpoint) if interviews show motivation or accountability, not fit, is the main barrier. Reframe to PCOS-only (C3) if journeys differ by condition.
- **Stop** if the clinician judges safe condition-specific lifestyle advice can't be given without individual assessment.

---

# Prototype Brief

| Field | Content |
|---|---|
| **Target user** | Persona A (Overwhelmed Searcher), recently diagnosed. Demo profile: *fictional* "Aylin, 29, PCOS, Turkish home cooking, vegetarian on weekdays, €60/week food budget, 30 min cooking time". A second switchable profile, *fictional* "Markus, 47, prediabetes + MASLD, German cuisine", shows that the core works across conditions (A4). |
| **Task** | "You were just diagnosed. Set up MetaboFit, look at your first week, find out why one meal was suggested, swap a meal you don't like, then do a day-3 check-in and see what changes." |
| **Primary learning question** | **Do newly diagnosed people understand and trust their first adapted weekly plan enough to say they would follow it this week, and does the "why + source" explanation change that compared with the plain plan (M2)?** |
| **Core flow** | 1 Welcome + what MetaboFit is / is not → 2 Safety gate (pregnancy, under 18, ED screen, medication yes/no) → 3 Profile (condition(s), body, cuisine, diet, allergies, budget, time) → 4 Generating (loading) → 5 Weekly plan (meals + movement + shopping list) → 6 Meal detail with **"Why this?"** + guideline quote + link → 7 Swap meal → 8 Day-3 check-in (meals followed, energy, steps; **no weight or calorie entry required**) → 9 Adapted next days with "what changed and why" → 10 Reminder card "Next blood test (date you entered): prepare 3 questions for your doctor". |
| **Necessary states** | Loading/generating · Empty (no plan yet) · **Safety stop** (pregnancy / ED-screen positive / red-flag symptom → "please talk to your doctor", no plan) · **No source found** ("we couldn't find an official source, so this is a general suggestion") · **Blocked by safety rule** (e.g. recipe removed due to allergy) · Medication notice (levothyroxine timing → "confirm with your doctor/pharmacist") · Error (generation failed → retry, or show a basic M2 plan) · Success (plan accepted) · Comparison view (M2: same plan, no "why", no adaptation). |
| **Responsible-AI constraints** | Fictional data only · every AI-generated part labelled "Simulated AI" · no calorie numbers by default · neutral food language (no "good/bad" foods) · doctor stays the authority · no diagnosis, medication, or lab interpretation · persistent "not medical advice" footer + emergency 112 in the red-flag state. |
| **Explicit non-goals** | Food-photo recognition · real LLM/RAG integration (simulated with prepared content) · login/accounts · wearables/step sync · hypertension · grocery ordering · dietitian chat · payments · German/Turkish UI translation (English only for the test) · more than 2 demo profiles. |
| **What the prototype cannot prove** | Whether people follow the plan for weeks (A7 behaviour) · real AI quality and safety · willingness to pay · prevalence of any pattern. |

## Quality Gate
- [x] Conclusions trace to E-IDs or labelled inference
- [x] Contradictions visible (E15, E3, E12)
- [x] Compared with simpler alternative (M2 built into prototype)
- [x] One primary learning question
- [x] Stop/change triggers stated
