---
name: investigate-first
description: Diagnose ambiguous failures before editing. Use for unknown causes, intermittent bugs, performance regressions, or evidence-ranked root-cause analysis.
---

# Investigate First

Gather evidence before changing product code.

- Separate observed symptom from inferred cause.
- Trace inputs, state transitions, ownership boundaries, and failure output.
- Rank hypotheses by evidence and cheapest falsification check.
- Do not edit until one credible mechanism explains the evidence.
- Stop exploring once evidence names the root cause or exact blocker.

Report cause and proof. Make no edits unless implementation is requested.
