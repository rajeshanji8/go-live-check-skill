# Security Headers Checklist

Scan the codebase for missing security headers. Without these, the browser's
built-in security features are disabled — making XSS, clickjacking, and MIME
sniffing trivial.

---

## TLDR — What to Flag

- No `Content-Security-Policy` (CSP) header → XSS attacks unmitigated
- No `Strict-Transport-Security` (HSTS) → HTTPS can be downgraded
- No `X-Content-Type-Options: nosniff` → MIME type sniffing attacks
- No `X-Frame-Options` or `frame-ancestors` in CSP → clickjacking
- No `helmet` (Express) or equivalent middleware → none of the above are set
- `X-Powered-By` header present → leaks framework info to attackers

---

## Essential Security Headers

Every production web application should set ALL of these:

| Header | Value | Purpose |
|--------|-------|---------|
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'` | Prevents XSS by controlling allowed sources |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS for 1 year |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME type sniffing |
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Prevents clickjacking |
| `X-XSS-Protection` | `0` | Disable broken browser XSS filter (CSP replaces it) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Controls referrer info leakage |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables unused browser features |

### Headers to REMOVE
| Header | Why |
|--------|-----|
| `X-Powered-By` | Leaks framework info (`Express`, `ASP.NET`, etc.) |
| `Server` | Leaks server software and version |

---

## Express / Node.js

### What good headers look like
```javascript
const helmet = require('helmet');

app.use(helmet());  // Sets all security headers with sane defaults

// Or with custom CSP
app.use(helmet({
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"],
            scriptSrc: ["'self'"],
            styleSrc: ["'self'", "'unsafe-inline'"],  // Only if needed
            imgSrc: ["'self'", "data:", "https:"],
            connectSrc: ["'self'"],
            fontSrc: ["'self'"],
            objectSrc: ["'none'"],
            frameSrc: ["'none'"],
            upgradeInsecureRequests: [],
        },
    },
}));

// Also remove X-Powered-By
app.disable('x-powered-by');  // helmet does this too
```

### Red flags to scan for
- `helmet` not in `package.json` dependencies → no security headers at all
- `helmet` installed but not used (imported but `app.use(helmet())` missing)
- `app.use(helmet({ contentSecurityPolicy: false }))` → CSP disabled
- No `app.disable('x-powered-by')` and no `helmet` → `X-Powered-By: Express` is sent
- Manual header setting with weak values or missing headers
- `helmet` configured with `contentSecurityPolicy: false` or `hsts: false`

### Files to check
- `**/package.json` — `helmet` in dependencies
- `**/app.js`, `**/app.ts`, `**/server.js`, `**/index.js` — `helmet()` middleware registration
- `**/middleware/*.js` — custom security middleware

---

## Spring Boot / Java

### What good headers look like
```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .headers(headers -> headers
            .contentSecurityPolicy(csp ->
                csp.policyDirectives("default-src 'self'; script-src 'self'"))
            .httpStrictTransportSecurity(hsts ->
                hsts.includeSubDomains(true).maxAgeInSeconds(31536000))
            .frameOptions(frame -> frame.deny())
            .contentTypeOptions(Customizer.withDefaults())  // nosniff
            .referrerPolicy(referrer ->
                referrer.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN))
            .permissionsPolicy(permissions ->
                permissions.policy("camera=(), microphone=(), geolocation=()"))
        )
        .build();
}
```

### Red flags to scan for
- No `.headers()` configuration in `SecurityFilterChain` → defaults only (missing CSP, HSTS weak)
- `headers.disable()` → ALL security headers removed
- `.frameOptions().disable()` → clickjacking possible
- `.contentSecurityPolicy()` missing → no CSP
- `.httpStrictTransportSecurity().disable()` → HSTS disabled
- `server.servlet.session.cookie.secure=false` → cookies sent over HTTP
- `server.servlet.session.cookie.http-only=false` → cookies accessible via JavaScript

### Files to check
- `**/SecurityConfig.java`, `**/WebSecurityConfig.java`
- `**/application.properties` — `server.servlet.session.cookie.*`

---

## Django / Python

### What good headers look like
```python
# settings.py
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True  # Deprecated but still useful for older browsers
X_FRAME_OPTIONS = 'DENY'
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True

# CSP via django-csp
CSP_DEFAULT_SRC = ("'self'",)
CSP_SCRIPT_SRC = ("'self'",)
```

