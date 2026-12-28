# Local LLM + OpenClaw

Your private AI agent that remembers conversations without leaking data.

Run AI models locally with LM Studio and give them real capabilities with OpenClaw or Hermes Agent. Your AI can execute commands, access files, control the desktop (with extra setup and a vision model) and automate tasks, with the model running on your own machine instead of a cloud provider.

## What You're Setting Up

- **LM Studio** (v0.4.32) - Desktop app that runs AI models locally and serves them over an OpenAI-compatible API
- **OpenClaw** (v2026.12.x) - AI agent framework that can automate tasks on your computer using local models
- **Hermes Agent** (v1.1) - Alternative local-first agent runner by Nous Research, with self-improving skills

## Why This Setup?

You must've heard about OpenClaw, instead of using it with a company owned LLM on cloud, consider a more privacy focused option.

🔒 **Privacy** — The model and your agent's data stay on your machine (chat apps like Discord, Telegram and WhatsApp still carry the messages you send through them)

🧠 **Persistent memory** — Your AI remembers past conversations

⚡ **Real actions** — Not just chat, but actual task execution

🛡️ **Security audits** — Built-in tools to harden your setup

## Quick Start

### 1. Get LM Studio Running

**Windows:**
```powershell
irm https://lmstudio.ai/install.ps1 | iex
```
Or download from https://lmstudio.ai/download and run the installer.

**Linux:**
```bash
curl -fsSL https://lmstudio.ai/install.sh | bash
```
This installs the `lms` CLI and the `llmster` headless inference engine. For the GUI, download the AppImage from https://lmstudio.ai/download.

**Mac:**
```bash
curl -L -o lm-studio.dmg "https://lmstudio.ai/download/latest/darwin/arm64"
open lm-studio.dmg
```
LM Studio needs an Apple Silicon Mac with macOS 14 or newer; Intel Macs are not supported.

Download a model, load it with a long context, and start the server:
```bash
lms get qwen/qwen3.5-9b
lms load qwen/qwen3.5-9b --context-length 64000
lms server start --port 1234
```
Or use the GUI: download a model in the Discover tab, then go to the Developer tab and start the server.

Pick a model that fits your machine (see the table below). OpenClaw needs one that supports tool use, with at least 16K context.

LM Studio serves models on `localhost:1234`.

### 2. Get OpenClaw

**Linux / macOS / WSL2:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

The installer starts onboarding (run `openclaw onboard` if it doesn't). Pick LM Studio as your provider, accept `localhost:1234` as the server, and select your loaded model.

### 3. Start Everything

Make sure LM Studio's Server is running. If you let onboarding keep OpenClaw running in the background, the gateway is already up (check with `openclaw gateway status`). Otherwise start it and leave the terminal open:

```bash
openclaw gateway --port 18789
```

Then, in another terminal, open the web UI:

```bash
openclaw dashboard
```

### 4. Harden Your Setup

```bash
openclaw security audit
openclaw security audit --fix
```

This checks your setup for risky settings and applies the safe fixes (it does not change tokens, tools or network exposure).

## Recommended Local Models (December 2026)

| Model | Size | Best For | VRAM Needed |
|---|---|---|---|
| Qwen4 (35B MoE) | 35B | Newest Qwen, coding and agentic work | 24 GB+ |
| Qwen 3.8 (27B) | 27B | Daily driver, coding, agentic work | 24 GB |
| Qwen 3.5 (9B) | 9B | Tool use on smaller GPUs | 8-12 GB |
| Gemma 4 (12B) | 12B | Great generalist, creative writing | 8-16 GB |
| gpt-oss (20B) | 20B | Reasoning and tool calling | 16 GB |
| Phi-4 Mini (3.8B) | 3.8B | Quick chat on low memory (not for agent tools) | 4 GB |

VRAM figures are rough, for 4-bit versions with a modest context. Agents need a long context (64k tokens if it fits), which adds to it. `lms load <model> --context-length 64000 --estimate-only` tells you whether a model fits. Browse more at https://lmstudio.ai/models.

## Alternatives Worth Knowing

| Tool | What It Does | Role |
|---|---|---|
| [Ollama](https://ollama.ai) | Headless CLI model server | LM Studio alternative (no GUI) |
| [Jan.ai](https://jan.ai) | Privacy-first desktop chat UI | LM Studio alternative (with GUI) |
| [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) | Terminal code execution agent | Interactive coding agent |
| [Aider](https://aider.chat) | Git-integrated coding agent | Pair programming tool |
| [AnythingLLM](https://anythingllm.com) | Desktop RAG & knowledge base | Document QA & chat |

All of these can use the same local LM Studio or Ollama backend.

## Full Guides

- [LM Studio Setup](docs/lm-studio-setup.md)
- [OpenClaw Setup](docs/openclaw-setup.md)
- [Hermes Agent Setup](docs/hermes-agent-setup.md)
- [Connect to Telegram](docs/connect-telegram.md)
- [Connect to Discord](docs/connect-discord.md)
- [Connect to WhatsApp](docs/connect-whatsapp.md)
- [Security Guide](docs/security.md)

## ⚠️ Security Notice

OpenClaw runs with high system privileges (shell, filesystem, credentials). Many critical vulnerabilities were disclosed in 2026. Always:

1. Run `openclaw security audit --fix` after installation
2. Keep the gateway on loopback (`gateway.bind: "loopback"`; Docker is different, see the Security Guide)
3. Use strong auth tokens
4. Run in a container or VM if possible
5. Keep OpenClaw updated

See [Security Guide](docs/security.md) for full details.

## License

[MIT](LICENSE)

Done. Enjoy your private AI. 🔒
