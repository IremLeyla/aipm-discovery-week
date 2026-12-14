# Team Charter – MetaboFit

*Template: [team-charter.md](../../templates/team-charter.md). Revise when the direction or an owner changes.*

## Product Direction

- **Working title:** MetaboFit – adaptive lifestyle coach after diagnosis
- **Problem statement:** Adults newly diagnosed with a lifestyle-related condition (PCOS, hypothyroidism, fatty liver/MASLD, type 2 diabetes/prediabetes, obesity) struggle to turn "change your lifestyle" into daily meals and movement that fit their condition, culture and schedule. As a result they give up within weeks and show no improvement at the next check-up.
- **Primary user or stakeholder:** Newly diagnosed adults (≤12 months) in Germany; secondary: their treating doctor/dietitian.
- **First discovery decision:** Is "no fitting, adaptive plan" the real reason people stop (A1), and is the post-diagnosis journey similar enough across the 5 conditions to share one product core (A4)?
- **Primary evidence source available now:** Public guidelines and WHO data (E1–E9); people with these conditions in our network; one clinician/dietitian contact.
- **Constraint the team must not ignore:** MetaboFit handles sensitive health data and gives health-related recommendations. It must never diagnose, change medication, or override the doctor (D2).

## Team

| Person | Relevant skills | Responsibilities | Learning goal |
|---|---|---|---|
| [TEAM TO FILL – Member 1] |  | e.g. Research lead (interviews, evidence ledger) |  |
| [TEAM TO FILL – Member 2] |  | e.g. Responsible-AI & safety lead (rule matrix, clinician contact) |  |
| [TEAM TO FILL – Member 3] |  | e.g. Prototype lead (Lovable build, states) |  |
| [TEAM TO FILL – Member 4] |  | e.g. Data/feasibility lead (Food.com, USDA, RAG sources) |  |

*PM role rotates weekly in the capstone (see [capstone requirements](../../07-capstone-requirements.md)).*

## Decision Rights

| Decision | Recommends | Must be consulted | Final owner |
|---|---|---|---|
| Product direction | Research lead | Whole team | Weekly PM |
| Research approach | Research lead | Safety lead (consent, health data) | Research lead |
| Prototype scope | Prototype lead | Research lead (learning question) | Weekly PM |
| Responsible-AI escalation | Anyone | Clinician/dietitian contact | Safety lead. **Any member can veto a feature on safety grounds until reviewed.** |
| MVP and roadmap | Weekly PM | Whole team + clinician for medical content | Team consensus; PM breaks ties |

## Working Agreement

- **Decision method:** Consent-based ("any strong objection?"). If unresolved after one round, the decision owner decides and records the dissent.
- **Decision owner:** See table above.
- **Working-file location:** This repo, [`deliverables/`](../)
- **Evidence-log location:** [`deliverables/evidence-ledger.md`](../evidence-ledger.md)
- **Communication channel:** [TEAM TO FILL, e.g. Slack/WhatsApp group]
- **How blocked work is surfaced:** Posted in the channel the same day, with the owner and what is needed to unblock it.
- **How disagreement is recorded:** In the "Contradictions and Decisions" table of the relevant artifact.
- **How consequential AI suggestions are reviewed:** A second team member checks every AI-generated claim before it enters a deliverable. Logged in [`ai-collaboration-log.md`](../ai-collaboration-log.md).

## Known Gaps

- **Missing expertise:** Clinical nutrition (partly covered by the dietitian contact), EU medical-device and GDPR law (no access yet).
- **Missing user or stakeholder access:** Payers (insurers, employers); people outside our cultural networks.
- **Missing data or tools:** Nutrient data for German, Turkish and Indian home dishes; licence check for Food.com.
- **Support required:** Coach feedback on the health-data consent approach before interviews.

## Review Trigger

Revisit this charter if research shows the 5 conditions need separate journeys (fallback C3), if the clinician contact is unavailable, or if a member's role changes.
