# Code Review Standards

Extended checklist and patterns for code review. Use when the reviewer needs deeper guidance on specific areas.

## Correctness

- **Edge cases**: Null/empty inputs, boundary values, concurrent access
- **Error paths**: Exceptions handled; no swallowed errors
- **Side effects**: State changes are explicit and predictable
- **Idempotency**: Safe to retry when applicable (APIs, jobs)

## Security

| Risk | Pattern to avoid | Preferred approach |
|------|------------------|-------------------|
| SQL injection | String concatenation in queries | Parameterized queries, ORM |
| XSS | Unescaped user content in HTML | Escape or use templating |
| Auth bypass | Missing auth checks on endpoints | Explicit auth/permission checks |
| Secret leak | Hardcoded keys, logs of sensitive data | Env vars, secrets manager, sanitize logs |
| Path traversal | User input in file paths | Validate, sanitize, restrict base path |

## API / FastAPI

- Use Pydantic for request/response validation
- Use dependency injection for DB, auth, config
- RESTful resource naming and HTTP verbs
- Consistent error response format
- API versioning if needed
- Document routes (auto-docs, descriptions)

## Python Style

- **Ruff**: No lint errors; follow project config
- **Spacing**: Two blank lines before top-level def/class; one before methods
- **Naming**: Classes (nouns), functions (verbs), constants (UPPER_SNAKE)
- **Imports**: Standard library → third-party → local; one per line when multiple
- **Docstrings**: Google style; imperative mood ("Return the value" not "Returns")

## Testing

- **Coverage**: Aim for 90%+ on new/changed code
- **Structure**: Arrange–Act–Assert
- **Independence**: No shared mutable state between tests
- **Naming**: `test_<behavior>_<scenario>` (e.g. `test_create_user_when_email_exists_raises`)
- **Fixtures**: Reuse setup; avoid duplication

## Anti-Patterns

- Bare `except:` clauses
- Mutable default arguments (`def f(x=[]):`)
- Catching and ignoring exceptions without logging
- Deep nesting (>3 levels); extract helpers
- God classes or functions (>100 lines)
- Tight coupling; prefer dependency injection
- Magic numbers; use named constants
- Commented-out code; remove or document why kept
