# 03 – Technical Work Breakdown, Dependencies, Risks – MetaboFit Capstone

*Lesson: [03-map-technical-delivery](../../05-ai-roadmap-planning/03-map-technical-delivery.md) · Template: [delivery-plan.md](../../templates/delivery-plan.md)*

**Product scope** = profile → safe plan → explanation → swap (MVP brief).
**Project scope** also includes data rights, evaluation, documentation, research, responsible-AI evidence and presentations. These are listed below so the backlog doesn't look smaller than it is.

## Journey → system behaviour

| Journey step | Data | Model / rules | Backend | Frontend | Evaluation | Operations |
|---|---|---|---|---|---|---|
| Profile + safety gate | Profile (fictional only) | Gate rules (pregnancy, age, ED screen, medication flags) | Python functions | Streamlit forms + stop screens | Gate test cases | No persistence |
| Generate plan | Recipes (Food.com), nutrients, cuisine tags | Rule filter → recommender (baseline/improved) → LLM week assembly → rule re-check | Pipeline module | Loading state | Safety + cuisine metrics | LLM API key in env, cost logging |
| "Why this?" | Guideline corpus (versioned) | Retrieval + cited explanation, "no source found" fallback | Retrieval module | Explanation panel | Faithfulness rating | Corpus version recorded |
| Swap | Same | Rule re-check on alternatives | Same | Bottom-sheet / select | Swap test cases | — |

*Architecture choice is deliberately minimal: Python + pandas + a local vector store (e.g. FAISS or Chroma) + one LLM API + Streamlit. No custom backend/DB. Final stack confirmed by the team.*

## Deliverable-oriented WBS (100% rule)

| ID | Parent | Deliverable | Completion evidence | Dependencies | Owner | Assumptions |
|---|---|---|---|---|---|---|
| **D1** | — | **Data foundation** | All children done | — | Data lead | |
| D1.1 | D1 | Cleaned recipe table with cuisine, diet, allergen tags and nutrition fields | Reproducible script + row counts per cuisine in the README | S-1 spike | Data lead | Food.com tags are usable for cuisine/diet |
| D1.2 | D1 | Nutrient enrichment for missing values (USDA/Open Food Facts) | Coverage report | D1.1 | Data lead | **Deferred** unless S-1 shows gaps |
| D1.3 | D1 | Versioned guideline corpus (E2, E6, E17 + condition guidelines), chunked with source metadata | Corpus manifest (source, URL, date, licence) | Clinician suggests sources | Data lead | Sources are publicly usable |
| D1.4 | D1 | Data provenance and licence record | `DATA.md` with licence per source | — | Data lead | — |
| **D2** | — | **Safety layer** | All children done | — | Safety lead | |
| D2.1 | D2 | Rule matrix v1 per condition + combination precedence, clinician-reviewed | Signed-off matrix (X-record) | Clinician session | Safety lead | Clinician available in week 1–2 |
| D2.2 | D2 | Rule engine with unit tests | Passing tests incl. combination cases | D2.1 | Safety lead | |
| D2.3 | D2 | Safety gate + red-flag stop logic | Passing gate tests | D2.1 | Safety lead | ED instrument chosen |
| **D3** | — | **Plan engine** | All children done | — | Data lead | |
| D3.1 | D3 | Baseline: rule filter + rating-ranked lookup + fixed explanation snippets | Baseline run on eval set (results file) | D1.1, D2.2, D5.1 | Data lead | |
| D3.2 | D3 | Improved recommender (e.g. cuisine/preference-aware ranking using ratings + content features) | Improved run on the same eval set | D3.1 | Data lead | Ratings carry a usable signal |
| D3.3 | D3 | LLM week assembly with rule re-check (fallback: deterministic assembly) | Eval results; fallback switch works | D3.2, LLM key | Data lead | Provider terms OK |
| D3.4 | D3 | Shopping list | Demo shows list | D3.3 | Prototype lead | **Could** |
| **D4** | — | **Explanations** | All children done | — | Data lead | |
| D4.1 | D4 | Retrieval index over D1.3 | Retrieval test (top-k contains the expected passage) | D1.3 | Data lead | |
| D4.2 | D4 | Cited explanation generator | Faithfulness ratings on eval sample | D4.1 | Data lead | |
| D4.3 | D4 | "No source found" fallback | Test cases pass | D4.2 | Data lead | |
| **D5** | — | **Evaluation** | Comparison report | — | Safety + Data lead | |
| D5.1 | D5 | Evaluation set: ≥30 fictional profiles across 5 conditions, ≥2 combinations, 3 cuisines, allergies, diets, red-flag and gate cases, with expected outcomes | Reviewed set (clinician checks the safety cases) | D2.1 | Safety lead | 30 is enough for a demo comparison, not for statistics |
| D5.2 | D5 | Evaluation harness (automatic: violations, cuisine match, recall; human: faithfulness) | Harness runs end to end | D5.1 | Data lead | |
| D5.3 | D5 | Baseline vs. improved comparison report | Report + notebook | D3.1, D3.2/3.3, D4 | Data lead | |
| **D6** | — | **Demo interface** (Streamlit) | Walkthrough recorded | D2–D4 | Prototype lead | |
| D6.1 | D6 | Onboarding + safety gate screens | Gate paths work | D2.3 | Prototype lead | |
| D6.2 | D6 | Plan + "Why this?" + swap + all states (loading, error, no source, blocked) | Readiness walkthrough passed | D3, D4 | Prototype lead | |
| **D7** | — | **Repository and docs** | README setup works on a clean machine | all | Weekly PM | |
| **D8** | — | **Research evidence** (interview readout + 5-person comprehension test on the demo) | Readout filled; G4 result | Prototype, recruits | Research lead | |
| **D9** | — | **Presentations** (midpoint + final slides in repo) | Slides delivered | all | Weekly PM | |
| **D10** | — | **Responsible-AI evidence pack** (intended-purpose statement, data-flow diagram, provider terms check, updated RAI review) | Documents in repo | D1–D4 | Safety lead | |

