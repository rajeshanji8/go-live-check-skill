# CORS Checklist

Scan the codebase for CORS misconfigurations. Overly permissive CORS is one of
the most common vibe-coding mistakes — the app works in dev so nobody notices
it allows every origin on earth.

---

## TLDR — What to Flag

- `Access-Control-Allow-Origin: *` on endpoints that use credentials/cookies
- All origins allowed in production configuration
- CORS configured but reflecting the `Origin` header back without validation
- Credentials allowed (`Access-Control-Allow-Credentials: true`) with wildcard origin
- No CORS configuration at all (browser defaults may block, but API clients bypass)
- CORS middleware imported but not configured (uses library defaults = allow all)

---

## Spring Boot / Java

### What good CORS looks like
```java
@Bean
public CorsConfigurationSource corsConfigurationSource(
        @Value("${app.cors.allowed-origins}") List<String> allowedOrigins) {
    var config = new CorsConfiguration();
    config.setAllowedOrigins(allowedOrigins);  // From env: app.cors.allowed-origins=${CORS_ORIGINS:http://localhost:3000}
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setAllowCredentials(true);

    var source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

### Red flags to scan for
- `config.setAllowedOrigins(List.of("*"))` → all origins allowed
- `config.addAllowedOrigin("*")` → wildcard origin
- `config.setAllowedOriginPatterns(List.of("*"))` → pattern wildcard
- `@CrossOrigin` annotation with no `origins` parameter → defaults to `*`
- `@CrossOrigin(origins = "*")` → explicit wildcard on controller/method
- `CorsConfiguration().applyPermitDefaultValues()` → allows all origins
- `allowCredentials(true)` combined with wildcard origin → browser will block but signals bad config
- No `CorsConfigurationSource` bean at all → CORS not configured (may fail or be wide open depending on other config)
- CORS configured in `application.properties` with `*` values

### Files to check
- `**/SecurityConfig.java`, `**/WebSecurityConfig.java`, `**/CorsConfig.java`
- `**/WebMvcConfig.java` — `addCorsMappings()` method
- `**/*Controller.java` — `@CrossOrigin` annotations
- `**/application.properties`, `**/application.yml` — `app.cors.*` or `spring.web.cors.*`

---

## Express / Node.js

### What good CORS looks like
```javascript
const cors = require('cors');

const corsOptions = {
    origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    credentials: true,
    maxAge: 86400,
};

app.use(cors(corsOptions));
```

### Red flags to scan for
- `app.use(cors())` with no options → allows ALL origins (default behavior)
- `cors({ origin: '*' })` → explicit wildcard
- `cors({ origin: true })` → reflects any origin back (same as wildcard)
- `origin: (origin, callback) => callback(null, true)` → custom function that always allows
- `res.setHeader('Access-Control-Allow-Origin', '*')` → manual wildcard header
- `res.setHeader('Access-Control-Allow-Origin', req.headers.origin)` → reflecting origin without validation
- `cors` package imported but `origin` not restricted → permissive default
- CORS headers set manually without origin validation

### Files to check
- `**/app.js`, `**/app.ts`, `**/index.js`, `**/server.js`
- `**/middleware/*.js` — custom CORS middleware
- `**/config/cors.*`

---

## Django / Python

### What good CORS looks like
```python
# settings.py
INSTALLED_APPS = [
    'corsheaders',
    # ...
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # Must be high in the list
    # ...
]

