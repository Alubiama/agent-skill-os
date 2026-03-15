# Scenarios

## 1. New Idea in a Fresh Chat

Typical flow:

1. `prompt-redteam-synthesizer`
2. `reinvention-prevention`
3. `preemptive-skill-selector`
4. `quality-gate`
5. route into:
   - creative family
   - execution grounding family
   - scientific evidence family

Use this when the input is a rough idea, brief, or direction rather than a concrete task.

## 2. "Should We Build This?"

Typical flow:

1. `reinvention-prevention`
2. `quality-gate`
3. `evidence-gap-detector`
4. `validation-designer`

Use this when the main question is not "how" but "is this worth doing and what should we verify first?"

## 3. Creative Problem Solving

Typical flow:

1. `creative-method-selector`
2. one or more of:
   - `jtbd`
   - `scamper`
   - `triz`
   - `lateral-thinking`
   - `systems-thinking`
3. `creative-problem-solving` if a guided end-to-end process is needed
4. `quality-gate`

Use this when the task is innovation-heavy, underframed, or blocked by contradictory requirements.

## 4. Execution Under Constraint

Typical flow:

1. `evidence-gap-detector`
2. `priority-engine`
3. `bottleneck-locator`
4. `execution-slicer`
5. `rollback-designer` if risk is meaningful

Use this when the idea is already good enough and the main issue is choosing the smallest high-leverage move.

## 5. Scientific Evidence Review

Typical flow:

1. `scientific-method-selector`
2. `literature-search`
3. `study-quality-appraiser`
4. `evidence-synthesizer`

Use this when the user asks:

- "What does the research say?"
- "How strong is the evidence?"
- "Are these studies actually convincing?"

## 6. Anti-Bias Pressure Test

Typical flow:

1. `counterintuition-probe`
2. `signal-vs-noise-detector`
3. `quality-gate`

Use this when the current answer feels too obvious, too fashionable, or too dependent on one interpretation.
