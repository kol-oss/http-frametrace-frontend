# Spec Alignment (Frontend)

- Canonical specs: `../http-frametrace-specs/`. Workflow/DoD: `../http-frametrace-specs/docs/engineering/agentic-workflow.md`.
- Before non-trivial work, identify relevant spec IDs (FR/AC/NFR/ADR) from `../http-frametrace-specs/docs/index.md`.
- For UI flow/API/data/export-import changes, check: frontend FRs, `functional-requirements/cross-cutting.md`, `contracts/openapi.yaml`, relevant schema, relevant data-mapping, and ADRs.
- If fact is missing/ambiguous/conflicting: do not invent behavior; report gap and propose spec delta in `http-frametrace-specs`.
- Reference stable IDs/paths; do not copy normative spec text into code/comments/UI copy unless the spec requires specific text.
- Include affected spec IDs in commit/PR/summary when applicable.
