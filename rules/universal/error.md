---
# No paths — loads every session
---
# Error Handling (Universal)

## Catch Specific Exceptions
Never bare `catch` / `except` / `recover` — always name what you're catching.

## Log With Context, Once
Log at the top of the call stack where you have the most context. Don't re-log at every level.
```
# Bad: logged at every layer
logger.error("error in db")
logger.error("error in service")
logger.error("error in handler")

# Good: logged once with full context
logger.error("failed to create user email=%s: %s", email, err)
```

## Never Swallow Exceptions
If you catch and don't re-raise, you must handle it (log + fallback). A silent `except: pass` is a bug waiting to happen.

## Fail Fast at Boundaries
Validate inputs at system entry points (API, CLI, file I/O). Don't propagate invalid state deep into the call chain.

## Error Messages Are For Humans
Include: what failed, why it failed, what the caller can do about it.
```
# Bad
raise ValueError("invalid input")

# Good
raise ValueError(f"email must be non-empty, got: {repr(email)!r}")
```

## Language-Specific
See `languages/` for how each language expresses these patterns (Go error returns, Java checked exceptions, Python custom exception classes, TypeScript Result types).
