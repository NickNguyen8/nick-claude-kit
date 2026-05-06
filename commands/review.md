# /review

Quick inline code review of recent changes.

**Usage:** `/review [file or scope]`

---

Invoke the **code-review skill** (`skills/code-review.md`) at **inline depth**:

- Input: `$ARGUMENTS` (file path, or empty = `git diff HEAD~1`)
- Depth: fast scan, same context, blocking issues only
- For deep review (full codebase, architecture) — use `reviewer` agent
- For security + performance audit — use `auditor` agent
