# Example Scenarios

Version: `v0.1`

These examples are synthetic.

They are not product reviews, regulatory judgments, or safety determinations.
They exist to make the taxonomy easier to apply.

## Scenario 1: Guideline search assistant

### Description

A clinician asks a tool to retrieve the latest hypertension management guideline and the patient’s recent blood pressure history.

### Likely level

`Level 1 - Retrieval`

### Why

The system surfaces information but does not summarize a plan, rank treatment pathways, or recommend a next step.

### Main risk

Relevant context may be missing, stale, or selectively surfaced.

## Scenario 2: Visit summary generator

### Description

An AI tool turns a raw consultation transcript into a concise visit summary with problem list, medication changes, and follow-up items.

### Likely level

`Level 2 - Structuring`

### Why

The system primarily organizes material into a workflow-ready form. Its influence comes from compression, omission, and salience.

### Main risk

Clinicians may over-trust what the summary includes and miss what it leaves out.

## Scenario 3: Suggested next questions

### Description

A triage assistant proposes the next three questions to ask based on symptoms and prior answers.

### Likely level

`Level 3 - Recommendation`

### Why

The system is no longer just organizing information. It is proposing a path that may shape interpretation and further data collection.

### Main risk

Plausible but weak recommendations may narrow thinking too early.

## Scenario 4: Queue prioritization tool

### Description

An emergency department tool reorders cases in a work queue and highlights one patient as needing immediate attention based on combined clinical and operational signals.

### Likely level

`Level 4 - Direction`

### Why

The system materially steers action through prioritization and timing pressure, even if a human can still override it.

### Main risk

Hidden influence may be mistaken for neutral support.

## Scenario 5: Automatic referral trigger

### Description

An AI-enabled workflow automatically initiates a referral when specific signals are met, with only later retrospective review.

### Likely level

`Level 5 - Autonomous Action`

### Why

The system triggers meaningful downstream action before meaningful interruption or challenge.

### Main risk

Failures become harder to trace because the system is acting, not merely suggesting.

## Borderline cases

Some systems will sit between levels.

Common examples:

- a summarizer that also ranks likely causes
- a recommender that quietly changes the order of tasks
- an agent that can prepare an action but not execute it

In those cases:

1. classify the highest level reached in normal use
2. note the ambiguity
3. record what would move it one level lower or higher
