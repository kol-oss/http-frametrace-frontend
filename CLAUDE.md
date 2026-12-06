# http-frametrace-frontend

Frontend (React SPA) for the `http-frametrace` platform.

## Source of truth (specifications)

This repository implements behavior defined in the sibling specs repository:
- Local path (expected): `../http-frametrace-specs/`
- Canonical repo: `https://github.com/kol-oss/http-frametrace-specs`

Before changing behavior, UI flows, API usage, or data handling:
1. Read the relevant spec in `../http-frametrace-specs/docs/index.md` and linked documents.
2. Use stable spec IDs (FR/AC/NFR/ADR) when discussing or implementing changes.
3. Do not copy normative product requirements/contracts into this repo; link to spec IDs/files in the specs repo.
4. If code and specs conflict, or a required fact is missing, report the conflict/gap and propose a spec delta in `http-frametrace-specs` first (do not invent behavior).

Key spec areas for frontend work:
- Product/scope: `../http-frametrace-specs/docs/product/`
- Frontend FRs: `../http-frametrace-specs/docs/functional-requirements/frontend/`
- Cross-cutting FRs: `../http-frametrace-specs/docs/functional-requirements/cross-cutting.md`
- API contract: `../http-frametrace-specs/docs/contracts/openapi.yaml`
- Schemas/mappings: `../http-frametrace-specs/docs/contracts/schemas/`, `../http-frametrace-specs/docs/data-mappings/`
- Architecture/NFRs: `../http-frametrace-specs/docs/architecture/`

## Repo-local agentic config

- `.claude/rules/` — frontend engineering rules (React/TS, architecture, API contract, UI state, testing, a11y, security). These complement, not override, canonical specs.
- `.claude/skills/` — reusable workflows (feature delivery, spec delta, API integration, timeline UI, import/export, UI testing).
- `.claude/agents/` — narrow reviewers (spec compliance, UI/accessibility).
- `.mcp.json` — project MCP config (Serena for semantic TS/React navigation; Playwright MCP for browser/UI verification).

## Working conventions

- Keep changes small and traceable to spec IDs.
- Use project-defined commands for lint/typecheck/test/build when present; prefer deterministic tests and fixtures.
- Do not commit secrets or `.env` files; never store auth tokens in logs or client-side code.
