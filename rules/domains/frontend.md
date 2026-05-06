---
paths:
  - "**/components/**"
  - "**/pages/**"
  - "**/views/**"
  - "**/screens/**"
---
# Frontend (extends universal/)

## Component Design
- One component = one responsibility (extends universal/principles.md SRP)
- Props down, events up — no side effects in render
- Extract reusable logic into custom hooks, not higher-order components

## State Management
- Local state first (`useState`) — lift only when needed
- Global state only for truly global data (auth, theme, locale)
- No business logic in UI components — use hooks or services

## Accessibility
- Every interactive element keyboard-navigable
- Images: meaningful `alt` text or `alt=""` for decorative
- Form inputs: always associated `<label>`

## Performance (extends universal/principles.md)
- No premature optimization (`useMemo`/`useCallback` only after profiling)
- Lazy load routes and heavy components
- Avoid re-renders: stable references for callbacks passed to children

## Testing (extends universal/testing.md)
- Test user interactions, not component internals
- `@testing-library`: query by accessible role/label, not CSS selectors
- No snapshot tests for logic-heavy components — test behavior
