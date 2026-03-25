# Pytest Patterns

Reference for the [pytest-skill](SKILL.md) skill.

## Function Names

- Keep test function names simple and short.
- Use `test_<behavior>_<scenario>`; prefer clarity over verbosity. Use `ids` in parametrize for detailed descriptions instead of long names.

## Test Classes

- Group related tests by wrapping them in a `class Test<Subject>`.
- Use classes when multiple `test_*` functions target the same module, function, or behavior.
- Class names must be `Test*`  so pytest discovers them.
- Share fixtures via `@pytest.fixture` at class scope when tests in the same class need common setup.

## Fixtures

- `@pytest.fixture`: Shared setup. Use `scope="function"` (default), `"class"`, `"module"`, or `"session"`.
- Prefer injecting fixtures as args over `request.getfixturevalue`.
- Use `conftest.py` for fixtures shared across a directory.

## Parametrize

- `@pytest.mark.parametrize("arg1,arg2", [(a1,b1), (a2,b2)])` for multiple inputs.
- Use `ids` for readable test IDs: `parametrize(..., ids=["empty", "single", "many"])`.

## Async

- Install `pytest-asyncio`. Mark async tests: `@pytest.mark.asyncio`.
- Configure in `pyproject.toml` or `conftest.py`: `asyncio_mode = "auto"` for auto-detection.

## Mocking

- Use `pytest-mock` for `mocker` fixture: `mocker.patch("module.func", return_value=x)`.
- Patch where the name is used (target), not where it is defined.

## Exceptions

- `with pytest.raises(ValueError):` for expected exceptions.
- `pytest.raises(ValueError, match="regex")` to assert error message.

## Temporary Files

- `tmp_path` / `tmpdir`: Built-in fixture for temporary directory.

## Running Tests

```bash
pytest path/to/tests/ -v
pytest -k "test_subtract"  # filter by name
pytest --cov=src           # coverage (pytest-cov)
```
