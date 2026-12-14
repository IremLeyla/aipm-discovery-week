# AI Collaboration Log – MetaboFit

Consequential AI contributions only, not transcripts. Tool: Claude (Claude Code) unless noted.

| # | Module | Request or delegated task | Output reviewed | Accepted / edited / rejected | Verification performed | Reason or follow-up |
|---|---|---|---|---|---|---|
| 1 | 01 | Sort pitch + transcript into problem / opportunity / solution / feature | Level table in product-direction | **Accepted** | Team check against lesson definitions [TEAM TO CONFIRM] | Showed that food-photo and reminders are features, not directions |
| 2 | 01 | Prevalence figures for the 5 conditions | Pitch said "about 1 in 10 women" for PCOS | **Edited** | Checked WHO fact sheet: 10–13%, up to 70% undiagnosed (E1) | Replaced with the sourced figure |
| 3 | 01 | Score candidate directions | Weighted table | **Edited** | Recomputed by hand; one total (C2) was wrong (52 → 53) and the sensitivity sentence was corrected | Scores are only a discussion aid |
| 4 | 01 | Suggestion to treat "food-photo checker" as its own candidate direction | — | **Rejected** | Lesson: compare at problem level | It's a feature; deferred (D3) on safety grounds |
| 5 | 01 | Pre-mortem starter reasons | 7 clustered reasons | **Accepted as a starter only** | Team must add its own reasons independently first | Prevents anchoring |
| 6 | 01 | Hypothyroidism prevalence figure | Search summary (~4.7% undiagnosed in Europe) | **Edited → marked "to re-verify"** | Source mapping not confirmed from full text | Don't quote in slides until checked (E8) |
| 7 | 02 | Research current alternatives (PCOS apps, German DiGAs) | Competitor snapshot | **Edited** | Kept only claims visible in store listings / insurer pages (E12, E13); dropped an unverified claim that Oviva also has a diabetes DiGA | Fuller scan needed before pitch |
| 8 | 02 | Generate mechanisms across 5 categories | M0–M7 | **Accepted 6, rejected 1** | Checked each changes *how* value is created | M7 grocery automation rejected: not the core problem |
| 9 | 02 | Stress-test panel questions | 7 ranked questions | **Accepted** | Answers limited to ledger evidence; "unknown" where no evidence | Q1 drives EX-1 |
| 10 | 03 | Write Lovable build brief, sample content, wireframe state model | Prompts + fictional weekly plans + paraphrased guideline text | **Edited** | Paraphrases limited to claims already verified in E2, E6, E7, E17; unverified items (activity source, ED help link) flagged as I-3/I-4 instead of invented | Team must check paraphrases against full texts (I-2) |
| 11 | 04 | Run 2 synthetic rehearsal interviews on guide v1 | S1, S2 transcripts | **Accepted as rehearsal only** | Labelled synthetic; stored separately; used only to find weak questions | 6 of 7 v1 questions changed, 4 probes added (D6) |
| 12 | 04 | Synthetic persona answers (e.g. S1 agreeing that generic apps don't fit PCOS) | — | **Rejected as evidence** | Recognised as an echo of our own leading question | Leading question removed instead |
| 13 | 05 | Propose effort ranges for the capstone backlog | Three-point ranges per deliverable | **Edited / not accepted as estimates** | Sums recomputed (Must total corrected to 50 / 75.5 pd); labelled as starting points only | Team re-estimates in first planning session |
| 14 | 03 | Build the clickable prototype from the contract and build brief (instead of Lovable) | Single-file HTML app with iPhone/Android preview + facilitator controls | **Accepted after verification** | 29 automated headless-browser checks over every branch (gate stops, validation, why/no-source, blocked swap, check-in, red flag, adaptation, reminder, error recovery, comparison mode, Markus, Android); desktop screenshot reviewed | Team still runs the human readiness walkthrough before participants |
| 15 | 03/05 | Update prototype to MVP features F1–F17 (dislikes, edit + regenerate, save/share, condition explainer, check-up .ics); check-in moved behind a facilitator switch | Edited single-file prototype + `#shot=` deep links | **Accepted after verification** | Headless screenshots of every view; no JS errors; dislike replacement and blocked swap checked in the DOM; fixed a pre-existing "[object Object]-minute" bug | Team decision on features: [MVP feature list](05-roadmap/mvp-feature-list.md) |
| 16 | 03 | Agentic UX loop: simulated user "Aylin" ↔ UI/UX designer agent, 3 rounds, + QA agent | Redesigned prototype; [UX iteration log](03-prototype/ux-iteration-log.md) | **Accepted as design rehearsal (S), 1 change reverted** | QA agent: all features and guardrails pass on iOS and Android, 0 regressions; PM reviewed final screenshots | Designer removed "Why this?" from plan rows → **put back** (needed for H2 measurement). SCOFF-based screening wording is a placeholder until the clinician decides. Not user evidence. |

## Important Corrections

- **Unsupported claim removed:** Pitch claim of a "condition-specific PCOS diet". The 2023 guideline recommends no single specific diet (E2), so the value was reframed as *fit and adherence*.
- **Assumption the AI treated as fact:** None accepted. "Users give up because plans are generic" is logged as assumption A1, not evidence.
- **Simpler alternative retained after AI review:** C0 (static dietitian templates + calendar reminders) is kept as the comparison baseline.
- **Decision the team kept human:** Product scope of 5 conditions (D1); final risk acceptance (Safety lead).
- **Sensitive information deliberately excluded:** No team member or participant health information was given to AI tools.
