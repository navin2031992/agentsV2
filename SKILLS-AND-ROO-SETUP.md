# Skills & Roo Code — Complete Usage Guide

How to set up Roo Code, activate agents, invoke skills, and get the most out of all 12 slash commands in this workspace.

---

## Table of Contents

1. [What Are Agents vs Skills?](#1-what-are-agents-vs-skills)
2. [One-Time Setup](#2-one-time-setup)
3. [How Roo Code Loads This Workspace](#3-how-roo-code-loads-this-workspace)
4. [Switching Agent Modes](#4-switching-agent-modes)
5. [How to Use Each Skill](#5-how-to-use-each-skill)
   - [Functional QA Skills](#functional-qa-skills)
   - [Performance Skills](#performance-skills)
   - [IntelliMatch Skills](#intellimatch-skills)
6. [Skill Input Template (the pattern that always works)](#6-skill-input-template)
7. [Combining an Agent Mode with a Skill](#7-combining-an-agent-mode-with-a-skill)
8. [Adding a New Skill](#8-adding-a-new-skill)
9. [Editing an Existing Skill or Agent Rule](#9-editing-an-existing-skill-or-agent-rule)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. What Are Agents vs Skills?

| Concept | What it is | Where it lives | How you activate it |
|---------|-----------|----------------|---------------------|
| **Agent (Roo Mode)** | A persistent persona with rules, tone, and tool restrictions that applies to the whole conversation | `.roomodes` + `.roo/rules-{slug}/` | Mode selector dropdown in the Roo panel |
| **Skill** | A structured prompt template that produces a specific deliverable (test cases, load script, rule JSON, etc.) | `skills/{domain}/{skill}.md` | Type `/skill-name` in the chat |

Think of it this way: the **agent** is WHO you are talking to; the **skill** is WHAT you are asking them to produce.

---

## 2. One-Time Setup

### Step 1 — Install Roo Code

Open VS Code, go to Extensions (`Ctrl+Shift+X`), search **Roo Code**, and install the extension by *Roo Veterinary Inc.*

Or via terminal:
```bash
code --install-extension RooVeterinaryInc.roo-cline
```

Verify: a robot icon appears in the VS Code Activity Bar.

---

### Step 2 — Add Your Anthropic API Key

1. Click the Roo icon in the Activity Bar
2. Click the gear icon (Settings) in the Roo panel
3. Set **API Provider** → **Anthropic**
4. Paste your API key from [console.anthropic.com](https://console.anthropic.com)
5. Set **Model**:
   - `claude-sonnet-4-6` — best for everyday use (fast, cost-effective)
   - `claude-opus-4-8` — best for complex architecture or analysis tasks
6. Click **Save**

> Never put your API key in `.roomodes`, `.clinerules`, or any file in this workspace.

---

### Step 3 — Open the Workspace Root

Both config files (`.roomodes` and `.clinerules`) must be at the root of the open folder. Open the `Agents` folder directly:

```
VS Code → File → Open Folder → select  c:\NewInitiatives\Agents
```

Or from a terminal:
```bash
code "c:\NewInitiatives\Agents"
```

Roo Code detects `.roomodes` automatically on folder open. No restart needed.

---

### Step 4 — (Optional) Install Cline for Skill Slash Commands

If you prefer invoking skills via slash commands in Cline rather than typing `/skill-name` in Roo:

```bash
code --install-extension saoudrizwan.claude-dev
```

Cline reads `.clinerules` from the workspace root automatically and registers all skill triggers. Both extensions work independently — you can use both at the same time.

---

## 3. How Roo Code Loads This Workspace

When you open the folder, Roo Code reads these files in order:

```
c:\NewInitiatives\Agents\
│
├── .roomodes                        ← defines the 15 custom agent modes
│
└── .roo\
    ├── rules-qa-functional-tester\
    │   └── 01-qa-rules.md           ← auto-loaded when QA Functional Tester mode is active
    ├── rules-qa-api-tester\
    │   └── 01-api-rules.md
    ├── rules-qa-e2e-tester\
    │   └── 01-e2e-rules.md
    ├── rules-qa-regression-analyzer\
    │   └── 01-regression-rules.md
    ├── rules-qa-test-reviewer\
    │   └── 01-review-rules.md
    ├── rules-perf-load-architect\
    │   └── 01-load-rules.md
    ├── rules-perf-stress-analyzer\
    │   └── 01-stress-rules.md
    ├── rules-perf-bottleneck-hunter\
    │   └── 01-bottleneck-rules.md
    ├── rules-perf-benchmark-engineer\
    │   └── 01-benchmark-rules.md
    ├── rules-perf-capacity-planner\
    │   └── 01-capacity-rules.md
    ├── rules-intellimatch-architect\
    │   └── 01-architect-rules.md
    ├── rules-intellimatch-data-analyst\
    │   └── 01-analyst-rules.md
    ├── rules-intellimatch-rule-engineer\
    │   └── 01-rule-engine-rules.md
    ├── rules-intellimatch-scorer\
    │   └── 01-scorer-rules.md
    └── rules-intellimatch-optimizer\
        └── 01-optimizer-rules.md
```

**Key rule:** The folder name after `rules-` must exactly match the `slug` in `.roomodes`. A mismatch means the rules are silently ignored.

---

## 4. Switching Agent Modes

1. Open the **Roo Code panel** (robot icon in Activity Bar)
2. Click the **mode selector dropdown** at the top of the panel — it shows the currently active mode (e.g. "Code" or "Ask")
3. Scroll to find your agent. Custom agents from this workspace appear grouped:

```
┌─────────────────────────────────────────┐
│  Roo Code                          ⚙️   │
├─────────────────────────────────────────┤
│  Mode: [ QA Functional Tester      ▼ ] │
│                                         │
│  Built-in modes                         │
│    Code / Ask / Architect / Debug       │
│                                         │
│  ── FUNCTIONAL QA ─────────────────     │
│    QA Functional Tester                 │
│    QA API Tester                        │
│    QA E2E Test Architect                │
│    QA Regression Analyzer               │
│    QA Test Quality Reviewer             │
│                                         │
│  ── PERFORMANCE ENGINEERING ────────    │
│    Performance Load Architect           │
│    Performance Stress Analyzer          │
│    Performance Bottleneck Hunter        │
│    Performance Benchmark Engineer       │
│    Performance Capacity Planner         │
│                                         │
│  ── INTELLIMATCH ───────────────────    │
│    IntelliMatch System Architect        │
│    IntelliMatch Data Analyst            │
│    IntelliMatch Rule Engine Engineer    │
│    IntelliMatch Scoring Model Designer  │
│    IntelliMatch Quality Optimizer       │
└─────────────────────────────────────────┘
```

4. Click the agent you want. The persona and rules load immediately for all subsequent messages.

### Quick reference — which agent for which task

| Task | Use this agent |
|------|---------------|
| Write test cases from a user story | `QA Functional Tester` |
| Build API tests (Postman, Karate, REST-assured) | `QA API Tester` |
| Write Playwright or Cypress E2E automation | `QA E2E Test Architect` |
| Find which tests to run after a code change | `QA Regression Analyzer` |
| Audit existing test files for anti-patterns | `QA Test Quality Reviewer` |
| Write a k6 / JMeter / Gatling load script | `Performance Load Architect` |
| Design a stress, spike, or soak test | `Performance Stress Analyzer` |
| Root-cause a slow query, trace, or flamegraph | `Performance Bottleneck Hunter` |
| Build a CI performance regression gate | `Performance Benchmark Engineer` |
| Forecast when infrastructure will hit capacity | `Performance Capacity Planner` |
| Design a matching pipeline architecture | `IntelliMatch System Architect` |
| Analyse match quality KPIs or A/B test results | `IntelliMatch Data Analyst` |
| Convert a business rule to JSON rule schema | `IntelliMatch Rule Engine Engineer` |
| Train, evaluate, or deploy a scoring model | `IntelliMatch Scoring Model Designer` |
| Run match quality experiments and weight tuning | `IntelliMatch Quality Optimizer` |

---

## 5. How to Use Each Skill

Skills are invoked by typing the trigger as the **first line** of a message. Always follow the trigger with context — the more you provide, the better the output.

---

### Functional QA Skills

#### `/generate-test-cases`
Converts a requirement, user story, or acceptance criteria into Gherkin scenarios and a Markdown test table.

**Skill file:** [skills/functional-testing/generate-test-cases.md](skills/functional-testing/generate-test-cases.md)

**What it produces:**
- Gherkin `.feature` file with happy path, boundary, negative, and error scenarios
- Markdown test case table (ID | Title | Pre-condition | Steps | Expected Result | Priority | Req ID)
- Test data specification

**Minimum context to provide:**
```
/generate-test-cases

Requirement / User Story:
<paste your requirement or AC text here>

System under test: <e.g. Checkout Service>
Test framework: <e.g. Gherkin / Jest / Pytest>
Existing test ID prefix: <e.g. TC-100 so new cases start at TC-101>
```

**Example:**
```
/generate-test-cases

User story REQ-55:
As a premium member I want to apply a discount code at checkout
so that I receive 15% off my total order.

AC-1: Discount code field is visible on the checkout page
AC-2: Valid code "PREMIUM15" applies 15% off the subtotal
AC-3: Expired codes return error "This code has expired"
AC-4: Codes cannot be stacked — applying a second code replaces the first

System: E-commerce checkout (Node.js / React)
Framework: Gherkin
Existing test ID prefix: TC-200
```

---

#### `/analyze-test-coverage`
Finds gaps between your existing tests and your documented requirements.

**Skill file:** [skills/functional-testing/analyze-test-coverage.md](skills/functional-testing/analyze-test-coverage.md)

**What it produces:**
- Coverage matrix (requirement → test mapping)
- List of requirements with no test coverage (CRITICAL gaps)
- List of requirements with partial coverage
- Risk-ranked list of test cases to write

**Minimum context to provide:**
```
/analyze-test-coverage

Requirements to cover:
<paste requirement IDs and descriptions>

Existing test files / test cases:
<paste file contents or test names>
```

---

#### `/create-test-plan`
Generates a full test strategy document for a feature or release.

**Skill file:** [skills/functional-testing/create-test-plan.md](skills/functional-testing/create-test-plan.md)

**What it produces:**
- Scope and out-of-scope definition
- Test types and coverage targets per type
- Entry / exit criteria
- Test data and environment requirements
- Risk register with mitigation
- Schedule and sign-off section

**Minimum context to provide:**
```
/create-test-plan

Feature / Release name: <name>
What is being delivered: <brief description>
Tech stack: <backend, frontend, DB>
Target release date: <date>
Regression scope: <full / partial — state what to include>
```

---

#### `/review-test-quality`
Audits test code for anti-patterns, false confidence, and coverage gaps.

**Skill file:** [skills/functional-testing/review-test-quality.md](skills/functional-testing/review-test-quality.md)

**What it produces:**
- Severity-ranked findings (CRITICAL / HIGH / MEDIUM / LOW)
- Refactored code examples for all CRITICAL and HIGH findings
- Coverage quality score (0-10)
- Top 3 improvement recommendations

**Minimum context to provide:**
```
/review-test-quality

Framework: <Jest / Pytest / JUnit / RSpec>
System under test: <what the tests cover>
Include refactored examples: yes

<paste the test file(s) here>
```

---

### Performance Skills

#### `/generate-load-script`
Builds a complete, executable load test script with all four scenario types.

**Skill file:** [skills/performance-testing/generate-load-script.md](skills/performance-testing/generate-load-script.md)

**What it produces:**
- k6 / JMeter / Gatling script with baseline, load, stress, and endurance scenarios
- Thresholds configuration embedded in the script
- Test data CSV template (minimum 1000-row structure)
- Exact CLI run commands

**Minimum context to provide:**
```
/generate-load-script

System: <name>
Tool: k6  (or jmeter / gatling / locust)

NFRs:
  Target RPS: <number>
  P95 latency SLA: <ms>
  Max error rate: <%>

Endpoints:
  <METHOD> <path> — <% of traffic> — <auth: Bearer / API key / none>
  <METHOD> <path> — <% of traffic>

Auth mechanism: <Bearer token / API key / OAuth2 client credentials>
Environment base URL: <https://staging.example.com>
```

---

#### `/analyze-perf-report`
Interprets raw test results and produces a pass/fail verdict against NFRs.

**Skill file:** [skills/performance-testing/analyze-perf-report.md](skills/performance-testing/analyze-perf-report.md)

**What it produces:**
- NFR verdict table (PASS / FAIL per threshold)
- Latency percentile table (P50, P75, P90, P95, P99)
- Error rate and error type breakdown
- Observations and prioritised recommendations

**Minimum context to provide:**
```
/analyze-perf-report

Tool used: k6  (or JMeter / Gatling)
NFRs being tested against:
  P95 latency SLA: <ms>
  Target RPS: <number>
  Max error rate: <%>

Results:
<paste k6 JSON summary, JTL file content, or Gatling log here>
```

---

#### `/find-bottlenecks`
Root-cause analysis from profiling data, APM traces, slow logs, or flamegraphs.

**Skill file:** [skills/performance-testing/find-bottlenecks.md](skills/performance-testing/find-bottlenecks.md)

**What it produces:**
- Ranked bottleneck findings in `BOTTLENECK #N [P<severity>]` format
- Root cause explanation per finding
- Specific code or config fix (not generic advice)
- Verification: before/after metric and test command

**Minimum context to provide:**
```
/find-bottlenecks

Symptom: <which operation is slow, how slow, under what conditions>
Tech stack: <language, framework, database, cache, broker>
Is this a regression? <yes/no — if yes, what changed and when>

Evidence (paste one or more):
  - APM trace spans
  - EXPLAIN ANALYZE output
  - Flamegraph hot path description
  - Thread dump / heap dump
  - Slow query log
```

---

#### `/create-perf-plan`
Generates a complete performance test strategy document for a system or release.

**Skill file:** [skills/performance-testing/create-perf-plan.md](skills/performance-testing/create-perf-plan.md)

**What it produces:**
- NFR definitions (if not provided, proposed defaults to review)
- Test scope and out-of-scope list
- Test types: load, stress, endurance, spike, benchmark
- Environment and data preparation requirements
- Schedule and entry/exit criteria
- Risk and mitigation register

**Minimum context to provide:**
```
/create-perf-plan

System name: <name>
What is being released: <brief description>
Current production traffic: <RPS range, peak hours>
Known NFRs: <or write "propose NFRs based on the system description">
Test environment available: <yes/no — URL if yes>
Timeline: release date <date>, perf testing must complete by <date>
```

---

### IntelliMatch Skills

#### `/design-match-pipeline`
Designs the architecture of an intelligent matching system end-to-end.

**Skill file:** [skills/intellimatch/design-match-pipeline.md](skills/intellimatch/design-match-pipeline.md)

**What it produces:**
- Mermaid pipeline diagram (retrieval → filtering → ranking → explanation)
- Technology selection table with justification
- API contract for the match request/response
- Architecture Decision Record (ADR)
- Architecture Review Checklist with pass/fail

**Minimum context to provide:**
```
/design-match-pipeline

Matching domain: <jobs / people / products / services / mentor-mentee / other>
Scale: <e.g. 500K candidates × 25K requestors daily>
Latency requirement: <real-time <200ms / near-real-time <5s / batch>
Explainability needed: <yes — users see why / no>
Fairness constraints: <protected attributes that must not drive outcomes, or "none">
```

---

#### `/evaluate-match-quality`
Analyses match event data and produces a KPI scorecard with recommendations.

**Skill file:** [skills/intellimatch/evaluate-match-quality.md](skills/intellimatch/evaluate-match-quality.md)

**What it produces:**
- KPI scorecard with all 7 standard metrics computed
- Segment breakdown (by cohort, time, or model version)
- A/B test significance analysis (if two variants provided)
- Executive summary (3-5 bullets)
- Ranked recommendations with effort estimate

**Minimum context to provide:**
```
/evaluate-match-quality

Data source: <table name / export file / paste of aggregate data>
Time range: <start date> to <end date>
Segment by: <cohort / user type / model version / none>
Sample sizes: <N per segment>

Metric values (paste or describe):
  Impressions: <N>
  Views: <N>
  Accepts: <N>
  Mutual accepts: <N>
  Rejects: <N>
```

---

#### `/build-match-rules`
Converts plain-English business rules into the IntelliMatch JSON rule schema with unit tests.

**Skill file:** [skills/intellimatch/build-match-rules.md](skills/intellimatch/build-match-rules.md)

**What it produces:**
- JSON rule definition in the standard schema
- Compound condition JSON (if multiple conditions)
- Unit test suite (fires / does not fire / boundary value)
- Impact assessment (estimated % of candidate pairs affected)
- Deployment checklist

**Minimum context to provide:**
```
/build-match-rules

Rule description (plain English):
<describe the business rule clearly>

Rule type: HARD_FILTER (exclude matches)  OR  SOFT_SCORE (boost/penalise score)
Matching domain: <e.g. job-matching / mentor-matching>
Rule ID to assign: rule-<NNN>

Fields available on the candidate pair at evaluation time:
  - <field_name>: <data type and description>
  - <field_name>: <data type and description>

If SOFT_SCORE — desired score delta: <+0.0 to +1.0 for boost, -0.0 to -1.0 for penalty>
```

---

#### `/optimize-match-weights`
Designs A/B experiments and offline simulations to improve match quality metrics.

**Skill file:** [skills/intellimatch/optimize-match-weights.md](skills/intellimatch/optimize-match-weights.md)

**What it produces:**
- Stated hypothesis in the required format
- Required sample size (power analysis)
- A/B experiment design brief
- Guardrail metric lock values
- Decision criteria (defined before seeing results)
- Optimisation Experiment Report template (filled in once results are provided)

**Minimum context to provide:**
```
/optimize-match-weights

Metric to improve: <e.g. View-to-Accept Rate>
Current value: <e.g. 18.3%>
Hypothesis: <what change you want to make and why you think it will help>
Minimum detectable effect: <e.g. +2 percentage points>

Guardrail metrics (must not regress):
  - <metric name>: floor = <value>

Current factor weights (if known):
  skills_overlap_pct: 0.30
  location_distance_km: 0.20
  <other factors>: <weight>

Experiment system available: <LaunchDarkly / in-house / split.io>
```

---

## 6. Skill Input Template

Use this pattern every time for consistent, high-quality output:

```
/<skill-trigger>

[Your requirement / data / code / description — be specific]

Context:
  - Tech stack: <language, framework, DB>
  - Test framework: <Jest / Pytest / Playwright / k6 / etc.>
  - Output format: <Gherkin / Markdown / JSON / TypeScript / etc.>
  - Constraints: <e.g. "must use Playwright not Cypress", "k6 only, no JMeter">
  - Environment: <staging URL, auth mechanism>
```

The more context you provide after the trigger, the less the agent needs to ask back. For complex inputs, paste the actual data (OpenAPI spec, test file, results JSON, APM trace) directly into the message.

---

## 7. Combining an Agent Mode with a Skill

The best results come from selecting the right agent mode first, then invoking a skill within that conversation. The agent's persona enforces quality standards; the skill structures the output.

### Pattern A — Agent + skill in one message

```
[Switch Roo mode to: QA Functional Tester]

/generate-test-cases

User story AC-12: Premium users who spend over £200 in a single order
receive free next-day delivery.

System: UK e-commerce checkout (Python/Django)
Format: Gherkin
```

### Pattern B — Multi-step workflow across agents

```
Step 1 — Switch to: Performance Load Architect
  /create-perf-plan "Payments API v3.0 Release"
  → Saves the plan output

Step 2 — Stay in: Performance Load Architect
  /generate-load-script
  [Paste the NFRs from the plan above]
  → Get the k6 script

Step 3 — Run k6 outside VS Code, paste results back

Step 4 — Switch to: Performance Bottleneck Hunter
  /find-bottlenecks
  [Paste the k6 results + APM trace]
  → Get root cause + fix
```

### Pattern C — QA full-pipeline workflow

```
Step 1 — QA Functional Tester: /create-test-plan "User Registration"
Step 2 — QA Functional Tester: /generate-test-cases [each AC]
Step 3 — QA API Tester:        write Postman tests for /auth/register
Step 4 — QA E2E Test Architect: write Playwright test for the full journey
Step 5 — QA Test Quality Reviewer: /review-test-quality [all generated tests]
```

---

## 8. Adding a New Skill

### Step 1 — Create the skill file

Create a `.md` file in the appropriate `skills/` subfolder:

```
skills/
├── functional-testing/    ← for QA-related skills
├── performance-testing/   ← for performance skills
└── intellimatch/          ← for matching system skills
```

Use this frontmatter format at the top of the file:

```markdown
---
skill: my-new-skill
domain: functional-testing
trigger: /my-new-skill
version: 1.0.0
description: >
  One sentence describing what this skill produces.
---

# Skill: My New Skill

## Invocation
\```
/my-new-skill <brief args>
\```

## What This Skill Produces
1. ...
2. ...

## Required Context (ask if not provided)
- ...

## Output Format
\```
<example output structure>
\```

## Quality Gate
- [ ] Check 1
- [ ] Check 2
```

### Step 2 — Register in `.clinerules`

Open `.clinerules` and add the trigger to the **Skills Available** section under the appropriate domain:

```
/my-new-skill — one-line description of what it produces
```

### Step 3 — Done

No reload needed. The skill is available immediately on the next Cline message or Roo conversation.

---

## 9. Editing an Existing Skill or Agent Rule

### To change a skill's output format or template

Open the skill file directly and edit the **Output Format** or template section. Changes take effect on the next invocation.

| Skill | File path |
|-------|-----------|
| `/generate-test-cases` | [skills/functional-testing/generate-test-cases.md](skills/functional-testing/generate-test-cases.md) |
| `/analyze-test-coverage` | [skills/functional-testing/analyze-test-coverage.md](skills/functional-testing/analyze-test-coverage.md) |
| `/create-test-plan` | [skills/functional-testing/create-test-plan.md](skills/functional-testing/create-test-plan.md) |
| `/review-test-quality` | [skills/functional-testing/review-test-quality.md](skills/functional-testing/review-test-quality.md) |
| `/generate-load-script` | [skills/performance-testing/generate-load-script.md](skills/performance-testing/generate-load-script.md) |
| `/analyze-perf-report` | [skills/performance-testing/analyze-perf-report.md](skills/performance-testing/analyze-perf-report.md) |
| `/find-bottlenecks` | [skills/performance-testing/find-bottlenecks.md](skills/performance-testing/find-bottlenecks.md) |
| `/create-perf-plan` | [skills/performance-testing/create-perf-plan.md](skills/performance-testing/create-perf-plan.md) |
| `/design-match-pipeline` | [skills/intellimatch/design-match-pipeline.md](skills/intellimatch/design-match-pipeline.md) |
| `/evaluate-match-quality` | [skills/intellimatch/evaluate-match-quality.md](skills/intellimatch/evaluate-match-quality.md) |
| `/build-match-rules` | [skills/intellimatch/build-match-rules.md](skills/intellimatch/build-match-rules.md) |
| `/optimize-match-weights` | [skills/intellimatch/optimize-match-weights.md](skills/intellimatch/optimize-match-weights.md) |

### To change an agent's behaviour or output standards

Open the agent's rules file and edit the relevant section:

| Agent | Rules file |
|-------|-----------|
| `qa-functional-tester` | [.roo/rules-qa-functional-tester/01-qa-rules.md](.roo/rules-qa-functional-tester/01-qa-rules.md) |
| `qa-api-tester` | [.roo/rules-qa-api-tester/01-api-rules.md](.roo/rules-qa-api-tester/01-api-rules.md) |
| `qa-e2e-tester` | [.roo/rules-qa-e2e-tester/01-e2e-rules.md](.roo/rules-qa-e2e-tester/01-e2e-rules.md) |
| `qa-regression-analyzer` | [.roo/rules-qa-regression-analyzer/01-regression-rules.md](.roo/rules-qa-regression-analyzer/01-regression-rules.md) |
| `qa-test-reviewer` | [.roo/rules-qa-test-reviewer/01-review-rules.md](.roo/rules-qa-test-reviewer/01-review-rules.md) |
| `perf-load-architect` | [.roo/rules-perf-load-architect/01-load-rules.md](.roo/rules-perf-load-architect/01-load-rules.md) |
| `perf-stress-analyzer` | [.roo/rules-perf-stress-analyzer/01-stress-rules.md](.roo/rules-perf-stress-analyzer/01-stress-rules.md) |
| `perf-bottleneck-hunter` | [.roo/rules-perf-bottleneck-hunter/01-bottleneck-rules.md](.roo/rules-perf-bottleneck-hunter/01-bottleneck-rules.md) |
| `perf-benchmark-engineer` | [.roo/rules-perf-benchmark-engineer/01-benchmark-rules.md](.roo/rules-perf-benchmark-engineer/01-benchmark-rules.md) |
| `perf-capacity-planner` | [.roo/rules-perf-capacity-planner/01-capacity-rules.md](.roo/rules-perf-capacity-planner/01-capacity-rules.md) |
| `intellimatch-architect` | [.roo/rules-intellimatch-architect/01-architect-rules.md](.roo/rules-intellimatch-architect/01-architect-rules.md) |
| `intellimatch-data-analyst` | [.roo/rules-intellimatch-data-analyst/01-analyst-rules.md](.roo/rules-intellimatch-data-analyst/01-analyst-rules.md) |
| `intellimatch-rule-engineer` | [.roo/rules-intellimatch-rule-engineer/01-rule-engine-rules.md](.roo/rules-intellimatch-rule-engineer/01-rule-engine-rules.md) |
| `intellimatch-scorer` | [.roo/rules-intellimatch-scorer/01-scorer-rules.md](.roo/rules-intellimatch-scorer/01-scorer-rules.md) |
| `intellimatch-optimizer` | [.roo/rules-intellimatch-optimizer/01-optimizer-rules.md](.roo/rules-intellimatch-optimizer/01-optimizer-rules.md) |

---

## 10. Troubleshooting

### Custom agent modes not appearing in the Roo mode selector

**Cause:** `.roomodes` is not at the workspace root, or contains invalid JSON.

**Fix:**
1. Confirm `.roomodes` is at `c:\NewInitiatives\Agents\.roomodes` (workspace root)
2. Validate the JSON:
   ```bash
   node -e "JSON.parse(require('fs').readFileSync('.roomodes','utf8')); console.log('OK')"
   ```
3. Open Roo Settings → Custom Modes — it should show a count of 15 modes

---

### Agent rules not being applied (agent behaves like default "Code" mode)

**Cause:** The `.roo/rules-{slug}/` folder name doesn't match the mode's slug in `.roomodes`.

**Fix:** Compare the slug in `.roomodes` to the folder name exactly — they must be identical, including capitalisation.

```
slug: "qa-functional-tester"   →   folder: .roo/rules-qa-functional-tester/
slug: "perf-load-architect"    →   folder: .roo/rules-perf-load-architect/
```

---

### Skill trigger not activating the skill (getting a generic response)

**Cause:** The trigger was not on the first line, `.clinerules` is not loaded, or using Roo without the skills being registered there.

**Fix:**
1. Put the trigger on the **very first line** with no leading text or spaces
2. If using Cline: confirm the `.clinerules` badge is visible in the Cline panel
3. If using Roo: skills work because the mode rules describe the expected skill outputs — make sure the correct agent mode is active before invoking the skill

---

### Output is in the wrong format or framework

**Cause:** The agent defaulted to its built-in default (e.g. Playwright, k6, Gherkin).

**Fix:** Explicitly state the framework in your message:

```
/generate-test-cases

Framework: Cypress (TypeScript)   ← add this line
Assertion library: Chai

[requirement here]
```

Agents always honour explicit framework instructions over their defaults.

---

### API errors or the agent stops mid-response

**Cause:** Token limit reached, rate limit hit, or network timeout.

**Fix:**
1. Break large requests into smaller ones — e.g. generate tests per AC, not all ACs at once
2. For very long outputs (full k6 scripts, complete test plans), use `claude-opus-4-8`
3. If rate-limited, wait 60 seconds and retry

---

### `.clinerules` not detected by Cline

**Cause:** Workspace was opened at the wrong folder level, or Cline needs a refresh.

**Fix:**
1. Use **File → Open Folder** and select the `Agents` folder directly (not a parent or subfolder)
2. Click the refresh button in the Cline panel header
3. Cline settings → confirm **Project Rules Path** points to `.clinerules` in the workspace root
