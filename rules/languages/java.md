---
paths:
  - "**/*.java"
---
# Java (extends universal/)

## Naming (extends universal/naming.md)
- Classes: PascalCase, Methods/variables: camelCase, Constants: UPPER_SNAKE_CASE
- Tests: `methodName_whenCondition_thenExpectation`
- Packages: lowercase reverse domain (`com.company.feature.service`)

## Design
- Records for DTOs — immutable, no setters: `record UserRequest(String email, String name) {}`
- Constructor injection only — no `@Autowired` on fields
- `Optional<T>` for nullable returns — `Optional<User> findByEmail(String email)`
- `final` fields by default
- Interface-first — define contract before implementation
- No XML config — annotation-driven only

## Error Handling (extends universal/error.md)
- Checked exceptions for recoverable conditions, unchecked for programming errors
- Never swallow `InterruptedException` — restore interrupt status

## Testing (extends universal/testing.md)
- JUnit 5: Given/When/Then blocks, `@ParameterizedTest` + `@CsvSource`
- Mock boundaries only — use Testcontainers for real DB
- AssertJ: `assertThat(result).isNotNull().hasSize(1)`

## AI Anti-Patterns
- No unchecked nulls — use `Optional<T>` or `@NonNull`
- No mixing abstraction layers in one class
- No generic class names: `Service`, `Helper`, `Util` — be specific
- No static mutable state
- No over-engineered generics unless required
