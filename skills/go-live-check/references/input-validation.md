# Input Validation Checklist

Scan the codebase for missing or weak input validation. Every endpoint that
accepts user input is an attack surface. SQL injection, XSS, command injection,
path traversal — they all start with unvalidated input.

---

## TLDR — What to Flag

- Request bodies accepted without ANY validation (no schema, no type checking)
- SQL queries built with string concatenation instead of parameterized queries
- User input inserted into HTML without escaping (XSS)
- User input passed to shell commands (command injection)
- File paths built from user input without sanitization (path traversal)
- No length limits on string fields (buffer overflow, storage abuse)
- No type checking on request parameters (expecting number, getting string)
- Email/URL fields with no format validation

---

## SQL Injection — CRITICAL

This is the most dangerous input validation failure. Scan ALL database queries.

### ❌ Vulnerable Patterns (All Languages)

```java
// Java — string concatenation in SQL
String query = "SELECT * FROM users WHERE id = " + userId;
String query = "SELECT * FROM users WHERE name = '" + name + "'";
entityManager.createQuery("FROM User WHERE email = '" + email + "'");
jdbcTemplate.query("SELECT * FROM users WHERE id = " + id, mapper);
```

```javascript
// Node.js — template literals or concatenation in SQL
const query = `SELECT * FROM users WHERE id = ${userId}`;
const query = "SELECT * FROM users WHERE name = '" + name + "'";
db.query(`DELETE FROM posts WHERE id = ${req.params.id}`);
connection.query("SELECT * FROM users WHERE email = '" + req.body.email + "'");
```

```python
# Python — f-strings or % formatting in SQL
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
cursor.execute("SELECT * FROM users WHERE name = '%s'" % name)
cursor.execute("SELECT * FROM users WHERE id = " + str(user_id))
```

### ✅ Safe Patterns

```java
// Parameterized query
entityManager.createQuery("FROM User WHERE email = :email")
    .setParameter("email", email);
jdbcTemplate.query("SELECT * FROM users WHERE id = ?", new Object[]{id}, mapper);
```

```javascript
// Parameterized query
db.query('SELECT * FROM users WHERE id = $1', [userId]);
db.query('SELECT * FROM users WHERE id = ?', [userId]);
```

```python
# Parameterized query
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
cursor.execute("SELECT * FROM users WHERE id = :id", {"id": user_id})
```

