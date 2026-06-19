---
skill: find-bottlenecks
domain: performance-testing
trigger: /find-bottlenecks
version: 1.0.0
description: >
  Analyse profiling data, APM traces, thread dumps, flamegraphs, or slow query
  logs to identify and prioritise performance bottlenecks. Produces root-cause
  findings with specific, evidence-backed fixes.
---

# Skill: Find Bottlenecks

## Invocation
```
/find-bottlenecks [--type <cpu|io|db|memory|lock|network>]
```
Then provide the profiling data, trace, or describe the symptom.

## What This Skill Produces
1. **Bottleneck inventory** — ranked list of bottlenecks with evidence and estimated impact
2. **Root cause analysis** — for each bottleneck, WHY it is happening
3. **Specific fixes** — exact code or configuration changes (not vague advice)
4. **Verification plan** — how to confirm each fix worked before and after measurement

## Intake — Evidence the Skill Needs
| Evidence Type | How to Provide | What It Reveals |
|--------------|----------------|-----------------|
| Flamegraph | SVG file or Speedscope URL | CPU hot functions |
| JVM thread dump | `kill -3 <pid>` or JStack output | Lock contention, stuck threads |
| JVM heap dump | .hprof file summary or MAT report | Memory leaks, large allocations |
| APM trace | Span list with durations | Critical path, slow dependencies |
| Slow query log | MySQL/PostgreSQL slow log | N+1 queries, missing indexes |
| Node.js profile | clinic.js flame output | Event loop blocking, async issues |
| Python cProfile | cProfile text output | CPU-bound function calls |

## Bottleneck Classification Decision Tree

```
Is CPU at >80%?
  ├─ Yes + hot function in flamegraph → CPU-bound computation
  └─ Yes + mostly GC → Memory pressure / heap tuning

Is database query time >50% of total response time?
  ├─ Query count grows with result size → N+1 query
  ├─ Single slow query → Missing index or inefficient query plan
  └─ High connection wait time → Connection pool exhaustion

Are threads stuck waiting?
  ├─ Waiting on same lock → Lock contention / serialisation bottleneck
  └─ Waiting on I/O → Synchronous I/O on async thread

Is memory growing without plateauing?
  └─ Memory leak — check object retention in heap dump
```

## Output Format Per Bottleneck

```
══════════════════════════════════════════════════════════
BOTTLENECK #<n>  │  Priority: P<0-3>  │  Type: <type>
══════════════════════════════════════════════════════════
Location:
  <service/module/file:line>

Evidence:
  <specific data from the provided profiling evidence>
  Example: "getUserOrders() accounts for 47% of CPU time in flamegraph"
  Example: "EXPLAIN shows full table scan on orders (400K rows) for every request"

Root Cause:
  <paragraph explaining WHY this bottleneck exists>

Estimated Impact:
  ~<X>ms reduction in P95 latency per request at <Y> RPS
  (Basis: <how this was estimated>)

Fix:
  <specific code change or configuration change — not vague advice>

  Before:
  ```<language>
  <current problematic code>
  ```

  After:
  ```<language>
  <corrected code>
  ```

Verification:
  1. Benchmark <specific operation> before applying the fix: <command>
  2. Apply the fix
  3. Re-benchmark using the same command
  4. Expected result: <metric> should decrease from <X> to <Y>
  5. APM trace should show <observable change>
══════════════════════════════════════════════════════════
```

## Common Fixes Reference

| Bottleneck | Pattern | Fix |
|-----------|---------|-----|
| N+1 query | ORM loop | Eager load with JOIN or `include` / `prefetch_related` |
| Missing index | Full table scan | `CREATE INDEX ON table(column)` — verify with EXPLAIN |
| Synchronous I/O | Blocking call on event thread | Move to async/await or thread pool |
| Lock contention | Narrow critical section | Reduce lock scope; use read-write lock; use lock-free structure |
| Memory leak | Object not released | Profile with MAT/heapdump; find GC roots holding references |
| Large JSON payload | Slow serialisation | Use streaming JSON; switch to protobuf for internal APIs |
| Connection exhaustion | Pool too small | Increase pool size; add connection timeout; add circuit breaker |
| Chatty API | 10+ calls for one page | Batch endpoint or GraphQL query |
