# Backend Patterns, Security & Quality Checklists

Loaded on demand from `SKILL.md` for Java Spring Boot, Java Quarkus, Go, Node.js, and Python backend work.

## 1. Targeted Low-Noise Test & Build Commands

Run the narrowest single test first. Avoid full-suite runs until the targeted test passes.

### Java Spring Boot
- Maven single test:
  `mvn test -Dtest=OrderServiceTest#shouldRejectExpired -q`
- Gradle single test:
  `./gradlew test --tests "com.example.OrderServiceTest.shouldRejectExpired" --quiet --console=plain`
- Compile check only (no tests):
  `mvn test-compile -q` / `./gradlew testClasses --quiet --console=plain`

### Java Quarkus
- Maven single test (quiet framework logs):
  `mvn test -Dtest=OrderResourceTest#shouldReturn400 -Dquarkus.log.level=WARN -q`
- Gradle single test:
  `./gradlew test --tests "com.example.OrderResourceTest.shouldReturn400" -Dquarkus.log.level=WARN --quiet --console=plain`
- Compile check:
  `mvn compile -q`

### Go
- Single package & test (no cache):
  `go test ./internal/order -run "^TestCreateOrder$" -count=1`
- Vet/compile check:
  `go vet ./internal/order/...`

### Node.js
- Vitest single test:
  `npx vitest run src/order.test.ts -t "rejects expired" --reporter=dot`
- Jest single test:
  `npx jest src/order.test.ts -t "rejects expired" --silent`
- Built-in Node test runner:
  `node --test --test-name-pattern="rejects expired" test/order.test.js`
- Type check only:
  `npx tsc --noEmit`

### Python
- Pytest single test (short traceback):
  `pytest tests/test_order.py -k "test_reject_expired" -q --tb=short`
- Lint check:
  `ruff check src/order.py`

## 2. Stack Trace & Log Stripping

Keep only root cause and project frames. Drop framework and runtime noise:

| Stack | Keep | Drop |
|---|---|---|
| **Java (Spring Boot / Quarkus)** | Deepest `Caused by:`, exception message, SQLState/constraint name, project package frames (`path:line`) | `org.springframework.*`, `io.quarkus.*`, `io.vertx.*`, `io.netty.*`, `jakarta.*`, `java.base`, `jdk.internal.*`, CGLIB/proxy frames |
| **Go** | Panic/error line + first app `file.go:line` | `runtime.*`, `net/http.*`, `testing.*` |
| **Node.js** | Error type/message + first app frame | `node_modules/`, `node:internal/` |
| **Python** | Final exception line + app frames | `site-packages/`, `.venv/`, `uvicorn/`, `starlette/`, `fastapi/` internals (unless root cause) |
| **Containers / Infra** | `docker logs --tail 60 <ctr>`, `kubectl logs --tail=60 <pod>`, filter with `ERROR\|FATAL\|PANIC\|Caused by\|SQLSTATE` | Startup banners, health-check 200 spam, full env dumps |

## 3. Heavy Files to Skip Unless Explicitly Targeted

