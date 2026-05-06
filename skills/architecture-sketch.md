# Skill: Architecture Sketch

Reusable design procedure. Called by `/design` command or `architect` agent.

## Steps

1. **Read before designing**
   - Read all files related to the component being designed
   - Check for existing patterns (grep for similar abstractions)
   - Identify constraints: pinned dependencies, invariants, what must not break

2. **Ask these questions first**
   - What problem does this solve that existing code doesn't?
   - What are the failure modes?
   - What changes in 6 months that would break this design?
   - Is there a simpler version that solves 80% of the problem?

3. **Sketch the design:**
   ```
   Component: <name>
   Responsibility: one sentence

   Interface:
     Input:  <type/shape>
     Output: <type/shape>
     Errors: <what can fail>

   Dependencies:
     Reads:  <what it consumes>
     Writes: <what it produces>
     Calls:  <external services/APIs>

   Files to create/modify:
     + <new file>  — purpose
     ~ <changed file>  — what changes

   What could break:
     - <risk 1>
     - <risk 2>
   ```

4. **Output an ADR** (Architecture Decision Record) for non-trivial decisions:
   ```
   ## ADR: <short title>
   Context: <why this decision is needed>
   Decision: <what was decided>
   Consequences: <tradeoffs, what this makes harder>
   ```

## Rules
- Minimal change that solves the problem — no over-engineering
- Never design without reading the existing code first
- Output design docs, not code — implementation is developer's job
