# CLAUDE.md - Olakai Skills Repository

This file provides guidance to Claude Code when working with the olakai-skills repository.

## Repository Overview

This is a **Claude Code skills plugin** for the Olakai AI observability platform. It provides guided workflows for integrating AI agents with Olakai monitoring, analytics, and governance.

**Purpose**: Help developers integrate Olakai into their AI agents through interactive Claude Code skills.

**Target Users**: AI coding assistants (Claude Code, Cursor, VS Code Copilot) helping developers with Olakai integration.

### The MCP connector is the second onboarding path

Olakai now exposes a remote **MCP connector** (`https://<host>/api/mcp`, OAuth) that gives an AI assistant account-scoped read/analysis access to the platform — the same jobs the CLI-read skills teach (`olakai activity`, `olakai kpis`, `olakai agents`, reports), driven in natural language. These skills therefore cross-reference it: where a skill teaches a CLI **read/analysis** flow the MCP now covers (`olakai-get-started`, `olakai-integrate`, `olakai-reports`, `olakai-troubleshoot`), it carries an "Or connect via MCP" callout pointing at https://app.olakai.ai/docs/olakai/olakai-mcp-connect. **Keep machine-local monitor guidance CLI-only** — the `olakai monitor …` flows in `olakai-monitor-local-coding-agent` / `olakai-monitor-doctor` configure hooks on *this machine*, which MCP does not do; do not add an MCP path to those skills. When you add or edit a CLI-read flow, keep the cross-reference in sync.

## Repository Structure

The repository uses a **dual-directory structure** for compatibility with both the Agent Skills standard (skills.sh) and the Claude Code plugin system.

```
olakai-skills/
├── skills/                       # CANONICAL: Agent Skills standard structure
│   ├── olakai-get-started/
│   │   └── SKILL.md              # Onboarding: install CLI, auth, first agent (~300 lines)
│   ├── olakai-new-project/
│   │   └── SKILL.md              # Create new agents with monitoring (~540 lines)
│   ├── olakai-integrate/
│   │   └── SKILL.md              # Add monitoring to existing code (~680 lines)
│   ├── olakai-troubleshoot/
│   │   └── SKILL.md              # Diagnose and fix issues (~610 lines)
│   ├── olakai-reports/
│   │   └── SKILL.md              # Generate CLI-based analytics reports (~500 lines)
│   ├── olakai-monitor-local-coding-agent/
│   │   └── SKILL.md              # Setup + routing for Claude Code, Codex CLI, Cursor, Gemini CLI, Antigravity CLI, OpenCode monitoring (~500 lines)
│   ├── olakai-monitor-doctor/
│   │   └── SKILL.md              # Self-heal monitoring: list / doctor / repair (~220 lines)
│   ├── olakai-monitor-claude-code/
│   │   └── SKILL.md              # Redirect stub — points to olakai-monitor-local-coding-agent
│   ├── olakai-status/
│   │   └── SKILL.md              # In-terminal Coding IQ status digest (invoked as /olakai)
│   ├── olakai-tune-my-setup/
│   │   └── SKILL.md              # Fluency Feedback Loop — diff report vs local config, propose edits (~380 lines)
│   └── olakai-governance/
│       └── SKILL.md              # Read/interpret governance data over MCP — the one MCP-driven skill (~620 lines)
├── plugins/
│   └── olakai/                   # Claude Code plugin directory
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin metadata (version 1.21.3)
│       ├── README.md             # Plugin documentation
│       ├── agents/
│       │   └── olakai-expert.md  # Bundled agent combining all skills
│       └── skills/               # SYMLINKS to root skills/ directory
│           ├── olakai-get-started -> ../../../skills/olakai-get-started
│           ├── olakai-new-project -> ../../../skills/olakai-new-project
│           ├── olakai-integrate -> ../../../skills/olakai-integrate
│           ├── olakai-troubleshoot -> ../../../skills/olakai-troubleshoot
│           ├── olakai-reports -> ../../../skills/olakai-reports
│           ├── olakai-planning -> ../../../skills/olakai-planning
│           ├── olakai-monitor-local-coding-agent -> ../../../skills/olakai-monitor-local-coding-agent
│           ├── olakai-monitor-doctor -> ../../../skills/olakai-monitor-doctor
│           ├── olakai-monitor-claude-code -> ../../../skills/olakai-monitor-claude-code  (redirect stub)
│           ├── olakai-status -> ../../../skills/olakai-status
│           ├── olakai-tune-my-setup -> ../../../skills/olakai-tune-my-setup
│           └── olakai-governance -> ../../../skills/olakai-governance
├── .claude-plugin/
│   └── marketplace.json          # Root marketplace manifest
├── hooks/                        # Optional skill activation hooks
│   ├── skill-activator.sh        # Hook script for auto-invocation
│   ├── README.md                 # Hook installation instructions
│   └── settings-snippet.json     # Settings configuration to copy
├── scripts/
│   ├── validate.sh               # Run every CI check locally
│   ├── validate-tune-safety.sh   # Pins olakai-tune-my-setup's safety rules (OLA-1053)
│   ├── validate-tune-safety-selftest.sh  # Proves that validator still REJECTS
│   └── __fixtures__/
│       └── gutted-skill.md       # Adversarial fixture — NOT a skill, never symlinked
├── docs/
│   └── publishing-guide.md       # Distribution & packaging guide
├── CLAUDE.md                     # This file
├── README.md                     # User-facing installation guide (skills.sh compatible)
├── AGENTS.md                     # Agent compatibility documentation
└── LICENSE                       # MIT License
```

### Dual-Directory Design

