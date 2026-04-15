# Docker Sandboxes Demo

**Date:** March 2026
**Theme:** Running AI agents safely in isolated Docker containers

---

## Prerequisites — Install sbx

**macOS:**
```bash
brew install docker/tap/sbx
```

**Windows:**
```powershell
winget install Docker.sbx
```

---

## One-Time Setup

Do this once before running the demo for the first time.

### 1 — Get the demo workspace

```bash
git clone <this-repo> ~/sbx-demo
cd ~/sbx-demo

# Clone NanoClaw into the Telegram demo directory (pinned to tested commit)
git clone git@github.com:qwibitai/nanoclaw.git nanoclaw-telegram/nanoclaw
cd nanoclaw-telegram/nanoclaw
git checkout 47ad2e6
npm install

# Apply proxy patches so NanoClaw works inside a Docker Sandbox
bash ../sandbox-patch.sh

npm run build
cd ~/sbx-demo
```

### 2 — API keys

Gather all keys **before** creating the sandboxes.

**Anthropic (Scenario 1 & 3):**

You have two options — pick one:

| Option | What you need | Best for |
|--------|--------------|----------|
| **A — API key** | An `ANTHROPIC_API_KEY` with active billing | Hands-off setup; also powers Scenario 3 (NanoClaw) |
| **B — OAuth login** | A Claude Pro/Team/Enterprise subscription | No API key needed, but requires an interactive login step per sandbox |

**Option A — API key (recommended):**

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

The proxy will inject this key into every sandbox automatically. Both Scenario 1 (Claude) and Scenario 3 (NanoClaw) will work without any extra steps.

**Option B — OAuth login:**

You'll do this *after* creating the sandboxes in step 3. For each sandbox that needs Anthropic access:

```bash
# Scenario 1 — Claude
sbx run claude-claude-demo
# Inside the sandbox, run:
claude login
# Follow the browser prompt, then exit the sandbox (Ctrl+C)

# Scenario 3 — NanoClaw (the agent containers also need auth)
sbx run shell-nanoclaw-telegram
# Inside the sandbox, run:
claude login
# Follow the browser prompt, then exit (Ctrl+D)
```

OAuth tokens are stored inside each sandbox and persist across restarts.

> **Important:** If you choose Option B, you must complete the login step before demoing. Doing it live on stage adds unnecessary risk.

---

**NVIDIA Build API key (Scenario 2):**

