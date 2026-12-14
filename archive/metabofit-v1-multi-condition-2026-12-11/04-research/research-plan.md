# Real-User Research Plan – MetaboFit

*Lesson: [03-plan-real-user-research](../../04-ai-user-research/03-plan-real-user-research.md) · Template: [research-plan.md](../../templates/research-plan.md)*

## Decision and Research Questions

- **Product decision:** Continue with M3 (adaptive coach with explanations) into the MVP, fall back to M2 (static plan library), or reframe to M4 (human support) / M5 (doctor checkpoint) / C3 (PCOS-only).
- **Primary research question:** After diagnosis, why do people stop the lifestyle change? And can a newly diagnosed person understand and trust an adapted, explained weekly plan?
- **Assumptions being tested:** A1 (barrier = fit), A4 (shared journey), A7 (check-in), A8 (no human needed), A3 (explanations build trust), A2 (home cuisine).
- **Evidence that could change the direction:** see thresholds in the [analysis plan](#analysis-plan).
- **Needs another method or a specialist (not interviews):** medical correctness of rules → clinician (EX-3); prevalence → survey/literature; willingness to pay → desk research/later pricing test; MDR/GDPR → specialist.

## Research modes

| Question | Method | Sessions |
|---|---|---|
| How do people handle the weeks after diagnosis? | Recent-behaviour interview (guide part 1) | 6–8 |
| Can they use and understand the prototype? Does the explanation matter? | Moderated task test (guide part 2–3), within-subject comparison | Same 6–8 |
| Are the rules safe and is the journey medically sensible? | Structured expert review (below) | 1 clinician/dietitian |

## Participant Profile

| Inclusion criteria | Exclusion criteria | Why it matters | Recruitment limitation |
|---|---|---|---|
| Adult (18+) diagnosed with PCOS, hypothyroidism, MASLD, T2D/prediabetes or obesity in the **last 24 months** (≤12 preferred) | Currently pregnant | Recent memory of the post-diagnosis weeks | Our network: may skew young, female, educated, Turkish/Indian/German backgrounds |
| Was told to change diet and/or exercise | Current eating disorder (we won't screen formally; anyone who discloses is thanked, not probed) | That's the job we design for | Hard to reach people with **low digital literacy** or no German/English |
| Cooks at home at least sometimes | Team members themselves | Plan is cooking-based | |
| **Target mix:** ≥3 different conditions; ≥2 PCOS; ≥2 with 2+ conditions; ≥2 home cuisines | Health-care professionals as users (they go to the expert review instead) | Tests A4 and A2 | Friends/family may be polite → note it as a bias |

**Sample gap record (fill after recruitment):** desired vs. actual mix: [TEAM TO FILL].
**Dependent relationships:** If a participant is a close friend, family member or colleague, say explicitly that saying no is fine, and note the relationship as `rel=close` in the capture sheet (bias flag).

## Research guide
→ [interview-guide.md](interview-guide.md) (v2). Neutral task scenario → [research handoff](../03-prototype/prototype-review-and-handoff.md#5-research-handoff).

## Consent approach

Health information is **special-category data** (GDPR Art. 9), so we collect as little as possible.

**Consent sheet (read and agree before starting):**
- *Purpose:* a student project (neuefische AI PM bootcamp) exploring support after a diagnosis; your answers help us decide what to build.
- *What we record:* written notes only (default). Audio only if you agree separately, used only to correct notes and deleted within 7 days.
- *What we don't need:* your name in notes, lab values, medication names, doctor's name. Skip anything.
- *Who sees it:* only our team. Notes use a code (P1, P2…). The code ↔ name list is kept by one person, offline, and deleted at the end of the project.
- *AI tools:* only anonymised excerpts (no names, ages rounded, no places) may be pasted into AI tools for clustering.
- *Retention:* notes deleted by [TEAM TO SET, e.g. end of capstone + 1 month].
- *Voluntary:* you can stop at any time, without giving a reason, and ask for your notes to be deleted until [date].
- *Not medical advice:* nothing we show is medical advice; the app is fictional.
- *Support:* if anything brings up difficult feelings about food or your body, help is available: [TEAM to add a verified German support contact, e.g. BZgA eating-disorder information].

Agreement recorded as: "P# agreed verbally on [date], recording: yes/no".

## Evidence capture template

One row per observation or quote. Do **not** split one statement into several rows.

| Record ID | Participant code | Context (condition / cuisine / rel flag) | Observation or direct quote | Interpretation (separate!) | Task outcome | Severity | Assumption touched | Follow-up |
|---|---|---|---|---|---|---|---|---|
| R1 | P1 | PCOS / Turkish / rel=close |  |  | completed / with help / failed | 1–3 | A1… |  |

*Severity:* 1 = cosmetic, 2 = slows or confuses, 3 = blocks the task or creates a safety/trust problem.

**Task metrics per participant (prototype part):**

| P# | Opened "Why this?" unprompted | Clicked source | Restated reason correctly | Swap unaided | Check-in unaided | Could say what changed | Preferred version (M3/M2/neither) + reason |
|---|---|---|---|---|---|---|---|
| P1 |  |  |  |  |  |  |  |

## Expert review protocol (clinician/dietitian, 60 min): EX-3

1. Walk through the journey + prototype (10 min).
2. **Rule matrix review:** for each condition: what must the plan always do, never do, and when must it stop and refer? (25 min)
3. Calorie/energy floor and rapid-weight-loss threshold: acceptable values, or "don't use numbers at all"? (5 min)
4. Eating-disorder screening: which instrument (e.g. SCOFF or another), cut-off, wording, referral text? (5 min)
5. Red-flag list per condition (e.g. hypoglycaemia signs with certain diabetes medication). (5 min)
6. Medication notices: which interactions belong in v1 (levothyroxine, metformin…)? (5 min)
7. "Would you recommend this to a newly diagnosed patient? What would stop you?" (5 min)
Record as `X1, X2…` (expert records) with the same template.

## Analysis plan

1. **Same day:** the note-taker cleans the notes; the interpretation column is filled separately by the moderator.
2. **After ≥4 sessions:** cluster the anonymised records manually on a board (affinity). Optionally use the AI with the [research-assistant instructions](research-assistant-instructions.md); compare its output with ours and log merged/split/rejected clusters.
3. Fill the [pattern table](pattern-table-and-hypotheses.md) with record IDs and contradictions.
4. **Decision thresholds** (set before collecting results):
   - **A1:** if fewer than half of participants describe *not knowing what fits them* among the reasons they stopped → reframe toward M4/M5 (if accountability/time dominate).
   - **A4:** if the journey stages (map stages 1–7) differ substantially for ≥2 conditions → PCOS-only (C3).
   - **A3:** if most participants can restate a reason **and** prefer M3, or name the explanation as their reason → keep RAG explanations; if the explanation is ignored by most → M2 + reasons only on demand.
   - **A7:** if most past trackers stopped within 2 weeks → make the check-in optional/weekly, not daily.
   - **Safety:** any severity-3 safety/trust issue → fix before MVP, regardless of frequency.
5. No percentages in the readout. Write "4 of 7 participants" with the limitation stated.
