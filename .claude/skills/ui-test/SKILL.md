---
name: ui-test
description: Test frontend UI changes with the right scope. Use after implementing or reviewing components, flows, accessibility, or API-driven states.
---

# UI Test Workflow

1. Identify changed behavior and relevant spec ACs.
2. Pick smallest sufficient test scope:
   - unit/component for rendering, validation, state transitions;
   - API-mocked integration for data/error mapping;
   - Playwright E2E for critical user journeys.
3. Use deterministic fixtures (configs, runs, timeline events, metrics).
4. Assert user-visible behavior and accessibility (roles/labels/focus/errors), not implementation details.
5. Run relevant commands (lint/typecheck/tests/e2e subset) and capture results.
6. Report: what was covered, commands run, and manual checks still needed.
