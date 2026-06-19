---
skill: optimize-match-weights
domain: intellimatch
trigger: /optimize-match-weights
version: 1.0.0
description: >
  Design or execute a structured weight optimisation for the IntelliMatch
  scoring model. Covers offline simulation, A/B experiment design, statistical
  analysis, and deployment decision. Produces an experiment specification and
  results analysis template.
---

# Skill: Optimize Match Weights

## Invocation
```
/optimize-match-weights [--current-weights <JSON>] [--target-metric <metric>]
```
Or describe the current model weights and the quality metric you want to improve.

## What This Skill Produces
1. **Optimisation goal statement** — clear hypothesis and success metric
2. **Candidate weight sets** — 2-4 alternative configurations to test
3. **Offline simulation design** — how to evaluate candidates using historical data
4. **A/B experiment specification** — complete experiment brief
5. **Results analysis template** — how to interpret and decide

## Step 1: Define the Optimisation Goal

Before changing anything, document:
```
Current State:
  Model version: <version>
  Current weights: { <factor>: <weight>, ... }
  Target metric: <metric name>
  Current metric value: <value>
  Desired improvement: +<X>% in <metric>
  Guardrail metrics: <list of metrics that must not regress>
  Hypothesis: "Increasing weight of <factor> will improve <metric> because <reason from data>"
```

## Step 2: Generate Candidate Weight Sets

Starting from the current weights, create variations:
```json
{
  "current_production": {
    "skills_overlap": 0.35,
    "location_proximity": 0.20,
    "preference_alignment": 0.25,
    "engagement_signals": 0.15,
    "freshness": 0.05
  },
  "candidate_A": {
    "comment": "Increase preference_alignment, decrease location for remote-friendly roles",
    "skills_overlap": 0.30,
    "location_proximity": 0.10,
    "preference_alignment": 0.40,
    "engagement_signals": 0.15,
    "freshness": 0.05
  },
  "candidate_B": {
    "comment": "Increase engagement signals based on correlation analysis",
    "skills_overlap": 0.30,
    "location_proximity": 0.20,
    "preference_alignment": 0.25,
    "engagement_signals": 0.20,
    "freshness": 0.05
  }
}
```

Rules for candidate generation:
- Weights must sum to 1.0
- Change no more than 3 weights at a time (to isolate the effect)
- Each candidate must have a hypothesis for why it will outperform production
- Include at least one conservative candidate (small delta) and one exploratory (larger delta)

## Step 3: Offline Simulation

```python
# Pseudocode for offline simulation
def simulate_weights(weight_set: dict, historical_data: DataFrame) -> dict:
    """
    Re-score historical match pairs using candidate weights.
    Evaluate against ground truth (accepted=1, rejected=0).
    """
    scores = sum(weight_set[factor] * historical_data[factor]
                 for factor in weight_set)

    # Evaluate ranking quality
    ndcg_5 = compute_ndcg(scores, historical_data['label'], k=5)
    ndcg_10 = compute_ndcg(scores, historical_data['label'], k=10)
    precision_3 = compute_precision_at_k(scores, historical_data['label'], k=3)

    return { 'ndcg@5': ndcg_5, 'ndcg@10': ndcg_10, 'p@3': precision_3 }
```

Advance to A/B test only if offline NDCG@10 improves by >0.005 over current weights.

## Step 4: A/B Experiment Specification

```
EXPERIMENT SPECIFICATION
────────────────────────
Name: weight-optimisation-<candidate_label>-<date>
Hypothesis: <from Step 1>

Design:
  Unit of randomisation: user_id
  Traffic split: 50% control / 50% treatment
  Minimum duration: 14 days (capture full weekly cycle)
  Sample size: <N per arm> (from power analysis below)

Power Analysis:
  Baseline metric: <current accept rate, e.g. 23.5%>
  Minimum detectable effect (MDE): +2.0% absolute (0.5% is noise at this scale)
  Statistical power: 80%
  Significance level (α): 0.05 (two-tailed)
  Required sample size per arm: <N> (use stats calculator or Python scipy.stats.norm)

Primary Metric:
  View-to-Accept Rate (accepts / views)
  Statistical test: χ² proportion test (two-sided)
  Decision threshold: p < 0.05 AND lift > MDE

Guardrail Metrics (must not regress by >2% relative):
  - Mutual Accept Rate
  - Time-to-First-Match (must not increase)
  - Error rate of matching service

Decision Rules:
  SHIP if: primary metric improves significantly (p<0.05) AND all guardrails pass
  ROLLBACK if: any guardrail fails OR error rate increases >0.1%
  EXTEND if: directionally positive but not yet significant — extend by 7 days maximum
  ABANDON if: directionally negative after 14 days
```

## Step 5: Results Analysis Template

```
EXPERIMENT RESULTS: <experiment name>
Duration: <start> to <end> | Days: <N>
Sample: Control=<N users> | Treatment=<N users>

PRIMARY METRIC: View-to-Accept Rate
  Control:   XX.X% (XX,XXX accepts / XX,XXX views)
  Treatment: XX.X% (XX,XXX accepts / XX,XXX views)
  Absolute lift: +X.X%
  Relative lift: +X.X%
  p-value: X.XXX
  95% CI: [+X.X%, +X.X%]
  Result: SIGNIFICANT / NOT SIGNIFICANT

GUARDRAIL METRICS
  Mutual Accept Rate: Control XX% / Treatment XX% → PASS/FAIL
  Time-to-First-Match: Control XXh / Treatment XXh → PASS/FAIL

DECISION: SHIP / ROLLBACK / EXTEND / ABANDON

RATIONALE: <one paragraph>

NEXT EXPERIMENT: <what to try next>

WEIGHT UPDATE (if shipping):
  New production weights: { <updated weight set> }
  Effective date: <ISO8601>
  Approved by: <name>
```
