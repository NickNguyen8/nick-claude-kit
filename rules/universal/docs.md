---
# No paths — loads every session
---
# Documentation (Universal)

## Comments Explain WHY, Not WHAT
The code shows what. Comments explain non-obvious constraints, workarounds, or business rules.
```
# Bad: explains what (obvious from code)
# Loop through users
for user in users:

# Good: explains why (not obvious)
# Skip inactive users — billing runs on active accounts only
for user in active_users:
```

## No Commented-Out Code
Delete it. Git is the history. Commented code is noise and confusion.

## Public APIs Need Docstrings
Every public function/class/method: one-line summary + param/return description if non-obvious. Keep it current — stale docs are worse than no docs.

## README Must Cover
- What this project does (1 paragraph)
- How to set it up (commands, not prose)
- How to run tests
- Key environment variables

## CHANGELOG for User-Facing Changes
Any change a user or API consumer would notice → entry in CHANGELOG.md under current version.

## docs/ for Reference Documentation
Stable technical specs (API contracts, platform specs, architecture decisions) live in `docs/`. CLAUDE.md is for AI-facing rules, not user docs.
