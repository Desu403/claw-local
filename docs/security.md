# Security Guide

OpenClaw runs with high system privileges — shell execution, filesystem access, and credential access. Take security seriously.

## Known CVEs (2026)

| CVE | Severity | Description | Fixed In |
|---|---|---|---|
| CVE-2026-25253 | High (8.8) | One-click remote code execution through a malicious link | 2026.1.29 |
| CVE-2026-22172 | Critical (9.9) | Connections could give themselves admin rights | 2026.3.12 |
| CVE-2026-32922 | Critical (9.9) | Privilege escalation through device tokens | 2026.3.11 |
| CVE-2026-33579 | Critical | Missing validation in `/pair approve` | 2026.3.28 |
| CVE-2026-41294 | Critical (9.6) | A `.env` file in the working folder could take over the config | 2026.3.28 |
| CVE-2026-44109 | Critical (9.8) | Feishu webhooks were not validated properly | 2026.4.15 |
| CVE-2026-44115 | High (8.8) | Shell commands could get past the exec allowlist | 2026.4.22 |
| CVE-2026-44118 | High (7.8) | MCP loopback privilege escalation | 2026.4.22 |
| CVE-2026-53836 | High (8.8) | Shortened PowerShell encoded-command flags could get past the exec allowlist | 2026.5.12 |
| CVE-2026-100580 | High (8.8) | The cron tool accepted disguised commands | 2026.7.1 |
| CVE-2026-100570 | High (7.8) | A workspace could run code during Gmail setup | 2026.8.1 |

These are the most serious ones, not all of them. The full list is on [GitHub's advisory page](https://github.com/openclaw/openclaw/security/advisories). You need at least 2026.8.1 to have every fix above.

**Always keep OpenClaw updated.** Run `openclaw update` regularly.

Keep Node.js updated too: use 24.24.0+ or 26.15.1+. Node 26 releases before 26.15.1 are affected by CVE-2026-143945, a critical memory corruption bug in `JSON.parse`.

## Hardening Checklist

### 1. Run the built-in audit

```bash
openclaw security audit
openclaw security audit --fix
```

### 2. Bind to localhost only

In `~/.openclaw/openclaw.json`, `gateway.bind` should be `"loopback"` (the default).

Docker is different: the gateway has to listen on all interfaces inside the container, or the published port stops working. Limit it on the host side instead, with `OPENCLAW_GATEWAY_PORT=127.0.0.1:18789` in the repo's `.env`, then recreate the container (`docker compose up -d openclaw-gateway`).

For remote access, use Tailscale or SSH tunnels.

### 3. Use strong auth tokens

Put a long random string in `gateway.auth.token` (`openssl rand -hex 32`). Whoever has it controls your agent.

### 4. Restrict commands (allowlist)

By default, commands run without asking. Set the exec mode in `openclaw.json`. With `ask`, commands on your allowlist run and everything else waits for your approval; with `allowlist`, everything else is refused:
```json
{ "tools": { "exec": { "mode": "ask" } } }
```

### 5. Scope filesystem access

Limit the file tools to the agent's workspace:
```json
{ "tools": { "fs": { "workspaceOnly": true } } }
```
This does not limit shell commands, so keep exec on `ask` or use a sandbox. Don't give the agent access to `~/.ssh`, `~/.gnupg`, or similar.

### 6. Run in a container

The safest setup is running OpenClaw inside Docker or a VM (see the Docker notes in the [OpenClaw guide](openclaw-setup.md#install)):
```bash
git clone https://github.com/openclaw/openclaw
cd openclaw
./scripts/docker/setup.sh
```

### 7. Use a dedicated user account

Run the gateway under a restricted, non-root service user.

### 8. Messaging channel access control

Always use `dmPolicy: "allowlist"` and restrict `allowFrom` to your own accounts:
```json
{
  "channels": {
    "whatsapp": {
      "enabled": true,
      "dmPolicy": "allowlist",
      "allowFrom": ["+1234567890"]
    }
  }
}
```

### 9. LM Studio server security

- Keep LM Studio on `127.0.0.1` (default)
- Enable auth tokens if exposing on LAN
- Don't enable CORS unless actively testing
- Never expose port 1234 to the internet

### 10. Watch for prompt injection

Treat all incoming messages and web content as untrusted. A malicious prompt from Discord/Telegram/WhatsApp could trick your agent into running dangerous commands if you haven't set up proper allowlists.

## Quick Diagnostic

```bash
openclaw doctor
```

Checks connectivity, config health, and known issues.
