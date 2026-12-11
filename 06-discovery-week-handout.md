# Project Handout: AI Product Discovery Week

## Your Assignment

Choose an original product or service challenge and take it from an uncertain
opportunity to a defensible MVP and delivery recommendation. Your group acts as
the PM team: you decide what problem deserves attention, gather and judge the
evidence, direct AI tools, approve the prototype, and own the final decision.

The objective is not to produce the largest prototype or the most polished
roadmap. It is to show a traceable chain from evidence to decisions:

```mermaid
flowchart LR
    subgraph Frame["<b>Frame</b>"]
        direction TB
        Problem[Problem and context]
        Evidence[Evidence and assumptions]
        Opportunity[Selected opportunity]
        Problem --> Evidence --> Opportunity
    end
    subgraph Learn["<b>Learn</b>"]
        direction TB
        Prototype[Testable prototype]
        Research[Research findings]
        Prototype --> Research
    end
    subgraph Plan["<b>Plan</b>"]
        direction TB
        MVP[MVP hypothesis]
        Roadmap[Roadmap and delivery plan]
        MVP --> Roadmap
    end
    Frame --> Learn --> Plan
```

New research may weaken the selected opportunity, and a delivery constraint may
change the MVP. Every forward arrow still matters: a roadmap item that cannot
trace back to a finding, control, or necessary deliverable is probably
unsupported scope.

## Choose an Original Challenge

Select a situation that:

- has a recognisable user, goal, and context;
- creates a meaningful consequence when it goes poorly;
- gives the group access to people, observations, documents, or other credible
  evidence;
- can be explored without exposing sensitive or confidential data;
- contains one journey that can be represented in a prototype; and
- differs from the challenges chosen by other groups.

Do not begin with a prescribed AI feature. The final recommendation may use an
AI capability, a simpler digital workflow, a process change, or no new product
at all.

## Core Deliverables

Keep the artifacts in your project repository. You may use the supplied
templates directly or adapt them while preserving the required evidence and
decision fields.

| Deliverable | Starting point | Why it exists |
|---|---|---|
| Product direction and team charter | [`templates/team-charter.md`](templates/team-charter.md) | Makes the selected problem, ownership, and working rules visible. |
| Draft business model | [`templates/business-model-canvas.md`](templates/business-model-canvas.md) | Connects user value to adoption, operations, partners, cost, and value capture. |
| Responsible-AI review | [`templates/responsible-ai-review.md`](templates/responsible-ai-review.md) | Identifies affected people, data boundaries, material risks, controls, and escalation. |
| Discovery brief | [`templates/discovery-brief.md`](templates/discovery-brief.md) | Defines the questions, methods, exclusions, and decision criteria for discovery. |
| Evidence ledger and opportunity record | [`templates/evidence-ledger.md`](templates/evidence-ledger.md) | Preserves traceability from source material to the selected opportunity. |
| Prototype contract and prototype | [`templates/prototype-contract.md`](templates/prototype-contract.md) | States what the prototype must teach and what it intentionally simulates. |
| Research plan and findings | [`templates/research-plan.md`](templates/research-plan.md) | Separates participant evidence, interpretation, patterns, and product implications. |
| Measurement plan | [`templates/measurement-plan.md`](templates/measurement-plan.md) | Connects qualitative learning to product outcomes, measures, and guardrails. |
| MVP brief and roadmap | [`templates/mvp-roadmap.md`](templates/mvp-roadmap.md) | Defines the smallest value test and sequences initiatives by evidence and confidence. |
| Delivery plan | [`templates/delivery-plan.md`](templates/delivery-plan.md) | Connects outcomes to deliverables, dependencies, estimates, stories, and tasks. |
| AI collaboration log | [`templates/ai-collaboration-log.md`](templates/ai-collaboration-log.md) | Records important AI contributions and the human verification behind them. |

## Working Agreement

- Keep **evidence**, **inference**, **assumption**, **decision**, and **synthetic
  material** visibly separate.
- Use stable evidence IDs across artifacts.
- Remove names and identifying details before sharing research material with an
  external AI tool.
- Ask AI tools to expose uncertainty and alternatives, not to make unsupported
  claims sound complete.
- Compare the AI-enabled idea with the current alternative and at least one
  simpler response.
- Show material decisions before creating downstream artifacts. A polished
  roadmap must not conceal an unresolved product question.
- Record accepted, edited, and rejected AI contributions without storing full
  transcripts.

## Phase 1: Frame the Opportunity

Use the four files in [`01-ai-product-scoping`](01-ai-product-scoping/) to:

