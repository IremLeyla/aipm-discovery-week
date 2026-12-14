# Reference-Decision Record – MetaboFit Prototype

*Lesson: [02-prototype-from-a-reference](../../03-ai-rapid-prototyping/02-prototype-from-a-reference.md)*

**Rule:** We do **not** upload screenshots of other companies' apps (zanadio, Oviva, PCOS apps) to Lovable. They are proprietary and their identity must not be copied. We use (a) our own team sketches and (b) generic, widely used interaction **patterns**, described in words. Product content and brand are original.

## References used

| # | Reference | Type | Permission / source | Uploaded to AI tool? |
|---|---|---|---|---|
| REF-1 | Team paper sketch of week plan + check-in | Team sketch | Own work | Yes (photo, no personal data) [TEAM TO DO] |
| REF-2 | "Weekly meal-planner grid" pattern (days × meals) | Generic pattern, common in recipe/meal-planning apps | Pattern description only | No; described in text |
| REF-3 | "Bottom-sheet swap" pattern (choose an alternative) | Generic mobile pattern | Pattern description only | No |
| REF-4 | "Citation card" pattern (claim + source link), like footnotes in health-information sites | Generic pattern | Pattern description only | No |
| REF-5 | Lovable's AI-generated first version (Step 1) | AI-generated concept | Own output | — |

## Analysis prompt for REF-1 (team sketch), before rebuilding

```
Analyse this sketch as a reference. Identify information hierarchy, navigation, primary actions, interaction states, and likely accessibility or usability concerns. Do not rebuild it yet. Distinguish direct observations from interpretation and ask about missing product context.
```

## Decisions

| Reference | Retain | Change | Reject | Reason |
|---|---|---|---|---|
| REF-2 Meal-planner grid | Day tabs; meals in fixed order | Grid → one day at a time on mobile (a 7×5 grid is unreadable at 390 px) | Calorie/macro totals per day that such planners usually show | Calories conflict with D5/RAI-3 (eating-disorder risk, E3) |
| REF-3 Bottom-sheet swap | 3 alternatives, one tap | Show the blocked option *with a reason* instead of hiding it | Infinite "shuffle" button | Showing the block makes the safety rule visible (trust, A3); infinite shuffle tests nothing |
| REF-4 Citation card | Claim + source + link | Split into "Why for you" (personal) + "What the guideline says" (general) + "Simulated" tag | Medical jargon, long abstracts | The learning question is about comprehension. Personal reason first, evidence second. |
| REF-1 Team sketch | [TEAM TO FILL after analysis] |  |  |  |
| REF-5 Lovable v1 | [TEAM TO FILL] |  |  | e.g. reject added dashboard or streak widgets |
| Typical health/fitness app conventions (not one specific app) | Simple progress feedback in words | — | Weight graphs, streaks, badges, red "you failed" states, before/after imagery | Weight-focused and gamified feedback is risky for users with disordered eating (E3), and it is out of the contract |

## Compare and iterate (after the revised version)

| Question | Finding | Change required |
|---|---|---|
| What became clearer? | [TEAM] |  |
| What important structure was lost? |  |  |
| What was copied without justification? |  |  |
| Which state or interaction is still missing? |  |  |
| What remains untestable? | Long-term adherence; real AI quality | Out of prototype scope (contract) |

## Quality review
- [x] Source and permission recorded · [x] No confidential/personal data uploaded
- [x] Retained patterns support the task · [x] Content and identity original
- [ ] Accessibility and failure states reassessed in the built version [TEAM after Step 6]
- [x] Material changes explained
