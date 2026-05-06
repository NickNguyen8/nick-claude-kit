---
paths:
  - "**/api/**"
  - "**/routes/**"
  - "**/controllers/**"
  - "**/*_controller.*"
  - "**/*_handler.*"
  - "**/*Router.*"
---
# REST API Design (extends universal/)

## HTTP Semantics
- GET: safe, idempotent → 200 OK or 404
- POST: create → 201 Created + Location header
- PUT: replace whole resource → 200 OK
- PATCH: partial update → 200 OK
- DELETE: remove → 204 No Content

## Status Codes
- 400: client sent invalid input
- 401: authentication required
- 403: authenticated but not authorized
- 404: resource not found
- 409: conflict (duplicate, state mismatch)
- 422: valid syntax but failed business validation
- 500: only for actual bugs — not client errors

## Error Response Shape (consistent across all endpoints)
```json
{ "error": "human message", "code": "MACHINE_CODE", "field": "email" }
```

## Versioning
- Version in URL path: `/api/v1/users` — don't version via headers
- Never remove fields from existing version — add new version

## Validation (extends universal/security.md)
- Validate and sanitize all inputs before processing
- Return 400 with field-level errors, not 500

## Pagination
- Cursor-based for large datasets, offset for small
- Always include total count and next cursor in response
