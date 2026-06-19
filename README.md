# AI Agents & Skills Workspace

Intelligent VS Code agents and skills for **Functional QA Testing**, **Performance Engineering**, and **IntelliMatch** — powered by [Roo Code](https://marketplace.visualstudio.com/items?itemName=RooVeterinaryInc.roo-cline) and [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev).

---

## What's Inside

| Domain | Agents (Roo Modes) | Skills (Slash Commands) |
|--------|-------------------|------------------------|
| **Functional QA** | 5 specialist agents | `/generate-test-cases`, `/analyze-test-coverage`, `/create-test-plan`, `/review-test-quality` |
| **Performance Engineering** | 5 specialist agents | `/generate-load-script`, `/analyze-perf-report`, `/find-bottlenecks`, `/create-perf-plan` |
| **IntelliMatch** | 5 specialist agents | `/design-match-pipeline`, `/evaluate-match-quality`, `/build-match-rules`, `/optimize-match-weights` |

---

## Quick Start

### Option A — Roo Code (recommended for mode-switching)
1. Install the [Roo Code extension](https://marketplace.visualstudio.com/items?itemName=RooVeterinaryInc.roo-cline)
2. Open this folder in VS Code
3. Click the **mode selector** in the Roo sidebar → pick any of the 15 agents
4. Start chatting — the agent's persona, rules, and tool restrictions are applied automatically

### Option B — Cline (recommended for skill slash commands)
1. Install the [Cline extension](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)
2. Open this folder in VS Code — `.clinerules` is loaded automatically
3. Type a skill trigger in the chat (e.g. `/generate-test-cases`) and follow the prompts

> See [SETUP.md](SETUP.md) for full installation, configuration, and advanced usage.

---

## File Structure

```
.
├── .roomodes                          # All 15 Roo custom mode definitions
├── .clinerules                        # Cline project rules + skill registry
│
├── .roo/
│   ├── rules-qa-functional-tester/    # Per-mode rules (auto-loaded by Roo)
│   ├── rules-qa-api-tester/
│   ├── rules-qa-e2e-tester/
│   ├── rules-qa-regression-analyzer/
│   ├── rules-qa-test-reviewer/
│   ├── rules-perf-load-architect/
│   ├── rules-perf-stress-analyzer/
│   ├── rules-perf-bottleneck-hunter/
│   ├── rules-perf-benchmark-engineer/
│   ├── rules-perf-capacity-planner/
│   ├── rules-intellimatch-architect/
│   ├── rules-intellimatch-data-analyst/
│   ├── rules-intellimatch-rule-engineer/
│   ├── rules-intellimatch-scorer/
│   └── rules-intellimatch-optimizer/
│
└── skills/
    ├── functional-testing/
    │   ├── generate-test-cases.md
    │   ├── analyze-test-coverage.md
    │   ├── create-test-plan.md
    │   └── review-test-quality.md
    ├── performance-testing/
    │   ├── generate-load-script.md
    │   ├── analyze-perf-report.md
    │   ├── find-bottlenecks.md
    │   └── create-perf-plan.md
    └── intellimatch/
        ├── design-match-pipeline.md
        ├── evaluate-match-quality.md
        ├── build-match-rules.md
        └── optimize-match-weights.md
```

---

## Agent Reference

### Functional QA Agents

| Mode Slug | When to Use |
|-----------|------------|
| `qa-functional-tester` | Writing test cases from requirements or user stories |
| `qa-api-tester` | Designing REST/GraphQL/gRPC API tests and contracts |
| `qa-e2e-tester` | Building Playwright/Cypress E2E automation suites |
| `qa-regression-analyzer` | Impact analysis on a code change, selecting regression tests |
| `qa-test-reviewer` | Auditing existing test code for quality anti-patterns |

### Performance Agents

| Mode Slug | When to Use |
|-----------|------------|
| `perf-load-architect` | Writing k6/JMeter/Gatling load test scripts |
| `perf-stress-analyzer` | Designing stress, spike, and endurance tests |
| `perf-bottleneck-hunter` | Root-cause analysis from profiles, APM traces, slow logs |
| `perf-benchmark-engineer` | Building benchmarks and CI performance regression gates |
| `perf-capacity-planner` | Forecasting infrastructure needs under growth projections |

### IntelliMatch Agents

| Mode Slug | When to Use |
|-----------|------------|
| `intellimatch-architect` | Designing or reviewing the full matching pipeline |
| `intellimatch-data-analyst` | Analysing match quality KPIs and A/B test results |
| `intellimatch-rule-engineer` | Building declarative hard-filter and soft-score rules |
| `intellimatch-scorer` | Training, evaluating, and deploying scoring models |
| `intellimatch-optimizer` | Running experiments and tuning weights for match quality |

---

## Skill Reference

### Functional QA Skills

| Trigger | Input | Output |
|---------|-------|--------|
| `/generate-test-cases` | Requirement / user story text | Gherkin `.feature` file + Markdown test table |
| `/analyze-test-coverage` | Test files + requirements | Gap report, risk heat map, missing test list |
| `/create-test-plan` | Feature/release name + scope | Full test plan document (Markdown) |
| `/review-test-quality` | Test file path or pasted code | Severity-ranked findings + refactored examples |

### Performance Skills

| Trigger | Input | Output |
|---------|-------|--------|
| `/generate-load-script` | NFRs + endpoint list | Executable k6/JMeter/Gatling script, 4 scenarios |
| `/analyze-perf-report` | k6 JSON / JMeter JTL / raw metrics | NFR verdict table + findings report |
| `/find-bottlenecks` | Flamegraph / APM trace / slow log | Ranked bottleneck findings with code-level fixes |
| `/create-perf-plan` | System name + NFRs + timeline | Complete performance test strategy document |

### IntelliMatch Skills

| Trigger | Input | Output |
|---------|-------|--------|
| `/design-match-pipeline` | Matching domain + scale + latency NFR | Mermaid pipeline diagram + API contract + ADR |
| `/evaluate-match-quality` | Match event metrics or data export | KPI scorecard + segment breakdown + recommendations |
| `/build-match-rules` | Plain-English rule description | JSON rule schema + unit test cases |
| `/optimize-match-weights` | Current weights + target metric | A/B experiment spec + offline simulation design |

---

## Tips

- **Combine agents and skills**: switch to the right Roo mode, then invoke a skill within that conversation for best results
- **Paste don't upload**: for profiling data, test reports, or requirements — paste the content into the chat rather than referencing file paths the agent can't read
- **Iterate**: all outputs are starting points — ask the agent to refine, add edge cases, or adapt to your framework
- **Context matters**: the more you tell the agent about your tech stack and constraints upfront, the better the output

---

## Requirements

- VS Code 1.85+
- [Roo Code](https://marketplace.visualstudio.com/items?itemName=RooVeterinaryInc.roo-cline) extension (for custom agents)
- [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) extension (for `.clinerules` and skill triggers)
- An Anthropic API key configured in whichever extension you use
