---
name: code-review
description: Review code for quality, security, and maintainability following team standards. Use when reviewing pull requests, examining code changes, or when the user asks for a code review (코드 리뷰, 코드 검토).
---

# Code Review

## Quick Start

When reviewing code:

1. **Correctness**: Logic is sound and handles edge cases
2. **Security**: No vulnerabilities (injection, XSS, auth bypass, etc.)
3. **Readability**: Clear naming, appropriate structure
4. **Maintainability**: Single responsibility, DRY, adequate tests
5. **Standards**: Follows project conventions and style
7. **Architecture**: Patterns are appropriate (layering, dependencies, separation of concerns)

## Review Checklist

Copy and verify each item:

- [ ] Logic is correct; edge cases and error paths are handled
- [ ] No security issues (SQL injection, XSS, CSRF, exposed secrets)
- [ ] Architecture and patterns are appropriate (layering, dependencies, separation of concerns)
- [ ] Functions/classes are focused and appropriately sized
- [ ] Naming is clear and consistent
- [ ] Error handling is explicit; no bare `except`
- [ ] Tests cover the changes; coverage is adequate
- [ ] Code style matches project (linter/formatter passes)
- [ ] No unnecessary complexity or over-engineering
- [ ] Dependencies are justified and minimal

## Providing Feedback

Format each finding as:

- 🔴 **Critical**: Must fix before merge (bugs, security, correctness)
- 🟡 **Suggestion**: Consider improving (design, clarity, tests)
- 🟢 **Nice to have**: Optional enhancement (style, docs, refactor)

Include: location (file/line or scope), issue, and recommended fix.

## Python-Specific Review

When the codebase is Python, also verify:

| Area | Check |
|------|-------|
| **Type hints** | Functions and methods have annotations |
| **Docstrings** | Google-style docstrings on public APIs |
| **Style** | Ruff-compatible; PEP 8 spacing |
| **Exceptions** | Specific exceptions; informative messages |
| **Imports** | No unused imports; logical ordering |
| **Tests** | pytest; cover main paths and edge cases |
| **Async** | Use `async`/`await` for I/O-bound work |

For FastAPI: Pydantic models, dependency injection, RESTful routes.

## Example Feedback

**🔴 Critical** (line 42):
```python
query = f"SELECT * FROM users WHERE id = {user_id}"
```
Use parameterized queries to prevent SQL injection:
```python
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

**🟡 Suggestion** (line 15):
Function `process_data` does multiple things. Extract validation and formatting into helpers to improve testability.

**🟢 Nice to have**:
Add a brief module docstring describing this module's purpose.

## Additional Resources

- For detailed coding standards and patterns, see [STANDARDS.md](STANDARDS.md)
