---
skill: evaluate-match-quality
domain: intellimatch
trigger: /evaluate-match-quality
version: 1.0.0
description: >
  Analyse IntelliMatch quality KPIs from event data, produce a quality scorecard,
  identify underperforming segments, and recommend improvements ranked by impact.
---

# Skill: Evaluate Match Quality

## Invocation
```
/evaluate-match-quality [--period <7d|30d|90d>] [--segment <all|cohort-name>]
```
Or provide the event data or summary metrics directly in the conversation.

## What This Skill Produces
1. **Match quality scorecard** — all KPIs with current value, benchmark, and trend
2. **Segment breakdown** — which user cohorts have low match quality and why
3. **Root cause hypotheses** — what is driving underperformance
4. **Improvement recommendations** — ranked by estimated impact

## KPI Definitions and Benchmarks

| KPI | Formula | Healthy Range | Alert Threshold |
|-----|---------|--------------|----------------|
| Impression-to-View Rate | views / impressions | >60% | <40% |
| View-to-Accept Rate | accepts / views | >25% | <15% |
| Mutual Accept Rate | mutual_accepts / accepts | >40% | <20% |
| Time-to-First-Match (median) | first_accept_ts - created_ts | <72h | >7 days |
| Match Coverage | users_with_≥1_accept / active_users | >80% | <60% |
| Diversity Score | 1 - avg_cosine_similarity(top_10) | >0.4 | <0.2 |
| Match Decay Rate | accept_rate_7d+ / accept_rate_24h | <0.5 | >0.7 |
| Cold-Start Coverage | new_users_with_match / new_users | >70% | <50% |

Note: Benchmarks are indicative starting points; calibrate to your domain baseline.

## Scorecard Output Format

```
INTELLIMATCH QUALITY SCORECARD
Period: <from> to <to> | Segment: <all / cohort name>
Generated: <ISO8601>

OVERALL HEALTH: <GREEN / YELLOW / RED>

KPI SUMMARY
┌──────────────────────────┬──────────┬───────────┬──────────┬────────┐
│ Metric                   │ Current  │ Benchmark │ Trend    │ Status │
├──────────────────────────┼──────────┼───────────┼──────────┼────────┤
│ Impression-to-View Rate  │ XX%      │ >60%      │ ↑/↓/→    │ ✓/⚠/✗ │
│ View-to-Accept Rate      │ XX%      │ >25%      │          │        │
│ Mutual Accept Rate       │ XX%      │ >40%      │          │        │
│ Time-to-First-Match      │ XXh      │ <72h      │          │        │
│ Match Coverage           │ XX%      │ >80%      │          │        │
│ Diversity Score          │ X.XX     │ >0.40     │          │        │
│ Match Decay Rate         │ X.XX     │ <0.50     │          │        │
│ Cold-Start Coverage      │ XX%      │ >70%      │          │        │
└──────────────────────────┴──────────┴───────────┴──────────┴────────┘

TOP ISSUES
1. [CRITICAL] <KPI>: <current value> vs benchmark <target value>
   Impact: <estimated users affected>
   Likely cause: <hypothesis>

2. [WARNING] ...
```

## Segment Analysis Protocol

Segment along these dimensions in order of typical impact:
1. **Profile completeness quintile** (0-20%, 21-40%, 41-60%, 61-80%, 81-100%)
   - Typically the strongest predictor of match quality
2. **User tenure cohort** (0-7 days, 8-30 days, 31-90 days, 90+ days)
3. **Geography** (by region or urban/rural)
4. **Primary skill/attribute category** (if domain-specific)

For each underperforming segment:
```
SEGMENT: <name>
Accept Rate: <value> (vs population avg <value>)
Gap: <absolute and relative difference>
Size: <N users, <pct>% of active base>
Hypothesis: <why this segment underperforms>
Recommended Action: <specific intervention>
Estimated Impact: <X% lift in accept rate if action taken>
```

## Common Root Causes and Signals

| Symptom | Likely Cause | Diagnostic Query |
|---------|-------------|-----------------|
| Low Impression-to-View Rate | Matches shown at wrong time / notification fatigue | Check notification CTR by channel and time of day |
| Low View-to-Accept Rate | Match quality poor — profiles don't meet preferences | Sample rejected matches; compare accepted vs rejected profile pairs |
| Low Mutual Accept Rate | Unilateral preference modelling only | Check if bilateral scoring is implemented |
| High Time-to-First-Match | Cold start problem, or filtering too aggressive | Check % of users filtered to 0 candidates at hard-filter stage |
| Low Diversity Score | Filter bubble — model overfitting to past behaviour | Check exploration rate in re-ranking stage |
| High Match Decay | Stale matches not refreshed | Check match TTL configuration and re-matching frequency |
