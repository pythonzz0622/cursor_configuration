# PEP8-Based Coding Conventions

Reference for the [coding-convention-checker](SKILL.md) skill. Base: PEP 8.

## Rule ID Index

| ID | Rule | ID | Rule |
|----|------|-----|------|
| 1.1 | Indentation (4 spaces) | 3.1 | Required type hints |
| 1.2 | Line length, spacing | 3.2 | typing module |
| 1.3 | Import order | 3.3 | TypeVar |
| 1.4 | Spacing after imports | 3.4 | List, Tuple |
| 1.5 | Long function signatures | 3.5 | Union |
| 1.6 | Long function calls | 3.6 | Generic, Callable |
| 1.7 | Explicit return (void) | 3.7 | Optional |
| 1.8 | Return via variable | 3.8 | NumPy typing |
| 1.9 | Keyword arguments | 4.1–4.4 | Docstrings |
| 1.10 | Internal functions `_` | 5.1–5.2 | Unused args/imports |
| 2.1–2.7 | Naming convention | | |

---

## 1. Readability

### 1.1 Indentation

Use 4 spaces.

### 1.2 Line Length and Spacing

- Max 120 characters per line
- 2 blank lines between top-level def/class; 1 blank line between methods

### 1.3 Import Order

Group: built-in → third-party → custom. Blank lines between groups.

### 1.4 Spacing After Imports

2 blank lines between imports and first statement.

### 1.5 Long Function Signatures

One argument per line with indent when many args.

### 1.6 Long Function Calls

Same: one argument per line with indent.

### 1.7 (Recommended) Explicit Return

End void functions with explicit `return`.

### 1.8 (Recommended) Return via Variable

Assign to a variable, then return it (for debugging).

### 1.9 Keyword Arguments

Prefer keyword arguments in function calls.

### 1.10 Internal Functions

Prefix module-private functions with `_`.

---

## 2. Naming Convention

### 2.1 Class Names: Noun

Classes are nouns (e.g., `Detector`, `Segmenter`).

### 2.2 Class Names: PascalCase

`ImageProcessor` (O) / `Image_Processor`, `imageProcessor` (X)

### 2.3 Function Names: Verb

`train`, `predict`, `evaluate` (O) / `trainer`, `prediction` (X)

### 2.4 Function Names: snake_case

`train_model` (O) / `trainModel`, `TrainModel` (X)

### 2.5 Variables and Constants

- Variables: snake_case
- Constants: UPPER_SNAKE, placed below imports

### 2.6 Long Imports

Break across lines with parentheses.

### 2.7 Private Members

Prefix with `_` (e.g., `self._hello`).

---

## 3. Type Hinting

### 3.1 Required Type Hints

All function args and return values must be typed.

### 3.2 Use typing Module

`List`, `Dict`, `Optional`, `Union`, `Callable`, `Literal`, etc.

### 3.3 (Recommended) TypeVar

Use `TypeVar` for generic type constraints.

### 3.4 List, Tuple

`List[str]`, `Tuple[str, int, int]`

### 3.5 Union

`Union[int, float]` or `int | float`.

### 3.6 Generic, Callable

`TypeVar`, `Callable[[T], T]` for generics.

### 3.7 Optional

`Optional[int]` or `int | None` for nullable params.

### 3.8 (Recommended) NumPy Type Hints

Use `numpy.typing` (`NDArray`, `ArrayLike`). Mypy plugin in pyproject.toml.

---

## 4. Docstring

### 4.1 Required

All classes and functions must have docstrings.

### 4.2 Structure

- Description (overview)
- Args/Parameters (each param)
- Returns (type and description)
- Note (warnings, edge cases)
- Example (optional)

Imperative mood ("Return the value" not "Returns the value").

### 4.3 Function Docstring

Google-style: Args, Returns, Note. Include types in descriptions.

### 4.4 Class Docstring

Description, Attributes, Example. Methods: Args, Returns as needed.

---

## 5. Other

### 5.1 Unused Arguments

Remove unused function arguments.

### 5.2 Unused Imports

Remove unused imports.
