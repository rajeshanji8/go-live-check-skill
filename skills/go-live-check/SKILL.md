---
name: go-live-check
description: >
  Production readiness security check. Use when deploying, going live, pushing to
  production, or when asked to review security. Scans the codebase for missing
  authentication, open CORS, no rate limiting, hardcoded secrets, missing security
  headers, SQL injection, debug mode, and other common vibe-coding mistakes.
  Triggered by: /go-live, "check if my app is ready for production",
  "production readiness", "security review", "deploy checklist", "go live",
  "is this safe to ship", "scan for vulnerabilities", "security audit",
  "check before I deploy", "make it production ready", "pre-deploy check",
  "is my app secure", "vulnerability scan", "ship it", "ready to launch",
  "deploy to Vercel", "deploy to AWS", "deploy to production".
  Framework-agnostic — works with Spring Boot, Express, Django, Flask, FastAPI,
  Rails, Next.js, ASP.NET, and any web framework.
---

# Go-Live Check

## HOW TO USE THIS SKILL

When the user triggers this skill, **scan the entire codebase** and produce a
structured report covering every check below. Do NOT ask the user which checks
to run — run ALL of them. The codebase IS the input.

## Step 1 — Detect the Stack

Before scanning, identify the framework(s) in use:

- Look for `pom.xml` or `build.gradle` → **Spring Boot / Java**
- Look for `package.json` → check for `express`, `next`, `react`, `fastify` → **Node.js**
- Look for `requirements.txt`, `Pipfile`, `pyproject.toml` → check for `django`, `flask`, `fastapi` → **Python**
- Look for `Gemfile` → **Rails**
- Look for `*.csproj` → **ASP.NET**
- Look for `go.mod` → **Go**
- If the project is **frontend-only** (React/Vue/Angular SPA with no backend), most server-side checks don't apply — but still check for hardcoded secrets, CSP headers, and `.env` hygiene.

Use the detected stack to focus on the right patterns in each reference file.

---

## Step 2 — Read All References Before Reporting

You MUST read and follow the patterns in the corresponding reference doc for
each category. Do NOT guess — read the reference, then scan the code:

- **Authentication gaps?** → READ [references/auth-checklist.md](references/auth-checklist.md)
- **CORS misconfig?** → READ [references/cors-checklist.md](references/cors-checklist.md)
- **Hardcoded secrets?** → READ [references/secrets-checklist.md](references/secrets-checklist.md)
- **Missing security headers?** → READ [references/headers-checklist.md](references/headers-checklist.md)
- **No rate limiting?** → READ [references/rate-limiting.md](references/rate-limiting.md)
- **Input validation missing?** → READ [references/input-validation.md](references/input-validation.md)
- **Deployment misconfig?** → READ [references/deployment.md](references/deployment.md)

**DO NOT produce the report without first reading ALL references above.
Every pattern in the referenced docs must be checked — not a suggestion.**

---

## Step 3 — Scan the codebase and report ALL of the following:

### 🔴 CRITICAL — Block Deploy

These issues MUST be fixed before any production deployment. Each one is a
known attack vector found across thousands of vibe-coded applications.

- [ ] **Hardcoded secrets** — Any API keys, tokens, passwords, database credentials,
      or secrets in source code (not in env vars)
- [ ] **CORS wildcard** — CORS set to `"*"` or allowing all origins in production
- [ ] **No authentication** — API endpoints that handle user data have no auth
      middleware, no JWT validation, no session check
- [ ] **SQL injection** — Raw string concatenation or template literals in SQL
      queries instead of parameterized queries / prepared statements
- [ ] **Debug mode enabled** — Flask `debug=True`, Spring `ddl-auto=create`,
      Django `DEBUG=True`, Next.js detailed errors in production, Express
      `errorHandler` exposing stack traces
- [ ] **No CSRF protection** — State-changing endpoints (POST/PUT/DELETE) with
      no CSRF token validation on cookie-based auth
- [ ] **Default credentials** — Default admin passwords, unchanged JWT secrets,
      default database passwords like `password`, `admin`, `root`

### 🟡 WARNING — Fix Before Real Users

These won't get you hacked today but will cause incidents at scale.

- [ ] **No rate limiting** — No rate limiter on any endpoint (login, signup,
      API calls). One script can DDoS you or brute-force passwords
