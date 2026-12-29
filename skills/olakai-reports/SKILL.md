---
name: olakai-reports
description: >
  Generate usage summaries, KPI trends, ROI reports, and compliance analytics
  from the terminal.

  AUTO-INVOKE when user wants: usage summaries, KPI trends, risk analysis,
  ROI reports, efficiency metrics, agent comparisons, token usage reports,
  cost analysis, compliance reports, or any analytics without using the web dashboard.

  TRIGGER KEYWORDS: olakai, analytics, reports, usage summary, KPI trends,
  risk analysis, ROI, efficiency, agent comparison, token usage, cost analysis,
  metrics report, dashboard data, CLI analytics, terminal report, compliance,
  usage report, event summary, performance metrics, AI usage stats.

  DO NOT load for: setting up monitoring (use olakai-integrate),
  troubleshooting (use olakai-troubleshoot), or creating new agents
  (use olakai-new-project).
license: MIT
metadata:
  author: olakai
  version: "1.20.0"
---

# Olakai Analytics Reports

This skill enables terminal-based analytics report generation using the Olakai CLI, eliminating the need to access the web UI for analytics insights.

For full documentation, see: https://app.olakai.ai/llms.txt

> **Or connect via MCP.** Everything this skill does from the CLI — usage summaries, KPI trends, ROI, and risk analysis — your assistant can also do directly once your account is connected through the **Olakai MCP connector**. Point any MCP-capable client (Claude Desktop, claude.ai, Claude Code, ChatGPT, Codex, Cursor) at your server URL, approve the one-time OAuth consent, and ask for the report in natural language. Setup: https://app.olakai.ai/docs/olakai/olakai-mcp-connect. The CLI stays the right tool for scripting and piping into `jq`; MCP is the right tool when you want the assistant itself to pull and explain the numbers.

## Prerequisites

**`jq` is required** by every recipe below. macOS/Linux: `brew install jq` or
`apt install jq`. Git Bash on Windows does **not** ship it — without `jq` the
pipelines fail outright, which is at least loud.

**Two silent-zero traps, both measured against the live API shape:**

1. **`--include-analytics` is not optional.** `task`, `timesaved_minutes` and
   `riskassessment_dangerousity` live under an `analytics` object that is
   **absent** unless the flag is passed. Read them without it and every figure
   is `0` or `null` — no error.
2. **`olakai activity kpis` requires `--agent-id` or `--workflow-id`** and
   exits 400 without one.

Field names come from `apps/main-app/src/app/api/activity/prompts/route.ts`.
The ones this skill got wrong until OLA-1611 — and what they silently returned
against three real events (one blocked, one high-risk, 15 minutes saved):

| Wrong | Right | Silent result |
|---|---|---|
| `.model` | `.modelType` | `unique_models: 1` instead of 2 |
| `.status == "blocked"` | `.blocked` (boolean) | `blocked: 0` instead of 1 |
| `.status != "error"` | `.decorationStatus != "DECORATION_FAILED"` | 100% success |
| `.riskScore` (0-10) | `.analytics.riskassessment_dangerousity` (**0-1**) | `high_risk: 0` instead of 1 |
| `.timeSavedMinutes` | `.analytics.timesaved_minutes` | `0` instead of 15 |
| `.task` | `.analytics.task` | no grouping |
| `.sensitivityLabel` | `.sensitivity` (**array** of PII/PHI/SECRET) | `null` label |
| `.kpis[]` | `.coreKpis[]` (`.kpis` is an **object** keyed by definition id) | `[]` for ROI |

**Risk is 0-1, never out of 10.** Bands: `> 0.8` High, `0.2`-`0.8` Medium,
`< 0.2` Low, with `0.6` the compliance cut — the same thresholds
`olakai-governance` uses. Never present a `/10` score.

**No risk score means *not examined*, not *low risk*.** Never default a missing
`riskassessment_dangerousity` to `0`. Two kinds of event have no score:

- **Metadata-only events** (`contentAvailable: false`). The source, for example
  Gemini in Google Workspace, never provides prompt or response text. Count
  them in usage, and leave them out of every risk, sensitivity and blocked
  share.
- **Events not analyzed yet**, or whose analysis failed or was skipped.

