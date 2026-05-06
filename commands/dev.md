# /dev

Inline implementation of a small, well-defined task.

**Usage:** `/dev <task description>`

---

Invoke the **developer agent** inline (same context, not isolated):

- Input: `$ARGUMENTS` — task description
- Read spec in `.claude/specs/` if one exists
- Write tests first, then implementation
- Run test suite — zero failures required before declaring done

For complex multi-file work — use `developer` agent (isolated context) instead.
