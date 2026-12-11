# Prepare Stories and Tasks

The final step connects product outcomes to reviewable delivery work. Maintain
traceability without turning a user story into a container for every technical
detail.

Complete the [delivery-plan template](../templates/delivery-plan.md) so each
story or enabler remains connected to a roadmap initiative, deliverable, and
completion evidence.

## Use a Clear Hierarchy

```mermaid
flowchart LR
    Outcome[Product outcome] --> Initiative[Roadmap initiative]
    Initiative --> Deliverable[Verifiable deliverable]
    Deliverable --> Story[User story]
    Deliverable --> Enabler[Technical or operational enabler]
    Story --> Tasks[Reviewable tasks]
    Enabler --> Tasks
```

![Initiative, epic, and story traceability map](../assets/initiative-epic-story-map.png)

*The hierarchy connects broad investment to smaller user-centred backlog items.
Use only the levels that make ownership and scope clearer.*

Source: [Atlassian, Epics, stories, and initiatives](https://www.atlassian.com/agile/project-management/epics-stories-themes).

- **Outcome:** the change the product is intended to create.
- **Initiative:** a coherent investment linked to that outcome.
- **Deliverable:** a verifiable product or system result.
- **User story:** user intent and benefit in a specific context.
- **Enabler:** necessary technical, data, risk, or operational work that is not
  naturally expressed as a user story.
- **Task:** a bounded unit of implementation or verification.

## Write Useful Stories

Use the familiar form when it clarifies intent:

> As a [specific user], I want to [make progress] so that [meaningful benefit].

Add context when behaviour changes across situations. Avoid stories written
from the perspective of a database, model, or development team.

### Stories and Enablers Have Different Jobs

A user story keeps a product behaviour connected to user intent and benefit.
An enabler represents technical, data, compliance, research, or operational
work required to support the product. Hiding an enabler inside a fake user story
usually makes both the value and technical outcome less clear.

Examples:

- **Story:** As a support specialist, I want to see the policy source behind a
  draft so that I can verify it before sending.
- **Enabler:** Versioned policy ingestion with permission filters and recorded
  source metadata.
- **Task:** Add a fixed test proving that an archived policy cannot appear in a
  current answer.

## Define Acceptance Criteria

Criteria should be observable and include relevant failure behaviour. Use
examples or Given-When-Then when it improves precision.

Check:

- input and precondition;
- expected output or visible behaviour;
- validation and error recovery;
- permissions and data handling;
- quality or performance threshold;
- accessibility requirement;
- analytics or evidence recorded;
- human oversight and safe failure where relevant.

Acceptance criteria define product behaviour. Completion evidence shows that
the team verified it. "The button works" is neither sufficiently precise nor a
record of verification.

## Create Reviewable Tasks

Tasks should have one owner, a clear result, explicit dependencies, and a
pass/fail completion check. Split work when it cannot be reviewed independently
or when several different risks are hidden in one task.

| Task | Deliverable | Owner | Dependency | Completion evidence |
|---|---|---|---|---|
|  |  |  |  |  |

Do not force every task into an arbitrary duration. Use the team's workflow and
feedback cadence to decide an appropriate size.

## Review Readiness and Completion

Use lightweight agreements rather than turning a backlog into a form-filling
exercise.

An item may be **ready** when its user or system outcome, scope boundary,
acceptance evidence, dependencies, and material risks are understood enough for
the team to start responsibly.

An item is **done** only when the agreed result exists and the relevant quality,
integration, documentation, monitoring, accessibility, security, and approval
conditions are met. The exact agreement depends on the product and team.

## Audit the Delivery Plan

Ask an AI assistant to check traceability and missing work, then review the
result with the delivery team.

> Audit this plan from outcome to initiative, deliverable, story, enabler, and
> task. Identify orphaned work, missing acceptance evidence, hidden
> dependencies, duplicated scope, and tasks that are too ambiguous to review.
> Do not create new scope or assign estimates.

## Deliverable

Produce a delivery-ready backlog whose committed items trace to roadmap
outcomes and whose exclusions, dependencies, estimates, and acceptance evidence
are visible.

## Final Decision Review

The team should be able to explain:

1. Which evidence supports the product direction.
2. Which assumptions remain and how they will be monitored.
3. Why this MVP is smaller than the full opportunity.
4. Which roadmap items are commitments and which are options.
5. What would cause the roadmap or scope to change.

## Check Your Understanding

1. Why should a database migration not be rewritten as a fake user story?
2. What is the difference between acceptance criteria and completion evidence?
3. What makes a task reviewable?

<details>
<summary>Show solution</summary>

1. It is an enabling deliverable with technical completion evidence; inventing
   a user voice obscures its purpose and dependency.
2. Criteria define observable required behaviour, while completion evidence
   records how the team demonstrated that behaviour.
3. It has one bounded result, an owner, dependencies, and a pass/fail check that
   another person can inspect.

</details>

## References

- [Atlassian: User stories](https://www.atlassian.com/agile/project-management/user-stories)
- [Agile Alliance: INVEST](https://agilealliance.org/glossary/invest/)
- [The Scrum Guide: Definition of Done](https://scrumguides.org/scrum-guide.html)
