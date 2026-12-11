# Define the MVP and Outcomes

An MVP is the smallest coherent product that can test the central value
hypothesis with the available evidence and capacity. It is not the first group
of features that fits into a deadline.

Use the [MVP and roadmap template](../templates/mvp-roadmap.md) to preserve the
hypothesis, scope decisions, outcomes, guardrails, and later roadmap changes.

## MVP Is an Evidence Strategy

| Artifact or stage | Main purpose | Operational reality |
|---|---|---|
| Prototype | Learn about an experience or concept | May simulate capabilities and data |
| Technical proof of concept | Reduce one feasibility uncertainty | Works under bounded test conditions |
| Pilot | Observe a real workflow with controlled users and risk | Limited but operational capability |
| MVP | Test the end-to-end value mechanism with measurement | Smallest coherent product that genuinely delivers the value path |
| Full product direction | Serve broader needs sustainably | Wider scope, operations, governance, and scale |

Calling a prototype an MVP can hide missing data, integration, security,
support, measurement, and operating responsibilities.

![Policy, programme, project, outputs, and outcomes](../assets/govuk-policy-to-outcomes.jpg)

*Projects produce outputs that contribute to outcomes. Product scope should
remain connected to the wider objective that justified the investment.*

Source: [HM Treasury, The Green Book 2026, Figure 2](https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government/the-green-book-2026), available under the [Open Government Licence 3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Consolidate the Evidence

Bring forward:

- product hypothesis and target user;
- current alternative;
- validated and weakened assumptions;
- prototype and research findings;
- responsible-AI constraints;
- technical or data evidence;
- business and operational expectations;
- available team capacity and skills.

State which important questions remain unresolved. The roadmap should not hide
them behind delivery language.

## Write the MVP Hypothesis

> If [specific user] can [capability] in [context], then [observable user or
> business outcome] will change because [mechanism]. We will reconsider this
> direction if [threshold or disconfirming evidence].

Define a baseline so the team can compare the proposed change with the current
process, simpler automation, or no-build option.

## Select the Smallest Coherent Value Test

Identify the minimum end-to-end journey required to expose the value
mechanism. Include supporting features only when they are necessary for the
journey, safe operation, or reliable learning.

| Candidate component | Necessary for value test? | Evidence | Risk if omitted | Decision |
|---|---|---|---|---|
|  |  |  |  | Include / defer / remove |

Avoid including a feature merely because the prototyping tool generated it.
Every included component should trace to a user need, control, or measurement
requirement.

### Cut Scope Without Breaking the Test

Remove or defer:

- secondary users and journeys that do not affect the central mechanism;
- customisation that does not change the research outcome;
- integrations that can be represented by a safe bounded process;
- automation where manual fulfilment can test value first; and
- reporting or administration that is unnecessary for the bounded operation.

Do not remove authentication, consent, human review, accessibility, evaluation,
or failure handling when they are necessary for safe and credible learning.

## Define Outcomes and Guardrails

Use a layered measurement set:

- **User outcome:** progress on the underlying job.
- **Product behaviour:** completion, adoption, retention, or correction.
- **Business or operational outcome:** value capture, capacity, quality, or
  reduced risk.
- **System quality:** task-relevant model or technical performance.
- **Guardrail:** privacy, fairness, safety, reliability, cost, or human-control
  threshold that must not be crossed.

Specify owner, baseline, target or decision threshold, segment, data source,
and review trigger.

## AI Review

> Challenge this MVP scope. Identify components that do not contribute to the
> value test, missing controls or measurement, dependencies hidden by the
> prototype, and a smaller credible alternative. Do not estimate effort without
> the team's technical input.

## Deliverable

Produce an MVP brief containing the hypothesis, end-to-end journey, included
and excluded scope, outcomes, guardrails, evidence links, and open questions.

## Check Your Understanding

1. Why is an MVP not simply a low-quality first release?
2. When can manual fulfilment belong in an MVP test?
3. Which supporting work should not be cut merely because users do not see it?

<details>
<summary>Show solution</summary>

1. It is deliberately small but must still deliver and measure a coherent value
   path under responsible operating conditions.
2. When it lets the team test demand or workflow value before investing in
   automation, and the manual process is disclosed and safe.
3. Necessary security, accessibility, evaluation, data governance, human
   oversight, integration, monitoring, and recovery work.

</details>

## References

- [Atlassian: Minimum Viable Product](https://www.atlassian.com/agile/product-management/minimum-viable-product)
- [HM Treasury: The Green Book 2026](https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government/the-green-book-2026)
