# Skill Catalog

## Status Legend

- `Core`: central to the architecture
- `Stable-ish`: strong v1 candidate
- `Experimental`: useful but still under merge-watch or heavier field testing

## Core Governance

| Skill | Status | Role |
|---|---|---|
| `reinvention-prevention` | Core | Reuse-first gate before new abstractions or fresh builds |
| `quality-gate` | Core | Universal proceed / revise / merge / defer / stop judge |
| `skill-quality-gate` | Experimental | Narrow skill-only audit profile |
| `preemptive-skill-selector` | Core | Main skill orchestrator, phase lead selection, handoff control |

## Creative Problem Solving

| Skill | Status | Role |
|---|---|---|
| `creative-method-selector` | Core | Routes to the right creative method or sequence |
| `jtbd` | Stable-ish | Reframe the real job behind the request |
| `scamper` | Stable-ish | Structured variation and idea divergence |
| `triz` | Stable-ish | Contradiction-focused inventive problem solving |
| `lateral-thinking` | Stable-ish | Break linear and duplicate reasoning patterns |
| `systems-thinking` | Stable-ish | Model cross-effects, feedback loops, system impacts |
| `creative-problem-solving` | Stable-ish | End-to-end guided creative process |

## Execution Grounding

| Skill | Status | Role |
|---|---|---|
| `evidence-gap-detector` | Core | Identify decision-relevant unknowns |
| `validation-designer` | Core | Design the smallest useful test |
| `bottleneck-locator` | Core | Find the active constraint |
| `execution-slicer` | Core | Shrink large moves into executable first slices |
| `priority-engine` | Core | Rank next actions under real constraints |
| `rollback-designer` | Stable-ish | Make risky actions reversible enough to proceed |
| `intent-clarifier` | Experimental | Minimum viable clarification for fuzzy asks |
| `counterintuition-probe` | Stable-ish | Stress obvious answers with guided counter-explanations |
| `signal-vs-noise-detector` | Experimental | Filter clutter into primary and secondary signals |

## Scientific Evidence

| Skill | Status | Role |
|---|---|---|
| `scientific-method-selector` | Core | Route evidence jobs into search / appraisal / synthesis |
| `literature-search` | Core | Search scholarly sources with trust notes |
| `study-quality-appraiser` | Core | Judge how much trust a study deserves |
| `evidence-synthesizer` | Core | Summarize what the overall evidence supports |

## Merge Watch

These may later be tightened or merged depending on real-world usage:

- `skill-quality-gate` into `quality-gate`
- `intent-clarifier` relative to upstream prompt-refinement systems
- `signal-vs-noise-detector` if its value is not distinct enough in practice
