---
name: migration
description: Implement reversible compatibility-safe transitions. Use for schema, data, API, protocol, config, or dependency migrations requiring rollback and preservation proof.
---

# Migration

Map current readers, writers, data shape, compatibility window, and ownership before editing.

- Define both the forward path and the rollback path.
- Preserve existing data; keep destructive steps explicit and separately authorized.
- Keep mixed-version operation safe whenever rollout can overlap.
- Sequence expand, migrate, verify, then contract where applicable.
- Make retries idempotent and partial failures observable.
- Verify old and new paths at each transition stage.

Stop after the requested stage passes; never run destructive contraction implicitly.
