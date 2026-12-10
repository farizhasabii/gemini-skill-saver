# Backend Stack Commands & Log Filtering

Targeted, low-noise commands for Java Spring Boot, Java Quarkus, Go, Node.js, and Python. Run the narrowest single test first.

## 1. Targeted Test & Build Commands

### Java Spring Boot
- Maven single test: `mvn test -Dtest=OrderServiceTest#shouldRejectExpired -q`
- Gradle single test: `./gradlew test --tests "com.example.OrderServiceTest.shouldRejectExpired" --quiet --console=plain`
- Compile check only: `mvn test-compile -q` / `./gradlew testClasses --quiet --console=plain`

### Java Quarkus
- Maven single test: `mvn test -Dtest=OrderResourceTest#shouldReturn400 -Dquarkus.log.level=WARN -q`
- Gradle single test: `./gradlew test --tests "com.example.OrderResourceTest.shouldReturn400" -Dquarkus.log.level=WARN --quiet --console=plain`
- Compile check: `mvn compile -q`

### Go
- Single package & test: `go test ./internal/order -run "^TestCreateOrder$" -count=1`
- Vet/compile check: `go vet ./internal/order/...`

### Node.js
- Vitest: `npx vitest run src/order.test.ts -t "rejects expired" --reporter=dot`
- Jest: `npx jest src/order.test.ts -t "rejects expired" --silent`
- Node runner: `node --test --test-name-pattern="rejects expired" test/order.test.js`
- Type check: `npx tsc --noEmit`

### Python
- Pytest: `pytest tests/test_order.py -k "test_reject_expired" -q --tb=short`
- Lint check: `ruff check src/order.py`

## 2. Stack Trace & Log Stripping

| Stack | Keep | Drop |
|---|---|---|
| **Java (Spring / Quarkus)** | Deepest `Caused by:`, message, SQLState/constraint, project `path:line` | `org.springframework.*`, `io.quarkus.*`, `io.vertx.*`, `io.netty.*`, `jakarta.*`, `java.base`, `jdk.internal.*`, proxies |
| **Go** | Panic/error line + first app `file.go:line` | `runtime.*`, `net/http.*`, `testing.*` |
| **Node.js** | Error message + first app frame | `node_modules/`, `node:internal/` |
| **Python** | Final exception + app frames | `site-packages/`, `.venv/`, `uvicorn/`, `starlette/`, `fastapi/` internals |
| **Containers / Infra** | `docker logs --tail 60`, `kubectl logs --tail=60`, filter `ERROR\|FATAL\|PANIC\|Caused by\|SQLSTATE` | Startup banners, 200 health checks, env dumps |

## 3. Skip Unless Explicitly Targeted

- Lockfiles & deps: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `go.sum`, `poetry.lock`, `uv.lock`, `node_modules/`, `.venv/`, `vendor/`
- Build/generated: `target/`, `build/`, `.gradle/`, `dist/`, `__pycache__/`, `*.pb.go`, `generated-sources/`, generated OpenAPI clients, full `.sql` dumps
- Large specs/migrations: use `rg` on one route/DTO/table or query schema directly (`\d <table>`, `SHOW CREATE TABLE <table>`).
