---
name: verification-planner
description: Builds a concrete, project-specific verification plan before a coding task is marked done — detects the project's stack and shape, then maps it to the right verification layers (static checks, build, unit, integration, security, performance, acceptance-against-spec, docs) and resolves each layer to whatever tools, skills, subagents, or MCP servers actually exist in this environment. Use this any time you are about to say a task is complete, the user asks to "verify", "test", "validate", "QA", "check my work", or "make sure this is right", before writing a final test suite from scratch, or when asked to set up CI/verification for a repo. Works for any language, framework, or project type (library, service, app, infra, data pipeline, docs-only change) — it never assumes a fixed toolchain, it discovers one.
---

# Verification Planner

A procedure for producing a verification plan, not a fixed checklist. The plan must be built fresh for each project, because the right way to verify a Django service, a Rust CLI, a Terraform module, and a 200-line prompt-engineering script are all different — but the *process* for arriving at the right plan is the same every time.

Never skip straight to "run the tests" or "run lint." Those are resolutions of layers, not the plan itself. Do the four steps below in order.

## When to run this

Run it proactively, not just when asked:
- Before telling the user a coding task is finished
- Before writing your own test suite for something (check what verification already exists or should exist first)
- When asked to "verify", "validate", "QA", "review", "check", or "make sure it works"
- When asked to set up or improve CI, pre-commit hooks, or a test strategy
- When picking up a repo you haven't worked in yet, as part of orienting

If the task is trivial (a one-line doc typo fix, a config value change with no logic), you can skip to a lightweight plan — don't manufacture an 8-step ceremony for nothing. Judgment call, but default to running the full procedure rather than skipping it.

## Step 1 — Detect the project

Gather signal before assuming anything. Don't guess the stack from the task description alone — look.

- List manifest/build files at the repo root and in subpackages: `package.json`, `pyproject.toml`/`setup.py`, `Cargo.toml`, `go.mod`, `pom.xml`/`build.gradle`, `Gemfile`, `composer.json`, `*.csproj`, `CMakeLists.txt`, `Makefile`, `Dockerfile`, `*.tf`, etc. Presence of several means a polyglot or monorepo.
- Look for existing verification artifacts: test directories (`test/`, `tests/`, `spec/`, `__tests__`), CI config (`.github/workflows/`, `.gitlab-ci.yml`, `circle.yml`), lint/format configs (`.eslintrc`, `ruff.toml`, `.rubocop.yml`), pre-commit config.
- Determine the project's *kind*: library/package, long-running service, CLI tool, web app (frontend/backend/full-stack), data/ML pipeline, infrastructure-as-code, documentation site, or a one-off script. This changes what "correct" even means more than language does.
- Note what changed (if this is mid-task): which files, which layers of the system they touch, whether the change is additive, a refactor, or a bug fix — this affects which layers matter most.
- Check for a spec: the original task description, a linked ticket, a design doc, README claims, or docstrings/comments that state intent. This is required input for Step 3's acceptance layer — go find it if it's not already in context.

Read `references/verification-layers.md` for the taxonomy if you want the full reasoning behind each layer below; it's not required reading every time once you know it.

## Step 2 — Map to verification layers

Every project has some subset of these. Don't force a layer that genuinely doesn't apply (a docs-only PR has no "unit tests" layer), but don't silently drop one that does apply just because tooling for it isn't obviously installed — an absent tool is a gap to flag, not a reason to skip the layer.

1. **Static / correctness-without-running** — types, lint, formatting, compiler warnings, dead code, dependency audit for known-bad versions.
2. **Build / compile** — does it build, install, or package cleanly from a clean state.
3. **Unit** — isolated logic correctness.
4. **Integration** — components working together (DB, API boundary, filesystem, external services, often via test doubles or ephemeral envs).
5. **End-to-end / behavioral** — the system as a user or caller would exercise it.
6. **Security** — dependency CVEs, secrets scanning, obvious injection/auth issues, IaC misconfig if relevant.
7. **Performance / regression** — only when the task touches something perf-sensitive, or a benchmark already exists.
8. **Acceptance against spec** — re-read the original ask/spec/ticket and check the implementation against it line by line. This is the layer generic test suites miss and it is **never optional**: automated tests can all pass while the thing still doesn't do what was asked.
9. **Docs / changelog consistency** — do docs, README, type stubs, or changelogs now contradict the code.

## Step 3 — Resolve each applicable layer to what's actually available

This is the step that makes the plan universal instead of generic. For each layer from Step 2, figure out, in this order:

1. **Project-native tooling** — a test/lint/build command the project itself already defines (`package.json` scripts, `Makefile` targets, `tox.ini`, existing CI job). Prefer this over inventing a new tool; it's what the project's own maintainers trust.
2. **Skills available in this session** — check what's listed as available to you right now (don't assume; look). A language-specific skill, a security-review skill, a docs skill, etc. may already cover a layer better than you reasoning from scratch.
3. **Subagents/connectors available** — if the environment supports spawning subagents or has MCP servers connected (a sandboxed test runner, a security scanner, a CI system, an issue tracker to cross-check against), note which layer each would serve. Don't invoke one speculatively — name it in the plan as the resolution for that layer.
4. **Direct tool invocation** — standard, widely-known commands for the detected stack (`pytest`, `go test ./...`, `cargo test`, `npm test`, `terraform validate`, etc.) when nothing project-native or session-provided covers it.
5. **No coverage exists** — say so explicitly in the plan as a gap, with a concrete suggestion (e.g., "no test directory exists; recommend adding at least one integration test around X before merging") rather than quietly working around the absence.

Do not hardcode a fixed tool list for "universal" coverage — that's the opposite of universal. The procedure is fixed; the resolution is re-derived from what's actually installed/connected/present every single time.

## Step 4 — Assemble and output the plan

Output a plan, don't just run things silently. Format:

```
## Verification Plan: <project/task name>

| # | Layer | Resolution (tool/skill/agent/MCP) | Pass criteria | Status |
|---|-------|-----------------------------------|----------------|--------|
| 1 | Static | `ruff check .` (project-native) | zero errors | |
| 2 | Build | `cargo build --release` | exits 0 | |
| 3 | Unit | `pytest tests/` | all pass, no skips added silently | |
| 4 | Acceptance | Re-read ticket #123; diff against implementation | every stated requirement addressed | |
| ... | ... | ... | ... | ... |
| N | Gaps | — | — | e.g. "No integration tests exist for the payment webhook path; recommend adding one" |
```

Order matters: cheap/fast layers first (static, build) so failures surface before expensive ones (e2e, performance) run. Acceptance-against-spec should run regardless of order convenience — don't let it get crowded out.

After presenting the plan (or while executing it, if the user wants it run rather than just planned), actually execute each row and fill in Status with pass/fail and what you observed — a plan that's never run is not verification.

## Notes

- Re-derive the plan per project/task; don't reuse a cached plan from a previous repo.
- When the task is small, the table can be small — three rows is fine. Don't pad it.
- If the user's environment has no execution tools at all (pure chat), still produce the plan as a reviewable artifact and say what you couldn't run.
