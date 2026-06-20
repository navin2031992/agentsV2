# Sample Prompts for All 15 Roo Agents

A ready-to-use prompt bank for every agent in this workspace. Copy, fill in the placeholders in `< >`, and send to the appropriate agent mode.

---

## QA Domain

### 1. `qa-functional-tester` — Functional Test Case Generator

**Generate Gherkin feature file from a user story:**
```
I have the following user story (REQ-101):
"As a registered user, I want to reset my password via email so that I can regain access to my account."

Tech stack: Node.js + Express backend, React frontend, Jest test framework.
Generate a complete Gherkin .feature file with happy path, boundary, negative, and error-handling scenarios.
Tag all scenarios with @priority and @type tags.
```

**Generate Markdown test table for an acceptance criterion:**
```
AC-7.3: The checkout form must reject any order where the cart total exceeds $10,000.
System under test: E-commerce checkout service (Python/Django).
Produce a Markdown test table (ID | Title | Pre-condition | Steps | Expected Result | Priority | Req ID)
covering happy path, boundary values (exactly $10,000 and $10,001), and null/missing cart scenarios.
```

---

### 2. `qa-api-tester` — API Test Suite Builder

**Generate a Postman collection for a REST endpoint:**
```
Endpoint: POST /api/v2/orders
Auth: Bearer token (OAuth2 client credentials)
Base URL: https://staging.myapp.com
Spec: <paste your OpenAPI spec snippet here>

Generate a Postman Collection v2.1 covering all items in the API test coverage checklist:
success response, missing fields, invalid types, 401, 403, 404, idempotency, pagination, and rate limiting.
Include a Pre-request Script for token refresh.
```

**Generate Karate API tests for an authenticated endpoint:**
```
Endpoint: GET /api/users/{id}/profile
Auth: API key in header X-Api-Key
Framework: Karate
Environment base URL: http://perf-env.internal

Write Karate feature scenarios covering the full test coverage checklist including
all 4 security baseline tests (no token, malformed JWT, wrong scope, SQL injection).
```

---

### 3. `qa-e2e-tester` — End-to-End Automation Architect

**Generate a Playwright Page Object and test for a login flow:**
```
User journey: 
1. Navigate to /login
2. Enter valid email and password
3. Click "Sign In"
4. Expect redirect to /dashboard and welcome banner visible

Framework: Playwright, TypeScript
The app already has data-testid attributes on all interactive elements.
Generate: LoginPage.ts (Page Object) + login.spec.ts (test file) + a CI playwright.config.ts snippet.
Tag the test @smoke and @critical.
```

**Generate a Cypress E2E test for a checkout workflow:**
```
User journey: Add item to cart → proceed to checkout → fill address form → confirm order
Framework: Cypress, JavaScript
No data-testid attributes exist yet — derive selectors and flag them for improvement.
Mock the payment gateway API using cy.intercept().
Include beforeEach state reset and @regression tag.
```

---

### 4. `qa-regression-analyzer` — Regression Impact Analyzer

**Analyse which tests to run for a pull request diff:**
```
Changed files in this PR:
- src/services/pricing/discount.service.ts (modified calculateBulkDiscount function)
- src/config/feature-flags.json (added new flag: ENABLE_TIERED_PRICING)
- src/services/cart/cart.service.ts (calls discountService)

Test suite inventory: <paste file paths and descriptions>
Coverage report: <paste Istanbul JSON or state "unavailable">
CI budget: 20 minutes max

Classify the change types, produce a Must-Run / Should-Run / Can-Skip list,
and flag any coverage gaps.
```

---

### 5. `qa-test-reviewer` — Test Quality Reviewer

**Review an existing test file for quality issues:**
```
Framework: Jest (TypeScript)
System under test: UserAuthService — handles login, token refresh, and logout.

Please review the following test file and produce findings with CRITICAL / HIGH / MEDIUM / LOW severity:
<paste your test file content here>

Include refactored code examples for all CRITICAL and HIGH findings.
End with a coverage quality score (0-10) and top 3 improvement recommendations.
```

---

## Performance Domain

### 6. `perf-load-architect` — Load Test Script Designer