## Dependency map

```mermaid
flowchart LR
    S1[Spike S-1: data audit] --> D11[D1.1 Recipe table]
    CL[Clinician session] --> D21[D2.1 Rule matrix]
    CL --> D13[D1.3 Guideline corpus]
    D21 --> D22[D2.2 Rule engine]
    D21 --> D23[D2.3 Safety gate]
    D21 --> D51[D5.1 Eval set]
    D11 --> D31[D3.1 Baseline]
    D22 --> D31
    D51 --> D52[D5.2 Harness] --> D31
    D31 --> D32[D3.2 Improved recommender] --> D33[D3.3 LLM assembly]
    KEY[LLM provider + terms] --> D33
    D13 --> D41[D4.1 Retrieval] --> D42[D4.2 Cited explanations] --> D43[D4.3 Fallback]
    D31 & D33 & D42 --> D53[D5.3 Comparison report]
    D23 & D33 & D43 --> D6[D6 Demo]
    D6 --> D8[D8 Comprehension test]
```

**Single points of failure:** the clinician (D2.1 → eval set → baseline → everything); the data audit (S-1); one LLM provider.
**Critical path:** Clinician → D2.1 → D5.1 → D3.1 → D3.2 → D5.3.

## Technical spikes (bounded, stop condition defined first)

| Spike | Question | Evidence | Pass | Stop / fallback | Timebox |
|---|---|---|---|---|---|
| **S-1 Data audit** | Does Food.com have enough usable recipes per target cuisine (Turkish, Indian, German) with diet/allergen info, and can we use it under its licence? | Counts per cuisine tag; tag quality sample of 30 recipes; licence text | ≥[100] usable recipes per cuisine [As]; licence permits academic use | <threshold → add a second source for that cuisine or drop it from the demo; licence unclear → use another dataset | 1–1.5 days |
| **S-2 LLM assembly safety** | Can an LLM assemble a week from pre-filtered recipes without introducing unsafe items? | 20 runs on eval profiles, rule re-check | 0 violations after re-check, stable format | Use deterministic assembly (fallback) | 1 day |

## Risk register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Trigger |
|---|---|---|---|---|---|---|
| T-1 | Clinician not available in weeks 1–2 | Medium | High (critical path) | Book now; prepare a draft rule matrix from guidelines; reduce to 3 conditions if needed | Safety lead | No date by end of week 1 |
| T-2 | Food.com cuisine coverage poor for Turkish/Indian | Medium | High (G2) | S-1 first; second source; transparent limitation | Data lead | S-1 result |
| T-3 | Ratings give a weak signal for the "improved" recommender | Medium | Medium | Improvement can come from better constraint and cuisine re-ranking instead | Data lead | Baseline ≈ improved |
| T-4 | LLM introduces unsafe items or hallucinated sources | Medium | High | Rule re-check after the LLM; explanations only from retrieved passages; fallback | Data lead | Any G1/G3 failure |
| T-5 | Interviews weaken H1 late | Medium | High (story) | Plan engine is useful in every variant; prepare the reframe narrative (M4/M5) | Research lead | Readout |
| T-6 | Scope creep (photo check, adaptation loop, shopping list) | High | Medium | MVP boundary; weekly PM guards exclusions | Weekly PM | New item without evidence ID |
| T-7 | API cost/rate limits during evaluation | Low | Medium | Cache results; small model for drafts | Data lead | Budget alert |
| T-8 | Real health data accidentally used | Low | High | Fictional profiles only; repo checks; no participant data in AI tools | Safety lead | Any occurrence → delete + log |

## Feasibility questions needing team or specialist input
1. Which ED screening instrument and cut-off? (clinician)
2. Energy floors per condition, or no numbers at all? (clinician)
3. Which German/European guidelines for T2D, hypothyroidism and obesity are suitable and licensed for the RAG corpus? (clinician + data lead)
4. Food.com licence terms for a public GitHub repo: can we commit derived data, or only the script? (data lead)
5. Which LLM provider terms fit (no training on inputs, EU processing)? (team)
6. Is the "lifestyle support" intended-purpose wording defensible? (specialist, before any pilot)
7. Team skills: who has done embeddings/recommenders before? (team, affects D3.2 ranges)
