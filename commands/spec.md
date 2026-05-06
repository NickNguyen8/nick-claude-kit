# /spec

Write or update a feature spec.

**Usage:** `/spec <feature name or description>`

---

Invoke the **spec-write skill** (`skills/spec-write.md`):

- Input: `$ARGUMENTS` — feature name or description
- Scans `docs/` and `.claude/specs/` first to avoid duplication
- Outputs to `.claude/specs/<kebab-case-name>.md`
- Updates `.claude/specs/README.md` index