Filter with `.contentAvailable != false`. Do not write
`.contentAvailable // true`: jq's `//` also replaces `false`, so it matches
every event. An older server does not send the field, and `!= false` keeps
those events. Always say how many events the risk figures cover.

**`--limit` accepts 100 at most** on `olakai activity list`; a larger value is
an error. Use `--offset` for the next page.

Before generating reports, ensure:

```bash
# 1. CLI is authenticated
olakai whoami

# 2. You have the agent ID (if reporting on specific agent)
olakai agents list --json | jq '.[] | {id, name}'
```

---

## Report Generation Workflow

1. **Gather context** - Determine agent ID, date range, and report type
2. **Query data** - Use CLI commands with `--json` flag
3. **Process output** - Extract relevant metrics using `jq`
4. **Generate visualizations** - Create ASCII charts and markdown tables
5. **Present report** - Format and display the complete report

---

## Available Data Sources

| Command | Data Retrieved |
|---------|---------------|
| `olakai activity list --json` | Events: `modelType`, `tokens`, `isHighRisk`, `blocked`, `decorationStatus`, `sensitivity[]`, `contentAvailable` |
| `olakai activity list --include-analytics --json` | **+ an `analytics` object** — `task`, `subtask`, `timesaved_minutes`, `riskassessment_dangerousity`. Without the flag there is no `analytics` key at all |
| `olakai activity kpis --agent-id AGENT_ID --json` | Raw metrics, metric slot KPIs, composites (ROI) + custom KPIs |
| `olakai activity kpis --agent-id AGENT_ID --period daily --json` | Time-series breakdown |
| `olakai activity kpis --agent-id AGENT_ID --include-atoms --json` | Per-event KPI values |
| `olakai agents list --json` | Agent metadata |
| `olakai kpis list --json` | KPI definitions |
| `olakai activity sessions --agent-id ID --json` | Session decoration status + summary counts |

---

## Report Type 1: Usage Summary Report

Shows total usage metrics across events, tokens, models, and agents.

### Data Collection

```bash
# Get recent events with analytics
olakai activity list --limit 100 --include-analytics --json > /tmp/events.json

# Extract summary metrics
cat /tmp/events.json | jq '{
  total_events: (.prompts | length),
  total_tokens: ([.prompts[].tokens // 0] | add),
  avg_tokens: ([.prompts[].tokens // 0] | add / length | floor),
  unique_models: ([.prompts[].modelType] | unique | length),
  models: ([.prompts[].modelType] | group_by(.) | map({model: .[0], count: length})),
  unique_agents: ([.prompts[].app] | unique | length),
  agents: ([.prompts[].app] | group_by(.) | map({agent: .[0], count: length})),
  success_rate: (([.prompts[] | select(.decorationStatus != "DECORATION_FAILED")] | length) / (.prompts | length) * 100 | floor)
}'
```

### Report Template

```markdown
# Usage Summary Report
Generated: [DATE]
Period: Last [N] events

## Overview
| Metric | Value |
|--------|-------|
| Total Events | [COUNT] |
| Total Tokens | [TOKENS] |
| Avg Tokens/Event | [AVG] |
| Success Rate | [RATE]% |

## Events by Model
[ASCII BAR CHART]

## Events by Agent
[ASCII BAR CHART]
```

### Example Output

```
# Usage Summary Report
Generated: 2025-01-21
Period: Last 100 events

## Overview
| Metric | Value |
|--------|-------|
| Total Events | 100 |
| Total Tokens | 45,230 |
| Avg Tokens/Event | 452 |
| Success Rate | 98% |

## Events by Model
gpt-4o          ████████████████████████████████████ 45
gpt-4o-mini     ██████████████████████ 28
claude-3-5      ████████████████ 20
gpt-3.5-turbo   █████ 7

## Events by Agent
code-assistant  ████████████████████████████████ 40
data-analyzer   ████████████████████████ 30
chat-support    ████████████████████ 25
test-agent      ████ 5
```

---

## Report Type 2: KPI Trends Report

Shows KPI values over time with period-over-period comparisons.

### Data Collection

