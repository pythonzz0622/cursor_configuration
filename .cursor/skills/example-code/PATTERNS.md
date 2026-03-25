# Example Code Patterns

Reference for the [example-code](SKILL.md) skill.

## Top Description (Required)

Every example must have a description at the top explaining what it demonstrates. Use a module docstring for `examples/` files, or a comment block for `__main__` snippets.

## examples/ Directory

- One file per module or feature: `examples/load_model.py`, `examples/train_pipeline.py`
- Mirror source structure when useful: `src/api/` → `examples/api_usage.py`
- Add a short module docstring: what the example demonstrates

## __main__ Block

- Add a short comment or docstring at the top of the block explaining what the demo does
- Use for single-module demos that show key usage
- Guard with `if __name__ == "__main__":`
- Keep short: 5–15 lines when possible

## Docstring Example

- Put under `Example:` in Google-style docstrings
- Use `>>>` for interactive-style snippets
- One concise usage per function/class when helpful

## Guidelines

- Prefer keyword arguments for clarity
- Avoid heavy dependencies; use built-in or project deps only
- Show one main path; mention edge cases in comments
- If env vars or paths are needed, document in docstring or README
