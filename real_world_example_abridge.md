# Real-World Example: Abridge

Version: `v0.1`

## Why this example

Abridge is a useful test case because its public product language spans more than one level of the spectrum.

It presents itself not only as documentation support, but also as a system that:

- prepares context before the visit
- captures conversations during the encounter
- surfaces clinical decision support
- identifies care gaps
- supports orders
- handles downstream documentation and follow-up preparation

That makes it a better classification exercise than a simple ambient scribe description.

## Sources reviewed

- Abridge homepage: [Generative AI for Clinical Conversations](https://www.abridge.com/)
- Specific public product language reviewed on June 17, 2026:
  - "Pulls together patient history, prior visits, and relevant context"
  - "surfacing clinical decision support, identifying care gaps, and supporting orders"
  - "Finalized notes, coding specificity, orders, and patient summaries, ready for review, billing, and follow-up"

## Classification

- **Primary level:** `Level 4 - Direction`
- **Secondary levels present:** `Level 1 - Retrieval`, `Level 2 - Structuring`, `Level 3 - Recommendation`
- **Confidence:** `Medium`

This is a cautious public classification based on product-language evidence, not an audit of internal system behavior.

## Why Level 4 fits best

On the public evidence reviewed, Abridge appears to do more than retrieve information or generate draft notes.

Its product framing suggests a system that:

- brings forward selected context before the visit
- shapes what is visible during the encounter
- surfaces decision support and care gaps in real time
- participates in the operational flow around orders and follow-up

That combination goes beyond simple structuring.
It starts to steer attention and workflow in a way that can materially influence what happens next, even if the clinician remains the formal decision-maker.

That is the core logic of `Direction`.

## Why this is not clearly Level 5

Based on the public material reviewed, there is not enough evidence to say the system autonomously initiates meaningful downstream clinical action without a meaningful human interruption point.

The public language reviewed still emphasizes review.

So the cautious classification is:

- clearly above `Structuring`
- plausibly above `Recommendation`
- not yet clearly demonstrated as `Autonomous Action`

## Practical influence breakdown

### Retrieval

Yes.
The product says it pulls together patient history, prior visits, and relevant context before the visit.

### Structuring

Yes.
The product clearly supports draft and finalized documentation, coding specificity, and patient summaries.

### Recommendation

Yes, likely.
Public references to surfacing decision support and identifying care gaps imply a recommendation layer, even if the exact mechanism is not publicly detailed.

### Direction

Yes, likely.
Real-time care-gap surfacing, contextual foregrounding, and support around orders can shape action and timing, not just information display.

### Autonomous Action

Not established from the public materials reviewed.

## Main risk questions

- When a system surfaces care gaps or decision support in real time, how much deference does that create in practice?
- If order-related support becomes tightly integrated into workflow, where does support end and directional pressure begin?
- Can clinicians meaningfully inspect what was foregrounded, omitted, or prioritized?
- If the system influences action across several small steps, is failure still easy to trace?

## MedSentinel interpretation

The important point is not whether Abridge is "good" or "bad."

The useful observation is that ambient documentation tools can evolve into workflow-shaping systems without changing the comforting language often used around them.

That is exactly why the autonomy spectrum matters.

The label may sound modest.
The practical influence may be larger.