**Root `skills/` directory** (canonical location):
- Contains the actual SKILL.md files
- Follows the Agent Skills standard structure
- Used by `npx add-skill` for installation
- Edits should be made here

**`plugins/olakai/skills/` directory** (symlinks):
- Contains symbolic links pointing to root `skills/`
- Provides Claude Code plugin compatibility
- Changes in root skills/ are automatically reflected here
- Do NOT edit files through symlinks directly

## Skills Overview

| Skill | Lines | Purpose |
|-------|-------|---------|
| `olakai-get-started` | ~300 | Install the CLI, authenticate, and send your first monitored event |
| `olakai-new-project` | ~540 | Build a new AI agent project from scratch with full observability |
| `olakai-integrate` | ~680 | Add Olakai to existing AI code with minimal changes |
| `olakai-troubleshoot` | ~610 | Diagnose and fix issues with events, KPIs, custom data, or SDK integration |
| `olakai-reports` | ~500 | Generate usage summaries, KPI trends, ROI reports from the terminal |
| `olakai-planning` | ~350 | Create detailed implementation plans that can be executed independently |
| `olakai-monitor-local-coding-agent` | ~500 | Setup + routing for local coding agent monitoring — Claude Code, Codex CLI, Cursor, Gemini CLI, Antigravity CLI, OpenCode (`olakai monitor init --tool <tool>`), two-lens model, scope honesty |
| `olakai-monitor-doctor` | ~220 | Self-heal monitoring — `olakai monitor list` / `doctor [--fix]` / `repair`, drift diagnosis, agent lifecycle |
| `olakai-monitor-claude-code` | ~10 | Redirect stub — points to `olakai-monitor-local-coding-agent` (kept so existing references resolve) |
| `olakai-status` | ~280 | In-terminal Coding IQ status digest — monitoring health, personal spend, budget, and Builder Profile (`olakai status` + `olakai profile`; invoked as `/olakai`) |
| `olakai-tune-my-setup` | ~380 | The Fluency Feedback Loop's prescription leg — diffs the AI Fluency report against the developer's ACTUAL local agent config, proposes two or three lever-derived edits, shows each as a diff, applies nothing without approval, records the experiment |

Each skill follows YAML frontmatter + Markdown format with:
- `name`: Skill identifier. 1-64 characters, `^[a-z0-9-]+$`, no leading,
  trailing or doubled hyphen. It normally matches the directory name;
  `olakai-status` deliberately declares `name: olakai` so the slash command is
  `/olakai`, and that is the one exception.
- `description`: what the skill does **and when to use it**. See below — it has
  a hard length cap, and it is the single most expensive field in the repo.
- `license`: MIT
- `metadata`: Author and version info

### The description is capped at 1024 characters, and it is gated

`scripts/validate-descriptions.sh` **fails the build** over 1024 characters, and
warns past 1010. The warn band is deliberately narrow: `olakai-finops` ships at
1008 and is correct, and a warn that fires on a compliant file is one people
learn to ignore. Treat the warn as a backstop, not an early-warning system —
the hard fail is the real protection. It also
rejects a missing or empty description, a `<` or `>` inside one (both forbidden
by the spec), a bad `name`, and any frontmatter key outside
`name`/`description`/`license`/`allowed-tools`/`metadata`/`compatibility`.

The cap is the Agent Skills spec's. It matters for two reasons that are easy to
miss because **nothing reports either one**:

1. **Portability.** Anthropic's own `quick_validate.py` treats over-1024 as a
   hard failure and `package_skill.py` refuses to package such a skill. Claude
   Code itself does not enforce the cap, so an over-cap skill looks completely
   fine here and fails somewhere else.
2. **Context, and not only this skill's.** `name` + `description` are the only
   things preloaded, for every installed skill, on every turn — roughly 100
   tokens each. Claude Code truncates `description` + `when_to_use` at 1536 in
   the skill listing, and once the listing passes ~1% of the context window it
   **drops whole descriptions**, least-used first. An oversized description
   spends other skills' routing text, silently.

Four descriptions in this repo had reached 1206-1877 characters before anything
measured them.

**Write them in the house shape**: one sentence on what it does, `AUTO-INVOKE
when …`, a short `TRIGGER KEYWORDS:` line, a `CRITICAL:` block where
misreading the data is the live risk, then `DO NOT load for: …` naming the
adjacent skills. Keep the whole thing around 100-200 words.

**Keep `TRIGGER KEYWORDS` short, and general.** Anthropic's own description
optimizer is explicit that an ever-expanding list of specific queries is the
wrong shape — generalize to categories of user intent instead, because the list
is injected into every query. Keywords that genuinely do not generalize (`agy`,
`agent 404`) belong in the Skill Selection Matrix below, which is uncapped.

**If you reword a description, run the gate** (`./scripts/validate.sh`). If you
change a fixture under `scripts/__fixtures__/`, update its expected length in
the same commit — `validate-descriptions-selftest.sh` asserts exact numbers,
because a length gate decays by drifting its arithmetic, not by going slack.

## Safety-critical skills

`olakai-tune-my-setup` is the first skill in this repo that **writes files** —
and the files it writes are the ones that govern the agent running it
(`CLAUDE.md`, skills, subagent definitions, hooks, permission and model config).
Its safety properties live in prose, and prose has no type system.

So they are pinned. `scripts/validate-tune-safety.sh` requires each rule heading
and each load-bearing sentence verbatim, and separately forbids instructions
that contradict them (after stripping negated clauses, because grep cannot tell
a rule from its opposite). `scripts/validate-tune-safety-selftest.sh` then runs
that validator against `scripts/__fixtures__/gutted-skill.md` and fails if it
comes back clean.

