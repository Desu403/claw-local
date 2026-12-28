# OpenClaw Setup

OpenClaw is an AI agent framework. You point it at a local model (like LM Studio) and it can automate tasks on your computer — click things, run commands, manage files, whatever you teach it to do.

**Current version:** v2026.12.x

## Before Starting

You need:
- LM Studio running with a model loaded
- LM Studio's Server active on port 1234
- A model that supports tool use, loaded with at least 16K context (32K or more for guided setup)

The installer sets up Node.js if you don't have a suitable version (24.16+ or 26.1+). If you manage Node yourself, use 24.24.0+ or 26.15.1+ for the security fixes.

## Install

**Recommended (one-liner), Linux / macOS / WSL2:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

The installer starts onboarding. Run `openclaw onboard` if it doesn't.

**Docker** (needs Git and Docker with Compose v2):
```bash
git clone https://github.com/openclaw/openclaw
cd openclaw
./scripts/docker/setup.sh
```

This builds the image locally (needs at least 6 GB of RAM). To use the pre-built image instead, run this in the same folder:
```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./scripts/docker/setup.sh
```

The script runs onboarding and starts the gateway. Open `http://127.0.0.1:18789` and paste the gateway token it wrote to `.env`.

Inside a container, `localhost` is the container, so LM Studio is at `http://host.docker.internal:1234/v1`, and it has to listen on an address Docker can reach:
```bash
lms server start --port 1234 --bind 0.0.0.0
```
That also exposes it to your network, so turn on **Require Authentication** in LM Studio (Developer > Server Settings) and firewall the port. With Docker, run CLI commands from the repo folder as `docker compose run --rm openclaw-cli <command>`.

**From source (pnpm):**
```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
corepack enable
pnpm install && pnpm build && pnpm ui:build
pnpm add --global "openclaw@link:$PWD"
openclaw onboard --install-daemon
```

## Configure

The easiest way is the interactive onboard command:
```bash
openclaw onboard
```

Select LM Studio as your provider, accept `localhost:1234` as the server, and pick your loaded model.

### Non-interactive setup

```bash
openclaw onboard \
  --non-interactive \
  --accept-risk \
  --skip-health \
  --auth-choice lmstudio \
  --custom-base-url http://localhost:1234/v1 \
  --custom-model-id qwen/qwen3.8-27b
```

`--accept-risk` confirms that you understand the agent can run commands on this computer. Add `--lmstudio-api-key` only if you turned on authentication in LM Studio.

### Manual config

OpenClaw reads from `~/.openclaw/openclaw.json` (Linux/Mac) or `%USERPROFILE%\.openclaw\openclaw.json` (Windows).

```json
{
  "gateway": {
    "mode": "local",
    "bind": "loopback",
    "auth": {
      "mode": "token",
      "token": "a-long-random-string"
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "lmstudio/qwen/qwen3.8-27b"
      }
    }
  },
  "models": {
    "providers": {
      "lmstudio": {
        "baseUrl": "http://127.0.0.1:1234/v1",
        "apiKey": "lm-studio",
        "api": "openai-completions",
        "models": [
          { "id": "qwen/qwen3.8-27b", "name": "Qwen 3.8 27B", "contextWindow": 64000, "maxTokens": 8192 }
        ]
      }
    }
  }
}
```

Key parts:
- `mode: local` — the gateway runs on this computer
- `bind: loopback` — only this computer can connect
- `baseUrl` — where LM Studio is
- `primary` — `lmstudio/` followed by the model's id in LM Studio
- `token` — full access to your agent, so make it long and random: `openssl rand -hex 32`

## Run It

If you let onboarding keep OpenClaw running in the background, it is already up:
```bash
openclaw gateway status
```

Otherwise run it in a terminal:
```bash
openclaw gateway --port 18789
```

Then open the web UI, from another terminal:
```bash
openclaw dashboard
```

## Built-in Tools

```bash
openclaw update          # Update to the newest version
openclaw doctor          # Diagnose issues
openclaw security audit  # Check for risky settings
openclaw security audit --fix  # Apply the safe fixes
openclaw config set <key> <value>  # Change settings
```

## Messaging Integrations

OpenClaw now has built-in channel support — no separate bot scripts needed:

```bash
openclaw channels add --channel discord
openclaw channels add --channel telegram
openclaw channels login --channel whatsapp
```

See the individual connection guides for details.
