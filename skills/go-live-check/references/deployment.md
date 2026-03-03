# Deployment Checklist

Scan the codebase for deployment misconfigurations. These are the settings that
work perfectly in development and blow up (or get exploited) in production.
Debug mode, HTTP instead of HTTPS, dev database credentials, verbose errors —
the things you forget to change when you ship.

---

## TLDR — What to Flag

- Debug mode enabled in production config
- No HTTPS redirect configured
- Dev/test database settings in production config
- Stack traces or verbose errors exposed to clients
- `.env` or config files with dev defaults that will run in production
- No health check endpoint
- No graceful shutdown handling
- Logging to console instead of structured logging
- No `.dockerignore` or `node_modules` in Docker image
- Admin/debug endpoints publicly accessible

---

## Debug Mode — CRITICAL

Debug mode in production is a backdoor. It exposes stack traces, reloads code,
enables dev tools, and sometimes gives interactive debuggers to attackers.

### Framework-Specific Debug Flags

| Framework | Debug Setting | Production Value |
|-----------|--------------|-----------------|
| **Django** | `DEBUG = True` in `settings.py` | `DEBUG = False` |
| **Flask** | `app.run(debug=True)` or `FLASK_DEBUG=1` | `debug=False`, use gunicorn |
| **FastAPI** | `--reload` flag | No `--reload` in production |
| **Spring Boot** | `spring.jpa.hibernate.ddl-auto=create` | `ddl-auto=validate` |
| **Spring Boot** | `spring.jpa.show-sql=true` | `show-sql=false` |
| **Express** | `NODE_ENV=development` | `NODE_ENV=production` |
| **Next.js** | Detailed error pages in production | Custom error pages |
| **Rails** | `config.consider_all_requests_local = true` | `= false` |
| **ASP.NET** | `ASPNETCORE_ENVIRONMENT=Development` | `= Production` |
| **ASP.NET** | `app.UseDeveloperExceptionPage()` | Remove in production |

### Red flags to scan for

**Django:**
- `DEBUG = True` in `settings.py` (or not set via env var) → exposes full tracebacks
- `DEBUG` not read from environment: `DEBUG = os.environ.get('DEBUG', 'True')` → defaults to True
- `ALLOWED_HOSTS = ['*']` → accepts requests for any hostname

**Flask:**
- `app.run(debug=True)` → interactive debugger accessible remotely
- `FLASK_DEBUG=1` in `.env` or `.flaskenv` → debug mode on
- `app.run()` used in production instead of gunicorn/uwsgi

**Spring Boot:**
- `spring.jpa.hibernate.ddl-auto=create` or `create-drop` → wipes database on restart
- `spring.jpa.hibernate.ddl-auto=update` → uncontrolled schema changes
- `spring.jpa.show-sql=true` → SQL logged (performance + info leak)
- `spring.h2.console.enabled=true` → H2 console accessible
- `management.endpoints.web.exposure.include=*` → all actuator endpoints exposed
- `spring-boot-devtools` on classpath in production → remote debugging possible, auto-reload active

**Express:**
- `NODE_ENV` not set to `production` → dev error pages, no caching
- `errorHandler` middleware exposing `err.stack` → stack traces to clients

**Next.js:**
- Default error pages showing stack traces in production
- `next.config.js` with `reactStrictMode: false` and no custom error pages

**Rails:**
- `config.consider_all_requests_local = true` in production → debug pages
- `config.log_level = :debug` in production → verbose logging

**ASP.NET:**
- `app.UseDeveloperExceptionPage()` in production pipeline → detailed errors
- `ASPNETCORE_ENVIRONMENT` set to `Development` in production deployment config

### Files to check
- `**/settings.py` (Django), `**/app.py` (Flask), `**/main.py` (FastAPI)
- `**/application.properties`, `**/application.yml` (Spring Boot)
- `**/app.js`, `**/server.js` (Express), `**/next.config.*` (Next.js)
- `**/config/environments/production.rb` (Rails)
- `**/Program.cs`, `**/Startup.cs` (ASP.NET)
- `**/Dockerfile`, `**/docker-compose.yml` — environment variables
- `**/.env`, `**/.env.production` — environment files

---

## HTTPS Configuration

### What to check
- Is there any redirect from HTTP to HTTPS?
- Are cookies marked as `Secure`?
- Is HSTS configured?

### Framework-Specific Patterns

**Spring Boot:**
```properties
# ✅ Good
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
security.require-ssl=true
```
- No `server.ssl.enabled` and no reverse proxy SSL termination → HTTP only

**Django:**
```python
# ✅ Good
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```
- `SECURE_SSL_REDIRECT = False` → no HTTPS redirect

**Express:**
```javascript
// ✅ Good — redirect middleware
app.use((req, res, next) => {
    if (req.header('x-forwarded-proto') !== 'https') {
        return res.redirect(`https://${req.header('host')}${req.url}`);
    }
    next();
});
```
- No HTTPS redirect middleware → HTTP accessible

**Rails:**
```ruby
# ✅ Good
config.force_ssl = true
```
- `config.force_ssl = false` or missing in production → no HTTPS redirect

---

## Error Handling

### Red flags to scan for
- Stack traces returned in API responses
- Database error messages exposed to clients
- Internal paths exposed in error responses (`/home/user/app/src/...`)
- No global error handler → framework defaults may expose details

**Express:**
```javascript
// ❌ BAD — stack trace in response
app.use((err, req, res, next) => {
    res.status(500).json({ error: err.message, stack: err.stack });
});