```bash
# Get KPIs with daily breakdown
olakai activity kpis --agent-id AGENT_ID --period daily --json > /tmp/kpis_daily.json

# Get KPIs with weekly breakdown
olakai activity kpis --agent-id AGENT_ID --period weekly --json > /tmp/kpis_weekly.json

# Extract trend data
cat /tmp/kpis_daily.json | jq '{
  period: "daily",
  kpis: [.kpis[] | {
    name: .name,
    current: .value,
    trend: .trend,
    breakdown: .breakdown
  }]
}'
```

### For Custom KPIs with Agent Filter

```bash
# Get custom KPIs for specific agent
olakai activity kpis --agent-id AGENT_ID --period daily --json | jq '.kpis'

# List KPI definitions
olakai kpis list --agent-id AGENT_ID --json | jq '.[] | {name, unit, aggregation}'
```

### Report Template

```markdown
# KPI Trends Report
Generated: [DATE]
Agent: [AGENT_NAME] (or "All Agents")
Period: [PERIOD]

## Raw Metrics
| Metric | Current | Previous | Change |
|--------|---------|----------|--------|
| Interaction Volume | [VAL] | [PREV] | [+/-]% |
| Token Consumption | [VAL] | [PREV] | [+/-]% |

## Metric Slot KPIs
| KPI | Current | Previous | Change |
|-----|---------|----------|--------|
| Execution Cost (USD) | $[VAL] | $[PREV] | [+/-]% |
| Time Saved (min) | [VAL] | [PREV] | [+/-]% |
| Value Created (USD) | $[VAL] | $[PREV] | [+/-]% |
| Governance Compliance (%) | [VAL]% | [PREV]% | [+/-]% |

## Composites
| KPI | Current | Previous | Change |
|-----|---------|----------|--------|
| ROI | [VAL]x | [PREV]x | [+/-]% |

## Custom KPIs
| KPI | Value | Unit | Aggregation |
|-----|-------|------|-------------|
| [NAME] | [VAL] | [UNIT] | [AGG] |

## Daily Trend (Last 7 Days)
[ASCII LINE CHART]
```

### Example Output

```
# KPI Trends Report
Generated: 2025-01-21
Agent: code-assistant
Period: Last 7 days

## Raw Metrics & Slot KPIs
| KPI | Current | Previous | Change |
|-----|---------|----------|--------|
| Interaction Volume | 847 | 792 | +7% |
| Execution Cost | \$127.50 | \$118.80 | +7% |
| Time Saved | 1,694 min | 1,584 min | +7% |
| Value Created | \$4,235 | \$3,960 | +7% |
| Governance Compliance | 99.2% | 98.5% | +0.7% |
| ROI | 33.2x | 33.3x | -0.3% |

## Custom KPIs
| KPI | Value | Unit | Aggregation |
|-----|-------|------|-------------|
| Code Reviews | 156 | count | SUM |
| Bugs Found | 23 | count | SUM |
| Avg Response Quality | 4.7 | score | AVERAGE |

## Daily Interactions (Last 7 Days)
     150 ┤                           ╭──
     125 ┤              ╭────────────╯
     100 ┤    ╭─────────╯
      75 ┤────╯
      50 ┤
         └──────────────────────────────
          Mon  Tue  Wed  Thu  Fri  Sat  Sun
```

---

## Report Type 3: Risk Analysis Report

Shows risk distribution, blocked events, and sensitivity patterns.

### Data Collection

```bash
# Get events with risk data
olakai activity list --limit 100 --include-analytics --json > /tmp/events.json

# Extract risk metrics. $content = events with content; $scores = the risk
# scores of the examined ones. Risk shares divide by scored_events; the blocked
# share divides by events with content. metadata_only is null when the server
# does not send contentAvailable: report it as "unknown", not as 0.
cat /tmp/events.json | jq '
  [.prompts[] | select(.contentAvailable != false)] as $content |
  [$content[].analytics.riskassessment_dangerousity | select(. != null)] as $scores |
  {
    total_events: (.prompts | length),
    metadata_only: (if (.prompts | length) == 0 or any(.prompts[]; has("contentAvailable")) then (.prompts | length) - ($content | length) else null end),
    scored_events: ($scores | length),
    high_risk: ([$scores[] | select(. > 0.8)] | length),
    medium_risk: ([$scores[] | select(. >= 0.2 and . <= 0.8)] | length),
    low_risk: ([$scores[] | select(. < 0.2)] | length),
    blocked: ([$content[] | select(.blocked)] | length),
    blocked_percentage: (if ($content | length) > 0 then ([$content[] | select(.blocked)] | length) / ($content | length) * 100 else null end),
    sensitivity_labels: ([$content[].sensitivity[]] | group_by(.) | map({label: .[0], count: length})),
    avg_risk_score: (if ($scores | length) > 0 then ($scores | add / length) else null end)
  }'
```

