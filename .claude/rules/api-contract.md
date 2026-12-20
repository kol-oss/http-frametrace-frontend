---
paths:
  - "src/**/api/**"
  - "src/**/client/**"
  - "src/**/types/**"
  - "src/**/*api*.ts"
  - "src/**/*client*.ts"
---

# API Contract Rules (Frontend)

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- Treat `../http-frametrace-specs/docs/contracts/openapi.yaml` and `../http-frametrace-specs/docs/contracts/schemas/*.schema.json` as canonical.
- API client types must follow canonical field names/shapes (`snake_case`, ISO-8601 UTC timestamps, canonical error shape).
- Handle responses by contract, not by ad-hoc assumptions: validation 400, unauthenticated 401, ownership/hidden 404 or policy-defined 403, state conflict 409.
- Submit/run actions must support idempotency behavior as specified (`idempotency_key` where required) and handle duplicate/conflict responses safely.
- Do not expose or depend on raw capture/internal infra fields; UI consumes sanitized canonical timeline/metrics/config data only.
- Map contract errors to user-visible states/messages without leaking internal details. Keep error-code handling explicit.
- When a needed API field/behavior is missing or conflicting, propose a spec delta in `http-frametrace-specs` before adding frontend workarounds.
