---
paths:
  - "**/*.tsx"
  - "**/*.css"
  - "**/*.scss"
---

# Accessibility and UX Rules

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- All interactive controls must be keyboard operable with visible focus.
- Use semantic HTML first (`button`, `label`, `input`, `nav`, `main`, `table` as appropriate); add ARIA only when semantics are insufficient.
- Every form control needs an accessible name/label and clear validation/error association.
- Do not use color alone to convey protocol/state/error meaning; pair with text/iconography.
- Run-state changes (queued/running/succeeded/failed/canceled) should be perceivable (text/status region where appropriate).
- Timeline and detail panels must remain usable at common desktop/mobile widths; avoid horizontal traps and clipping critical data.
- Provide clear empty/loading/error states with next action where possible.
- Respect reduced-motion preferences for animated timeline/transition effects when animations are added.
