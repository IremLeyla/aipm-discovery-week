# Bound the Discovery Scope

The final scoping step converts the selected opportunity, business assumptions,
and responsible-AI review into a discovery brief. It defines what the team
needs to learn before deciding what to build.

Use the [discovery-brief template](../templates/discovery-brief.md).

## Discovery Scope Is Not Delivery Scope

| Discovery scope | Delivery scope |
|---|---|
| Defines questions and evidence needed for a decision | Defines product and project outputs to be delivered |
| May test several mechanisms | Commits to an approved direction |
| Treats assumptions as objects of investigation | Manages dependencies and execution risks |
| Ends with proceed, reframe, research, or stop | Ends with a released or accepted deliverable |

Confusing the two creates premature commitments. A discovery prototype is
allowed to simulate capabilities precisely because it is an instrument for
learning, not an early production release.

## Define the Product Hypothesis

Write a falsifiable statement:

> We believe [specific user] experiences [problem] in [context]. If we enable
> [new capability], they will [observable change], because [mechanism]. We will
> reconsider this direction if [disconfirming evidence].

The mechanism matters. It explains why the proposed capability should change
behaviour or outcomes rather than merely describing a feature.

## Turn Assumptions into Discovery Questions

Translate the highest-risk assumptions into questions that evidence can answer.

| Weak question | Stronger discovery question |
|---|---|
| Would users like this? | How do users complete this task today, and where does the current process fail? |
| Is the market large? | Which reachable segment experiences the consequence frequently enough to change behaviour or pay? |
| Can AI solve it? | What output is required, what error is tolerable, and can a simpler method meet the need? |
| Is the product safe? | Which failure modes create material harm, and what evidence would show the controls are sufficient? |

## Define Boundaries

Record:

- the user and context in scope;
- questions the discovery work must answer;
- evidence sources the team can access;
- constraints on data, tools, providers, budget, and expertise;
- explicit exclusions;
- stop or pivot conditions;
- decisions that are intentionally deferred.

Do not write a detailed implementation roadmap before discovery. A prototype
may be in scope as a research instrument; production architecture is not.

## Prioritize the Learning Plan

Order questions by the cost of being wrong and the ease of obtaining credible
evidence. Prefer the smallest test that can change the decision.

Examples include reviewing existing support data, interviewing a narrow user
segment, observing the current workflow, testing comprehension with a sketch,
or comparing an AI concept with a manual or rules-based alternative.

### Match the Method to the Uncertainty

| Uncertainty | Useful evidence | Weak substitute |
|---|---|---|
| Problem and context | Observation, recent-behaviour interview, support evidence | Asking whether people like the idea |
| Comprehension and usability | Task-based prototype research | A polished stakeholder demo |
| Technical feasibility | Data audit, benchmark, bounded technical spike | A generated architecture diagram |
| Business viability | Buyer research, process economics, willingness-to-change evidence | A generic market-size estimate |
| Responsible use | Affected-group input, risk tests, specialist review | A model-generated legal conclusion |

Define the decision criterion before collecting results. Otherwise, the team
can reinterpret any outcome as support for the preferred idea.

## Deliverable

Produce a discovery brief containing the hypothesis, target group, current
evidence, questions, methods, responsible-AI constraints, exclusions, and
decision criteria for Module 02.

## Quality Gate

- The brief is organized around learning and decisions, not a feature list.
- The largest business, user, feasibility, and responsible-AI uncertainties are
  represented.
- The team knows what evidence would weaken the product direction.
- A simpler or non-AI alternative remains available for comparison.
- The scope is narrow enough to produce a clear next decision.

## Handoff to Module 02

The next module should inherit one approved discovery brief, the current
evidence ledger, and the top-ranked questions. Do not reset the product context
inside a new chat. Correct the shared context when evidence changes and record
the reason.

## Check Your Understanding

1. Why can a prototype belong to discovery without becoming delivery scope?
2. What makes a discovery question decision-ready?
3. Why should a stop condition be defined before research begins?

<details>
<summary>Show solution</summary>

1. It can simulate the minimum experience needed to test a question without
   representing a production commitment.
2. It links a material assumption to a credible method, observable evidence,
   and a criterion that can change the decision.
3. It reduces confirmation bias and makes it possible to stop, reframe, or seek
   different evidence when the preferred direction is not supported.

</details>

## References

- [GOV.UK Service Manual: Planning user research](https://www.gov.uk/service-manual/user-research/plan-user-research-for-your-service)
- [Design Council: Framework for Innovation](https://www.designcouncil.org.uk/our-resources/framework-for-innovation/)
