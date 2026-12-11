# Calibrate the Product Context

AI-generated discovery work is only as useful as the context and evidence
provided to it. Begin by creating a compact product-context record that every
team member and tool will use consistently.

Use the [evidence-ledger template](../templates/evidence-ledger.md) throughout
this module. The context record and ledger are shared product artifacts, not
temporary prompt material.

## Context Is a Product Boundary

An AI assistant cannot know which parts of a conversation are current,
approved, confidential, or contradicted unless the team makes those boundaries
explicit. A useful context pack is:

- **bounded:** it contains only what the task requires;
- **sourced:** material claims link to an inspectable origin;
- **labelled:** evidence, inference, assumptions, and decisions remain distinct;
- **versioned:** changes to the product direction or evidence are recorded; and
- **safe to share:** sensitive information is removed or handled only in an
  approved environment.

More context is not always better. Irrelevant notes can dilute instructions,
hide contradictions, and increase privacy and cost exposure.

## Build the Context Record

Document:

- **Product direction:** the problem and proposed value, without implementation
  detail.
- **Primary user:** the specific group and context under investigation.
- **Current alternative:** how the user makes progress today.
- **Current evidence:** observations, interviews, support data, analytics,
  documents, or credible external sources.
- **Business context:** buyer, decision maker, value capture, and relevant
  constraints.
- **Responsible-AI boundaries:** sensitive data, affected groups, human
  oversight, and unacceptable uses.
- **Unknowns:** the assumptions most likely to change the product direction.

Use short statements and link each evidence claim to its source. Do not paste
confidential or personal data into an external AI tool.

## Calibrate the AI Assistant

Provide the context record and define the expected behaviour:

> Use only the context and sources supplied. Separate evidence, inference, and
> speculation. Ask when essential information is missing. Do not invent user
> quotes, market facts, competitors, or research results. When proposing an
> idea, state which assumption it depends on and what evidence would test it.

Ask the assistant to return:

1. A neutral summary of the product context.
2. Contradictions or ambiguities in the brief.
3. The five assumptions with the greatest decision impact.
4. Questions that require real user, market, technical, or legal evidence.

Compare its summary with the original brief. Correct distortions before using
the assistant for later activities.

## Create the Evidence Ledger

| ID | Claim | Type | Source | Confidence | Next action |
|---|---|---|---|---|---|
| E1 |  | Evidence / inference / assumption / decision |  |  |  |

Use stable IDs so later personas, pain points, ideas, prototype choices, and
roadmap items can trace back to the evidence ledger.

## Test the Calibration

Before asking for ideas, use three probes:

1. Ask the assistant to quote the evidence ID behind a material claim.
2. Introduce one explicit contradiction and check whether it preserves both
   sides.
3. Ask a question the context cannot answer and check whether it says what is
   missing rather than guessing.

| Failure | What it reveals | PM response |
|---|---|---|
| Invented source or quote | The tool is completing patterns rather than grounding claims | Reject the claim and tighten source rules. |
| Assumption restated as fact | Labels were lost during synthesis | Correct the record and require IDs in later outputs. |
| Old decision retained | The context has no version or clear authority | Mark the approved decision and superseded material. |
| Contradiction flattened | The prompt rewards a neat summary over uncertainty | Require negative cases and unresolved tensions. |
| Sensitive detail repeated | The supplied context was not appropriately minimised | Remove it and reassess tool and data use. |

## Deliverable

Produce one approved context record and evidence ledger. Record any AI summary
that the team corrected and explain why.

## Quality Gate

- The user and context are specific.
- The current alternative is explicit.
- Sources are inspectable.
- Unsupported claims are labelled as assumptions.
- The assistant has not been given sensitive data.
- The team agrees on the most important unknowns.

## Check Your Understanding

1. Why can adding more documents make an AI assistant less useful?
2. What is the value of a stable evidence ID?
3. What should the assistant do when the context cannot answer a question?

<details>
<summary>Show solution</summary>

1. Extra material can be irrelevant, contradictory, outdated, sensitive, or
   distracting, making the real authority and task harder to identify.
2. It lets later claims, artifacts, and decisions trace back to the original
   source and survive rewriting or summarisation.
3. It should identify the missing information and propose how to obtain it,
   rather than filling the gap with a plausible answer.

</details>

## References

- [GOV.UK Service Manual: Taking notes and recording user research sessions](https://www.gov.uk/service-manual/user-research/taking-notes-and-recording-user-research-sessions)
- [NIST AI RMF: Map](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
