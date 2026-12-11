# Connect Research to Data Strategy

Qualitative research explains behaviour and meaning in context. Product data
shows what happens across repeated use. A useful data strategy connects both to
the same product hypothesis without pretending that one method can answer every
question.

Use the [measurement-plan template](../templates/measurement-plan.md) to keep
outcomes, definitions, instrumentation, privacy, and interpretation risks in
one place.

![A model output becomes useful only when the product maps it to a decision](../assets/google-model-output-decision.png)

*A score, ranking, class, or generated answer creates value only when a person
or workflow can use it to make a better decision or complete a meaningful
task.*

Source: Google, [Framing an ML Problem](https://developers.google.com/machine-learning/problem-framing/ml-framing), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Map Questions to Evidence

| Product question | Qualitative evidence | Product measure | Decision use |
|---|---|---|---|
| Can users complete the core task? | Observed success, errors, and recovery | Completion and abandonment | Improve or rethink the flow |
| Do users understand the output? | Interpretation and confidence probes | Correction, retry, or help use | Improve explanation and controls |
| Does the product create value? | Behaviour change and consequence | Outcome proxy linked to the job | Continue, change, or stop investment |
| Are failures acceptable? | Severity and user response | Error type, frequency, and affected segment | Set thresholds and safeguards |

Do not select metrics because they are easy to instrument. Each measure should
connect to a product decision and known limitation.

## Build an Outcome Chain

```mermaid
flowchart LR
    Problem[User problem] --> Capability[Product capability]
    Capability --> Behaviour[Behaviour change]
    Behaviour --> UserOutcome[User outcome]
    UserOutcome --> BusinessOutcome[Business or operational outcome]
    Capability --> Guardrail[Quality and risk guardrails]
```

Metrics at different points answer different questions. Interaction measures
can show that a feature is used without showing that the user's underlying
outcome improved.

| Measure type | Example question | Main risk |
|---|---|---|
| Leading behaviour | Are people reaching and attempting the core task? | Activity may not create value. |
| User outcome | Is the underlying job completed better? | Outcome may be influenced by outside factors. |
| Business or operational | Does the change create sustainable organisational value? | Efficiency can shift cost or risk elsewhere. |
| System quality | Does the capability meet task-relevant performance? | Offline quality may not predict product use. |
| Guardrail | Which unacceptable consequence must remain below a threshold? | Aggregate metrics can hide affected segments. |

## Define the Measurement Plan

For each measure, record:

- definition and unit;
- event or data source;
- user or segment boundary;
- numerator and denominator where relevant;
- interpretation and likely confounders;
- owner and review trigger;
- privacy, retention, and access constraints.

Sample size and statistical method depend on the decision, expected effect,
variance, and study design. Do not ask an AI assistant to invent a universal
sample size. Obtain analytical support when the decision requires statistical
inference.

## Create a Reusable Research Assistant

Instead of a vendor-specific custom bot, write reusable project instructions
that can be supplied to an approved AI tool:

> Support product-research preparation and synthesis. Keep direct evidence,
> participant statements, researcher interpretation, product data, external
> research, and synthetic material separate. Preserve record IDs. Never invent
> quotations, participant details, prevalence, or causal claims. Flag privacy
> risks and unsupported conclusions. Remind the team when real-user research or
> specialist analysis is required.

Test the instructions with one known evidence set. Check whether the assistant
preserves contradictions and refuses to fill missing information.

The assistant is a workflow control, not a new source. Its quality should be
tested whenever instructions, models, tools, or source formats change.

## Close the Research Loop

Update the evidence ledger and classify each major assumption as supported,
weakened, unresolved, or invalidated. Record the product changes and the
evidence that caused them.

## Deliverable

Produce a measurement plan, reusable research-assistant instructions, updated
evidence ledger, and recommendation for the product direction entering Module
05.

## Check Your Understanding

1. Why is task completion not automatically a user outcome?
2. What is the difference between a target and a guardrail?
3. Why should a research assistant be tested with a known evidence set?

<details>
<summary>Show solution</summary>

1. A person may complete the interface task without making better progress on
   the real-world job or consequence.
2. A target describes desired improvement; a guardrail defines a condition the
   product must not violate while pursuing it.
3. Known records reveal whether the assistant preserves IDs, contradictions,
   labels, and uncertainty instead of producing a merely fluent summary.

</details>

## References

- [Google: Framing an ML problem](https://developers.google.com/machine-learning/problem-framing/ml-framing)
- [GOV.UK Service Manual: Measuring the success of your service](https://www.gov.uk/service-manual/measuring-success/measuring-the-success-of-your-service)
