# Prototype from a Reference

Sketches, wireframes, screenshots, and existing interfaces can communicate
structure that would be cumbersome to describe. A reference should guide the
prototype, not silently import another product's assumptions or identity.

## References Carry Hidden Decisions

A screenshot shows an outcome, not the reasoning behind it. It may encode a
different audience, business model, data policy, platform constraint, design
system, or accessibility standard. Treat each visible pattern as a candidate
decision to inspect.

| Reference type | Useful for | Main risk |
|---|---|---|
| Team sketch | Intent, rough flow, and priorities | Ambiguous behaviour and missing states |
| Existing product screenshot | Familiar patterns and information density | Copying another product's assumptions or identity |
| Current internal interface | Preserving necessary workflow and terminology | Carrying forward known usability and policy problems |
| Design-system example | Component behaviour and consistency | Using components without the surrounding rules |
| AI-generated concept | Expanding possible structures | Treating visual plausibility as research evidence |

## Select a Responsible Reference

Use material that the team owns, may share, or may legally analyse. Remove
personal data, confidential information, customer names, and credentials.
Avoid uploading proprietary interfaces to external services without
authorization.

Record:

- the source and permission status;
- what should be retained;
- what problem the reference does not solve;
- which product assumptions must not be copied;
- accessibility or usability issues already visible.

## Analyse Before Rebuilding

Attach the image and ask the prototyping tool to describe its structure before
generating changes.

> Analyse this interface as a reference. Identify information hierarchy,
> navigation, primary actions, interaction states, and likely accessibility or
> usability concerns. Do not rebuild it yet. Distinguish direct observations
> from interpretation and ask about missing product context.

Review the analysis. Correct false assumptions, then provide the target user,
task, content, and constraints from the prototype brief.

Keep the analysis at two levels:

- **Observation:** visible structure, text, control, hierarchy, state, or
  relationship.
- **Interpretation:** likely purpose, user expectation, design rationale, or
  problem.

An interpretation can guide a question, but it should not be recorded as a fact
about the original product.

## Rebuild the Intent, Not the Surface

Request a new implementation that preserves only the justified structural
choices. Define:

- the primary task and call to action;
- content priority and information density;
- component behaviour and validation;
- mobile and desktop requirements;
- loading, empty, error, and success states;
- visual direction or design-system constraints.

Avoid vague requests for "modern cards," decorative animation, or ornamental
styling unless those qualities affect the research question.

## Compare and Iterate

Evaluate the generated version against the brief and reference:

| Question | Finding | Change required |
|---|---|---|
| What became clearer? |  |  |
| What important structure was lost? |  |  |
| What was copied without justification? |  |  |
| Which state or interaction is still missing? |  |  |
| What remains untestable? |  |  |

## Deliverable

Produce a revised prototype and a short reference-decision record explaining
what the team retained, changed, and rejected.

## Quality Review

- The source and sharing permission are recorded.
- No confidential, personal, or identifying information was uploaded.
- Retained patterns support the target user's task.
- Product content and identity are original.
- Accessibility and failure states were reassessed rather than copied.
- The reference-decision record explains material changes.

## Check Your Understanding

1. Why should an AI assistant analyse a reference before rebuilding it?
2. What is the difference between an observation and an interpretation?
3. When should a reference not be uploaded to an external tool?

<details>
<summary>Show solution</summary>

1. Separating analysis from generation exposes assumptions and lets the team
   choose which structural decisions are relevant before code or design creates
   attachment.
2. An observation is directly visible; an interpretation proposes what it
   means or why it exists.
3. When ownership, confidentiality, personal data, client restrictions, or tool
   approval do not permit sharing.

</details>

## References

- [Lovable: Dashboard and attachments](https://docs.lovable.dev/introduction/dashboard-overview)
- [Lovable: Design guidance](https://docs.lovable.dev/features/design-guidance)
