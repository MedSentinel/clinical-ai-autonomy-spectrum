# Clinical AI Autonomy Spectrum

Version: `v0.1`

## Purpose

This taxonomy is a simple framework for describing how much practical influence a clinical AI system has over healthcare work.

The goal is not to judge whether a system is good or bad.
The goal is to make its operational role easier to describe.

In particular, this framework asks:

When does a system move from supporting work to shaping a decision?

## Important note

This is a conceptual framework for public discussion.

It is not medical, legal, or regulatory advice.
It is not a compliance standard.
It is not a safety certification method.

## The spectrum

| Level | Name | Core function | Primary risk |
| --- | --- | --- | --- |
| 1 | Retrieval | Finds and surfaces information | Missing, irrelevant, or misleading context |
| 2 | Structuring | Organizes and summarizes information for workflow use | Over-trust in condensed or incomplete representations |
| 3 | Recommendation | Suggests an interpretation, option, or next step | Deference to plausible but weak recommendations |
| 4 | Direction | Shapes action through prioritization, escalation, or implicit steering | Hidden clinical influence without clear accountability |
| 5 | Autonomous Action | Initiates or executes meaningful downstream action with limited human interruption | Loss of meaningful oversight and harder failure tracing |

## Level 1: Retrieval

### Definition

The system surfaces information but does not meaningfully organize, rank, or recommend a clinical path.

### Typical examples

- retrieving guidelines
- surfacing lab history
- locating prior notes
- pulling policy or protocol documents

### Why it matters

Retrieval systems can still shape outcomes through omission, ranking, or stale context, but their direct influence is usually lower than systems that interpret or recommend.

### Boundary question

Is the system only finding information, or is it already deciding what deserves attention first?

## Level 2: Structuring

### Definition

The system organizes information into a more usable form, such as a summary, structured note, ranked input list, or workflow-ready representation.

### Typical examples

- visit summaries
- chart condensation
- converting raw inputs into structured fields
- workflow-oriented triage preparation

### Why it matters

Structuring reduces friction, but it also changes what a human sees first and what gets compressed or dropped.

### Boundary question

Is the system merely organizing material, or is its structure already nudging the user toward one reading of the case?

## Level 3: Recommendation

### Definition

The system suggests an interpretation, option, candidate action, or next step that a clinician or operator may accept, reject, or compare.

### Typical examples

- suggesting follow-up questions
- proposing likely pathways
- ranking likely options
- recommending candidate documentation, coding, or routing actions

### Why it matters

Recommendation is often where usefulness becomes more obvious and where deference risk increases.

### Boundary question

Can the user realistically challenge the recommendation, or does the system’s framing make disagreement less likely in practice?

## Level 4: Direction

### Definition

The system does not merely recommend. It shapes action through prioritization, escalation, routing, timing pressure, or default paths that can materially influence what happens next.

### Typical examples

- escalating one patient or task over another
- steering a clinician toward one branch of action
- narrowing attention to a preferred pathway
- generating a default operational next move that is likely to be accepted

### Why it matters

This is often where “support” language becomes too weak. The system may not make a final clinical decision, but it can still exert real directional pressure.

### Boundary question

Is the system still helping the user think, or is it quietly becoming part of the mechanism that decides?

## Level 5: Autonomous Action

### Definition

The system initiates, triggers, or executes a meaningful downstream step with limited interruption, review, or reversal before impact.

### Typical examples

- executing workflow transitions automatically
- triggering orders, referrals, or escalations
- completing downstream actions without meaningful pause
- coordinating chained actions that are difficult to inspect step by step

### Why it matters

At this level, oversight, accountability, and traceability become much harder to manage. Failure may no longer be a single bad output. It may be a chain problem.

### Boundary question

Is there still a real human review point, or has the human become symbolic rather than meaningfully in control?

## How to use this framework

This spectrum can be used to:

- describe what a system actually does
- compare product claims with practical influence
- discuss where safety review should become more demanding
- make public conversations about `agentic` clinical AI more concrete

## What this framework does not do

It does not:

- decide whether a system is clinically valid
- determine regulatory status
- replace risk management
- certify safe deployment

## Open questions for later versions

- Should `Direction` be split into separate workflow and clinical influence levels?
- Should this taxonomy distinguish administrative autonomy from clinical autonomy?
- Should reversibility be its own dimension rather than folded into the main spectrum?
- Should a later version add example scenarios or a small JSON schema?
