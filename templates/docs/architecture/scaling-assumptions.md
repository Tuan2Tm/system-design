# Scaling Assumptions

## Current expected load
- peak QPS:
- average QPS:
- concurrent users:
- read/write ratio:

## Hot paths
List the endpoints, jobs, or flows most likely to become bottlenecks.

## Capacity assumptions
Document assumptions about:
- DB connections
- queue throughput
- worker concurrency
- cache hit expectations
- file storage volume

## Performance budget
For critical endpoints define rough targets, for example:
- p50 latency:
- p95 latency:
- max acceptable query count:

## Triggers for redesign
Document thresholds that would justify architectural changes.
