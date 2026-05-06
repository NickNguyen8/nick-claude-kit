---
paths:
  - "**/*.go"
---
# Go (extends universal/)

## Naming (extends universal/naming.md)
- Exported: PascalCase, unexported: camelCase
- Interfaces named by behavior: `Reader`, `Writer`, `Closer`
- Acronyms uppercase: `userID` not `userId`, `HTTPClient` not `HttpClient`

## Error Handling (extends universal/error.md)
- Always wrap with `%w`: `fmt.Errorf("failed to parse user: %w", err)`
- Sentinel errors for known states: `var ErrNotFound = errors.New("not found")`
- Never ignore: `_ = fn()` requires an explicit comment explaining why

## Context
- `context.Context` always first param, passed through full call stack
- Never `context.Background()` inside a function that received a ctx
- Check `ctx.Err()` in long-running loops

## Interfaces
- Small: 1–2 methods max (`io.Reader`, `io.Writer` pattern)
- Define in consumer package, not implementer
- Avoid `interface{}` — use generics (Go 1.18+) or concrete types

## Package Structure
```
cmd/myapp/     # entry point only
internal/      # business logic, not importable externally
pkg/           # public API — use sparingly
```

## Testing (extends universal/testing.md)
- Table-driven always: `tests := []struct{name, input string; wantErr bool}{...}`
- Interface stubs preferred over mocks for simple cases

## AI Anti-Patterns
- No goroutines in libraries — let callers control concurrency
- No channels for control flow — use `sync.WaitGroup` or context cancel
- No `init()` or package-level mutable state
- No missing nil checks on pointer returns
