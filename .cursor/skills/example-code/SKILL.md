---
name: example-code
description: Creates usage examples for Python code. Use when adding example code, usage examples, __main__ demos, or when the user asks for example code.
---

# Example Code Writer

When writing example code, follow the workflow and conventions in [PATTERNS.md](PATTERNS.md).

**Required**: Add a description at the top of every example explaining what it demonstrates.

## Workflow

1. Identify the target: function, class, module, or multi-file feature
2. Choose placement: `examples/`, `__main__` block, or docstring Example section
3. Write a minimal, runnable example
4. Verify it runs without extra setup

## Placement

| Location | Use case |
|----------|----------|
| `examples/` | Standalone scripts for modules or features |
| `if __name__ == "__main__"` | Quick demo in the same file |
| Docstring Example | Inline usage in Google-style docstrings |

## Conventions

- **Top description**: Every example must have an explanation at the top (module docstring or comment) describing what the example does
- Self-contained: run as-is or with minimal env setup
- Minimal: only imports and calls needed to illustrate usage
- Typed and documented per project conventions
- No mock data unless the API requires it

## Output

- Place in correct path (`examples/`, module root, or docstring)
- Add type hints and docstrings for the example if non-trivial
- Include a brief comment or docstring describing what the example demonstrates

## Reference

Patterns and format: [PATTERNS.md](PATTERNS.md)
