# http-frametrace-frontend

Frontend (React SPA) for `http-frametrace`.

Use `AGENTS.md` as the canonical tool-agnostic instruction set. This file is a Claude adapter.

## Source of truth

- Specs: `../http-frametrace-specs/docs/index.md`
- Workflow/DoD: `../http-frametrace-specs/docs/engineering/agentic-workflow.md`

Before changing UI flows/API usage/data handling: read relevant spec IDs, run spec-delta gate, then implement.

## Repo-local Claude config

- `.claude/rules/` — frontend engineering rules (complement canonical specs).
- `.claude/skills/` — workflows (`implement-feature`, `spec-delta`, `api-integration`, `timeline-ui`, `import-export-flow`, `ui-test`).
- `.claude/agents/` — read-only reviewers.
- `.mcp.json` — Serena MCP + Playwright MCP (when available).

## Working conventions

- Keep changes small and traceable to spec IDs.
- Use project-defined lint/typecheck/test/build commands when present.
- Do not commit secrets or `.env` files.
