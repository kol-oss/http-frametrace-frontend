---
name: implement-feature
description: Implement a frontend feature in a spec-driven way. Use when asked to add/change UI flows, components, API usage, timeline/export behavior, or frontend data handling.
---

# Implement Frontend Feature

Use this workflow for non-trivial frontend changes.

## Inputs to confirm
- Requested behavior / user-visible outcome.
- Affected area (auth, scenario config, run controls, timeline, metrics, annotations, export/import).
- Relevant spec IDs (FR/AC/NFR/ADR). If unknown, find them first.

## Workflow
1. **Read specs first** (canonical): `../http-frametrace-specs/docs/index.md`, then relevant frontend FRs, `cross-cutting.md`, contracts/schemas/mappings, ADRs.
2. **Spec delta gate**: if request is missing/conflicting/changes behavior, stop coding and draft a spec delta in `http-frametrace-specs`. Do not invent behavior.
3. **Plan**: list components/files/state/API changes, contract impact, and tests. Keep scope minimal.
4. **Implement**: follow `.claude/rules/*` (React/TS, architecture, API contract, UI state, a11y, security, testing).
5. **Verify**: run relevant project checks (lint, typecheck, unit/component tests, Playwright/E2E when applicable). If not runnable, state exactly what was not run.
6. **Report**: summarize change, spec IDs satisfied, contract/mapping impact, tests run, and remaining gaps/manual checks.

## Output checklist
- Spec IDs covered / delta required.
- Files changed.
- UI behavior/state/error handling notes.
- Verification commands and results.
- Open risks or manual checks.
