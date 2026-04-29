---
description: Quick security audit focused on common Spring Boot REST issues
---

Perform a focused security audit of this Spring Boot REST API.

Check at minimum:
- **AuthN / AuthZ**: how is auth configured (look in `security/` package and `application.properties`)? Are all controller methods protected appropriately? Are there `@PreAuthorize` gaps?
- **Input validation**: are request bodies validated (`@Valid`, bean validation annotations on DTOs)? Any endpoints accepting unbounded input?
- **Mass assignment**: are entities exposed directly or via DTOs?
- **SQL / JPQL injection**: any string-concatenated queries in repositories?
- **Error handling**: does `ExceptionControllerAdvice` leak stack traces or internal types?
- **Dependencies**: scan `pom.xml` for obviously outdated Spring Boot / Jackson / Hibernate versions. (Don't try to upgrade — just flag.)
- **Secrets / config**: anything sensitive committed in `application*.properties`, Dockerfile, or `docker-compose.yml`?
- **CORS / CSRF**: how are these configured for the REST API?

Produce a report with:
- Severity (High / Medium / Low / Info)
- File and line reference
- One-sentence explanation
- Suggested remediation

Do not modify code in this pass.
