---
description: Add a new REST endpoint end-to-end (controller, service, tests)
---

Add a new REST endpoint that returns the **count of pets per owner**.

Requirements:
- Route: `GET /api/owners/{ownerId}/pets/count`
- Response: JSON `{ "ownerId": <id>, "petCount": <n> }`
- Must follow the existing layering: REST controller → service → repository.
- Reuse the OpenAPI / springdoc patterns already in the project — update the OpenAPI spec / DTOs the same way other endpoints do (look in `src/main/resources/openapi.yml` or generated sources).
- Honor the existing security configuration (same role required as other owner endpoints).
- Add at least:
  - one unit test for the service method
  - one MockMvc / `@WebMvcTest` style test for the controller (happy path + 404 when owner missing)

Before coding, briefly outline the files you will create or modify and wait for me to confirm. Then implement, run `./mvnw test`, and report results.
