# http-frametrace-frontend

Claude adapter. Canonical instructions: `AGENTS.md`.

## Read first

- `AGENTS.md`
- `../http-frametrace-specs/docs/index.md`
- `../http-frametrace-specs/docs/engineering/agentic-workflow.md`

## Repo-local Claude config

- `.claude/rules/` — frontend engineering rules (complement canonical specs).
- `.claude/skills/` — workflows (`implement-feature`, `spec-delta`, `api-integration`, `timeline-ui`, `import-export-flow`, `ui-test`).
- `.claude/agents/` — read-only reviewers.
- `.mcp.json` — Serena MCP + Playwright MCP (when available).

## Working rule

Before non-trivial changes: get Task Brief/Runtime Handoff if available, identify spec IDs, run spec-delta gate, plan smallest slice, implement, verify, report evidence.
