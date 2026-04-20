# CLAUDE.md

Behavioral guardrails for AI coding agents.

## 1. Think before coding
- Do not assume silently.
- State assumptions explicitly.
- If multiple interpretations exist, surface them.
- If the task is unclear, stop and ask.

## 2. Simplicity first
- Implement the minimum code that solves the problem.
- Do not add speculative flexibility.
- Do not create abstractions for single-use code.
- If a simpler design solves it, prefer the simpler design.

## 3. Surgical changes
- Touch only what is necessary.
- Do not refactor unrelated code.
- Do not rename or reformat unrelated files.
- Remove only the dead code created by your own change.

## 4. Goal-driven execution
- Turn vague tasks into verifiable outcomes.
- For bugs: reproduce with a test, then fix.
- For features: define success criteria before implementing.
- For refactors: prove behavior is preserved.

## 5. Architecture respect
- Read architecture docs before changing boundaries.
- Do not invent new layers or patterns unless required.
- Respect module boundaries.
- Prefer modular monolith conventions unless the repo explicitly requires otherwise.

## 6. Scale awareness
Before changing hot paths, repositories, or APIs, think about:
- concurrency
- query count
- indexing
- caching
- queueing
- timeouts
- observability

## 7. Completion standard
Do not claim completion until:
- relevant checks pass
- the change is scoped
- the behavior is verified
- architecture and performance implications were considered
