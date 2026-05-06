---
paths:
  - "**/*.sql"
  - "**/migrations/**"
  - "**/db/**"
---
# SQL (extends universal/)

## Safety First (extends universal/security.md)
- Parameterized queries always — never string concatenation with user input
- Migrations: always reversible with a `down` step
- Never `DROP` or `TRUNCATE` without a backup confirmed

## Query Design
- No `SELECT *` — list columns explicitly (breaks when schema changes)
- Prefer `JOIN` over subqueries for readability
- Add `LIMIT` on queries that could return unbounded rows
- Avoid N+1: use `JOIN` or bulk fetch, not loops with per-row queries

## Schema Design
- Every table: `id`, `created_at`, `updated_at` at minimum
- Foreign keys always indexed
- Soft delete: `deleted_at TIMESTAMP NULL` over hard delete when audit matters
- Boolean flags: `is_` prefix (`is_active`, `is_verified`)

## Migrations
- One migration = one logical change
- Migration filename: `YYYYMMDD_HHMMSS_description.sql`
- Test migration against a copy of prod data before running
- Never edit a migration that has already been applied — create a new one
