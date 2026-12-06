# Spec Alignment (Frontend)

- Canonical specs live in `../http-frametrace-specs/`. Treat specs as authoritative; frontend code is an implementation.
- Before non-trivial work, identify relevant spec IDs (FR/AC/NFR/ADR) and the owning doc in `../http-frametrace-specs/docs/index.md`.
- For UI flow/API/data/export-import changes, check: frontend FRs, `functional-requirements/cross-cutting.md`, `contracts/openapi.yaml`, relevant JSON schemas, data mappings, and ADRs.
- If a required fact is missing, ambiguous, or conflicts with code, do not invent behavior. Report the gap and propose a spec delta in `http-frametrace-specs`.
- Do not copy normative spec text into code comments or UI copy unless the spec requires specific text; reference stable IDs/paths.
- Keep implementation traceable: commit/PR/summary should mention affected spec IDs when applicable.
