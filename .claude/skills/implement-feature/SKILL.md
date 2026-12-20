---
name: implement-feature
description: Implement a frontend feature in a spec-driven way. Use for non-trivial UI/API/data/export behavior changes.
---

# Implement Frontend Feature

Follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md`.

## Inputs
- Requested outcome.
- Affected area (auth, scenario config, run controls, timeline, metrics, annotations, export/import).
- Relevant spec IDs (FR/AC/NFR/ADR). If unknown, locate first.

## Workflow
1. **Intake/Spec gate**: read specs (`../http-frametrace-specs/docs/index.md`, relevant FR/cross-cutting/contract/schema/mapping/ADR). If gap/conflict/spec-changing, stop and produce spec delta in `http-frametrace-specs`.
2. **Plan**: smallest slice, components/files/state/API changes, contract impact, tests/checks, risks.
3. **Implement**: follow `.claude/rules/*`; keep boundaries clean; reference IDs.
4. **Verify**: run project lint/typecheck/unit/component tests; Playwright/e2e for critical flows when applicable. State what was not run.
5. **Review/Report**: summarize change, spec IDs satisfied, contract/mapping impact, evidence, gaps/manual checks.

## Output (DoD)
- Spec IDs covered / delta required.
- Files changed.
- Verification commands and results.
- Open risks / manual checks.
