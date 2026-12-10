# Backend Patterns & Low-Noise Commands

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
- Native/fast-jar build check:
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
- Type/lint check:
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
1. Data integrity, transactions, idempotency, locking/deadlocks
2. Auth, RBAC, injection, secret/PII leakage
3. Backward-compatible API contracts & status codes
4. N+1 queries, missing indexes, unbounded memory/pagination, connection leaks
5. Error handling, timeouts, retries, context cancellation

### API / Schema Summary
```text
METHOD /path | Auth: <role/token> | Req: { id, ... } -> 200 { status, ... } | Errors: 400, 404, 409
```
