# Telegram Bot

Hook your local AI agent to Telegram so you can give it tasks from your phone.

## Method 1: Built-in OpenClaw Channel (Recommended)

OpenClaw now has native Telegram support.

### Setup

1. Open Telegram, find `@BotFather`
2. Send `/newbot`
3. Give it a name and username
4. BotFather gives you a token like `123456789:ABCdefGHIjklmnoPQRstuvWXYZabcdefg`

Then in your terminal:
```bash
openclaw channels add --channel telegram
```

Paste your bot token when prompted. Setup then offers to connect your own Telegram account (scan the QR code or open the link and tap **Start**), which limits the bot to you. If you skip that, DMs use pairing: message your bot, then run `openclaw pairing approve telegram <CODE>` with the code it replies with.

### Manage

```bash
openclaw channels list                      # View configured channels
openclaw channels status --probe            # Check connectivity
openclaw channels remove --channel telegram  # Turn it off (add --delete to erase its settings)
```

### Config (manual)

In `~/.openclaw/openclaw.json`:
```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "YOUR_TELEGRAM_BOT_TOKEN",
      "dmPolicy": "allowlist",
      "allowFrom": ["your-telegram-user-id"]
    }
  }
}
```

`allowFrom` takes your numeric user ID, not your username. To find it, message your bot while it is still in pairing mode: the reply includes it.

**Always set `dmPolicy` to `allowlist`** to prevent random people from using your agent.

---

## Method 2: Custom Bot Script

If you want more control, you can write your own bot that talks to OpenClaw's OpenAI-compatible API. It is off by default. Turn it on, then restart the gateway (`openclaw gateway restart`, or stop and rerun it if you started it in a terminal):

```bash
openclaw config set gateway.http.endpoints.chatCompletions.enabled true
```

Get your gateway token with `openclaw gateway auth-token --show`.

**The gateway token gives full control over your agent.** Keep it out of your code repository, and only let your own account talk to the bot, as the examples below do.

Create the bot with BotFather as above. Use a token that you have **not** added to OpenClaw, or remove that channel first: Telegram lets only one program poll a bot.

### Python Version

```bash
pip install python-telegram-bot requests
```

Create `telegram_bot.py`:

```python
import asyncio
import logging
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes
import requests

OPENCLAW_URL = "http://localhost:18789"
OPENCLAW_TOKEN = "your-token-from-openclaw-config"
TELEGRAM_TOKEN = "your-telegram-token"
ALLOWED_USERS = [123456789]  # your own Telegram user ID

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    await update.message.reply_text("Local AI agent ready. Give me tasks.")

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    message = update.effective_message  # also set for edited messages
    user_message = message.text
    await message.chat.send_action("typing")
    
    try:
        # requests blocks, so run it in a thread to keep the bot responsive
        response = await asyncio.to_thread(
            requests.post,
            f"{OPENCLAW_URL}/v1/chat/completions",
            json={
                "messages": [{"role": "user", "content": user_message}],
                "model": "openclaw/default",
                "user": f"telegram-{message.chat_id}"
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
            # Telegram rejects messages over 4096 characters
            for i in range(0, len(ai_response), 4096):
                await message.reply_text(ai_response[i:i+4096])
        else:
            await message.reply_text(f"Error: {response.status_code}")
    except Exception as e:
        logger.error(f"Error: {e}")
        await message.reply_text("Something broke")

def main() -> None:
    application = Application.builder().token(TELEGRAM_TOKEN).build()
    application.add_handler(CommandHandler("start", start, filters.User(ALLOWED_USERS)))
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND & filters.User(ALLOWED_USERS), handle_message))
    print("Bot running")
    application.run_polling()

if __name__ == '__main__':
    main()
```

Run it:
```bash
python telegram_bot.py
```

### Node.js Version

```bash
npm install telegraf axios
```

Create `telegram_bot.js`:

```javascript
const { Telegraf } = require('telegraf');
const axios = require('axios');

const OPENCLAW_URL = "http://localhost:18789";
const OPENCLAW_TOKEN = "your-token-from-openclaw-config";
const TELEGRAM_TOKEN = "your-telegram-token";
const ALLOWED_USERS = [123456789]; // your own Telegram user ID

// Telegraf gives up on a handler after 90 s by default and stops polling; local models can be slower
const bot = new Telegraf(TELEGRAM_TOKEN, { handlerTimeout: Infinity });

bot.use((ctx, next) => {
    if (ALLOWED_USERS.includes(ctx.from?.id)) return next();
});

bot.start((ctx) => {
    ctx.reply("Local AI agent ready.");
});

bot.on('text', async (ctx) => {
    const userMessage = ctx.message.text;
    
    try {
        await ctx.sendChatAction('typing');
        
        const response = await axios.post(
            `${OPENCLAW_URL}/v1/chat/completions`,
            {
                messages: [{ role: 'user', content: userMessage }],
                model: 'openclaw/default',
                user: `telegram-${ctx.chat.id}`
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
        // Telegram rejects messages over 4096 characters
        for (const chunk of aiResponse.match(/[\s\S]{1,4096}/g)) {
            await ctx.reply(chunk);
        }
    } catch (error) {
        console.error(error);
        await ctx.reply("Something broke").catch(console.error);
    }
});

bot.launch();
console.log("Bot running");
```

Run it:
```bash
node telegram_bot.js
```

## Troubleshooting

**Connection refused:**
- Check OpenClaw is running: `openclaw gateway status`. If not: `openclaw gateway --port 18789`

**Slow to respond:**
- AI is processing. That's normal: it can take from seconds to minutes depending on hardware, model size and the task.
