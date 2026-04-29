# clidemo — GitHub Copilot CLI Demo

A ready-to-go demo repository for showcasing **GitHub Copilot CLI** against a real, medium-sized REST API.

The code under this repo is a snapshot of [`spring-petclinic/spring-petclinic-rest`](https://github.com/spring-petclinic/spring-petclinic-rest) — a Spring Boot REST API with controllers, services, JPA repositories, DTOs/mappers, OpenAPI/Swagger, security, and a real test suite. See [`UPSTREAM_README.md`](./UPSTREAM_README.md) for the original project documentation, build profiles (HSQLDB / MySQL / PostgreSQL), and Docker instructions.

> Snapshot only — upstream `.git` history is **not** included so the demo starts from a clean baseline commit.

---

## Demo prompt files

The demo uses **reusable prompt files** under [`.github/prompts/`](./.github/prompts/) instead of a static script. Each `*.prompt.md` is a self-contained scenario you can invoke from Copilot CLI.

| Prompt | What it demos |
| --- | --- |
| [`explain-codebase`](./.github/prompts/explain-codebase.prompt.md) | Onboarding tour: package layout, end-to-end request flow, test strategy |
| [`add-endpoint`](./.github/prompts/add-endpoint.prompt.md) | Add a new REST endpoint end-to-end (controller → service → repository + tests) |
| [`write-tests`](./.github/prompts/write-tests.prompt.md) | Identify an under-tested class and add meaningful tests |
| [`review-pr`](./.github/prompts/review-pr.prompt.md) | Senior-style review of current local changes (no edits) |
| [`refactor-controller`](./.github/prompts/refactor-controller.prompt.md) | Move business logic out of a fat controller into the service layer |
| [`security-audit`](./.github/prompts/security-audit.prompt.md) | Focused Spring Boot security audit (authn/z, validation, deps, CORS, secrets) |
| [`dockerize-and-run`](./.github/prompts/dockerize-and-run.prompt.md) | Build, run, and smoke-test the API locally |

### Running a prompt

In an interactive `copilot` session:

```text
/explain-codebase
/add-endpoint
/write-tests
```

Or invoke directly from the shell:

```bash
copilot -p "$(cat .github/prompts/explain-codebase.prompt.md)"
```

---

## Suggested demo flow (5–10 min)

1. **`/explain-codebase`** — let Copilot CLI tour the repo for the audience.
2. **`/dockerize-and-run`** — get the API live; hit Swagger UI.
3. **`/add-endpoint`** — implement a new feature end-to-end with tests passing.
4. **`/review-pr`** — review the diff Copilot just produced.
5. **`/security-audit`** *(optional bonus)* — show breadth beyond feature work.

---

## Resetting the demo

```bash
git reset --hard <baseline-commit>
git clean -fd
```

The baseline commit is the very first commit on `main`.