# Explicit allowed origins
CORS_ALLOWED_ORIGINS = os.environ.get('CORS_ALLOWED_ORIGINS', 'http://localhost:3000').split(',')
CORS_ALLOW_CREDENTIALS = True
```

### Red flags to scan for
- `CORS_ALLOW_ALL_ORIGINS = True` → allows all origins
- `CORS_ORIGIN_ALLOW_ALL = True` → legacy setting, allows all origins
- `CORS_ALLOWED_ORIGINS` not set and `CORS_ALLOW_ALL_ORIGINS = True` → wide open
- `CORS_ORIGIN_WHITELIST` contains `*` or is empty with allow-all enabled
- `corsheaders` not in `INSTALLED_APPS` → CORS not handled (may fail or be unprotected)
- `CorsMiddleware` not in `MIDDLEWARE` → even with settings, CORS middleware not active
- `CorsMiddleware` placed too low in `MIDDLEWARE` stack → may not intercept preflight

### Files to check
- `**/settings.py`, `**/settings/*.py`
- `**/config/settings.py`

---

## Flask / FastAPI

### What good CORS looks like
```python
# Flask
from flask_cors import CORS
CORS(app, origins=os.environ.get('CORS_ORIGINS', 'http://localhost:3000').split(','))

# FastAPI
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=os.environ.get('CORS_ORIGINS', 'http://localhost:3000').split(','),
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

### Red flags to scan for
- `CORS(app)` with no arguments → allows all origins
- `CORS(app, resources={r"/*": {"origins": "*"}})` → wildcard
- `allow_origins=["*"]` in FastAPI → all origins
- `allow_methods=["*"]` → all HTTP methods
- `allow_headers=["*"]` → all headers (less critical but still a flag)
- No CORS middleware at all → may fail CORS or be unprotected depending on proxy

### Files to check
- `**/app.py`, `**/main.py`, `**/create_app.py`
- `**/config.py`

---

## Next.js

### What good CORS looks like
```typescript
// next.config.js or API route
export async function GET(request: NextRequest) {
    const allowedOrigins = process.env.ALLOWED_ORIGINS?.split(',') || [];
    const origin = request.headers.get('origin');

    const headers = {
        'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE',
        'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    };

    if (origin && allowedOrigins.includes(origin)) {
        headers['Access-Control-Allow-Origin'] = origin;
    }

    return NextResponse.json(data, { headers });
}
```

### Red flags to scan for
- `next.config.js` with `headers()` setting `Access-Control-Allow-Origin: *`
- API routes setting `res.setHeader('Access-Control-Allow-Origin', '*')`
- No CORS headers at all in API routes (may work in same-origin but fail cross-origin)
- `vercel.json` with wildcard CORS headers

### Files to check
- `**/next.config.js`, `**/next.config.mjs`, `**/next.config.ts`
- `**/app/api/**/route.ts` — API routes
- `**/pages/api/**` — legacy API routes
- `**/vercel.json`
- `**/middleware.ts`

---

## Rails

### Red flags to scan for
- `rack-cors` gem with `origins '*'` → allows all origins
- `resource '*'` with `origins '*'` in `cors.rb` initializer
- `config.action_controller.forgery_protection_origin_check = false`
- No `rack-cors` gem and manual `Access-Control-Allow-Origin: *` in responses

### Files to check
- `**/config/initializers/cors.rb`
- `**/Gemfile` — `rack-cors` gem
- `**/application_controller.rb` — manual header setting

---

## ASP.NET

### Red flags to scan for
- `.AllowAnyOrigin()` in CORS policy → allows all origins
- `.WithOrigins("*")` → wildcard
- `.SetIsOriginAllowed(_ => true)` → allows any origin dynamically
- `AllowAnyMethod()` combined with `AllowAnyOrigin()` → fully open
- No CORS policy configured at all
- `[EnableCors]` attribute with a policy that uses `AllowAnyOrigin()`

### Files to check
- `**/Program.cs`, `**/Startup.cs` — `AddCors()` / `UseCors()`
- `**/Controllers/**/*.cs` — `[EnableCors]` / `[DisableCors]`

---

## Common Pattern: Origin Reflection Attack

The most dangerous CORS misconfiguration is reflecting the `Origin` header
back without validation:

```
❌ BAD: Access-Control-Allow-Origin: [whatever the request sent]
✅ GOOD: Access-Control-Allow-Origin: https://myapp.com (from whitelist)
```

Look for code that reads `req.headers.origin` or `request.getHeader("Origin")`
and puts it directly into the `Access-Control-Allow-Origin` response header
without checking it against an allowlist.