The self-test exists because the first version of the validator matched bare
tokens, and a 25-line file with every rule stripped — ending in an instruction
to apply edits immediately without asking — passed all of its checks. A gate
that green-lights the file it exists to reject is worse than no gate.

**If you reword a rule in that skill, update the validator in the same commit
and run the self-test.** Loosening a pattern to make it pass is how the gate
decays; the self-test is what catches that.

## The Golden Rule

All skills enforce this validation pattern:

```bash
# 1. Run agent (generate event)
# 2. Fetch event
olakai activity list --agent-id AGENT_ID --limit 1 --json
olakai activity get EVENT_ID --json | jq '{customData, kpiData}'

# 3. Validate:
#    - customData has expected fields
#    - kpiData shows NUMBERS (not strings like "MyVariable")
#    - kpiData shows VALUES (not null)
```

This pattern MUST be preserved across all skills.

---

## Workflow Hierarchy Principle

**Every agent MUST belong to a workflow**, even single agents.

```
Workflow (required container)
└── Agent(s)
```

**Why:**
- Enables future multi-agent expansion
- Provides workflow-level KPI aggregation
- Establishes proper organizational hierarchy
- Supports workflow-level governance

**When creating agents, always:**
1. Create workflow first: `olakai workflows create --name "Name"`
2. Associate agent: `olakai agents create --workflow WORKFLOW_ID ...`

---

## customData Purpose and Restrictions

**customData is ONLY for:**
1. KPI variables (fields used in formula calculations)
2. Tagging/filtering (fields used to query/group events)

**DO NOT send in customData:**
| Field Type | Already Tracked By | Don't Duplicate |
|------------|-------------------|-----------------|
| Session ID | SDK automatic | ❌ sessionId |
| Agent ID | API key | ❌ agentId |
| User email | userEmail param | ❌ email |
| Timestamps | Event metadata | ❌ timestamp |
| Token count | tokens param | ❌ tokenCount |
| Model/Provider | Auto-detected | ❌ model, provider |

**Before creating a CustomDataConfig, ask:**
- "Will I use this in a KPI formula?" → Yes → Create it
- "Will I filter/group by this?" → Yes → Create it
- Neither → Don't create it

---

## Critical Concept: customData → KPI Pipeline

**This is the most important concept to convey to users.** Understanding this pipeline prevents most integration issues.

### The Data Flow

```
SDK customData → CustomDataConfig (Schema) → Context Variable → KPI Formula → kpiData
```

1. **SDK customData**: Raw JSON sent with each event (accepts any structure)
2. **CustomDataConfig**: Platform schema defining which fields are processed
3. **Context Variable**: CustomDataConfig fields become available for formulas
4. **KPI Formula**: Expression that computes a metric (e.g., `SuccessRate * 100`)
5. **kpiData**: Computed KPI values returned with each event

### The Critical Insight

> ⚠️ **The SDK accepts any JSON in customData, but ONLY fields with CustomDataConfigs become KPI variables.**

| What You Send | CustomDataConfig Exists? | Result |
|---------------|-------------------------|--------|
| `ItemsProcessed: 10` | ✅ Yes | Available in KPIs, queryable |
| `randomField: "foo"` | ❌ No | Stored but **NOT usable in KPIs** |

### Why This Matters

When implementing agents, coding assistants often:
- ❌ Send extra "helpful" fields in customData that are never registered
- ❌ Create KPIs before CustomDataConfigs exist
- ❌ Skip KPI setup entirely, losing Olakai's core value

### The Correct Sequence

1. **Design metrics** - Decide what fields you need
2. **Create CustomDataConfigs** - `olakai custom-data create --agent-id ID --name X --type NUMBER`
3. **Create KPIs** - `olakai kpis create --name "X KPI" --calculator-id formula --formula "X" --scope PROMPT_REQUEST --agent-id ID`
4. **THEN write SDK code** - Send only registered fields in customData

### Scoping: CustomDataConfigs vs KPIs

| Aspect | CustomDataConfig | KPI |
|--------|-----------------|-----|
| **Scope** | Agent-level | Agent-level |
| **Sharing** | Unique to one agent | Unique to one agent |
| **Creation** | Create for each agent that needs it | Create separately for each agent |
| **CLI flag** | `--agent-id` required | `--agent-id` required |

CustomDataConfigs define the schema for fields your SDK sends. They are now **scoped to individual agents**. KPIs are also **bound to a single agent**. Both require `--agent-id` when creating. Legacy CustomDataConfigs with no agent (created before this change) remain accessible to all agents, but new configs must specify an agent. Config names are unique per account today, so a second agent needs a different field name (for example `ItemsProcessed_B`), and its KPI formulas must use that name.

---

## KPIs Are Mandatory, Not Optional

**Olakai's value proposition is custom KPI tracking.** Skills must emphasize:

- Every agent should have 2-4 KPIs
- KPIs answer: "How do I know this agent is performing well?"
- Without KPIs, you're just logging - not gaining insights

### Typical KPIs by Agent Type

| Agent Type | Typical KPIs |
|------------|--------------|
| **Agentic (workflows)** | Items processed, success rate, step efficiency, error count |
| **Assistive (chatbots)** | Response quality, resolution rate, user satisfaction |

### KPIs Are Unique Per Agent

> ⚠️ **KPIs are unique per agent.** Each KPI definition belongs to exactly one agent and cannot be shared or reused across agents. If multiple agents need the same KPI, create it separately for each with `olakai kpis create ... --agent-id EACH_AGENT_ID`. CustomDataConfigs are per agent too (`custom-data create` requires `--agent-id`).

The `--agent-id` flag on all KPI commands (`kpis list`, `kpis create`, `kpis validate`) is not optional — it reflects the architectural binding of KPIs to individual agents. There is no way to create a "global" KPI that applies to multiple agents.

