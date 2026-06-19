---
skill: review-test-quality
domain: functional-testing
trigger: /review-test-quality
version: 1.0.0
description: >
  Audit an existing test suite or individual test files for quality anti-patterns,
  missing coverage, and maintainability issues. Produces a prioritised list of
  findings with severity ratings and refactored code examples.
---

# Skill: Review Test Quality

## Invocation
```
/review-test-quality [<file path or glob>]
```
Or paste test code directly into the conversation.

## What This Skill Produces
1. **Severity-ranked findings list** — CRITICAL → HIGH → MEDIUM → LOW
2. **Quality score** — subjective 0-10 rating with justification
3. **Refactored examples** — corrected code for each HIGH+ finding
4. **Summary recommendations** — top 3 highest-impact improvements

## Anti-Pattern Detection Catalogue

### CRITICAL Anti-Patterns (must fix before merge)
| Anti-Pattern | Detection Signal | Example |
|-------------|-----------------|---------|
| Tautological assertion | Mock return value == assertion value | `mock.fn.mockReturnValue(42); expect(mock.fn()).toBe(42)` |
| Assertion-free test | No `expect()`, `assert`, or `should` call | Test runs but never asserts |
| Always-passing test | Assertion on a stub that always returns the asserted value | |
| Exception swallowed | `try/catch` in test body without re-throwing or asserting on error | |

### HIGH Anti-Patterns (fix in this PR)
| Anti-Pattern | Detection Signal |
|-------------|-----------------|
| Missing negative test | Zero tests with invalid input or error path coverage |
| Missing boundary test | Numeric/length fields with no min/max/boundary tests |
| God test | Single test function with 5+ assertions on different behaviours |
| Test interdependency | Test reads state created by a different test |
| Hardcoded env data | Production URLs, real user emails, real API keys |

### MEDIUM Anti-Patterns (fix soon)
| Anti-Pattern | Detection Signal |
|-------------|-----------------|
| Magic numbers | Numeric literals with no explanation (not obvious constants) |
| Poor test name | Name doesn't describe the behaviour: `test1`, `testFoo`, `myTest` |
| Missing teardown | Test creates DB rows/files/network stubs without cleanup |
| Over-mocking | Mocking the system under test itself, not just its dependencies |
| Missing AAA separation | Arrange/Act/Assert phases not distinct or labelled |

### LOW Anti-Patterns (fix at convenience)
| Anti-Pattern | Detection Signal |
|-------------|-----------------|
| Verbose setup | 30+ lines of setup that could be a fixture or factory |
| Duplicated setup | Same setup code copy-pasted across 5+ tests |
| Commented-out tests | `// it('should...', () => {` |
| Deep nesting | `describe` blocks nested >3 levels deep |

## Finding Output Format
```
[CRITICAL] src/payment/payment.service.spec.ts:47
Issue: Tautological assertion — the mock return value equals the asserted value.
       This test will pass even if the implementation is completely removed.
Why it matters: The test provides false confidence. A regression here will not be caught.
Fix:
  // Instead of mocking the return and asserting the mock:
  jest.spyOn(paymentGateway, 'charge').mockRejectedValue(new Error('Declined'));
  await expect(service.processPayment(order)).rejects.toThrow('Payment declined');
  // Now the test verifies the SERVICE behaviour, not the mock.
```

## Quality Score Rubric
| Score | Description |
|-------|-------------|
| 9-10 | Excellent — no CRITICAL/HIGH findings, comprehensive coverage, clean code |
| 7-8 | Good — minor issues only, good coverage, maintainable |
| 5-6 | Acceptable — some HIGH issues, coverage gaps, needs attention |
| 3-4 | Poor — multiple HIGH issues or at least one CRITICAL, significant gaps |
| 0-2 | Critical — suite is providing false confidence, major rewrite needed |