- **Lockfiles & dependencies:** `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `go.sum`, `poetry.lock`, `uv.lock`, `node_modules/`, `.venv/`, `vendor/`
- **Build & generated output:** `target/`, `build/`, `.gradle/`, `dist/`, `__pycache__/`, `*.pb.go`, `generated-sources/`, generated OpenAPI clients, minified bundles, full `.sql` dumps
- **Large specs & schemas:** Use targeted `rg` for one route/DTO/table or query schema directly (`\d <table>`, `SHOW CREATE TABLE <table>`) instead of reading entire OpenAPI or migration folders.

## 4. Compact Backend Output Templates

### Bug / Incident Triage
```text
Root cause: path/to/File.ext:LINE — <1-line cause>
Why: <concise mechanism>
Fix: <minimal diff or action>
Verify: <single targeted command>
```

### Backend Code Review
Sort by severity (`P0` data loss/security/outage, `P1` bug/race/N+1/API break, `P2` edge case/maintainability). Skip style nits unless asked:
```text
path/to/File.ext:LINE [P0] <problem> -> <fix>
```
Backend review focus order:
1. OWASP Top 10 security flaws (access control, injection, secrets, SSRF)
2. Data integrity, transactions, idempotency, locking/deadlocks
3. Backward-compatible API contracts & status codes
4. N+1 queries, missing indexes, unbounded memory/pagination, connection leaks
5. Error handling, timeouts, retries, context cancellation

### API / Schema Summary
```text
METHOD /path | Auth: <role/token> | Req: { id, ... } -> 200 { status, ... } | Errors: 400, 404, 409
```

## 5. OWASP Top 10 Gate (Create / Enhance Code)

Check applicable items before finalizing any backend code change:

- **A01 Broken Access Control:** Enforce auth + RBAC + object-level ownership (`BOLA`/`IDOR`) on every endpoint/query. Deny by default; validate tenant/user scope server-side, never trust client-supplied role or owner IDs.
- **A02 Cryptographic Failures:** Never hardcode secrets, tokens, or keys. Use strong algorithms (`AES-GCM`, `Argon2id`/`bcrypt`, `SHA-256+`, TLS), CSPRNG for tokens, and constant-time comparisons for secrets/HMACs.
- **A03 Injection:** Use parameterized queries/prepared statements (never string-concatenated SQL/JPQL/NoSQL). Validate and sanitize inputs at API boundaries; avoid shell execution (`exec`/`ProcessBuilder`) with unvalidated user input.
- **A04 Insecure Design:** Enforce rate limits, idempotency keys, pagination bounds, and server-side state transitions (never rely on client checks for pricing, quota, or workflow state).
- **A05 Security Misconfiguration:** Restrict CORS origins (no `*` with credentials), disable debug/stack traces in responses, set secure headers, avoid default credentials, and fail closed on missing config.
- **A06 Vulnerable & Outdated Components:** Prefer existing vetted repo dependencies over adding new packages; avoid deprecated or known-vulnerable APIs.
- **A07 Identification & Authentication Failures:** Validate JWT signature, `exp`, `iss`, `aud`, and allowed algorithms (`alg` pinned, reject `none`). Use `HttpOnly`, `Secure`, `SameSite` cookies; enforce login throttling and session revocation.
- **A08 Software & Data Integrity Failures:** Avoid unsafe deserialization (`ObjectInputStream`, `pickle`, `yaml.load` without `SafeLoader`). Verify webhook/payload signatures before processing.
- **A09 Security Logging & Monitoring Failures:** Emit structured logs with correlation/request IDs for auth/access failures. Never log passwords, tokens, API keys, card data, or raw PII.
- **A10 Server-Side Request Forgery (SSRF):** Allowlist outbound hosts/schemes for user-influenced URLs; block loopback, link-local, private RFC1918, and cloud metadata IPs (`169.254.169.254`), and disable unsafe redirect following.

## 6. Clean Code & Anti-AI-Slop Rules

### Clean Code
- Follow the repository's existing architecture, naming, and error-handling style.
- Keep functions small and single-purpose; use guard clauses / early returns instead of deep nesting.
- Handle errors explicitly—never silently swallow exceptions or return ambiguous `null`/`nil` without contract.
- Delete unused imports, dead branches, and commented-out code.
- Avoid speculative abstractions: do not introduce factories, managers, or single-implementation interfaces unless required by existing patterns or tests.

### Anti-AI-Slop (Code & Docs)
- **Comments:** Write comments only for non-obvious *why* (business invariants, concurrency assumptions, protocol quirks). Delete narrating comments (`// Check if user exists`, `// Return response`, `// Initialize variables`).
- **Docstrings / Javadoc:** Document contract edge cases, thread-safety, and error conditions—never echo parameter names (`@param id the id`).
- **Documentation & READMEs:** Lead with concrete facts (purpose, exact commands, inputs/outputs, failure modes). Cut marketing tone, repetitive intro/outro paragraphs, decorative emoji bullets, and filler buzzwords (`robust`, `seamless`, `leverage`, `empower`, `comprehensive`, `delve`, `cutting-edge`, `streamline`, `elevate`, `game-changer`).
