# Rate Limiting Checklist

Scan the codebase for missing rate limiting. Without it, a single script can
brute-force passwords, exhaust API quotas, or DDoS your application. This is
the most overlooked security control in vibe-coded apps — it never comes up in
development because the developer is the only user.

---

## TLDR — What to Flag

- No rate limiting middleware/library in the entire project
- Rate limiter imported but not applied to routes
- Login/signup endpoints with no rate limiting (brute-force risk)
- API endpoints with no request limits (abuse risk)
- Rate limits set too high to be effective (>1000 req/min for login)
- Rate limiting by IP only behind a proxy without trusting `X-Forwarded-For`

---

## Express / Node.js

### What good rate limiting looks like
```javascript
const rateLimit = require('express-rate-limit');

// Global API rate limit
const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,  // 15 minutes
    max: 100,                   // 100 requests per window
    standardHeaders: true,
    legacyHeaders: false,
    message: { error: 'Too many requests, try again later' },
});
app.use('/api/', apiLimiter);

// Stricter limit for auth endpoints
const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 5,                     // Only 5 login attempts per 15 min
    message: { error: 'Too many login attempts' },
});
app.use('/api/auth/login', authLimiter);
app.use('/api/auth/register', authLimiter);
```

### Red flags to scan for
- `express-rate-limit` not in `package.json` → no rate limiting
- `express-rate-limit` installed but not used in app setup
- Rate limiter applied globally but not to `/auth/login` specifically (default may be too generous)
- `max: 10000` or unreasonably high limits (effectively no limit)
- No rate limiter on file upload endpoints → storage abuse
- No rate limiter on password reset endpoint → enumeration attack
- Using `express-rate-limit` behind a proxy without `app.set('trust proxy', 1)` → limits by proxy IP, not client IP
- No `express-slow-down` or alternative for graduated throttling

### Files to check
- `**/package.json` — `express-rate-limit`, `rate-limiter-flexible`
- `**/app.js`, `**/app.ts`, `**/server.js` — middleware registration
- `**/middleware/*.js` — custom rate limiting
- `**/routes/auth.*` — login/register endpoints

---

## Spring Boot / Java

### What good rate limiting looks like
```java
// Using bucket4j or resilience4j
@Configuration
public class RateLimitConfig {

    @Bean
    public FilterRegistrationBean<RateLimitFilter> rateLimitFilter() {
        var filter = new FilterRegistrationBean<RateLimitFilter>();
        filter.setFilter(new RateLimitFilter());
        filter.addUrlPatterns("/api/*");
        filter.setOrder(1);
        return filter;
    }
}

// Or with Spring Cloud Gateway
spring.cloud.gateway.routes[0].filters[0]=RequestRateLimiter=10,20
```

### Red flags to scan for
- No `bucket4j`, `resilience4j`, or `guava` rate limiter in `pom.xml` → no rate limiting
- No rate limit filter or interceptor registered → endpoints unlimited
- `spring-boot-starter-actuator` endpoints have no rate limit → monitoring abuse
- API Gateway configured without rate limiting filters
- No `@RateLimiter` annotation or equivalent on sensitive endpoints
- Rate limiting only on gateway but not on individual services (if microservices)

### Files to check
- `**/pom.xml` — `bucket4j`, `resilience4j`, `guava` RateLimiter
- `**/config/RateLimit*.java`, `**/filter/RateLimit*.java`
- `**/application.properties` — gateway rate limit settings
- `**/*Controller.java` — rate limit annotations

---

## Django / Python

### What good rate limiting looks like
```python
# settings.py with Django REST Framework
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '20/minute',
        'user': '100/minute',
        'login': '5/minute',
    },
}

# Per-view throttle
class LoginView(APIView):
    throttle_classes = [LoginRateThrottle]
```

### Red flags to scan for
- No `DEFAULT_THROTTLE_CLASSES` in `REST_FRAMEWORK` settings → no rate limiting
- `DEFAULT_THROTTLE_RATES` missing → throttle classes defined but no rates
- `django-ratelimit` not installed and no DRF throttling → no rate limiting
- Login view has no throttle class → brute-force possible
- Throttle rates too high (`'anon': '10000/minute'`) → effectively unlimited

