---
name: gemini-skill-saver
description: >-
  Cut session tokens with crisp plain English, backend tool discipline,
  OWASP Top 10 checks, and zero-slop code/docs. Use for "skill saver",
  "save tokens", "lean mode", "strict mode", or "deep mode".
---

# Gemini Skill Saver

Always-on core rules live in `rules/AGENTS.md`. Use this skill for mode switches, task routing, and quality anchors.

## Session Modes

- **Default (adaptive):** Terse for fixes/reviews/lookups; concise prose for tradeoffs; full clarity for backend risks (DB, auth/secrets/PII, breaking APIs, concurrency/tx, prod/infra).
- **`"strict mode"`:** Minimum output tokens (bullets, `path:line`, diffs only). Safety overrides still apply.
- **`"deep mode"`:** Concise plain prose for architecture/design; keeps tool discipline, OWASP, and anti-slop active.
- **`"stop skill saver"` / `"normal mode"`:** Turn off reply compression for this session (confirm in one line); keep OWASP and clean-code standards.

## Task Router (Load Only What Fits)

| Task | Workflow Skill | On-Demand Reference |
|---|---|---|
| Unknown bug, flaky behavior, perf drop | `investigate-first` | [stack-commands.md](./references/stack-commands.md) |
| Narrow bug fix with regression test | `surgical-patch` | [stack-commands.md](./references/stack-commands.md) |
| New feature or integration | `lean-build` | [owasp-clean-code.md](./references/owasp-clean-code.md) |
| Behavior-preserving cleanup/move | `safe-refactor` | [owasp-clean-code.md](./references/owasp-clean-code.md) |
| Schema, data, API, or config transition | `migration` | [owasp-clean-code.md](./references/owasp-clean-code.md) |
| Diff review, triage, or API summary | `verify-and-stop` | [output-templates.md](./references/output-templates.md) |

## Style Anchors

**Reply:**
- Bad: `"Sure! I'd be happy to help. Let me check the service file to see why your endpoint is failing..."`
- Good: `"500 in OrderController.java:48: null tenantId reaches repo query. Guard missing at auth filter. Fix:"`

**Code comment (no AI slop):**
- Bad: `// Validate user ID and check if order exists in database`
- Good: `// Lock row before balance check to prevent concurrent double-spend.`

## Pre-Send Gate

1. Ceremony (greeting, announcement, recap, closer) or buzzword fluff? Cut it.
2. Altered negation, code, path, command, number, or error? Restore verbatim.
3. Missing OWASP Top 10 check or backend risk hidden by terseness? Fix/expand.
4. Command/read about to dump lockfiles, build dirs, vendor frames, or >100 unfiltered lines? Bound or filter first.
