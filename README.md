# From Token Limits to Free Claude & Codex — Auto Fallback Gateway (Cloud + Local LLMs)

Run out of tokens shouldn't stop your workflow.

This project turns Claude Code and Codex into resilient, continuous systems by introducing a local fallback gateway that automatically routes requests through free cloud models and, if needed, local LLMs.

Instead of failing when limits are reached, your session continues seamlessly:

```
free models → fallback models → local models
```

The system works without modifying Claude Code or Codex, requires minimal setup, and keeps full control on your machine. It is designed to be simple, portable, and deployable on any environment with Claude Code or Codex installed.

Inspired by existing approaches and extended into a practical, production-ready setup, this project demonstrates how to remove single-model dependency and keep development uninterrupted.

**The grid stays alive.**

---

```
claude-free / codex-free
        ↓
  LiteLLM proxy (localhost:4000)
        ↓
  OpenRouter free models  (qwen3.6-plus → gpt-oss-120b → qwen3-coder → nemotron → openrouter/free)
        ↓
  Local Ollama models     (your installed models, as final fallback)
```

Both CLIs share the same backend routing policy. The gateway exposes both the Anthropic Messages API surface (for Claude Code) and the OpenAI Chat Completions API surface (for Codex), so one proxy serves both.

---

## Prerequisites

- Python 3.10+
- [LiteLLM](https://docs.litellm.ai/) installed in a virtualenv
- An [OpenRouter](https://openrouter.ai/keys) API key (free tier is sufficient)
- Claude Code CLI (`claude`) — for `claude-free`
- OpenAI Codex CLI (`codex`) — for `codex-free`
- [Ollama](https://ollama.com/) with at least one model pulled — optional, but recommended as the last-resort fallback

---

## Installation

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
cp scripts/gateway-run   ~/.local/bin/gateway-run
cp scripts/gateway-start ~/.local/bin/gateway-start
cp scripts/gateway-stop  ~/.local/bin/gateway-stop
cp scripts/gateway-health ~/.local/bin/gateway-health
cp scripts/claude-free   ~/.local/bin/claude-free
cp scripts/codex-free    ~/.local/bin/codex-free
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

## Fallback chain

| Priority | Model | Source |
|----------|-------|--------|
| 1 | qwen/qwen3.6-plus:free | OpenRouter |
| 2 | openai/gpt-oss-120b:free | OpenRouter |
| 3 | qwen/qwen3-coder:free | OpenRouter |
| 4 | nvidia/nemotron-3-super-120b-a12b:free | OpenRouter |
| 5 | openrouter/free | OpenRouter (any available free model) |
| 6–N | Your local Ollama models | Local |

If a model returns an error or is unavailable, LiteLLM automatically tries the next one. No manual intervention needed.

---

## Key rotation

To update your OpenRouter key:

```bash
nano ~/.config/litellm-gateway/gateway.env   # update OPENROUTER_API_KEY
systemctl --user restart litellm-gateway.service
gateway-health
```

---

## How it works

Claude Code and Codex both support pointing at a custom API endpoint via environment variables or provider config. This gateway sits at `localhost:4000` and:

- Presents the **Anthropic Messages API** at `/v1/messages` (for Claude Code)
- Presents the **OpenAI Chat Completions API** at `/v1/chat/completions` (for Codex)
- Routes all requests through the fallback chain defined in `config.yaml`
- Handles retries and model switching transparently

Claude Code also resolves shorthand model names (`sonnet`, `opus`, `haiku`) to specific model IDs before calling the API. The config includes entries for the current Claude model IDs (`claude-sonnet-4-6`, etc.) so these resolved names are handled correctly and also get the full fallback chain.

---

## Caveats

- Free model availability on OpenRouter changes frequently. If a model stops responding, update its ID in `config.yaml` and restart the service.
- The `openrouter/free` catchall (priority 5) picks any available free model on OpenRouter and is useful as a safety net but non-deterministic.
- Local Ollama fallbacks require Ollama to be running (`ollama serve`). The gateway will skip them gracefully if Ollama is not available, as long as at least one earlier model succeeds.
- No adaptive or latency-aware routing — fallback order is static. This is intentional for simplicity and predictability.
