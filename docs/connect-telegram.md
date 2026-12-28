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

Paste your bot token when prompted. Done.

### Manage

```bash
openclaw channels list                      # View active channels
openclaw channels status --probe            # Check connectivity
openclaw channels remove --channel telegram  # Remove integration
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

**Always set `dmPolicy` to `allowlist`** to prevent random people from using your agent.

---

## Method 2: Custom Bot Script

If you want more control, you can write your own bot that talks to OpenClaw's OpenAI-compatible API. It is off by default; turn it on in `~/.openclaw/openclaw.json` and restart the gateway:

```json
{ "gateway": { "http": { "endpoints": { "chatCompletions": { "enabled": true } } } } }
```

**The gateway token gives full control over your agent.** Keep it out of your code repository, and only let your own account talk to the bot, as the examples below do.

### Python Version

```bash
pip install python-telegram-bot requests
```

Create `telegram_bot.py`:

```python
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
    user_message = update.message.text
    await update.message.chat.send_action("typing")
    
    try:
        response = requests.post(
            f"{OPENCLAW_URL}/v1/chat/completions",
            json={
                "messages": [{"role": "user", "content": user_message}],
                "model": "openclaw/default",
                "user": f"telegram-{update.message.chat_id}"
            },
            headers={
                "Authorization": f"Bearer {OPENCLAW_TOKEN}",
                "Content-Type": "application/json"
            }
        )
        
        if response.status_code == 200:
            result = response.json()
            ai_response = result.get("choices", [{}])[0].get("message", {}).get("content", "")
            await update.message.reply_text(ai_response)
        else:
            await update.message.reply_text("Error")
    except Exception as e:
        logger.error(f"Error: {e}")
        await update.message.reply_text("Something broke")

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

const bot = new Telegraf(TELEGRAM_TOKEN);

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
                }
            }
        );
        
        const aiResponse = response.data.choices[0].message.content;
        ctx.reply(aiResponse);
    } catch (error) {
        console.error(error);
        ctx.reply("Something broke");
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
- Start OpenClaw: `openclaw gateway --port 18789`

**Slow to respond:**
- AI is processing. Normal. Could be 10-30 seconds depending on hardware and model size.