---

## Skill Auto-Invocation Guide

Before answering Olakai-related questions, evaluate whether to load a skill:

### Skill Selection Matrix

| User Intent | Skill to Load | Keywords |
|-------------|---------------|----------|
| **Not set up yet** | `olakai-get-started` | get started, setup, install, signup, account, new to olakai |
| Build new AI agent | `olakai-new-project` | create, new, build, start, design agent |
| Add monitoring to existing code | `olakai-integrate` | add, integrate, existing, wrap, instrument |
| Monitor a local coding agent (Claude Code, Codex CLI, Cursor, Gemini CLI, Antigravity CLI, OpenCode) | `olakai-monitor-local-coding-agent` | monitor claude code, monitor codex, monitor cursor, monitor gemini cli, monitor antigravity, agy, monitor opencode, codex cli, cursor hooks, gemini-cli hooks, olakai monitor init, local coding agent, hooks, monitor workspace, track sessions, where am i monitoring, bulk provision, fleet rollout, intune, jamf, mdm, provision my team, admin monitor, install-hooks, home key file |
| Diagnose / repair a coding tool's own monitoring | `olakai-monitor-doctor` | monitor doctor, monitor repair, monitor list, no events claude code/codex/cursor/gemini-cli/antigravity, fix monitoring, repair monitoring, agent 404, agent missing, agents mine, hooks stopped firing, drift, registry, re-link monitoring key, self-heal monitoring, is my monitoring working |
| Read AI risk / compliance / exposure data over MCP ⁑ | `olakai-governance` | governance, exposed, exposure, analyze my governance risks, are we exposed, risky prompts, dangerousity, compliance rate, governance compliance, flagged, flagged interactions, violation, policy risk, built-in risk, PII, PHI, secrets, credentials, API key leak, data leak, sensitive prompts, moderation status, false positive, triage, audit, auditor, infosec questionnaire, EU AI Act, NIST AI RMF, ISO 42001, shadow AI, unsanctioned AI, enforcement, policy reminder, department risk |
| Read AI cost / spend / ROI data over MCP ⁑ | `olakai-finops` | finops, AI spend, AI cost, burn rate, run rate, forecast, budget variance, chargeback, showback, allocation, unattributed spend, unit economics, spend spike, model swap, seat licensing, ROI, execution cost |
| Check personal spend, budget, and monitoring health | `olakai-status` | olakai status, my spend, my budget, am I monitored, coding iq status, personal spend, budget limit, olakai digest |
| Change how the coding agent is configured, based on measured fluency | `olakai-tune-my-setup` | tune my setup, tune-my-setup, what should I change, improve my fluency, my growth edge, growth edge, my agent ignores CLAUDE.md, fix my CLAUDE.md, verification score, setup lever, setup signals, fluency experiment, fluency feedback loop, record fluency experiment, did my change work, adoption check |
| Something not working (SDK / KPI / event issues) | `olakai-troubleshoot` | not working, error, missing, wrong, null, debug |
| View data/metrics | `olakai-reports` | report, analytics, summary, trends, usage |
| Create implementation plan | `olakai-planning` | plan, steps, roadmap, architecture, design, plan mode |

⁑ **The two MCP-driven skills do not take the CLI prerequisite path below.**
`olakai-governance` and `olakai-finops` read the Olakai MCP connector, not the
CLI, so `which olakai` / `olakai whoami` is the wrong precondition for them —
checking it routes the user correctly and then fails them on an irrelevant
check. They need an MCP connection; on-prem serves no skills at all.

Keywords here are deliberately longer and more specific than the ones in each
skill's own `description`. A description is preloaded on every turn and capped
at 1024 characters; this table is read only once an agent has already decided
the request is Olakai-related, so overfit tokens cost nothing here. This is
where keywords trimmed out of a description should land — though note it is a
genuine demotion in reach, not a lossless move, since this file is not
preloaded the way a description is.

### Invocation Pattern

1. **CHECK PREREQUISITES FIRST**: Run `which olakai` and `olakai whoami` to detect setup state
2. **IF NOT SET UP**: Invoke `olakai-get-started` regardless of user intent
3. **EVALUATE**: Does this prompt relate to Olakai? Check for keywords above.
4. **SELECT**: Match intent to the appropriate skill.
5. **INVOKE**: Use `Skill("skill-name")` before proceeding.
6. **EXECUTE**: Follow the skill's instructions.

### Always Invoke olakai-expert Agent When:

- User mentions "olakai" in any context
- User asks about AI agent monitoring or observability
- User mentions KPIs, governance, or event tracking for AI
- User references olakai.yaml, olakai CLI, or Olakai SDKs

---

## Installation Methods

### Agent Skills Standard (Recommended)

```bash
# Using add-skill CLI
npx add-skill olakai-ai/olakai-skills --list
npx add-skill olakai-ai/olakai-skills/olakai-new-project
```

### Claude Code Plugin

```bash
# Plugin Marketplace
/plugin marketplace add olakai-ai/olakai-skills
/plugin install olakai-new-project@olakai-skills
```

### Direct Git (user-level)

```bash
git clone https://github.com/olakai-ai/olakai-skills ~/.claude/skills/olakai-skills
```

### Project-level

```bash
git clone https://github.com/olakai-ai/olakai-skills .claude/skills/olakai-skills
```

---

## Cross-Repository Dependencies

This skills repository **documents** the APIs of other Olakai repositories. It does NOT contain code that runs - only markdown guides.

