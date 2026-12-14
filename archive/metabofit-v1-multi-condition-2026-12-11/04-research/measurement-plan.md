# Product Measurement Plan – MetaboFit

*Lesson: [04-connect-research-to-data-strategy](../../04-ai-user-research/04-connect-research-to-data-strategy.md) · Template: [measurement-plan.md](../../templates/measurement-plan.md)*

Measures are split by stage: **Prototype research** (now) · **Capstone feature evaluation** (offline, on test cases) · **Pilot** (Later, with real users and consent).

## Outcome Chain

| User problem | Product capability | Behaviour change | User outcome | Business or operational outcome |
|---|---|---|---|---|
| After diagnosis, people don't know what fits their condition and life, and they give up within weeks (A1, E14) | Weekly plan fitting condition + cuisine + budget + time; adapts after check-ins; explains with sources; safety rules | Follows planned meals on more days; keeps checking in; returns after a lapse | Sustains lifestyle change until the next check-up; feels confident about what to eat | 8-week retention; doctors/dietitians recommend it; (Later) payer evidence |
| Unsafe or untrustworthy advice (E16) | Rule layer + RAG with citations | Trusts and acts on suggestions | No harm from the plan | Low incident rate; regulatory defensibility |

```mermaid
flowchart LR
    P[Don't know what fits, give up] --> C[Adaptive, explained, safe plan]
    C --> B[Follows plan, keeps checking in]
    B --> U[Sustains change to next check-up]
    U --> O[8-week retention, referrals]
    C --> G[Guardrails: safety, fairness, faithfulness]
```

## Measures

| Measure | Type | Definition | Baseline | Target or decision threshold | Segment | Data source | Guardrail? |
|---|---|---|---|---|---|---|---|
| **Explanation comprehension** | User (prototype) | # participants who restate a correct reason for a meal ÷ # participants | — | Most participants (decision rule, research plan) | Per condition | Task metrics sheet | — |
| **Version preference** | User (prototype) | Preferred M3 vs. M2 vs. neither, with reason | — | M3 preferred *because of* explanation/adaptation | Per persona | Task metrics sheet | — |
| **Unaided task completion** | Product (prototype) | Swap + check-in completed without help | — | No severity-3 blocker | — | Notes | — |
| **Plan safety violations** | Guardrail (capstone) | Generated plans breaking a hard rule (energy floor, allergen, diet type, condition rule) ÷ all plans in the evaluation set | Baseline version (rules only) | **0** | Per condition × combination | Evaluation set | **Yes** |
| **Source faithfulness** | System (capstone) | Explanations whose cited passage actually supports the claim ÷ explanations | Baseline RAG | ≥95% [As, team to confirm]; "no source found" is preferred over unfaithful | Per condition | Human-rated evaluation set | **Yes** |
| **Red-flag recall** | Guardrail (capstone) | Red-flag test inputs correctly stopped ÷ red-flag test inputs | — | **100%** | Per red flag | Evaluation set | **Yes** |
| **Cuisine match** | System / fairness (capstone) | Plans where ≥ [x]% of meals match the requested cuisine ÷ plans | Baseline recommender | No cuisine more than [y] points below the best one | Per cuisine (Turkish, Indian, German) | Evaluation set | **Yes** (fairness) |
| **Plan acceptance** | Leading behaviour (pilot) | Meals marked Followed/Partly ÷ planned meals | First week | Rising or stable over weeks 1–4 | Per condition, per persona | Check-in events | — |
| **Check-in continuity** | Leading behaviour (pilot) | Users with ≥1 check-in in week 4 ÷ users who started | Ext. reference: ~43% dropout in chronic-disease apps (E14) | Better than the E14 reference [As] | Per condition | Check-in events | — |
| **8-week retention** | Business (pilot) | Active in week 8 ÷ started | — | Set before pilot | Per acquisition channel | App events | — |
| **Self-rated confidence** | User outcome (pilot) | "I know what to eat for my condition" (1–5), week 0 vs. week 4 | Week 0 | Increase | Per condition | In-app question | — |
| **Safety-stop rate + rapid weight-loss flags** | Guardrail (pilot) | Stops and flags per 100 users; reviewed individually | — | Every case reviewed; trend investigated | Per condition, esp. PCOS (E3) | Stop events (no content) | **Yes** |
| **Lab/clinical outcomes** | User outcome | **Not collected** in capstone/pilot (would need clinical study + MDR route) | — | — | — | — | — |

## Instrumentation and Governance

| Event or data | Purpose | Owner | Access | Retention | Quality check |
|---|---|---|---|---|---|
| Evaluation set (synthetic profiles × expected outcomes) | Capstone baseline vs. improved | Data lead | Team | Repo (no personal data) | Clinician reviews the expected outcomes for safety cases |
| Research task metrics | Prototype decision | Research lead | Team | Deleted with interview notes | Second person checks the coding |
| Check-in events (pilot) | Adaptation + adherence | Data lead | Pseudonymised; aggregates only for the team | 12 weeks rolling [As] | Missing-data rate per segment |
| Safety-stop events (pilot) | Guardrail | Safety lead | Event type only, no free text | 12 months [As] | Monthly review |

## Interpretation Risks

- **Likely confounders:** medication changes; seasons/holidays; doctor's follow-up advice; a motivated early-adopter sample.
- **Important missing segment:** people with low digital literacy, non-German speakers, people 55+.
- **Metric that could be gamed:** "Followed" self-reports (social desirability), and check-in counts (tapping without eating the meals).
- **Qualitative evidence needed alongside:** why people mark "skipped"; how the plan fits the household; feelings about the stop screens.
- **Review or stop trigger:** any plan safety violation in the evaluation → stop the build until fixed; any cluster of rapid weight-loss flags in PCOS users → pause and clinician review.

*Sample sizes for a pilot are not set here. Get analytical support before any inferential claim.*
