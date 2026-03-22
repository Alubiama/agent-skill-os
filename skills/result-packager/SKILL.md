---
name: result-packager
description: Standardize final outputs into concise, actionable summaries. Use at the end of each task phase and final delivery to ensure clear status, what changed, risks, and next steps.
---

# Result Packager

## Goal

Deliver clear outcomes without noise so decisions and handoff are fast.

## Output Format

Return:

1. `status` (`done`, `partial`, `blocked`)
2. `what_changed`
3. `verification`
4. `risks_or_gaps`
5. `next_steps` (if any)

## Packaging Rules

- Keep summary concise and specific.
- Include file references for code/config changes.
- Separate confirmed facts from assumptions.
- Mention any unrun tests or blocked checks.

## Guardrails

- Do not dump raw logs unless user asks.
- Keep technical detail proportional to task complexity.
