# Setup & Usage Guide

Step-by-step instructions for installing, configuring, and using the AI agents and skills in VS Code with Roo Code and Cline.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install the Extensions](#2-install-the-extensions)
3. [Configure Your API Key](#3-configure-your-api-key)
4. [Open the Workspace](#4-open-the-workspace)
5. [Using Roo Code — Custom Agents](#5-using-roo-code--custom-agents)
6. [Using Cline — Skill Triggers](#6-using-cline--skill-triggers)
7. [Skill-by-Skill Usage Guide](#7-skill-by-skill-usage-guide)
8. [Combining Agents and Skills](#8-combining-agents-and-skills)
9. [Customising Agents and Skills](#9-customising-agents-and-skills)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Prerequisites

| Requirement | Minimum Version | Notes |
|-------------|----------------|-------|
| VS Code | 1.85.0 | Download from [code.visualstudio.com](https://code.visualstudio.com) |
| Anthropic API Key | — | Get one at [console.anthropic.com](https://console.anthropic.com) |
| Node.js (optional) | 18+ | Only needed if you want to run generated k6 scripts locally |
| k6 (optional) | Latest | Only needed for performance test execution |

---

## 2. Install the Extensions

### Roo Code

Roo Code is the primary plugin for custom agent modes. The `.roomodes` file in this workspace defines 15 specialist agents that Roo loads automatically.

**Method A — VS Code Marketplace (easiest)**
1. Open VS Code
2. Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac) to open Extensions
3. Search for **Roo Code**
4. Click **Install** on the extension by *Roo Veterinary Inc.*

**Method B — Command line**
```bash
code --install-extension RooVeterinaryInc.roo-cline
```

**Verify installation:**
- A robot/bee icon should appear in the VS Code Activity Bar (left sidebar)
- Click it to open the Roo Code panel

---

### Cline

Cline reads the `.clinerules` file and gives you the skill slash-command system. It is also a capable standalone AI coding assistant.

**Method A — VS Code Marketplace**
1. Press `Ctrl+Shift+X`
2. Search for **Cline**
3. Click **Install** on the extension by *Saoud Rizwan*

**Method B — Command line**
```bash
code --install-extension saoudrizwan.claude-dev
```

**Verify installation:**
- A Cline icon appears in the Activity Bar
- Click it to open the Cline chat panel

> You can use **both extensions simultaneously** — they operate independently and read different config files.

---

## 3. Configure Your API Key

Both extensions need an Anthropic API key to call Claude.

### In Roo Code
1. Click the Roo icon in the Activity Bar
2. Click the **gear icon** (Settings) in the Roo panel
3. Select **API Provider** → **Anthropic**
4. Paste your API key into the **Anthropic API Key** field
5. Select model: **claude-sonnet-4-6** (recommended) or **claude-opus-4-8** for complex tasks
6. Click **Save**

### In Cline
1. Click the Cline icon in the Activity Bar
2. The setup wizard will prompt for an API key on first launch
3. Select **Anthropic** as the provider
4. Paste your API key
5. Select model: **claude-sonnet-4-6**
6. Click **Save Settings**

> **Security note:** API keys are stored in VS Code's secure credential storage. Never paste them into `.clinerules`, `.roomodes`, or any file in this workspace.

---

## 4. Open the Workspace

Open the `Agents` folder as a VS Code workspace — both extensions detect the config files automatically when the folder is opened as the workspace root.

```
File → Open Folder → select  c:\NewInitiatives\Agents
```

Or from the terminal:
```bash
code "c:\NewInitiatives\Agents"
```

**What happens automatically:**
- Roo Code detects `.roomodes` and loads all 15 custom agent modes
- Roo Code detects `.roo/rules-{slug}/` folders and loads per-mode rules
- Cline detects `.clinerules` and applies the project rules to every conversation

You do not need to restart VS Code or reload the window.

---

## 5. Using Roo Code — Custom Agents

### Selecting an Agent Mode

1. Click the **Roo icon** in the Activity Bar to open the Roo panel
2. At the top of the panel, click the **mode selector dropdown** (it shows the current mode name, e.g. "Code")
3. Scroll to find any of the 15 custom agents from this workspace:
   - QA agents start with **QA ...**
   - Performance agents start with **Performance ...**
   - IntelliMatch agents start with **IntelliMatch ...**
4. Click the agent you want to activate

The mode selector shows the active agent name. The agent's persona, tool restrictions, and rules are applied to all messages in that session.

### Mode Selector Reference

```
┌─────────────────────────────────────────┐
│  Roo Code                          ⚙️   │
├─────────────────────────────────────────┤
│  Mode: [QA Functional Tester      ▼]   │
│                                         │
│  ┌── FUNCTIONAL QA ──────────────────┐ │
│  │  QA Functional Tester             │ │
│  │  QA API Tester                    │ │
│  │  QA E2E Test Architect            │ │
│  │  QA Regression Analyzer           │ │
│  │  QA Test Quality Reviewer         │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌── PERFORMANCE ENGINEERING ────────┐ │
│  │  Performance Load Architect       │ │
│  │  Performance Stress Analyzer      │ │
│  │  Performance Bottleneck Hunter    │ │
│  │  Performance Benchmark Engineer   │ │
│  │  Performance Capacity Planner     │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌── INTELLIMATCH ────────────────────┐ │
│  │  IntelliMatch System Architect    │ │
│  │  IntelliMatch Data Analyst        │ │
│  │  IntelliMatch Rule Engine Engineer│ │
│  │  IntelliMatch Scoring Model ...   │ │
│  │  IntelliMatch Quality Optimizer   │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### Example: Generate Test Cases with Roo

1. Switch mode to **QA Functional Tester**
2. Type in the chat:
   ```
   Here is the user story I need to test:

   AS A registered customer
   I WANT TO reset my password using my email address
   SO THAT I can regain access to my account

   Acceptance Criteria:
   - AC1: User receives a reset email within 60 seconds
   - AC2: Reset link expires after 24 hours
   - AC3: User cannot reuse the last 3 passwords
   - AC4: Account is locked after 3 failed reset attempts in 1 hour

   Please generate full test coverage in Gherkin format.
   ```
3. The agent generates a `.feature` file with happy path, boundary, negative, and error test cases — all tagged and traced to AC1–AC4

### Example: Analyse a Bottleneck with Roo

1. Switch mode to **Performance Bottleneck Hunter**
2. Paste your APM trace or slow query log:
   ```
   /find-bottlenecks

   Here is the slow query log from production:

   # Query_time: 4.231  Lock_time: 0.001  Rows_examined: 847293
   SELECT * FROM orders o
   JOIN order_items oi ON o.id = oi.order_id
   WHERE o.customer_id = 12345
   ORDER BY o.created_at DESC;
   ```
3. The agent classifies the bottleneck, explains the root cause, and provides the specific `CREATE INDEX` statement and an `EXPLAIN` verification step

---

## 6. Using Cline — Skill Triggers

### How Skills Work in Cline

When you open this workspace, Cline reads `.clinerules` automatically. The rules file registers the skill slash commands and sets domain-specific personas. You invoke a skill by typing its trigger at the start of a message.

### Starting a Skill

1. Click the **Cline icon** in the Activity Bar
2. Verify the workspace project rules are loaded (Cline shows a notice if `.clinerules` is detected)
3. Type the skill trigger followed by your context:

```
/generate-test-cases

User Story: As a job seeker I want to save a job posting so that I can apply later.

Acceptance Criteria:
- AC1: Save button is visible on every job card
- AC2: Saved jobs appear in "My Saved Jobs" tab
- AC3: User can unsave a job
- AC4: Maximum 500 saved jobs per account
```

4. Cline reads the skill definition from `skills/functional-testing/generate-test-cases.md` (via `.clinerules`) and activates the full skill prompt

### Skill Trigger Reference

| Type in chat... | To activate... |
|----------------|----------------|
| `/generate-test-cases` | QA: Generate Gherkin + Markdown test cases |
| `/analyze-test-coverage` | QA: Find gaps in an existing test suite |
| `/create-test-plan` | QA: Generate a test strategy document |
| `/review-test-quality` | QA: Audit test code for anti-patterns |
| `/generate-load-script` | Perf: Generate k6/JMeter/Gatling script |
| `/analyze-perf-report` | Perf: Interpret test results, produce findings |
| `/find-bottlenecks` | Perf: Root-cause analysis from profiling data |
| `/create-perf-plan` | Perf: Full performance test strategy |
| `/design-match-pipeline` | IntelliMatch: Pipeline architecture + API contract |
| `/evaluate-match-quality` | IntelliMatch: KPI scorecard + segment analysis |
| `/build-match-rules` | IntelliMatch: JSON rule schema + unit tests |
| `/optimize-match-weights` | IntelliMatch: A/B experiment design + analysis |

### Adding Context to a Skill

Skills work best when you provide context after the trigger. Use this pattern:

```
/<skill-trigger>

[Paste your requirement / code / data / description here]

Additional context:
- Tech stack: <your stack>
- Framework: <your test framework>
- Any constraints: <e.g. "use Jest, not Mocha">
```

---

## 7. Skill-by-Skill Usage Guide

### `/generate-test-cases`
**Best for:** Converting requirements or user stories into executable test cases

```
/generate-test-cases

Requirement: The checkout total must apply a 10% discount when the cart
value exceeds £100 and the customer has a "PREMIUM" account tier.
The discount must not apply to items in the "Electronics" category.

Stack: TypeScript, Jest
Format: Gherkin preferred
```

**What you get:** A `.feature` file with 6-8 scenarios covering happy path, boundary values (exactly £100, £99.99, £100.01), negative cases (non-premium user, electronics category), and combined edge cases.

---

### `/analyze-test-coverage`
**Best for:** Finding gaps before a release or PR review

```
/analyze-test-coverage

Here are the test files for our payments module:
[paste file contents or file paths]

These are the requirements they should cover:
REQ-101: Stripe payment processing
REQ-102: PayPal fallback
REQ-103: Refund workflow
REQ-104: Declined card handling
```

**What you get:** A coverage matrix showing which requirements are covered, partially covered, or missing — with a prioritised list of test cases to write.

---

### `/generate-load-script`
**Best for:** Building a load test script before a release

```
/generate-load-script

System: Order Management API
NFRs:
  - 500 RPS at peak
  - P95 latency < 300ms
  - Error rate < 0.5%

Endpoints to test:
  POST /api/orders (create order) — 40% of traffic
  GET  /api/orders/{id}           — 50% of traffic
  GET  /api/orders?status=pending — 10% of traffic

Auth: Bearer token (OAuth2 client credentials)
Tool: k6
```

**What you get:** A complete k6 script with all four scenarios (baseline, load, stress, endurance), thresholds, parameterisation, and run commands.

---

### `/build-match-rules`
**Best for:** Implementing a new business constraint in the matching system

```
/build-match-rules

Rule: A mentor should not be matched to a mentee if they work at the same company.
This is a hard requirement — the match must be completely excluded.

Domain: mentor-to-mentee matching
Available fields on the candidate pair:
  - mentor.employer_name (string)
  - mentee.employer_name (string)
  - mentor.employer_id (UUID)
  - mentee.employer_id (UUID)
```

**What you get:** A JSON hard-filter rule definition with compound condition (checks both employer_id for accuracy and employer_name as fallback), plus three unit test cases.

---

### `/find-bottlenecks`
**Best for:** Investigating a slow endpoint or operation

```
/find-bottlenecks

Our /api/search endpoint is taking 3-4 seconds. Here is the output
from EXPLAIN ANALYZE on the main query:

Seq Scan on products  (cost=0.00..45231.00 rows=1847293 width=284)
  Filter: ((to_tsvector('english', description) @@ to_tsquery('laptop')))
  Rows Removed by Filter: 1847189
Planning Time: 2.3 ms
Execution Time: 3847.2 ms
```

**What you get:** A classified bottleneck finding (Missing full-text index), root cause explanation, the specific `CREATE INDEX USING GIN` fix, and a `EXPLAIN ANALYZE` re-run to verify.

---

## 8. Combining Agents and Skills

The most powerful pattern is to **select the right Roo agent mode, then invoke a skill within that conversation**. The agent's persona and the skill's structured output format reinforce each other.

### Example: Full QA workflow for a new feature

```
Step 1 — Switch to: QA Functional Tester
         /create-test-plan "User Registration Feature"
         → Get the test plan document

Step 2 — Stay in: QA Functional Tester
         /generate-test-cases [paste each acceptance criterion]
         → Get Gherkin scenarios for each criterion

Step 3 — Switch to: QA API Tester
         "Now generate Postman collection tests for these registration endpoints:
          POST /auth/register, POST /auth/verify-email, POST /auth/resend-verification"
         → Get API test collection

Step 4 — Switch to: QA E2E Test Architect
         "Create a Playwright test for the end-to-end registration user journey"
         → Get POM-based E2E test file

Step 5 — Switch to: QA Test Quality Reviewer
         /review-test-quality [paste the generated tests back]
         → Get a quality audit of your own generated tests
```

### Example: Performance investigation workflow

```
Step 1 — Switch to: Performance Load Architect
         /create-perf-plan "Checkout Service v2.0"
         → Get the strategy document with NFRs

Step 2 — Stay in: Performance Load Architect
         /generate-load-script [paste the NFRs from Step 1]
         → Get the k6 script

Step 3 — Run the script (outside VS Code): k6 run script.js --out json=results.json

Step 4 — Switch to: Performance Stress Analyzer
         /analyze-perf-report [paste results.json content]
         → Get the findings report

Step 5 — If failures found, switch to: Performance Bottleneck Hunter
         /find-bottlenecks [paste the APM trace or slow queries]
         → Get root cause + fixes
```

---

## 9. Customising Agents and Skills

### Adding a New Agent Mode

Open [.roomodes](.roomodes) and add a new entry to the `customModes` array:

```json
{
  "slug": "my-custom-agent",
  "name": "My Custom Agent",
  "roleDefinition": "You are a specialist in...",
  "customInstructions": "ALWAYS:\n- ...\n- ...",
  "groups": ["read", "edit", "command"]
}
```

Then create a rules folder:
```
.roo/rules-my-custom-agent/01-rules.md
```

Roo picks up the new mode immediately — no reload needed.

### Editing a Skill

Open the skill file you want to change (e.g. [skills/functional-testing/generate-test-cases.md](skills/functional-testing/generate-test-cases.md)) and edit the template, coverage matrix, or output format section. The change takes effect on the next invocation.

### Adding a New Skill

1. Create a new `.md` file in the appropriate `skills/` subfolder
2. Follow the frontmatter format:
   ```markdown
   ---
   skill: my-skill-name
   domain: <domain>
   trigger: /my-skill-name
   version: 1.0.0
   description: >
     What this skill does in one sentence.
   ---
   ```
3. Add the trigger to `.clinerules` under the appropriate domain's **Skills Available** section
4. Document the trigger in this file under the skill reference table

### Modifying Per-Mode Rules

Each agent has a rules file in `.roo/rules-{slug}/`. Edit the `.md` file to change what the agent always/never does, its output format, or its required inputs. Changes take effect immediately.

---

## 10. Troubleshooting

### Roo — Custom modes not appearing in the mode selector

**Cause:** `.roomodes` file is not in the workspace root, or contains invalid JSON.

**Fix:**
1. Confirm the file is at the workspace root (same level as `.clinerules`)
2. Validate the JSON:
   ```bash
   node -e "JSON.parse(require('fs').readFileSync('.roomodes','utf8')); console.log('Valid JSON')"
   ```
3. Open the Roo settings and check **Custom Modes** — it should list the modes count

---

### Roo — Per-mode rules not being applied

**Cause:** The rules folder name doesn't exactly match the mode slug.

**Fix:** Verify folder names match slugs exactly:
```
.roo/rules-qa-functional-tester/   ← must match slug "qa-functional-tester"
.roo/rules-perf-load-architect/    ← must match slug "perf-load-architect"
```
Folder names are case-sensitive on Linux/Mac.

---

### Cline — `.clinerules` not being detected

**Cause:** The workspace was not opened as a folder (File → Open Folder), or Cline is looking in a different directory.

**Fix:**
1. Use **File → Open Folder** and select the `Agents` directory directly
2. In Cline settings, check **Project Rules Path** — it should point to `.clinerules` in the workspace root
3. If Cline shows "No project rules found", click the refresh button in the Cline panel

---

### Skill output is generic / not following the template

**Cause:** The `.clinerules` file isn't loaded, or the skill trigger wasn't at the start of the message.

**Fix:**
1. Confirm `.clinerules` is detected (Cline shows a badge or notice)
2. Put the trigger on the **first line** of your message with no preceding text
3. Provide adequate context after the trigger — skills produce better output with more input

---

### API errors or rate limiting

**Cause:** API key is invalid, insufficient quota, or hitting rate limits.

**Fix:**
1. Verify the API key in Roo/Cline settings
2. For large skill outputs (e.g. `/create-perf-plan`), use **claude-opus-4-8** for best results but be aware of higher token cost
3. If hitting rate limits, wait 60 seconds and retry; or reduce the scope of the request

---

### Generated code doesn't match my framework

**Cause:** The agent defaulted to its built-in defaults (e.g. Playwright, k6) instead of your framework.

**Fix:** Always specify your framework explicitly:
```
/generate-test-cases

Framework: Cypress (TypeScript)
Test runner: Mocha
Assertion library: Chai

[your requirement here]
```

Agents honour explicit framework instructions over their defaults.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-06-19 | Initial release — 15 agents, 12 skills, 3 domains |
