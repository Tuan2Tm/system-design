# Performance Review Checklist

Use this for any change that touches APIs, repositories, queues, or hot paths.

## Load profile
- Expected QPS:
- Expected concurrency:
- Read/write ratio:
- Peak usage window:

## App layer
- Any blocking or expensive work in request path?
- Any timeout changes needed?
- Any retry logic introduced?
- Need idempotency?

## DB layer
- Query count per request:
- N+1 risk:
- New index needed:
- Full scan risk:
- Pagination required:
- Transaction scope acceptable:

## Cache layer
- What is cached?
- TTL:
- Invalidation strategy:
- Staleness tolerance:

## Queue layer
- What moves async?
- Retry policy:
- Backpressure strategy:
- Dead-letter handling:

## Observability
- New logs:
- New metrics:
- New traces/spans:
- Post-deploy verification plan:
