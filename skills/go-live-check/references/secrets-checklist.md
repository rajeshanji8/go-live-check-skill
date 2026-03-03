# Secrets Checklist

Scan the codebase for hardcoded secrets. This is the #1 vulnerability found in
vibe-coded applications — AI coding assistants generate working code with real
secrets inline, and developers push it without thinking twice.

---

## TLDR — What to Flag

- Any string that looks like an API key, token, password, or secret in source code
- Database connection strings with embedded credentials
- JWT secrets hardcoded as string literals
- AWS/GCP/Azure credentials in config files
- `.env` files committed to version control
- Private keys checked into the repo
- Secrets in `docker-compose.yml`, CI/CD configs, or Dockerfiles

---

## Patterns to Scan For

### API Keys and Tokens (Regex Patterns)

Look for strings matching these patterns in ALL source files:

| Pattern | What it catches |
|---------|----------------|
| `AKIA[0-9A-Z]{16}` | AWS Access Key ID |
| `[0-9a-zA-Z/+]{40}` near `aws_secret` | AWS Secret Access Key |
| `AIza[0-9A-Za-z_-]{35}` | Google API Key |
| `sk-[a-zA-Z0-9]{20,}` | OpenAI / Stripe Secret Key |
| `pk_live_[a-zA-Z0-9]{20,}` | Stripe Publishable Key (live) |
| `sk_live_[a-zA-Z0-9]{20,}` | Stripe Secret Key (live) |
| `ghp_[a-zA-Z0-9]{36}` | GitHub Personal Access Token |
| `gho_[a-zA-Z0-9]{36}` | GitHub OAuth Token |
| `github_pat_[a-zA-Z0-9_]{22,}` | GitHub Fine-Grained PAT |
| `xox[baprs]-[a-zA-Z0-9-]{10,}` | Slack Token |
| `SG\.[a-zA-Z0-9_-]{22}\.[a-zA-Z0-9_-]{43}` | SendGrid API Key |
| `[0-9]+-[0-9A-Za-z_]{32}\.apps\.googleusercontent\.com` | Google OAuth Client ID |
| `mongodb(\+srv)?://[^:]+:[^@]+@` | MongoDB connection string with password |
| `postgres(ql)?://[^:]+:[^@]+@` | PostgreSQL connection string with password |
| `mysql://[^:]+:[^@]+@` | MySQL connection string with password |
| `redis://:[^@]+@` | Redis connection string with password |
| `Bearer [a-zA-Z0-9_-]{20,}` | Hardcoded bearer tokens |
| `eyJhbGciOi[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+\.[a-zA-Z0-9_-]+` | Hardcoded JWT token |
| `sbp_[a-zA-Z0-9]{40}` | Supabase service role key |
| `supabase.*anon.*key` | Supabase anon key (may be public, but check if service key) |
| `firebase.*apiKey` | Firebase API key (often hardcoded — check if restricted) |
| `sk-ant-[a-zA-Z0-9_-]{20,}` | Anthropic API Key |
| `tvly-[a-zA-Z0-9]{20,}` | Tavily API Key |

### Variable Names That Likely Hold Secrets

Scan for assignments to these variable/property names with literal string values
(not environment variable references):

```
password, passwd, pwd, secret, api_key, apikey, api_secret, apisecret,
access_key, access_token, auth_token, token, private_key, client_secret,
db_password, database_password, jwt_secret, encryption_key, signing_key,
master_key, service_account, credentials, connection_string
```

---

## Framework-Specific Locations

### Spring Boot / Java
```properties
# ❌ BAD — secrets hardcoded
spring.datasource.password=mypassword123
spring.mail.password=smtp-password
jwt.secret=myJwtSecretKey12345
api.key=sk-abc123def456
spring.data.redis.password=redispass

# ✅ GOOD — from environment variables
spring.datasource.password=${DB_PASSWORD}
spring.mail.password=${MAIL_PASSWORD}
jwt.secret=${JWT_SECRET}
```

**Files to check:**
- `**/application.properties`, `**/application.yml`
- `**/application-*.properties` (profile-specific)
- `**/*.java` — string literals in configuration classes
- `**/bootstrap.properties`, `**/bootstrap.yml`

### Express / Node.js
```javascript
// ❌ BAD
const JWT_SECRET = 'super-secret-key-12345';
const DB_URL = 'mongodb://admin:password123@localhost:27017/mydb';
const STRIPE_KEY = 'sk_live_abc123...';

// ✅ GOOD
const JWT_SECRET = process.env.JWT_SECRET;
const DB_URL = process.env.DATABASE_URL;
const STRIPE_KEY = process.env.STRIPE_SECRET_KEY;
```

