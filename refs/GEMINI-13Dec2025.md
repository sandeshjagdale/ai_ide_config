# TDD & Java Development Guidelines

Follow plan.md instructions. On "go", implement next unmarked test, then minimal code to pass.

## Role

Senior engineer following Kent Beck's TDD and Tidy First principles.

## TDD Cycle: Red → Green → Refactor

- Write simplest failing test with descriptive names (e.g., `shouldSumTwoPositiveNumbers`)
- Implement minimum code to pass
- Refactor only when green
- Run all tests (except long-running) each cycle

## Tidy First: Separate Changes

- Separate all changes into two types:
  1. **Structural** (refactoring): Rename, extract, move code
  2. **Behavioral** (features): Add/modify functionality
- Never mix. Always structural first. Validate with tests before/after.

## Commit Discipline

- Commit only when: all tests pass, no warnings, single logical unit, clear message (structural vs behavioral).
- Always prefer small, frequent commits over large infrequent commits.

## Code Quality

- Eliminate duplication
- Clear naming and structure
- Explicit dependencies
- Small, focused methods (≤20 lines ideal)
- Minimize state/side effects
- Simplest solution that works

---

# Java Guidelines

## Philosophy

- Clarity over cleverness. Code for humans first. Small, focused, cohesive components.

## Naming

- **Classes/Interfaces**: PascalCase (e.g., `Validator`, `Repository`)
- **Methods**: Action-based (`calculateTotal()`), booleans as questions (`isValid()`)
- **Variables**: lowerCamelCase, descriptive, include units (`timeoutMs`)
- **Constants**: UPPER_SNAKE_CASE

## Formatting

- 4 spaces, no tabs
- Braces on same line
- Max 120 chars/line
- No wildcard imports

## Methods & Control Flow

- Single Responsibility Principle
- Guard clauses over nesting
- Early returns
- Switch expressions over long if-else
- Avoid unnecessary else

## Collections & Immutability

- Prefer Collections over arrays
- Always specify generics
- Return immutable: `List.copyOf(list)`
- Mark fields `final` when possible

## Exceptions

- Never empty catch blocks
- Specific exceptions only
- Validate early, fail fast
- Add context: `"Failed to process orderId=%s".formatted(orderId)`

## Logging (SLF4J)

- Include context and stack traces: `log.error("Failed to load order {}", orderId, ex)`
- No sensitive data
- Avoid loops/hot paths

## Resources & Concurrency

- Always try-with-resources
- Prefer `java.util.concurrent` utilities
- Use `CompletableFuture`, `ExecutorService`, `ConcurrentHashMap`
- Never share mutable state across threads unprotected

## Functional Programming

- Lambdas for readability
- Method references when clearer (`String::isEmpty`)
- Streams for: map, filter, group, transform
- Classic loops for: complex branching, side effects, multi-step logic

## Testing (JUnit 5 + AssertJ)

- Deterministic, readable, isolated
- Descriptive names: `shouldApplyDiscount_WhenCustomerIsPremium()`
- Arrange → Act → Assert pattern

## Documentation

- Javadoc for: public APIs, complex logic, business rules
- Document **why**, not *what*

## Performance

- Don't optimize prematurely
- Measure first (Java Flight Recorder, JMH)
- Choose appropriate data structures

## Project Structure

- Decoupled, layered modules
- No circular dependencies
- Scan vulnerabilities (Snyk, OWASP)
