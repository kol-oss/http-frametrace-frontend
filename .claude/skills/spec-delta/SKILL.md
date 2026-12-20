---
name: spec-delta
description: Check whether a frontend change needs a spec update before implementation. Use before non-trivial UI/API/data/export behavior changes.
---

# Spec Delta Check

Follow canonical workflow Stage 1: `../http-frametrace-specs/docs/engineering/agentic-workflow.md`.

1. Identify requested change and affected frontend area.
2. Locate canonical specs in `../http-frametrace-specs/docs/` (FR/AC, cross-cutting, OpenAPI/schema, data mapping, ADR, NFR).
3. Classify: **Spec-aligned** / **Spec gap or conflict** / **Spec-changing**.
4. For gap/conflict/spec-changing: list exact spec files/IDs to add/update and traceability updates. Do not implement guessed behavior.
5. If spec changes are needed, draft Spec Change Proposal / Task Brief in `http-frametrace-specs` using templates.

Output: classification, impacted spec IDs/files, required delta summary, `Safe to implement now?` (yes/no).
