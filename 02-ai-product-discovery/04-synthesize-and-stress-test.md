# Synthesize and Stress-Test

The synthesis should help a decision maker understand what the team learned,
what remains uncertain, and why one concept deserves the next test. It should
not hide weak evidence behind a polished narrative.

## Synthesis Is Interpretation

Synthesis combines separate observations into a useful explanation. It is not
automatic truth. Preserve the path from raw material to the interpretation:

```mermaid
flowchart LR
    Records[Source records] --> Patterns[Patterns and contradictions]
    Patterns --> Insight[Interpretation or insight]
    Insight --> Opportunity[Opportunity]
    Opportunity --> Decision[Prototype, research, reframe, or stop]
```

An insight should connect evidence to a product implication:

> We observed [pattern and evidence IDs]. This may mean [interpretation],
> because [reasoning]. If true, [product implication]. We still need to test
> [uncertainty or alternative explanation].

![Affinity diagramming process](../assets/affinity-diagram.png)

*Affinity diagramming helps a group move from individual observations to
patterns. The group must still preserve source records, contradictions, and
minority experiences.*

Source: [Interaction Design Foundation, Affinity Diagrams](https://ixdf.org/literature/topics/affinity-diagrams), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Build the Discovery Synthesis

Organize the synthesis around:

1. **Decision:** what decision the discovery work supports.
2. **Users and context:** whose problem is being considered and when it occurs.
3. **Evidence:** observed patterns, contradictions, and source quality.
4. **Opportunity:** the change in user outcome the team wants to test.
5. **Alternatives:** current, simpler, and AI-enabled responses considered.
6. **Risks:** the assumptions that could invalidate the direction.
7. **Recommendation:** what to prototype and what the prototype must teach.

Create a separate appendix for detailed AI-generated material. Only verified or
clearly labelled content belongs in the main decision document.

### Weight Evidence, Not Volume

Ten generated personas do not outweigh one relevant observed workflow. Review:

- relevance to the target user and context;
- directness of the behaviour or consequence observed;
- independence of the sources;
- recency and known limitations;
- contradictory or negative cases; and
- whether the evidence could realistically support the conclusion.

Do not turn qualitative records into percentages unless the study design
supports that calculation.

## Stress-Test the Direction

Review the proposed concept from several perspectives:

- a user who does not trust or want the change;
- an operator who must handle failures;
- an affected person who is not the direct user;
- a finance or procurement stakeholder;
- a privacy, security, or legal reviewer;
- a technical lead responsible for maintaining the product;
- a decision maker who prefers the current alternative.

Ask an AI assistant to generate questions from these perspectives, then answer
only with available evidence.

> Act as a critical review panel. Ask the hardest questions about user need,
> adoption, alternatives, data, feasibility, responsible AI, and business
> value. Do not answer the questions or invent evidence. Rank them by how much
> the answer could change the product decision.

## Recommendation Format

Choose one recommendation:

- **Prototype:** sufficient evidence supports a focused test.
- **Research first:** the problem may matter, but a central uncertainty cannot
  be tested through a prototype yet.
- **Reframe:** evidence supports a different user, problem, or mechanism.
- **Stop:** the opportunity is weak, disproportionate, or inaccessible.

Document the evidence that would trigger a different recommendation.

## Write a Decision Memo

Use the [evidence-ledger template](../templates/evidence-ledger.md) to preserve
the opportunity portfolio and recommendation. The memo should be readable by a
decision maker who did not attend the research sessions. It should explain the
decision, not reproduce every activity.

## Deliverable

Produce a concise discovery synthesis, updated evidence ledger, and prototype
brief containing the target user, task, learning question, core flow, necessary
states, responsible-AI constraints, and explicit non-goals.

## Quality Gate

- Conclusions trace to sources or labelled inference.
- Contradictory evidence remains visible.
- The selected concept is compared with a simpler alternative.
- The prototype has one primary learning question.
- The team can explain what would cause it to stop or change direction.

## Check Your Understanding

1. Why is synthesis not the same as summarisation?
2. What is the danger of counting generated or repeated statements as evidence?
3. When should a team recommend research before prototyping?

<details>
<summary>Show solution</summary>

1. Summarisation condenses material; synthesis interprets relationships and
   implications while preserving the reasoning and uncertainty.
2. Repetition can create false confidence even when all statements originate
   from one weak or synthetic source.
3. When the central uncertainty concerns the problem, context, affected group,
   data rights, or another question a prototype cannot credibly answer.

</details>

## References

- [Interaction Design Foundation: Affinity Diagrams](https://ixdf.org/literature/topics/affinity-diagrams)
- [GOV.UK Service Manual: Sharing user research findings](https://www.gov.uk/service-manual/user-research/sharing-user-research-findings)
