# http-frametrace-frontend — Agent Instructions

Frontend (React SPA) for `http-frametrace`. This file is the tool-agnostic agent entry point.

## Source of truth

- Canonical specs: `../http-frametrace-specs/` (see `../http-frametrace-specs/docs/index.md`).
- Canonical workflow: `../http-frametrace-specs/docs/engineering/agentic-workflow.md`.
- This repo implements specs; it does not redefine product requirements/contracts.

## Before non-trivial work

1. Read relevant spec IDs/docs (FR/AC/NFR/ADR), `functional-requirements/cross-cutting.md`, contracts/schemas, data mappings.
2. Run a spec-delta gate: if request is missing/conflicting/spec-changing, propose spec delta in `http-frametrace-specs` first. Do not invent behavior.
3. Plan smallest viable slice with components/files/state/API changes, IDs, and verification.

## Working rules

- Keep changes small and traceable to spec IDs.
- Follow repo rules in `.claude/rules/` (or equivalent): React/TS, architecture, API contract, UI state, a11y, security, testing.
- No secrets in code/logs/.env commits.
- Do not copy normative spec text into this repo; reference IDs/paths.
- If code and specs conflict, report it and propose resolution (spec update / implementation fix / split).

## Verification (DoD)

- Lint/typecheck pass (project-defined commands).
- Relevant unit/component tests pass; e2e/Playwright for critical flows when applicable.
- Contract/schema/mapping impact checked when applicable.
- Report: spec IDs covered, files changed, checks run, gaps/manual checks.

## Tool adapters

- Claude: `CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, `.claude/agents/`.
- Other agents: follow this file and the canonical specs workflow directly.
