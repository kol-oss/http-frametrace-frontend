# http-frametrace-frontend — Agent Instructions

Frontend (React SPA) for `http-frametrace`. Tool-agnostic entry point.

## Source of truth

- Canonical specs: `../http-frametrace-specs/` (`docs/index.md`).
- Canonical workflow: `../http-frametrace-specs/docs/engineering/agentic-workflow.md`.
- Invariants: `../http-frametrace-specs/docs/engineering/invariants.md`.
- This repo implements specs; it does not redefine product requirements/contracts.

## Before non-trivial work

1. Read the Task Brief / Runtime Handoff (if provided) and relevant spec IDs (FR/AC/NFR/ADR), cross-cutting rules, contracts/schemas, data mappings.
2. Run spec-delta gate: if request is missing/conflicting/spec-changing, create/update spec delta in `http-frametrace-specs` first. Do not invent behavior.
3. Make a small implementation plan (components/files/state/API changes, IDs, checks, risks).

## Working rules

- Keep changes small and traceable to spec IDs.
- Follow repo rules in `.claude/rules/` (or equivalent): React/TS, architecture, API contract, UI state, a11y, security, testing.
- No secrets in code/logs/.env commits.
- Do not copy normative spec text into this repo; reference IDs/paths.
- If code and specs conflict, report it and propose resolution (spec update / implementation fix / split).

## Verification (DoD)

- Project lint/typecheck pass.
- Relevant unit/component tests pass; e2e/Playwright for critical flows when applicable.
- Contract/schema/mapping impact checked when applicable.
- Report: spec IDs covered, files changed, checks run, gaps/risks/manual checks.

## Tool adapters

- Claude: `CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, `.claude/agents/`.
- Other agents: follow this file and the canonical specs workflow directly.
