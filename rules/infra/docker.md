---
paths:
  - "**/Dockerfile*"
  - "**/docker-compose*"
  - "**/.dockerignore"
---
# Docker (extends universal/security.md)

## Multi-Stage Builds
Separate build stage from runtime stage — final image has no build tools or source code.

## No Secrets in Images
Never `COPY .env` or `ARG API_KEY` in Dockerfile — use runtime env vars or secret mounts.

## Non-Root User
Run process as non-root: `USER node` or `USER appuser` in final stage.

## Layer Caching
Copy dependency files first, install, then copy source:
```dockerfile
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

## Health Checks
Every service container needs `HEALTHCHECK` — enables orchestrator to detect failures.

## .dockerignore
Always include: `node_modules`, `.env`, `*.log`, `.git`, `dist`, `__pycache__`