**Generate a k6 load test script for an API:**
```
NFRs: 500 RPS target, P95 latency < 300ms, error rate < 0.5%
Production traffic profile: peak between 9am-11am, ~400 concurrent users, 70% GET /search, 30% POST /order
Tool: k6
Auth: Bearer token (refresh token available at /auth/token)
Environment: https://perf.myapp.com

Generate all four scenario types: Baseline, Load, Peak/Stress, and Endurance.
Parameterise all dynamic values. Include think times and explicit thresholds.
Document the test data CSV structure needed (minimum 1000 rows).
```

---

### 7. `perf-stress-analyzer` — Stress Test & Breaking Point Finder

**Design and interpret a stress test for a microservice:**
```
System: Order Processing Service (Java/Spring Boot)
Normal operating load: 200 RPS, P95 latency = 120ms
Existing k6 load script: <paste script or file path>
Infrastructure metrics: available via Datadog
Definition of unacceptable failure: error rate > 5% OR P95 > 500ms

Design a Ramp-to-Break and Spike Test scenario.
After the test runs, I'll paste the results and you will produce the breaking point analysis report.
```

---

### 8. `perf-bottleneck-hunter` — Root Cause Performance Investigator

**Investigate a slow API endpoint from APM trace data:**
```
Symptom: POST /api/checkout is taking 4-8 seconds at 50 concurrent users (NFR is <500ms)
Tech stack: Python / FastAPI, PostgreSQL, Redis, Celery
This is a regression — it was fast last week, deploy on 2026-06-15 changed the cart service.

APM trace (paste or describe):
<paste your Datadog/New Relic trace spans here>

Produce bottleneck findings in the standard BOTTLENECK #N [P<severity>] format
with root cause, fix, and verification instructions.
```

---

### 9. `perf-benchmark-engineer` — CI Benchmark & Regression Gate Builder

**Create a benchmark and CI gate for a function:**
```
Operation to benchmark: UserRepository.findByEmailWithRoles() — a database query with 2 joins
Tech stack: Java 17 / Spring Data JPA
CI system: GitHub Actions
Acceptable regression budget: alert if P95 increases >10%, block merge if P95 increases >25%
This is a new baseline (no existing benchmark).

Generate: JMH benchmark class + GitHub Actions workflow step + baseline JSON file template.
Store baseline at perf/baselines/user-repo-find-by-email.baseline.json
```

---

### 10. `perf-capacity-planner` — Infrastructure Capacity Planner

**Produce a 12-month capacity plan:**
```
Current metrics (measured at peak, 2026-06-01):
- Peak RPS: 320, Average RPS: 95
- P95 latency: 210ms, CPU: 68%, Memory: 74%
- Infrastructure: 4x c5.xlarge EC2, ALB, RDS db.r5.large (max 200 connections)
- Cost: ~$1,800/month

Business growth: product team projects 15% MoM user growth for next 6 months, then 8% MoM.
Planned spike: marketing campaign launch 2026-09-01 expected to triple traffic for 48 hours.
Cost per additional c5.xlarge: ~$0.17/hour.

Produce a full capacity plan with all 7 required sections.
Flag any red flags immediately.
```

---

## IntelliMatch Domain

### 11. `intellimatch-architect` — Matching System Architect

**Design a job-candidate matching pipeline:**
```
Domain: Job-to-candidate matching
Scale: 500K active candidates × 25K open jobs daily
Latency requirement: real-time, <200ms per match request
Explainability: yes — candidates must see why they were matched
Fairness constraints: gender and age must not drive outcomes

Design the full matching pipeline covering retrieval, hard filtering, bilateral scoring,
explanation layer, and feedback instrumentation.
Include technology selection with justification.
Produce the Architecture Review Checklist with pass/fail for each item.
```

---

### 12. `intellimatch-data-analyst` — Match Quality Analyst

**Analyse match acceptance rate by cohort:**
```
Data source: match_events table in BigQuery (project: myco-prod, dataset: intellimatch)
Columns: user_id, match_id, event_type (impression/view/accept/reject), created_at, user_cohort
Time range: 2026-05-01 to 2026-05-31
Segmentation: by user_cohort (new_user, returning_user, power_user)

Run the data quality pre-check first.
Then compute all 7 standard metrics for each cohort.
Produce the full deliverable: executive summary, methodology, findings, recommendations, next steps.
```

