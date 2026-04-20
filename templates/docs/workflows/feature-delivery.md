# Feature Delivery Workflow

## Goal
Ship features with minimal architectural drift and explicit validation.

## Step 1: Read context
Read:
- `AGENTS.md`
- relevant architecture docs
- affected module code
- affected tests

## Step 2: Write a short plan
Include:
- problem statement
- assumptions
- files likely to change
- test strategy
- DB/performance considerations

## Step 3: Pre-implementation checklist
Answer before coding:
- is this read-heavy or write-heavy?
- does it touch schema or indexes?
- does it affect a hot path?
- should anything be async?
- does it need caching, rate limiting, or idempotency?

## Step 4: Implement in small steps
- write or update tests first when practical
- keep scope narrow
- avoid speculative abstraction

## Step 5: Validate
Run relevant:
- lint
- typecheck
- unit tests
- integration tests
- build or smoke checks

## Step 6: Final summary
Document:
- what changed
- why it is safe
- architectural impact
- DB/performance impact
- follow-ups if any
