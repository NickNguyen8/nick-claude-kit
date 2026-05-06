# /test

Run the project test suite.

**Usage:** `/test [filter] [--fix]`

---

Auto-detect test runner from `CLAUDE.md` Stack section, then run:

```bash
<test-command> $ARGUMENTS
```

If `--fix` flag:
1. Read failure output
2. Identify the failing assertion
3. Fix the **implementation** (never the test unless spec changed)
4. Re-run — report what was broken and what was fixed

For coverage gaps — use `tester` agent instead.
