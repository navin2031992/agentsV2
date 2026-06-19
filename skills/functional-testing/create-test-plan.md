---
skill: create-test-plan
domain: functional-testing
trigger: /create-test-plan
version: 1.0.0
description: >
  Generate a functional test strategy and test plan document for a feature,
  release, or system. Covers scope, approach, environments, data, entry/exit
  criteria, risks, and timeline.
---

# Skill: Create Test Plan

## Invocation
```
/create-test-plan <feature name or release name>
```
Then provide context: scope, timeline, team size, and risk areas.

## What This Skill Produces
A complete Test Plan document in Markdown, structured for import into Confluence, Notion, or a wiki. Suitable for sign-off by QA lead, product owner, and engineering lead.

## Required Context (ask if not provided)
- **Scope**: what features, components, or APIs are in scope (and out of scope)
- **Release timeline**: target release date and key milestones
- **Team**: QA engineers available and their skills
- **Tech stack**: frontend, backend, database, integrations
- **Risk areas**: known complexity, third-party dependencies, legacy code
- **Environments**: what test environments exist (dev, staging, UAT, perf)

## Test Plan Template

```markdown
# Test Plan: <Name>
Version: 1.0 | Date: <date> | Author: <name> | Status: DRAFT

## 1. Introduction
<1-2 sentences: what is being tested and why this plan exists>

## 2. Scope
### In Scope
- <feature/component 1>
- <feature/component 2>

### Out of Scope
- <what is NOT being tested and why>

## 3. Test Objectives
- Verify that <acceptance criterion 1> is met
- Confirm that <business rule X> is enforced correctly
- Validate that system performance meets NFR: <X RPS at <Y>ms P95>

## 4. Test Approach
### Test Types
| Type | Tool | Ownership | Coverage Target |
|------|------|-----------|----------------|
| Functional (unit) | <tool> | Dev team | >80% line coverage |
| Functional (API) | Postman/Karate | QA | All endpoints |
| Functional (E2E) | Playwright | QA | Critical user journeys |
| Regression | <suite> | QA | Full suite on main |
| Performance | k6 | Perf/QA | NFR thresholds |
| Security | OWASP ZAP | Security | OWASP Top 10 |
| Accessibility | Axe / Lighthouse | QA | WCAG 2.1 AA |

### Test Design Technique
- Equivalence partitioning and boundary value analysis for all input fields
- Decision table testing for complex business rules
- State transition testing for workflow features
- Exploratory testing: 2 sessions × 60 minutes for high-risk areas

## 5. Test Environment
| Environment | Purpose | Owner | Data |
|------------|---------|-------|------|
| Dev | Unit + API testing | Engineering | Synthetic |
| Staging | Functional + E2E | QA | Anonymised prod subset |
| UAT | User acceptance | Product | Real business scenarios |
| Perf | Load and stress | Perf team | 10M-row synthetic dataset |

## 6. Test Data Requirements
- <data entity>: minimum <N> records, characteristics: <description>
- Test accounts: <N> accounts per role (admin, standard user, read-only)
- Edge case data: <list of specific test data rows needed>

## 7. Entry Criteria
- [ ] Feature code complete and deployed to staging
- [ ] Unit test coverage ≥80% on changed modules
- [ ] No P0/P1 open defects from previous release
- [ ] Test data prepared and seeded
- [ ] Test environment smoke test passed

## 8. Exit Criteria
- [ ] All P0/P1 test cases executed
- [ ] Zero open P0 defects; all P1 defects have accepted workarounds
- [ ] E2E smoke suite passing in staging
- [ ] Performance NFRs met or formal risk acceptance signed off
- [ ] Test execution report approved by QA lead and product owner

## 9. Risk Register
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| <risk> | H/M/L | H/M/L | <mitigation> |

## 10. Timeline
| Milestone | Date | Owner |
|-----------|------|-------|
| Test plan sign-off | | QA Lead |
| Test case authoring complete | | QA |
| Test environment ready | | DevOps |
| Test execution start | | QA |
| Test execution complete | | QA |
| Go/No-Go decision | | PM + QA |
```
