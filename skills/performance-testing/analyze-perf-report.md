---
skill: analyze-perf-report
domain: performance-testing
trigger: /analyze-perf-report
version: 1.0.0
description: >
  Interpret performance test results (k6 JSON/HTML, JMeter JTL/HTML, Gatling
  report, or raw metrics) and produce a structured findings report with
  pass/fail verdicts against NFRs and prioritised recommendations.
---

# Skill: Analyze Performance Report

## Invocation
```
/analyze-perf-report [<path to results file>]
```
Or paste raw metrics data, JSON output, or CSV into the conversation.

## What This Skill Produces
1. **Executive summary** — pass/fail verdict against each NFR in 5 lines or fewer
2. **Metrics deep-dive** — full percentile table, throughput chart description, error analysis
3. **Trend analysis** — how metrics changed over time within the test (latency drift, error rate growth)
4. **Root cause hypotheses** — for any failed threshold, a ranked list of likely causes
5. **Recommendations** — specific, actionable next steps

## NFR Verdict Table (always produce first)
```
PERFORMANCE TEST RESULTS — <System Name> — <Date>
Scenario: <baseline|load|stress|endurance>
Duration: <Xm> | Peak VUs: <N> | Total Requests: <N>

NFR VERDICTS
┌─────────────────────────────────┬──────────────┬──────────────┬────────┐
│ NFR                             │ Target       │ Actual       │ Result │
├─────────────────────────────────┼──────────────┼──────────────┼────────┤
│ Throughput                      │ ≥1000 RPS    │ XXX RPS      │ PASS/FAIL │
│ P95 Latency                     │ <500ms       │ XXXms        │ PASS/FAIL │
│ P99 Latency                     │ <1000ms      │ XXXms        │ PASS/FAIL │
│ Error Rate                      │ <1%          │ X.X%         │ PASS/FAIL │
│ Concurrent Users Supported      │ ≥200         │ XXX          │ PASS/FAIL │
└─────────────────────────────────┴──────────────┴──────────────┴────────┘
Overall Verdict: PASS / FAIL / CONDITIONAL PASS (with conditions)
```

## Latency Percentile Table (always produce)
```
LATENCY DISTRIBUTION
  P50  (median):  XXXms
  P75:            XXXms
  P90:            XXXms
  P95:            XXXms  ← primary NFR threshold
  P99:            XXXms
  P99.9:          XXXms
  Max:            XXXms

Interpretation:
  Tail ratio (P99/P50): <ratio> — <healthy if <5x; investigate if >10x>
```

## Error Analysis (if error rate > 0)
```
ERROR BREAKDOWN
  Total Errors: <N> (<pct>% of requests)

  By Type:
    Connection timeout:  X (<pct>%)
    HTTP 500:           X (<pct>%)
    HTTP 429 (throttle):X (<pct>%)
    HTTP 503:           X (<pct>%)

  Error Timeline:
    Errors first appeared at: <time into test / load level>
    Error rate peaked at: <pct>% at <load level>
    Recovery: <recovered / did not recover>

  Most likely cause: <hypothesis>
```

## Trend Analysis (for runs >10 minutes)
Look for:
- **Latency drift**: P95 increasing over time even at constant load → memory leak or resource exhaustion
- **Throughput drop**: RPS declining at constant VUs → connection pool saturation or GC pressure
- **Error rate growth**: errors increasing over time → resource leak, connection limit approaching
- **Stable behaviour**: consistent metrics throughout → healthy system at this load level

## Recommendations Format
```
RECOMMENDATIONS (ordered by impact)

[P0 - IMMEDIATE] <if any NFR failed>
  Finding: <specific failing metric>
  Likely cause: <hypothesis>
  Action: <specific action>
  Expected improvement: <estimated gain>

[P1 - HIGH]
  Finding: <observation>
  Action: <specific action>

[P2 - MEDIUM]
  Finding: <observation>
  Action: <specific action>

NEXT TEST TO RUN: <recommended follow-up test and why>
```
