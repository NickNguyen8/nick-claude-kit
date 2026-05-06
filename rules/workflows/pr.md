---
# No paths — workflow applies everywhere
---
# Pull Request Standards

## PR Size
- One logical change per PR — reviewers can't review 2000-line PRs effectively
- If a PR requires "and also..." — split it
- Refactoring and feature work in separate PRs

## Title Format
Same as commit: `<type>(<scope>): <what it does>`

## Description Must Include
- **Why**: what problem does this solve?
- **What**: bullet list of changes (with file paths for large changes)
- **Testing**: what did you test manually? what's automated?
- **Closes #issue** if applicable

## Before Requesting Review
- [ ] Tests pass
- [ ] No API keys or secrets in diff
- [ ] CLAUDE.md updated if architecture changed
- [ ] Self-review the diff — catch obvious issues yourself first

## Reviewing
- Comment on behavior, not style (style is handled by linter)
- `[blocking]` prefix for must-fix, `[nit]` for suggestions
- Approve only when you'd be comfortable being on-call for this code
