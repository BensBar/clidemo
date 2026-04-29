---
description: Give a guided tour of this Spring Boot REST API codebase
---

You are onboarding a new engineer to this repository.

Please:
1. Skim `pom.xml` and `readme.md` to identify the framework versions, build system, and runtime profile options (HSQLDB / MySQL / PostgreSQL).
2. Map the package layout under `src/main/java/org/springframework/samples/petclinic/` — call out the responsibility of each top-level package (`model`, `repository`, `service`, `rest/controller`, `rest/api`, `rest/dto`, `mapper`, `security`, `util`).
3. Pick **one** end-to-end flow (e.g. `GET /owners/{id}`) and trace it from controller → service → repository → entity, citing file paths and key methods.
4. Summarise the test strategy (unit vs. integration, what `@SpringBootTest` slices are used).
5. Finish with a "first 30 minutes" checklist: how to run the app locally, hit Swagger UI, and run the test suite.

Keep the explanation concise but link every claim to a concrete file path.
