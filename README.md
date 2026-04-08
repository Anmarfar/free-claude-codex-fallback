# From Running Out of Tokens to Free Claude & Codex — Auto Fallback Gateway to Free Cloud + Local LLMs

Run out of tokens shouldn't stop your workflow.

This project introduces a local fallback gateway that automatically routes requests after you reach your token limits on Claude or Codex, through free cloud models and, if needed, local LLMs.

```
Claude / Codex → free fallback cloud models → local models
```

The system works without modifying Claude Code or Codex, requires minimal setup, and keeps full control on your machine.

**The grid stays alive.**

---

## Inspiration

This project was built on the shoulders of a great guide.

[@luongnv89](https://medium.com/@luongnv89) wrote an excellent walkthrough —
[Run Claude Code on Local/Cloud Models in 5 Minutes](https://medium.com/@luongnv89/run-claude-code-on-local-cloud-models-in-5-minutes-ollama-openrouter-llama-cpp-6dfeaee03cda) —
that showed how simple this could be.

We took that idea and extended it into a persistent, multi-agent fallback system
with automatic routing, systemd persistence, and Codex support.

Credit where it's due.

---

## For the Operator

You hit the token wall. Claude stops. Codex stops. Work stops.

This fixes that.

Install once. After that, when you hit the token wall in Claude Code or Codex,
open another terminal and run `claude-free` or `codex-free`. Continue your
work there. You do not need to log out of the normal CLI just to start the
free path.

The gateway handles the rest: it lines up free cloud models first and then
local Ollama models if needed, based on the fallback order you configured.
You can keep the default chain or change it to match your own preference.

Commands you'll actually use:

- `claude` — normal, as always
- `claude-free` — open another terminal and continue after you hit the wall
- `codex-free` — open another terminal and continue after you hit the wall
- `gateway-health` — if something feels off

A similar approach has been running successfully in production on OpenClaw.
It works.

---

## How it works

```
claude-free / codex-free
        ↓
  LiteLLM proxy (localhost:4000)
        ↓
  OpenRouter free models  (qwen3.6-plus → gpt-oss-120b → qwen3-coder → nemotron → openrouter/free)
        ↓
  Local Ollama models     (your installed models, as final fallback)
```

Both CLIs share the same backend routing policy. The gateway exposes both the Anthropic Messages API (for Claude Code) and the OpenAI Chat Completions API (for Codex), so one proxy serves both.

By default, `claude-free` passes `--model gateway-main` directly to Claude Code, bypassing shorthand resolution entirely. The config also includes explicit entries for the current Claude model IDs (`claude-sonnet-4-6`, `claude-opus-4-6`, `claude-haiku-4-5-20251001`). These cover two cases: when you pass `--model sonnet` (or similar) explicitly on the command line, and when Claude Code spawns subagents using its own default model resolution. Both paths get the full fallback chain.

---

## Fallback chain

> OpenRouter models listed were free as of April 2026 — verify current
> availability at [openrouter.ai/models](https://openrouter.ai/models?q=:free).
> You can change the cloud and local fallback order to match your own
> preference. For local Ollama fallbacks, prefer models from Ollama's `tools`
> category because coding-agent workflows depend on tool support:
> https://ollama.com/search?c=tools&page=1

| Priority | Model | Source |
|----------|-------|--------|
| 1 | openai/gpt-oss-120b:free | OpenRouter |
| 2 | nvidia/nemotron-3-super-120b-a12b:free | OpenRouter |
| 3 | qwen/qwen3-coder:free | OpenRouter |
| 4 | openrouter/free | OpenRouter (any available free model) |
| 5–N | Your local Ollama models | Local |

If a model returns an error or is unavailable, LiteLLM automatically tries the next one. No manual intervention needed. The exact sequence is yours to customize.

---

## Prerequisites

- Python 3.10+
- [LiteLLM](https://docs.litellm.ai/) installed in a virtualenv
- An [OpenRouter](https://openrouter.ai/keys) API key (free tier is sufficient)
- Claude Code CLI (`claude`) — for `claude-free`
- OpenAI Codex CLI (`codex`) — for `codex-free`
- [Ollama](https://ollama.com/) with at least one model pulled — optional, but recommended as last-resort fallback

---

## 🤖 Installation (for Claude Code / Codex agents)

You can paste this section directly into Claude Code or Codex and ask it to execute step by step.

Follow these steps exactly. Do not modify paths or introduce system-specific values.

---

### 1. Install LiteLLM

```bash
python3 -m venv ~/.local/opt/litellm-proxy
~/.local/opt/litellm-proxy/bin/pip install 'litellm[proxy]'
```

### 2. Copy config files

```bash
mkdir -p ~/.config/litellm-gateway
cp config.yaml ~/.config/litellm-gateway/config.yaml
cp gateway.env.example ~/.config/litellm-gateway/gateway.env
chmod 600 ~/.config/litellm-gateway/gateway.env
```

Edit `~/.config/litellm-gateway/gateway.env` and set your values:

```
OPENROUTER_API_KEY=sk-or-your-key-here
LITELLM_GATEWAY_KEY=sk-litellm-local-CHANGE-ME
```

`LITELLM_GATEWAY_KEY` is a local bearer token that protects the proxy. Set it to any non-empty string you choose — it never leaves your machine.

### 3. Edit config.yaml

- Update the local Ollama model names under `gateway-local-*` to match your `ollama list` output.
- Set `master_key` to match your `LITELLM_GATEWAY_KEY`.
- Verify OpenRouter free model IDs at [openrouter.ai/models](https://openrouter.ai/models?q=:free) — free model availability changes.

### 4. Install scripts

```bash
cp scripts/gateway-run    ~/.local/bin/gateway-run
cp scripts/gateway-start  ~/.local/bin/gateway-start
cp scripts/gateway-stop   ~/.local/bin/gateway-stop
cp scripts/gateway-health ~/.local/bin/gateway-health
cp scripts/claude-free    ~/.local/bin/claude-free
cp scripts/codex-free     ~/.local/bin/codex-free
chmod 755 ~/.local/bin/gateway-{run,start,stop,health} ~/.local/bin/claude-free ~/.local/bin/codex-free
```

### 5. Set up the systemd user service (recommended)

```bash
mkdir -p ~/.config/systemd/user
cp litellm-gateway.service.example ~/.config/systemd/user/litellm-gateway.service
systemctl --user daemon-reload
systemctl --user enable litellm-gateway.service
systemctl --user start litellm-gateway.service
```

The gateway will now start automatically on login.

### 6. Configure Codex (for codex-free)

Add the provider block from `codex-config.toml.example` to `~/.codex/config.toml`.

---

## 🧩 Post-install validation

After installation, verify:

```bash
gateway-health
```

Expected output:

- service: active
- gateway reachable
- models listed

Then test:

```bash
claude-free -p "Reply with exactly: ok"
codex-free exec -C /tmp --ephemeral -o /tmp/test.txt "Reply with exactly: ok"
```

Both should return:

```
ok
```

---

## Usage

```bash
# Normal Claude Code (Anthropic account, full token budget)
claude

# When you hit your token limit — run /logout inside the Claude session, then:
claude-free

# Codex via free gateway
codex-free

# Check gateway status and available models
gateway-health

# Service management
systemctl --user restart litellm-gateway.service
systemctl --user status litellm-gateway.service
journalctl --user -u litellm-gateway.service -f
```

---

## 🔧 Maintenance (for operator or LLM)

### Update OpenRouter key

```bash
nano ~/.config/litellm-gateway/gateway.env
systemctl --user restart litellm-gateway.service
```

### Update models

Edit `~/.config/litellm-gateway/config.yaml`, then:

```bash
systemctl --user restart litellm-gateway.service
```

### Check system

```bash
gateway-health
```

---

## Disclaimer

Files in this repo are clean. No secrets, no local paths, no metadata,
no nasties. Safe to clone, safe to inspect, safe to deploy.

Beyond that — this is shared knowledge, not a service.

Whatever happens after you deploy this — good, bad, unexpected,
spectacular — that's on you. Models misbehave. Free tiers disappear.
Things break in interesting ways. No guarantees are made here about
any of it.

Use at your own risk.

Knowledge shared freely. Responsibility stays with the user.

**The grid is alive.**
