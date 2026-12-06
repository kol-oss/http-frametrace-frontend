---
name: api-integration
description: Add or update a frontend API integration against canonical OpenAPI/schemas. Use for client calls, request/response types, and error handling.
---

# API Integration Workflow

1. Read canonical contract: `../http-frametrace-specs/docs/contracts/openapi.yaml`, relevant schemas, data mappings, and FR/AC.
2. Confirm endpoint behavior: auth, request/response shape, statuses, idempotency/conflict cases.
3. Implement typed client call and boundary mapping (DTO -> view model only when needed).
4. Handle canonical errors/states explicitly (400/401/404/409/loading/empty).
5. Add/update tests for payload mapping and UI error/state rendering.
6. Report: spec IDs, contract/mapping impact, and any spec delta needed.