### Files to check
- `**/settings.py` — `REST_FRAMEWORK` throttle settings
- `**/requirements.txt`, `**/Pipfile` — `django-ratelimit`
- `**/views.py` — `throttle_classes` on sensitive views

---

## Flask / FastAPI

### What good rate limiting looks like
```python
# Flask with flask-limiter
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app=app,
    key_func=get_remote_address,
    default_limits=["100 per minute"],
    storage_uri="redis://localhost:6379",
)

@app.route("/api/auth/login", methods=["POST"])
@limiter.limit("5 per minute")
def login():
    pass

# FastAPI with slowapi
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/api/auth/login")
@limiter.limit("5/minute")
async def login(request: Request):
    pass
```

### Red flags to scan for
- No `flask-limiter` in `requirements.txt` → no rate limiting for Flask
- No `slowapi` in `requirements.txt` → no rate limiting for FastAPI
- `flask-limiter` installed but no `@limiter.limit()` decorators → not applied
- `default_limits` not set → only decorated endpoints are limited
- Using in-memory storage for rate limits → resets on restart, no distributed support
- Login/register routes not rate limited

### Files to check
- `**/requirements.txt**, **Pipfile` — `flask-limiter`, `slowapi`
- `**/app.py`, `**/main.py` — limiter initialization
- `**/routes/*.py` — `@limiter.limit()` decorators

---

## Next.js

### What good rate limiting looks like
```typescript
// Using upstash ratelimit or custom middleware
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
    redis: Redis.fromEnv(),
    limiter: Ratelimit.slidingWindow(10, '10 s'),
});

// In API route
export async function POST(request: NextRequest) {
    const ip = request.ip ?? '127.0.0.1';
    const { success } = await ratelimit.limit(ip);
    if (!success) {
        return NextResponse.json({ error: 'Too many requests' }, { status: 429 });
    }
    // ... handle request
}
```

### Red flags to scan for
- No `@upstash/ratelimit`, `rate-limiter-flexible`, or similar in `package.json` → no rate limiting
- API routes in `app/api/` with no rate limit check → unlimited access
- Rate limiting only on some API routes, not all
- No rate limiting in `middleware.ts` → no global protection

### Files to check
- `**/package.json` — rate limiting packages
- `**/app/api/**/route.ts` — rate limit checks
- `**/middleware.ts` — global rate limiting
- `**/lib/ratelimit.*` — rate limit configuration

---

## Rails

### Red flags to scan for
- No `rack-attack` gem → no rate limiting
- `Rack::Attack` not configured in initializer → gem installed but inactive
- Login endpoint not throttled → brute-force
- No `throttle` rules defined

### Files to check
- `**/Gemfile` — `rack-attack`
- `**/config/initializers/rack_attack.rb`

---

## ASP.NET

### Red flags to scan for
- No `AddRateLimiter()` in service configuration (.NET 7+) → no rate limiting
- No `UseRateLimiter()` in pipeline → middleware not active
- No `[EnableRateLimiting]` attribute on controllers → endpoints unlimited
- `AspNetCoreRateLimit` NuGet package not installed (pre-.NET 7)

### Files to check
- `**/Program.cs` — `AddRateLimiter()`, `UseRateLimiter()`
- `**/Controllers/**/*.cs` — `[EnableRateLimiting]`
- `**/appsettings.json` — rate limit configuration

---

## Endpoints That MUST Be Rate Limited

Regardless of framework, these endpoints need the strictest rate limits:

| Endpoint | Why | Recommended Limit |
|----------|-----|-------------------|
| Login (`/auth/login`) | Brute-force passwords | 5 req/15min per IP |
| Registration (`/auth/register`) | Spam accounts | 3 req/hour per IP |
| Password reset (`/auth/reset`) | Email bombing | 3 req/hour per IP |
| OTP/2FA verification | OTP brute-force | 5 req/15min per IP |
| File upload | Storage abuse | 10 req/hour per user |
| Email/notification send | Spam | 10 req/hour per user |
| API general | Abuse/DDoS | 100 req/min per user |
| Webhooks | Amplification | 60 req/min per IP |

If NONE of these have rate limits, that's a 🟡 WARNING finding.
If login/register specifically have no rate limits, escalate to high priority.