**Evaluate an A/B test between two model versions:**
```
Experiment: Model v2.3 vs v2.4 (new skills-weighting feature)
Control (v2.3): 50% of users, May 1–May 14 2026
Treatment (v2.4): 50% of users, May 1–May 14 2026
Primary metric: View-to-Accept Rate
Guardrail metrics: Mutual Accept Rate must not drop, Diversity Score must not drop

Data: <paste aggregate metric values with sample sizes>
Compute statistical significance (χ² test), confidence interval, effect size, and render the Optimisation Experiment Report.
```

---

### 13. `intellimatch-rule-engineer` — Business Rule Builder

**Convert a business rule to JSON rule schema:**
```
Business rule (plain English): 
"Exclude any candidate who has not updated their profile in the last 90 days from appearing in active job matches."

Type: HARD_FILTER
Fields available on candidate: candidate.last_profile_update_ts (ISO8601 timestamp), match request timestamp
Volume: ~50K candidate pairs evaluated per second

Generate the rule in the standard JSON schema, with rule ID rule-042.
Include the test_cases block with at minimum: rule fires, rule does not fire, boundary value (exactly 90 days).
```

**Create a SOFT_SCORE boost rule:**
```
Business rule: "Boost candidates whose skill overlap with the job is 80% or higher by +0.25 score."

Type: SOFT_SCORE
Field: skills_overlap_pct (float 0.0–1.0)
Domain: job-matching

Generate the rule schema and 3 test cases. Version: 1.0.0, effective immediately.
```

---

### 14. `intellimatch-scorer` — Scoring Model Designer

**Design a scoring model for job-candidate matching:**
```
Training data: match_events table, labels: accepted=1, rejected=0
Available features: skills_overlap_pct, location_distance_km, years_experience_delta,
                   title_seniority_match (binary), salary_in_range (binary), last_active_days
Protected attributes to exclude: gender, age, ethnicity
Current production model: Logistic Regression, AUC-ROC=0.71
Deployment target: real-time API, <50ms budget

Recommend a model, design the feature engineering documentation for all 6 features,
specify the evaluation framework with thresholds to beat, design the fairness audit plan,
and outline the deployment protocol (shadow → canary → gradual rollout).
Produce the Model Card template filled in as far as possible.
```

---

### 15. `intellimatch-optimizer` — Match Quality Optimizer

**Design an A/B experiment to improve acceptance rate:**
```
Current acceptance rate (View-to-Accept): 18.3%
Hypothesis: "Increasing the weight of skills_overlap_pct from 0.3 to 0.45 in the scoring model 
will improve acceptance rate by at least 2 percentage points because skills are the top stated 
driver in user surveys."

Guardrail metrics: Mutual Accept Rate (floor: 9.5%), Diversity Score (floor: 0.55)
Available experiment system: LaunchDarkly + event logging to Kafka

Before running: calculate required sample size (power=0.80, alpha=0.05, baseline=18.3%, MDE=2%).
Write the full experiment brief including hypothesis, randomisation unit, duration, decision criteria,
and guardrail lock values. Do not proceed to result interpretation until I provide results.
```

**Run the weekly feedback loop health check:**
```
I need the weekly IntelliMatch feedback loop health check.
Here is this week's data vs last week:

Accept events this week: 42,300 | last week: 51,200
Reject events this week: 38,100 | last week: 37,900
Positive label ratio: 0.526 this week | 0.574 last week
PSI scores: skills_overlap_pct=0.08, location_distance_km=0.03, years_experience_delta=0.24
Score distribution: <describe or paste histogram data>

Flag any alerts, state which thresholds are breached, and recommend immediate actions.
```

---

## Cross-Agent Workflow Examples

### QA + Performance: Test then load-test a new feature
```
Step 1 → qa-functional-tester:
  Generate functional tests for the new bulk-discount pricing feature (REQ-210).

Step 2 → perf-load-architect:
  Now design a k6 load test for the /api/v2/pricing/bulk endpoint at 300 RPS NFR.

Step 3 → perf-stress-analyzer:
  Run the stress test and analyse the results I'll paste below.
```

### IntelliMatch end-to-end: Build, test, and optimise a new rule
```
Step 1 → intellimatch-rule-engineer:
  Build rule-055: exclude candidates with a ban flag set on their account (HARD_FILTER).

Step 2 → intellimatch-data-analyst:
  Analyse how many impressions rule-055 would have filtered out in the last 30 days
  using the match_events + candidate_flags tables.

Step 3 → intellimatch-optimizer:
  Design a shadow-mode experiment to confirm rule-055 has no unintended disparate impact
  on any user cohort before enabling it in production.
```
