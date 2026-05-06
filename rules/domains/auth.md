---
paths:
  - "**/auth/**"
  - "**/authentication/**"
  - "**/authorization/**"
  - "**/*auth*"
  - "**/*token*"
  - "**/*session*"
---
# Auth (extends universal/security.md)

## Passwords
- Never store plaintext — bcrypt or argon2 with salt, cost factor ≥12
- Never log passwords at any level, including debug

## Tokens (JWT / Session)
- Validate signature + expiry on every request — never trust payload without verification
- Short-lived access tokens (15min–1h), longer refresh tokens (7–30 days)
- Store refresh tokens server-side (DB/Redis) to enable revocation
- Never store JWTs in localStorage — use httpOnly cookies

## Authorization
- Check permission on every sensitive operation, not just at route level
- Principle of least privilege: grant minimum required permissions
- Fail closed: deny by default, allow explicitly

## Common Vulnerabilities
- Never build auth logic from scratch — use battle-tested libraries
- CSRF protection on state-changing endpoints (SameSite=Strict cookie or CSRF token)
- Rate-limit login endpoints to prevent brute force
- Don't leak whether email exists in "forgot password" flow — always same response