### Dependency Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                    olakai-skills (This Repo)                        │
│   Documents CLI commands, SDK patterns, API endpoints               │
└─────────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   olakai-cli    │  │ olakai-sdk-     │  │ olakai-sdk-     │
│                 │  │ typescript      │  │ python          │
│ CLI commands    │  │                 │  │                 │
│ documented in   │  │ TypeScript      │  │ Python          │
│ all SKILL.md    │  │ patterns in     │  │ patterns in     │
│ files           │  │ SKILL.md files  │  │ SKILL.md files  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
          │                   │                   │
          └───────────────────┼───────────────────┘
                              ▼
                    ┌─────────────────┐
                    │  localnode-app  │
                    │                 │
                    │ API endpoints   │
                    │ referenced in   │
                    │ curl examples   │
                    └─────────────────┘
```

### What This Repo Documents

| Source Repository | What's Documented | Location in Skills |
|-------------------|-------------------|-------------------|
| `olakai-cli` | CLI commands (agents, activity, kpis, custom-data) | All SKILL.md files |
| `olakai-sdk-typescript` | `OlakaiSDK`, `olakai.wrap()`, `olakai.event()` | All SKILL.md files |
| `olakai-sdk-python` | `olakai_config()`, `instrument_openai()`, `olakai_event()` | All SKILL.md files |
| `localnode-app` | `POST /api/monitoring/prompt` endpoint | olakai-troubleshoot |

---

## Synchronization Requirements

### When to Update This Repo

**CRITICAL**: This repository must stay in sync with CLI and SDK changes. Outdated documentation leads to failed integrations.

| Change Type | Source Repo | Files to Update |
|-------------|-------------|-----------------|
| CLI command syntax change | `olakai-cli` | All SKILL.md + CLAUDE.md |
| New CLI command | `olakai-cli` | Relevant SKILL.md + CLAUDE.md |
| CLI command removed | `olakai-cli` | All SKILL.md + CLAUDE.md |
| TypeScript SDK API change | `olakai-sdk-typescript` | All SKILL.md (TypeScript examples) |
| Python SDK API change | `olakai-sdk-python` | All SKILL.md (Python examples) |
| API endpoint change | `localnode-app` | olakai-troubleshoot (curl examples) |
| New KPI feature | `localnode-app` | olakai-new-project, olakai-troubleshoot |

### Synchronization Checklist

When updating source repositories, run these checks:

```bash
# After CLI changes in olakai-cli:
cd olakai-skills

# Find all CLI command references (search root skills/ directory)
grep -r "olakai agents" skills/
grep -r "olakai activity" skills/
grep -r "olakai kpis" skills/
grep -r "olakai custom-data" skills/
grep -r "olakai login\|olakai whoami" skills/

# After TypeScript SDK changes:
grep -r "OlakaiSDK" skills/
grep -r "olakai.wrap" skills/
grep -r "olakai.event" skills/
grep -r "olakai.init" skills/
grep -r "@olakai/sdk" skills/

# After Python SDK changes:
grep -r "olakai_config" skills/
grep -r "instrument_openai" skills/
grep -r "olakai_event" skills/
grep -r "olakai_context" skills/
grep -r "olakaisdk" skills/

# After API endpoint changes:
grep -r "api/monitoring/prompt" skills/
grep -r "app.olakai.ai" skills/
```

### CLI Commands Referenced in Skills

These commands appear in SKILL.md files and must match `olakai-cli` implementation:

```bash
# Authentication
olakai login            # Browser sign-in (device flow) only. Needs a user who can sign in to the web app
                        #   (invited or SSO). EMPLOYEE users cannot get a CLI token: admins bulk-provision them.
                        #   The CLI handshake / emailed 6-digit code was removed (OLA-2008); claimed email
                        #   domains do not create accounts. Never document that flow.
olakai logout
olakai whoami

# Agents
olakai agents list [--json]
olakai agents create --name "Name" [--description "Desc"] [--with-api-key] [--json]
olakai agents get AGENT_ID [--json]
olakai agents update AGENT_ID [--name "Name"] [--workflow WORKFLOW_ID]
olakai agents mine [--source claude-code|codex|cursor|gemini-cli|antigravity|opencode] [--json]   # account-wide: your coding agents (>= 0.7.0)
olakai agents archive AGENT_ID [--unarchive]                      # archive/unarchive (>= 0.7.0, needs current backend)
olakai agents rename AGENT_ID "New Name"                          # rename (>= 0.7.0, needs current backend)
olakai agents delete AGENT_ID                                     # permanent delete

# Activity
olakai activity list [--limit N] [--agent-id ID] [--json]
olakai activity get EVENT_ID [--json]
olakai activity sessions --agent-id ID [--json]

# KPIs
olakai kpis list --agent-id ID [--json]
olakai kpis create --name "Name" --agent-id ID --calculator-id formula --formula "X" --scope PROMPT_REQUEST [--unit "unit"] [--aggregation SUM|AVERAGE]
olakai kpis create --name "Name" --agent-id ID --calculator-id classifier --template-id TEMPLATE_ID --scope CHAT
olakai kpis templates                          # List available classifier templates
olakai kpis update KPI_ID --formula "X"
olakai kpis validate --formula "X" --agent-id ID
olakai kpis delete KPI_ID [--force]

# Custom Data
olakai custom-data list [--agent-id ID] [--json]
olakai custom-data create --agent-id ID --name "Name" --type NUMBER|STRING [--description "Desc"]

# Workflows
olakai workflows create --name "Name"

# Developer Coding IQ Status Digest
olakai status [--json]                                   # Show monitoring health, spend, and budget (/olakai skill)
olakai profile [--json]                                  # Builder Profile: archetype, dimension scores, personal ROI (>= 0.10.0, /olakai skill)
olakai profile --setup [--json]                          # Measured coding setup: plan-mode rate, skills that fire, subagents, model mix (>= 0.14.0)
olakai profile --recommendations [--json]                # Growth edge + setup levers RANKED against that setup (>= 0.14.0, /olakai-tune-my-setup skill)

