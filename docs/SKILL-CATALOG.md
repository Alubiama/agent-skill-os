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
| `assumption-auditor` | Stable-ish | Surface and rank the assumptions carrying a proposal |
| `validation-designer` | Core | Design the smallest useful test |
| `bottleneck-locator` | Core | Find the active constraint |
| `execution-slicer` | Core | Shrink large moves into executable first slices |
| `priority-engine` | Core | Rank next actions under real constraints |
| `rollback-designer` | Stable-ish | Make risky actions reversible enough to proceed |
| `intent-clarifier` | Experimental | Minimum viable clarification for fuzzy asks |
| `counterintuition-probe` | Stable-ish | Stress obvious answers with guided counter-explanations |
| `signal-vs-noise-detector` | Experimental | Filter clutter into primary and secondary signals |

## Risk and Guardrails

| Skill | Status | Role |
|---|---|---|
| `failure-mode-scanner` | Stable-ish | Identify the most plausible and damaging failure paths |
| `guardrail-designer` | Stable-ish | Convert risk into explicit operating limits |
| `post-change-monitor-planner` | Stable-ish | Define what to watch after a change goes live |

## Synthesis and Compression

| Skill | Status | Role |
|---|---|---|
| `option-compressor` | Stable-ish | Collapse many options into a few distinct paths |
| `pattern-synthesizer` | Stable-ish | Extract reusable patterns from repeated cases |
| `decision-memo-builder` | Stable-ish | Compress long reasoning into a concise decision memo |

## Scientific Evidence

| Skill | Status | Role |
|---|---|---|
| `scientific-method-selector` | Core | Route evidence jobs into search / appraisal / synthesis |
| `literature-search` | Core | Search scholarly sources with trust notes |
| `study-quality-appraiser` | Core | Judge how much trust a study deserves |
| `evidence-synthesizer` | Core | Summarize what the overall evidence supports |
| `claim-vs-evidence-checker` | Stable-ish | Check whether a claim is stronger than its evidence |
| `research-gap-detector` | Stable-ish | Identify what the literature still does not answer well |

## Philosophical Cognition

| Skill | Status | Role |
|---|---|---|
| `abductive-leap` | Experimental | Form the best current explanation from partial signals |
| `language-trap-detector` | Stable-ish | Find where wording distorts the reasoning |
| `emergent-pattern-detector` | Experimental | Detect when repeated signals become a real pattern |

## Merge Watch

These may later be tightened or merged depending on real-world usage:

- `skill-quality-gate` into `quality-gate`
- `intent-clarifier` relative to upstream prompt-refinement systems
- `signal-vs-noise-detector` if its value is not distinct enough in practice
