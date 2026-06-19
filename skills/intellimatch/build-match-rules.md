---
skill: build-match-rules
domain: intellimatch
trigger: /build-match-rules
version: 1.0.0
description: >
  Translate plain-English business requirements into declarative IntelliMatch
  rules in the standard JSON schema. Produces hard filter rules, soft score
  rules, compound rules, and the required unit tests for each.
---

# Skill: Build Match Rules

## Invocation
```
/build-match-rules "<plain English rule description>"
```
Or provide a list of rules to convert.

## What This Skill Produces
1. **JSON rule definition(s)** in the IntelliMatch standard schema
2. **Unit test cases** for each rule (at minimum: fires, does not fire, boundary)
3. **Impact assessment** — estimated % of candidate pairs affected by the rule
4. **Deployment checklist** — review steps before enabling in production

## Rule Schema (Standard)

```json
{
  "id": "rule-<NNN>",
  "name": "<human-readable name, max 60 chars>",
  "description": "<one sentence: what this rule does and the business reason>",
  "type": "HARD_FILTER | SOFT_SCORE",
  "domain": "<matching domain>",
  "condition": {
    "operator": "eq | ne | gt | gte | lt | lte | in | not_in | contains | between",
    "field": "<dot-notation field path>",
    "value": "<scalar, array, or {{template_variable}}>"
  },
  "action": {
    "type": "EXCLUDE | BOOST | PENALTY",
    "score_delta": "<-1.0 to +1.0, required for BOOST/PENALTY>"
  },
  "priority": "<integer; lower = evaluated first; HARD_FILTERs should be 1-100>",
  "enabled": true,
  "version": "1.0.0",
  "effective_from": "<ISO8601 | null>",
  "effective_until": "<ISO8601 | null>",
  "tags": ["<category>"]
}
```

## Compound Condition Schema

```json
{
  "condition": {
    "logical": "AND | OR",
    "conditions": [
      { "operator": "gte", "field": "field_a", "value": 0.6 },
      { "operator": "eq", "field": "field_b", "value": "{{entity_a.field_b}}" }
    ]
  }
}
```

## Rule Examples

### Hard Filter: Location Proximity
```json
{
  "id": "rule-001",
  "name": "Maximum Distance Hard Filter",
  "description": "Exclude candidates more than 50km from the requestor — per product requirement PRD-45",
  "type": "HARD_FILTER",
  "domain": "job-matching",
  "condition": { "operator": "lte", "field": "distance_km", "value": 50 },
  "action": { "type": "EXCLUDE" },
  "priority": 1,
  "enabled": true,
  "version": "1.0.0",
  "effective_from": null,
  "effective_until": null,
  "tags": ["location", "eligibility"]
}
```

### Soft Score: Skills Overlap Boost
```json
{
  "id": "rule-042",
  "name": "High Skills Overlap Boost",
  "description": "Boost score when skills overlap is >70% — strong predictor of successful match",
  "type": "SOFT_SCORE",
  "domain": "job-matching",
  "condition": { "operator": "gte", "field": "skills_overlap_pct", "value": 0.70 },
  "action": { "type": "BOOST", "score_delta": 0.15 },
  "priority": 10,
  "enabled": true,
  "version": "1.0.0",
  "effective_from": null,
  "effective_until": null,
  "tags": ["skills", "scoring"]
}
```

## Unit Test Cases Schema

```json
{
  "rule_id": "rule-<NNN>",
  "test_suite": [
    {
      "name": "fires when condition is met",
      "input": {
        "<field>": "<value that satisfies condition>"
      },
      "expected_action": "EXCLUDE | BOOST | PENALTY",
      "expected_score_delta": null
    },
    {
      "name": "does not fire when condition is not met",
      "input": {
        "<field>": "<value that does NOT satisfy condition>"
      },
      "expected_action": "NO_ACTION",
      "expected_score_delta": null
    },
    {
      "name": "boundary value — exactly at threshold",
      "input": {
        "<field>": "<exact threshold value>"
      },
      "expected_action": "<expected action at boundary>",
      "expected_score_delta": null
    }
  ]
}
```

## Deployment Checklist
Before enabling a new rule in production:
- [ ] Rule has been reviewed by a domain expert (not just the engineer who wrote it)
- [ ] All three unit test cases pass
- [ ] Impact simulation run: estimate % of active candidate pairs affected (use a sample query)
- [ ] If HARD_FILTER: confirm the rule does not eliminate all candidates for any user segment >1%
- [ ] If SOFT_SCORE: simulate score distribution before/after — confirm no extreme score inflation/deflation
- [ ] Rule has a `version`, `effective_from`, and `created_by` populated
- [ ] Rule is enabled: false initially — enable via admin UI after review, not directly in code
- [ ] Rollback plan: set `enabled: false` to revert instantly
