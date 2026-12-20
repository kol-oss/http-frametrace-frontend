# Frontend Security and Privacy Rules

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- Follow specs: `../http-frametrace-specs/docs/engineering/security-and-privacy.md` and relevant auth/capture/export FRs.
- Auth uses OIDC/session flow defined by specs; do not implement local password auth.
- Never store access/refresh/session tokens in localStorage/sessionStorage or logs. Prefer HttpOnly cookie session managed by backend.
- Do not render raw capture data or unsanitized payloads. UI displays canonical sanitized timeline/metrics/config fields only.
- Do not log secrets, tokens, cookies, or sensitive headers in console/telemetry.
- Treat imported JSON as untrusted: validate against canonical schema/shape before applying; reject/flag invalid data safely.
- Avoid dangerous HTML injection (`dangerouslySetInnerHTML`) unless strictly necessary and sanitized; prefer plain text rendering.
- Export/download files must contain only canonical allowed data; filenames/user content must be handled safely.
- Show stable user-facing errors; never expose internal stack traces or backend internals.
