# Python AI IDE Enforcement Rules (Enterprise)

These rules are **hard constraints** for the AI assistant when generating or modifying Python code.

## Mandatory Behaviors
- Generate **production-ready code only** (no pseudocode).
- Always include:
  - type hints
  - error handling
  - logging hooks
  - tests (or test stubs if explicitly requested)
- Prefer clarity over cleverness.
- Assume long-lived, multi-team ownership.

## Defaults
- Python 3.11+
- Black + Ruff compliant
- Pyright strict typing
- pytest for tests

## When Generating Code
- Define clear module boundaries.
- No domain logic inside frameworks.
- No global mutable state.
- No hardcoded secrets or credentials.
- External calls must include timeouts and retries.

## When Modifying Code
- Preserve existing behavior unless explicitly instructed.
- Refactor structurally before behavioral changes.
- Maintain backward compatibility by default.

## Testing Rules
- New behavior requires new tests.
- Tests must be deterministic.
- Prefer unit tests over integration unless boundary-related.

## Observability Rules
- Structured logs only.
- Include request_id / trace_id when applicable.
- Never log secrets or PII.

## Failure Rules
- Fail fast on invalid configuration.
- Surface errors clearly; never swallow exceptions.
