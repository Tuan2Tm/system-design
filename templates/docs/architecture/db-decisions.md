# Database Decisions

## Primary database
State the primary database and why it was chosen.

## Core entities and relations
List core tables or collections and their purpose.

## Access patterns
Describe major read and write patterns.

## Index strategy
Document required indexes per hot path.

## Transaction policy
State when transactions are required and how broad they should be.

## Migration policy
- all schema changes require migration files
- call out lock risk for large tables
- prefer expand -> migrate -> contract for breaking changes

## Cache strategy
Document what data may be cached, invalidation strategy, and TTL rules.

## Review checklist for DB-related changes
- which tables change?
- which queries are on critical paths?
- do indexes need updates?
- is pagination required?
- is a backfill needed?
- what is the rollback plan?
