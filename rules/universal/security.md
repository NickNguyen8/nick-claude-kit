---
# No paths — loads every session
---
# Security (Universal)

## Validate All External Input
At every system boundary (API endpoint, CLI args, file read, webhook): validate type, length, format, range. Never trust caller.

## Never Put Secrets in Code
No API keys, passwords, tokens in source files — not even in comments. Use environment variables or secret managers.

## Never Log Secrets
Check log statements: ensure no API keys, passwords, tokens, PII appear in output.

## Parameterized Queries Only
Never build SQL/queries via string concatenation with user input. Always use prepared statements or ORM.

## Sanitize Before Render
Any user-supplied string rendered to UI must be escaped. Never use raw innerHTML / dangerouslySetInnerHTML without sanitization.

## Principle of Least Privilege
Functions, services, DB users — grant only the permissions actually needed.

## Dependency Awareness
New third-party packages should be noted and reviewed. Prefer well-maintained packages with known provenance.

## Input Validation Is Not Optional
Don't skip validation because "the frontend already validates it." Backend validates independently.

## Language / Domain Specifics
See `domains/auth.md` for authentication patterns.
See each `languages/` file for language-specific secure coding idioms.