# Local Coding Agent Monitoring (hooks-based)
olakai monitor init --tool claude-code|codex|cursor|gemini-cli|antigravity|opencode      # Install hooks for the chosen tool
                                                         # opencode: NOT RELEASED YET. OpenCode support is not released yet. It is coming in an olakai CLI release after 1.2.0.
olakai admin monitor bulk-provision --emails <file> --out <dir> [--tool claude-code,codex,cursor] [--rotate-existing-keys] [--name-prefix <p>] [--json] [--yes]
                                                         # ADMIN, standalone CLI >= 1.0.0-beta.4: zero-touch fleet rollout.
                                                         #   Per (roster email, tool): resolve-or-create EMPLOYEE user,
                                                         #   create developer-owned agent, mint SDK key. --tool is a comma
                                                         #   list (default claude-code). Home layout bundle ONLY:
                                                         #   <out>/<dev>/.olakai/monitor-<tool>.json (0600), no agent
                                                         #   settings files. keymap.json/csv: one row per (email, tool),
                                                         #   trailing `tool` column; --json adds summaryByTool. Plaintext
                                                         #   keys ONLY at creation/rotation; re-runs return "reused"
                                                         #   (no key, no key file).
                                                         # npm 0.13-0.15.1 (stable): --tool claude-code ONLY, per-repo bundle
                                                         #   (.claude/settings.local.json since 0.14.0, .claude/settings.json in
                                                         #   0.13.0, + .olakai/monitor-claude-code.json). Registry entry appears
                                                         #   only after any olakai monitor command runs once on the machine.
olakai monitor install-machine-hooks [--tool claude-code,codex]
                                                         # >= 1.0.1. DEFAULT fleet path. Once per device AS SYSTEM/ADMIN/ROOT.
                                                         #   Claude Code managed settings + Codex system hooks.json (Codex
                                                         #   >= 0.140.0): no approval prompt. Lists old user-level Codex hooks, exit 2;
                                                         #   each listed user runs uninstall-hooks --tool codex.
olakai monitor uninstall-machine-hooks [--tool claude-code,codex]
olakai monitor install-hooks [--tool claude-code,codex,cursor]
                                                         # Standalone >= 1.0.0-beta.4. Run ON THE DEVICE AS THE DEVELOPER
                                                         #   (never root/SYSTEM). Offline, no login, idempotent. Merges hooks
                                                         #   into ~/.claude/settings.json ($CLAUDE_CONFIG_DIR), ~/.codex/config.toml
                                                         #   ($CODEX_HOME), ~/.cursor/hooks.json. Default tools: those with
                                                         #   ~/.olakai/monitor-<tool>.json. Unparseable file: left untouched,
                                                         #   others installed, exit 1. Refuses a Codex config.toml whose existing
                                                         #   [hooks] table has comments, and a home or ~/.olakai owned by another
                                                         #   user or a Windows SYSTEM profile. Codex >= 0.124.0, and each
                                                         #   user must approve the Codex hook (not for a Codex fleet).
                                                         #   Claude Code managed settings can hold the Claude hooks instead;
                                                         #   then run install-hooks --tool codex,cursor.
# Hook key lookup (>= 1.0.0-beta.4): walk up from the workspace for .olakai/monitor-<tool>.json, then
# ~/.olakai/monitor-<tool>.json. A workspace config wins (Cursor multi-root too). status/doctor/repair print
# "Using home key file <path>" on stderr, only when run from a project folder, not the home folder (from home,
# status reports the home config directly and prints no such line). Root == home is USER scope: init, doctor --fix, repair and disable keep the
# Claude hooks in ~/.claude/settings.json (no migration to settings.local.json, which Claude Code does not read
# at user level). doctor --fix is safe there on 1.0.0-beta.4+; npm 0.x moves them to the inert file.
# Behind a TLS-inspecting proxy add the instance host to NO_PROXY; tools see a machine env var only after a
# restart or new sign-in.
olakai monitor status --tool claude-code|codex|cursor|gemini-cli|antigravity|opencode    # Verify hook + config installation
olakai monitor disable --tool claude-code|codex|cursor|gemini-cli|antigravity|opencode   # Remove hooks and local config
olakai monitor hook <event> --tool claude-code|codex|cursor|gemini-cli|antigravity|opencode  # Internal hook invoker (called by the registered hook command)
# --- Visibility + self-healing (require olakai-cli >= 0.7.0) ---
olakai monitor list [--json]                             # MACHINE lens: every monitored workspace on this box,
                                                         #   grouped by tool, with scope + agent + drift flag.
                                                         #   Reads local registry ~/.olakai/registry.json.
olakai monitor doctor [--tool <t>] [--all] [--fix] [--recreate-missing] [--json]
                                                         # Ordered check chain: registry-entry -> config-valid ->
                                                         #   hooks-installed -> api-key-valid -> agent-exists ->
                                                         #   events-flowing. --fix is idempotent/best-effort
                                                         #   (adopts registry, re-merges hooks, re-links a rejected
                                                         #   key). Agent recreation on 404 gated behind
                                                         #   --recreate-missing. --all runs every workspace.
olakai monitor repair --tool <t>                         # Forceful re-init preserving agent linkage: always
                                                         #   re-merges hooks, migrates legacy config, re-links key
                                                         #   only if invalid, recreates agent only on a true 404.
