---
name: olakai-get-started
description: >
  Install the CLI, authenticate, and send your first monitored event.

  AUTO-INVOKE when: CLI is not installed, user is not authenticated, user asks
  about getting started with Olakai, user wants to try Olakai, user mentions
  they don't have an account yet, or when other skills fail due to missing prerequisites.

  TRIGGER KEYWORDS: get started, setup, install olakai, olakai account, sign up,
  signup, new to olakai, try olakai, olakai onboarding, first agent, getting started,
  no account, create account, register.

  DO NOT load for: users who are already authenticated and have agents set up
  (use olakai-new-project, olakai-integrate, or olakai-troubleshoot instead).
license: MIT
metadata:
  author: olakai
  version: "1.18.6"
---

# Get Started with Olakai

This skill helps you get set up with Olakai from scratch - from creating an account to generating your first monitored event.

> **IMPORTANT:** For account creation, prefer the in-terminal API flow (Step 1) which calls `POST /api/auth/signup` directly.
> If the user prefers a browser-based flow, use the full developer signup URL with PLG parameters:
> `https://app.olakai.ai/signup?flow=developer&source=claude-code`
> NEVER shorten this to `https://app.olakai.ai/signup` — the query parameters are required for the developer onboarding flow.

> **Two ways to connect an assistant to Olakai.** This skill sets up the **CLI** (install, authenticate, first monitored event) — the path for scripting, SDK integration, and machine-local coding-tool monitoring. If instead you just want an AI assistant (Claude Desktop, claude.ai, Claude Code, ChatGPT, Codex, Cursor) to read and analyze your account in natural language, connect the **Olakai MCP connector** instead — no CLI install required: https://app.olakai.ai/docs/olakai/olakai-mcp-connect. The two are complementary; machine-local monitoring (`olakai monitor …`) is always CLI-only.

## Quick Status Check

Before proceeding, let's check your current setup status.

### Step 0: Detect Current State

Run these diagnostic commands to determine where to start:

```bash
# Check 1: Is CLI installed?
which olakai || echo "CLI_NOT_INSTALLED"

# Check 2: Is user authenticated?
olakai whoami 2>/dev/null || echo "NOT_AUTHENTICATED"

# Check 3: Are there any agents?
olakai agents list --json 2>/dev/null | head -5 || echo "NO_AGENTS_OR_NOT_AUTH"
```

**Based on results, jump to the appropriate section:**

