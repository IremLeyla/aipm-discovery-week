# Prototype from a Brief

A rapid prototype is a research instrument. It should represent enough of the
experience to answer a learning question without implying that the underlying
business, data, or technical system already exists.

Lovable is recommended for this module because it can turn a structured brief
into an interactive web prototype. The same method can be used with another
tool that supports the required interaction and fidelity.

Use the [prototype-contract template](../templates/prototype-contract.md) to
keep the learning question, build boundary, and research handoff connected.

## Prototype, Proof of Concept, or MVP?

| Artifact | Primary question | What it may simulate | What it should not claim |
|---|---|---|---|
| Prototype | Can people understand or use the proposed experience? | Data, integrations, AI output, business process | Production feasibility or market demand |
| Technical proof of concept | Can a risky capability work under defined conditions? | Surrounding product experience | User value, adoption, or operability at scale |
| MVP | Can the smallest operational product create and measure value? | Little; the value path must genuinely work | The full future product |

The same screen can appear in all three, but the evidence and decision are
different. Label the artifact accurately.

## Define the Prototype Question

Complete this sentence before opening the prototyping tool:

> We need to learn whether [specific user] can understand or complete [task]
> using [proposed interaction], and what prevents success.

Choose the lowest fidelity that can answer the question. Visual polish may be
necessary for trust or comprehension research, but it is not a substitute for
a coherent task flow.

### Match Fidelity to the Risk

| Learning question | Suitable starting point |
|---|---|
| Is the task or value proposition understandable? | Storyboard, concept card, or static sketch |
| Does the information order support the task? | Wireframe or clickable flow |
| Can users complete the interaction and recover from errors? | Interactive prototype with realistic states |
| Does visual treatment affect credibility or trust? | Higher-fidelity interface with realistic content |
| Can the underlying capability meet a threshold? | Separate technical spike or proof of concept |

Do not increase fidelity merely because the tool makes it easy. More realism
can cause participants and stakeholders to infer evidence the team does not
have.

## Prepare the Build Brief

Include:

- product and user context;
- one primary journey and success state;
- pages or views required for that journey;
- realistic content and sample data;
- inputs, outputs, and important interactions;
- loading, empty, error, and uncertainty states;
- accessibility and responsive behaviour;
- data or capability simulations that must be labelled;
- features explicitly out of scope.

Do not ask for a generic "professional app." Describe the user task, hierarchy,
content, behaviour, and constraints.

## Generate in Controlled Steps

Start with the journey and shared structure, then add components one at a time.
For example:

> Build the first version of this product using the supplied brief. Start with
> navigation, the primary task flow, and realistic content. Do not add features
> outside the brief. Ask questions before building if the user, workflow, or
> success state is ambiguous.

Review the result before asking for another component. Keep a short change log
containing the request, observed result, accepted change, and unresolved issue.

## Watch for Generated-Interface Defaults

AI prototyping tools often produce plausible patterns that are unrelated to the
research question. Check for:

- invented dashboard metrics or social proof;
- navigation to features outside the brief;
- empty calls to action such as "Get started" without a concrete task;
- generic cards that hide information hierarchy;
- happy-path-only behaviour;
- inaccessible contrast, focus, labels, or touch targets; and
- AI output presented without sources, uncertainty, correction, or escalation.

Remove unsupported content instead of explaining it away during the test.

## Evaluate the First Version

Walk through the prototype as the target user and check:

- Can the user identify the next action?
- Does every screen contribute to the learning question?
- Are system status and errors visible?
- Are simulated AI capabilities and data clearly represented?
- Is the success state observable?
- Does the prototype accidentally promise unavailable functionality?

## Deliverable

Produce a working first version, the prototype question, a brief description of
simulated functionality, and a list of issues for the next iteration.

## Check Your Understanding

1. Why does a polished prototype not demonstrate technical feasibility?
2. When is a static storyboard more useful than an interactive app?
3. What is the risk of leaving generated features in the prototype?

<details>
<summary>Show solution</summary>

1. The interface may simulate data, integrations, model quality, security, and
   operational behaviour that have not been built or tested.
2. When the question concerns the concept, sequence, or value proposition and
   interaction detail would add cost or false realism.
3. Participants may react to unsupported scope, and the team may mistake tool
   defaults for evidence-backed product decisions.

</details>

## References

- [Lovable: Prompting best practices](https://docs.lovable.dev/prompting/prompting-one)
- [Stanford d.school: Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg)
