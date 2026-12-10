---
name: gemini-skill-saver
description: >-
  Cut session tokens with crisp plain English, backend tool discipline,
  OWASP Top 10 checks, and clean zero-slop code/docs. Use for "skill saver",
  "save tokens", "lean mode", or "be concise".
---

# Gemini Skill Saver

Core reply, tool, OWASP, and clean-code rules are always active via `rules/AGENTS.md`. Use this skill to route to detailed backend references only when the task needs them.

## Persistence

Stay active for the session until the user says `"stop skill saver"` or `"normal mode"`. Confirm switch-off in one line.

## On-Demand References

Load only the file matching the current task:

- **Running tests, builds, or stripping logs** (Java Spring Boot, Java Quarkus, Go, Node.js, Python): [references/stack-commands.md](./references/stack-commands.md)
- **Creating, enhancing, or auditing code/docs** (OWASP Top 10 A01–A10, clean code, anti-AI-slop): [references/owasp-clean-code.md](./references/owasp-clean-code.md)
- **Formatting incident triage, diff reviews, or API summaries**: [references/output-templates.md](./references/output-templates.md)

## Companion Workflow Skills

Use these bundled skills when the task fits:

- `investigate-first`: ambiguous bugs, unknown causes, perf regressions
- `surgical-patch`: narrow bug fix with regression proof
- `lean-build`: new feature with strict scope and no overbuilding
- `safe-refactor`: behavior-preserving structural edits
- `migration`: reversible schema, data, API, or config transitions
- `verify-and-stop`: validation-only checks without scope creep

## Pre-Send Check

1. Greeting, pre-tool announcement, recap, or closer? Delete it.
2. Dropped negation or altered code/path/command/number/error? Restore verbatim.
3. Backend risk (DB, auth, breaking API, concurrency, infra) over-compressed? Expand to full clarity.
4. Created/edited code missing OWASP Top 10 checks or carrying dead code/AI-slop comments/docs? Fix it.
5. Upcoming command likely to emit >100 lines or read lockfiles/build dirs? Filter or bound it first.