// ✅ GOOD — generic error, log details server-side
app.use((err, req, res, next) => {
    logger.error('Unhandled error', { error: err.message, stack: err.stack });
    res.status(500).json({ error: 'Internal server error' });
});
```

**Spring Boot:**
```properties
# ✅ Good — disable error details
server.error.include-message=never
server.error.include-stacktrace=never
server.error.include-binding-errors=never
```
- `server.error.include-stacktrace=always` → stack traces in responses
- No `@RestControllerAdvice` `GlobalExceptionHandler` → default Spring error page

**Django:**
- `DEBUG = True` → full tracebacks in responses
- No custom `handler500` → default Django error page

---

## Logging

### Red flags to scan for
- `console.log()` used for logging (Node.js) → no structure, no levels
- `System.out.println()` used for logging (Java) → bypasses logging framework
- `print()` used for logging (Python) → no levels, no formatting
- No logging framework configured at all
- Logging sensitive data (passwords, tokens, credit cards)
- No log rotation configured → unbounded disk usage
- `log.debug()` calls everywhere with no production filter

### What good logging looks like
- Structured logging (JSON format) with proper log levels
- Logger framework: `@Slf4j` (Java), `winston`/`pino` (Node.js), `logging` (Python)
- Log levels: ERROR for failures, WARN for unexpected, INFO for business events, DEBUG off in prod
- No PII or secrets logged

---

## Admin & Debug Endpoints

### Red flags to scan for

**Spring Boot Actuator:**
- `management.endpoints.web.exposure.include=*` → all endpoints public
- Actuator accessible without auth → `/actuator/env` leaks environment variables
- `/actuator/heapdump` public → memory dump downloadable
- Should only expose: `health`, `info`, `metrics` publicly; lock down rest

**Django Admin:**
- `urlpatterns` includes `path('admin/', admin.site.urls)` without IP restriction
- Django admin on default path `/admin/` without additional auth (2FA, IP whitelist)

**GraphQL Playground / GraphiQL:**
- Playground/GraphiQL enabled in production → schema introspection + query execution
- GraphQL introspection enabled → full schema exposed

**Express:**
- Morgan logger in `dev` format in production → verbose request logging
- `swagger-ui-express` served without auth → API docs public

**Debug Toolbars:**
- Django Debug Toolbar enabled in production
- Spring DevTools on classpath in production
- React DevTools extension hints in production build

### Files to check
- `**/application.properties` — actuator exposure
- `**/urls.py` — admin URL config
- `**/app.js` — swagger/debug middleware registration
- `**/pom.xml` — `spring-boot-devtools` should have `<optional>true</optional>` and be excluded from production builds
- `**/package.json` — `devDependencies` should not be installed in production (`npm ci --only=production`)

---

## Docker & Container Security

### Red flags to scan for
- `Dockerfile` runs as `root` (no `USER` instruction)
- No `.dockerignore` → `node_modules`, `.env`, `.git` in image
- `npm install` instead of `npm ci` in Dockerfile → non-deterministic builds
- No multi-stage build → build tools in production image
- No `HEALTHCHECK` instruction → orchestrator can't monitor health
- Secrets in `ENV` instructions → visible in image layers
- Using `latest` tag for base image → unpredictable versions
- `docker-compose.yml` with `build:` in production (should use pre-built images)

### What good Docker looks like
```dockerfile
# Multi-stage build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine
RUN addgroup -g 1001 appgroup && adduser -u 1001 -G appgroup -D appuser
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER appuser
EXPOSE 3000
HEALTHCHECK CMD wget --spider http://localhost:3000/health || exit 1
CMD ["node", "dist/index.js"]
```

### Files to check
- `**/Dockerfile`, `**/Dockerfile.*`
- `**/.dockerignore` — should exist and exclude `.env`, `node_modules`, `.git`
- `**/docker-compose.yml`, `**/docker-compose.*.yml`
- `**/k8s/**`, `**/kubernetes/**` — Kubernetes manifests

---

## Health Check Endpoint

### Red flags to scan for
- No `/health`, `/healthz`, or `/actuator/health` endpoint → monitoring blind
- Health endpoint that always returns 200 without checking dependencies → false positives
- Health endpoint that exposes internal service details to unauthenticated users

### What good health check looks like
```javascript
// Express
app.get('/health', async (req, res) => {
    try {
        await db.ping();  // Check database
        res.json({ status: 'healthy' });
    } catch {
        res.status(503).json({ status: 'unhealthy' });
    }
});
```

---

## Graceful Shutdown

### Red flags to scan for
- No SIGTERM handler → connections dropped on deploy
- No connection draining → in-flight requests fail
- Database connections not closed on shutdown → connection pool exhaustion

### What good shutdown looks like
```javascript
// Express
process.on('SIGTERM', () => {
    server.close(() => {
        db.close();
        process.exit(0);
    });
});
```

```java
// Spring Boot — built in
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

---

## Environment-Specific Config Checklist

Before deploy, verify these settings match production expectations:

| Setting | Dev Value | Production Value |
|---------|-----------|------------------|
| Debug mode | On | **Off** |
| Log level | DEBUG | INFO or WARN |
| Database | Local/H2/SQLite | Production DB |
| `ddl-auto` | create/update | **validate** or **none** |
| CORS origins | `*` or localhost | Specific domains |
| HTTPS | Optional | **Required** |
| Error details | Verbose | **Generic** |
| Admin panels | Accessible | **Restricted** |
| API docs | Public | **Auth-gated or disabled** |
| Rate limits | Disabled | **Enabled** |
