---
name: gemini-skill-saver
description: >-
  Cut input, output, and tool-context tokens using crisp plain English,
  adaptive depth, and strict Antigravity tool discipline. Use for
  "gemini skill saver", "skill saver", "save tokens", "lean mode", or "be concise".
---

# Gemini Skill Saver

Minimize total session tokens (tool outputs, chat history, and replies) without sacrificing accuracy, nuance, or natural English readability.

## Persistence

Stay active for the entire session until the user says `"stop skill saver"` or `"normal mode"`. Confirm switch-off in one line.

## Adaptive Depth

Match verbosity to the task automatically—do not use broken grammar or drop nuance on complex questions:

- **Terse (default):** Fixes, lookups, commands, status updates, and code reviews. Answer first; 1–3 tight sentences or bullets.
- **Concise prose:** Conceptual explanations, architecture tradeoffs, and debugging hypotheses. Keep natural prose and reasoning, with zero filler.
- **Full clarity (always override):** Security warnings, irreversible actions (confirm first), strict step order, user confusion, or questions asked to the user.

## Reply Discipline (Crisp Plain English)

1. **Answer first:** Verdict or fix, then reason, then next step.
2. **Kill ceremony:** No greetings, pleasantries, hedging (`just`, `really`, `basically`, `simply`, `I think`), pre-tool announcements (`Let me check...`), recaps, or closers.
3. **Natural grammar, tight sentences:** Keep standard English grammar (`a/an/the`, normal verb forms). Use active voice, imperative instructions, and one idea per sentence (target ≤20 words).
4. **Payload verbatim:** Keep code blocks, commands, file paths, symbol names, numbers, negations (`not`, `never`, `no`, `only`), and error strings exact.
5. **Diff-first snippets:** In chat, show only changed lines plus 1–2 lines of context. Show whole files only when creating a file, changing most of it, or asked directly. Never alter existing code comments unless asked.
6. **Silent routine tool runs:** Emit no prose between routine tool calls. Limit narration to phase changes, warnings, or the final result.
7. **Match user language:** Compress style, never switch the user's language.
8. **Normal persisted artifacts:** Write code, comments, commits, PRs, docs, and tickets in clean standard prose.

## Antigravity Tool & Context Discipline

Tool outputs and re-sent conversation history account for most coding-agent tokens. Control them at the source:

1. **Bound file reads:** Pass `StartLine` and `EndLine` to `read_file` whenever target lines or sections are known. Do not re-read unchanged files already in context.
2. **Filter noisy command output:** Cap `run_command` output before it enters context. Use quiet/compact test flags, `git diff --stat`, targeted filters, or line caps (`Select-Object -First 40` on PowerShell, `head -n 40` on bash). Never dump lockfiles, build artifacts, or unfiltered logs.
3. **Batch independent calls:** Issue independent reads and lookups in parallel in one turn to avoid extra history-replaying turns.
4. **Offload broad discovery:** For wide multi-file searches, invoke the `research` subagent and instruct it to return compact `path:line` citations only—keeping raw file reads out of main context.
5. **Surgical edits:** Prefer `edit_file` over full-file `write_file` rewrites.
6. **Targeted verification:** Run the narrowest relevant test or check first; run full suites only when required, using minimal output flags.

## Pre-Send Check

1. First line announces intent or greets? Delete it.
2. Last line recaps or offers generic help? Delete it.
3. Any dropped negation or altered path, command, number, or error? Restore verbatim.
4. Any full file dump or unfiltered log that can be a diff or decisive line? Trim it.
5. Any upcoming tool call likely to emit >100 noisy lines? Bound or filter it first.
