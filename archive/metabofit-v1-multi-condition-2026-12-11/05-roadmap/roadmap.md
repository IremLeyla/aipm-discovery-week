# 02 – Product Roadmap (Now / Next / Later) – MetaboFit

*Lesson: [02-build-product-roadmap](../../05-ai-roadmap-planning/02-build-product-roadmap.md) · Source roadmap. Audience views at the bottom.*

## Measurable goals (capstone)
- **G1** 0 safety violations and 100% red-flag recall on the evaluation set.
- **G2** The improved engine beats the baseline on cuisine match for every tested cuisine, with ≥95% explanation faithfulness (G3).
- **G4** ≥4 of 5 test users can restate why a meal fits them.

## Evidence-backed opportunities (from discovery)
1. Turn generic lifestyle advice into a personal, doable week (E2, E6, E17; H1 ⟲)
2. Make advice trustworthy amid conflicting sources (E16; H2 ⟲)
3. Make plans safe for conditions, medication and eating-disorder risk (E3, E7, E16)
4. Fit home cuisine and household (A2 ⟲)
5. Keep people going after week 2 (E14, E15; H3 ⟲)

## Source roadmap

| Horizon | Initiative (outcome-shaped) | Expected outcome | Evidence IDs | Confidence | Dependency | Promotion or removal condition | Owner |
|---|---|---|---|---|---|---|---|
| **Now** | **N-1 Every plan is safe for the user's conditions and constraints** | G1: 0 violations; 100% red-flag recall | E3, E7, E16, RAI-1/2/3/4/6/10 | High (that it's needed) | Clinician rule review (X) | Condition **removed** from scope if its rule set isn't approved | Safety lead |
| **Now** | **N-2 Plans people would actually cook** (culture-aware recommender: baseline → improved) | G2: cuisine match ↑ vs. baseline | E10, A2 ⟲ | Medium | Data spike S-1 (cuisine coverage, licence) | If coverage for a cuisine < usable → add a source or drop that cuisine from the demo | Data lead |
| **Now** | **N-3 Users understand why each suggestion fits them** (RAG with citations) | G3 faithfulness ≥95%; G4 comprehension | E16, A3/H2 ⟲ | Medium | Guideline corpus (E2, E6, E17 + others) | If H2 is weakened → explanations on demand only (keep the engine) | Data lead |
| **Now** | **N-4 Someone can experience the whole value path** (demo interface) | Demo of onboarding → plan → why → swap | Contract (Module 03) | High | N-1..N-3 | — | Prototype lead |
| **Next** | **X-1 Plans keep up with real life** (check-in + adaptation loop) | More planned meals followed in weeks 2–4 | A7, A8, E14, E15 | **Low** | H1 + H3 supported; N-1..N-3 done | **Promote** if interviews support H1/H3; **change** to weekly check-in if past trackers stopped fast (HR-3); **remove** if adaptation adds no value | Weekly PM |
| **Next** | **X-2 Real people can use it safely (pilot)** | Pilot with consenting users; measures from the measurement plan | RAI-7, RAI-8, E9 | Low–Medium | Clinician sign-off; GDPR/MDR specialist view; EU hosting; consent flow | Promote when specialist view says the lifestyle-support purpose holds and consent/hosting are ready | Safety lead |
| **Next** | **X-3 Users arrive prepared at their next check-up** (reminders + visit summary, M5) | Fewer forgotten tests (self-report) | E11, interview Q9 ⟲ | Low | Interview evidence | Promote if ≥ half the participants struggle to track tests/visits | Research lead |
| **Later** | L-1 Human support for people who need accountability (dietitian, M4) | Better retention for the Restart Cycler | E15 | Low | Partner, cost model | If H3 is weakened or pilot retention is low | — |
| **Later** | L-2 Check a meal from a photo | Fewer "is this OK?" doubts | A6, D3 | Very low | Accuracy spike with stop condition; safety review | Only if research shows strong pull **and** the spike passes | — |
| **Later** | L-3 More conditions and languages (hypertension, German/Turkish UI) | Reach | D1 | Low | Rule sets + clinician | After the pilot | — |
| **Later** | L-4 Payer path (DiGA / employer) | Sustainable value capture | E9, E12, A5 | Very low | Medical-device route, clinical evidence | After pilot evidence | — |
| **Later** | L-5 Household plan (M6) | Less double cooking | A2 ⟲ | Low | Interview evidence on who cooks | If interviews show the household as the bottleneck | — |

**No dates.** The only genuine external dates are the course milestones: midpoint presentation (end of week 2) and final presentation (end of week 4).

## Decision Log

| Decision | Evidence and alternatives | Owner | Date | Revisit when |
|---|---|---|---|---|
| Adaptation loop moved from Now to Next | E15 weakens A8; A7 untested; alternative: include a simple version | Team | Dec 2026 | Research readout filled |
| Capstone = evaluated MVP core, not a pilot | No consent/hosting infrastructure, no clinician sign-off yet | Team | Dec 2026 | X-2 conditions met |
| Fallback: deterministic plan assembly (no LLM) | If the LLM step fails G1 or capacity | Data lead | Dec 2026 | End of week 2 |

## Audience views (same evidence, different detail)

**Executive / final-presentation view:**
```
NOW (committed)                    NEXT (if evidence supports)          LATER (options)
• Safe plans for 5 conditions      • Plans that adapt to real life      • Human coaching
• Food people actually cook        • Real-user pilot (GDPR/MDR ready)   • Food-photo check
• Every suggestion explained       • Doctor-visit preparation           • More conditions, languages
• Working demo                                                          • Payer route (DiGA)
```

**Delivery-team view:** see [technical-wbs-and-risks.md](technical-wbs-and-risks.md) and [prioritized-backlog.md](prioritized-backlog.md).

## AI audit prompt (run before the midpoint)
> Check whether every initiative states an outcome, evidence, confidence, dependency, owner, and review trigger. Identify feature-shaped initiatives, hidden date promises, contradictions with the MVP boundary, and items that cannot trace to the evidence ledger. Do not create new scope.
