# UI State and Data Rules

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- Keep UI state explicit: loading, empty, success, error, and disabled states must be intentional and visible.
- Run controls must reflect canonical run lifecycle (queued/running/succeeded/failed/canceled). Do not allow actions disallowed by spec (e.g. cancel only while queued).
- Use a single source of truth for server data (API response/cache). Do not duplicate it in multiple local states that can drift.
- Form state may be local/draft state, but submitted config must map 1:1 to canonical schema fields.
- Timeline rendering must use canonical timeline events/metrics; selection, step, and details panels must stay consistent for the same selected event.
- Import/export/clean behavior must follow spec: import restores config and loads bundled result only when present; clean clears loaded result but preserves config as specified.
- Show actionable, non-sensitive errors. Never show raw backend internals, stack traces, or secrets.
- Avoid timing hacks for async flows; use request state, polling with cleanup, or explicit event streams as specified/implemented.
