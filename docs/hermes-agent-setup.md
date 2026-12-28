# Hermes Agent Setup

Hermes Agent is an open-source, local-first AI agent runner by Nous Research. It can connect to any local LLM, execute code, automate tasks, and continuously improve itself by creating reusable skills.

**Current version:** v1.1 (December 2026)

## Hermes vs OpenClaw (Quick Difference)

- **OpenClaw**: Background daemon, messaging app integrations, browser-based UI
- **Hermes Agent**: Terminal and desktop app, self-improving skills, MCP support
- Both can point to **LM Studio** or **Ollama** so your model stays local.

## Before Starting

You need:
- LM Studio or Ollama running with a model loaded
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

For Ollama, pick it in the same menu, or choose a custom endpoint with `http://localhost:11434/v1`.

Hermes can also download and run models itself, without LM Studio: `hermes model` → **Local models**.

### Config files

Hermes stores config in:
- Settings: `~/.hermes/config.yaml`
- Secrets: `~/.hermes/.env`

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
- Start with 9B-14B models if your machine can handle them
- Use Q4/Q5 quantized versions for lower VRAM
- Set context length to 64k+ tokens for reliable tool calling

## Run Hermes Agent

```bash
hermes
```

That's it. Opens the interactive TUI.

Or start the web UI:
```bash
hermes webapp
```

## Self-Improving Skills

Hermes automatically creates reusable skill files when it solves tasks. These are saved locally and loaded in future sessions, so it gets better over time without any cloud training.

## Verify Setup

```bash
hermes doctor
```

Checks LLM connectivity, tool availability, and environment health.

### Quick test

```bash
hermes chat --oneshot -q "Reply with exactly: HERMES_OK"
```

Expected output: `HERMES_OK`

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
