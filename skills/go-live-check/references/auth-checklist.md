# Authentication Checklist

Scan the codebase for missing or broken authentication. These patterns are
framework-specific — look for the right one based on the project's stack.

---

## TLDR — What to Flag

- API endpoints handling user data with NO auth middleware/filter
- Auth configured but not applied to all routes (missing `.authenticated()`, missing middleware)
- JWT tokens accepted without signature verification
- No session expiration / token expiration configured
- Password storage in plaintext (no hashing)
- Auth bypass via direct object references (IDOR)

---

## Spring Boot / Java

### What good auth looks like
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**", "/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()  // ← This line is critical
            )
            .build();
    }
}
```

### Red flags to scan for
- No `SecurityFilterChain` bean defined at all → no auth
- `.authorizeHttpRequests()` missing → all endpoints are open
- `anyRequest().permitAll()` → everything is public
- No `.authenticated()` on sensitive routes → data endpoints exposed
- `@PreAuthorize` used but `@EnableMethodSecurity` missing → annotations ignored silently
- `WebSecurityConfigurerAdapter` (deprecated) with empty `configure(HttpSecurity)` → no rules applied
- No `PasswordEncoder` bean → passwords stored in plaintext
- `BCryptPasswordEncoder` not used → weak hashing
- `NoOpPasswordEncoder` used → passwords stored in plaintext (common in tutorials)
- `PasswordEncoderFactories.createDelegatingPasswordEncoder()` not used → may fall back to weak encoding

### Files to check
- `**/SecurityConfig.java`, `**/WebSecurityConfig.java`
- `**/config/Security*.java`
- `**/application.properties`, `**/application.yml` — look for `spring.security.*`
- Any `@RestController` class — check if endpoints are protected

---

## Express / Node.js

### What good auth looks like
```javascript
// Middleware applied globally or per-route
const authMiddleware = (req, res, next) => {
    const token = req.headers.authorization?.split(' ')[1];
    if (!token) return res.status(401).json({ error: 'Unauthorized' });
    try {
        req.user = jwt.verify(token, process.env.JWT_SECRET);
        next();
    } catch (err) {
        return res.status(401).json({ error: 'Invalid token' });
    }
};

// Applied to protected routes
app.use('/api/users', authMiddleware);
app.use('/api/admin', authMiddleware, adminOnly);
```

### Red flags to scan for
- No auth middleware in the entire codebase → all routes are public
- `jwt.decode()` used instead of `jwt.verify()` → tokens not validated
- JWT secret is a hardcoded string (not `process.env.*`) → secret exposed
- Auth middleware exists but not applied to sensitive routes → partial protection
- `passport.js` configured but `passport.authenticate()` never called in routes
- No `express-session` or JWT — sessions not managed at all
- Token stored in `localStorage` without `httpOnly` cookie alternative

### Files to check
- `**/middleware/auth.*`, `**/middleware/authenticate.*`
- `**/routes/*.js`, `**/routes/*.ts` — look for unprotected route handlers
- `**/app.js`, `**/app.ts`, `**/index.js`, `**/server.js` — middleware registration
- `**/passport.*`, `**/auth.*`

---

## Django / Python

### What good auth looks like
```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',  # ← Global default
    ],
}

# views.py — per-view permissions
class UserViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated]
```

### Red flags to scan for
- `DEFAULT_PERMISSION_CLASSES` set to `AllowAny` → all endpoints are public
- No `DEFAULT_PERMISSION_CLASSES` in `REST_FRAMEWORK` config → defaults to open
- `@permission_classes([AllowAny])` on views handling user data
- `@login_required` missing from function-based views
- `AUTH_PASSWORD_VALIDATORS` is empty or missing → weak passwords allowed
- `SessionAuthentication` only with no CSRF → vulnerable to CSRF
- `AUTHENTICATION_BACKENDS` includes overly permissive custom backends
- Using `check_password()` correctly but `make_password()` not used for storage

### Files to check
- `**/settings.py` — `REST_FRAMEWORK`, `AUTH_PASSWORD_VALIDATORS`, `AUTHENTICATION_BACKENDS`
- `**/views.py`, `**/viewsets.py` — `permission_classes`
- `**/urls.py` — unprotected URL patterns
- `**/serializers.py` — password fields not write-only

---

## Flask / FastAPI

### What good auth looks like
```python
# FastAPI dependency injection
async def get_current_user(token: str = Depends(oauth2_scheme)):
    credentials_exception = HTTPException(status_code=401)
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    return username

@app.get("/users/me")
async def read_users_me(current_user: User = Depends(get_current_user)):
    return current_user
```

### Red flags to scan for
- Flask routes with no `@login_required` or custom auth decorator
- FastAPI endpoints with no `Depends()` for auth
- `Flask-Login` imported but `login_required` never used
- JWT decoded without algorithm specification → algorithm confusion attack
- `jwt.decode(token, options={"verify_signature": False})` → signature bypass
- `SECRET_KEY` hardcoded in source → exposed secret
- No token expiration (`exp` claim) configured

### Files to check
- `**/app.py`, `**/main.py`, `**/routes/*.py`
- `**/auth.py`, `**/dependencies.py`, `**/security.py`
- `**/config.py` — `SECRET_KEY`

---

## Next.js / React

### What good auth looks like
```typescript
// middleware.ts — protects routes at the edge
export function middleware(request: NextRequest) {
    const token = request.cookies.get('session')?.value;
    if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
        return NextResponse.redirect(new URL('/login', request.url));
    }
}