- [ ] **No input validation** — Request bodies accepted without schema validation,
      no length limits, no type checking
- [ ] **Missing security headers** — No `helmet` (Express), no CSP, no HSTS,
      no `X-Content-Type-Options`, no `X-Frame-Options`
- [ ] **Secrets not in env vars** — Config files reference secrets directly
      instead of `${ENV_VAR}` or `process.env.SECRET`
- [ ] **Admin endpoints exposed** — Spring Actuator, Django admin, debug
      toolbars, GraphQL playground accessible without auth
- [ ] **No HTTPS redirect** — No middleware or config forcing HTTPS in production
- [ ] **Overly permissive permissions** — Endpoints missing role/scope checks,
      any authenticated user can access admin functions
- [ ] **Verbose error responses** — Stack traces, internal paths, or SQL errors
      returned to clients

### 🟢 RECOMMENDED — Production Hygiene

Won't block deploy but will save you at 3 AM.

- [ ] **Error handling** — No global error handler, unhandled promise rejections,
      raw exceptions leaking to clients
- [ ] **Logging** — `console.log` / `print()` / `System.out.println()` instead
      of proper structured logging
- [ ] **`.env` in `.gitignore`** — `.env` file exists but is not in `.gitignore`
- [ ] **Database credentials** — DB connection strings use hardcoded credentials
      instead of env vars
- [ ] **Dependency vulnerabilities** — No `npm audit`, no `pip audit`, no
      dependency scanning configured
- [ ] **No health check** — No `/health` or `/actuator/health` endpoint for
      monitoring
- [ ] **No graceful shutdown** — Server doesn't handle SIGTERM, no connection
      draining

---

## Output Format

For EVERY issue found, report in this exact structure:

```
### 🔴 CRITICAL: [What's wrong — one line]
**File:** `path/to/file.ext` (line X)
**Problem:** [Brief explanation of the vulnerability]
**Fix:** [One-line fix instruction]
```

Group all findings by severity (🔴 → 🟡 → 🟢). At the end, provide a summary:

```
## Summary
- 🔴 CRITICAL: X issues (must fix before deploy)
- 🟡 WARNING: X issues (fix before real users)
- 🟢 RECOMMENDED: X improvements
- ✅ PASSING: X checks passed

**Verdict:** [BLOCK DEPLOY / PROCEED WITH CAUTION / READY FOR PRODUCTION]
```

### Verdict Rules:
- Any 🔴 CRITICAL → **BLOCK DEPLOY**
- No 🔴 but 3+ 🟡 → **PROCEED WITH CAUTION**
- No 🔴 and ≤2 🟡 → **READY FOR PRODUCTION**

---

## What to Scan

Scan ALL files in the project. Pay special attention to:

| Look for                  | Common file locations                                          |
|---------------------------|----------------------------------------------------------------|
| Auth config               | `SecurityConfig.java`, `middleware/auth.*`, `passport.*`       |
| CORS config               | `SecurityConfig.java`, `cors.*`, `app.*`, `settings.py`       |
| Secrets                   | `application.properties`, `.env`, `config.*`, `settings.py`   |
| Security headers          | `helmet` usage, middleware files, `SecurityConfig.java`        |
| Rate limiting             | Middleware files, `app.*`, gateway config                      |
| Input validation          | Controllers, route handlers, request schemas                   |
| SQL queries               | Repository files, ORM usage, raw query calls                   |
| Debug/dev settings        | `application.properties`, `settings.py`, `app.*`, `next.config.*` |
| Error handling            | Error middleware, exception handlers, catch blocks             |
| Deployment config         | `Dockerfile`, `docker-compose.*`, CI/CD configs                |

---

## Post-Scan Verification — Confirm Before Completing

Before delivering the report, verify:

1. ✅ You identified the framework/stack and used the right patterns
2. ✅ You read ALL 7 reference files
3. ✅ You scanned the entire codebase, not just config files
4. ✅ Every CRITICAL check was evaluated — none skipped
5. ✅ Every finding includes file path, line number, and fix
6. ✅ The summary verdict follows the rules above
7. ✅ You checked for framework-specific patterns (not just generic)
8. ✅ Passing checks are explicitly listed — show what's secure, not only what's broken
9. ✅ If frontend-only project, you noted which server-side checks don't apply
