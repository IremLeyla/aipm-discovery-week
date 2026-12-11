# Build the Team Prototype

The team now combines the strongest discovery and prototyping work into one
coherent artifact. Each team should use its own product challenge; the objective
is not to reproduce a common example.

Use the [prototype-contract template](../templates/prototype-contract.md) as the
shared source of truth. Do not merge separate prototypes by simply placing all
their screens in one product.

## Agree on the Prototype Contract

Before editing, record:

- target user and primary task;
- learning question;
- start and success states;
- required pages or views;
- realistic content and sample data;
- responsible-AI constraints;
- simulated capabilities;
- explicit non-goals;
- person responsible for the final scope decision.

Assign responsibilities for flow, content, visual consistency, and quality
review. Everyone should still review the complete user journey.

## Build One Complete Journey

Prioritize a vertical slice that a participant can use from entry to outcome.
Avoid building several disconnected screens. The prototype should include only
the secondary pages required to understand or complete the primary journey.

Include relevant states:

- loading or processing;
- no data or first use;
- invalid input;
- system uncertainty or inability to answer;
- recoverable failure;
- successful completion.

## Review in Layers

1. **Product:** Does the journey test the intended value proposition?
2. **Usability:** Can someone understand what to do without facilitation?
3. **Content:** Is the language specific, consistent, and credible?
4. **Responsible AI:** Are simulation, uncertainty, data use, and human control
   visible?
5. **Visual system:** Are typography, spacing, colour, and components coherent?
6. **Interaction:** Do navigation, forms, feedback, and recovery paths work?

Ask the prototyping assistant for targeted changes rather than a broad polish
pass. Verify each change in the running prototype.

![Stanford d.school testing guidance](../assets/stanford-test.png)

*Testing is a chance to learn about both the solution and the original problem
frame. The prototype should make observation possible rather than persuade the
participant.*

Source: [Stanford d.school, Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg), selected page, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Prepare for Research

Create a neutral research handoff containing:

- prototype link or captured walkthrough;
- supported device and starting state;
- primary task scenario without instructions that reveal the answer;
- known limitations and simulated behaviour;
- events or observations the researcher should capture;
- questions the test must not attempt to answer.

## Deliverable

Produce one coherent team prototype and research handoff. Record significant
AI-generated changes and the team decision to accept, edit, or reject each one.

## Quality Gate

- The prototype answers one primary learning question.
- One complete journey works end to end.
- Content is realistic enough to reveal comprehension issues.
- Missing capabilities are not disguised as working systems.
- The prototype is ready to observe, not merely present.

## Research-Readiness Walkthrough

Ask someone who did not build the prototype to start from the planned research
entry point. Do not explain the interface. Record:

- whether the correct starting state loads;
- whether the task can be attempted without hidden setup;
- where the person asks the facilitator for clarification;
- whether simulated behaviour is credible but clearly disclosed;
- whether recovery paths return to a usable state; and
- whether the prototype records or exposes information it should not.

Fix blockers before research. Do not use participants to discover that the
prototype itself is broken.

## Check Your Understanding

1. Why is one vertical slice preferable to several disconnected screens?
2. Why should someone outside the build team run the readiness walkthrough?
3. What is wrong with a broad request to "polish everything"?

<details>
<summary>Show solution</summary>

1. It lets a participant pursue a complete goal and reveals transitions,
   states, and consequences that isolated screens cannot test.
2. Builders know the intended path and may unconsciously compensate for missing
   instructions or broken behaviour.
3. It creates uncontrolled changes, can expand scope, and makes it difficult to
   connect an iteration to a specific finding.

</details>

## References

- [Stanford d.school: Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg)
- [W3C: Easy Checks for Web Accessibility](https://www.w3.org/WAI/test-evaluate/preliminary/)