### Report Template

```markdown
# Risk Analysis Report
Generated: [DATE]
Period: Last [N] events

## Risk Overview
| Metric | Value |
|--------|-------|
| Total Events | [COUNT] |
| Events with a Risk Score | [SCORED] of [COUNT] ([METADATA_ONLY] metadata-only) |
| High Risk Events | [COUNT] ([%]% of scored) |
| Blocked Events | [COUNT] ([%]% of events with content) |
| Average Risk Score | [SCORE] (0-1) |

## Risk Distribution
[ASCII BAR CHART]

## Events by Sensitivity Label
[ASCII BAR CHART]

## High-Risk Event Details (Recent)
| Time | Agent | Risk Score | Reason |
|------|-------|------------|--------|
| [TIME] | [AGENT] | [SCORE] | [REASON] |
```

### Example Output

```
# Risk Analysis Report
Generated: 2025-01-21
Period: Last 100 events

## Risk Overview
| Metric | Value |
|--------|-------|
| Total Events | 100 |
| Events with a Risk Score | 80 of 100 (20 metadata-only) |
| High Risk Events | 4 (5% of scored) |
| Blocked Events | 2 (2.5% of events with content) |
| Average Risk Score | 0.23 |

## Risk Distribution
Low (<0.2)       ████████████████████████████████████████ 68 (85%)
Medium (0.2-0.8) █████ 8 (10%)
High (>0.8)      ██ 4 (5%)

## Events by Sensitivity Label
PII     ████████████ 12
SECRET  ███ 3
PHI     █ 1

## High-Risk Events (Recent 5)
| Time | Agent | Score | Model |
|------|-------|-------|-------|
| 10:23 | data-export | 0.95 | gpt-4o |
| 09:15 | chat-support | 0.90 | gpt-4o |
| 08:42 | code-assist | 0.85 | claude-3-5 |
| 08:15 | data-export | 0.82 | gpt-4o |
```

---

## Report Type 4: ROI/Efficiency Report

Shows time saved, cost metrics, and productivity gains.

### Data Collection

```bash
# Get KPIs (includes ROI data)
olakai activity kpis --agent-id AGENT_ID --json > /tmp/kpis.json

# Get events with time saved data
olakai activity list --limit 100 --include-analytics --json > /tmp/events.json

# Extract efficiency metrics
cat /tmp/events.json | jq '{
  total_events: (.prompts | length),
  total_time_saved_minutes: ([.prompts[].analytics.timesaved_minutes // 0] | add),
  avg_time_saved: ([.prompts[].analytics.timesaved_minutes // 0] | add / length),
  total_tokens: ([.prompts[].tokens // 0] | add),
  by_task: ([.prompts[] | select(.analytics.task != null)] | group_by(.analytics.task) | map({
    task: .[0].analytics.task,
    count: length,
    time_saved: ([.[].analytics.timesaved_minutes // 0] | add)
  }))
}'

# Get ROI from KPIs
cat /tmp/kpis.json | jq '.coreKpis[] | select(.name | test("ROI|Compliance"))'
```

### Report Template

```markdown
# ROI/Efficiency Report
Generated: [DATE]
Period: Last [N] events

## Efficiency Summary
| Metric | Value |
|--------|-------|
| Total Events | [COUNT] |
| Total Time Saved | [HOURS] hours |
| Avg Time Saved/Event | [MIN] minutes |
| Estimated Cost Savings | $[AMOUNT] |

## Governance Compliance
| Metric | Value |
|--------|-------|
| Compliance Rate | [RATE]% |
| Policy Violations | [COUNT] |
| Auto-Blocked | [COUNT] |

## Time Saved by Task Type
[ASCII BAR CHART]

## ROI Breakdown
[ASCII PIE CHART or TABLE]
```

### Example Output

