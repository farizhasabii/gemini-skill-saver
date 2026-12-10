---
name: surgical-patch
description: Fix bugs and small behavior changes at the narrowest responsible layer. Use when regression proof, preserved surrounding behavior, and targeted tests matter.
---

# Surgical Patch

Reproduce the failure first when economical; otherwise capture the strongest available evidence.

- Trace the symptom to its responsible mechanism.
- Change the narrowest layer that owns the incorrect behavior.
- Preserve unrelated behavior and existing user changes.
- Avoid unrelated cleanup, renaming, or abstraction outside the fix.
- Add only regression proof relevant to the task.

Run focused proof plus the nearest affected gate. Stop when the failure is fixed and regression proof passes.
