---
skill: generate-test-cases
domain: functional-testing
trigger: /generate-test-cases
version: 1.0.0
description: >
  Generate comprehensive functional test cases from a requirement, user story,
  or acceptance criteria. Produces Gherkin .feature file and/or a structured
  Markdown table with full coverage (happy path, boundaries, negatives, errors).
---

# Skill: Generate Test Cases

## Invocation
```
/generate-test-cases <requirement or user story>
```
Or paste the requirement text into the conversation after invoking.

## What This Skill Produces
1. **Gherkin `.feature` file** — BDD scenarios ready for Cucumber/SpecFlow/Behave
2. **Markdown test case table** — for test management tools (Jira, TestRail, Zephyr)
3. **Test data specification** — what data must exist in the environment before running

## Input Prompt Template
When invoked, ask the user for (if not already provided):
- The requirement / user story / acceptance criteria text
- The system or component being tested
- The test framework (to match output format: Gherkin, Jest describe blocks, Pytest, JUnit, etc.)
- Any existing test IDs so new cases can be numbered sequentially

## Coverage Matrix (applied to every requirement)

| Category | Minimum Tests | Description |
|----------|--------------|-------------|
| Happy Path | 1 per flow | Primary success scenario with valid data |
| Boundary Values | 2 per numeric/length field | Min, max, min-1, max+1 |
| Negative Input | 1 per required field | Missing, null, wrong type |
| Error Handling | 1 per error state | System response to invalid/error conditions |
| Edge Cases | As discovered | Empty collections, concurrent access, timeout |

## Output: Gherkin Format
```gherkin
Feature: <Feature Name>
  As a <role>
  I want to <action>
  So that <benefit>

  Background:
    Given <common pre-conditions>

  @P0 @happy-path @REQ-<id>
  Scenario: <happy path description>
    Given <context>
    When <user action>
    Then <expected outcome>
    And <secondary assertion>

  @P1 @boundary @REQ-<id>
  Scenario Outline: <boundary description>
    Given <context>
    When the user provides <field> as "<value>"
    Then <expected outcome>

    Examples:
      | field | value | expected |
      | ...   | ...   | ...      |

  @P1 @negative @REQ-<id>
  Scenario: <negative case description>
    Given <context>
    When <invalid action>
    Then the system returns error "<error message>"
    And the error code is <code>
```

## Output: Markdown Table Format
| ID | Title | Pre-condition | Test Steps | Expected Result | Priority | Req ID |
|----|-------|--------------|-----------|-----------------|----------|--------|
| TC-001 | ... | ... | 1. ...<br>2. ... | ... | P0 | REQ-X |

## Quality Gate
Before finalising, verify:
- [ ] Every acceptance criterion maps to at least one test case
- [ ] All boundary values are covered
- [ ] At least one negative test per required field
- [ ] Test data requirements are documented
- [ ] Tags include priority AND requirement reference
