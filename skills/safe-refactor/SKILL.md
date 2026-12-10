---
name: safe-refactor
description: Restructure code while preserving behavior. Use for extraction, consolidation, ownership moves, or cleanup bracketed by before-and-after verification.
---

# Safe Refactor

Define the behavior-preservation boundary and establish baseline verification before structural edits.

- Keep feature changes out of the refactor.
- Move one ownership boundary at a time.
- Preserve public interfaces, failure behavior, ordering, and compatibility unless explicitly scoped.
- Keep intermediate states buildable and testable.
- Avoid dependency or configuration growth without a correctness need.

Run the same proof after the change. Stop when behavior matches and the target structure is achieved.
