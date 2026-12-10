# Compact Backend Output Templates

Use these shapes to maximize signal per token.

## 1. Bug / Incident Triage

```text
Root cause: path/to/File.ext:LINE — <1-line cause>
Why: <concise mechanism>
Fix: <minimal diff or action>
Verify: <single targeted command>
```

## 2. Backend Diff Review

Start with `git diff --stat`, then inspect only changed hunks. Sort findings by severity (`P0` security/data loss/outage, `P1` bug/race/N+1/API break, `P2` edge case/maintainability). Skip style nits unless asked:

```text
path/to/File.ext:LINE [P0] <problem> -> <fix>
```

Review priority order:
1. OWASP Top 10 flaws (access control, injection, secrets, SSRF)
2. Data integrity, transactions, idempotency, locking/deadlocks
3. Backward-compatible API contracts and status codes
4. N+1 queries, missing indexes, unbounded pagination/memory, connection leaks
5. Error handling, timeouts, retries, context cancellation

## 3. API / Schema Summary

```text
METHOD /path | Auth: <role/token> | Req: { id, ... } -> 200 { status, ... } | Errors: 400, 404, 409
```
