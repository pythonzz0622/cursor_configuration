---
name: pytest-skill
description: Writes pytest tests for Python code. Use when creating unit tests, writing tests, adding test coverage, or when the user asks for pytest tests.
---

# Pytest Test Writer

When writing pytest tests, follow the workflow below and apply conventions in [PATTERNS.md](PATTERNS.md).

## Workflow

1. Identify the target module, function, or class to test
2. Determine test cases: happy path, edge cases, error paths
3. Write tests in `tests/` mirroring source structure (e.g., `src/utils.py` → `tests/utils_test.py`)
4. Run tests and ensure they pass

## Test Structure

- File naming: `test_*.py`
- Function naming: `test_<behavior>_<scenario>` — keep names simple. Prefer short, clear names (e.g., `test_subtract_returns_negative`)
- **Class grouping:** Group similar tests into a `class Test<Subject>`. Use classes when multiple `test_*` functions exercise the same module, function, or behavior.
- One assertion focus per test when possible; use parametrize for variations

## Conventions

| Area | Rule |
|------|------|
| Function names | Keep simple and short; prefer clarity over verbosity |
| Classes | Group similar tests in `class Test<Subject>` |
| Fixtures | Use `@pytest.fixture` for setup; scope appropriately |
| Parametrize | Use `@pytest.mark.parametrize` for multiple inputs |
| Async | Use `pytest-asyncio`; mark with `@pytest.mark.asyncio` |
| Mocking | Use `unittest.mock` or `pytest-mock`; patch at narrowest scope |
| Exceptions | Use `pytest.raises(ExpectedError)` for exception tests |
| Coverage | Aim for main paths and edge cases; 90%+ when feasible |

## Output

- Place tests in the correct `tests/` path
- Add type hints and docstrings per project conventions
- Ensure tests are independent and repeatable

## Reference

Patterns and examples: [PATTERNS.md](PATTERNS.md)
