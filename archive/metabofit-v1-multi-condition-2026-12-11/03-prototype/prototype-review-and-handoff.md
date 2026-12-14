# Prototype Review, Iteration Issues and Research Handoff – MetaboFit

*Lessons: [01](../../03-ai-rapid-prototyping/01-prototype-from-a-brief.md) (evaluate v1) and [04](../../03-ai-rapid-prototyping/04-build-team-prototype.md) (team prototype + handoff) · Module 03 showcase artifact*

## 1. First-version evaluation (walk through as Aylin)

| Check | Pass? | Note |
|---|---|---|
| The next action is obvious on every screen | [ ] |  |
| Every screen contributes to the learning question | [ ] |  |
| System status and errors are visible | [ ] |  |
| Simulated AI is clearly labelled (badge + "Simulated" tag) | [ ] |  |
| Success state is observable (adapted plan + what changed) | [ ] |  |
| Nothing promises unavailable functions (photo scan, calendar sync, chat) | [ ] |  |
| No invented metrics, testimonials, streaks, calorie numbers | [ ] |  |
| AI output never appears without a source, a "no source found" note, or a way to swap it | [ ] |  |

## 2. Layered team review

| Layer | Question | Finding | Decision | Owner |
|---|---|---|---|---|
| Product | Does the journey test "understand + trust + intention to follow" and the explanation vs. no-explanation comparison? |  |  |  |
| Usability | Can someone finish steps 1–10 without facilitation? |  |  |  |
| Content | Are the dishes, prices and explanations credible to someone who cooks Turkish/German food? Are paraphrases faithful to the sources? |  |  |  |
| Responsible AI | Simulation labelled? No calorie/weight focus? Safety stops reachable? Doctor stays the authority? Neutral food language? |  |  |  |
| Visual system | Consistent type, spacing, colours; changed items and blocked items readable without colour |  |  |  |
| Interaction | Navigation, forms, swap, check-in branches, error recovery, facilitator panel |  |  |  |

## 3. Issues for the next iteration (starter list, to confirm after v1)

| # | Issue | Severity | Fix |
|---|---|---|---|
| I-1 | Safety-gate screening questions are placeholders | High (before real participants) | Clinician picks the instrument (EX-3); then update F02 |
| I-2 | Guideline paraphrases not yet checked against the full texts | High | Data lead reads E2, E6, E17 sections; adjust wording |
| I-3 | Walk explanation lacks a physical-activity source | Medium | Add the WHO physical-activity guideline |
| I-4 | Eating-disorder help link unverified | High | Verify a German support link (e.g. BZgA) |
| I-5 | ~~Markus profile has only 2 days~~ | Low | **Done:** full 7-day week in the Claude Code build |
| I-6 | [TEAM: issues found in the walkthrough] |  |  |

## 4. Significant AI-generated changes (log for the team)

| Change Lovable made | Accept / edit / reject | Reason |
|---|---|---|
| [e.g. added a "streak" widget] | Reject | Out of contract; ED risk |
| [e.g. restructured profile into 3 steps] | [TEAM] |  |

*Copy the important ones into [../ai-collaboration-log.md](../ai-collaboration-log.md).*

## 5. Research handoff

- **Prototype link:** [TEAM TO FILL]
- **Device and starting state:** Phone or laptop browser; facilitator opens the link fresh (profile Aylin, comparison mode OFF). Second run: comparison mode ON (order alternated between participants).
- **Task scenario (neutral, read aloud):**
  > "Imagine you were diagnosed with PCOS a few weeks ago, and your doctor said you should change how you eat and move. A friend sent you this app. Please set it up as if it were for you, using the profile card I give you. Then look at your plan and do whatever you'd naturally do. Later I'll ask you to imagine it's Wednesday evening."
  > (Hand over the profile card with Aylin's details. Do not mention "Why this?", swapping or explanations.)
  > Prompt for step 8: "It's Wednesday evening. You had breakfast and lunch as planned but skipped dinner; you had no time to cook, felt tired and walked about 3,000 steps. Please tell the app."
- **Disclose before starting:** It's a prototype; all AI answers are pre-written; nothing is saved; it's not medical advice; we're testing the app, not you.
- **Observe and capture (R-IDs in Module 04):**
  - opens "Why this?" unprompted (Y/N, which meal), clicks a source (Y/N)
  - restates a reason in own words after reading
  - completes swap / check-in unaided; hesitations, questions to the facilitator
  - reaction to the blocked nut option and to any safety screen
  - after the adaptation: can say what changed and why
  - comparison: which plan they'd follow this week, and why
  - any spontaneous mention of calories, weight, guilt, food rules
  - mentions of the doctor, family cooking, cost
- **The test must NOT try to answer:** "Would you pay for this?" · "Would you use this every day?" (stated future behaviour) · whether the advice is medically correct (the clinician's job) · how many people feel this way.
- **Known limitations:** Simulated content for 2 fictional profiles only; English UI; no persistence; screening questions are placeholders until clinician review.

## 6. Research-readiness walkthrough (someone who didn't build it)

| Check | Result |
|---|---|
| Correct starting state loads from the link | [ ] |
| Task can be attempted without hidden setup | [ ] |
| Where did they ask the facilitator for help? | |
| Simulated behaviour credible **and** disclosed | [ ] |
| Error recovery returns to a usable state | [ ] |
| Prototype doesn't store or expose information it shouldn't (no real data entered) | [ ] |

**Fix blockers before real participants.**

## Quality Gate
- [x] One primary learning question (contract)
- [ ] One complete journey works end to end (after build)
- [x] Realistic content prepared (sample content in the build brief)
- [x] Missing capabilities labelled, not disguised
- [ ] Ready to observe: readiness walkthrough passed