### What to scan for
- String concatenation (`+`) inside any SQL string
- Template literals (`` ` ``) containing SQL keywords (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `FROM`, `WHERE`)
- f-strings in Python containing SQL keywords
- Any `query()` or `execute()` call where the SQL string is built dynamically
- `@Query` annotations in Spring with `nativeQuery = true` and concatenated strings
- Raw SQL in Django `raw()`, `extra()`, or `RawSQL()` with user input
- Sequelize `literal()` or `where(literal())` with user input
- Mongoose `$where` with user-controlled strings

### Files to check
- `**/repository/**`, `**/repositories/**` — data access layer
- `**/dao/**` — data access objects
- `**/models/**` — ORM models with custom queries
- `**/services/**` — business logic with DB calls
- Any file importing database drivers or ORMs

---

## Request Body Validation

### Spring Boot / Java
```java
// ✅ Good — validated DTO
public record CreateUserRequest(
    @NotBlank @Size(max = 100) String name,
    @NotBlank @Email String email,
    @NotBlank @Size(min = 8, max = 128) String password
) {}

@PostMapping("/users")
public ResponseEntity<UserResponse> createUser(@Valid @RequestBody CreateUserRequest request) {
    // ...
}
```

**Red flags:**
- `@RequestBody` without `@Valid` → DTO constraints not enforced
- `@Valid` present but DTO has no constraint annotations → validation is a no-op
- Raw `Map<String, Object>` as `@RequestBody` → no schema validation at all
- `@Validated` on controller class but no `@Valid` on method params
- Missing `@NotBlank`, `@NotNull`, `@Size`, `@Email` on DTO fields
- Receiving `String` instead of typed DTO for JSON body

**Files to check:** `**/*Controller.java`, `**/*Request.java`, `**/*Dto.java`

### Express / Node.js
```javascript
// ✅ Good — using joi, zod, or express-validator
const { z } = require('zod');

const createUserSchema = z.object({
    name: z.string().min(1).max(100),
    email: z.string().email(),
    password: z.string().min(8).max(128),
});

app.post('/api/users', (req, res) => {
    const result = createUserSchema.safeParse(req.body);
    if (!result.success) {
        return res.status(400).json({ errors: result.error.issues });
    }
    // Use result.data (validated)
});
```

**Red flags:**
- No `zod`, `joi`, `yup`, or `express-validator` in `package.json` → no validation library
- `req.body` used directly without validation → raw user input
- `req.params` and `req.query` used without type coercion → string vs number bugs
- Validation library installed but not applied to routes
- `parseInt(req.params.id)` without checking `NaN` → unexpected behavior

**Files to check:** `**/package.json`, `**/routes/*.js`, `**/controllers/*.js`, `**/schemas/*.js`

### Django / Python
```python
# ✅ Good — serializer validation
class CreateUserSerializer(serializers.Serializer):
    name = serializers.CharField(max_length=100)
    email = serializers.EmailField()
    password = serializers.CharField(min_length=8, max_length=128)

class UserViewSet(viewsets.ModelViewSet):
    serializer_class = CreateUserSerializer
```

**Red flags:**
- `request.data` used directly without serializer validation
- Serializer fields with no `max_length` → unbounded input
- `ModelSerializer` with `fields = '__all__'` → exposes all fields including sensitive ones
- No `validate_*` methods on serializers for custom validation

**Files to check:** `**/serializers.py`, `**/views.py`, `**/forms.py`

### Flask / FastAPI
```python
# ✅ Good — Pydantic model (FastAPI)
class CreateUserRequest(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    email: EmailStr
    password: str = Field(min_length=8, max_length=128)

@app.post("/api/users")
async def create_user(request: CreateUserRequest):
    pass  # request is already validated

# ✅ Good — marshmallow (Flask)
class CreateUserSchema(Schema):
    name = fields.Str(required=True, validate=validate.Length(max=100))
    email = fields.Email(required=True)
    password = fields.Str(required=True, validate=validate.Length(min=8))
```

**Red flags:**
- FastAPI endpoints using `dict` or `Any` instead of Pydantic models
- `request.get_json()` in Flask without schema validation
- Pydantic models with no field constraints (no `max_length`, no validation)
- `Body(...)` without a model → raw unvalidated input

**Files to check:** `**/schemas.py`, `**/models.py`, `**/routes/*.py`, `**/app.py`

---

## XSS (Cross-Site Scripting)

### Red flags to scan for
- User input rendered in HTML without escaping
- `dangerouslySetInnerHTML` in React with user-controlled content
- `v-html` in Vue with user-controlled content
- `[innerHTML]` in Angular with user-controlled content
- Template engines with auto-escaping disabled (`| safe` in Jinja2, `{{{ }}}` in Handlebars)
- `document.innerHTML = userInput` → DOM XSS
- `eval()` with user input → code execution
- `document.write()` with user input

### Files to check
- `**/*.jsx`, `**/*.tsx` — `dangerouslySetInnerHTML`
- `**/*.vue` — `v-html`
- `**/*.html` — template interpolation
- `**/*.ejs`, `**/*.hbs`, `**/*.pug` — template rendering

---

## NoSQL Injection

Extremely common in vibe-coded Node.js apps using MongoDB. Just as dangerous
as SQL injection.

### ❌ Vulnerable Patterns
```javascript
// MongoDB — user input as query operator
const user = await User.findOne({ email: req.body.email, password: req.body.password });
// If req.body.password is { "$gt": "" } → bypasses password check

// Direct user input in $where
db.collection.find({ $where: `this.name == '${userInput}'` });

// Unsanitized user input in aggregation
db.collection.aggregate([{ $match: req.body.filter }]);
```

### ✅ Safe Patterns
```javascript
// Validate and sanitize — use mongo-sanitize or express-mongo-sanitize
const sanitize = require('mongo-sanitize');
const cleanInput = sanitize(req.body);

// Or validate types explicitly
if (typeof req.body.email !== 'string' || typeof req.body.password !== 'string') {
    return res.status(400).json({ error: 'Invalid input' });
}

// Use express-mongo-sanitize middleware
const mongoSanitize = require('express-mongo-sanitize');
app.use(mongoSanitize());
```

### What to scan for
- `User.findOne()` / `find()` / `findById()` with raw `req.body` or `req.query` fields → operator injection
- No `express-mongo-sanitize` or `mongo-sanitize` in `package.json` when using MongoDB
- `$where` with user-controlled strings
- `mongoose` or `mongodb` driver used without input type checking
- Aggregation pipelines built from user input without validation

### Files to check
- `**/package.json` — `express-mongo-sanitize`, `mongo-sanitize`
- `**/models/**` — Mongoose model queries
- `**/routes/**`, `**/controllers/**` — query construction from `req.body`/`req.query`

---

## Command Injection

### Red flags to scan for
```javascript
// ❌ Node.js
const { exec } = require('child_process');
exec(`convert ${req.body.filename} output.png`);  // Command injection
exec('ls ' + userInput);

// ✅ Safe — use execFile with args array
execFile('convert', [filename, 'output.png']);
```

```python
# ❌ Python
os.system(f"convert {filename} output.png")  # Command injection
subprocess.call("ls " + user_input, shell=True)

# ✅ Safe — use list form, no shell=True
subprocess.run(["convert", filename, "output.png"])
```

- `exec()`, `eval()`, `child_process.exec()` with user input → command injection
- `os.system()`, `subprocess` with `shell=True` and user input → command injection
- `Runtime.getRuntime().exec()` with string concatenation → command injection

---

## Path Traversal

### Red flags to scan for
```javascript
// ❌ Vulnerable
const filePath = path.join('./uploads', req.params.filename);
// If filename is "../../etc/passwd" → reads system file

// ✅ Safe — validate the resolved path
const safePath = path.resolve('./uploads', req.params.filename);
if (!safePath.startsWith(path.resolve('./uploads'))) {
    return res.status(400).json({ error: 'Invalid path' });
}
```

- File paths built from user input without checking `../` traversal
- `path.join()` or string concatenation with user-supplied filenames
- File read/write operations where the path includes user input
- No path canonicalization before file operations

---

## Common Validation Rules to Check For

| Field Type | Required Validation |
|------------|-------------------|
| Strings | `max_length` set (prevent storage abuse) |
| Email | Format validation (not just `@` check) |
| URLs | Protocol whitelist (`https://` only) |
| Numbers | Min/max range |
| Arrays | Max items limit |
| File uploads | Type whitelist, max size |
| IDs | UUID format or positive integer |
| Dates | Valid date format, reasonable range |
| Phone | Format validation |
| Passwords | Min length ≥ 8, max length ≤ 128 |