1. compare several candidate problems with the same criteria;
2. choose one direction and record why the alternatives were not selected;
3. draft the business model as a set of linked hypotheses;
4. identify affected people, data boundaries, risks, and controls; and
5. turn the highest-risk assumptions into a bounded discovery brief.

Do not continue simply because the group likes the idea. Continue when the
group can name the decision it needs to make, the evidence available now, and
the evidence that would weaken the direction.

### Session Outcome

Show a **scoping decision pack** that makes the selected opportunity, rejected
alternatives, business logic, material responsible-AI constraint, and discovery
questions understandable without additional context.

### Showcase Checklist

Confirm that:

- the group can explain why this opportunity deserves discovery now;
- the problem is understandable without the proposed feature;
- the target group is reachable;
- the current alternative is represented fairly;
- responsible-AI constraints have changed the scope where necessary; and
- discovery can produce a meaningful decision.

## Phase 2: Discover the Product Opportunity

Use [`02-ai-product-discovery`](02-ai-product-discovery/) to build one evidence
ledger, not a collection of disconnected AI outputs.

1. Calibrate the shared product context and correct any AI distortion.
2. Map the current user experience and identify behavioural patterns.
3. Create provisional personas or segments only where evidence supports
   meaningful differences.
4. Generate several response mechanisms, including a no-build or simpler
   option.
5. Investigate current alternatives using checked sources.
6. Define experiments before selecting what to prototype.
7. Stress-test the recommendation and preserve contradictory evidence.

The output of this phase is a decision: **prototype**, **research first**,
**reframe**, or **stop**. All four are legitimate results.

### Session Outcome

Show an **evidence-backed opportunity recommendation** that connects the
current experience, evidence IDs, alternative mechanisms, validation results,
contradictions, and the selected decision.

### Showcase Checklist

Confirm that the selected opportunity:

- can be traced from source records to the recommendation;
- addresses an observed or credibly supported problem;
- is materially different from the current alternative;
- has one primary uncertainty a prototype can help investigate;
- remains comparable with a simpler option; and
- does not depend on invented market, user, or feasibility evidence.

## Phase 3: Build a Prototype for Learning

Use [`03-ai-rapid-prototyping`](03-ai-rapid-prototyping/) to create one coherent
journey. Lovable is a practical option, but the tool and stack remain open.
Choose the format that best represents the experience and the learning
question.

1. Complete the prototype contract before building.
2. Decide the minimum fidelity required for the research question.
3. Use references or wireframes only when they clarify structure.
4. Ask the chosen AI or prototyping tool for a plan before implementation.
5. Build the primary path and relevant loading, empty, error, uncertainty, and
   success states.
6. Label simulated data and AI capabilities clearly.
7. Review the complete journey for usability, accessibility, risk, and scope.

Do not expand the product because generated screens look easy to add. A
vertical slice that produces useful evidence is more valuable than several
untestable features.

### Session Outcome

Run a **live prototype walkthrough** of one complete user journey. Show the
primary path, a meaningful failure or uncertainty state, how the user recovers,
and which capabilities or data are simulated.

### Showcase Checklist

Confirm that:

- the group can state the learning question before showing the interface;
- the prototype answers one named learning question;
- the main task works from entry to outcome;
- important failure and recovery states are represented;
- a participant can distinguish simulation from real capability; and
- the research team can explain what the prototype cannot prove.

## Phase 4: Research With Care

Use [`04-ai-user-research`](04-ai-user-research/) to prepare, run, and interpret
research.

1. Use synthetic interviews only to rehearse the guide and expose weak
   questions.
2. Define the product decision and recruit participants based on behaviour and
   context.
3. Prepare a neutral task rather than a product pitch.
4. Record observations and direct quotations separately from interpretation.
5. Preserve negative cases, contradictions, and sample limitations.
6. Ask AI to help cluster anonymised records while retaining stable IDs.
7. Manually verify every pattern against the source notes.
8. Connect findings to a measurement plan and update the evidence ledger.

If the group cannot reach representative users, use clearly labelled proxies
and describe the resulting limitation. Do not convert proxy reactions into a
claim about the target population.

### Session Outcome

Present a **research readout** that moves from anonymised source records to
patterns, contradictions, limitations, product changes, and the measures needed
for further validation.

### Showcase Checklist

Confirm that:

- at least one finding has visibly changed or challenged the product direction;
- consent and data handling are appropriate;
- findings trace to records;
- prevalence is not inferred from a small qualitative sample;
- the product direction has changed where evidence requires it; and
- unresolved questions remain visible.

## Phase 5: Turn Learning Into a Plan

