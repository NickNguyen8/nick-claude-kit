# ~/.claude/ — Claude Code Kit

Loads into **every project** on this machine. Project `.claude/` adds on top.

> `~/.claude/` contains folders managed internally by Claude Code (sessions, cache, telemetry, memory).
> **Only edit these:** `agents/` `skills/` `commands/` `rules/` `CLAUDE.md` `README.md`

---

## Kit Structure

```
~/.claude/
├── CLAUDE.md                         # Personal coding style
├── README.md                         # This file
│
├── agents/                           # SDLC roles — run in isolated context window
│   ├── ba.md                         # Requirements → user stories + acceptance criteria
│   ├── architect.md                  # Design → constraints, ADRs, risks
│   ├── developer.md                  # Implement → code + tests (TDD)
│   ├── reviewer.md                   # Review → APPROVE / REQUEST CHANGES
│   ├── tester.md                     # Coverage → edge cases, boundaries
│   └── auditor.md                    # Audit → security, performance, quality
│
├── skills/                           # Reusable procedures — called by commands or agents
│   ├── code-review.md                # How to do a code review (checklist + output format)
│   ├── spec-write.md                 # How to write a feature spec
│   ├── architecture-sketch.md        # How to sketch a system design
│   └── test-coverage.md              # How to assess and add test coverage
│
├── commands/                         # Slash commands — manual entry points
│   ├── setup-claude.md               # /setup-claude → scaffold any project
│   ├── brainstorm.md                 # /brainstorm <topic>
│   ├── spec.md                       # /spec <feature> → spec-write skill
│   ├── design.md                     # /design <component> → architecture-sketch skill
│   ├── dev.md                        # /dev <task> → developer agent inline
│   ├── test.md                       # /test [filter] [--fix]
│   ├── review.md                     # /review [file] → code-review skill
│   └── status.md                     # /status → branch + context
│
└── rules/                            # Knowledge — auto-load by file path (5 layers)
    ├── universal/                    # No path filter — loads every session
    │   ├── principles.md             # SOLID, DRY, KISS, YAGNI, magic numbers
    │   ├── error.md                  # Exception philosophy, log once with context
    │   ├── testing.md                # Test behavior not implementation, mock boundaries
    │   ├── naming.md                 # Searchable names, intent over type
    │   ├── security.md               # Input validation, no secrets, OWASP top 10
    │   └── docs.md                   # Why-not-what comments, README standards
    ├── languages/                    # Load when file extension matches
    │   ├── python.md       *.py
    │   ├── typescript.md   *.ts  *.tsx
    │   ├── java.md         *.java
    │   ├── golang.md       *.go
    │   └── sql.md          *.sql  migrations/**
    ├── domains/                      # Load when directory pattern matches
    │   ├── api.md          **/api/**  **/routes/**  **/controllers/**
    │   ├── database.md     **/models/**  **/repositories/**
    │   ├── frontend.md     **/components/**  **/pages/**
    │   └── auth.md         **/auth/**  **/*token*  **/*session*
    ├── workflows/                    # No path filter — loads every session
    │   ├── git.md                    # Conventional commits, branch naming, rebase
    │   ├── pr.md                     # PR size, description, review checklist
    │   └── refactor.md               # Green-first, small steps, no mix with feature
    └── infra/                        # Load when infra file matches
        ├── docker.md       Dockerfile*  docker-compose*
        └── ci.md           .github/workflows/**  .gitlab-ci.yml
```

---

## How the Four Layers Relate

```
rules/     KNOWLEDGE    — what good code looks like (principles, patterns)
skills/    PROCEDURES   — how to execute a task (step-by-step, reusable)
agents/    ROLES        — who executes in isolation (persona + skills + output format)
commands/  ENTRY POINTS — how user triggers (thin wrapper → skill or agent)
```

**Example chain:**
```
User: /review
  commands/review.md   →   skills/code-review.md   →   applies rules/**
                                                    →   delegates to agents/reviewer.md
```

---

## Agents — When to Use Each