### Red flags to scan for
- `SECURE_HSTS_SECONDS = 0` or missing → no HSTS
- `X_FRAME_OPTIONS` not set or removed from settings → clickjacking
- `SECURE_CONTENT_TYPE_NOSNIFF = False` → MIME sniffing
- `SECURE_SSL_REDIRECT = False` → no HTTPS redirect
- `SESSION_COOKIE_SECURE = False` → cookies sent over HTTP
- `SESSION_COOKIE_HTTPONLY = False` → cookies accessible to JavaScript
- `django-csp` not installed → no Content-Security-Policy
- SecurityMiddleware removed from `MIDDLEWARE` stack
- Running `manage.py check --deploy` would report warnings

### Files to check
- `**/settings.py`, `**/settings/*.py`
- `**/requirements.txt`, `**/Pipfile` — `django-csp` package

---

## Flask / FastAPI

### What good headers look like
```python
# Flask with flask-talisman
from flask_talisman import Talisman

Talisman(app, content_security_policy={
    'default-src': "'self'",
    'script-src': "'self'",
})

# FastAPI — manual middleware or starlette
@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    return response
```

### Red flags to scan for
- No `flask-talisman` or `secure` package → no security headers
- No security header middleware in FastAPI → headers not set
- `Talisman(app, force_https=False)` → HTTPS not enforced
- `content_security_policy=False` → CSP disabled

### Files to check
- `**/app.py`, `**/main.py`, `**/create_app.py`
- `**/requirements.txt`, `**/Pipfile` — `flask-talisman`, `secure`
- Custom middleware files

---

## Next.js

### What good headers look like
```javascript
// next.config.js
const securityHeaders = [
    { key: 'Content-Security-Policy', value: "default-src 'self'; script-src 'self'" },
    { key: 'Strict-Transport-Security', value: 'max-age=31536000; includeSubDomains' },
    { key: 'X-Content-Type-Options', value: 'nosniff' },
    { key: 'X-Frame-Options', value: 'DENY' },
    { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
    { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
];

module.exports = {
    async headers() {
        return [{ source: '/(.*)', headers: securityHeaders }];
    },
};
```

### Red flags to scan for
- No `headers()` function in `next.config.js` → no security headers
- Headers only set on some routes, not `/(.*)`
- `X-Powered-By` not disabled (`poweredByHeader: false`)
- CSP missing or too permissive (`'unsafe-inline'`, `'unsafe-eval'` in script-src)

### Files to check
- `**/next.config.js`, `**/next.config.mjs`, `**/next.config.ts`
- `**/middleware.ts` — header setting in middleware
- `**/vercel.json` — header configuration

---

## Rails

### Red flags to scan for
- `config.action_dispatch.default_headers` not configured with security headers
- `SecureHeaders` gem not installed → missing headers
- `config.force_ssl = false` in production → no HSTS, no HTTPS redirect
- `X-Frame-Options` removed from default headers

### Files to check
- `**/config/environments/production.rb` — `force_ssl`, default headers
- `**/config/initializers/secure_headers.rb`
- `**/Gemfile` — `secure_headers` gem

---

## ASP.NET

### Red flags to scan for
- No `app.UseHsts()` in production pipeline → no HSTS
- No `app.UseHttpsRedirection()` → no HTTPS redirect
- Custom middleware not setting CSP, X-Frame-Options
- `NWebsec` or equivalent not installed for CSP
- `Server` header leaking IIS/Kestrel version

### Files to check
- `**/Program.cs`, `**/Startup.cs` — middleware pipeline
- `**/web.config` — custom headers in `<httpProtocol>`

---

## Cookie Security

Regardless of framework, check all cookie settings:

| Setting | Required Value | Risk if Missing |
|---------|---------------|-----------------|
| `Secure` | `true` | Cookies sent over HTTP (interceptable) |
| `HttpOnly` | `true` | Cookies accessible via JavaScript (XSS theft) |
| `SameSite` | `Strict` or `Lax` | CSRF via cross-site requests |
| `Domain` | Specific domain | Cookie sent to all subdomains |
| `Path` | Most specific path | Cookie sent to all paths |

### Red flags
- `cookie.secure = false` or `secure` flag not set
- `cookie.httpOnly = false` or `httpOnly` flag not set
- `cookie.sameSite = 'none'` without a strong reason
- Session cookies without `Secure` flag in production
