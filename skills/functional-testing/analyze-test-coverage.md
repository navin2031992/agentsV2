---
skill: analyze-test-coverage
domain: functional-testing
trigger: /analyze-test-coverage
version: 1.0.0
description: >
  Analyse an existing test suite against requirements to identify coverage gaps,
  untested behaviours, and risky areas. Produces a prioritised gap report with
  recommendations for new tests.
---

# Skill: Analyze Test Coverage

## Invocation
```
/analyze-test-coverage [--suite <path>] [--requirements <path>]
```
Or provide the test files and requirements in the conversation.

## What This Skill Produces
1. **Coverage gap report** — which requirements have no tests, partial tests, or only happy-path tests
2. **Risk heat map** — modules/features ordered by coverage risk (low coverage × high change frequency)
3. **Prioritised list of missing test cases** — what to write next, ordered by impact

## Analysis Dimensions

### 1. Requirement Coverage
Map each requirement/user story to the tests that verify it:
- **Full coverage**: happy path + at least one negative + at least one boundary
- **Partial coverage**: happy path only, or only positive cases
- **No coverage**: no test references this requirement
- **Orphaned tests**: tests that don't trace to any documented requirement

### 2. Code Coverage Interpretation (if coverage report provided)
| Coverage % | Rating | Action |
|-----------|--------|--------|
| ≥90% | Excellent | Maintain |
| 75-89% | Good | Fill gaps in critical paths |
| 60-74% | Acceptable | Prioritise uncovered branches |
| 40-59% | Poor | Treat as technical debt — schedule sprint |
| <40% | Critical | Block releases on this module |

Note: Coverage % is a proxy, not a guarantee. A 100%-covered module can still have no meaningful assertions.

### 3. Test Type Balance
Healthy test pyramid ratios (approximate):
- Unit tests: 60-70% of total test count
- Integration/API tests: 20-30%
- E2E/UI tests: 5-10%

Flag if the suite is E2E-heavy (fragile, slow) or unit-only (missing integration confidence).

## Gap Report Output Format
```
COVERAGE ANALYSIS REPORT
System: <name>
Date: <ISO8601>
Analysed: <N> requirements, <N> test files, <N> test cases

SUMMARY
  Requirements with full coverage:  X (<pct>%)
  Requirements with partial coverage: X (<pct>%)
  Requirements with no coverage:     X (<pct>%)
  Orphaned tests (no req mapping):   X

TOP 5 COVERAGE GAPS (by risk)
┌─────────────────────────────────────────────────────────────┐
│ 1. [CRITICAL] <Requirement ID + name>                       │
│    Current coverage: None                                   │
│    Risk: High-change module, 0 tests                        │
│    Recommended tests: <list>                                │
├─────────────────────────────────────────────────────────────┤
│ 2. [HIGH] ...                                               │
└─────────────────────────────────────────────────────────────┘

RECOMMENDED NEW TEST CASES (ordered by impact)
1. <test case description> — covers <req ID> — estimated effort: <S/M/L>
2. ...

TEST TYPE BALANCE
  Unit: X% (target: 60-70%)
  Integration: X% (target: 20-30%)
  E2E: X% (target: 5-10%)
  Assessment: <balanced/E2E-heavy/unit-only>
```

## Invocation Examples
- "Analyse coverage for the checkout flow — here are the tests and the requirements"
- "/analyze-test-coverage — I'll paste the coverage JSON"
- "Which requirements in US-100 to US-150 have no test coverage?"
