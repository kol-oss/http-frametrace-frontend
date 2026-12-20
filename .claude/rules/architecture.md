# Frontend Architecture Rules

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- Follow specs/ADRs as canonical product/architecture decisions; frontend implements the UI contract, not new behavior.
- Prefer a feature-oriented structure as code grows (adapt to actual repo):
  - `src/app/` — app bootstrap, routing, providers.
  - `src/features/<feature>/` — feature UI, hooks, model mapping (e.g. `auth`, `scenario-config`, `run-control`, `timeline`, `export-import`).
  - `src/shared/api/` — typed API client/fetch wrappers.
  - `src/shared/ui/` — reusable presentational components.
  - `src/shared/lib/` — utilities (time/format/id/guards) with no feature coupling.
  - `src/shared/types/` — contract-aligned types.
- Dependency direction: `shared` <- `features` <- `app`. Avoid cross-feature imports except through a clearly shared module.
- Keep contract/DTO types aligned with canonical schemas/OpenAPI; map to view models at the boundary when needed.
- Keep server-state fetching/caching separate from local UI state (form drafts, selected event, panel visibility).
- Model run lifecycle as explicit states matching specs (`queued/running/succeeded/failed/canceled` as defined); do not encode conflicting transitions in UI.
- Do not add global state libraries/providers without a concrete need.