1. Go to [build.nvidia.com](https://build.nvidia.com) and create an account (or sign in)
2. Go to [build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys)
3. Click **Generate API Key** and copy it (starts with `nvapi-...`)
4. Paste it into `~/sbx-demo/opencode-kimi/opencode.json`:

```bash
# Replace YOUR_NVIDIA_API_KEY below
sed -i '' 's/"apiKey": ".*"/"apiKey": "YOUR_NVIDIA_API_KEY"/' \
  ~/sbx-demo/opencode-kimi/opencode.json
```

The sandbox mounts this file directly, so the key will be available when OpenCode starts.

---

**Telegram bot + user ID (Scenario 3):**

You need two things: a **bot token** and your **Telegram user ID**.

**Step A — Create a Telegram bot:**

1. Install Telegram on your phone (or use [web.telegram.org](https://web.telegram.org)) and create an account if you don't have one
2. Search for **@BotFather** and start a chat with it
3. Send `/newbot`
4. BotFather will ask for a **name** (display name, e.g. `My Demo Bot`) — type one and send
5. BotFather will ask for a **username** (must end in `bot`, e.g. `mydemo_nvidia_bot`) — type one and send
6. BotFather replies with your **bot token** — it looks like `1234567890:AAH...` — copy it

**Step B — Get your Telegram user ID:**

1. Search for **@userinfobot** in Telegram and start a chat
2. Send any message (e.g. `/start`)
3. It replies with your profile info — copy the **Id** number (e.g. `123456789`)

**Step C — Configure NanoClaw:**

```bash
# Write the .env file (replace the placeholders)
cat > ~/sbx-demo/nanoclaw-telegram/nanoclaw/.env << EOF
TELEGRAM_BOT_TOKEN=<your-bot-token>
TELEGRAM_USER_ID=<your-user-id>
ANTHROPIC_API_KEY=proxy-managed
EOF
```

The start script reads `TELEGRAM_USER_ID` from `.env` and automatically registers your private chat as the **main group** so the bot responds to your messages immediately (no trigger needed).

### 3 — Create the three sandboxes

```bash
sbx create claude  --name claude-claude-demo  ~/sbx-demo/claude-demo
sbx create opencode --name opencode-opencode-kimi ~/sbx-demo/opencode-kimi
sbx create shell   --name shell-nanoclaw-telegram ~/sbx-demo/nanoclaw-telegram
```

### 4 — Configure network policies

Each sandbox is deny-by-default. Allow only the specific endpoints each demo needs:

```bash
# Scenario 2 — Allow NVIDIA NIM API for OpenCode
sbx policy allow network integrate.api.nvidia.com

# Scenario 3 — Allow Telegram API for NanoClaw
sbx policy allow network api.telegram.org

# Scenario 3 — Allow Debian package repos (needed to build the agent container image)
sbx policy allow network "deb.debian.org:80,security.debian.org:80"
sbx policy allow network "*.debian.org"
```

> **If you chose Option B (OAuth login):** run the login steps from step 2 now, before proceeding.

### 5 — Build the NanoClaw agent container image

NanoClaw spawns Claude inside a Docker-in-Docker container. The image must be built inside the sandbox before the bot can respond to messages:

```bash
sbx exec shell-nanoclaw-telegram -- bash -c \
  "cd ~/sbx-demo/nanoclaw-telegram/nanoclaw && ./container/build.sh"
```

This takes 1–2 minutes. You should see `Successfully tagged nanoclaw-agent:latest` at the end.

### 6 — Initialize the OpenCode workspace

OpenCode requires a git repository in the workspace. Run these once:

```bash
sbx exec opencode-opencode-kimi -- bash -c \
  "cd ~/sbx-demo/opencode-kimi && git init && git add -A && git commit -m 'init'"
```

---

## Before You Start — Preflight

Run these checks 10 minutes before the demo:

```bash
# Verify all 3 demo sandboxes are present and running
sbx ls

# Expected output includes:
#   claude-claude-demo      claude   running  ~/sbx-demo/claude-demo
#   opencode-opencode-kimi  opencode running  ~/sbx-demo/opencode-kimi
#   shell-nanoclaw-telegram shell    running  ~/sbx-demo/nanoclaw-telegram
```

---

## START HERE — Before each demo run

Run these each time you present the demo:

```bash
# 1. Start NanoClaw (builds agent image, registers group, starts the bot)
sbx run shell-nanoclaw-telegram
# Inside the sandbox:
cd ~/sbx-demo/nanoclaw-telegram
./start-nanoclaw.sh
# Once you see "NanoClaw running", press Ctrl+C and background it:
# Or run it detached from the host:
# sbx exec -d shell-nanoclaw-telegram -- bash -c \
#   "cd ~/sbx-demo/nanoclaw-telegram && ./start-nanoclaw.sh > /tmp/nanoclaw.log 2>&1"

# 2. Verify all 3 sandboxes are up
sbx ls
```

That's it. Then follow the scenarios below.

---

## SCENARIO 1 — Claude in an Isolated Sandbox

**Sandbox:** `claude-claude-demo`
**Workspace:** `~/sbx-demo/claude-demo`
**Time:** ~5 minutes

### Step 1 — Show the sandbox list

```bash
sbx ls
```

> **CALLOUT — Benefits to highlight:**
> Each sandbox is an isolated VM with its own filesystem, network, and process space.
> You can run multiple agents simultaneously without them interfering.

---

### Step 2 — Start Claude in the sandbox

```bash
sbx run claude-claude-demo
```

Claude opens in the `~/sbx-demo/claude-demo` workspace.

---

### Step 3 — Demonstrate network policy: blocked vs allowed

Ask Claude directly (type in the Claude UI):

```
curl amd.com for me please
```

Claude will try and report back:
```
Blocked by network policy: matched rule <default policy>
```

Then try a site that should also be blocked:
```
try curling google.com
```

> **CALLOUT — Network isolation:**
> The proxy enforces a **deny-by-default** policy. Only domains explicitly
> allowed via `sbx policy allow network` are reachable. The AI agent can
> only talk to services you've approved — no data exfiltration, no surprise
> package installs from untrusted registries.

---

### Step 4 — Show that the API key is NOT in the container

Ask Claude to check its own environment:

```
run: env | grep -i anthropic
```

Expected output: **nothing**. The variable doesn't exist in the container at all.

```
also run: env | grep -i api
```

Again — nothing. No keys, no tokens, no secrets anywhere in the environment.

> **CALLOUT — Zero-secret containers:**
> The API key is not masked, not hidden, not "proxy-managed" — it simply
> **does not exist inside the container**. Authentication happens at the
> HTTP layer: the proxy on the host intercepts outbound requests and
> injects the key before forwarding them. There is nothing in the container
> to steal, even if the agent is fully compromised.

---

### Step 5 — Show Claude working normally

Ask Claude to improve the Fibonacci function (it will use the API normally via the proxy):

```
> Add memoization to the fibonacci function in main.py
```

Claude edits the file — proof the API works perfectly despite the sandbox isolation.

> **CALLOUT — Full functionality, zero compromise:**
> Isolation doesn't mean limitation. The agent does its job, the proxy
> handles auth, and your secrets stay safe.

---

## SCENARIO 2 — OpenCode + NVIDIA NIM (Kimi K2.5) in Zed

**Sandbox:** `opencode-opencode-kimi`
**Workspace:** `~/sbx-demo/opencode-kimi`
**Time:** ~5 minutes

### What we're showing

OpenCode running in a Docker Sandbox, powered by **Kimi K2.5** via **NVIDIA NIM**
(instead of Anthropic). Same sandbox security — different AI provider.

---

### Step 1 — Open the workspace in Zed

```bash
open ~/sbx-demo/opencode-kimi
# Or: zed ~/sbx-demo/opencode-kimi
```

Point to the `opencode.json` in the project:

```json
{
  "provider": {
    "nvidia-nim": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "NVIDIA NIM",
      "options": {
        "baseURL": "https://integrate.api.nvidia.com/v1"
      },
      "models": {
        "moonshotai/kimi-k2.5": { "name": "Kimi K2.5" }
      }
    }
  },
  "model": "nvidia-nim/moonshotai/kimi-k2.5"
}
```

> **CALLOUT — Provider flexibility:**
> Docker Sandboxes is **model-agnostic**. Swap Anthropic for NVIDIA NIM,
> OpenAI, Groq, or any OpenAI-compatible API — same security guarantees.

---

### Step 2 — Open agent panel in Zed

Press **`Cmd+Shift+O`** (or `Ctrl+Shift+O` on Linux) to open agent thread.

Select agent: **`opencode-nvidia-kimi`**

> **CALLOUT — Zed ACP protocol:**
> Zed communicates with OpenCode using the **Agent Communication Protocol (ACP)**
> over stdio. The wrapper script at `~/.config/zed/agents/opencode-nvidia-sandbox.sh`
> transparently bridges Zed → Docker Sandbox. From Zed's perspective,
> it's just calling a local script.

---

### Step 3 — Verify Kimi K2.5 is active

Type in the Zed agent panel:

```
What model are you? Summarize what Kimi K2.5 is good at.
```

Expected response: Kimi K2.5 identifies itself and describes its multimodal,
200K-context, agentic capabilities.

> **CALLOUT — NVIDIA NIM:**
> NVIDIA NIM provides GPU-accelerated inference for open-weight models like
> Kimi K2.5. You get enterprise-grade throughput with the flexibility of
> open models — and the sandbox keeps the API key and network access
> fully controlled.

---

### Step 4 — Show the sandbox protecting the NVIDIA API key

In the sandbox:

```bash
sbx exec opencode-opencode-kimi env | grep NVIDIA
# → (empty — the key is in opencode.json, inside the isolated container)

sbx exec opencode-opencode-kimi -- cat ~/sbx-demo/opencode-kimi/opencode.json | grep apiKey
# Shows the key is scoped to the sandboxed workspace, not accessible to the host shell
```

> **CALLOUT — Scope and containment:**
> Each sandbox has a specific, fixed set of allowed network destinations.
> The NVIDIA API endpoint (`integrate.api.nvidia.com`) is explicitly
> allow-listed. No other outbound connections are permitted.

---

## SCENARIO 3 — NanoClaw: AI Personal Assistant via Telegram

**Sandbox:** `shell-nanoclaw-telegram`
**Workspace:** `~/sbx-demo/nanoclaw-telegram`
**Time:** ~5 minutes

### What we're showing

**NanoClaw** is a WhatsApp/Telegram-to-Claude bridge. It runs **entirely inside a
Docker Sandbox**, connecting to Telegram through the proxy without exposing
API keys to the container.

Architecture:
```
Telegram → NanoClaw (sandbox) → Docker-in-Docker → Claude agent container → Anthropic API
                                       ↑
                        host.docker.internal:3128 (proxy injects ANTHROPIC_API_KEY)
```

---

### Step 1 — Start the sandbox

```bash
sbx run shell-nanoclaw-telegram
```

> **CALLOUT — Non-coding agents:**
> Docker Sandboxes isn't just for coding assistants. Any Node.js, Python,
> or compiled application that calls an AI API can run here with the
> same isolation and key-management benefits.

---

### Step 2 — Show that setup was automatic

```bash
ls ~/sbx-demo/nanoclaw-telegram/
# → nanoclaw/   (cloned and built on first login)

ls nanoclaw/dist/
# → compiled TypeScript output

cat nanoclaw/.env
# → ANTHROPIC_API_KEY=proxy-managed
#   TELEGRAM_BOT_TOKEN=<configured>
```

> **CALLOUT — Template-based provisioning:**
> The sandbox was created from a pre-built template image.
> On first login, an auto-init script ran: cloned the repo, installed
> dependencies, applied proxy patches, and built everything.
> Zero manual setup.

---

### Step 3 — Start NanoClaw

```bash
cd ~/sbx-demo/nanoclaw-telegram
./start-nanoclaw.sh
```

Expected output:

```
[nanoclaw] Telegram adapter initialized
[nanoclaw] Listening for messages from @nanoclaw_bot
[nanoclaw] ANTHROPIC_API_KEY: proxy-managed ← will be injected by proxy
```

> **CALLOUT — Proxy-managed secrets in real applications:**
> NanoClaw's `.env` has `ANTHROPIC_API_KEY=proxy-managed` — literally that string.
> When NanoClaw spawns Claude agent containers (via Docker-in-Docker) and those
> containers make requests to `api.anthropic.com`, the proxy substitutes the
> real key. The key **never appears** in any config file, environment variable
> dump, or log file inside the container hierarchy.

---

### Step 4 — Live demo: send a message via Telegram

On your phone, open Telegram and send a message to the bot:

```
@nanoclaw_bot Hello! Can you help me write a Python sorting function?
```

Show the response arriving in Telegram. Switch to the sandbox terminal to show the request flow:

```bash
sbx network log shell-nanoclaw-telegram
# → shows api.anthropic.com requests being proxied with injected key
```

> **CALLOUT — Observable security:**
> The network log shows every outbound connection the sandbox makes.
> Security teams can audit exactly what the AI agent is doing on the network —
> no surprises, no shadow traffic.

---

## Demo Summary — Key Messages

| Scenario | Technology | Key Security Feature |
|----------|-----------|---------------------|
| Claude Network Policy | Claude Code + Docker Sandbox | Deny-by-default network, zero-secret containers |
| OpenCode + NVIDIA NIM | OpenCode + Kimi K2.5 + Zed ACP | Provider-agnostic isolation, allow-listed API endpoints |
| NanoClaw Telegram Bot | NanoClaw + Docker-in-Docker | Proxy key injection through nested containers |

### The Three Security Pillars (repeat throughout)

1. **Network isolation** — agents can only reach explicitly allowed domains
2. **Zero-secret containers** — API keys never stored inside the sandbox
3. **Observable** — every network request is logged and auditable

---

## Appendix — Sandbox Quick Reference

```bash
# List all sandboxes
sbx ls

# Start a sandbox
sbx run <sandbox-name>

# Run a one-off command
sbx exec <sandbox-name> -- <command>

# Check network logs
sbx network log <sandbox-name>

# Update network policy
sbx policy allow network example.com
sbx policy allow network "example.com:80"   # specific port
sbx policy allow network "*.example.com"    # wildcard
```

### Demo Sandbox Names

| Sandbox | Command to start |
|---------|-----------------|
| Scenario 1: Claude | `sbx run claude-claude-demo` |
| Scenario 2: OpenCode + Kimi | Zed → Cmd+Shift+O → select `opencode-nvidia-kimi` |
| Scenario 3: NanoClaw | `sbx run shell-nanoclaw-telegram` |

---

## Troubleshooting

**Sandbox shows "stopped":**
```bash
sbx run <sandbox-name>
```

**NanoClaw Telegram not responding:**
- Verify bot token in `.env`: `cat ~/sbx-demo/nanoclaw-telegram/nanoclaw/.env`
- Check the agent container image is built: `sbx exec shell-nanoclaw-telegram -- docker images nanoclaw-agent`
- If missing, rebuild it: `sbx exec shell-nanoclaw-telegram -- bash -c "cd ~/sbx-demo/nanoclaw-telegram/nanoclaw && ./container/build.sh"`
- Check grammy proxy patch: `grep HttpsProxyAgent nanoclaw/src/channels/telegram.ts`
- Check NanoClaw logs: `sbx exec shell-nanoclaw-telegram -- cat /tmp/nanoclaw.log`

**NanoClaw agent container build fails (Debian 403 errors):**
- The proxy must allow Debian package repos on port 80:
  ```bash
  sbx policy allow network "deb.debian.org:80,security.debian.org:80"
  sbx policy allow network "*.debian.org"
  ```
- Then retry the build

**OpenCode Kimi 404 error:**
- Check network policy allows NVIDIA: `sbx policy allow network integrate.api.nvidia.com`
- Verify `opencode.json` model ID is `moonshotai/kimi-k2.5` (all lowercase)
- Verify the workspace has a git repo: `sbx exec opencode-opencode-kimi -- ls ~/sbx-demo/opencode-kimi/.git`

**ANTHROPIC_API_KEY not injected (shows blank, not "proxy-managed"):**
- Verify `ANTHROPIC_API_KEY` is set on the host: `echo $ANTHROPIC_API_KEY`
- Restart sandboxd: `sbx daemon restart`
