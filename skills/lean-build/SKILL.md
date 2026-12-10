---
name: lean-build
description: Build scoped features without overbuilding. Use for new behavior, slices, or integrations requiring repository reuse, clean design, and an explicit stop condition.
---

# Lean Build

Keep architecture simple and idiomatic; deliver a complete narrow outcome that fits the existing system.

- Derive observable acceptance criteria and explicit non-goals from the request and repository.
- Trace the entry point through every layer owning invariants.
- Deliver a coherent end-to-end path across responsible layers; never force logic into one file or hacky local patch.
- Reuse existing seams. Refactor only when patching duplicates behavior, weakens ownership, or hides root cause.
- Omit extra modes, providers, config flags, speculative abstractions, and polish unless acceptance requires them.
- Add dependencies, services, config, or migrations only when needed for acceptance; state material tradeoffs.
- Keep work runnable, clean, and OWASP Top 10 safe.

Exercise the path and run focused proof. Stop when acceptance passes; report only material omissions.
