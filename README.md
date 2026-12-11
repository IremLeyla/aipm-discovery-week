# AIPM Discovery Week

This repository is an end-to-end product discovery project for AI PMs. Each
group takes an original challenge from product scoping through evidence-led
discovery, rapid prototyping, user research, MVP definition, roadmapping, and
delivery planning. AI tools may accelerate research preparation, synthesis,
artifact creation, and prototyping, while the PM team remains accountable for
evidence, responsible use, scope, and final decisions.

## Project at a Glance

The project narrows an opportunity, tests it through discovery and research,
then turns the resulting evidence into a bounded delivery plan.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial","primaryTextColor":"#172033","lineColor":"#64748B"},"flowchart":{"curve":"basis","nodeSpacing":36,"rankSpacing":52}}}%%
flowchart LR
    Goal[Move from an AI idea<br/>to a defensible MVP plan]
    subgraph Scope["<b>1. Frame the Opportunity</b>"]
        direction TB
        Direction[Select a product direction]
        Model[Draft the business model]
        Responsibility[Assess responsible AI<br/>and scope boundaries]
        Direction --> Model --> Responsibility
    end
    subgraph Learn["<b>2. Discover, Prototype and Research</b>"]
        direction TB
        Discovery[Investigate users,<br/>problems and alternatives]
        Prototype[Build a testable prototype]
        Research[Collect and interpret<br/>research evidence]
        Evidence[Evidence-backed<br/>product direction]
        Discovery --> Prototype --> Research --> Evidence
        Research -. Revise assumptions .-> Discovery
    end
    subgraph Plan["<b>3. Plan the MVP</b>"]
        direction TB
        Outcomes[Define outcomes<br/>and the MVP hypothesis]
        Roadmap[Sequence Now, Next<br/>and Later]
        Delivery[Prioritized roadmap,<br/>stories and delivery plan]
        Outcomes --> Roadmap --> Delivery
    end
    Goal --> Scope --> Learn --> Plan
    classDef goal fill:#172033,color:#FFFFFF,stroke:#172033,stroke-width:2px;
    classDef input fill:#FFFFFF,color:#172033,stroke:#4677A8,stroke-width:1.5px;
    classDef work fill:#FFFFFF,color:#172033,stroke:#3B8A5A,stroke-width:1.5px;
    classDef output fill:#FFFFFF,color:#172033,stroke:#B77A1F,stroke-width:1.5px;
    class Goal goal;
    class Direction,Model,Responsibility input;
    class Discovery,Prototype,Research,Evidence work;
    class Outcomes,Roadmap,Delivery output;
    style Scope fill:#F5F9FD,stroke:#9BB8D2,stroke-width:1.5px;
    style Learn fill:#F4FAF6,stroke:#9DC8AD,stroke-width:1.5px;
    style Plan fill:#FFFAEF,stroke:#D7B66B,stroke-width:1.5px;