```
# ROI/Efficiency Report
Generated: 2025-01-21
Period: Last 100 events

## Efficiency Summary
| Metric | Value |
|--------|-------|
| Total Events | 100 |
| Total Time Saved | 12.5 hours |
| Avg Time Saved/Event | 7.5 minutes |
| Estimated Cost Savings | \$1,875 |

## Governance Compliance
| Metric | Value |
|--------|-------|
| Compliance Rate | 99.2% |
| Policy Violations | 2 |
| Auto-Blocked | 1 |

## Time Saved by Task Type
Code Review      ████████████████████████████████ 4.2 hrs
Bug Analysis     ██████████████████████████ 3.5 hrs
Documentation    ████████████████████ 2.7 hrs
Refactoring      ████████████████ 2.1 hrs

## Productivity Multiplier
Based on avg 7.5 min saved per interaction:
- Daily (50 events): 6.25 hours saved
- Weekly (250 events): 31.25 hours saved
- Monthly (1000 events): 125 hours saved
```

---

## Report Type 5: Agent Comparison Report

Side-by-side comparison of metrics across multiple agents.

### Data Collection

```bash
# Get all agents
olakai agents list --json > /tmp/agents.json

# Get events for comparison
olakai activity list --limit 100 --include-analytics --json > /tmp/events.json

# Extract per-agent metrics (avg_risk covers the scored
# events only, and is null when there are none: always show both)
cat /tmp/events.json | jq '. as $parent | {
  agents: ([.prompts[].app] | unique | map(. as $agent | {
    name: $agent,
    events: ([($parent.prompts // [])[] | select(.app == $agent)] | length),
    tokens: ([($parent.prompts // [])[] | select(.app == $agent) | .tokens // 0] | add),
    scored: ([($parent.prompts // [])[] | select(.app == $agent and .contentAvailable != false and .analytics.riskassessment_dangerousity != null)] | length),
    avg_risk: ([($parent.prompts // [])[] | select(.app == $agent and .contentAvailable != false) | .analytics.riskassessment_dangerousity | select(. != null)] | if length > 0 then add / length else null end)
  }))
}'

# Alternative: Get KPIs per agent
for agent_id in $(olakai agents list --json | jq -r '.[].id'); do
  echo "Agent: $agent_id"
  olakai activity kpis --agent-id $agent_id --json | jq '.coreKpis[] | {name, value}'
done
```

### Report Template

```markdown
# Agent Comparison Report
Generated: [DATE]
Agents Compared: [COUNT]

## Activity Volume
| Agent | Events | Tokens | Avg Tokens |
|-------|--------|--------|------------|
| [NAME] | [COUNT] | [TOKENS] | [AVG] |

## KPI Comparison
| KPI | [AGENT1] | [AGENT2] | [AGENT3] |
|-----|----------|----------|----------|
| Executions | [VAL] | [VAL] | [VAL] |
| Compliance | [VAL]% | [VAL]% | [VAL]% |
| ROI | $[VAL] | $[VAL] | $[VAL] |
| Avg Risk (scored events) | [VAL] ([SCORED]) | [VAL] ([SCORED]) | [VAL] ([SCORED]) |

## Risk Profile
[ASCII GROUPED BAR CHART]

## Activity Trend by Agent
[ASCII MULTI-LINE CHART]
```

### Example Output

```
# Agent Comparison Report
Generated: 2025-01-21
Agents Compared: 4

## Activity Volume
| Agent | Events | Tokens | Avg Tokens |
|-------|--------|--------|------------|
| code-assistant | 31 | 12,462 | 402 |
| data-analyzer | 24 | 19,848 | 827 |
| chat-support | 39 | 9,828 | 252 |
| test-agent | 6 | 1,374 | 229 |

## KPI Comparison
| KPI | code-assist | data-analyze | chat-support |
|-----|-------------|--------------|--------------|
| Compliance | 99.5% | 98.2% | 99.8% |
| Avg Risk (scored events) | 0.08 (28) | 0.17 (24) | 0.05 (39) |
| Time Saved | 18.5 hrs | 12.3 hrs | 8.7 hrs |

## Risk Profile by Agent
           Low    Medium    High
code-assist ████████████████████ █    │   93%  7%  0%
data-analyze ██████████████████ ████  █   83% 13%  4%
chat-support █████████████████████ │   │   97%  3%  0%
test-agent  ███████████████████ ██    │   83% 17%  0%
```

