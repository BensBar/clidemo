---
description: Improve test coverage for an under-tested class
---

Pick a class under `src/main/java/org/springframework/samples/petclinic/service/` (or a controller under `rest/controller/`) that has the **least direct test coverage** today.

Then:
1. Show me the class you picked and justify why (e.g. branches not covered, exception paths missing, no negative tests).
2. Propose a list of test cases — one line each — covering happy paths, edge cases, validation failures, and security/authorization branches where applicable.
3. Wait for my go-ahead, then implement the tests in the matching package under `src/test/java/...`.
4. Use the testing styles already present in the repo (JUnit 5, `@SpringBootTest` / `@WebMvcTest`, Mockito, AssertJ).
5. Run `./mvnw test` and report pass/fail plus any new coverage observations.