```

## Session Outcomes

The five modules form one continuous project, but each session ends with a
result that can be shown and reviewed independently.

| Session | Showable result | Decision unlocked |
|---|---|---|
| **01 - AI Product Scoping** | A scoping decision pack covering the selected opportunity, business model, responsible-AI constraints, and discovery brief | Proceed with discovery, reframe the opportunity, or stop |
| **02 - AI Product Discovery** | An evidence-backed opportunity recommendation comparing the current situation, simpler responses, and the concept selected for testing | Prototype, research first, reframe, or stop |
| **03 - AI Rapid Prototyping** | A live prototype walkthrough showing one complete journey, important states, and clearly labelled simulation boundaries | Use the prototype in research or revise it first |
| **04 - AI User Research** | A research readout connecting source records, patterns, contradictions, product changes, and measurement needs | Revise the direction, continue validation, or move to MVP planning |
| **05 - AI Roadmap Planning** | An MVP investment recommendation with outcomes, scope boundaries, roadmap, and feasible delivery plan | Invest, pilot, research further, or stop |

## Learning Objectives

By the end of this repository, you should be able to:

- Select and frame an AI product opportunity without committing prematurely to
  a solution.
- Draft a business model and identify the assumptions on which it depends.
- Integrate responsible-AI considerations into product scope and validation.
- Distinguish user evidence, market evidence, assumptions, and AI-generated
  hypotheses.
- Synthesize research into personas, jobs to be done, pain points, and product
  opportunities.
- Build a prototype whose fidelity matches the question being tested.
- Use synthetic research as preparation without presenting it as user evidence.
- Plan real-user research and connect findings to measurable product decisions.
- Define an MVP hypothesis, outcome measures, and explicit scope boundaries.
- Build a Now-Next-Later roadmap linked to evidence, dependencies, and risk.
- Translate roadmap initiatives into feasible deliverables, user stories,
  acceptance criteria, and tasks.
- Use AI as a research and planning partner while retaining human
  accountability for evidence and decisions.

## Learning Path

The modules build on each other in order.

### 01 - AI Product Scoping

Select a product direction, test its business logic, assess responsible-AI
concerns, and define a bounded discovery scope.

| File | Description |
|---|---|
| [**01 - Select the Product Direction**](01-ai-product-scoping/01-select-product-direction.md) | Compare ideas and select one opportunity using explicit criteria. |
| [**02 - Draft the Business Model**](01-ai-product-scoping/02-draft-business-model.md) | Connect users, value, channels, operations, partners, costs, and value capture. |
| [**03 - Review Responsible AI**](01-ai-product-scoping/03-review-responsible-ai.md) | Identify affected people, material risks, human oversight, and validation needs. |
| [**04 - Bound the Discovery Scope**](01-ai-product-scoping/04-bound-discovery-scope.md) | Define the hypothesis, discovery questions, constraints, exclusions, and success evidence. |

### 02 - AI Product Discovery

Investigate users and problems, generate credible alternatives, and decide
which opportunity deserves prototyping.

| File | Description |
|---|---|
| [**01 - Calibrate the Product Context**](02-ai-product-discovery/01-calibrate-product-context.md) | Establish the user, problem, proposed value, evidence, and most important unknowns. |
| [**02 - Investigate Users and Problems**](02-ai-product-discovery/02-investigate-users-and-problems.md) | Develop provisional personas and jobs to be done, then identify pain-point hypotheses. |
| [**03 - Generate and Test Opportunities**](02-ai-product-discovery/03-generate-and-test-opportunities.md) | Compare possible responses with existing alternatives and design validation experiments. |
| [**04 - Synthesize and Stress-Test**](02-ai-product-discovery/04-synthesize-and-stress-test.md) | Consolidate findings, expose fragile assumptions, and recommend what to prototype. |

### 03 - AI Rapid Prototyping

Turn the selected opportunity into an interactive artifact designed to answer
a specific product question.

| File | Description |
|---|---|
| [**01 - Prototype from a Brief**](03-ai-rapid-prototyping/01-prototype-from-a-brief.md) | Translate the product brief into a focused user flow and first prototype. |
| [**02 - Prototype from a Reference**](03-ai-rapid-prototyping/02-prototype-from-a-reference.md) | Use sketches, screenshots, or existing interfaces without copying their assumptions. |
| [**03 - Move from Wireframe to Prototype**](03-ai-rapid-prototyping/03-wireframe-to-prototype.md) | Turn a low-fidelity flow into an interactive prototype with realistic states. |
| [**04 - Build the Team Prototype**](03-ai-rapid-prototyping/04-build-team-prototype.md) | Produce one coherent prototype and prepare it for research. |

### 04 - AI User Research

Use synthetic research as preparation, then design credible research with real
users and connect findings to product decisions.

| File | Description |
|---|---|
| [**01 - Run Synthetic Interviews Carefully**](04-ai-user-research/01-run-synthetic-interviews-carefully.md) | Rehearse interview questions without presenting generated responses as evidence. |
| [**02 - Analyse Patterns and Bias**](04-ai-user-research/02-analyse-patterns-and-bias.md) | Identify contradictions, limitations, and hypotheses that require validation. |
| [**03 - Plan Real-User Research**](04-ai-user-research/03-plan-real-user-research.md) | Define participants, tasks, probes, consent, and evidence capture. |
| [**04 - Connect Research to Data Strategy**](04-ai-user-research/04-connect-research-to-data-strategy.md) | Link qualitative findings to product measures, instrumentation, and future research. |

### 05 - AI Roadmap Planning

Turn validated learning into a feasible MVP direction and a traceable delivery
plan.

| File | Description |
|---|---|
| [**01 - Define the MVP and Outcomes**](05-ai-roadmap-planning/01-define-mvp-and-outcomes.md) | Select the smallest coherent value test and define measurable outcomes. |
| [**02 - Build the Product Roadmap**](05-ai-roadmap-planning/02-build-product-roadmap.md) | Organise initiatives into Now, Next, and Later confidence horizons. |
| [**03 - Map Technical Delivery**](05-ai-roadmap-planning/03-map-technical-delivery.md) | Break initiatives into relevant technical and operational deliverables. |
| [**04 - Estimate and Prioritize**](05-ai-roadmap-planning/04-estimate-and-prioritize.md) | Compare value, evidence, effort, dependencies, risk, and capacity. |
| [**05 - Prepare Stories and Tasks**](05-ai-roadmap-planning/05-prepare-stories-and-tasks.md) | Translate approved scope into stories, acceptance criteria, enablers, and tasks. |

### Additional Folders and Files

| File / Folder | Description |
|---|---|
| [**Discovery Week Handout**](06-discovery-week-handout.md) | End-to-end assignment, deliverables, approval gates, completion criteria, and optional extensions. |
| [**Capstone Requirements**](07-capstone-requirements.md) | Four-week capstone deliverables, workflow, weekly PM rotation, midpoint stakeholder presentation, and completion requirements. |
| [**assets**](assets/) | Local, attributed diagrams and worksheets from authoritative design, research, responsible-AI, and roadmapping sources. |
| [**templates**](templates/) | Reusable structures for scoping, evidence, prototyping, research, measurement, roadmapping, delivery, and AI collaboration. |
| [**LICENSE**](LICENSE) | MIT license for the repository. |

## Setup

> [!NOTE]
> Throughout these steps, text in angle brackets like `<repo-name>` is a
> placeholder. Replace it including the `< >` brackets with your own value.
> For example, `cd <repo-name>` becomes `cd aipm-discovery-week`.

### 1. Create the Repository from the Template

Click **Use this template** on GitHub.

When creating the repository:

- Set yourself as the **Owner**
- Choose a repository name
- Disable **Include all branches**
- Click **Create repository**

> [!IMPORTANT]
> If you are working in pairs or groups, only one person should complete this
> step.

---

### 2. Add Collaborators (Pairs/Groups Only)

If working with teammates:

1. Open the repository on GitHub
2. Go to **Settings -> Collaborators**
3. Add your teammates as collaborators
4. Share the repository link with your team

Teammates should accept the invitation before continuing.

---

### 3. Clone the Repository

Copy the SSH URL from the **Code** button on GitHub, then run:

```bash
git clone <copied-ssh-url>
```

The copied SSH URL will look like:
`git@github.com:<your-username>/<repo-name>.git`.

---

### 4. Move into the Project Folder

No Python environment is required for this repository.

```bash
cd <repo-name>
```

---

### 5. Open the Project Files

Open `README.md`, then read the
[Discovery Week Handout](06-discovery-week-handout.md). Work through modules
`01` to `05` in order, using the lesson files and supplied
[templates](templates/) when each session introduces them. The files are plain
Markdown and can be read directly on GitHub or in a local editor.

When Discovery Week is complete, use the
[Capstone Requirements](07-capstone-requirements.md) to carry the evidence,
prototype, and roadmap into the four-week capstone.

## AI Collaboration Guidelines

Conversational AI and coding agents may structure supplied information,
generate alternatives, challenge assumptions, draft artifacts, and help build
a prototype. Their output is not evidence about users, markets, feasibility,
or legal compliance. Keep evidence, inference, assumption, decision, and
synthetic material visibly separate. Verify consequential claims against
reliable sources, do not enter sensitive data into an unapproved tool, and use
the [AI collaboration log](templates/ai-collaboration-log.md) for material
contributions. Final product and delivery decisions remain human decisions.

## References & Further Reading

- [Strategyzer: Business Model Canvas](https://www.strategyzer.com/library/the-business-model-canvas): the nine-block business-model framework used in Module 01.
- [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework): a practical framework for mapping, measuring, and managing AI risk.
- [Design Council: The Double Diamond](https://www.designcouncil.org.uk/our-resources/the-double-diamond/): a model for divergent and convergent discovery work.
- [Stanford d.school: Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg): practical methods for framing, ideation, prototyping, and testing.
- [GOV.UK Service Manual: User Research](https://www.gov.uk/service-manual/user-research): guidance for planning and conducting research with real users.
- [Google PAIR: People + AI Guidebook](https://pair.withgoogle.com/guidebook/): guidance for connecting user needs, AI capabilities, errors, feedback, and trust.
- [Atlassian: Product Roadmaps](https://www.atlassian.com/agile/product-management/roadmaps): an introduction to outcome-oriented and adaptive product roadmaps.
