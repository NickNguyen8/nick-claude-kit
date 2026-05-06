---
# No paths — loads every session
---
# Testing (Universal)

## Test Behavior, Not Implementation
Tests verify what the system does, not how it does it. If refactoring breaks tests without changing behavior, the tests are wrong.

## Mock Only at System Boundaries
Mock: HTTP calls, databases, file I/O, clocks, random. Don't mock: internal functions, pure logic, value objects.

## One Assertion Per Test (When Possible)
Failing tests should tell you exactly what broke. Multiple assertions in one test hide the root cause.

## Descriptive Test Names
Name = behavior being tested.
```
# Bad
def test_user(): ...

# Good
def test_returns_404_when_user_not_found(): ...
def test_rejects_duplicate_email(): ...
```

## Arrange / Act / Assert
Every test has three clear sections. No interleaving.

## Tests Must Be Fast and Deterministic
Unit tests < 100ms. No random seeds, no time.now() without mocking, no network calls.

## Test Data: Minimal and Explicit
Use only the data the test actually needs. Shared fixtures for setup/teardown, not for business data.

## Coverage Is a Floor, Not a Goal
80%+ coverage is a minimum signal, not a target to game. An untested critical path is worse than 60% overall.

## Language-Specific
See `languages/` for pytest, JUnit, go test, jest patterns.
