---
description: Refactor a fat controller by extracting business logic into the service layer
---

Find a controller in `src/main/java/org/springframework/samples/petclinic/rest/controller/` that contains business logic that should live in the service layer (e.g. validation rules, mapping decisions, multi-repository orchestration, conditional persistence).

Then:
1. Show me the controller and the specific methods you'd refactor, with a short rationale.
2. Propose the refactor: which logic moves to which service (existing or new), which DTO/mapper changes are needed, and how exception handling stays consistent with `ExceptionControllerAdvice`.
3. Wait for confirmation, then apply the refactor without changing public REST behavior or response shapes.
4. Update or add tests so the moved logic is covered at the service layer; keep the controller tests green.
5. Run `./mvnw test` and report results plus a short before/after summary (lines of code in the controller, new service methods).
