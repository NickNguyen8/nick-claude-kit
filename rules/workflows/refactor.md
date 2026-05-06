---
# No paths — workflow applies everywhere
---
# Refactoring Rules

## Green Tests First
Never refactor on a red test suite. Tests are your safety net — if they don't exist, write them first.

## Small Steps
Refactor in small, independently-committable steps. Each commit leaves the codebase in a working state.

## Never Mix Refactoring With Features
A commit either changes behavior (feature/fix) or changes structure (refactor) — never both. This makes bisect and rollback safe.

## Rename Confidently
When renaming: update all call sites. Don't leave aliases or `_old` variants — they become permanent.

## Extract When It Hurts
Extract a function/module when: you're copying logic, a function is >30 lines, or a class has >3 responsibilities. Not before.

## Delete Without Fear
If code is unused, delete it. Git history is the safety net. Commented-out code is worse than deleted code.
