---
# No paths — loads every session, every project
---
# Universal Principles

## Single Responsibility (SRP)
One class/function = one reason to change. If you need to comment "step 1 / step 2 / step 3" inside a function — split it.

## Open/Closed
Extend behavior via composition or config, not by modifying existing stable code.

## DRY — Don't Repeat Yourself
If logic appears in 2+ places, extract it. Before adding a helper, grep the codebase — it likely exists.

## KISS — Keep It Simple
No clever code. The next reader (including AI) should understand it in 10 seconds. If you need a comment to explain what it does, simplify it.

## YAGNI — You Aren't Gonna Need It
Don't design for hypothetical future requirements. Three similar lines is better than a premature abstraction.

## Magic Numbers
Every unexplained literal → named constant. Name explains intent, not value.
```
# Bad
if retries > 3: ...

# Good
MAX_RETRIES = 3
if retries > MAX_RETRIES: ...
```
Language-specific placement: see languages/ rules.

## No Dead Code
Delete unused code. Don't comment it out. Git history is the undo button.

## No Backwards-Compatibility Shims
When changing code you own, change all call sites. Don't add `_legacy`, `_old`, `_v2` variants unless public API forces it.
