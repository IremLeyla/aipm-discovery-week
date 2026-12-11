# Select the Product Direction

Product discovery starts with a choice about where to investigate. The purpose
of this activity is not to prove that an idea will succeed. It is to select an
opportunity that is valuable enough to investigate and bounded enough for the
team to learn from.

## Problem, Opportunity, or Solution?

Teams often compare items that are not at the same level. Separate them before
scoring:

| Level | Question | Example form |
|---|---|---|
| Problem signal | What difficulty or consequence has been observed? | People repeatedly re-enter the same information and abandon the process. |
| Opportunity | Which outcome could improve for whom? | Reduce avoidable rework for occasional applicants. |
| Solution hypothesis | What mechanism might create that outcome? | Reuse verified information with user approval. |
| Feature | What could be implemented? | A prefilled form and review screen. |

A feature can be easy to imagine while the problem remains weak. Compare
candidate directions at the problem or opportunity level, then keep several
solution mechanisms open.

## Inputs

Bring candidate ideas, relevant domain knowledge, known user or stakeholder
signals, available data, and technical constraints. Label anything that has not
been observed directly as an assumption.

Use an evidence ladder when the candidates have different levels of support:

| Evidence strength | Typical input | Caution |
|---|---|---|
| Direct behaviour | Observation, transaction, task result | Context and sample may still be narrow. |
| Repeated reported experience | Interviews, support records, complaints | What people say may differ from what they do. |
| Operational or market signal | Analytics, process data, credible external research | Correlation does not explain the cause. |
| Expert interpretation | Domain or technical judgement | Expertise can still carry incentives and blind spots. |
| Assumption | Team belief or generated hypothesis | Useful for framing a test, not for claiming demand. |

## Compare Candidate Ideas

Write each candidate as a problem statement rather than a feature:

> [User or stakeholder] struggles to [make progress] when [context], resulting
> in [observable consequence].

Evaluate the candidates with the same criteria.

| Criterion | Question |
|---|---|
| User relevance | Is there credible evidence that a specific group experiences this problem? |
| Consequence | What happens if the problem remains unsolved? |
| Access | Can the team reach users, domain experts, or representative evidence? |
| AI rationale | Does AI enable meaningful value, or would a simpler approach be preferable? |
| Feasibility | Can the central assumption be tested with the available skills and resources? |
| Responsible use | Are the likely harms and data requirements proportionate to the potential value? |
| Learning value | Will investigating the idea resolve an important uncertainty? |

Score only to make differences visible. The final choice should include a short
rationale and any disagreement that remains.

### Read the Score, Do Not Obey It

A weighted score makes criteria and disagreements discussable, but it does not
create objective truth. Review the result before deciding:

- Which score relies on the weakest evidence?
- Would one different weight reverse the ranking?
- Is a high-value idea hiding an unacceptable access or harm constraint?
- Is the team selecting the idea it can build most easily rather than the
  problem worth investigating?

Record the score and the judgement. A decision without rationale cannot be
revisited intelligently when new evidence appears.

## Form the Working Team

Use [the team-charter template](../templates/team-charter.md) to record:

- the product direction and decision owner;
- relevant skills and knowledge gaps;
- how decisions will be made;
- where evidence and working files will be stored;
- how disagreement and blocked work will be surfaced.

Roles are responsibilities, not permanent job titles. One person may hold more
than one role, and ownership may change as the work develops.

## Use AI as a Challenger

Give an AI assistant the candidate problem statements and evaluation criteria.
Ask it to identify hidden assumptions, simpler alternatives, and reasons each
idea might fail. Do not ask it to select the idea without showing its reasoning.

Example request:

> Compare these product opportunities using the supplied criteria. Identify
> missing evidence, challenge whether AI is necessary, and propose one cheaper
> way to test the central assumption for each option. Do not invent user or
> market evidence.

Review every claim. Add useful challenges to the decision record and discard
generic or unsupported suggestions.

## Practice: Run a Pre-Mortem

Assume the selected direction produced no useful outcome. Ask each team member
to write one plausible reason independently. Cluster the reasons under user
need, adoption, data, feasibility, business model, operations, and harm. The
most consequential uncertain reason should influence the first discovery
question.

## Deliverable

Create a one-page product-direction record containing:

1. The selected problem statement.
2. The primary user or stakeholder.
3. The evidence available today.
4. The riskiest assumptions.
5. The reason this opportunity was selected over the alternatives.
6. The first question discovery must answer.

## Quality Gate

- The problem can be understood without describing the proposed feature.
- The target group is specific enough to recruit or investigate.
- Evidence and assumptions are visibly separated.
- The team can explain why AI may help and why a simpler option remains open.
- The decision record names the largest unresolved uncertainty.

## Check Your Understanding

1. Why should candidate ideas be compared at the same level?
2. What is the main limitation of a weighted scoring matrix?
3. Why can a technically easy idea still be a weak discovery choice?

<details>
<summary>Show solution</summary>

1. A problem, opportunity, solution, and feature answer different questions;
   scoring them together rewards whichever one sounds most concrete.
2. Scores depend on evidence quality, criteria, weights, and judgement. They
   structure a decision but do not prove it.
3. Ease of implementation says little about user relevance, adoption, value,
   access to evidence, or responsible use.

</details>

## References

- [GOV.UK Service Manual: Understand users and their needs](https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs)
- [Google: Framing an ML problem](https://developers.google.com/machine-learning/problem-framing/ml-framing)
