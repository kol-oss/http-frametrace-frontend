---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
---

# React / TypeScript Rules

- Workflow gate: follow `../http-frametrace-specs/docs/engineering/agentic-workflow.md` (spec delta before behavior/contract changes; verification evidence before done).

- Prefer TypeScript with strict typing; avoid `any`. Use `unknown` + narrowing when type is not known.
- Keep components functional and focused. Separate view components from data/state orchestration where complexity grows.
- Props and public function signatures must be explicitly typed. Exported API/types should be named and stable.
- Do not cause side effects during render. Use hooks (`useEffect`, query/mutation hooks) for effects; keep dependency arrays correct.
- Prefer derived values over duplicated state; avoid storing state that can be computed from props/canonical data.
- Use stable keys from domain IDs (never array index for reorderable/dynamic lists).
- Handle loading, empty, error, and success states explicitly for async UI.
- Keep files small and named by responsibility (`ScenarioForm`, `TimelineView`, `runApi`, `simulationConfig.schema`).
- Avoid premature abstraction; extract shared UI/hooks only after a real repeated pattern appears.
- Keep comments rare and useful; prefer clear names and types.
- Separate logical blocks with a blank line when it improves scanning. Do not put a blank line immediately after { or before }.
- Put a blank line before a comment that introduces a new logical block; do not add a blank line before a comment when it is the first line inside a block.