export const config = {
    matcher: ['/dashboard/:path*', '/api/user/:path*'],
};
```

### Red flags to scan for
- No `middleware.ts` / `middleware.js` at the app root → no route protection
- API routes in `app/api/` or `pages/api/` with no auth check → public endpoints
- `getServerSession()` / `getSession()` never called in API routes
- Auth state only checked client-side (React context) but server routes are open
- `next-auth` configured but `middleware.ts` doesn't protect routes
- API routes return user data without verifying the session

### Files to check
- `**/middleware.ts`, `**/middleware.js`
- `**/app/api/**/route.ts` — API route handlers
- `**/pages/api/**` — legacy API routes
- `**/auth.ts`, `**/auth.config.ts`, `**/.env.local`

---

## Rails

### What good auth looks like
```ruby
class ApplicationController < ActionController::API
  before_action :authenticate_user!  # ← Applied globally

  private

  def authenticate_user!
    token = request.headers['Authorization']&.split(' ')&.last
    @current_user = User.find_by(auth_token: token)
    render json: { error: 'Unauthorized' }, status: :unauthorized unless @current_user
  end
end
```

### Red flags to scan for
- No `before_action :authenticate_user!` in `ApplicationController`
- Controllers skip auth with `skip_before_action :authenticate_user!` on sensitive actions
- Devise installed but `authenticate_user!` not enforced
- No `has_secure_password` on User model → passwords not hashed
- `find` used with user-supplied params without scoping → IDOR

### Files to check
- `**/application_controller.rb`
- `**/controllers/**/*.rb` — `skip_before_action` usage
- `**/models/user.rb` — `has_secure_password`
- `**/config/routes.rb` — unprotected routes

---

## ASP.NET

### What good auth looks like
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => {
        options.TokenValidationParameters = new TokenValidationParameters {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
        };
    });

// In pipeline
app.UseAuthentication();
app.UseAuthorization();

// On controllers
[Authorize]
public class UsersController : ControllerBase { }
```

### Red flags to scan for
- No `[Authorize]` attribute on controllers handling user data
- `[AllowAnonymous]` on sensitive endpoints
- `UseAuthentication()` missing from pipeline → auth middleware not active
- `UseAuthorization()` missing or placed before `UseAuthentication()`
- `ValidateIssuerSigningKey = false` → tokens not verified
- `ValidateLifetime = false` → expired tokens accepted

### Files to check
- `**/Program.cs`, `**/Startup.cs` — middleware pipeline
- `**/Controllers/**/*.cs` — `[Authorize]` and `[AllowAnonymous]`
- `**/appsettings.json` — JWT configuration

---

## Go (Gin / Echo / Fiber)

### What good auth looks like
```go
// Gin middleware
func AuthMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        tokenString := c.GetHeader("Authorization")
        if tokenString == "" {
            c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})
            return
        }
        token, err := jwt.Parse(strings.TrimPrefix(tokenString, "Bearer "),
            func(t *jwt.Token) (interface{}, error) {
                if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
                    return nil, fmt.Errorf("unexpected signing method")
                }
                return []byte(os.Getenv("JWT_SECRET")), nil
            })
        if err != nil || !token.Valid {
            c.AbortWithStatusJSON(401, gin.H{"error": "invalid token"})
            return
        }
        c.Set("user", token.Claims)
        c.Next()
    }
}

// Applied to protected group
api := r.Group("/api", AuthMiddleware())
```

### Red flags to scan for
- No auth middleware in any route group → all endpoints public
- JWT parsed without verifying signing method → algorithm confusion attack
- `jwt.Parse()` without key validation function → tokens not verified
- JWT secret hardcoded as string literal (not from `os.Getenv`)
- Auth middleware defined but not applied to route groups
- No `bcrypt.CompareHashAndPassword` for password verification → plaintext passwords

### Files to check
- `**/middleware/*.go` — auth middleware
- `**/main.go`, `**/router.go`, `**/routes.go` — route group setup
- `**/handler/*.go`, `**/handlers/*.go` — request handlers
- `**/config/*.go` — JWT secret configuration

---

## Common Patterns (All Frameworks)

### Password Storage
| ❌ Bad | ✅ Good |
|--------|---------|
| Storing plaintext passwords | bcrypt, scrypt, argon2 |
| MD5 or SHA-1 hashing | bcrypt with cost ≥10 |
| Custom hashing function | Framework-provided password hasher |
| Same salt for all users | Per-user random salt (bcrypt does this) |

### Token Security
| ❌ Bad | ✅ Good |
|--------|---------|
| JWT with `"alg": "none"` | Explicit algorithm specification |
| Symmetric key in source code | Key from env var or secrets manager |
| No token expiration | Short-lived tokens (15min access, 7d refresh) |
| Token in URL params | Token in `Authorization` header or `httpOnly` cookie |
