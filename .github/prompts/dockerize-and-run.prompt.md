---
description: Build, run, and smoke-test the API locally (Docker or Maven)
---

Get the Petclinic REST API running locally and verify it works.

1. Inspect `docker-compose.yml`, `pom.xml`, and `readme.md` to understand the supported run options (HSQLDB in-memory, MySQL, PostgreSQL, Docker Compose).
2. Pick the **fastest path to a running API** for someone with no local DB (likely `./mvnw spring-boot:run` with the default HSQLDB profile, or `docker compose up`). Justify the choice in one line.
3. Start the app in the background and wait for it to be ready (poll the actuator/health or Swagger UI endpoint).
4. Smoke-test with `curl`:
   - `GET /petclinic/api/owners` (or whatever the configured base path is)
   - `GET /petclinic/api/vets`
   - one POST that creates an entity, then a GET to confirm it's persisted
5. Report HTTP status codes, response snippets, the Swagger UI URL, and any warnings/errors from the app log.
6. Cleanly stop the app when done.
