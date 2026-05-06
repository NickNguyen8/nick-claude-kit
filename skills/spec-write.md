# Skill: Spec Write

Reusable spec-writing procedure. Called by `/spec` command or `ba`/`architect` agents.

## Steps

1. **Scan existing docs**
   ```bash
   find docs/ .claude/specs/ -name "*.md" 2>/dev/null | head -30
   ```
   Read titles and first paragraphs. Identify: already documented? related specs to reference?

2. **Check for overlap**
   If topic already covered: name the file, ask "update that or create distinct sub-spec?"

3. **Write the spec** to `.claude/specs/<kebab-case-name>.md`:

   ```markdown
   # Feature: <Name>

   ## What it does
   One paragraph. Input → Output. Who uses it and why.

   ## Acceptance criteria
   - [ ] Given <context>, when <action>, then <outcome>
   - [ ] Edge case: <empty/null/error state>
   - [ ] Edge case: <concurrent/retry/fallback>

   ## Implementation notes
   - Follow existing patterns: <reference relevant files>
   - Key constraints: <pinned deps, invariants, must-not-break>

   ## Out of scope
   - <explicitly excluded to prevent scope creep>

   ## Open questions
   - <unresolved decisions>
   ```

4. **Cross-reference**: add link in related docs if relevant. Update `.claude/specs/README.md` index.

## Rules
- Separate WHAT (requirements) from HOW (implementation)
- Flag ambiguity explicitly — never assume unstated requirements
- No spec is complete without acceptance criteria
