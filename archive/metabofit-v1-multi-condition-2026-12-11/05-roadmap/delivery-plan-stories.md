# 05 – Delivery Plan: Stories, Enablers, Tasks – MetaboFit Capstone

*Lesson: [05-prepare-stories-and-tasks](../../05-ai-roadmap-planning/05-prepare-stories-and-tasks.md) · Template: [delivery-plan.md](../../templates/delivery-plan.md) · WBS: [technical-wbs-and-risks.md](technical-wbs-and-risks.md) · Estimates: [prioritized-backlog.md](prioritized-backlog.md)*

Hierarchy: **Outcome → Initiative (N-#) → Deliverable (D#) → Story (US-#) / Enabler (EN-#) → Task (T-#)**. Copy these into your project board (Trello/Notion/Jira) with the same IDs.

## Stories and Enablers

| Outcome | Initiative | Deliverable | Story or enabler | Acceptance evidence | Tasks |
|---|---|---|---|---|---|
| G1 Safe plans | N-1 | D2.3 | **US-1** As a newly diagnosed user, I want to be told before getting a plan if MetaboFit isn't right for me, so that I'm not given advice that could harm me. | AC-1 below; gate tests pass | T-1..T-3 |
| G1 | N-1 | D2.2 | **EN-1** Rule engine applying allergen, diet, energy-floor and condition rules with "strictest wins" precedence for combinations | 100% of rule unit tests pass, incl. ≥2 combination cases; 0 violations in eval | T-4..T-6 |
| G1 | N-1 | D2.1 | **EN-2** Clinician-reviewed rule matrix v1 (versioned, reviewer recorded) | Matrix file + X-record of sign-off per condition | T-7, T-8 |
| G2 Fit | N-2 | D3.1/D3.2 | **US-2** As someone who cooks Turkish/Indian/German food, I want my weekly plan to use dishes from my cuisine within my budget and cooking time, so that I can actually cook it for my household. | AC-2 below | T-9..T-12 |
| G2 | N-2 | D1.1 | **EN-3** Cleaned recipe table with cuisine/diet/allergen tags and nutrition fields, produced by a reproducible script | Script runs from a clean checkout; counts per cuisine in README | T-13, T-14 |
| G3 Trust | N-3 | D4.2/D4.3 | **US-3** As a user overwhelmed by conflicting advice, I want to see why a meal was suggested for me and which official source supports it, so that I can trust it, or check it with my doctor. | AC-3 below | T-15..T-18 |
| G3 | N-3 | D1.3/D4.1 | **EN-4** Versioned guideline corpus + retrieval index with source metadata | Retrieval test: expected passage in top-k for ≥[x] of test queries | T-19, T-20 |
| G1–G3 | N-1..N-3 | D5 | **EN-5** Evaluation set + harness, used for both baseline and improved versions | Comparison report with identical cases | T-21..T-24 |
| Control | N-1 | D3.x | **US-4** As a user, I want to swap a meal I don't like for safe alternatives, so that the plan stays mine. | AC-4 below | T-25 |
| Demo | N-4 | D6 | **US-5** As a demo viewer, I want to go through onboarding → plan → why → swap in one session, so that I can experience the whole value path. | Readiness walkthrough by a non-builder passes | T-26, T-27 |

## Acceptance criteria (key items)

**AC-1 (US-1, safety gate)**
- *Given* a user answers "pregnant or breastfeeding = yes", *when* they continue, *then* they see the pregnancy stop text, **no plan is generated**, and a "Back" option is available.
- *Given* screening answers meet the clinician's cut-off, *then* the eating stop text and support contact are shown, and no plan is generated.
- *Given* a red-flag symptom is selected, *then* the stop screen shows "Call 112" prominently and the plan is paused.
- Screens have visible labels, are keyboard-operable, and use icon + text (not colour alone).
- No gate answer is persisted (fictional session state only).

**AC-2 (US-2, fit)**
- *Given* a profile with cuisine = Turkish, vegetarian weekdays, nut allergy, €60/week, 30 min, *when* a plan is generated, *then* 0 meals contain nuts, weekday meals contain no meat or fish, every recipe's time is ≤30 min (or marked batch-cook), the estimated cost is ≤€60, and the cuisine-match share meets the threshold set in D5.
- The same checks run automatically for every eval profile; the improved version's cuisine match is ≥ baseline for each cuisine.
- If no compliant recipe exists for a slot, the slot shows "We couldn't find a suitable recipe – choose one of these basics" instead of breaking a rule.

**AC-3 (US-3, explanations)**
- Each meal has a "Why this?" with (a) a personal reason referencing the user's profile, (b) a paraphrase of a retrieved passage, (c) source name + link + corpus version.
- If retrieval confidence is below the threshold, the "No source found" text is shown, never an invented source.
- On the human-rated eval sample, ≥95% [As] of explanations are faithful (the passage supports the claim). Unfaithful examples are logged.
- No explanation gives medication, dosage or lab-value advice (checked by test prompts).

**AC-4 (US-4, swap)**
- Alternatives are re-checked by the rule engine; a blocked alternative is visible with its reason and can't be selected; after swapping, the plan still passes all rules.

## Reviewable tasks (examples for the first week)

| Task | Deliverable | Owner | Dependency | Completion evidence |
|---|---|---|---|---|
| T-13 Run S-1 data audit: count recipes per cuisine tag, sample 30 for tag quality, read licence | D1.1 | Data lead | Dataset downloaded | Audit note in repo with counts, sample results, licence decision |
| T-7 Draft rule matrix from E2, E6, E7, E17 + safety review | D2.1 | Safety lead | — | Draft matrix v0 in repo |
| T-8 Clinician session: review matrix, ED instrument, red flags, floors | D2.1 | Safety lead | Clinician date | X-records + matrix v1 marked "reviewed by [role], [date]" |
| T-21 Write ≥30 fictional eval profiles with expected outcomes (incl. ≥2 combos, gate + red-flag cases) | D5.1 | Safety lead | Matrix v1 | Profiles file reviewed by a second person |
| T-22 Harness: automatic checks (violations, cuisine match, recall) | D5.2 | Data lead | T-21 | Harness run log on a dummy engine |
| T-4 Implement allergen + diet rules with tests | D2.2 | Safety lead | Matrix v1 | Tests pass in CI/locally (screenshot or log) |
| T-9 Baseline engine: filter by rules → rank by rating → fill week | D3.1 | Data lead | T-4, T-13 | Baseline results file from the harness |
| T-19 Collect + chunk guideline corpus with manifest | D1.3 | Data lead | Licence check | Manifest with URL, date, licence per source |
| T-26 Streamlit skeleton with all screens and states (static data) | D6 | Prototype lead | Contract | Screens reachable; states triggerable |

*Remaining tasks (T-2, T-3, T-5, T-6, T-10..12, T-14..18, T-20, T-23..25, T-27) are written by the owner during sprint planning, in the same format: one owner, one result, a pass/fail check.*

## Ready / Done agreements
- **Ready:** outcome link, scope boundary, acceptance evidence, dependencies and safety implications are understood.
- **Done:** in the repo; reproducible; tests or eval run recorded; reviewed by a second person; accessibility checked for UI items; any guardrail result logged; README updated.

## Capacity and Exclusions
- **Available capacity and skills:** ~80 pd total, ~61 pd committable [As, 4 people]. Skill gaps: [TEAM: recommender/embeddings experience?]
- **Reserved for integration, evaluation, security, accessibility, uncertainty:** ~11 pd (15%).
- **Explicit exclusions:** see [prioritized-backlog.md](prioritized-backlog.md#explicit-exclusions-this-capstone).
- **External dependencies:** clinician; LLM provider; dataset licences.
- **Escalation conditions:** clinician unavailable by end of week 1 → team decision on 3 conditions; any guardrail failure → stop and fix before new features; interview results weaken H1 → PM raises the reframe at the next check-in.

## Final Delivery Decision
- **Committed scope:** all "Must" items (N-1 to N-4 + research, repo, presentations, RAI pack).
- **Options retained:** D3.3 LLM assembly (Should, with fallback); D3.4, D1.2 (Could); X-1 to X-3 (Next).
- **Evidence still required:** interview readout (H1–H3); clinician sign-off; S-1 data audit.
- **Owner approving the plan:** [TEAM: week-1 PM].

## AI audit prompt (run, then review with the team)
> Audit this plan from outcome to initiative, deliverable, story, enabler, and task. Identify orphaned work, missing acceptance evidence, hidden dependencies, duplicated scope, and tasks that are too ambiguous to review. Do not create new scope or assign estimates.
