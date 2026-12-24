# Verification Layers — reasoning and worked examples

This is background for *why* the layers in SKILL.md are the right decomposition, plus worked examples across different project kinds. Read this when you want to double check a judgment call (is this layer applicable? how much weight should acceptance-against-spec get for this kind of project?) — not required reading on every run once you're familiar with it.

## Why layers, not tools

A fixed tool checklist ("run eslint, run jest, run cargo test") fails the moment a project doesn't match the list — a Rust project has no eslint, a docs-only repo has no unit tests, an infra repo verifies with `terraform plan`, not a test runner at all. Layers describe *what question is being answered* ("does this build," "does this do what was asked"), and that question is the same across every stack even when the tool that answers it is completely different. That's what makes the plan portable.

## Layer-by-layer notes

**Static / correctness-without-running.** Cheapest signal, run first. Includes type checking (mypy, tsc, the Rust/Go compiler's own checks), linting, formatting, and dependency/CVE audit (`npm audit`, `pip-audit`, `cargo audit`). For infra-as-code, this is `terraform validate` / `tflint`. For docs, this can be a link checker or a markdown linter.

**Build / compile.** For compiled languages this is non-negotiable and comes before tests. For interpreted languages this might just be "does it import/run without error" or "does the package install in a clean virtualenv/container." For a web frontend, this includes the production build step, not just dev server startup.

**Unit.** Isolated logic. Skip inventing unit tests for glue code with no logic; don't skip them for anything with branching or edge cases.

**Integration.** Where components meet: DB access layer, API client boundaries, filesystem interaction, message queues. Often needs a test double or an ephemeral environment (docker-compose, testcontainers, an in-memory DB). If the project has no integration test setup and the change touches a boundary, that's a gap worth flagging even if you can't build the harness yourself in one pass.

**End-to-end / behavioral.** Exercise the system the way a real caller would — CLI invocation with real args, an HTTP request against a running instance, a UI interaction. Often the layer most tempting to skip because it's slow; don't skip it for anything user-facing.

**Security.** Dependency CVEs (covered partly by static), secrets accidentally committed, obvious injection/auth/access-control issues introduced by the change, IaC misconfiguration (open security groups, public buckets) for infra projects. Weight this higher for anything touching auth, payments, user data, or infra.

**Performance / regression.** Only pull this in when the task is perf-sensitive (a hot path, a query, a rendering loop) or a benchmark suite already exists. Don't manufacture benchmarks for a project that never had them unless asked.

**Acceptance against spec.** The layer that catches "all green, still wrong." Concretely: re-read the original task/ticket/spec, enumerate its stated requirements as a checklist, and check the diff/implementation against each one individually. This catches scope gaps (half the ask implemented), misreadings, and silently-dropped edge cases that a generic test suite was never written to catch because nobody specified them as tests. This layer has no tooling resolution — it's always "re-read and compare," performed by the agent itself, not delegated to a tool.

**Docs / changelog consistency.** Did the change make a README example wrong, a docstring describe old behavior, or a changelog need an entry. Low cost, frequently skipped, cheap to check.

## Worked examples

**Rust CLI tool, bug fix in argument parsing.**
Static: `cargo clippy`. Build: `cargo build`. Unit: `cargo test`. Integration: none distinct from unit here. E2E: invoke the built binary with the previously-broken args and a few adjacent cases. Security: `cargo audit` if Cargo.lock changed. Performance: skip, not perf-sensitive. Acceptance: re-check the bug report's repro steps no longer repro. Docs: update CHANGELOG if the project keeps one.

**Django service, new API endpoint touching auth.**
Static: ruff/mypy. Build: none distinct (interpreted) but confirm `pip install -e .` succeeds clean. Unit: new view logic. Integration: DB migrations apply, endpoint hits a real (test) DB. E2E: hit the endpoint over HTTP with valid/invalid auth. Security: weight high — check the auth check can't be bypassed, no new unescaped query. Performance: skip unless it's a hot endpoint. Acceptance: re-read the ticket's acceptance criteria line by line. Docs: update API docs/OpenAPI schema if present.

**Terraform module.**
Static: `terraform fmt -check`, `tflint`. Build: `terraform validate`, `terraform plan` against a scratch workspace. Unit/Integration: `terratest` if the repo has it, otherwise flag as a gap. E2E: skip unless there's a provisioning pipeline to exercise. Security: check for public exposure, overly broad IAM, `tfsec`/`checkov` if available. Acceptance: re-check the plan's resource changes match what was asked for, nothing extra being destroyed/created.

**Docs-only PR (README rewrite).**
Static: markdown lint, link checker. Build: if docs are built via a static site generator, run the build. Unit/Integration/E2E/Performance: not applicable, say so rather than padding the table. Security: skip. Acceptance: re-read against whatever prompted the doc change (a confusing section reported, a new feature needing docs) and confirm it's actually addressed. Docs: this whole PR is the docs layer.

**Data/ML pipeline.**
Static: lint/type-check. Build: environment reproduces (`conda env create`/`pip install -r`). Unit: transform functions. Integration: pipeline runs end-to-end on a small fixture dataset, output schema matches expectation. E2E: full run on a representative sample with sanity-checked outputs (not just "didn't crash"). Performance: relevant if runtime/memory regressed. Acceptance: re-check the original data/metric question is actually answered, not just that code ran. Docs: update any data dictionary or model card.
