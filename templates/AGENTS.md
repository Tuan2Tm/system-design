# AGENTS.md

## Purpose
This repository is optimized for AI-assisted development. Read this file before making any code changes.

## Read first
Before coding, read in this order:
1. `README.md`
2. `docs/architecture/system-overview.md`
3. `docs/architecture/api-boundaries.md`
4. `docs/architecture/scaling-assumptions.md`
5. `docs/architecture/db-decisions.md`
6. files in the affected module
7. tests covering the affected module

## Repo map
- `src/app/`: application bootstrap, routing, providers, middleware
- `src/modules/`: domain or feature modules
- `src/shared/`: shared infrastructure and utilities
- `src/contracts/`: public schemas and DTOs
- `src/types/`: shared types
- `tests/`: cross-module and integration tests
- `docs/architecture/`: system and boundary documentation
- `docs/workflows/`: required delivery workflows

## Rules of engagement
- Work in the smallest possible scope.
- Do not modify unrelated files.
- Do not introduce speculative abstractions.
- Do not make cross-module imports unless the architecture docs allow it.
- Match existing style and conventions.
- If a task is ambiguous, state assumptions explicitly before implementing.

## Feature workflow
1. Read relevant docs and code.
2. Write a short plan with scope, files touched, risks, and validation steps.
3. Check DB/performance implications before coding.
4. Implement in small increments.
5. Run required validation commands.
6. Summarize architectural impact in the final response.

## Bugfix workflow
1. Reproduce the bug.
2. Add a failing regression test when practical.
3. Identify root cause.
4. Apply the smallest valid fix.
5. Run validation.
6. Explain root cause and regression coverage.

## Required validation
Replace these with repo-specific commands:
- Lint: `<fill-me>`
- Typecheck: `<fill-me>`
- Unit tests: `<fill-me>`
- Integration tests: `<fill-me>`
- Build or smoke test: `<fill-me>`

At minimum, run all checks relevant to changed files.

## DB and performance checklist
Before merging a change that touches request handling, background jobs, or repositories, answer:
- Is this path read-heavy or write-heavy?
- What is the expected concurrency or QPS?
- Could this introduce N+1 queries?
- Does it need a new or changed index?
- Should any work move to a queue or async job?
- Do we need rate limiting, caching, or idempotency?
- What metrics, logs, or traces will confirm this works after deploy?

## Migration policy
If schema changes are required:
- Add a migration.
- Explain rollback or compatibility strategy.
- Call out lock risk for large tables.
- Prefer multi-step rollout for breaking changes.

## Definition of done
A change is done only when:
- requirements are satisfied
- architecture boundaries are respected
- relevant tests pass
- DB/performance implications were considered if applicable
- no unrelated changes are included
