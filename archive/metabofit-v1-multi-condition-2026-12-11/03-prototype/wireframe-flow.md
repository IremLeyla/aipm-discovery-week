# Annotated Wireframe Flow and State Model – MetaboFit

*Lesson: [03-wireframe-to-prototype](../../03-ai-rapid-prototyping/03-wireframe-to-prototype.md) · Draw these frames in Figma or on paper. Export as PNG named `F01-welcome.png`, `F02-safety.png`, … in this order and attach them to Lovable along with the [build brief](lovable-build-brief.md).*

## State model

```mermaid
flowchart TD
    W[F01 Welcome] --> S[F02 Safety questions]
    S -->|pregnant / under 18 / screening ≥2 yes| STOP[F11 Safety stop]
    S -->|clear| P[F03 Profile]
    P -->|missing required field| PE[Inline validation error]
    PE --> P
    P -->|valid| L[F04 Loading: building your week]
    L -->|success| WK[F05 Week plan]
    L -->|failure| ER[F12 Error]
    ER -->|try again| L
    ER -->|use basic plan| WKB[F05b Basic plan, no explanations - M2]
    WK -->|medication = levothyroxine| MED[Medication notice on plan]
    WK --> MD[F06 Meal detail + Why this?]
    MD -->|source found| WHY[Explanation + source]
    MD -->|no source| NOS[No source found variant]
    MD --> SW[F07 Swap sheet]
    SW -->|allergen option| BLK[Blocked option with reason]
    SW -->|choose| WK
    WK --> CI[F08 Day-3 check-in]
    CI -->|red-flag = yes| STOP
    CI -->|nothing entered| CIE[Hint: fill at least one meal]
    CIE --> CI
    CI -->|submitted| AD[F09 Adapted plan + What changed and why]
    AD --> RM[F10 Reminder card]
    RM -->|no date| RME[Empty: add your test date]
```

## Frames and annotations

| Frame | Data shown (source) | Interactive elements | Validation / error | System status / uncertainty | Simulated? | Next state |
|---|---|---|---|---|---|---|
| **F01 Welcome** | Purpose; does / does not list (static) | "Start setup" | — | "Prototype – AI simulated" badge | Badge only | F02 |
| **F02 Safety** | Questions (static; screening items are placeholders until the clinician picks them) | Yes/no toggles; medication text | All must be answered | — | Screening logic: rule (≥2 yes) | F03 or F11 |
| **F03 Profile** | User input | Chips, number fields, selects | Required: condition, cuisine, diet, budget, cooking time; inline error text under the field | "Height/weight optional" label | — | F04 |
| **F04 Loading** | — | — | — | "Building your week… checking allergies… adding sources" (3 lines, ~2 s) | **Yes** | F05 / F12 |
| **F05 Week plan** | Pre-written plan for the profile | Day tabs; meal rows; "Shopping list" tab; "Day 3 check-in" button on Wed | — | Medication notice (if any); reminder card at bottom | **Yes** | F06, F08 |
| **F06 Meal detail** | Recipe, time, cost; "Why this?" panel (paraphrased guideline + link) | Open source link; "Swap meal" | — | "Simulated explanation" tag; "No source found" variant | **Yes** | F07 / back |
| **F07 Swap sheet** | 3 alternatives | Select one; blocked option disabled | — | Lock icon + "contains nuts (your allergy)" | **Yes** | F05 (updated) |
| **F08 Check-in** | Today's meals | Followed / Partly / Skipped per meal; energy 1–5; steps; obstacles chips; red-flag yes/no | At least one meal status required | — | — | F09 or F11 |
| **F09 Adapted plan** | Thu–Sun with "Changed" markers; "What changed and why" card | "Why?" per change | — | Highlight changed items with icon + label | **Yes** | F10 |
| **F10 Reminder** | User-entered date + 3 questions to ask the doctor | Date input; "Add to calendar" (does nothing, labelled "not in prototype") | Date in the past → error | Empty state if no date | Partly | End of task |
| **F11 Safety stop** | Variant text (pregnancy / under 18 / screening / red flag) | "Back"; "Call 112" (red flag only) | — | Plan paused | Rule-based | End |
| **F12 Error** | "We couldn't build your plan right now." | "Try again"; "Use a basic plan" | — | — | **Yes** (triggered by facilitator) | F04 / F05b |

## Low-fi sketches of the 3 key frames

```
F05 Week plan (390px)            F06 Meal detail                   F09 Adapted plan
┌──────────────────────────┐     ┌──────────────────────────┐      ┌──────────────────────────┐
│[Prototype–AI simulated]  │     │← Mercimek çorbası        │      │ Rest of your week        │
│ Your week · PCOS         │     │ 25 min · ~€1.20/portion  │      │┌────────────────────────┐│
│ Mo Tu [We] Th Fr Sa Su   │     │ Ingredients …            │      ││ What changed and why   ││
│ ⓘ Blood test in 8 weeks  │     │ Steps …                  │      ││ • Dinners → 15 min  Why?││
│ Breakfast  Menemen  Why? │     │┌────────────────────────┐│      ││ • Sunday batch-cook Why?││
│ Lunch      Kısır    Why? │     ││ Why this?  [Simulated] ││      ││ • Walk 2×12 min     Why?││
│ Dinner     Köfte    Why? │     ││ For you: lentils fill… ││      ││ • Nothing stricter  Why?││
│ Snack      Orange   Why? │     ││ Guideline says: …      ││      │└────────────────────────┘│
│ Move       Walk 25m Why? │     ││ Source: DGE 2024 ↗     ││      │ Thu  Dinner ✎Changed     │
│ [Day 3 check-in]         │     │└────────────────────────┘│      │ …                        │
│ Plan | Shopping list     │     │ [Swap meal]              │      │                          │
│ Not medical advice · 112 │     │ Not medical advice · 112 │      │ Not medical advice · 112 │
└──────────────────────────┘     └──────────────────────────┘      └──────────────────────────┘
```

## Transfer prompt (with the PNG frames attached)

```
Convert these ordered wireframes into an interactive prototype. Preserve the flow and information hierarchy. Use the realistic content from the brief, implement the annotated states, and keep simulated data or AI behaviour visibly labelled. Do not add pages or product features that are not in the brief.
```

## Differences introduced during transfer (fill after the build)

| Frame | Wireframe intent | What Lovable built | Accept / fix | Note |
|---|---|---|---|---|
| F05 | One day at a time on mobile | [TEAM] |  |  |
| F07 | Blocked option visible with reason |  |  |  |
| F08 | No weight/calorie fields |  |  |  |
| … |  |  |  |  |

## Transfer verification
- [ ] Complete path works **without a mouse** (Tab / Enter / Space)
- [ ] Works at 390 px and 1280 px
- [ ] Long content (long dish name, long medication name) doesn't break the layout
- [ ] After "Trigger generation error" → recovery returns to a usable plan
- [ ] Missing required profile field → clear inline error
