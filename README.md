# Clinical AI Autonomy Spectrum

A small public framework from MedSentinel for thinking about where clinical AI systems move from retrieval and workflow support toward recommendation, directional influence, and autonomous action.

This is a conceptual artifact for discussion, critique, and iteration.

It is not:

- medical advice
- legal advice
- regulatory advice
- a compliance checklist
- a certification framework

## Why this exists

Health AI systems are increasingly described with terms like `copilot`, `agent`, `assistant`, `decision support`, and `autonomous`.

Those labels often hide an important question:

At what point does a system stop supporting work and start shaping clinical judgment or action in a meaningful way?

This repository offers a compact taxonomy to make that boundary easier to discuss.

## Current contents

- [autonomy_levels.md](./autonomy_levels.md): the v0.1 spectrum
- [example_scenarios.md](./example_scenarios.md): short synthetic scenarios showing how the levels can be applied
- [classification_template.yaml](./classification_template.yaml): a lightweight template for classifying a system or feature
- [real_world_example_abridge.md](./real_world_example_abridge.md): a cautious example of how the taxonomy can be applied to a real product

## Quick view

| Level | Name | Short description |
| --- | --- | --- |
| 1 | Retrieval | Finds and surfaces relevant information |
| 2 | Structuring | Organizes information into workflow-ready form |
| 3 | Recommendation | Suggests an interpretation or next step |
| 4 | Direction | Steers action through ranking, defaults, or escalation |
| 5 | Autonomous Action | Initiates meaningful downstream action with limited interruption |

## At-a-glance diagram

```mermaid
flowchart LR
    A["1. Retrieval<br/>Finds information"] --> B["2. Structuring<br/>Organizes information"]
    B --> C["3. Recommendation<br/>Suggests a next step"]
    C --> D["4. Direction<br/>Shapes action"]
    D --> E["5. Autonomous Action<br/>Initiates action"]
```

Read the spectrum from left to right:

- practical influence increases
- human override often becomes harder in practice
- oversight and traceability demands usually increase
- failures become less like a single bad answer and more like a workflow problem

## How to use it

This taxonomy works best when you apply it to a specific feature, workflow, or claim.

For example:

1. Define the unit of analysis.
2. Describe what the system actually does, not just what marketing calls it.
3. Ask which level best matches its practical influence.
4. Note the primary risk created by that level.
5. Record any ambiguity or disagreement.

You can use [classification_template.yaml](./classification_template.yaml) as a starting point.

## Scope

This framework is designed for:

- editorial analysis
- product critique
- safety discussion
- developer-facing framing
- research discussion

It is not designed to replace formal clinical validation, risk management, or regulatory review.

## Versioning

Current version: `v0.1`

This first version is intentionally small. It is meant to be understandable, arguable, and easy to extend.

## Design choices in v0.1

- It focuses on operational influence, not model architecture.
- It classifies the role a system plays in practice, not its legal status.
- It keeps the spectrum one-dimensional on purpose, even though real systems may vary by reversibility, auditability, and clinical context.

## Suggested interpretation rule

If a system appears to span multiple levels, classify it by the highest level it can reach in normal use, then note the lower levels it also contains.