| Agent | Invoke when | Output |
|---|---|---|
| `ba` | Problem not fully defined | User stories + AC → `.claude/specs/` |
| `architect` | Know WHAT, need HOW | Design doc, constraints, risks |
| `developer` | Complex multi-file implementation | Code + tests |
| `reviewer` | Before merging a branch | APPROVE / REQUEST CHANGES |
| `tester` | Need more test coverage | Tests for edge cases and boundaries |
| `auditor` | Before release or when suspicious | Security + perf + quality findings |

**Agent vs Command:**
- **Agent** — complex task, needs focus isolation, deep multi-file analysis
- **Command** — quick inline task, same conversation context

**Invoke:** `"Use developer agent to implement the spec in .claude/specs/feature.md"`

---

## Commands — Quick Reference

| Command | When | Output |
|---|---|---|
| `/setup-claude` | New or existing project | CLAUDE.md + .claude/ scaffold |
| `/brainstorm <topic>` | Don't know how to approach | 3+ options with tradeoffs |
| `/spec <feature>` | Write or update a spec | `.claude/specs/<name>.md` |
| `/design <component>` | Quick architecture sketch | Diagram + files to change |
| `/dev <task>` | Inline implementation, small | Code changes + test result |
| `/test [--fix]` | Run test suite | Pass/fail, auto-fix if --fix |
| `/review [file]` | Quick code review | APPROVE / NEEDS WORK |
| `/status` | Current context | Branch, commits, changed files |

---

## Rules Loading Order (per file)

```
1. universal/   — always (every session, every file)
2. workflows/   — always (every session, every file)
3. languages/   — when file extension matches
4. domains/     — when directory pattern matches
5. infra/       — when infra file matches
```

Later = higher priority. A Go-specific rule overrides a universal rule for `.go` files.

**DRY rule:** Never repeat knowledge at a lower layer.
```
universal/principles.md  →  "no magic numbers"  (all languages)
languages/python.md      →  "UPPER_SNAKE_CASE at module top"  (Python-specific only)
```

---

## How It Combines with a Project

```
~/.claude/CLAUDE.md        +  <project>/CLAUDE.md         →  both active
~/.claude/rules/universal/ +  (always)                    →  universal baseline
~/.claude/rules/languages/ +  <project>/.claude/rules/    →  both load by path match
~/.claude/agents/          +  <project>/.claude/agents/   →  project overrides global (same name)
~/.claude/skills/          +  <project>/.claude/skills/   →  project overrides global (same name)
~/.claude/commands/        +  <project>/.claude/commands/ →  both available (/user:cmd vs /project:cmd)
~/.claude/settings.json    +  <project>/.claude/settings.json  →  arrays merge, project wins on conflict
```

---

## Per-Project Setup

Run `/setup-claude` in any project to generate:
- `CLAUDE.md` — architecture, stack, file map, critical rules
- `.claude/settings.json` — allow/deny permissions
- `.claude/specs/README.md` — spec template for this project
- `.claude/hooks/post-edit-test.sh` — auto-run tests after edits
- `.claude/commands/test.md` — project-specific test runner
- `.claude/rules/<stack>.md` — project-specific knowledge (paths-scoped)
- `.claude/agents/<stack>-specialist.md` — thin domain specialist (extends global agent)

**Behavior when files already exist:** `/setup-claude` reads first, merges — never overwrites.

---

## Extending This Kit

| Need | Where | How |
|---|---|---|
| New language rule | `rules/languages/<lang>.md` | Add `paths: ["**/*.<ext>"]` frontmatter |
| New domain rule | `rules/domains/<domain>.md` | Add `paths:` scoped to directory pattern |
| New SDLC agent | `agents/<role>.md` | Available in all projects immediately |
| New reusable procedure | `skills/<procedure>.md` | Agents and commands reference it |
| New global command | `commands/<cmd>.md` | Only if useful across ALL projects |
| Project-specific anything | `<project>/.claude/<type>/` | Overrides or extends global |

---

## Applying to an Existing Project

`/setup-claude` handles all scenarios:

| Situation | Action |
|---|---|
| `CLAUDE.md` already exists | Read it → merge missing sections — do not overwrite |
| `docs/` already exists | Scan all docs, `/spec` will reference them |
| `.claude/` already exists | Add missing files, keep existing ones |
| Rule name conflict | Project rule wins |
| Agent name conflict | Project agent wins |
