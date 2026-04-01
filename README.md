# paperclip-model-watchdog

**Run your Paperclip AI agents for $0/mo in model costs.**

A Paperclip agent that monitors free models on OpenRouter, detects when models disappear or degrade, and automatically swaps your agents to the best available alternative.

## The Problem

You're running a team of AI agents on [Paperclip](https://github.com/paperclipai/paperclip). Each agent uses an LLM — and those API calls add up fast. Meanwhile, OpenRouter offers dozens of free models that are genuinely capable, but:

- Free models come and go without notice
- Quality varies wildly between them
- You don't have time to manually track which ones are best
- When a free model disappears, your agents break

## The Solution

The Model Watchdog is a Paperclip agent that:

1. **Audits** the free model landscape on OpenRouter every 2 weeks
2. **Detects** when a model your agents use is no longer available
3. **Auto-swaps** to the best alternative immediately — no downtime
4. **Recommends** upgrades when better free models appear
5. **Reports** what changed and why

It runs on a free model itself.

## Setup

### Prerequisites

- A running [Paperclip](https://github.com/paperclipai/paperclip) instance
- [OpenCode CLI](https://github.com/opencode-ai/opencode) installed in your Paperclip container
- An [OpenRouter API key](https://openrouter.ai/keys) (free to create)

### Step 1: Add OpenRouter to your Paperclip container

Add to your `docker-compose.yml` under the server service environment:

```yaml
OPENROUTER_API_KEY: "${OPENROUTER_API_KEY:-}"
```

Add to your `.env`:

```
OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

Recreate the container:

```bash
docker compose up -d server
```

### Step 2: Fix OpenCode cache permissions

```bash
docker exec your-server-container chown -R node:node /paperclip/.cache/opencode
docker exec your-server-container chown -R node:node /paperclip/.local/share/opencode
```

### Step 3: Create the agent

Copy `AGENTS.md` to your Paperclip projects directory:

```bash
docker exec your-server-container mkdir -p /paperclip/projects/agents/openrouter-model-auditor
docker cp AGENTS.md your-server-container:/paperclip/projects/agents/openrouter-model-auditor/AGENTS.md
```

Then in the Paperclip UI, create a new agent:

| Setting | Value |
|---|---|
| **Name** | OpenRouter Model Auditor |
| **Adapter** | OpenCode (local) |
| **Model** | `openrouter/qwen/qwen3.6-plus-preview:free` (or any free model) |
| **Working directory** | `/paperclip/projects` |
| **Instructions file** | `/paperclip/projects/agents/openrouter-model-auditor/AGENTS.md` |
| **Skip permissions** | Enabled |
| **Heartbeat interval** | 1209600 (14 days) |

### Step 4: Switch your agents to free models

Once OpenRouter is configured, you can switch any agent from `claude_local` to `opencode_local` in the Paperclip UI or via SQL:

```sql
UPDATE agents
SET adapter_type = 'opencode_local',
    adapter_config = jsonb_set(adapter_config, '{model}', '"openrouter/qwen/qwen3.6-plus-preview:free"'::jsonb)
WHERE name = 'Your Agent Name';
```

## Which agents should use free models?

Not every agent should move off a premium model. Here's a general guide:

| Agent Role | Recommended Model Tier |
|---|---|
| Content writing, editing, SEO | Free (e.g., Qwen 3.6 Plus) |
| Community management, growth | Free (e.g., Qwen 3.6 Plus) |
| Analytics, data processing | Free code model (e.g., Qwen3 Coder) |
| Sales, partnerships, outreach | Free (e.g., Qwen 3.6 Plus) |
| Code generation, engineering | Codex or free code model |
| CEO, strategy, architecture | Keep on Claude/premium |

## How the Watchdog selects models

It evaluates free models on these criteria (in priority order):

1. **Weekly token volume** — high usage = battle-tested reliability
2. **Context window** — minimum 64K, prefers 128K+
3. **Release date** — newer models generally outperform older ones
4. **Provider reputation** — Google, NVIDIA, Qwen, Meta, DeepSeek, StepFun
5. **Specialization** — code models for technical agents, general models for content

## What the Watchdog reports

After each audit:

```
## Model Audit Report — 2026-04-01

### Current Agent Models
| Agent | Current Model | Status |

### Actions Taken
- [Any swaps performed and why]

### Recommendations
- [Any upgrades worth making]

### Top 5 Free Models Right Now
| Rank | Model | Weekly Tokens | Context | Released |
```

## Results

We went from 17 agents on a Claude Max subscription to just 3:

| Adapter | Agents | Monthly Cost |
|---|---|---|
| Claude (premium) | 3 strategic agents | Subscription |
| Codex | 4 engineering agents | Subscription |
| OpenRouter (free) | 10 agents | **$0** |

**82% reduction in premium model usage.**

## License

MIT

## Credits

Built for the [Paperclip](https://github.com/paperclipai/paperclip) community.
