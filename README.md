# Agent Skill OS: Skills 3000

> A public-alpha skill stack for running idea refinement, anti-reinvention checks, creative routing, execution grounding, and scientific evidence workflows inside agent-driven chats.

## Status

- Version: `v1 alpha`
- Maturity: experimental but usable
- Focus: thinking operations, not just prompt snippets
- Intended runtime: Codex-style local skill systems with `SKILL.md` conventions

## What This Is

`Agent Skill OS`, internally nicknamed `Skills 3000`, is a curated bundle of interoperating skills designed to make agent work more disciplined, evidence-aware, and phase-aware.

Instead of treating every request as a flat prompt, this stack models work as a sequence of gates and handoffs:

1. sharpen the request
2. prevent wasteful reinvention
3. choose the minimum useful skill route
4. evaluate whether the current direction deserves more effort
5. branch into specialized families for creativity, execution, risk, synthesis, scientific evidence, or cognition

The result is closer to an operating system for agent reasoning than a loose collection of isolated skills.

## Design Principles

- Minimal active stack, not maximal skill usage
- Explicit handoffs between phases
- Quality gates before momentum
- Reuse before reinvention
- Evidence before certainty
- Reversible decisions before irreversible execution

## Included Families

### Core Governance

- `reinvention-prevention`
- `quality-gate`
- `skill-quality-gate`
- `preemptive-skill-selector`

### Creative Problem Solving

- `creative-method-selector`
- `jtbd`
- `scamper`
- `triz`
- `lateral-thinking`
- `systems-thinking`
- `creative-problem-solving`

### Execution Grounding

- `evidence-gap-detector`
- `assumption-auditor`
- `validation-designer`
- `bottleneck-locator`
- `execution-slicer`
- `priority-engine`
- `rollback-designer`
- `intent-clarifier`
- `counterintuition-probe`
- `signal-vs-noise-detector`

### Risk and Guardrails

- `failure-mode-scanner`
- `guardrail-designer`
- `post-change-monitor-planner`

### Synthesis and Compression

- `option-compressor`
- `pattern-synthesizer`
- `decision-memo-builder`

### Scientific Evidence

- `scientific-method-selector`
- `literature-search`
- `study-quality-appraiser`
- `evidence-synthesizer`
- `claim-vs-evidence-checker`
- `research-gap-detector`

### Philosophical Cognition

- `abductive-leap`
- `language-trap-detector`
- `emergent-pattern-detector`

## Architecture Snapshot

```mermaid
flowchart TD
    A["Raw idea / task / brief"] --> B["Prompt refinement"]
    B --> C["Reinvention prevention"]
    C --> D["Skill orchestration"]
    D --> E["Quality gate"]
    E --> F["Creative family"]
    E --> G["Execution grounding family"]
    E --> H["Scientific evidence family"]
    F --> I["Phoenix / checkpoint stress-test"]
    G --> I
    H --> I
    I --> J["Validated next action"]
```

## Suggested Runtime Order

For a new chat or new phase:

1. `prompt-redteam-synthesizer` if available in your environment
2. `reinvention-prevention`
3. `preemptive-skill-selector`
4. `quality-gate`
5. route into one specialized family

Recommended checkpoint skills from a compatible baseline environment:

- `prompt-redteam-synthesizer`
- `phoenix-decision-loop`
- `scope-guard`
- `change-impact-checker`
- `execution-safety-gate`
- `result-packager`
- `source-trust-verifier`

These are not bundled here unless explicitly included in `skills/`.

## What Makes This Different

- This is not a single "super prompt".
- This is not a random prompt pack.
- This is not just a creativity toolkit.

The stack is opinionated about:

- when to stop
- when to narrow
- when to search for prior art
- when to validate instead of debate
- when evidence is too weak to justify strong conclusions

## Scientific Layer

The scientific-evidence family is intentionally split into:

- search
- appraisal
- synthesis

It is also preprint-aware by design. `arXiv` and similar sources are treated as high-value discovery layers, not as automatic proof.

## Repository Layout

```text
agent-skill-os/
  skills/
  docs/
  README.md
  LICENSE
  CONTRIBUTING.md
```

## Current Limits

- This is still an alpha bundle.
- Some skills may still overlap and later be merged.
- The stack has undergone internal roast passes, but broad field testing is still limited.
- A few baseline skills are expected to exist in the host environment for the smoothest experience.

## Recommended Use

Use this repository if you want:

- a disciplined skill architecture for agent chats
- better decision gates before execution
- creative method routing instead of generic brainstorming
- scientific evidence handling with explicit certainty and preprint awareness

## Roadmap

Near-term focus:

- more field tests on real tasks
- merge-watch for overlapping skills
- stronger scenario docs
- possible additions for research-gap analysis and claim-vs-evidence checking

See [Architecture](docs/ARCHITECTURE.md), [Skill Catalog](docs/SKILL-CATALOG.md), [Scenarios](docs/SCENARIOS.md), and [Roadmap](docs/ROADMAP.md).

## License

MIT. See [LICENSE](LICENSE).
