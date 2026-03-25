---
name: coding-convention-checker
description: Checks Python code against PEP8-based team conventions. Use when verifying code style, convention checks, style verification, or when the user asks to check conventions.
---

# Coding Convention Checker

When verifying Python code style, scan for violations, report each in the format below, and suggest fixes.

## Workflow

1. Read the target file(s) or selection
2. Check against rules in [CONVENTIONS.md](CONVENTIONS.md)
3. For each violation, output one block (format below)
4. Optionally run Ruff to complement manual checks

## Output Format

Use this template per violation:

```text
[Rule] section.rule_id: short description
  Location: file:line or function name
  Current: [problematic code]
  Recommended: [fixed example]
```

Example:

```text
[Rule] 1.9: Function call should use keyword arguments
  Location: utils.py:42
  Current: plot_confusion_matrix(cm_df, False, 'Confusion Matrix', CM_FIG_2)
  Recommended: plot_confusion_matrix(cm_df=cm_df, normalize=False, title='Confusion Matrix', save_path=CM_FIG_2)
```

## Rule IDs (Quick Reference)

| Section | Rules | Focus |
|---------|-------|-------|
| 1 | 1.1–1.10 | Readability (indent, line length, spacing, imports, keyword args, `_` internal) |
| 2 | 2.1–2.7 | Naming (PascalCase classes, snake_case functions, UPPER_SNAKE constants) |
| 3 | 3.1–3.8 | Type hints (typing, numpy.typing) |
| 4 | 4.1–4.4 | Docstrings (required, structure, imperative) |
| 5 | 5.1–5.2 | Other (unused args, unused imports) |

## Ruff Integration

```bash
ruff check . --output-format=concise
ruff format . --check
```

Set line length in `pyproject.toml`:

```toml
[tool.ruff]
line-length = 120
```

## Reference

Full rules and examples: [CONVENTIONS.md](CONVENTIONS.md)
