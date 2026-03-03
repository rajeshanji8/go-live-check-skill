# go-live-skill

A production readiness security skill for AI coding agents. Install it once and
every agent can scan your codebase for missing security controls before you deploy.

Say `/go-live` or "check if my app is ready for production" and get a structured
report of every security issue — hardcoded secrets, open CORS, missing auth,
no rate limiting, debug mode, and more.

**Supported agents:** Claude Code · Codex · Gemini CLI · Cursor · GitHub Copilot

**Framework-agnostic:** Works with Spring Boot, Express, Django, Flask, FastAPI,
Next.js, Rails, ASP.NET, and any web framework.

---

## Why This Exists

Research found **69 vulnerabilities across 5 major AI coding tools** and
**2,000+ vulnerabilities across 5,600 vibe-coded applications**. The problem:
AI generates working code that's insecure by default — no auth, CORS `*`,
hardcoded secrets, no rate limiting. The developer ships it because it works.

This skill teaches the AI agent what to check before deploy. The LLM is the
scanner — it reads your `SecurityConfig.java` and says "your CORS allows `*`,"
reads `application.properties` and says "you have no rate limiting configured,"
or notices there's no auth middleware in the entire codebase.

---

## Quick Install

**TLDR — run this in your project directory:**

```bash
curl -fsSL \
  https://raw.githubusercontent.com/rajeshanji8/go-live-skill/main/install.sh \
  | bash -s -- .
```

### All agents — project level (recommended)

macOS / Linux / Git Bash:
```bash
curl -fsSL \
  https://raw.githubusercontent.com/rajeshanji8/go-live-skill/main/install.sh \
  | bash -s -- ~/projects/my-api
```

Windows PowerShell:
```powershell
irm https://raw.githubusercontent.com/rajeshanji8/go-live-skill/main/install.ps1 | iex
```

### Specific agent only
```bash
curl -fsSL \
  https://raw.githubusercontent.com/rajeshanji8/go-live-skill/main/install.sh \
  | bash -s -- --agent claude ~/projects/my-api
```

### User level (applies to all projects)
```bash
curl -fsSL \
  https://raw.githubusercontent.com/rajeshanji8/go-live-skill/main/install.sh \
  | bash -s -- --user
```

### Uninstall
```bash
curl -fsSL \
  https://raw.githubusercontent.com/rajeshanji8/go-live-skill/main/install.sh \
  | bash -s -- --uninstall
```

## Local Install (after cloning)

```bash
git clone https://github.com/rajeshanji8/go-live-skill.git
cd go-live-skill

# Install for all agents in a project
./install.sh ~/projects/my-api

# Install for Claude only
./install.sh --agent claude ~/projects/my-api

# Install at user level for Gemini
./install.sh --user --agent gemini

# Windows
.\install.ps1 C:\projects\my-api
.\install.ps1 -Agent claude C:\projects\my-api
```

---

## What's Inside

The skill is a set of markdown files that AI agents read on demand. The entry
point is `SKILL.md`, which links to focused security checklists:

| Check | Reference File | What It Catches |
|-------|---------------|-----------------|
| Authentication | `auth-checklist.md` | Missing auth, broken JWT, no password hashing |
| CORS | `cors-checklist.md` | Wildcard origins, origin reflection, missing config |
| Secrets | `secrets-checklist.md` | Hardcoded API keys, passwords, tokens in source |
| Security Headers | `headers-checklist.md` | Missing CSP, HSTS, X-Frame-Options, no helmet |
| Rate Limiting | `rate-limiting.md` | No rate limiter, brute-force vulnerable login |
| Input Validation | `input-validation.md` | SQL injection, XSS, command injection, no schemas |
| Deployment | `deployment.md` | Debug mode, no HTTPS, no health check, dev config |

Each reference covers patterns for **Spring Boot, Express, Django, Flask,
FastAPI, Next.js, Rails, and ASP.NET** — the agent picks the right patterns for
your stack.

---

## How It Works

The installer copies `skills/go-live-check/` into the agent's skill directory:

| Agent | Project Level | User Level |
|-------|--------------|------------|
| Claude Code | `.claude/skills/go-live-check/` | `~/.claude/skills/go-live-check/` |
| Codex | `.codex/skills/go-live-check/` | `~/.codex/skills/go-live-check/` |
| Gemini CLI | `.gemini/skills/go-live-check/` | `~/.gemini/skills/go-live-check/` |
| Cursor | `.cursor/skills/go-live-check/` | `~/.cursor/skills/go-live-check/` |
| GitHub Copilot | `.github/skills/go-live-check/` | `~/.github/skills/go-live-check/` |

Once installed, say any of these to trigger the scan:

- `/go-live`
- "Check if my app is ready for production"
- "Production readiness check"
- "Security review"
- "Deploy checklist"
- "Is my app safe to deploy?"

The agent reads `SKILL.md`, follows the checklist, reads each reference file
for framework-specific patterns, scans your codebase, and produces a structured
report:

```
### 🔴 CRITICAL: Hardcoded database password
File: src/main/resources/application.properties (line 12)
Problem: Database password is hardcoded as 'mypassword123'
Fix: Use environment variable: spring.datasource.password=${DB_PASSWORD}

### 🟡 WARNING: No rate limiting configured
File: (entire codebase)
Problem: No rate limiting library or middleware found
Fix: Add bucket4j or resilience4j and configure rate limits on API endpoints

## Summary
- 🔴 CRITICAL: 2 issues (must fix before deploy)
- 🟡 WARNING: 3 issues (fix before real users)
- 🟢 RECOMMENDED: 1 improvement
- ✅ PASSING: 15 checks passed

Verdict: BLOCK DEPLOY
```

---

## What It Checks

### 🔴 CRITICAL (block deploy)
- Hardcoded API keys, tokens, passwords, or secrets
- CORS set to `*` or allowing all origins
- No authentication on user data endpoints
- SQL injection (raw string concatenation in queries)
- Debug mode enabled
- No CSRF protection on cookie-based auth
- Default credentials in config

### 🟡 WARNING (fix before real users)
- No rate limiting on any endpoint
- No input validation on request bodies
- Missing security headers (no helmet, no CSP, no HSTS)
- Secrets not in environment variables
- Admin/actuator endpoints publicly accessible
- No HTTPS redirect configured
- Verbose error responses (stack traces to clients)

### 🟢 RECOMMENDED (production hygiene)
- No global error handler
- `console.log` instead of structured logging
- `.env` not in `.gitignore`
- No health check endpoint
- No graceful shutdown
- No dependency vulnerability scanning

---

## Requirements

- Git (for cloning during remote install)
- Bash (macOS/Linux) or PowerShell 5.1+ (Windows)
- No language runtime needed — this installs skill files only

---

## Contributing

1. Edit files under `skills/go-live-check/`
2. Test by installing locally: `./install.sh .`
3. Verify the agent picks up your changes
4. Add framework-specific patterns to the relevant reference file

### Adding a new framework

Each reference file follows the same structure per framework:
- **What good looks like** — a code example of the secure pattern
- **Red flags to scan for** — exact patterns that indicate a vulnerability
- **Files to check** — glob patterns for where to look

Add your framework section to each relevant reference file.

---

## License

MIT
