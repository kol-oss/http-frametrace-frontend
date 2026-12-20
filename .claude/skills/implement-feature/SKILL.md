---
name: implement-feature
description: Implement a frontend feature in a spec-driven way. Use for non-trivial UI/API/data/export behavior changes.
---

# Implement Frontend Feature

Follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md`.

## Inputs
- Task Brief / Runtime Handoff (preferred) or request.
- Affected area and spec IDs (FR/AC/NFR/ADR). If unknown, locate first.

## Workflow
1. **Spec gate:** read relevant specs (`../http-frametrace-specs/docs/index.md`, FR/cross-cutting/contract/schema/mapping/ADR). If gap/conflict/spec-changing, stop and produce spec delta in `http-frametrace-specs`.
2. **Plan:** smallest slice, components/files/state/API changes, contract impact, tests/checks, risks.
3. **Implement:** follow `.claude/rules/*`; keep boundaries clean; reference IDs.
4. **Verify:** run project lint/typecheck/unit/component tests; Playwright/e2e for critical flows when applicable. State what was not run.
5. **Report:** spec IDs covered, files changed, commands/results, contract/mapping impact, gaps/risks/manual checks.
