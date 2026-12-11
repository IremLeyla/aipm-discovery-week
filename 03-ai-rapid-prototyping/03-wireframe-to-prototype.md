# Move from Wireframe to Prototype

Wireframes make flow and information architecture visible before visual polish
creates attachment to a particular design. Use this path when the journey is
complex, several screens must connect, or the team needs to agree on structure.

![Stanford d.school prototyping guidance](../assets/stanford-how-to-prototype.png)

Source: [Stanford d.school, Design Thinking Bootleg](https://dschool.stanford.edu/tools/design-thinking-bootleg), licensed under CC BY-NC-SA 4.0.

## Draw the State Model, Not Only the Screens

Screens show places; a state model shows what can happen. Identify transitions
caused by user action, system response, missing data, permission, failure, and
recovery.

```mermaid
flowchart TD
    Ready[Ready for input]
    Ready --> Valid[Submit valid input]
    Ready --> Invalid[Submit invalid input]
    Invalid --> Validation[Show validation error]
    Validation --> Correct[Correct the input]
    Correct --> Ready
    Valid --> Processing[Process the request]
    Processing --> Success[Show successful result]
    Processing --> Uncertain[Show uncertainty or missing data]
    Processing --> Failure[Show dependency failure]
    Uncertain --> Revise[Revise or escalate]
    Failure --> Recover[Retry or recover]
    Revise --> Ready
    Recover --> Ready
```

Use only the states relevant to the product. The purpose is to expose missing
behaviour before visual design hides it.

## Map the Flow

For the primary journey, define:

1. Entry point and user intent.
2. Information required before action.
3. The core action and any choices.
4. System feedback or intermediate states.
5. Success, failure, and recovery paths.
6. The next meaningful action.

Create frames in Figma, another wireframing tool, or on paper. Use realistic
labels and content so the structure can be evaluated.

## Annotate Behaviour

For each frame, note:

- data displayed and its source;
- interactive elements;
- validation and error behaviour;
- system status and uncertainty;
- what is simulated;
- transition to the next state.

Connect the frames into one complete path and review it before increasing
fidelity.

### Use Realistic Content Early

Placeholder text can conceal layout, comprehension, and trust problems. Use
representative labels, field values, source citations, error explanations, and
long content where the real product would contain them. Keep the data synthetic
and non-sensitive.

## Transfer to the Prototyping Tool

Export clear frame images when direct transfer is unavailable. PNG is suitable
for wireframes containing text and interface elements. Use descriptive file
names and preserve the frame order.

Attach the frames with the product brief:

> Convert these ordered wireframes into an interactive prototype. Preserve the
> flow and information hierarchy. Use realistic content, implement the
> annotated states, and keep simulated data or AI behaviour visibly labelled.
> Do not add pages or product features that are not in the brief.

## Verify the Transfer

Check navigation, state transitions, responsive layout, text hierarchy, form
behaviour, keyboard access, and error recovery. A visually complete screen with
broken transitions is not research-ready.

Verify the path without a mouse, at narrow and wide viewports, with missing or
long content, and after a failed action. These checks reveal structural issues
that a successful desktop happy path will not.

## Deliverable

Produce the annotated wireframe flow, interactive prototype, and a list of
differences introduced during transfer.

## Check Your Understanding

1. Why is a wireframe with only happy-path screens incomplete?
2. What can realistic content reveal before visual polish?
3. Why should transfer differences be recorded?

<details>
<summary>Show solution</summary>

1. It does not define validation, uncertainty, errors, permissions, or recovery,
   so important product behaviour remains undecided.
2. It reveals hierarchy, density, wrapping, comprehension, trust, and edge-case
   problems that placeholders hide.
3. The prototyping tool may silently change the approved flow or structure;
   recording differences makes those changes reviewable decisions.

</details>

## References

- [Figma: Export formats and settings](https://help.figma.com/hc/en-us/articles/13402894554519-Export-formats-and-settings-for-static-designs)
- [W3C: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/)
