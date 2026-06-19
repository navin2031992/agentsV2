---
skill: create-perf-plan
domain: performance-testing
trigger: /create-perf-plan
version: 1.0.0
description: >
  Generate a complete performance testing strategy document for a system,
  feature, or release. Covers NFRs, test types, tooling, environment,
  schedule, and CI integration gates.
---

# Skill: Create Performance Test Plan

## Invocation
```
/create-perf-plan <system or feature name>
```
Then provide NFRs, release timeline, and infrastructure details.

## What This Skill Produces
A complete Performance Test Strategy and Plan document, ready for engineering and stakeholder review. Includes NFR table, test scenario matrix, tooling decisions, environment requirements, and CI gate configuration.

## Performance Test Plan Template

```markdown
# Performance Test Plan: <System/Feature Name>
Version: 1.0 | Date: <date> | Author: <name>

## 1. Goals and Scope
This plan defines the performance testing approach for <system/feature>.

Goals:
- Verify the system meets NFRs under expected and peak load
- Identify performance bottlenecks before production deployment
- Establish performance baselines for future regression detection
- Validate the system's failure mode and recovery behaviour

Out of Scope: <list what is NOT being tested>

## 2. Non-Functional Requirements (NFRs)
| Requirement | Target | Measurement Method | Priority |
|------------|--------|-------------------|----------|
| Throughput (peak) | ≥X RPS | k6 throughput metric | P0 |
| P95 Latency | <Xms | k6 `http_req_duration p(95)` | P0 |
| P99 Latency | <Xms | k6 `http_req_duration p(99)` | P1 |
| Error Rate | <X% | k6 `http_req_failed rate` | P0 |
| Concurrent Users | ≥X | k6 VU count at peak | P1 |
| Endurance (4h at 80% peak) | No latency drift >20% | Time-series comparison | P1 |
| Recovery Time after spike | <Xs | Manual spike + timer | P2 |

## 3. Test Scenario Matrix
| Scenario | Purpose | Load | Duration | Tool | Pass Criteria |
|----------|---------|------|----------|------|--------------|
| Baseline | Zero-load metrics | 1 VU | 5 min | k6 | < 50ms P95 |
| Load | NFR validation | X VUs (Y RPS) | 2+10+2 min | k6 | All NFRs pass |
| Stress | Break point | Ramp to 3x | 10 min | k6 | Document break |
| Spike | Recovery | 0→500%→0 | 5 min | k6 | Recovery <30s |
| Endurance | Leak detection | 80% peak | 4 hours | k6 | No drift >20% |
| Volume | Large payload | Normal load | 30 min | k6 | NFRs with 10MB body |

## 4. User Journey Mapping
For each critical journey, document:
| Journey | Steps | % of Peak Traffic | Think Time |
|---------|-------|-------------------|-----------|
| <journey 1> | <step count> | <pct>% | <Xs> |
| <journey 2> | | | |

## 5. Tool and Infrastructure
### Load Generation
- Primary: k6 (distributed via k6 Cloud or k6 operator on Kubernetes)
- JMeter: <if required for specific protocol support>
- Load generator location: same region as SUT to eliminate network latency as a variable

### Monitoring Stack
- APM: <Datadog / Grafana+Prometheus / New Relic>
- Infrastructure: <CloudWatch / Grafana / Datadog>
- Database: <slow query log enabled, pg_stat_statements active>
- Required dashboards during test: CPU%, memory%, response time, error rate, DB connections

### Test Environment Requirements
- Identical instance type and count to production (or document scale-down ratio)
- Network configuration matches production (same load balancer, same CDN bypass)
- Database: pre-loaded with representative data volume (minimum X rows per main table)
- All third-party integrations: stubbed or sandboxed — do not load test live payment/email providers

## 6. Test Data Requirements
- User accounts: <N> pre-created accounts (1 per VU minimum)
- Seed data: <describe dataset: N records in X tables>
- Parameterisation: user credentials in CSV, search terms in JSON, product IDs in shared array

## 7. CI Performance Gate
```yaml
# .github/workflows/perf-gate.yml (snippet)
- name: Performance Regression Gate
  run: |
    k6 run \
      --env BASE_URL=${{ secrets.PERF_ENV_URL }} \
      --out json=results.json \
      perf/load-test.js
- name: Assert NFRs
  run: |
    node perf/assert-nfrs.js results.json \
      --p95-max 500 \
      --error-rate-max 0.01 \
      --rps-min 1000
```
Gate triggers on: every PR to `main`; runs on dedicated perf runner; results posted as PR comment.

## 8. Schedule and Milestones
| Activity | Date | Owner |
|----------|------|-------|
| NFR sign-off | | PM + Arch |
| Test environment ready | | DevOps |
| Test script development | | Perf Engineer |
| Test data preparation | | QA/DevOps |
| Baseline run | | Perf Engineer |
| Load + Stress test run | | Perf Engineer |
| Results report + review | | Perf Engineer + Dev |
| Go/No-Go decision | | PM + Arch + Perf |

## 9. Risks and Mitigations
| Risk | Mitigation |
|------|-----------|
| Test environment differs from production | Document all differences; apply scale factor to results |
| Insufficient test data | Generate synthetic data using Faker or data generation script |
| Test generates real emails/payments | Stub all outbound integrations |
| Shared environment causes noise | Reserve dedicated perf window; alert team |
```
