---
paths:
  - "**/models/**"
  - "**/repositories/**"
  - "**/dao/**"
  - "**/*_repository.*"
  - "**/*_dao.*"
  - "**/*Model.*"
---
# Database Layer (extends universal/)

## Repository Pattern
- Repository = only data access (no business logic)
- Return domain objects, not raw DB rows
- One repository per aggregate root

## Transactions
- Wrap multi-step writes in a transaction
- Keep transactions short — no external calls (HTTP, queue) inside a transaction
- Rollback on any failure, log what was rolled back

## Query Safety (extends universal/security.md)
- Parameterized queries always — see languages/sql.md
- No raw queries in business logic — use ORM or repository methods

## Performance
- Index every foreign key and every column used in WHERE/ORDER BY
- Avoid N+1: use eager loading or batch fetch at the repository layer
- Log slow queries (>200ms) at WARN level

## Migrations (extends languages/sql.md)
- Always test migration on a staging environment first
- Zero-downtime: add columns nullable first, backfill, then add constraint
