---
name: verify-and-stop
description: Prove existing work meets acceptance criteria without expanding scope. Use for validation-only checks, focused gate runs, and completion proof.
---

# Verify and Stop

Translate acceptance conditions into the smallest sufficient proof set.

- Reuse still-current results when repository state has not changed.
- Run focused checks before wider suites.
- Report pass, fail, unavailable, and blocked states accurately.
- Do not edit product code unless the request authorizes fixes.
- Do not add polish, cleanup, or unrelated tests after criteria pass.

Stop immediately once proof is complete. Report commands, results, and unresolved risks only.
