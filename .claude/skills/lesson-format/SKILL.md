---
name: lesson-format
description: The mandatory structure for every curriculum lesson. Use whenever teaching any concept, sub-pillar, or topic from plan.md.
---

# Lesson Format (mandatory for every lesson)

Every lesson MUST follow this structure, in this order:

## 1. Definition
≤3 plain sentences. No jargon before it's defined. If a term must appear, define it in the same breath.

## 2. First-principles breakdown
Derive the concept from the constraint that created it, as a short causal chain:
> "The LLM is stateless → nothing survives between calls → THEREFORE something outside the model must carry the facts forward → that thing is state."

Each concept must be derived from the previous pillar's concepts, never introduced as arbitrary fact.

## 3. Analogy (only when genuinely hard)
Drawn from lending/banking wherever possible. Examples:
- Checkpointer = saving a loan file mid-processing so another officer can resume it
- Context window = everything on the officer's desk right now; nothing in the filing cabinet counts
- Tool call = the underwriter asking the valuation desk for a number instead of guessing it
Skip the analogy for easy concepts — forced analogies confuse more than they clarify.

## 4. Mini-build step
The smallest possible hands-on application to the Gold Loan BT agent. Tanveer types the code himself in Pillars 1-5; scaffolding allowed from Pillar 6 with explain-back.

## 5. Skimmable formatting
Tables over prose wherever possible. Short sections. Bold the load-bearing terms. Code blocks always annotated on first appearance of a pattern.
