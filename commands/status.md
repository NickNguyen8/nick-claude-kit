# /status

Show current context — branch, recent commits, changed files.

**Usage:** `/status`

---

```bash
git branch --show-current
git log --oneline -5
git diff --stat HEAD
git status --short
```

Output:
```
Branch: <name>
Last commits: <5 lines>
Changed: <files with + / - counts>
Staged: <if any>
```
