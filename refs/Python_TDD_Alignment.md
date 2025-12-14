# Python TDD Alignment (Kent Beck Style)

## Cycle
- Red → Green → Refactor
- One failing test at a time.
- Minimal implementation to pass.
- Refactor only when green.

## Test Design
- Descriptive names: `should_create_user_when_email_is_valid`
- Arrange → Act → Assert
- One behavior per test.

## Structural vs Behavioral
- Structural changes (rename, extract, move) first.
- Behavioral changes second.
- Never mix in the same commit.

## Commits
- Small, frequent, single-purpose.
- Tests must pass.
- Message must state: structural or behavioral.

## Python-Specific Notes
- Prefer pytest fixtures over setup methods.
- Avoid heavy mocking; prefer fakes.
- Use property-based tests only where they add value.
