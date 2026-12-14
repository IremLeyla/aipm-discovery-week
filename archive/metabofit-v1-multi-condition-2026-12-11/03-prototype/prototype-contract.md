# Prototype Contract – MetaboFit (v1.0)

*Template: [prototype-contract.md](../../templates/prototype-contract.md) · Source brief: [discovery synthesis & prototype brief](../02-discovery/discovery-synthesis-and-prototype-brief.md) · Shared source of truth for all prototype work (lessons 01–04).*

**Artifact type: Prototype.** It tests understanding and trust, and it simulates all AI, data and integrations. It is **not** a proof of concept and **not** an MVP.
**Final scope owner:** [TEAM TO FILL – Prototype lead] · **Contract approved by team on:** [date]

## Learning Question

**We need to learn whether** newly diagnosed people (Persona A, the Overwhelmed Searcher) can understand and trust their first adapted weekly plan enough to say they would follow it this week, **and whether** the "Why this?" explanation with an official source changes that compared with the plain plan (M2).

**We will observe:**
- Can the participant restate *why* a meal fits their condition, in their own words? (comprehension of the explanation)
- Do they open "Why this?" unprompted? Do they click the source link?
- Can they swap a meal and complete the day-3 check-in without help? (task completion, hesitations)
- After the adaptation: can they say *what changed and why*?
- Plan with vs. without explanation: which they would follow this week, and their reason (stated preference)
- Reactions to safety states: do they feel the stop screen is helpful or patronising?
- Any mention of calories, weight, guilt or "good/bad food" (ED-sensitivity signal)

**The prototype cannot answer:** whether people follow the plan for weeks (A7 behaviour) · real AI quality, safety or cost · willingness to pay (A5) · how common any reaction is.

## User Journey

| Step | User intent | Interface or interaction | System response | Important state |
|---|---|---|---|---|
| 1 | Understand what this is | Welcome screen: what MetaboFit does and does **not** do | "Lifestyle support, not medical advice; your doctor stays in charge" | First use |
| 2 | Get started safely | Safety gate: pregnancy/breastfeeding, age, medication (yes/no + which), 5 screening questions on eating | Continue, **or** a safety stop with referral | **Safety stop** |
| 3 | Describe myself | Profile: condition(s), height/weight (optional), activity, injuries, cuisine, diet type, allergies, budget/week, cooking time | Validation of missing required fields | **Invalid input** |
| 4 | Wait for plan | — | "Building your week…" (simulated) | **Loading** |
| 5 | See my week | 7-day plan: meals + movement + shopping list tab | Plan shown; medication notice if relevant | Success; **medication notice** |
| 6 | Understand a choice | Tap meal → "Why this?" | Plain-language reason + paraphrased guideline + source link | **No source found** variant |
| 7 | Change something | "Swap meal" → 3 alternatives | Swap applied; allergen-blocked option shown greyed out with reason | **Blocked by safety rule** |
| 8 | Report my day | Day-3 check-in: meals followed (per meal), energy (1–5), steps, optional note; red-flag symptom question | Thank-you → adaptation | **Red-flag stop**; empty check-in |
| 9 | See what changed | "Your plan for the rest of the week" with a "What changed and why" card | Adapted days highlighted | Success |
| 10 | Prepare next check-up | Reminder card: "Blood test on [date you entered]" + 3 suggested questions for the doctor | — | Empty (no date entered) |
| — | Comparison (M2) | Same plan, **no** "Why this?", **no** adaptation (toggle only visible to the facilitator) | — | Comparison mode |
| — | Failure | Generation fails | "We couldn't build your plan. Retry, or use a basic plan for your condition" (M2) | **Recoverable failure** |

## Build Boundary

- **Required views:** Welcome · Safety gate · Profile · Loading · Week plan (+ shopping list tab) · Meal detail / Why this? · Swap sheet · Check-in · Adapted plan · Reminder card · Safety stop screen · Error screen. Plus a hidden facilitator panel: profile switch (Aylin/Markus), comparison mode, trigger failure.
- **MVP update (2026-12-11):** views added for the [MVP feature list](../05-roadmap/mvp-feature-list.md): edit profile + regenerate (F14), "Foods you never want to see" (F13), save/share sheet (F15), condition explainer (F16), Check-up tab with doctor questions + calendar file (F17). Bottom tab bar: Week · Shopping · Check-up · Profile. The **day-3 check-in + adaptation** (steps 8–9) is now a **research option**: off by default, turned on with the facilitator switch "Research: show check-in". UX was iterated with a simulated user ↔ designer loop: see [ux-iteration-log.md](ux-iteration-log.md) (synthetic, not evidence).
- **Realistic content or sample data:** Two **fictional** profiles and their full weeks (see [lovable-build-brief.md](lovable-build-brief.md#sample-content)). Real dish names, prices plausible for Germany, paraphrased guideline content with real links.
- **Loading, empty, error, uncertainty, success states:** As listed in the journey table.
- **Accessibility and responsive requirements:** Mobile-first (390 px) and usable at desktop width. WCAG AA contrast. All inputs have visible labels. Full keyboard navigation with visible focus. Touch targets ≥44 px. Never colour alone for meaning (safety-blocked = icon + text). Plain language (no medical jargon without explanation).
- **Simulated capabilities and how they are labelled:** Plan generation, adaptation, explanations and source retrieval are all pre-written. A small persistent "Prototype – AI responses are simulated" badge, and "Simulated" tag on the Why-this panel.
- **Explicit non-goals:** Food-photo check · real LLM/RAG · login/accounts/persistence · wearables · hypertension · groceries/payments · chat with dietitian · translations · calorie counters · weight graphs · dashboards, streaks, badges, social features.

## Reference Decisions

See [reference-decisions.md](reference-decisions.md).

## Review Record

| Review area | Finding | Evidence | Decision | Owner |
|---|---|---|---|---|
| Product | [after v1] |  |  |  |
| Usability |  |  |  |  |
| States and recovery |  |  |  |  |
| Responsible AI |  |  |  |  |
| Accessibility |  |  |  |  |

*Use the checklists in [prototype-review-and-handoff.md](prototype-review-and-handoff.md).*

## Research Handoff

- **Prototype link or location:** Built with Claude Code instead of Lovable: [app/index.html](app/index.html) (open in any browser; iPhone/Android frame toggle on desktop, full-screen on a phone). Private share link: https://claude.ai/artifact/L2cKTZc2frbHGYzwTFaLfS (owner shares it from claude.ai). Facilitator controls: sidebar on desktop, Shift+F or the ⋯ button to hide/show.
- **Supported task:** Steps 1–10 for profile Aylin. Markus profile is optional and used to probe the shared journey (A4).
- **Known limitations to disclose:** All AI is simulated; content is fictional and not medical advice; nothing is saved.
- **Deep links for facilitators (and screenshots):** add `#shot=<view>` to the file URL to jump to a prepared state, e.g. `#shot=plan`, `#shot=why`, `#shot=swap&dis=bulgur`, `#shot=checkup`, `#shot=stop&stop=flag`, `#shot=adapted`. Options: `&prof=markus`, `&dev=android`, `&checkin=1`. Local file only: the hosted claude.ai version opens at the welcome screen.
- **Hosted (claude.ai) version limits:** printing is hidden, and "Share" copies text instead of opening the phone's share menu. Downloads (week, calendar file) ask the viewer to confirm.
- **Questions for the research guide:** see [prototype-review-and-handoff.md](prototype-review-and-handoff.md#research-handoff) (→ Module 04).
