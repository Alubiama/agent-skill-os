# Architecture

## Overview

This repository packages a layered skill architecture rather than a flat library.

The stack is designed around four questions:

1. Is the request well-formed enough to act on?
2. Are we about to reinvent something that already exists?
3. Which skill should lead this phase?
4. Does this direction deserve more execution effort?

## Layer Model

### 1. Governance

Purpose:

- control entry into the stack
- prevent waste
- orchestrate handoffs
- judge whether work should proceed

Primary skills:

- `reinvention-prevention`
- `quality-gate`
- `preemptive-skill-selector`

### 2. Creative Problem Solving

Purpose:

- route ambiguous or innovation-heavy tasks
- choose the right creative method instead of forcing generic brainstorming

Primary skills:

- `creative-method-selector`
- `jtbd`
- `scamper`
- `triz`
- `lateral-thinking`
- `systems-thinking`
- `creative-problem-solving`

### 3. Execution Grounding

Purpose:

- connect ideas to reality
- reduce uncertainty
- find constraints
- shrink large steps
- prioritize under pressure

Primary skills:

- `evidence-gap-detector`
- `validation-designer`
- `bottleneck-locator`
- `execution-slicer`
- `priority-engine`
- `rollback-designer`
- `intent-clarifier`
- `counterintuition-probe`
- `signal-vs-noise-detector`

### 4. Scientific Evidence

Purpose:

- search research
- assess study quality
- synthesize evidence conservatively

Primary skills:

- `scientific-method-selector`
- `literature-search`
- `study-quality-appraiser`
- `evidence-synthesizer`

## Handoff Philosophy

Each layer should hand off to the next only when its core job is complete.

Examples:

- `reinvention-prevention` should hand off once reuse / adapt / build_new is clear.
- `creative-method-selector` should hand off once the route is chosen.
- `validation-designer` should hand off once the smallest useful test is clear.
- `study-quality-appraiser` should hand off once evidence quality is explicit enough for synthesis.

## Why This Is Not One Skill

Large all-in-one skills tend to:

- hide uncertainty
- blur responsibilities
- overuse methods
- make debugging harder

This architecture keeps roles narrow and lets orchestration happen through explicit stack management.

## Alpha Notes

- Several skills are intentionally conservative.
- A few may later merge if field usage shows overlap.
- The system is designed to improve through repeated roast cycles and real-world use, not through static completeness.
