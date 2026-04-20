# API Boundaries

## Module boundaries
For each module, define:
- responsibilities
- public entrypoints
- forbidden dependencies
- shared contracts used

## Allowed dependency direction
Recommended direction:
- app -> modules
- modules -> shared
- modules -> contracts
- modules should not import each other directly unless explicitly allowed

## Public interfaces
Document stable APIs, service interfaces, events, or contracts used across modules.

## Change policy
If a change crosses module boundaries, require one of:
- architecture doc update
- ADR
- explicit maintainer approval
