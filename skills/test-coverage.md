# Skill: Test Coverage

Reusable test coverage procedure. Called by `/test --coverage` or `tester` agent.

## Steps

1. **Run existing tests**
   ```bash
   <project test command>  # from CLAUDE.md Stack section
   ```

2. **Identify untested paths**
   - Happy path covered?
   - Error/exception paths?
   - Edge cases: empty input, max bounds, concurrent access, retry/fallback?
   - Boundary conditions: off-by-one, type coercion, null/undefined?

3. **Prioritize by risk**
   ```
   [critical]  business logic, auth, data mutations, money/security
   [high]      public API contracts, error handling
   [medium]    utility functions, formatters
   [low]       pure UI rendering, logging
   ```

4. **Write missing tests** — follow existing test patterns in the project:
   - Test behavior, not implementation
   - Mock only at external boundaries (DB, APIs, filesystem)
   - Never mock internal functions — if you need to, the code needs refactoring
   - One clear assertion per test
   - Test names: `<unit>_<scenario>_<expected outcome>`

5. **Report:**
   ```
   Coverage added: <N> new tests
   Gaps closed: <list>
   Remaining gaps: <list with reason if intentionally skipped>
   ```

## Rules
- Never modify test assertions to make tests pass — fix the code
- Don't test framework behavior — test your logic
- Integration tests for flows, unit tests for logic — not vice versa
