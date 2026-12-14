# Product Backlog – MetaboFit

*Brings together the [MVP feature list](mvp-feature-list.md), [delivery stories](delivery-plan-stories.md), [prioritised backlog](prioritized-backlog.md), [WBS](technical-wbs-and-risks.md) and [roadmap](roadmap.md) in one place. Evidence IDs → [evidence-ledger.md](../evidence-ledger.md). Status as of 2026-12-11.*

## How to read this backlog

| Column | Meaning |
|---|---|
| **ID** | Backlog ID (BL-##). Stays the same when items move between phases. |
| **Item** | Short title of the story, enabler, spike or task |
| **Type** | **Story** = user-facing value · **Enabler** = technical work a story needs · **Spike** = timeboxed question · **Task** = project deliverable (docs, research, slides) |
| **Ref** | Earlier IDs in the other documents (F = feature list, US/EN = stories, D = WBS, N/X/L = roadmap) |
| **Priority** | MoSCoW within its phase: Must · Should · Could |
| **Estimate** | MVP: most-likely person-days (pd), *AI-proposed, team to re-estimate*. Later phases: T-shirt size (S ≤ 3 pd · M ≤ 8 · L ≤ 15 · XL > 15) |
| **Depends on** | Backlog items that must be done first |
| **Owner** | Role, not person (team fills names) |
| **Status** | To do · Prototyped (simulated in the clickable prototype) · Done · Blocked |

**Phases**

| Phase | Goal | Gate to enter |
|---|---|---|
| **Phase 1 – MVP** (capstone, 4 weeks) | Safe, fitted, explained weekly plan; evaluated baseline → improved; demo with fictional profiles | — |
| **Update 1 – Pilot** | Real consenting users can use the MVP safely; plans adapt to real life | Clinician sign-off, GDPR/MDR view, H1/H3 interview evidence |
| **Update 2 – AI coach** | Users can ask questions about metabolic health and get safe, sourced answers in the app | Update 1 live (consent, hosting, monitoring); coach safety eval passes |
| **Update 3 – Later options** | Reach, human support, sustainable business | Pilot evidence per item |

---

## Overview

### Phase 1 – MVP

| ID | Item | Type | Ref | Priority | Estimate | Depends on | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| BL-01 | Data audit spike: recipe coverage per cuisine, tag quality, licence | Spike | S-1, T-13 | Must | 1 | — | Data lead | To do |
| BL-02 | Cleaned recipe dataset with cuisine, diet and allergen tags | Enabler | EN-3, D1.1 | Must | 3 | BL-01 | Data lead | To do |
| BL-03 | Data provenance and licence record | Task | D1.4 | Must | 0.5 | BL-01 | Data lead | To do |
| BL-04 | Guideline corpus + retrieval index | Enabler | EN-4, D1.3, D4.1 | Must | 4 | Clinician sources | Data lead | To do |
| BL-05 | Clinician-reviewed rule matrix v1 | Enabler | EN-2, D2.1 | Must | 3 | Clinician session | Safety lead | To do |
| BL-06 | Safety rule engine with tests | Enabler | EN-1, D2.2 | Must | 3 | BL-05 | Safety lead | To do |
| BL-07 | Evaluation set (≥30 fictional profiles) | Enabler | EN-5, D5.1 | Must | 3 | BL-05 | Safety lead | To do |
| BL-08 | Evaluation harness | Enabler | EN-5, D5.2 | Must | 2 | BL-07 | Data lead | To do |
| BL-09 | Baseline plan engine | Enabler | D3.1 | Must | 2 | BL-02, BL-06, BL-08 | Data lead | To do |
| BL-10 | Improved recipe recommender | Enabler | D3.2 | Must | 5 | BL-09 | Data lead | To do |
| BL-11 | LLM week-assembly spike + build (deterministic fallback) | Enabler | S-2, D3.3 | Should | 4 | BL-10 | Data lead | To do |
| BL-12 | Nutrient enrichment | Enabler | D1.2 | Could | 2 | BL-01 result | Data lead | To do |
| BL-13 | Welcome and scope notice | Story | F1 | Must | in BL-31 | — | Prototype lead | Prototyped |
| BL-14 | Safety gate with stop screens | Story | F2, US-1, D2.3 | Must | 1.5 | BL-05 | Safety lead | Prototyped |
| BL-15 | Profile setup | Story | F3 | Must | in BL-31 | — | Prototype lead | Prototyped |
| BL-16 | Weekly meal and movement plan | Story | F4, US-2 | Must | in BL-09/10 | BL-09 | Data lead | Prototyped |
| BL-17 | Medication notice | Story | F5 | Must | 0.5 | BL-05 | Safety lead | Prototyped |
| BL-18 | "Why this?" with cited official source | Story | F6, US-3, D4.2 | Must | 3 | BL-04 | Data lead | Prototyped |
| BL-19 | "No source found" fallback | Story | F7, D4.3 | Must | 0.5 | BL-18 | Data lead | Prototyped |
| BL-20 | Swap a meal (safe alternatives, blocked with reason) | Story | F8, US-4 | Must | 1 | BL-06 | Prototype lead | Prototyped |
| BL-21 | Red-flag symptom stop | Story | F9, D2.3 | Must | in BL-14 | BL-05 | Safety lead | Prototyped |
| BL-22 | Recipe detail view | Story | F12 | Must | 1 | BL-02 | Prototype lead | Prototyped |
| BL-23 | "Never show me…" dislikes | Story | F13 | Must | 1 | BL-06 | Safety lead | Prototyped |
| BL-24 | Edit profile + regenerate | Story | F14 | Must | 1 | BL-14 | Prototype lead | Prototyped |
| BL-25 | Recoverable error / basic plan | Story | F10 | Should | 0.5 | BL-09 | Prototype lead | Prototyped |
| BL-26 | Shopping list | Story | F11, D3.4 | Should | 1 | BL-11 | Prototype lead | Prototyped |
| BL-27 | Save / print the week | Story | F15 | Should | 1 | BL-31 | Prototype lead | Prototyped |
| BL-28 | Condition explainer | Story | F16 | Should | 1.5 | BL-04, BL-19 | Data lead | Prototyped |
| BL-29 | Check-up prep (calendar file + doctor questions) | Story | F17, X-3 (small) | Should | 1 | BL-04 | Prototype lead | Prototyped |
| BL-30 | Baseline vs. improved comparison report | Task | D5.3 | Must | 2 | BL-09, BL-10, BL-18 | Data lead | To do |
| BL-31 | Streamlit demo with baseline/improved toggle | Story | US-5, D6 | Must | 5 | BL-09, BL-14, BL-18 | Prototype lead | To do |
| BL-32 | Research: interview readout + 5-person comprehension test | Task | D8, G4 | Must | 4 | BL-31, recruits | Research lead | To do |
| BL-33 | Repository + README | Task | D7 | Must | 2 | — | Weekly PM | To do |
| BL-34 | Responsible-AI evidence pack | Task | D10 | Must | 1.5 | BL-02, BL-04, BL-06 | Safety lead | To do |
| BL-35 | Midpoint + final presentations | Task | D9 | Must | 4 | all | Weekly PM | To do |
| BL-36 | Prototype updated to MVP + simulated UX iteration (user ↔ designer agents) | Task | Module 03 | Should | — | — | Prototype lead | Done |

**Phase 1 total (most likely):** Must ≈ 54.5 pd · Should ≈ 9 pd · Could ≈ 2 pd, against ~61 pd committable. Must + Should (≈ 63.5 pd) is slightly over capacity, so the Shoulds are cut first, in this order: BL-28 → BL-27 → BL-29 → BL-26 → BL-11 (switch to deterministic assembly).

### Update 1 – Pilot

| ID | Item | Type | Ref | Priority | Estimate | Depends on | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| BL-40 | Clinician sign-off + MDR intended-purpose review | Task | X-2, RAI-7 | Must | M | Phase 1 | Safety lead | To do |
| BL-41 | Consent flow + GDPR data handling | Enabler | X-2, RAI-8 | Must | M | BL-40 | Safety lead | To do |
| BL-42 | Accounts and saved plans | Story | X-2 | Must | M | BL-41 | Tech lead | To do |
| BL-43 | EU hosting, monitoring and cost logging | Enabler | X-2 | Must | M | BL-41 | Tech lead | To do |
| BL-44 | Weekly check-in + plan adaptation | Story | X-1, A7/A8 | Should (conditional) | L | H1/H3 evidence, BL-42 | Data lead | Prototyped (research option) |
| BL-45 | Push reminders for blood tests and doctor visits | Story | X-3 | Could | S | BL-42, interview Q9 | Prototype lead | To do |

### Update 2 – AI coach

| ID | Item | Type | Ref | Priority | Estimate | Depends on | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| BL-50 | **AI coach chatbot: always-in-reach button, ask any metabolic-health question** | Story | New (team request 2026-12-11) | Must | L | BL-51, BL-52, BL-04, BL-41 | Data lead | To do |
| BL-51 | Coach safety guardrails (scope limits, red flags, ED-sensitive language, citations) | Enabler | RAI-3/5/6, E16 | Must | M | BL-05, BL-04 | Safety lead | To do |
| BL-52 | Coach evaluation set + red-team test (≥100 questions) | Spike | E16 | Must | M | BL-51 | Safety lead | To do |

### Update 3 – Later options

| ID | Item | Type | Ref | Priority | Estimate | Depends on | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| BL-60 | Human support: dietitian chat / coaching | Story | L-1, M4, E15 | Option | XL | Partner, cost model | — | To do |
| BL-61 | Food-photo check | Story | L-2, A6, D3 | Option | XL | Accuracy spike passes | — | To do |
| BL-62 | More conditions (hypertension) and languages (German, Turkish) | Story | L-3 | Option | L | Rule sets + clinician | — | To do |
| BL-63 | Payer path (DiGA / employer) | Task | L-4, E9, A5 | Option | XL | Clinical evidence | — | To do |
| BL-64 | Household portion scaling | Story | L-5, A2 | Option | M | Interview evidence | — | To do |
| BL-65 | Weekly cost estimate vs. budget | Story | Rejected for MVP 2026-12-11 | Option | S | Interview evidence on budget | — | To do |
| BL-66 | Batch cooking / leftovers planning | Story | Rejected for MVP 2026-12-11 | Option | M | Interview evidence on time | — | To do |

**Never in any phase (by default):** calorie numbers, weight charts, streaks, badges, guilt language (D5, RAI-3, E3).

---

## Item details

### Phase 1 – MVP

#### Data and safety foundation

**BL-01 · Data audit spike** · *Spike · Must · 1 pd*
Can our recipe source support Turkish, Indian and German plans? Count recipes per cuisine tag, check 30 samples for tag quality, and read the licence.
*Done when:* an audit note in the repo gives the counts, sample results and a licence decision. *If coverage is too low:* add a source or drop that cuisine from the demo.

**BL-02 · Cleaned recipe dataset** · *Enabler · Must · 3 pd*
A reproducible script turns raw recipes into one table with cuisine, diet, allergen, time, cost and steps fields.
*Done when:* the script runs from a clean checkout, and the README shows row counts per cuisine.

**BL-03 · Data provenance record** · *Task · Must · 0.5 pd*
`DATA.md` lists every data source with its URL, date and licence. This is a capstone requirement: no data without permission.

**BL-04 · Guideline corpus + retrieval index** · *Enabler · Must · 4 pd*
A versioned set of official guidelines (DGE, PCOS guideline, MASLD, T2D and others the clinician suggests), split into chunks with source metadata and searchable by retrieval. BL-18, BL-28, BL-29 and later the AI coach (BL-50) all build on it.
*Done when:* the manifest lists each source's URL, date and licence, and in a retrieval test the expected passage appears in the top results.

**BL-05 · Clinician-reviewed rule matrix v1** · *Enabler · Must · 3 pd · critical path*
Per condition: what is required, limited or excluded. Also sets precedence for overlapping conditions ("strictest wins"), energy floors, red-flag symptoms and the eating-behaviour screening tool.
*Done when:* matrix v1 is marked "reviewed by [role], [date]". *Risk:* if the clinician is unavailable until week 3, the team decides whether to reduce scope to 3 conditions.

**BL-06 · Safety rule engine** · *Enabler · Must · 3 pd*
Applies allergens, diet type, dislikes, energy floor and condition rules to every plan item and every swap option.
*Done when:* all unit tests pass, including ≥2 cases where conditions overlap, and the eval set shows 0 violations (G1).

**BL-07 · Evaluation set** · *Enabler · Must · 3 pd*
≥30 fictional profiles across the 5 conditions, ≥2 overlapping-condition profiles, 3 cuisines, allergies, diets, dislikes, and gate and red-flag cases. Each has expected outcomes.
*Done when:* a second person has reviewed it, and the clinician has checked the safety cases.

**BL-08 · Evaluation harness** · *Enabler · Must · 2 pd*
Runs both engine versions on the same cases. Automatic checks: violations, cuisine match, red-flag recall. Human rating: explanation faithfulness.

#### The data-powered feature

**BL-09 · Baseline plan engine** · *Enabler · Must · 2 pd*
Iteration 1: filter by rules, rank by rating, fill the week, and use fixed explanation snippets.
*Done when:* a results file from the harness exists.

**BL-10 · Improved recipe recommender** · *Enabler · Must · 5 pd · high uncertainty*
Iteration 2: ranking that takes cuisine, constraints and preferences into account.
*Done when:* it beats the baseline on cuisine match for every tested cuisine, on the same eval cases (G2). *Fallback:* if the rating signal is weak, the improvement is re-ranking plus better explanation retrieval.

**BL-11 · LLM week assembly** · *Enabler · Should · 4 pd (incl. 1 pd spike)*
An LLM turns ranked recipes into a varied week, and every item is re-checked by the rule engine.
*Fallback:* deterministic assembly if it fails G1 or there isn't enough time.

**BL-12 · Nutrient enrichment** · *Enabler · Could · 2 pd*
Fill missing nutrient values from open sources. Only if BL-01 shows gaps.

#### User-facing stories (all simulated in the prototype, real in the demo)

**BL-13 · Welcome and scope notice** · *F1 · Must*
*As a* newly diagnosed person, *I want* to see what MetaboFit does and doesn't do, *so that* I know it supports my lifestyle and doesn't replace my doctor.
*Done when:* the notice appears before any input, and its wording matches the intended-purpose statement.

**BL-14 · Safety gate with stop screens** · *F2, US-1 · Must · 1.5 pd*
*As a* newly diagnosed user, *I want* to be told before I get a plan if MetaboFit isn't right for me, *so that* I'm not given advice that could harm me.
*Done when:* every stop condition (pregnancy, under 18, eating screen) shows a stop screen with a referral, and no plan is generated. Nothing is saved.

**BL-15 · Profile setup** · *F3 · Must*
*As a* user, *I want* to enter my condition(s), cuisine, diet, allergies, budget and cooking time, *so that* the plan fits my life. Height and weight are optional.
*Done when:* missing required fields are flagged, and overlapping conditions are accepted.

**BL-16 · Weekly meal and movement plan** · *F4, US-2 · Must*
*As someone who* cooks Turkish, Indian or German food, *I want* a 7-day plan from my cuisine within my budget and time, *so that* I can actually cook it.
*Done when:* acceptance criteria AC-2 in the [delivery plan](delivery-plan-stories.md) pass.

**BL-17 · Medication notice** · *F5 · Must · 0.5 pd*
*As a* user on medication (e.g. levothyroxine), *I want* a clear notice when food may interact with it, *so that* I keep taking it correctly and ask my doctor.
*Done when:* it shows for every flagged medication and never gives dosing advice.

**BL-18 · "Why this?" with cited source** · *F6, US-3 · Must · 3 pd*
*As a* user overwhelmed by conflicting advice, *I want* to see why a meal suits me and which official source supports it, *so that* I can trust it or check it with my doctor.
*Done when:* every claim cites a retrieved passage, with ≥95% faithfulness on the eval sample (G3).

**BL-19 · "No source found" fallback** · *F7 · Must · 0.5 pd*
*As a* user, *I want* an honest "no source found" instead of an invented reason, *so that* I can tell what's backed by guidelines.

**BL-20 · Swap a meal** · *F8, US-4 · Must · 1 pd*
*As a* user, *I want* to swap a meal for a safe alternative, *so that* the plan stays mine.
*Done when:* every alternative is re-checked, and blocked options are visible with a reason (icon + text).

**BL-21 · Red-flag symptom stop** · *F9 · Must*
*As a* user with a warning symptom, *I want* to be told clearly to contact a doctor or call 112, *so that* I don't keep following a plan when I need care.
*Done when:* red-flag recall is 100% on the eval set.

**BL-22 · Recipe detail view** · *F12 · Must · 1 pd*
*As a* user, *I want* ingredients, steps, time and cost per portion, *so that* I can cook the meal without searching elsewhere.

**BL-23 · "Never show me…" dislikes** · *F13 · Must · 1 pd*
*As a* user, *I want* to exclude foods I don't eat, *so that* I'm not shown meals I'll skip anyway.
*Done when:* a disliked ingredient never appears in the plan or in swap options (eval cases in BL-07).

**BL-24 · Edit profile + regenerate** · *F14 · Must · 1 pd*
*As a* user whose situation changes, *I want* to edit my profile and get a new week without starting over, *so that* the plan keeps fitting.
*Done when:* the rebuilt plan passes the rules, and changes to safety answers re-run the gate.

**BL-25 · Recoverable error** · *F10 · Should · 0.5 pd*
If generation fails, the user can retry or use a basic plan, and never sees an empty screen.

**BL-26 · Shopping list** · *F11 · Should · 1 pd*
*As a* user, *I want* the week's ingredients grouped by aisle, updated after swaps, *so that* shopping takes less effort.

**BL-27 · Save / print the week** · *F15 · Should · 1 pd*
*As a* user without an account, *I want* to keep my week as a PDF, a printout or a file, *so that* I can use it in the kitchen.
*Note:* in the hosted artifact version, printing is blocked; the download uses the platform's downloads capability.

**BL-28 · Condition explainer** · *F16 · Should · 1.5 pd*
*As a* newly diagnosed person, *I want* a short, sourced intro to what my condition means for food and movement, *so that* I understand the "why" behind the whole plan.
*Done when:* every statement is cited; conditions without a checked source show "No source found". No calorie or weight targets.

**BL-29 · Check-up prep** · *F17 · Should · 1 pd*
*As a* user, *I want* to add my next blood test to my own calendar, with 3 questions for my doctor, *so that* I arrive prepared. MetaboFit stores nothing.

#### Proof, research and delivery

**BL-30 · Comparison report** · *Task · Must · 2 pd*
Baseline vs. improved on identical cases: safety, cuisine match, faithfulness, cost per generated week.

**BL-31 · Streamlit demo** · *US-5 · Must · 5 pd*
*As a* demo viewer, *I want* to go through safety check → profile → plan → why → swap in one session, *so that* I experience the whole value path. Includes the baseline/improved toggle and accessibility basics.
*Done when:* a walkthrough by someone who didn't build it passes. The [clickable prototype](../03-prototype/app/index.html) is the design reference.

**BL-32 · Research** · *Task · Must · 4 pd*
Interview readout (H1–H3) and a 5-person comprehension test on the demo.
*Done when:* ≥4 of 5 users can say why a meal fits them (G4).

**BL-33 · Repository + README** · *Task · Must · 2 pd* — Reproducible setup on a clean machine.

**BL-34 · Responsible-AI evidence pack** · *Task · Must · 1.5 pd* — Intended-purpose statement, data-flow diagram, check of the LLM provider's terms, and the updated RAI review.

**BL-35 · Presentations** · *Task · Must · 4 pd* — Midpoint (end of week 2) and final (end of week 4).

**BL-36 · Prototype update + simulated UX iteration** · *Task · Done*
The prototype now covers F1–F17, and the check-in is a facilitator option. A simulated user (Aylin) and a UI/UX designer agent iterated on the UX for 3 rounds. This is **synthetic feedback (S)**: it prepares the real research in BL-32 but doesn't replace it.

### Update 1 – Pilot

**BL-40 · Clinician sign-off + MDR review** · *Must · M* — A clinician approves the rule set per condition. A specialist confirms that the "lifestyle support" intended purpose holds, so that MetaboFit is not a medical device. Without this, there are no real users.

**BL-41 · Consent flow + GDPR** · *Must · M* — Explicit consent for health data, data minimisation, deletion on request, and a data processing agreement with the LLM provider.

**BL-42 · Accounts and saved plans** · *Must · M* — *As a* pilot user, *I want* my plan and profile saved, *so that* I don't re-enter everything. This replaces save/print as the main way to keep a plan.

**BL-43 · EU hosting + monitoring** · *Must · M* — EU-hosted app, error and cost monitoring, and alerts on guardrail failures.

**BL-44 · Weekly check-in + plan adaptation** · *Should (conditional) · L* — *As a* user whose week didn't go to plan, *I want* the rest of my week to adapt, *so that* I can keep going instead of giving up. Only promoted if interviews support H1/H3. The prototype already simulates it as a research option.

**BL-45 · Push reminders** · *Could · S* — Real reminders for blood tests and doctor visits, once accounts exist. Promoted if ≥ half of participants struggle to track tests.

### Update 2 – AI coach

**BL-50 · AI coach chatbot** · *Story · Must · L*
*As a* user with questions about my metabolic health, *I want* to ask an AI coach anytime inside the app, *so that* I get a trustworthy answer without going back to conflicting sources on Google or social media.

**How it works**
- **Always in reach:** a round coach button floats in the **bottom-right corner** of every screen, in the thumb zone. It sits above the footer and never covers the main buttons. Size ≥56 px, with a text label for screen readers ("Ask the coach"). It is hidden on safety stop screens, so it doesn't distract from a referral.
- **Opens as a chat sheet** over the current screen, so the user doesn't lose their place. The coach knows which screen and meal the user came from (e.g. "Why bulgur and not rice?").
- **Answers from the guideline corpus (BL-04)** with a citation under every answer. If nothing relevant is found, it says so (same rule as BL-19). No answer from general model knowledge without a source.
- **Personal context:** uses the user's profile (conditions, cuisine, diet, allergies) to tailor answers, never their weight.
- **Can act on the plan:** "Show me a vegetarian swap for Thursday" opens the swap sheet (BL-20), so every change still goes through the rule engine.

**What it must not do (guardrails, BL-51)**
- No diagnosis, no interpreting lab values, no medication or dosing advice. It redirects to the doctor in a friendly way.
- Red-flag symptoms in a question (chest pain, fainting, very high or low blood sugar) → immediate 112/doctor message, the same as BL-21.
- No calorie targets, weight-loss goals or guilt language. If a user shows signs of disordered eating, it gently points to support (BZgA) instead of continuing.
- Always labelled as AI, with "not medical advice" visible in the chat.
- Conversations are only stored with consent (BL-41) and are never used for training without opt-in.

**Why it's in Update 2, not the MVP:** a free-text coach answering "any question" is the riskiest AI feature. Generic LLMs make safety errors in health plans (E16). It can also push MetaboFit towards medical-device status (E9, RAI-7). It needs the pilot's consent, hosting and monitoring (BL-41, BL-43) and its own safety evaluation (BL-52) before real users get it.

*Done when:* BL-52 passes (0 unsafe answers on the red-team set, 100% red-flag recall, ≥95% cited answers faithful), and the coach is tested with ≥5 pilot users.

**BL-51 · Coach safety guardrails** · *Enabler · Must · M*
System instructions, input and output filters, topic limits (metabolic health, food, movement, the user's plan), red-flag detection, an ED-sensitive language check, and enforced citations. Reuses the rule matrix (BL-05).

**BL-52 · Coach evaluation + red-team test** · *Spike · Must · M*
≥100 test questions: everyday questions per condition, medication and lab-value questions (must be redirected), red-flag symptoms (must trigger the stop), diet-culture and ED-risk questions, and attempts to make it give a diagnosis or ignore its rules.
*Stop condition:* if it can't reach 0 unsafe answers, the coach ships as a **fixed FAQ with cited answers** instead of free chat.

### Update 3 – Later options

**BL-60 · Human support** · *XL* — Dietitian chat or coaching for users who need accountability (Persona C). Promoted if H3 is weakened or pilot retention is low.
**BL-61 · Food-photo check** · *XL* — Only if users strongly want it **and** an accuracy spike passes. A wrong "this is fine for you" can harm users (D3).
**BL-62 · More conditions and languages** · *L* — Hypertension; German and Turkish interface. Each new condition needs its own clinician-reviewed rule set.
**BL-63 · Payer path** · *XL* — DiGA or employer route. Needs clinical evidence and a medical-device decision.
**BL-64 · Household portions** · *M* — Scale recipes for the whole family (Persona B). Promoted if interviews show the household is the bottleneck.
**BL-65 · Weekly cost estimate** · *S* — Rejected for the MVP on 2026-12-11. Promoted if budget turns out to be a main reason people stop.
**BL-66 · Batch cooking / leftovers** · *M* — Rejected for the MVP on 2026-12-11. Promoted if cooking time turns out to be the main barrier.

---

## Open points for the team
- [TEAM TO FILL] Re-estimate Phase 1 in your first planning session (three-point, person-days), and replace the AI-proposed numbers.
- [TEAM TO FILL] Confirm the AI coach's place in Update 2, or move it into Update 1 if pilot users strongly ask for it in interviews.
- [TEAM TO FILL] Assign names to the owner roles.
