---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "**/*.spec.ts"
  - "**/*.spec.tsx"
  - "tests/**"
  - "e2e/**"
  - "playwright.config.*"
---

# Frontend Testing Rules

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- Follow `../http-frametrace-specs/docs/engineering/testing-strategy.md` and relevant frontend FR acceptance criteria.
- Prefer deterministic tests with fixed fixtures for scenario configs, run states, timeline events, and metrics.
- Unit/component tests (Testing Library style): assert visible behavior and accessibility roles/labels, not implementation internals.
- Cover required frontend flows: config validation, run controls/state transitions, timeline stepping/selection, import/export/clean behavior (ENG-TEST-07).
- Mock API at boundary; assert request payloads map to canonical contract fields and error states render correctly (400/401/404/409).
- E2E (Playwright) for critical smoke flows when stack exists: sign-in mock/sandbox path, configure -> submit -> result -> export/import.
- Avoid flaky waits; use explicit expectations, test IDs only when semantic queries are insufficient.
- Run relevant checks before finishing (lint/typecheck/tests/e2e subset as applicable) and report what was not run.
