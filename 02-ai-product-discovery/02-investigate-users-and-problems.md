# Investigate Users and Problems

Personas and pain-point maps are useful only when they organize evidence. AI
can help create provisional structures and research questions, but it cannot
observe a workflow or know what a user feels without supporting data.

## Use the Right Model for the Question

| Artifact | What it models | Use it to decide | Common misuse |
|---|---|---|---|
| Behavioural segment or persona | A meaningful pattern across people | Whose needs or constraints differ enough to affect the product? | Writing a fictional biography with invented details |
| Job to be done | Progress sought in a situation | What outcome is the person trying to achieve? | Restating a feature request as a need |
| Experience map | A broader journey across channels and actors | Where does friction or uncertainty occur? | Mapping only the proposed product screens |
| User flow | Steps inside a specific interaction | How should a task work in the prototype? | Treating the interface path as the whole experience |

These artifacts may describe the same people from different angles. Do not
create all of them automatically; choose the one that supports the current
decision.

## Map the Experience

![GOV.UK experience map worksheet](../assets/govuk-experience-map.png)

Source: [GOV.UK Service Manual, Researching user experiences](https://www.gov.uk/service-manual/user-research/researching-user-experiences).

Describe the current experience across meaningful stages. For each stage,
capture:

- what the person is trying to achieve;
- what they do and which tools they use;
- what they see, hear, or receive;
- friction, workarounds, delays, and risk;
- evidence IDs supporting the observation;
- questions that remain open.

Do not fill gaps with invented emotions. Mark them as research questions.

For each finding, preserve both the source and the scope. "Three support tickets
describe duplicate entry" is evidence. "All users hate forms" is an unsupported
generalisation.

## Build Provisional Personas

Create the smallest number of behavioural groups needed to explain meaningful
differences. A useful provisional persona includes:

- context and responsibility;
- job to be done;
- current behaviour and alternative;
- constraints and decision criteria;
- evidence supporting the pattern;
- assumptions that require validation.

Demographics belong only when they affect the behaviour or product decision.
A plausible narrative without traceable evidence is not a persona.

## Identify Pain-Point Patterns

Group observations by underlying cause rather than wording. Distinguish:

- **functional pain:** difficulty completing the task;
- **emotional or trust concern:** uncertainty, loss of control, or perceived
  risk;
- **social or organisational constraint:** policy, status, ownership, or
  coordination;
- **workaround cost:** time, money, error, rework, or missed opportunity.

Rank patterns by frequency, consequence, and confidence in the evidence.

### Move From Symptom to Underlying Friction

Ask what makes the observed behaviour reasonable in context.

| Surface signal | Possible underlying causes | Evidence needed |
|---|---|---|
| Users abandon before completion | Effort, uncertainty, missing information, lack of trust, external interruption | Session behaviour plus contextual research |
| People ask for an export | Reporting obligation, handoff, offline work, audit need | Observe the downstream workflow |
| Users request automation | Repetition, low decision value, staffing constraint, desire for consistency | Map task variability and failure consequence |

Do not choose one cause because it supports the preferred feature. Keep
competing explanations until evidence distinguishes them.

## Use AI for Synthesis

Provide anonymised notes and the evidence ledger.

> Cluster these observations into behavioural patterns. For each pattern,
> preserve the evidence IDs, include contradictory observations, and state the
> confidence level. Suggest provisional jobs to be done and research questions.
> Do not invent quotations, frequencies, or motivations.

Review the clusters manually. AI may merge distinct behaviours because their
language appears similar, or split one pattern into superficial categories.

## Deliverable

Produce an experience map, a small set of provisional personas or behavioural
segments, and a ranked pain-point hierarchy. Every material statement must
link to evidence or be labelled as an assumption.

## Quality Review

- Segments differ by behaviour, goal, constraint, or decision need.
- The experience map extends beyond the proposed interface where necessary.
- Pain points describe a consequence and context, not only frustration.
- Contradictory and minority experiences remain visible.
- Open questions are written where evidence is missing.

## Check Your Understanding

1. When is a persona unnecessary?
2. Why is an observed workaround useful discovery evidence?
3. What is wrong with converting every pain point directly into a feature?

<details>
<summary>Show solution</summary>

1. When one clearly defined behavioural group is sufficient or another artifact
   answers the decision better, a persona adds little value.
2. It shows how people already make progress under constraints and may reveal
   needs, trade-offs, and adoption barriers.
3. The same friction can have several causes and response mechanisms; jumping
   to a feature skips diagnosis and alternative exploration.

</details>

## References

- [GOV.UK Service Manual: Researching user experiences](https://www.gov.uk/service-manual/user-research/researching-user-experiences)
- [Nielsen Norman Group: Journey Mapping 101](https://www.nngroup.com/articles/journey-mapping-101/)
