---
name: timeline-ui
description: Implement or review timeline and workspace visualization behavior. Use for scenario config, run controls, event timeline, details, metrics, and annotations UI.
---

# Timeline UI Workflow

1. Read spec baseline: FR-CFG-001/002, FR-TIM-001/002/003, cross-cutting FRs, timeline/metric schemas and mappings.
2. Confirm UI states: config draft, queued/running/succeeded/failed/canceled, selected event, empty/no-result, error.
3. Implement/verify:
   - config form fields/limits match schema;
   - run controls follow allowed transitions (cancel only while queued);
   - timeline renders canonical events in order with clear selection/step behavior;
   - details/metrics/annotations panels match selected run/event;
   - export/import/clean controls follow spec.
4. Add tests/fixtures for state transitions, timeline selection, and rendering of canonical fields.
5. Report: spec IDs, UX/state behavior, verification evidence.
