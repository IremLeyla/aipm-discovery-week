# Estimate and Prioritize

Estimation supports comparison and capacity decisions under uncertainty. A
single precise number hides uncertainty; use ranges, assumptions, and
confidence appropriate to the available evidence.

Continue in the [delivery-plan template](../templates/delivery-plan.md). An
estimate should remain connected to its scope, completion evidence, owner, and
assumptions.

## Estimate, Forecast, and Commitment

| Term | Meaning | Example |
|---|---|---|
| Estimate | A reasoned range for effort, cost, or duration under stated assumptions | The work is likely between 8 and 13 person-days if the API is available. |
| Forecast | A probabilistic view of what may be completed given capacity and flow | The team expects most committed items to finish before the external review. |
| Commitment | An accountable promise made after considering scope, capacity, risk, and dependencies | The approved minimum scope will be ready for the regulatory deadline. |

Treating every estimate as a commitment encourages false precision and hidden
contingency.

## Establish the Estimation Context

Record:

- team and available capacity;
- relevant experience and skills gaps;
- definition of done;
- technical and external dependencies;
- quality, responsible-AI, and operational requirements;
- assumptions shared by all estimates.

Ask the people doing the work to estimate it. AI-generated estimates may expose
missing components but are not commitments.

## Choose an Estimation Method

- **Relative sizing:** compare items within the same backlog.
- **Analogous estimation:** use completed work with similar scope and context.
- **Three-point estimation:** record optimistic, most likely, and pessimistic
  outcomes for uncertain work.
- **Spike-based estimation:** resolve a bounded uncertainty before estimating
  the larger deliverable.

Record confidence and the main source of variance for every material estimate.

![Build-up of an anticipated final cost and confidence range](../assets/govuk-confidence-range.jpg)

*A central estimate, uncertainty, and risk allowance answer different
questions. Keeping them visible prevents one precise number from hiding the
optimistic-to-pessimistic range.*

Source: [Infrastructure and Projects Authority, Cost Estimating Guidance, Figure 11](https://www.gov.uk/government/publications/cost-estimating-guidance), available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

### Make Uncertainty Explainable

Do not widen a range without naming why. Typical drivers include:

- incomplete acceptance evidence;
- unfamiliar technology or domain;
- external data, provider, or approval dependency;
- integration or migration complexity;
- quality and responsible-AI thresholds still under definition; and
- limited comparable historical work.

Resolve the uncertainty when evidence is cheaper than carrying a large
contingency. Preserve the range when the uncertainty is inherent.

## Prioritize as a Decision

Apply eligibility gates before scoring. An item should not enter committed
scope when it lacks a required dependency, violates a guardrail, or cannot be
completed within the product boundary.

Compare eligible items using criteria linked to the product decision:

| Criterion | Evidence question |
|---|---|
| User value | Which outcome or pain point does this address? |
| Learning value | Which important uncertainty does this resolve? |
| Strategic contribution | Which objective does it advance? |
| Evidence strength | What supports the expected impact? |
| Effort and capacity | What range and confidence did the team provide? |
| Dependency and risk | What must happen first, and what could fail? |
| Responsible-AI impact | Which control, review, or affected group matters? |

Use a framework such as value versus effort, RICE, WSJF, or MoSCoW only when
its inputs fit the decision. A score supports discussion; it does not replace
judgement.

### Do Not Manufacture Numeric Confidence

RICE and similar frameworks are useful when their inputs have meaningful,
comparable definitions. They become misleading when reach, impact, confidence,
or effort are generated from intuition and multiplied into a precise-looking
score. Keep source, range, and confidence visible next to the result.

## Test Sensitivity

Change uncertain inputs and check whether the priority order changes. If a
small assumption change reverses the ranking, document the decision as fragile
and define the evidence required before commitment.

## Protect Capacity

Reserve capacity for integration, evaluation, accessibility, security,
documentation, review, and uncertainty. Do not treat these as optional work
after feature estimates are complete.

## Deliverable

Produce a prioritized backlog with estimate ranges, confidence, assumptions,
capacity view, exclusions, and a written rationale for the committed scope.

## Check Your Understanding

1. Why is an estimate not automatically a commitment?
2. When is a technical spike preferable to a very wide estimate?
3. What does sensitivity analysis reveal about a priority ranking?

<details>
<summary>Show solution</summary>

1. A commitment also requires an owner, capacity, approved scope, dependency
   review, risk acceptance, and an accountable decision.
2. When a bounded investigation can cheaply resolve the main uncertainty and
   materially change the plan.
3. It shows whether the order is robust or depends on fragile assumptions that
   should be validated before commitment.

</details>

## References

- [Infrastructure and Projects Authority: Cost Estimating Guidance](https://www.gov.uk/government/publications/cost-estimating-guidance)
- [Atlassian: Story points and estimation](https://www.atlassian.com/agile/project-management/estimation)
