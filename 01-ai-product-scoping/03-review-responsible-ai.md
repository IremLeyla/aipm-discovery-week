# Review Responsible AI

Responsible AI is part of product design, not a compliance check added after a
solution has been selected. This review identifies who may benefit, who may be
harmed, what the system can do, and which uncertainties must be resolved before
building or deployment.

![The Govern, Map, Measure, and Manage functions of the NIST AI RMF](../assets/nist-ai-rmf.png)

Source: [NIST, AI Risk Management Framework Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/).

Use the [responsible-AI review template](../templates/responsible-ai-review.md).

## Risk Is a Scenario, Not a Label

Write risks as a causal chain:

> Because [condition or failure], [person or system] may experience
> [consequence], leading to [product, operational, legal, or social impact].

"Bias," "privacy," and "hallucination" are categories, not complete risk
statements. A concrete scenario makes it possible to select an owner, control,
test, and escalation path.

## 1. Map People and Context

List direct users, decision makers, data subjects, operators, people affected
by outputs, and groups that may be excluded. For each group, describe the
benefit, possible harm, and ability to challenge a result.

Pay particular attention to asymmetry: the person using the system may receive
the benefit while somebody else bears the risk.

## 2. Map the AI Function

State precisely what the AI component proposes, predicts, generates, ranks, or
automates. Then document:

- data entering the system and where it may be processed;
- model or provider dependencies;
- actions the system may take;
- decisions that remain human;
- the consequence of an incorrect, missing, or delayed output;
- whether a non-AI path is available.

![Research prompts for deciding between augmentation and automation](../assets/pair-augmentation-automation.png)

Source: [Google PAIR, People + AI Guidebook Worksheets](https://pair.withgoogle.com/worksheet/People%20%2B%20AI%20Guidebook%20-%20All%20Worksheets.pdf), licensed under CC BY-NC-SA 4.0.

### Choose the Level of Automation Deliberately

| Product role | AI contribution | Human responsibility | Appropriate when |
|---|---|---|---|
| Assist | Retrieve, summarize, or draft | Interprets and performs the work | Context is complex and human judgement remains central. |
| Recommend | Rank or propose an option | Reviews evidence and decides | Decision support is useful and review is meaningful. |
| Act with approval | Prepare an action | Checks scope and authorizes execution | Actions are reversible and approval is not a rubber stamp. |
| Act within limits | Execute bounded actions | Defines policy, monitors, and handles exceptions | The action is low-risk, observable, reversible, and well tested. |

Moving to more automation changes the product, evidence, permissions, failure
impact, and operating model. It is not merely a model setting.

## 3. Review Material Risk Areas

| Area | Questions |
|---|---|
| Privacy and data | Is each data field necessary? Are sensitive or personal data involved? Where are data stored and transferred? |
| Fairness | Could performance, access, or consequences differ between groups? How would the team detect this? |
| Transparency | What must users understand about the system, its uncertainty, and the use of their data? |
| Reliability | What failure modes matter, and how will the product respond safely? |
| Accountability | Who can stop the system, review an output, correct data, or handle an appeal? |
| Security and agency | Can generated content or tool use cause unintended actions or reveal protected information? |
| Environmental impact | Is model and infrastructure use proportionate to the product value? |

## 4. Define Controls and Evidence

For each material risk, select an owner, proposed control, and evidence needed
to judge whether the control works. Controls may include data minimisation,
access restrictions, human approval, confidence thresholds, refusal behaviour,
monitoring, audit logs, or a simpler product design.

Avoid promises such as "the model will be unbiased." Define an observable test
and a response when the result is unacceptable.

Controls have different purposes:

- **Preventive controls** reduce the chance of a failure, such as data
  minimisation or permission checks.
- **Detective controls** reveal failures, such as evaluation, monitoring, or
  audit logs.
- **Corrective controls** reduce consequences, such as rollback, correction,
  appeal, or human escalation.

A serious risk usually needs more than one type. "Human in the loop" is not a
control until the reviewer has enough time, context, authority, and evidence to
intervene.

## AI Review

Ask an AI assistant to challenge the risk map against the actual product flow.
Do not treat its legal interpretation as advice.

> Inspect this product flow and risk register. Identify missing affected groups,
> hidden data transfers, automation risks, and failure modes. For each concern,
> propose evidence the team should obtain and a simpler design alternative.
> Clearly mark legal questions for qualified review.

## Deliverable

Produce a responsible-AI review with material risks, controls, owners, open
questions, and any resulting scope changes.

## Decision Outcomes

End the review with one explicit outcome:

- **Proceed:** current controls and evidence are proportionate to the bounded
  test.
- **Proceed with conditions:** named evidence or controls are required before a
  later decision.
- **Redesign:** the function, data flow, automation level, or affected group
  must change.
- **Stop or escalate:** the risk cannot be accepted by the current team.

## Check Your Understanding

1. Why is "the model may be biased" not yet a usable risk statement?
2. When does human approval fail to provide meaningful oversight?
3. What changes when an AI system moves from recommending to acting?

<details>
<summary>Show solution</summary>

1. It does not name the failure, affected group, consequence, context, or
   evidence needed to test a control.
2. Approval is weak when the reviewer lacks context, authority, time, training,
   or a realistic ability to reject the output.
3. Permissions, failure impact, reversibility, monitoring, accountability, and
   operational controls all become more important.

</details>

## References

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Google PAIR Guidebook](https://pair.withgoogle.com/guidebook/)
