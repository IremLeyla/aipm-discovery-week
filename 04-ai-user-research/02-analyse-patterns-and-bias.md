# Analyse Patterns and Bias

Pattern analysis should preserve the source and strength of each signal.
Combining synthetic and real material without labels creates false confidence
and makes the final product decision impossible to audit.

## Pattern Does Not Mean Prevalence

A qualitative pattern is a recurring or consequential relationship in the
observed material. It can explain how or why something happens and help create
a product hypothesis. It does not by itself estimate how often the pattern
occurs in the population.

Use confidence dimensions instead of a single impression:

| Dimension | Question |
|---|---|
| Source quality | Is the material direct, relevant, and inspectable? |
| Repetition | Does the pattern appear across independent records? |
| Consequence | Does even one occurrence create a material problem? |
| Contradiction | Which records weaken or limit the pattern? |
| Coverage | Which relevant people or contexts are absent? |
| Triangulation | Does another method or data source support the interpretation? |

## Separate the Evidence Types

| Type | What it can support | Main limitation |
|---|---|---|
| Direct observation | What a participant did in the observed context | Small or unrepresentative sample |
| Participant statement | What a participant said or recalled | Memory, social desirability, and stated-behaviour gaps |
| Product or operational data | Recorded behaviour at scale | Missing context and instrumentation bias |
| External research | Patterns established by another credible source | Different population or context |
| Synthetic response | Interview rehearsal and hypothesis generation | No lived experience or independent behaviour |
| Team inference | Interpretation connecting available signals | Depends on assumptions and reasoning quality |

## Build a Pattern Table

| Pattern or tension | Supporting records | Contradicting records | Evidence type | Confidence | Research need |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

Include differences between segments and negative cases. A finding that appears
only because similar AI responses repeat the same generic language is not a
user pattern.

### Preserve the Unit of Evidence

Do not split one participant's repeated statement into several votes. Do not
count an AI summary, the source notes it summarizes, and a slide derived from
those notes as three independent sources. Record where each item originated.

## Audit for Bias and Missing Context

Review:

- overly positive or cooperative responses;
- invented motivations or emotional states;
- stereotypes embedded in personas;
- missing organisational, cultural, accessibility, or power constraints;
- participants excluded by the recruitment plan;
- questions that reveal the expected answer;
- contradictions that synthesis may have flattened.

![Google PAIR worksheet for auditing AI error types and user stakes](../assets/pair-error-audit.png)

Source: [Google PAIR, People + AI Guidebook Worksheets](https://pair.withgoogle.com/worksheet/People%20%2B%20AI%20Guidebook%20-%20All%20Worksheets.pdf), licensed under CC BY-NC-SA 4.0.

## Use AI Without Losing Traceability

An AI assistant may cluster anonymised notes if every excerpt retains a stable
record ID.

> Cluster these records by behaviour, friction, expectation, and contradiction.
> Preserve every record ID and keep synthetic, direct, and inferred material
> separate. Show negative cases. Do not estimate prevalence or add motivations
> that are not present in the records.

Manually compare the output with the source notes. Record merged, split, or
rejected clusters.

## Turn Patterns Into Testable Hypotheses

Use this structure:

> In [context], [behavioural group] may [behaviour or difficulty] because
> [interpretation]. We observed this in [record IDs]. It would be weakened by
> [contradicting evidence or test result].

Keep the interpretation conditional. Research synthesis can guide a decision
without pretending to reveal a universal cause.

## Deliverable

Produce a traceable pattern table and three prioritized hypotheses for real
research. Each hypothesis should state what evidence would support or weaken it.

## Check Your Understanding

1. Why should repeated statements from one person not be counted as several
   independent signals?
2. What is the purpose of a negative case?
3. How can a rare observation still be product-critical?

<details>
<summary>Show solution</summary>

1. They have one origin and do not increase coverage of people or contexts.
2. It tests the boundary of an interpretation and prevents the synthesis from
   flattening important differences.
3. The consequence may be severe, such as exclusion, data exposure, unsafe
   action, or complete task failure.

</details>

## References

- [GOV.UK Service Manual: Analyse a research session](https://www.gov.uk/service-manual/user-research/analyse-a-research-session)
- [Google PAIR Guidebook](https://pair.withgoogle.com/guidebook/)
