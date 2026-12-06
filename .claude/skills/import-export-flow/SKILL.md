---
name: import-export-flow
description: Implement or review config import/export and clean-result behavior. Use for JSON bundle handling and client-side state restoration.
---

# Import / Export / Clean Workflow

1. Read spec baseline: FR-CFG-002 (export/import/clean), cross-cutting rules, export bundle schema and mappings.
2. Confirm rules:
   - export config-only when no result exists;
   - export full bundle (config + run metadata + timeline + metrics) when result exists;
   - import restores config and loads timeline/metrics client-side when present;
   - clean clears loaded result but preserves config as specified.
3. Treat imported JSON as untrusted: validate shape/schema before applying.
4. Implement UI state transitions and user feedback for invalid files/partial data safely.
5. Test round-trip (export -> import), invalid input, and clean behavior.
6. Report: spec IDs, file/field handling, tests.