| Result | Jump To |
|--------|---------|
| `CLI_NOT_INSTALLED` | [Step 1: Create Account](#step-1-create-an-olakai-account) |
| `NOT_AUTHENTICATED` | [Step 2: Install CLI](#step-2-install-the-cli) if CLI missing, else [Step 3: Authenticate](#step-3-authenticate) |
| Empty agents list | [Step 4: Register Your Agent](#step-4-register-your-agent-in-olakai). Use "register" language (not "create your first agent") when presenting next steps. |
| Agents exist | You're all set! Use `/olakai-new-project` or `/olakai-integrate` instead |

---

## Step 1: Create an Olakai Account

If you don't have an Olakai account yet, create one directly from the terminal.

> **Your company already uses Olakai?** Do not sign up. Ask your Olakai admin to invite you, or sign in with SSO, then go to [Step 3](#step-3-authenticate). A claimed email domain does not create an account for you.

### 1.1 Collect User Details

Ask the user for:
- **Email address** (required)
- **Company name** (required)
- **First name** (optional)
- **Last name** (optional)

### 1.2 Create the Account via API

Use the Bash tool to call the signup endpoint. Replace the placeholder values with what the user provided:

```bash
curl -s -X POST https://app.olakai.ai/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "USER_EMAIL",
    "companyName": "USER_COMPANY",
    "firstName": "USER_FIRST_NAME",
    "lastName": "USER_LAST_NAME",
    "source": "claude-code",
    "medium": "skill"
  }'
```

**Expected response:**
```json
{ "success": true, "message": "Check your email to verify your account.", "requiresVerification": true }
```

### 1.3 Verify Email

Tell the user:
- Check their inbox for a verification email from Olakai
- Click the verification link to activate their account
- After verification, an SDK API key is automatically generated — no extra steps needed

### 1.4 Fallback: Browser Signup

If the API call fails (network issues, corporate firewall, etc.), direct the user to the browser-based signup:

**https://app.olakai.ai/signup?flow=developer&source=claude-code**

> **IMPORTANT:** Always include the `?flow=developer&source=claude-code` query parameters — they activate the developer onboarding flow.

### What You Get

- **Free tier** — Monitor up to 1,000 events/month
- **Dashboard** — Real-time visibility into AI usage
- **KPIs** — Track custom metrics across your agents
- **Governance** — Set policies and risk controls

After verifying your email, you'll have access to the dashboard where you can see your agents and events.

---

## Step 2: Install the CLI

The Olakai CLI is the primary tool for configuring agents, KPIs, and custom data.

There are two ways to install it:

| Option | Version | Needs Node.js | Status |
|--------|---------|---------------|--------|
| npm (default) | 0.15.1 | Yes, Node.js 20+ | Stable |
| Standalone binary | 1.0.0-beta.4 | No | **Beta** |

Use npm when Node.js 20+ is available. Offer the standalone beta only when Node.js is not available, or when the user says they cannot install it.

### 2.1 Check for Node.js 20+

Each check prints the Node.js major version (for example `20`), or `NODE_NOT_INSTALLED`.

macOS / Linux (bash, zsh, sh):

```bash
node -p "process.versions.node.split('.')[0]" 2>/dev/null || echo "NODE_NOT_INSTALLED"
```

Windows (PowerShell):

```powershell
if (Get-Command node -ErrorAction SilentlyContinue) { node -p "process.versions.node.split('.')[0]" } else { "NODE_NOT_INSTALLED" }
```

| Result | Next step |
|--------|-----------|
| `20` or higher | [2.2 Install via npm](#22-install-via-npm-default-stable) |
| Lower than `20` | Ask the user to upgrade Node.js. If they cannot, offer [2.3 Standalone binary (beta)](#23-standalone-binary-beta-no-nodejs-required) |
| `NODE_NOT_INSTALLED` | Ask the user if they can install Node.js 20+. If they cannot, offer [2.3 Standalone binary (beta)](#23-standalone-binary-beta-no-nodejs-required) |

### 2.2 Install via npm (default, stable)

Ask the user before you run it. Run it only after they say yes.

```bash
npm install -g olakai-cli
```

This installs `olakai-cli` 0.15.1, the stable CLI. It requires Node.js 20+.

### 2.3 Standalone binary (beta, no Node.js required)

> **This is a beta.** Ask the user to confirm they want the beta before you install it. Do not run the install script or any package manager command until they say yes. Do not call it stable or production-ready. Version 1.0.0-beta.4 is a single native binary. It is the same `olakai` command, with every command and flag of the npm CLI and the same config files. A compatibility suite of 142 recorded cases from the TypeScript CLI runs in CI against the beta binary, and all pass. It adds `monitor install-hooks` and `olakai update`, and its `admin monitor bulk-provision` writes home-folder key files instead of the npm per-repo bundle. See `/olakai-monitor-local-coding-agent`.

Ask the user which method they want: the install script, Homebrew, or Scoop. Show only the methods for their OS. Do not choose one for them.

**macOS or Linux, install script (beta):**

```bash
curl -fsSL https://get.olakai.ai/cli | sh -s -- --beta
```

- The `--beta` flag is required. Without it, the script stops with "no stable olakai release yet".
- It installs to `~/.local/bin/olakai`. Add `--global` to install to `/usr/local/bin` (asks for sudo).
- Do not use `--global` from an agent session; it prompts for sudo. Let the user run it.
- It warns if the install dir is not on PATH. If it warns, tell the user to add `~/.local/bin` to PATH. Ask before you edit their shell profile. Never edit it silently.
- It checks the SHA256 checksum before it unpacks the binary.
- The script is for macOS and Linux only. It does not install on Windows.

**macOS or Linux, Homebrew (beta):**

```bash
brew install olakai-ai/tap/olakai-beta
```

**Windows, Scoop (beta):**

```powershell
scoop bucket add olakai https://github.com/olakai-ai/scoop-bucket
scoop install olakai/olakai-beta
```

**npm `@next` (beta, needs Node.js 20+):** npm publishes the same beta as `olakai-cli@next`. The same beta-confirm rule applies. Offer it only when the user asks for the beta through npm.

```bash
npm install -g olakai-cli@next
```

Supported targets for the beta: macOS (Apple silicon and Intel), Linux (x86_64 and arm64), and Windows (x86_64).

**Updating the beta:** ask the user before you run any update. On 1.0.0-beta.3 and later, `olakai update` finds how the binary was installed. For an install-script binary it downloads the new version and replaces itself. For Homebrew (and npm `@next`) it asks, then runs the package manager command. On Windows (Scoop, winget, npm) it only prints the command, because a running olakai.exe cannot be replaced. Older betas only print the command. The npm CLI (0.x) has no `update` command. npm users update with `npm install -g olakai-cli`. The manual update commands are:

- Install script: re-run the same command. It replaces the binary in place.

  ```bash
  curl -fsSL https://get.olakai.ai/cli | sh -s -- --beta
  ```

- Homebrew: `brew upgrade olakai-beta`
- Scoop: `scoop update olakai-beta`
- npm `@next`: `npm install -g olakai-cli@next`

The "update available" notice compares against the latest **stable** version. It does not tell beta users about a newer beta.

**Do not keep two copies.** If the npm CLI is also installed, ask the user to remove the npm copy with `npm uninstall -g olakai-cli` after the standalone beta is installed. Run it only after they confirm. Otherwise there are two `olakai` on PATH, and agent hooks may run either one. You do not need to log in again or re-run `olakai monitor init`, because both copies use the same config files and hook entries.

**Going back to stable:** ask the user to confirm first. Then run `npm install -g olakai-cli` (stable 0.15.1), and remove the standalone beta copy with `brew uninstall olakai-beta`, `scoop uninstall olakai-beta`, or delete the binary the install script placed (`~/.local/bin/olakai`, or `/usr/local/bin/olakai` if installed with `--global`).

### 2.4 Verify Installation

```bash
olakai --version
# Prints a version number. Any output means the CLI is installed.
```

### 2.5 Troubleshooting Installation

These fixes install software or change the user's npm config and shell profile. Show them to the user and ask before you run any of them.

**Permission errors on macOS/Linux:**
```bash
# Option 1: Use sudo (not recommended)
sudo npm install -g olakai-cli

# Option 2: Fix npm permissions (recommended)
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
npm install -g olakai-cli
```

**Windows:**
```powershell
# Run PowerShell as Administrator
npm install -g olakai-cli
```

---

## Step 3: Authenticate

Connect the CLI to your Olakai account.

### 3.1 Login

You need an Olakai user who can sign in to the Olakai web app: one you signed up for, one your admin invited, or one you reach through SSO. If you cannot sign in to the web app, stop here and ask your Olakai admin. **EMPLOYEE users cannot get a CLI token.** The admin sets them up with bulk provisioning (see `/olakai-monitor-local-coding-agent`), and the developer then runs no CLI command at all.

```bash
olakai login
```

This signs you in through your browser (device flow). The CLI shows a short code and a link. Open the link, sign in, check that the code matches, and approve. The code expires after a few minutes; run `olakai login` again for a new one. Olakai never emails a code to the CLI. After logging in:
- The CLI stores your session locally
- No API key needed for CLI operations
- Session persists until you explicitly logout

### 3.2 Verify Authentication

```bash
olakai whoami
```

Expected output:
```
Logged in as: your.email@example.com
Account: Your Organization
```

### 3.3 Troubleshooting Authentication

**"Not authenticated" errors:**
```bash
# Clear cached credentials and re-login
olakai logout
olakai login
```

**Browser doesn't open:**
```bash
# The CLI will display a URL - copy and paste it manually
olakai login
# Look for: "Open this URL in your browser: https://app.olakai.ai/..."
```

**Corporate proxy/firewall issues:**
- Ensure `app.olakai.ai` is accessible
- Check if your organization requires VPN

---

## Step 4: Register Your Agent in Olakai

This step registers your AI agent (or any AI-powered feature) in Olakai so it can be monitored. This doesn't build any code — it creates a tracking record where Olakai collects analytics, KPIs, and governance data.

### 4.1 Register the Agent

```bash
# Create agent with an API key for SDK integration
olakai agents create \
  --name "My First Agent" \
  --description "Testing Olakai integration" \
  --with-api-key \
  --json
```

**Save the output!** `apiKey.key` is the key you need for SDK integration. The CLI shows it only once. Add `| jq -r '.apiKey.key'` to print only the key.

```json
{
  "id": "cmkbteqn501kyjy4yu6p6xrrx",
  "name": "My First Agent",
  "apiKey": {
    "id": "...",
    "key": "3f9c1e2a-7b4d-4c8e-9a1f-2d6b8e0c4a57",
    "keyMasked": "...",
    "isActive": true
  }
}
```

### 4.2 Set the API Key as Environment Variable

```bash
# Add to your shell profile (.bashrc, .zshrc, etc.)
export OLAKAI_API_KEY="3f9c1e2a-7b4d-4c8e-9a1f-2d6b8e0c4a57"
```

Or add to your project's `.env` file:
```
OLAKAI_API_KEY=3f9c1e2a-7b4d-4c8e-9a1f-2d6b8e0c4a57
```

### 4.3 Lost the API Key?

The CLI cannot show the full key again. `olakai agents get AGENT_ID --json` returns only `apiKey.keyMasked`. Copy the key from the agent's card under Global Settings > Configuration & Controls > Agents in the web UI (admin access; otherwise ask an admin) (click Generate if it has none), then update `OLAKAI_API_KEY`.

---

## Step 5: Install the SDK

Choose based on your project's language.

### TypeScript/JavaScript

```bash
npm install @olakai/sdk
```

**Quick Integration:**

```typescript
import { OlakaiSDK } from "@olakai/sdk";
import OpenAI from "openai";

// Initialize Olakai
const olakai = new OlakaiSDK({
  apiKey: process.env.OLAKAI_API_KEY!
});
await olakai.init();

// Wrap your OpenAI client
const openai = olakai.wrap(
  new OpenAI({ apiKey: process.env.OPENAI_API_KEY }),
  { provider: "openai" }
);

// Use as normal - events are automatically tracked
const response = await openai.chat.completions.create({
  model: "gpt-4",
  messages: [{ role: "user", content: "Hello!" }]
});
```

### Python

```bash
pip install olakai-sdk
```

**Quick Integration:**

```python
import os
from openai import OpenAI
from olakaisdk import olakai_config, instrument_openai

# Initialize Olakai
olakai_config(os.getenv("OLAKAI_API_KEY"))
instrument_openai()

# Use OpenAI as normal - events are automatically tracked
client = OpenAI()
response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

---

## Step 6: Generate a Test Event

Let's verify everything is working.

### 6.1 Run Your Code

Execute the code from Step 5. This should:
1. Make an LLM call
2. Automatically send event data to Olakai

### 6.2 Fetch the Event

```bash
# List recent events (replace with your agent ID)
olakai activity list --limit 1 --json
```

### 6.3 Verify Event Details

```bash
# Check that the event arrived
olakai activity get EVENT_ID --json | jq '{id, contentAvailable, tokens, modelType}'
```

**Expected output:**
```json
{
  "id": "EVENT_ID",
  "contentAvailable": true,
  "tokens": 25,
  "modelType": "gpt-4"
}
```

`"contentAvailable": false` means that the source never provides content. It is
not a capture error. Servers that do not send the field show `null`; that does
not mean `false`.

**Optional: read the prompt and response.**

```bash
olakai activity get EVENT_ID --include-content --json | jq '{prompt, response}'
```

This is often refused ("Not authorized to view prompt content"), and that is not
an error in your setup. New accounts let only the author of a prompt read it,
and the test event above has no author because the code sets no user email. If
the command succeeds but both fields are `null`, no content was returned for
the event.

### 6.4 Check the Dashboard

Open **https://app.olakai.ai** and navigate to your agent's activity view. You should see the event appear within seconds.

---

## Step 7: Next Steps

You're now set up! Here's what to explore next:

### Add Custom Data to Events

Track business-specific metrics:

```typescript
// TypeScript
const response = await openai.chat.completions.create(
  { model: "gpt-4", messages },
  {
    customData: {
      feature: "customer-support",
      ticketId: "TICKET-123",
      priority: 1
    }
  }
);
```

```python
# Python
from olakaisdk import olakai_context

with olakai_context(customData={"feature": "customer-support", "ticketId": "TICKET-123"}):
    response = client.chat.completions.create(...)
```

### Create KPIs

Define metrics that aggregate your custom data:

```bash
# First, create the custom data config for your agent
olakai custom-data create --agent-id YOUR_AGENT_ID --name "Priority" --type NUMBER

# Then create a KPI
olakai kpis create \
  --name "High Priority Events" \
  --agent-id YOUR_AGENT_ID \
  --calculator-id formula \
  --formula "IF(Priority == 1, 1, 0)" \
  --scope PROMPT_REQUEST \
  --aggregation SUM
```

> **Note:** Both KPIs and CustomDataConfigs are created per-agent (`custom-data create` requires `--agent-id`). If you later create additional agents, you'll need to create the custom data configs and the KPIs again for each one. Neither can be shared across agents. Config names are unique per account today, so a second agent needs a different field name (for example `ItemsProcessed_B`), and its KPI formulas must use that name.

### Learn More

- **`/olakai-new-project`** - Detailed guide for building agents with full observability
- **`/olakai-integrate`** - Add monitoring to existing AI code
- **`/olakai-troubleshoot`** - Debug issues with events or KPIs

---

## Troubleshooting Quick Reference

### CLI Issues

| Problem | Solution |
|---------|----------|
| `command not found: olakai` | Ask the user, then reinstall the CLI: `npm install -g olakai-cli`. No Node.js 20+? Offer the [standalone beta](#23-standalone-binary-beta-no-nodejs-required) |
| Two `olakai` on PATH (`which -a olakai` or `where.exe olakai` lists copies in different directories; the standalone beta's `olakai monitor doctor` also warns) | Ask the user which copy to keep. Remove the other copy only after they confirm: `npm uninstall -g olakai-cli`, or remove the standalone beta copy. See [2.3](#23-standalone-binary-beta-no-nodejs-required) |
| `Not authenticated` | Run `olakai login` |
| `Network error` | Check internet connection, try again |

### SDK Issues

| Problem | Solution |
|---------|----------|
| `Invalid API key` | Verify `OLAKAI_API_KEY` env var is set correctly |
| `Events not appearing` | Check API key matches agent, verify network access |
| `Import errors` | Ensure SDK is installed: `npm install @olakai/sdk` or `pip install olakai-sdk` |

### Authentication Issues

| Problem | Solution |
|---------|----------|
| Browser doesn't open | Copy URL from terminal manually |
| Cannot sign in to the Olakai web app, or you are an EMPLOYEE user | You cannot get a CLI token. Ask your Olakai admin to invite you, or to set up monitoring for you with bulk provisioning |
| Sign-in code expired | Run `olakai login` again for a new code |
| Login succeeds but CLI says not authenticated | Try `olakai logout` then `olakai login` again |
| Corporate SSO issues | Contact your IT admin about OAuth access |

---

## Quick Reference

```bash
# Check status
which olakai              # CLI installed?
olakai whoami             # Authenticated?
olakai agents list        # Agents exist?

# Setup commands (ask the user before you run any install command)
npm install -g olakai-cli # Install CLI (stable, needs Node.js 20+)
# No Node.js? Standalone binary (beta), see Step 2.3
olakai login              # Authenticate
olakai agents create --name "Name" --with-api-key --json  # Register agent

# SDK installation
npm install @olakai/sdk   # TypeScript
pip install olakai-sdk    # Python

# Verify events
olakai activity list --limit 1 --json
olakai activity get EVENT_ID --json
```

---

## Summary Checklist

- [ ] Account created at https://app.olakai.ai/signup?flow=developer&source=claude-code
- [ ] CLI installed (`npm install -g olakai-cli`, or the standalone beta from Step 2.3)
- [ ] CLI authenticated (`olakai login`)
- [ ] First agent created with API key
- [ ] `OLAKAI_API_KEY` environment variable set
- [ ] SDK installed (`@olakai/sdk` or `olakai-sdk`)
- [ ] Test event generated and visible in dashboard

Once all boxes are checked, you're ready to build production AI agents with full observability!
