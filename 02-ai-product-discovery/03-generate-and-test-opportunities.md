# Generate and Test Opportunities

Discovery expands the solution space before narrowing it. Generate multiple
ways to address the problem, then compare them against user value, evidence,
feasibility, risk, and the current alternative.

![The Design Council Double Diamond](../assets/design-council-double-diamond.png)

Source: [Design Council, The Double Diamond](https://www.designcouncil.org.uk/our-resources/the-double-diamond/), licensed under CC BY 4.0.

The second diamond is not permission to brainstorm features without evidence.
It expands possible mechanisms for an approved opportunity, then narrows them
through explicit criteria and tests.

## Frame Opportunity Questions

Turn the strongest pain-point patterns into open prompts:

> How might we help [specific user] make progress on [job] when [constraint],
> while preserving [important trust, control, or responsible-AI condition]?

Check that the question does not contain the solution. Write separate questions
for materially different user groups or contexts.

## Generate Alternatives

Create alternatives across at least these categories:

1. Improve the current process without new technology.
2. Provide guidance, visibility, or decision support.
3. Automate a narrow, reversible step.
4. Use AI to augment a human task.
5. Redesign the workflow so the original task becomes unnecessary.

Use AI to widen the option set, not to choose the answer:

> Generate distinct responses to this opportunity question. Include a no-build
> process improvement, a rules-based option, an AI-assisted option, and a
> workflow redesign. For each, state the mechanism, key assumption, likely
> benefit, failure mode, and cheapest useful test. Avoid feature variations
> that depend on the same underlying idea.

![Stanford d.school ideation guidance](../assets/stanford-how-to-ideate.png)

*Separate generation from evaluation. Early criticism narrows the solution
space before materially different mechanisms have been considered.*

Source: [Stanford d.school, Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg), selected page, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Compare Mechanisms, Not Cosmetic Variants

Three differently styled chat interfaces are one mechanism. A useful portfolio
contains alternatives that change how value is created.

```mermaid
flowchart TD
    Need[Evidence-backed need]
    Need --> Simpler[Simpler and non-AI responses]
    Need --> AI[AI-enabled responses]
    Simpler --> Process[Process or policy change]
    Simpler --> Guidance[Guidance or visibility]
    Simpler --> Rules[Rules-based support]
    Simpler --> Redesign[Remove or redesign the task]
    AI --> AIAssist[AI-assisted judgement]
    AI --> Automation[Bounded automation]
```

For every mechanism, ask who does the work, what information it requires, what
happens when it fails, and why a user would adopt it instead of the current
alternative.

## Compare Existing and Proposed Options

Research direct competitors, substitutes, manual workflows, and internal
solutions. Verify company, product, pricing, and capability claims using current
sources. Record the date and source rather than relying on generated summaries.

| Option | User value | Supporting evidence | Feasibility | Risk | Differentiation | Test |
|---|---|---|---|---|---|---|
| Current alternative |  |  |  |  |  |  |
| Simpler option |  |  |  |  |  |  |
| AI-enabled option |  |  |  |  |  |  |

## Design Validation Experiments

Choose experiments that can change the decision. Examples include:

- a problem interview about current behaviour;
- a concierge or manual simulation;
- a comprehension test with a sketch;
- a prototype task measuring completion and confusion;
- a technical spike for the highest-risk capability;
- a data audit for availability, rights, and representativeness.

Specify the assumption, method, participants or data, observable result, and
decision threshold before running the experiment.

### Build an Experiment Card

| Element | Question |
|---|---|
| Assumption | What must be true for this mechanism to work? |
| Riskiest consequence | What happens if the assumption is wrong? |
| Method | What is the smallest credible way to obtain evidence? |
| Sample or data | Whose behaviour or which system evidence matters? |
| Threshold | What result supports, weakens, or stops the option? |
| Limitation | What will the test still not tell us? |

Avoid vanity experiments that can only produce positive feedback. A useful
experiment creates a real possibility that the team will not proceed.

## Deliverable

Produce a short opportunity portfolio and recommend one concept for
prototyping. Keep at least one simpler alternative available for comparison.

## Check Your Understanding

1. Why are three interface variations not necessarily three concepts?
2. What makes a discovery experiment falsifiable?
3. Why should the current alternative appear in the comparison?

<details>
<summary>Show solution</summary>

1. They may rely on the same value mechanism and differ only in presentation.
2. It defines an assumption, observable evidence, and a threshold that can
   weaken or stop the option before results are known.
3. Users already tolerate or choose it; the new product must create enough
   additional value to justify switching, cost, and risk.

</details>

## References

- [Design Council: Framework for Innovation](https://www.designcouncil.org.uk/our-resources/framework-for-innovation/)
- [Stanford d.school: Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg)