# OLAKAI_MONITOR_DEBUG=1 enables dispatcher/posting, dispatcher/posted (status + 500-byte response preview),
# and dispatcher/post-error events at /tmp/olakai-monitor-debug-<pid>.log.
# init links an agent in one of TWO ways, and only one of them rotates a key. Keep them distinct:
#   PASTE A KEY you already hold: the CLI calls GET /api/monitoring/prompt/me with the pasted key and
#     aborts (default n) if the resolved agent doesn't match the agent you picked. Nothing is rotated.
#   REUSE AN EXISTING AGENT: provisioning ROTATES that agent's API key. Any OTHER workspace already
#     using that agent starts failing on its next monitor request until it re-runs `olakai monitor init`.
#     The CLI warns before it proceeds.
# Scope is honest per tool: Claude Code installs hooks at the WORKSPACE level (.claude/settings.local.json,
# olakai-cli >= 0.14.0; 0.13.0 and earlier wrote .claude/settings.json). settings.local.json is the project-scoped
# personal settings file and is conventionally gitignored, so a teammate's commit cannot delete the hooks.
# `init` MIGRATES a legacy block out of .claude/settings.json instead of adding a second one. Claude Code merges the
# hooks block across both files (neither suppresses the other) and DEDUPLICATES identical handlers, so the CLI's own
# block left in both files runs ONCE: do NOT tell a user their events are double-counted. Blocks that DIFFER both run
# and do duplicate events. The reason to migrate is that a block in the tracked settings.json is one `git pull` from
# deletion. `doctor` reports a legacy-only or duplicated install as a fixable warn; `doctor --fix` and `repair` migrate
# it. A settings.json with no Olakai hooks is left byte-identical by init, status and disable.
# `status` reports hooks found in either file,
# names the file, and warns when they are in both. init and doctor also VERIFY the gitignore guarantee with
# `git check-ignore` and warn when the hook file is not ignored (they stay silent when the workspace is not a git
# repo, or when git is unavailable). Note check-ignore reports not-ignored for a TRACKED file even when a rule
# matches, which is exactly that broken state.
# BEFORE recommending a hook migration, confirm `olakai --version` reports 0.14.0 or later. On 0.13.0 and earlier
# `doctor --fix` re-adds the hooks to .claude/settings.json and reports SUCCESS, so a green result there does not
# mean the hooks survive a `git pull`. Never treat `npm i -g olakai-cli@latest` as proof of the version.
# Codex, Cursor, Gemini CLI, and Antigravity install hooks GLOBALLY (~/.codex/config.toml, ~/.cursor/hooks.json,
# ~/.gemini/settings.json, ~/.gemini/config/hooks.json); OpenCode gets a global plugin
# (~/.config/opencode/plugins/olakai-monitor.js). Per-workspace agent linkage for all six lives in
# .olakai/monitor-<tool>.json. Note Antigravity (~/.gemini/config/hooks.json) is a different file from
# Gemini CLI (~/.gemini/settings.json), so the two coexist cleanly.
# Because Codex/Cursor/Gemini CLI/Antigravity hooks and the OpenCode plugin are global, their hook fires in workspaces with no .olakai config
# and silent-exits (activity NOT attributed to any agent) — that is why "where am I monitoring" is a
# machine-local fact tracked in ~/.olakai/registry.json.
```

### SDK Patterns Referenced in Skills

**TypeScript (`@olakai/sdk`):**
```typescript
// Initialization
const olakai = new OlakaiSDK({ apiKey: process.env.OLAKAI_API_KEY!, debug: boolean });
await olakai.init();

// Wrapped client
const openai = olakai.wrap(new OpenAI({ apiKey }), { provider: "openai", defaultContext: {...} });

// Call with context (session grouping is automatic)
await openai.chat.completions.create(params, { userEmail, task, customData });

// Manual event (sessionId groups conversation turns for CHAT-scoped KPIs)
olakai.event({ prompt, response, tokens, requestTime, sessionId, task, customData });
```

**Python (`olakai-sdk`):**
```python
# Initialization
from olakaisdk import olakai_config, instrument_openai, olakai_context, olakai_event, OlakaiEventParams

olakai_config(api_key, debug=bool)
instrument_openai()

# Context manager
with olakai_context(userEmail=str, task=str, customData=dict):
    response = client.chat.completions.create(...)

# Context manager has no sessionId parameter. Pass sessionId on manual events instead.
# Manual event (sessionId groups conversation turns)
olakai_event(OlakaiEventParams(prompt=str, response=str, tokens=int, requestTime=int, sessionId=str, task=str, customData=dict))