Use [`05-ai-roadmap-planning`](05-ai-roadmap-planning/) to decide what happens
next.

1. Define an MVP hypothesis and the smallest coherent end-to-end value test.
2. Connect user, product, business, system, and guardrail measures.
3. Organise initiatives into Now, Next, and Later confidence horizons.
4. Build a deliverable-oriented work breakdown with completion evidence.
5. Review feasibility and dependencies with the people who would do the work.
6. Estimate using ranges and explicit assumptions.
7. Prioritize within real capacity, including evaluation, security,
   accessibility, integration, and uncertainty.
8. Translate approved scope into stories, enablers, and reviewable tasks.

Dates belong only where a genuine external constraint exists. Uncertain work
should show a promotion or removal condition rather than a false commitment.

### Session Outcome

Present an **MVP investment recommendation** that connects the revised
hypothesis to outcomes, scope boundaries, roadmap horizons, delivery
dependencies, estimates, and explicit exclusions.

### Showcase Checklist

Confirm that:

- the group can explain what should happen next and why;
- committed scope traces to evidence, a control, or a necessary deliverable;
- the MVP is smaller than the full opportunity;
- estimates come from an explicit context and responsible owners;
- roadmap horizons communicate confidence; and
- exclusions and change triggers are visible.

## Final Decision Review

Prepare a short presentation that answers:

1. What user problem and context did the group investigate?
2. Which evidence changed the original understanding most?
3. What alternatives were considered, including the current and simpler
   options?
4. What did the prototype and research reveal?
5. What is the MVP hypothesis and how will it be measured?
6. What is committed now, what remains an option, and why?
7. Which responsible-AI constraint materially changed the product?
8. What important uncertainty remains?

Show the artifacts as one connected decision system. Do not present every
document in full.

## Done Means

The project is complete when:

- all core deliverables describe the same product direction;
- important claims trace to sources or carry an explicit uncertainty label;
- the prototype supports one complete testable journey;
- research evidence is separated from synthetic material and interpretation;
- the MVP and roadmap respond to what the group learned;
- delivery work includes necessary controls and operational responsibilities;
- the AI collaboration log contains at least one accepted, edited, and rejected
  contribution; and
- the group can defend its recommendation and state what would change it.

## Continue Into the Capstone

Discovery Week ends with an investment recommendation, not a frozen product
specification. If the team continues with the opportunity, use the
[Capstone Requirements](07-capstone-requirements.md) to turn the discovery
evidence into one evaluated data-powered feature, a minimal demonstration, and
a final product recommendation. Carry forward valid artifacts, but revise them
whenever new user, data, feasibility, or implementation evidence contradicts
the original assumptions.

## Optional Extensions

Start an extension only after the core evidence chain is coherent. Choose work
that resolves a real limitation rather than adding decoration.

### Compare Two Product Mechanisms

Prototype a materially different response to the same user problem. Keep the
task and research criteria comparable, then explain which mechanism produces
better evidence and why.

### Deepen the Evidence Base

Add a new evidence source such as support data, market documents, operational
records, expert review, or additional user research. Update the ledger and show
which decisions changed.

### Run an Inclusive-Design Review

Investigate accessibility needs, low-confidence users, edge contexts, language,
device constraints, or people affected by the system who are not direct users.
Revise the prototype and research plan accordingly.

### Test a Critical Technical Assumption

Run a bounded technical spike for one assumption about data access, quality,
latency, provider capability, integration, or operating cost. Define the pass,
fail, and stop condition before starting.

### Compare AI Tools or Providers

Repeat one bounded task with another approved AI assistant or model provider.
Use the same context and evaluation criteria. Compare traceability,
controllability, quality, privacy constraints, cost, and required human review.
Do not treat one attractive example as a benchmark.

### Add a More Advanced Prototype Interface

Move beyond the initial rapid-prototyping tool only when the learning question
requires richer interaction, state, collaboration, device access, or
integration. Preserve the evidence chain and explain what the new interface
makes testable that was not testable before.

### Build an Evaluation Set

Create representative, edge, refusal, and failure cases for the central AI
capability. Define expected behaviour, evidence requirements, guardrails, and
who reviews ambiguous results.

### Develop Roadmap Scenarios

Create optimistic, expected, and constrained scenarios based on specific
uncertainties such as capacity, data access, procurement, regulation, or
technical feasibility. Show which decisions remain robust across scenarios.

## Reflection

- Which attractive idea did the evidence cause you to remove or change?
- Where did AI accelerate the work, and where did it create verification work?
- Which artifact most improved the quality of the next decision?
- What part of the recommendation is still most fragile?
- What would you investigate before asking an organisation to invest further?
