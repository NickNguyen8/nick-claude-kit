---
paths:
  - "**/*.py"
---
# Python (extends universal/)

## Naming (extends universal/naming.md)
- snake_case functions/variables, PascalCase classes, UPPER_SNAKE_CASE module constants
- Private: `_single_underscore` prefix

## Types & Signatures
- `list[str]` not `List[str]`, `dict` not `Dict`, `X | None` not `Optional[X]`
- Explicit return types on all functions including `-> None`
- Dataclasses or NamedTuples for structured data over plain dicts

## Error Handling (extends universal/error.md)
- Raise custom exception classes, not bare `Exception("message")`
- Preserve traceback: `raise MyError("msg") from err`

## Testing (extends universal/testing.md)
- pytest with fixtures, `@pytest.mark.parametrize` for table-driven cases
- Mock with `unittest.mock.patch` at system boundaries only

## Code Style
- f-strings over `.format()` or `%`
- No mutable default args: `def f(items=None)` not `def f(items=[])`
- `logging.getLogger(__name__)` — never `print()` in library/pipeline code
- No `import *`
- Grep before adding helpers — don't duplicate existing utilities
