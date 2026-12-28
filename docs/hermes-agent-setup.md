# Hermes Agent Setup

Hermes Agent is an open-source, local-first AI agent runner by Nous Research. It can connect to any local LLM, execute code, automate tasks, and save what it learns as reusable skills.

**Current version:** v1.1 (December 2026)

## Hermes vs OpenClaw (Quick Difference)

- **OpenClaw**: Background daemon, messaging app integrations, browser-based UI
- **Hermes Agent**: Terminal, desktop and web app (messaging integrations too), self-improving skills, MCP support
- Both can point to **LM Studio** or **Ollama** so your model stays local.

## Before Starting

You need:
- LM Studio or Ollama running with a tool-capable model loaded
- A context length of at least 64,000 tokens (Hermes refuses smaller ones)
- The server active (`http://127.0.0.1:1234` for LM Studio, `http://127.0.0.1:11434` for Ollama)

## Install Hermes Agent

**Linux / macOS / WSL2:**
```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iex (irm https://hermesagent.com/install.ps1)
```

**Update existing install:**
```bash
hermes update
```

## Configure for LM Studio

Run the interactive model picker:
```bash
hermes model
```

Select **LM Studio**, press Enter to use `http://localhost:1234/v1`, and pick one of the models it finds. If you turned on authentication in LM Studio, enter its key when asked.

Load the model with a long context first, 64k if it fits:
```bash
lms load qwen/qwen3.8-27b --context-length 64000
```

For Ollama, choose a custom endpoint with `http://localhost:11434/v1`, and start Ollama with a long context (`OLLAMA_CONTEXT_LENGTH=64000 ollama serve`).

If Hermes runs inside WSL2 and LM Studio runs on Windows, `localhost` may not reach it; see the WSL2 networking notes in the [Hermes docs](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/integrations/providers.md#wsl2-networking-windows-users).

Hermes can also download and run models itself, without LM Studio: `hermes model` → **Local models**.

### Config files

Hermes stores config in `~/.hermes/` (`%LOCALAPPDATA%\hermes\` on native Windows):
- Settings: `config.yaml`
- Secrets: `.env`

Change settings with `hermes setup` or `hermes config set` instead of editing by hand; `hermes config` shows the current ones.

## MCP (Model Context Protocol) Support

Add MCP servers with `hermes mcp add`. It connects, lists the tools and lets you pick which ones to allow:

```bash
hermes mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /home/you/projects
hermes mcp add deepwiki --url https://mcp.deepwiki.com/mcp
```

Tools get the server's name in front (`mcp_filesystem_read_file`), so you can tell them apart.

## Pick the Right Model

See the [recommended models](lm-studio-setup.md#recommended-models-december-2026) in the LM Studio guide. Hermes also works with cloud models (Nous Portal, OpenRouter, OpenAI, Anthropic and others), but then your conversations leave your computer.

Tips:
- Start with 9B-14B models if your machine can handle them with the 64k context
- Use Q4/Q5 quantized versions for lower VRAM
- Keep the context length at 64k tokens or more

## Run Hermes Agent

```bash
hermes
```

That's it. Opens the interactive TUI.

Or open it in your browser:
```bash
hermes webapp
```

## Self-Improving Skills

When Hermes works out a non-trivial workflow, it can save it as a skill file. Skills are stored locally and available in future sessions, so it gets better over time without any cloud training.

## Verify Setup

```bash
hermes doctor
```

Checks LLM connectivity, tool availability, and environment health.

### Quick test

```bash
hermes -z "Reply with exactly: HERMES_OK"
```

Expected output: `HERMES_OK` (small models may add a few extra words; any answer means the connection works)

## Troubleshooting

**Cannot connect to LM Studio:**
- Check LM Studio Server tab is running
- Confirm URL is `http://127.0.0.1:1234/v1`
- Run `curl http://127.0.0.1:1234/v1/models`

**Model not found:**
- Load the model in LM Studio first
- Check model ID matches with `hermes model`

**Slow responses:**
- Switch to a smaller model
- Close other GPU/CPU heavy apps

Done. Hermes is now running locally with LM Studio.
