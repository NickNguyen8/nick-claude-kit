# Skill: Code Review

Reusable review procedure. Called by `/review` command or `reviewer` agent.

## Steps

1. **Get the diff**
   ```bash
   git diff HEAD~1   # or read specified file/path
   ```

2. **Read changed files in full** — never review diffs in isolation

3. **Run the test suite** — note pass/fail count

4. **Apply checklist** (from `rules/` — do not duplicate here):
   - Correctness: does it do what it claims? edge cases handled?
   - DRY: logic duplicated elsewhere in codebase?
   - Security: user input reach anything dangerous? secrets exposed?
   - Tests: is the change covered?
   - Naming: clear and searchable?

5. **Output:**
   ```
   VERDICT: APPROVE / REQUEST CHANGES / NEEDS WORK

   Issues:
     [blocking] <must fix before merge>
     [major]    <should fix>
     [minor]    <suggestion>

   Tests: <N>/<total> passing
   ```

## Depth levels

- **Inline** (`/review`): fast scan, same context, blocking issues only
- **Deep** (`reviewer` agent): full codebase, architecture check, isolated context, complete issue list
- **Audit** (`auditor` agent): security + performance + quality deep dive
