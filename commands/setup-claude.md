# /setup-claude

Apply Claude Code Kit standards to the current project. Works for both new and existing projects.

**Usage:** `/setup-claude`

---

## Step 1 — Detect project type

Check for these files and infer stack:
- `package.json` → Node.js / TypeScript
- `requirements.txt` / `pyproject.toml` / `setup.py` → Python
- `go.mod` → Go
- `pom.xml` / `build.gradle` → Java
- Multiple → note all stacks

Read detected files to find: project name, main entry file, test command, build command.

**If `CLAUDE.md` or `.claude/` already exists — read them first. Update, do not overwrite.**

---

## Step 2 — Confirm

```
Project : <name>
Stack   : <stack>
Entry   : <main file>
Tests   : <test command>

Will create / update:
  CLAUDE.md
  .claude/settings.json
  .claude/specs/README.md
  .claude/hooks/post-edit-test.sh
  .claude/commands/test.md
  .claude/rules/<stack>.md
  .claude/agents/<stack>-specialist.md

Proceed? (y/n)
```

---

## Step 3 — Generate CLAUDE.md

```markdown
# <Project Name> — Claude Context

## Overview
<1-2 sentences from package.json description or README first paragraph>

## Stack
- Language: <stack>
- Entry: <main file>
- Tests: `<test command>`
- Build: `<build command>`

## File Map
<list top-level directories and their purpose>

## Critical Rules
<any invariants discovered from reading the code>

## Common Pitfalls
<anything non-obvious about this codebase>
```

---

## Step 4 — Create `.claude/` scaffold

**`.claude/settings.json`:**
```json
{
  "permissions": {
    "allow": ["Bash(<test-cmd>*)", "Bash(git *)"],
    "deny": ["Read(.env)", "Write(.env)"]
  }
}
```

**`.claude/specs/README.md`:**
```markdown
# Specs
Write spec before code. Use `/spec <feature>` to create.
Template: What it does / Acceptance criteria / Implementation notes / Out of scope / Open questions
```

**`.claude/hooks/post-edit-test.sh`:**
```bash
#!/usr/bin/env bash
FILE="$1"
if [[ "$FILE" == *.py || "$FILE" == *.ts || "$FILE" == *.tsx || "$FILE" == *.go || "$FILE" == *.java ]]; then
  <test-command> 2>&1 | tail -5
fi
```

**`.claude/commands/test.md`:**
```markdown
# /test
Run: `<test-command> $ARGUMENTS`
If --fix: read failure → fix code (not test) → re-run.
```

---

## Step 5 — Create project-specific rules file

`.claude/rules/<stack>.md` with `paths:` frontmatter for auto-loading.

Only add rules **specific to this project** — not general rules already in `~/.claude/rules/languages/`.

**Python project** (`.claude/rules/pipeline.md`, `paths: ["**/*.py"]`):
- Key architecture invariants (e.g. agent contract, module boundaries)
- DRY rules: where shared helpers live, what to grep before adding

**TypeScript/Next.js** (`.claude/rules/nextjs.md`, `paths: ["**/*.ts", "**/*.tsx"]`):
- App Router patterns, Server Actions location
- LLM call patterns (central client, Zod validation)
- DB patterns (tenant scoping, pooler vs direct URL)
- i18n rules (both locale files in same commit)

**Go** (`.claude/rules/go-patterns.md`, `paths: ["**/*.go"]`):
- Error wrapping convention, context propagation
- Interface sizing decisions for this project

---

## Step 6 — Create project specialist agent

`.claude/agents/<stack>-specialist.md`:

This is a **thin extension** of a global agent. It adds project-specific context without replacing global behavior.

```markdown
---
description: <Stack> specialist for <project name>. Extends the developer agent with project-specific context.
tools:
  - Read
  - Edit
  - Write
  - Bash
model: sonnet
---

# <Stack> Specialist — <Project Name>

Extends the global **developer agent**. Apply all developer agent rules, plus:

## Project-specific context

- Architecture: <key architectural patterns>
- Test command: `<test command>` — all tests must pass before done
- Shared helpers: <where to grep before adding new utilities>
- Key constraints: <pinned deps, invariants, must-not-break>

## File patterns
- <key file locations and their purpose>
```

---

## Step 7 — Done

```
✓ CLAUDE.md
✓ .claude/settings.json
✓ .claude/specs/README.md
✓ .claude/hooks/post-edit-test.sh
✓ .claude/commands/test.md
✓ .claude/rules/<stack>.md
✓ .claude/agents/<stack>-specialist.md

Next: git add CLAUDE.md .claude/ && git commit -m "chore: add Claude kit config"
```
