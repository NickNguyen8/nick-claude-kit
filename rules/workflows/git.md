---
# No paths: — loads in every project, every session
---
# Git Rules

## Commit Message Format
`<type>(<scope>): <subject>` — imperative mood, no period at end

Types: `feat` `fix` `refactor` `test` `docs` `chore` `perf`

**Good:**
```
feat(auth): add OAuth2 Google provider
fix(api): prevent null pointer on empty response
refactor(core): split UserService into auth + profile
```
**Bad:** `fixed stuff` / `WIP` / `changes` / `update`

## Commit Body (when needed)
- Explain **why**, not what (the diff shows what)
- Note non-obvious consequences, breaking changes, alternatives considered
- `BREAKING CHANGE:` footer if public API changes

## Rebase vs Merge
| Situation | Strategy |
|---|---|
| Update local feature branch from main | `git rebase origin/main` ✓ |
| Merge feature → main | Squash merge (clean history) ✓ |
| Main / shared branch | `git merge --no-ff` only — NEVER rebase |
| AI-generated PR with many micro-commits | Squash merge ✓ |

## Rules I Never Break
- **Never `git rebase` on main or any shared branch**
- **Never `git push --force` to main** — only `--force-with-lease` on own feature branch
- **Never `git commit --amend` on pushed commits** — create a new commit instead
- **Never skip hooks** (`--no-verify`) unless CI is explicitly broken and you comment why

## Branch Naming
`feat/short-description` `fix/short-description` `refactor/scope` `docs/topic`

Avoid: `WIP`, `temp`, `test2`, `fixthis`, `nick-branch`

## Conflict Resolution
1. Understand BOTH sides before resolving — read the full context
2. When unsure which version is correct, ask — don't guess
3. After resolving: run tests before committing the merge
4. Never use "accept all incoming" or "accept all current" blindly

## PR Standards
- Title: `<type>(<scope>): <what it does>` — same as commit format
- Body: Summary (why) + Changes (what) + Testing checklist
- Link to issue: `Closes #123`
- All tests must pass before requesting review