---

## ASCII Visualization Functions

### Bar Chart Generator

To create horizontal bar charts, use this pattern:

```bash
# Generate bar chart from jq output
cat /tmp/events.json | jq -r '
  [.prompts[].modelType] | group_by(.) | map({model: .[0], count: length}) |
  sort_by(-.count) |
  (max_by(.count).count) as $max |
  .[] |
  "\(.model | .[0:15] | . + " " * (15 - length))  " +
  ("█" * ((.count / $max * 40) | floor)) +
  " \(.count)"
'
```

Example output:
```
gpt-4o           ████████████████████████████████████████ 45
gpt-4o-mini      █████████████████████████ 28
claude-3-5       ██████████████████ 20
```

### Percentage Bar

```bash
# Show percentage with visual bar
echo "Compliance: ████████████████████░░░░░ 85%"
```

Pattern:
```
[LABEL]: [FILLED █ * percentage/4][EMPTY ░ * (25-filled)] [VALUE]%
```

### Trend Indicators

```
↑ +7%   (increase)
↓ -3%   (decrease)
→ 0%    (stable)
```

---

## Quick Reference Commands

```bash
# Usage Summary
olakai activity list --limit 100 --include-analytics --json | jq '{
  events: (.prompts | length),
  tokens: ([.prompts[].tokens // 0] | add),
  models: ([.prompts[].modelType] | unique)
}'

# KPI Snapshot
olakai activity kpis --agent-id AGENT_ID --json | jq '.coreKpis[] | {name, value, unit}'

# Risk Summary
olakai activity list --limit 100 --include-analytics --json | jq '{
  events: (.prompts | length),
  scored: ([.prompts[] | select(.contentAvailable != false and .analytics.riskassessment_dangerousity != null)] | length),
  high_risk: ([.prompts[] | select(.contentAvailable != false and .analytics.riskassessment_dangerousity != null and .analytics.riskassessment_dangerousity > 0.8)] | length),
  blocked: ([.prompts[] | select(.contentAvailable != false and .blocked)] | length)
}'

# Agent List
olakai agents list --json | jq '.[] | {id, name}'

# Per-Agent KPIs
olakai activity kpis --agent-id AGENT_ID --json

# Time-Series Data
olakai activity kpis --agent-id AGENT_ID --period daily --json
olakai activity kpis --agent-id AGENT_ID --period weekly --json
```

---

## Generating a Complete Report

Follow this workflow for any report type:

```bash
# 1. Determine scope
AGENT_ID="your-agent-id"  # or leave empty for all
LIMIT=100

# 2. Collect data
olakai activity list --limit $LIMIT --include-analytics --json > /tmp/activity.json
olakai activity kpis --agent-id $AGENT_ID --json > /tmp/kpis.json
olakai agents list --json > /tmp/agents.json

# 3. Process and format (example for usage summary)
echo "# Usage Summary Report"
echo "Generated: $(date +%Y-%m-%d)"
echo ""
echo "## Overview"
cat /tmp/activity.json | jq -r '"| Metric | Value |
|--------|-------|
| Total Events | \(.prompts | length) |
| Total Tokens | \([.prompts[].tokens // 0] | add) |
| Unique Models | \([.prompts[].modelType] | unique | length) |"'
```

---

## Error Handling

### No Data Available

```bash
# Check if events exist
olakai activity list --limit 1 --json | jq '.prompts | length'

# If 0, inform user:
# "No events found. Ensure your agent is sending events to Olakai."
```

### Agent Not Found

```bash
# Verify agent exists
olakai agents list --json | jq '.[] | select(.id == "AGENT_ID")'

# If empty, list available agents:
olakai agents list --json | jq '.[] | {id, name}'
```

### Missing Permissions

```bash
# Re-authenticate if needed
olakai logout && olakai login
olakai whoami  # Verify
```

---

## Best Practices

1. **Always use `--json` flag** for programmatic processing
2. **Pipe through `jq`** for clean data extraction
3. **Cache data locally** when generating multi-section reports
4. **Include timestamps** in all reports
5. **Show data freshness** - how recent the events are
6. **Handle empty states** gracefully with informative messages
