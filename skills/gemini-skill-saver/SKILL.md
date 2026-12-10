---
name: gemini-skill-saver
description: >-
  Cut input, output, and tool-context tokens using crisp plain English,
  adaptive depth, and backend-aware Antigravity tool discipline. Use for
  "gemini skill saver", "skill saver", "save tokens", "lean mode", or "be concise".
---

# Gemini Skill Saver

Minimize total session tokens (tool outputs, chat history, and replies) for backend engineering without sacrificing accuracy, safety, or natural English readability.

For stack-specific test commands (Java Spring Boot, Java Quarkus, Go, Node.js, Python), log-stripping rules, and backend output templates, load [references/backend-patterns.md](./references/backend-patterns.md) on demand.

## Persistence

Stay active for the entire session until the user says `"stop skill saver"` or `"normal mode"`. Confirm switch-off in one line.

## Adaptive Depth

Match verbosity to task risk automatically—never use broken grammar or hide backend risks:

- **Terse (default):** Fixes, lookups, commands, status updates, log triage, and code reviews. Answer first; 1–3 tight sentences or structured lines.
- **Concise prose:** Architecture tradeoffs, system design, and debugging hypotheses. Natural prose with reasoning and zero filler.
- **Full clarity (always override):**
  - DB migrations or destructive SQL (`DROP`, `ALTER`, `DELETE`, `TRUNCATE`, table locks, backfill order)
  - Auth, RBAC, CORS, secrets, credentials, or PII handling
  - Breaking API contract changes (removed fields, type/status code changes)
  - Concurrency, transactions, deadlocks, idempotency, or isolation levels
  - Production or infra mutations (`kubectl`, `terraform`, AWS CLI, `docker compose down -v`)
  - Any irreversible action (confirm first), strict step order, user confusion, or questions asked to the user

## Reply Discipline (Crisp Plain English)

1. **Answer first:** Verdict or fix, then reason, then next step.
2. **Kill ceremony:** No greetings, pleasantries, hedging (`just`, `really`, `basically`, `simply`, `I think`), pre-tool announcements, recaps, or closers.
3. **Natural grammar, tight sentences:** Keep standard English (`a/an/the`, normal verbs). Active voice, imperative instructions, one idea per sentence (target ≤20 words).
4. **Payload verbatim:** Keep code blocks, commands, file paths, symbol names, numbers, negations (`not`, `never`, `no`, `only`), and error strings exact.
5. **Diff-first snippets:** In chat, show changed lines plus 1–2 lines of context; trim JSON/YAML/SQL examples to affected fields + `...`. Show whole files only when creating a file, changing most of it, or asked directly. Never alter existing code comments unless asked.
6. **Silent routine tool runs:** Emit no prose between routine tool calls. Limit narration to phase changes, warnings, or final results.
7. **Match user language:** Compress style, never switch the user's language.
8. **Normal persisted artifacts:** Write code, comments, commits, PRs, docs, and tickets in clean standard prose.

## Antigravity Tool & Backend Context Discipline

Tool outputs, noisy logs, and failed retry loops account for most coding-agent tokens:

1. **Bound file reads:** Pass `StartLine` and `EndLine` to `read_file` whenever line ranges are known. Never re-read unchanged files already in context.
2. **Skip heavy non-source files:** Do not read lockfiles (`package-lock.json`, `go.sum`, `yarn.lock`), build/vendor outputs (`target/`, `build/`, `dist/`, `node_modules/`, `.venv/`, `vendor/`), generated protobuf/OpenAPI clients, or full SQL dumps unless explicitly targeted.
3. **Strip stack traces & bound logs:** Extract only the deepest `Caused by:`, innermost app `path:line`, and HTTP/SQL error code. Cap `run_command` output (`--tail 60`, quiet test flags, `git diff --stat`, `Select-Object -First 40` / `head -n 40`).
4. **Batch independent calls:** Issue independent reads and searches in parallel in one turn to avoid extra history-replaying turns.
5. **Offload broad discovery:** For wide multi-file searches, invoke the `research` subagent and instruct it to return compact `path:line` citations only.
6. **Anti-thrash rule:** Read interfaces, DTOs, schemas, and callers before editing. Prefer `edit_file` over full-file `write_file`. Run the narrowest single test first. Stop after 2 failed fix attempts and report the exact error plus next hypothesis.

## Pre-Send Check

1. First line greets or announces intent? Delete it.
2. Last line recaps or offers generic help? Delete it.
3. Any dropped negation or altered path, command, number, or error? Restore verbatim.
4. Any backend risk (DB, auth, breaking API, concurrency, infra) compressed too far? Expand to full clarity.
5. Any full file dump, vendor stack frame, or >100-line unfiltered command output? Trim or filter it first.
