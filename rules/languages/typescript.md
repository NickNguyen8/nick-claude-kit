---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---
# TypeScript (extends universal/)

## Naming (extends universal/naming.md)
- PascalCase for types/interfaces/classes, camelCase for functions/variables
- Named exports over default exports (grep-friendly)
- Co-locate types with consumers — not a central `types/` unless truly shared

## Types
- `"strict": true` always in tsconfig
- Never `any` — use `unknown` + type guard, or define a proper type
- `interface` for object shapes, `type` for unions/aliases
- Explicit return types on all functions
- Zod for external data validation (API responses, form inputs, env vars)

## Design (extends universal/principles.md)
- Immutability: `const`, `readonly`, `as const` by default
- Pure functions over class methods for business logic
- No barrel re-exports (`index.ts`) — circular dependency risk

## React
- `function` components only, no class components
- Custom hooks for reusable stateful logic
- `useMemo`/`useCallback` only after profiling, not preemptively
- Props: `interface ComponentNameProps { ... }`

## Testing (extends universal/testing.md)
- jest: `describe`/`it` with plain English names
- `@testing-library` for React — test user interactions, not internals

## AI Anti-Patterns
- No `as SomeType` to silence type errors — fix the type
- No `!` non-null assertion without comment explaining why it's safe
- No `?.` optional chaining as substitute for proper null handling
