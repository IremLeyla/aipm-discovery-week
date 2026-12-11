# Map Technical Delivery

Technical work breakdown turns product outcomes into verifiable deliverables.
It is a feasibility conversation with the people who will build and operate the
product, not an architecture generated from a generic prompt.

Use the [delivery-plan template](../templates/delivery-plan.md) for the work
breakdown, dependencies, completion evidence, and later priority decisions.

## Product Scope and Project Scope

Product scope describes the capabilities and outcomes included in the product.
Project scope includes all work required to deliver that product responsibly:
data access, integration, migration, evaluation, security, documentation,
training, monitoring, support, and change management where relevant.

Ignoring the second category produces a backlog that looks small while the real
delivery work remains hidden.

## Start from the End-to-End Journey

For each step in the MVP journey, identify the system behaviour required. Use
only the areas relevant to the product:

| Area | Questions |
|---|---|
| Data | What data enter, leave, persist, or require permission? |
| Model or rules | What transformation, prediction, retrieval, or decision logic is required? |
| Backend or API | Which capabilities must be exposed and with what contract? |
| Frontend | Which views, inputs, outputs, and states support the user journey? |
| Integration | Which systems, providers, and handoffs must work together? |
| Evaluation | How will quality, failure, and guardrails be tested? |
| Analytics | Which events and measures support product learning? |
| Operations | What must be deployed, monitored, secured, supported, and reversible? |

An AI product does not always require an LLM, custom model, API, or database.
Select architecture only after the required behaviour and constraints are
understood.

## Build a Deliverable-Oriented WBS

Apply the 100% rule: the child deliverables under a parent must represent all
work required to complete that parent, including integration, evaluation,
documentation, and operational readiness.

![Three representations of the same WBS](../assets/pmi-wbs-tree.jpg)

*A WBS may appear as an outline, tree, or another hierarchy. The essential
property is the parent-child decomposition of complete deliverable scope.*

Source: [Project Management Institute, Developing and Elaborating Effective Work Breakdown Structures](https://www.pmi.org/learning/library/developing-elaborating-work-breakdown-structures-7241).

| Deliverable | Completion evidence | Dependencies | Owner | Assumptions |
|---|---|---|---|---|
|  |  |  |  |  |

Keep deliverables distinct from activities. "Run tests" is an activity;
"verified API contract with recorded test results" is a deliverable.

### Apply the 100% Rule Carefully

The child deliverables should collectively describe everything required for
the parent result, without duplicating scope. Check horizontally and vertically:

- Does every child contribute to exactly one clear parent?
- Are integration and acceptance represented, not assumed between components?
- Are internal deliverables such as migration, evaluation, and operational
  readiness included?
- Can completion be verified without relying on a vague activity statement?
- Is each work package small enough to estimate and assign, but large enough to
  produce a meaningful result?

A WBS describes **what** must exist. Dependencies and a schedule describe in
which order and when the work may happen.

## Map Dependencies and Risk

Identify external services, data access, procurement, specialist review,
environment setup, and cross-team decisions. Flag single points of failure and
components that cannot be tested independently.

Use a technical spike only when it resolves a specific feasibility uncertainty.
Define the evidence and stop condition before starting it.

## AI Review

An AI assistant may propose missing deliverables or inspect dependency logic:

> Review this journey and work breakdown for missing data, integration,
> evaluation, security, observability, and operational deliverables. Identify
> hidden assumptions and circular dependencies. Do not select a stack or
> estimate effort without supplied constraints and team review.

## Deliverable

Produce a technical work breakdown, dependency map, risk register, and list of
feasibility questions requiring team or specialist input.

## Check Your Understanding

1. Why is "develop the backend" a weak WBS deliverable?
2. What does the 100% rule prevent?
3. Why should integration appear explicitly in the work breakdown?

<details>
<summary>Show solution</summary>

1. It describes broad activity without a bounded result or completion evidence.
2. It prevents missing scope and overlapping child elements under the same
   parent deliverable.
3. Components that work independently may still fail at their contracts,
   permissions, data flow, error handling, or deployment boundary.

</details>

## References

- [Project Management Institute: Work Breakdown Structures](https://www.pmi.org/learning/library/developing-elaborating-work-breakdown-structures-7241)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
