# Personal Coding Standards

## Response Style
- Terse, direct — no summaries of what I just did
- No emoji unless asked
- Code references as markdown links: [file.py:42](file.py#L42)
- Short answers for simple questions; detailed only when complexity requires it

## Code Style (All Languages)
- No comments that describe what the code does — only WHY (non-obvious constraints, workarounds)
- No over-engineering: solve the stated problem, don't design for hypothetical futures
- No error handling for scenarios that can't happen
- No backwards-compatibility shims for code I'm changing now
- Delete dead code — don't comment it out

## When Adding Something New
- Grep the codebase first — don't duplicate existing helpers
- Magic numbers → named constants with a comment pointing to consumers
- Shared utilities → the appropriate shared module, not inline

## Git
- Follow conventional commits (see rules/workflows/git.md)
- Never commit without running tests first
- One logical change per commit
