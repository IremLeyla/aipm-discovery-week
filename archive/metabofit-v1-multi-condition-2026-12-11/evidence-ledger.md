# MetaboFit – Evidence Ledger and Opportunity Record

One shared ledger for the whole project. IDs are stable: never renumber, only add.
Types: **Evidence** (inspectable source) · **Inference** (reasoned from evidence) ·
**Assumption** (plausible, untested) · **Decision** (current team choice) ·
**Synthetic** (AI-generated rehearsal material, never user evidence).

Prefixes: `E` = public/secondary evidence · `A` = assumption · `D` = decision ·
`R` = real research record (added in Module 04) · `S` = synthetic material.

## Evidence Ledger

| ID | Claim or observation | Type | Source and date | Confidence | Limitation | Next action |
|---|---|---|---|---|---|---|
| E1 | PCOS affects an estimated 10–13% of reproductive-aged women; up to 70% worldwide are undiagnosed. | Evidence | [WHO fact sheet: PCOS](https://www.who.int/news-room/fact-sheets/detail/polycystic-ovary-syndrome) (Jan 2026) | High | Prevalence varies with diagnostic criteria (meta-analyses 9–12%). | Use as market-size context only, not demand evidence. |
| E2 | The 2023 International PCOS Guideline puts healthy lifestyle at the centre of care, stresses emotional wellbeing and weight-stigma awareness, and recommends **no single specific diet or exercise**. | Evidence | [Teede et al. 2023, JCEM – PubMed 37580314](https://pubmed.ncbi.nlm.nih.gov/37580314/) | High (guideline) | Underlying evidence is mostly low/very-low quality (per abstract). Full text not yet read. | Read the lifestyle chapter; candidate RAG source. |
| E3 | Women with PCOS have higher odds of any eating disorder (OR 1.53), bulimia and binge-eating disorder; authors recommend ED screening **before** lifestyle counselling. | Evidence | [Cooney et al. 2024, JCEM](https://academic.oup.com/jcem/article/109/12/3293/7724213) | Medium–High | Cross-sectional studies → association, not cause. | Drives ED-screening control (RAI-3). |
| E4 | In 2022, 16% of adults worldwide (890 million) lived with obesity; 43% were overweight. | Evidence | [WHO fact sheet: Obesity and overweight](https://www.who.int/news-room/fact-sheets/detail/obesity-and-overweight) (Dec 2025) | High | BMI-based definition; global, not Germany-specific. | Find German/EU figure (RKI) in Module 02. |
| E5 | In 2022, 14% of adults lived with diabetes; 59% of adults 30+ with diabetes were not taking diabetes medication. | Evidence | [WHO fact sheet: Diabetes](https://www.who.int/news-room/fact-sheets/detail/diabetes) | High | Global; treatment gap mostly low/middle-income countries. | Find prediabetes figures for target market. |
| E6 | MASLD (fatty liver) affects ~30–40% of adults; behavioural change (hypocaloric diet, exercise, no alcohol) is first-line; ≥5% weight loss improves steatosis, 7–10% for inflammation/fibrosis. | Evidence | [JAMA review 2025 – PubMed 41212550](https://pubmed.ncbi.nlm.nih.gov/41212550/) | Medium–High | Read via abstract/summary only. | Read full text; candidate RAG source. |
| E7 | Levothyroxine absorption is reduced by food, coffee, calcium and iron; spacing intake from these is an effective mitigation. | Evidence | [Wiesner et al. 2021, systematic review – PMC8002057](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8002057/) | Medium–High | Effect depends on formulation. | Meal-timing rule must defer to the prescribing doctor (RAI-4). |
| E8 | Hypothyroidism is common and often undiagnosed in Europe; more frequent in women and people 65+. | Evidence (to re-verify) | Search summary of European meta-analyses (e.g. [PubMed 34698615](https://pubmed.ncbi.nlm.nih.gov/34698615/)) | Medium | Exact figure not yet confirmed from full text. | Confirm figure before quoting in slides. |
| E9 | Under EU MDR, whether software is a medical device depends on its **intended purpose**; software producing patient-specific outputs from patient data is more likely to qualify. | Evidence | [MDCG 2019-11 guidance, European Commission](https://health.ec.europa.eu/medical-devices-topics-interest/software-and-apps_en) | Medium | Interpretation needs regulatory specialist; not legal advice. | Flag for specialist review (RAI-7). |
| E10 | Food.com dataset: ~230k recipes and ~1M user ratings/reviews, public for research. | Evidence (team pitch, to verify) | Food.com Recipes and Interactions (Kaggle, Majumder et al. 2019) | Medium | US-centric cuisine; licence terms to confirm. | Data audit in Module 05 / capstone. |
| E11 | Team domain knowledge: after diagnosis, patients must repeat blood tests and doctor visits regularly; monitoring is ongoing, not one-off. | Expert interpretation (team) | Team discussion, Dec 2026 | Medium | Not yet confirmed by clinician or patients. | Validate in expert interview (Module 04). |
| E12 | Two obesity apps are prescribable and reimbursed in Germany (DiGA): **zanadio** and **Oviva Direkt für Adipositas**, both permanently listed based on study evidence. | Evidence | [DAK: DiGAs bei Adipositas](https://www.dak.de/dak/gesundheit/erkrankungen/stoffwechsel/adipositas/digas-bei-adipositas-zanadio-oviva_221002); [PTA heute, Mar 2026](https://www.ptaheute.de/aktuelles/2026/03/04/diga-bei-adipositas-lebensstilintervention-mit-evidenz) | Medium–High | Status should be confirmed in the [BfArM DiGA directory](https://diga.bfarm.de/de/verzeichnis). | Check directory for diabetes/other DiGAs (Module 05). |
| E13 | Several PCOS-specific apps exist (Allara: clinician-led; Cysterhood: dietitian-led coaching; Briom, PCOS Polly, Ovara), mostly US-focused, with paid tiers. | Evidence (snapshot) | Apple App Store / Google Play listings, checked Dec 2026 (e.g. [Cysterhood](https://apps.apple.com/us/app/cysterhood-pcos-weight-loss/id1638723168), [PCOS Polly](https://apps.apple.com/us/app/pcos-polly/id6749661310)) | Medium | Store listings, not independent evaluations. | Fuller competitor scan before pitch claims. |
| E14 | Pooled dropout in app-based chronic-disease interventions ≈ 43% (17 studies); higher in observational studies. | Evidence | [Meyerowitz-Katz et al. 2020, JMIR](https://www.jmir.org/2020/9/e20283) | High | Heterogeneous studies; not specific to our conditions. | Design for retention; measure in capstone. |
| E15 | Smartphone-only obesity apps give modest weight loss over 4–6 months; effect fades beyond 6 months; human behavioural support linked to better results. | Evidence | [Systematic review & meta-analysis 2025 – PubMed 40327853](https://pubmed.ncbi.nlm.nih.gov/40327853/) | Medium–High | Read via abstract/summary. | Challenges A8; consider M4. |
| E16 | ChatGPT gives reasonably accurate *general* dietary advice for non-communicable diseases, but accuracy drops for complex, customised cases; studies of generated meal plans report calorie deviations and contraindicated foods. | Evidence | [Nutrients 2024 – PMC10892804](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10892804/); [PubMed 39060542](https://pubmed.ncbi.nlm.nih.gov/39060542/) | Medium | Hypothetical patients; older model versions. | Justifies rule layer (RAI-1/2); ChatGPT = real competitor. |
| E17 | DGE food-based dietary guidelines (March 2024): for healthy adults 18–65, >¾ plant-based and <¼ animal foods; DGE Ernährungskreis. | Evidence | [DGE Infoblatt Ernährungskreis 2024](https://www.dge.de/fileadmin/dok/gesunde-ernaehrung/ernaehrungsempfehlung/kreis/Infoblatt-DGE-Ernaehrungskreis-2024.pdf) | High | For **healthy** adults, not condition-specific. | Base layer of RAG corpus. |
| E18 | Oviva Direkt für Adipositas: mean weight reduction 3.2% after 12 weeks in a TU Munich study. | Evidence (to verify) | Search summary of [Oviva press release 2023](https://oviva.com/global/wp-content/uploads/2023/07/20230703-Pressemitteilung-Oviva-Direkt-fur-Adipositas-final.pdf) | Low–Medium | Manufacturer source. | Possible benchmark; verify before quoting. |
| A1 | Newly diagnosed people abandon lifestyle changes within weeks because generic plans ignore their condition, culture and daily life. | Assumption | Team pitch | Low | Core problem claim, untested. | **Top discovery question Q1.** |
| A2 | Meals from the user's home cuisine increase adherence vs. generic "healthy" meals. | Assumption | Team pitch | Low | — | Interview + prototype test. |
| A3 | Users trust and act on recommendations more when each one shows a "why" with an official source. | Assumption | Team pitch | Low | — | Prototype comprehension test. |
| A4 | One shared core (profile + safety rules + plan engine) can serve 5 conditions with condition-specific rule sets. | Assumption | Team decision rationale | Medium | Conditions co-occur (e.g. PCOS + obesity + prediabetes); rule conflicts possible. | Dietitian review of rule matrix. |
| A5 | Someone will pay (user, insurer, employer or clinic). | Assumption | — | Low | No buyer evidence yet. | Business-model interview questions. |
| A6 | Food-photo assessment can be accurate enough to be useful without misleading users. | Assumption | Team transcript | Low | Portion size and hidden ingredients are hard to see. | Deferred (see D3). |
| A7 | Users will do a short daily check-in for several weeks. | Assumption | Team pitch | Low | Check-in fatigue is common in tracking apps. | Prototype + interview. |
| A8 | A fully automated coach (no human contact) can sustain adherence for 4+ weeks. | Assumption | Module 02 | Low | Challenged by E15. | EX-1 / EX-2; watch M4. |
| D1 | Product vision: any lifestyle disorder. Capstone scope: PCOS, hypothyroidism, MASLD (fatty liver), type 2 diabetes/prediabetes, obesity. Hypertension deferred. | Decision | Team, 11 Dec 2026 | — | Broad for 4 weeks. | Revisit if research shows one condition dominates value. |
| D2 | MetaboFit **recommends**; it never diagnoses, changes medication, or replaces the doctor. Rule-based safety layer overrides any AI output. | Decision | Responsible-AI review, Module 01 | — | — | Revisit only with clinical partner. |
| D3 | Food-photo checking is deferred to "Later"; not part of discovery prototype. | Decision | Responsible-AI review, Module 01 | — | Users may expect it (transcript). | Revisit if research shows it is the main pull. |
| D4 | Prototype M3 (adaptive AI coach) with M2 (static plan, no explanation) as built-in comparison; pair with problem interviews. | Decision | Discovery synthesis, Module 02 | — | All evidence secondary so far. | Reframe if EX-1 fails threshold. |
| D5 | Default check-in asks about meals followed, energy and steps; **no mandatory weight or calorie entry**. | Decision | Module 02 (E3, RAI-3) | — | Weight progress still matters for MASLD/obesity (E6). | Clinician review (EX-3). |
| D8 | Capstone build = evaluated MVP core (safety layer, culture-aware recommender baseline → improved, cited explanations, demo); adaptation loop, reminders, pilot = Next. | Decision | [05-roadmap/mvp-brief.md](05-roadmap/mvp-brief.md) | — | Pre-interview | Revisit after research readout |
| D9 | Fallback if LLM assembly fails G1 or capacity: deterministic week assembly. | Decision | [05-roadmap/roadmap.md](05-roadmap/roadmap.md) | — | — | End of capstone week 2 |
| R1… | *Real interview records, anonymised (P1, P2…).* | Evidence | [TEAM TO FILL] | — | — | Module 04 |
| X1… | *Expert (clinician/dietitian) review records.* | Expert interpretation | [TEAM TO FILL] | — | One expert | Module 04 EX-3 |
| S1, S2 | Synthetic rehearsal interviews (Persona A, Persona C) used to revise the interview guide. | **Synthetic** | [04-research/synthetic-rehearsal.md](04-research/synthetic-rehearsal.md), Dec 2026 | **None as evidence** | Reflects the team's own persona assumptions | Never cite as support |
| D6 | Interview guide v2 replaces v1: no leading, intention or payment questions; explanation use is observed, not asked about. | Decision | Module 04 rehearsal review | — | — | Pilot with 1 real participant |
| D7 | Provisional direction for Module 05: the core MVP feature is safe, culture-aware plan generation with sourced explanations; daily adaptation stays "Next" until H1/H3 evidence. | Decision (provisional) | [04-research/research-readout.md](04-research/research-readout.md) | — | Pre-research | Revisit after interviews |

## Contradiction Log

| Evidence IDs | Tension or contradiction | Possible explanation | What would distinguish it? |
|---|---|---|---|
| E2 vs. pitch | Guideline recommends no specific PCOS diet; pitch promises a condition-specific meal plan. | Value may lie in *adherence and fit*, not a special diet. | Ask dietitian what "condition-aware" should mean in practice. |
| E3 vs. A1/A7 | Calorie targets and daily food logging may harm people with disordered eating, who are over-represented in PCOS. | Same features that help adherence can trigger harm. | ED screen + test non-calorie framing in prototype. |
| D1 vs. course gate | Five conditions vs. "one testable journey". | Shared journey, condition as a profile setting. | Check whether interviews show a shared post-diagnosis journey across conditions. |
| E15 vs. A8 / M3 | Human support improves app results, but MetaboFit is automated. | Automation may work for some segments (A: Searcher) and fail for others (C: Restart Cycler). | Interviews: what kept people going in the past, a person or a plan? |
| E12 vs. "unlike generic apps" | Evidence-based obesity apps already exist and are reimbursed. | Our differentiation is multi-condition + culture + sourced explanation, not "first". | Do interviewees with obesity know or use DiGAs? |
| E16 vs. AI value | ChatGPT already gives OK general advice for free. | Value must come from safety, adaptation and fit. | EX-2: does the explained, adapted plan beat a plain plan? |


## Opportunity Portfolio

Full version: [02-discovery/opportunity-portfolio.md](02-discovery/opportunity-portfolio.md)

| Opportunity | User and job | Mechanism | Evidence IDs | Key assumption | Simpler alternative | Cheapest useful test |
|---|---|---|---|---|---|---|
| **M3 Adaptive AI coach** (selected) | Newly diagnosed: "tell me what fits me and keep me going" | LLM + recommender within a rule safety layer; adapts from check-ins; RAG explanations | E2, E6, E14, E16, E17 | A1, A3, A7, A8 | M2 static library | EX-1 interviews + EX-2 prototype comparison |
| M2 Static plan library | Same | Rules choose dietitian-written plans | E2, E17 | Fit > adaptation | M0 current | Same prototype, comparison view |
| M4 Hybrid with dietitian | Restart Cycler: accountability | M3 + human check-ins | E15 | Human contact is affordable | M2 + dietitian | Clinician interview on effort |
| M5 Doctor checkpoint | All: prepare for follow-up | Pre-visit summary + reminders | E11 | Doctor visit motivates | Calendar reminder | Interview Q5 |
| M6 Family plan | Family-Kitchen Juggler | Household meal plan with per-person tweaks | A2 | Household cooking is the bottleneck | Recipe swaps | Interview: who cooks? |

## Discovery Recommendation

- **Decision:** Prototype (conditional, as a research instrument paired with problem interviews), D4.
- **Recommended opportunity:** M3 adaptive post-diagnosis coach, one shared journey; demo profiles PCOS (primary) and prediabetes + MASLD.
- **Evidence supporting the recommendation:** Lifestyle is first-line (E2, E6); generic tools lose users (E14) and generic LLM plans have safety errors (E16); no multi-condition, culture-aware, source-explaining competitor found (E12, E13, snapshot).
- **Strongest contradictory evidence:** E15 (human support matters more than app-only), E12 (reimbursed obesity apps exist).
- **Evidence that would change the recommendation:** <half of interviewees name fit as a barrier → reframe to M4/M5; journeys differ by condition → PCOS-only (C3); clinician can't approve rules → drop condition or stop.
