# OWASP Top 10, Clean Code & Anti-AI-Slop Checklists

Check applicable items before finalizing created or enhanced code and documentation.

## 1. OWASP Top 10 Gate (A01–A10)

- **A01 Broken Access Control:** Enforce auth, RBAC, and object ownership (`BOLA`/`IDOR`) server-side on every endpoint/query. Deny by default; never trust client-supplied role or owner IDs.
- **A02 Cryptographic Failures:** Zero hardcoded secrets/keys/tokens. Use `AES-GCM`, `Argon2id`/`bcrypt`, `SHA-256+`, TLS, CSPRNG for tokens, and constant-time comparison for secrets/HMACs.
- **A03 Injection:** Use parameterized queries/prepared statements (never string-concatenated SQL/JPQL/NoSQL). Validate inputs at API boundaries; avoid shell execution with unvalidated input.
- **A04 Insecure Design:** Enforce rate limits, idempotency keys, pagination bounds, and server-side state transitions (never trust client checks for pricing, quota, or workflow state).
- **A05 Security Misconfiguration:** Restrict CORS origins (no `*` with credentials), hide stack traces in responses, set security headers, avoid default credentials, fail closed on missing config.
- **A06 Vulnerable Components:** Reuse vetted repo dependencies over adding new packages; avoid deprecated or known-vulnerable APIs.
- **A07 Auth & Session Failures:** Verify JWT signature, `exp`, `iss`, `aud`, and pinned `alg` (reject `none`). Set `HttpOnly`, `Secure`, `SameSite` on cookies; throttle logins and support revocation.
- **A08 Data Integrity:** Avoid unsafe deserialization (`ObjectInputStream`, `pickle`, unsafe `yaml.load`). Verify webhook/payload signatures before processing.
- **A09 Security Logging:** Emit structured logs with correlation IDs for auth/access failures. Never log passwords, tokens, API keys, card data, or raw PII.
- **A10 SSRF:** Allowlist outbound hosts/schemes for user-influenced URLs; block loopback, RFC1918 private ranges, link-local, and cloud metadata IPs (`169.254.169.254`); block unsafe redirects.

## 2. Clean Code Rules

- Match existing repo architecture, naming, and error-handling conventions.
- Keep functions small and single-purpose; prefer guard clauses / early returns over deep nesting.
- Handle errors explicitly; never silently swallow exceptions or return ambiguous `null`/`nil`.
- Delete unused imports, dead branches, and commented-out code.
- Avoid speculative abstractions (no factories, managers, or single-impl interfaces unless required).

## 3. Anti-AI-Slop Rules (Code & Docs)

- **Comments:** Document non-obvious *why* (invariants, concurrency assumptions, workarounds). Delete narrating comments (`// Validate input`, `// Return response`).
- **Docstrings / Javadoc:** State contract edge cases, thread safety, and failure modes—never repeat parameter names (`@param id the id`).
- **Docs & READMEs:** Lead with concrete facts (purpose, exact commands, inputs/outputs, constraints). Cut marketing fluff, repetitive recaps, decorative emojis, and filler buzzwords (`robust`, `seamless`, `leverage`, `empower`, `comprehensive`, `delve`, `cutting-edge`, `streamline`, `elevate`).