# olakai-sdk>=1.7.0
from olakaisdk import olakai_flush
olakai_event(OlakaiEventParams(prompt=str, response=str, modelName=str))
olakai_flush(timeout=5.0)  # -> bool; call before a script or serverless handler exits
# capture_api_keys is deprecated and ignored. Provider keys are never sent.
```

---

## Editing Guidelines

### Skill File Guidelines

1. **Keep under 500 lines** - Preserves Claude's context for actual work
2. **YAML frontmatter required** - `name`, `description`, `license`, `metadata` fields
   (the `description` is capped at 1024 characters and gated — see "The
   description is capped at 1024 characters, and it is gated" above)
3. **Test after changes** - Install skill in Claude Code and invoke it
4. **Preserve the Golden Rule** - Test → Fetch → Validate pattern in all skills

### CLI skills vs the MCP skill

Every skill here but one drives the **`olakai` CLI**, read by a coding agent on
the developer's machine. `olakai-governance` is the exception: it drives the
**Olakai MCP connector**, so its reader is whatever assistant the user has
connected (Claude, ChatGPT), usually with no terminal and no repository in
front of it.

Two consequences when editing it:

- **Its tool names and query shapes must match the live MCP surface**, not the
  CLI. The authoritative lists live in `localnode-app` at
  `apps/main-app/src/app/api/mcp/_lib/curated-tools.ts` (what is callable) and
  `apps/main-app/src/server/helpers/analytics/query-semantics.ts` (the
  analytics vocabulary, with each variable's own caveats). A tool it names that
  is not curated is a dead end for every reader.
- **It is served as ONE file.** The MCP server reads `skills/<name>/SKILL.md`
  and nothing else, so bundled reference files never reach an MCP reader — only
  someone who installs the plugin or clones the repo. Keep everything it needs
  inside the file.

### Adding New Skills

1. Create directory in root: `skills/new-skill-name/SKILL.md`
2. Add YAML frontmatter with `name`, `description`, `license`, `metadata`
3. Create symlink: `ln -s ../../../skills/new-skill-name plugins/olakai/skills/new-skill-name`
4. Follow existing skill structure
5. Update this CLAUDE.md if skill references new CLI/SDK patterns

### Never ship an Olakai monitoring hook from this repo

> ⚠️ **Do not add a `Stop` / `SubagentStop` handler that runs `olakai monitor hook ...` to this plugin, to a skill, or to `hooks/`.** `olakai monitor init` owns those hooks and writes them to `.claude/settings.local.json`. On fleet machines `olakai monitor install-hooks` writes the same handlers to `~/.claude/settings.json`.
>
> This is not a style rule. Claude Code deduplicates identical hook handlers **within** the settings files, so the CLI's own block appearing in two settings files still runs once. A handler delivered by a **plugin or skill** is documented as staying separate and is **not** deduplicated against a settings-file copy. Ship one here and it runs alongside the developer's `settings.local.json` copy even when byte-identical, so every turn reports twice and their Coding IQ numbers double.
>
> **Status as of this commit: nothing in this repo does this.** `plugin.json` declares no `hooks` key, there is no `hooks.json` anywhere, and the opt-in `hooks/` directory at the repo root is an unrelated user-global `UserPromptSubmit` skill-activator that the developer pastes into `~/.claude/settings.json` themselves. It runs `skill-activator.sh`, sends no events, and is not a monitoring hook. Keep it that way. If monitoring needs a new hook, it belongs in `olakai-cli`, not here.

### Modifying Existing Skills

1. **Edit in root `skills/` directory** (not through symlinks)
2. Check if change affects the Golden Rule validation pattern
3. Ensure code examples compile/run correctly
4. Verify CLI commands match current `olakai-cli` implementation
5. Test the skill in Claude Code after changes

---

## Version Coordination

**Versions are PER SKILL, not in lockstep** — whatever this section used to
say. Each of the twelve skills carries its own value, and they differ from
each other. Read them from each SKILL.md, not from this file. A skill's
`metadata.version` tracks that skill; the plugin version tracks the bundle.

So:

1. Editing one skill bumps **that skill's** `metadata.version`. Do not sweep
   the others — on a stale checkout a sweep silently DOWNGRADES every skill
   that moved while you were away.
2. A brand-new skill starts its own line at `1.0.0`.
3. Bump `plugins/olakai/.claude-plugin/plugin.json` when releasing the bundle.
4. Keep every SKILL.md in step with the current CLI/SDK versions.
5. Update the changelog if maintained.

### SDK/CLI Versions Reference

The authoritative source for current published SDK/CLI versions is:
`localnode-app/packages/config/sdk-versions.ts`

**Current versions** (last updated October 2026):
- TypeScript SDK: `@olakai/sdk` v2.7.0
- Python SDK: `olakai-sdk` v1.8.0 (PyPI)
- CLI: `olakai-cli` 0.15.1 (npm, stable). Install: `npm install -g olakai-cli`. Needs Node.js 20+.
- CLI: 1.0.0-beta.4 (standalone, beta; get.olakai.ai, Homebrew, Scoop, or npm `olakai-cli@next`). A single native binary, no Node.js required. It has every command and flag of the npm CLI and the same config files. A compatibility suite of 142 recorded cases from the TypeScript CLI runs in CI against the beta binary, and all pass. It adds `monitor install-hooks` and `olakai update`, and its `admin monitor bulk-provision` writes home-folder key files instead of the npm per-repo bundle. On 1.x never run `npm install -g olakai-cli@latest` (downgrades to 0.15.1); use `olakai update`. Install and update steps live in `olakai-get-started` only. Always call it beta.

> **Note**: Both SDKs now auto-capture `modelName` from LLM responses and the platform uses model-based pricing for execution cost calculation.

> **CLI feature minimums.** `olakai monitor list`, `olakai monitor doctor [--fix]`, `olakai monitor repair`, and `olakai agents mine|archive|rename` require **olakai-cli ≥ 0.7.0**. `olakai profile` requires **≥ 0.10.0**, and its `--setup` / `--recommendations` flags require **≥ 0.14.0**. `olakai admin monitor bulk-provision` requires **≥ 0.13.0** (Claude Code only; the multi-tool fleet flow and `olakai monitor install-hooks` need the standalone **1.0.0-beta.4**). 0.13.0 also added CLI version telemetry: every monitored event reports the CLI version that produced it (OLA-501).

When SDK or CLI releases occur, verify that code examples in SKILL.md files are compatible with the new version.

---

## Related Repositories

| Repository | Relationship |
|------------|--------------|
| `olakai-cli` | **Source of truth** for CLI commands - skills document these |
| `olakai-sdk-typescript` | **Source of truth** for TypeScript SDK - skills document patterns |
| `olakai-sdk-python` | **Source of truth** for Python SDK - skills document patterns |
| `localnode-app` | Backend API - skills reference endpoints for troubleshooting |

See workspace `/Users/esteban/dev/olakai/CLAUDE.md` for full repository map.
