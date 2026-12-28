# Discord Bot

Add your local AI agent to Discord. Give it tasks from your server.

## Method 1: Built-in OpenClaw Channel (Recommended)

OpenClaw now has native Discord support — no custom bot code needed.

### Setup

1. Go to https://discord.com/developers/applications and click **New Application**
2. Open **Bot** in the sidebar
3. Click **Reset Token** and copy the bot token
4. Enable **Message Content Intent** under Privileged Gateway Intents
5. **OAuth2** → URL Generator → check the `bot` and `applications.commands` scopes → under Bot Permissions check `View Channels`, `Send Messages` and `Read Message History`
6. Copy the generated URL, open it in a browser, pick your server

Then in your terminal:
```bash
openclaw channels add --channel discord
```

Paste your bot token when prompted. By default, DMs use pairing: message your bot, it replies with a code, and you approve it with `openclaw pairing approve discord <CODE>`. To allow only yourself instead, use the manual config below.

### Manage

```bash
openclaw channels list                    # View configured channels
openclaw channels status --probe          # Check connectivity
openclaw channels remove --channel discord # Turn it off (add --delete to erase its settings)
```

### Config (manual)

In `~/.openclaw/openclaw.json`:
```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_DISCORD_BOT_TOKEN",
      "dmPolicy": "allowlist",
      "allowFrom": ["your-discord-user-id"],
      "groupPolicy": "allowlist",
      "guilds": {
        "your-server-id": { "requireMention": true, "users": ["your-discord-user-id"] }
      }
    }
  }
}
```

To get the IDs, turn on **Developer Mode** (User Settings → Developer), then right-click your avatar → **Copy User ID**, and right-click the server icon → **Copy Server ID**. The `guilds` block is what lets the bot answer in your server (when mentioned); without it, only DMs work.

**Always set `dmPolicy` to `allowlist`** and restrict `allowFrom` and `users` to your own user ID to prevent strangers from using your agent.

---

## Method 2: Custom Bot Script

If you want more control, you can write your own bot that talks to OpenClaw's OpenAI-compatible API. It is off by default. Turn it on, then restart the gateway (`openclaw gateway restart`, or stop and rerun it if you started it in a terminal):

```bash
openclaw config set gateway.http.endpoints.chatCompletions.enabled true
```

Get your gateway token with `openclaw gateway auth-token --show`.

**The gateway token gives full control over your agent.** Keep it out of your code repository, and only let your own account talk to the bot, as the examples below do.

Create the bot and invite it as in steps 1-6 above. Use a token that you have **not** added to OpenClaw, or remove that channel first, so two programs don't answer the same bot.

### Python Version

```bash
pip install discord.py requests
```

Create `discord_bot.py`:

```python
import asyncio

import discord
from discord.ext import commands
import requests

OPENCLAW_URL = "http://localhost:18789"
OPENCLAW_TOKEN = "your-token-from-openclaw-config"
DISCORD_TOKEN = "your-discord-token"
ALLOWED_USERS = {123456789012345678}  # your own Discord user ID

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f"✓ Bot logged in as {bot.user}")

@bot.event
async def on_message(message):
    if message.author.id not in ALLOWED_USERS:
        return
    
    if not (bot.user.mentioned_in(message) or isinstance(message.channel, discord.DMChannel)):
        return
    
    user_message = message.content.replace(f"<@{bot.user.id}>", "").strip()
    
    if not user_message:
        return
    
    try:
        async with message.channel.typing():
            # requests blocks, so run it in a thread to keep the bot responsive
            response = await asyncio.to_thread(
                requests.post,
                f"{OPENCLAW_URL}/v1/chat/completions",
                json={
                    "messages": [{"role": "user", "content": user_message}],
                    "model": "openclaw/default",
                    "user": f"discord-{message.channel.id}"
                },
                headers={
                    "Authorization": f"Bearer {OPENCLAW_TOKEN}",
                    "Content-Type": "application/json"
                },
                timeout=600
            )
            
            if response.status_code == 200:
                result = response.json()
                ai_response = result.get("choices", [{}])[0].get("message", {}).get("content", "")
                
                ai_response = ai_response or "(empty reply)"
                # Discord rejects messages over 2000 characters
                for i in range(0, len(ai_response), 2000):
                    await message.reply(ai_response[i:i+2000])
            else:
                await message.reply(f"Error: {response.status_code}")
    except Exception as e:
        print(f"Error: {e}")
        await message.reply("Something broke")
    
    await bot.process_commands(message)

bot.run(DISCORD_TOKEN)
```

Run it:
```bash
python discord_bot.py
```

### Node.js Version

```bash
npm install discord.js axios
```

Create `discord_bot.js`:

```javascript
const { Client, GatewayIntentBits, Partials } = require('discord.js');
const axios = require('axios');

const OPENCLAW_URL = "http://localhost:18789";
const OPENCLAW_TOKEN = "your-token-from-openclaw-config";
const DISCORD_TOKEN = "your-discord-token";
const ALLOWED_USERS = ["123456789012345678"]; // your own Discord user ID

const client = new Client({ 
    intents: [
        GatewayIntentBits.Guilds, 
        GatewayIntentBits.GuildMessages, 
        GatewayIntentBits.MessageContent, 
        GatewayIntentBits.DirectMessages
    ],
    partials: [Partials.Channel] // needed for direct messages
});

client.once('clientReady', () => {
    console.log(`✓ Bot logged in as ${client.user.tag}`);
});

client.on('messageCreate', async (message) => {
    if (!ALLOWED_USERS.includes(message.author.id)) return;
    if (!message.mentions.has(client.user.id) && !message.channel.isDMBased()) return;
    
    const userMessage = message.content.replace(`<@${client.user.id}>`, '').trim();
    if (!userMessage) return;
    
    try {
        await message.channel.sendTyping();
        
        const response = await axios.post(
            `${OPENCLAW_URL}/v1/chat/completions`,
            {
                messages: [{ role: 'user', content: userMessage }],
                model: 'openclaw/default',
                user: `discord-${message.channel.id}`
            },
            {
                headers: {
                    'Authorization': `Bearer ${OPENCLAW_TOKEN}`,
                    'Content-Type': 'application/json'
                },
                timeout: 600000
            }
        );
        
        const aiResponse = response.data.choices[0].message.content || "(empty reply)";

        // Discord rejects messages over 2000 characters
        for (const chunk of aiResponse.match(/[\s\S]{1,2000}/g)) {
            await message.reply(chunk);
        }
    } catch (error) {
        console.error(error);
        await message.reply("Something broke").catch(console.error);
    }
});

client.login(DISCORD_TOKEN);
```

Run it:
```bash
node discord_bot.js
```