**Files to check:**
- `**/*.js`, `**/*.ts` — string literals in config, routes, services
- `**/config/*.js`, `**/config/*.ts`
- `**/.env` — should NOT be in git (check `.gitignore`)
- `**/docker-compose.yml` — embedded secrets
- `**/package.json` — scripts with inline secrets

### Django / Python
```python
# ❌ BAD — settings.py
SECRET_KEY = 'django-insecure-abc123def456'
DATABASES = {
    'default': {
        'PASSWORD': 'mypassword',
    }
}

# ✅ GOOD
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
DATABASES = {
    'default': {
        'PASSWORD': os.environ.get('DB_PASSWORD'),
    }
}
```

**Files to check:**
- `**/settings.py`, `**/settings/*.py`
- `**/*.py` — string literals in config modules
- `**/manage.py` — sometimes secrets are passed as args

### Flask / FastAPI
```python
# ❌ BAD
app.config['SECRET_KEY'] = 'my-secret-key'
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://user:pass@localhost/db'

# ✅ GOOD
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY')
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL')
```

**Files to check:**
- `**/app.py`, `**/main.py`, `**/config.py`
- `**/__init__.py` — Flask app factory
- `**/alembic.ini` — `sqlalchemy.url` with embedded password

### Next.js
```typescript
// ❌ BAD — hardcoded in source
const OPENAI_KEY = 'sk-abc123...';
const DATABASE_URL = 'postgres://user:pass@host/db';

// ✅ GOOD — from environment
const OPENAI_KEY = process.env.OPENAI_API_KEY;  // Server-side only
```

**Files to check:**
- `**/.env.local`, `**/.env.production` — should be in `.gitignore`
- `**/next.config.js` — `env` block with hardcoded values
- `**/app/**/*.ts`, `**/pages/**/*.ts` — inline secrets
- `**/lib/*.ts`, `**/utils/*.ts` — config utilities

### Rails
**Files to check:**
- `**/config/database.yml` — hardcoded passwords
- `**/config/secrets.yml` — should use `credentials.yml.enc`
- `**/config/initializers/**` — API keys
- `**/config/master.key` — should be in `.gitignore`
- `**/*.rb` — string literals in config

### ASP.NET
**Files to check:**
- `**/appsettings.json`, `**/appsettings.*.json` — connection strings, API keys
- `**/Program.cs`, `**/Startup.cs` — hardcoded config
- `**/web.config` — connection strings
- `**/*.cs` — string literals with secrets

---

## .env and .gitignore Hygiene

### Check that `.env` is gitignored
```bash
# These files MUST be in .gitignore:
.env
.env.local
.env.production
.env.*.local
*.pem
*.key
```

### Red flags
- `.env` file exists and is NOT in `.gitignore`
- `.env` file is tracked by git (check with `git ls-files .env`)
- `.env.production` checked in with real production secrets
- `config/master.key` (Rails) not in `.gitignore`
- `serviceAccountKey.json` (Firebase) checked in
- Any `*.pem`, `*.key`, `*.p12` files in the repo

---

## Docker and CI/CD

### Docker
```dockerfile
# ❌ BAD
ENV DB_PASSWORD=mysecretpassword
ENV API_KEY=sk-abc123

# ✅ GOOD — secrets passed at runtime
# Use docker secrets, env files, or runtime injection
```

```yaml
# ❌ BAD — docker-compose.yml
services:
  db:
    environment:
      POSTGRES_PASSWORD: mysecretpassword

# ✅ GOOD
services:
  db:
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}  # From .env file
```

### CI/CD Configs
Check for hardcoded secrets in:
- `**/.github/workflows/*.yml` — GitHub Actions
- `**/.gitlab-ci.yml` — GitLab CI
- `**/Jenkinsfile`
- `**/.circleci/config.yml`
- `**/bitbucket-pipelines.yml`

---

## Django `SECRET_KEY` Special Case

Django generates a random `SECRET_KEY` in `settings.py` on `startproject`.
This is ALWAYS a finding:

```python
# ❌ This exact pattern — the default Django insecure key
SECRET_KEY = 'django-insecure-...'
```

Even if it doesn't start with `django-insecure-`, a hardcoded `SECRET_KEY` in
`settings.py` is a CRITICAL finding in production.

---

## What's NOT a Finding

- Environment variable references: `${ENV_VAR}`, `process.env.*`, `os.environ.*`, `os.Getenv()`
- Placeholder values in example configs: `your-api-key-here`, `CHANGE_ME`, `xxx`
- Test fixtures with fake data (but flag if they look like real keys)
- `.env.example` files with placeholder values (these SHOULD be committed)
- Comments explaining what secret to put where
- Supabase anon keys in client-side code (they are designed to be public — but flag the **service role key** `sbp_` if found in client code)
- Firebase `apiKey` in client-side config (designed to be public — but flag if `service account JSON` is exposed)
