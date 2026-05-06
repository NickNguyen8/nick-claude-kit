---
paths:
  - ".github/workflows/**"
  - ".gitlab-ci.yml"
  - "Jenkinsfile"
  - ".circleci/**"
---
# CI/CD (extends universal/)

## Pipeline Must Run
- Tests on every push and PR — no exceptions
- Fail fast: lint → test → build → deploy (in order, stop on first failure)
- Never skip tests to speed up a deploy

## Secrets in CI
- All API keys via CI secret manager (GitHub Secrets, GitLab Variables)
- Never echo or print secrets in pipeline logs
- Rotate secrets after any accidental exposure

## Deploy Gates
- Deploy to staging automatically on merge to main
- Deploy to production requires: staging green + manual approval (or tag)
- Always have a rollback plan documented in the pipeline

## Cache Aggressively
- Cache: dependency installs, build artifacts, docker layers
- Invalidate cache: on lockfile change, never manually

## Notifications
- Notify on failure — don't let broken pipelines sit unnoticed
