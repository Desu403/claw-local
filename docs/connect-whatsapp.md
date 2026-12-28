# WhatsApp Bot

Get your local AI agent on WhatsApp.

## Method 1: Built-in OpenClaw Channel (Recommended)

OpenClaw now has native WhatsApp support using QR code login — no Twilio needed.

### Setup

```bash
openclaw channels login --channel whatsapp
```

Accept the plugin install if asked, then scan the QR code that appears in your terminal using WhatsApp on your phone (**Linked devices** → **Link a device**).

Make sure the gateway is running (`openclaw gateway status`). Then set who may message the agent, using the security config below.

**Tip:** Use a dedicated phone number for the agent to avoid risking your personal WhatsApp account.

### Manage

```bash
openclaw channels list                      # View configured channels
openclaw channels status --probe            # Check connectivity
openclaw channels remove --channel whatsapp  # Turn it off (add --delete to erase its settings)
openclaw channels logout --channel whatsapp  # Unlink: deletes the saved sign-in
```

### Security config

In `~/.openclaw/openclaw.json`:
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

**Always restrict `allowFrom`** to your own phone number, in international format. With `dmPolicy` set to `open`, anyone who messages the WhatsApp number could control your agent. (The default, `pairing`, makes strangers wait for your approval.)

If you linked your personal number and want to talk to the agent in your own "Message yourself" chat, also set `"selfChatMode": true`.

---

## Method 2: Custom Bot with Twilio

For a traditional webhook-based setup using Twilio. If you want more control, you can write your own bot that talks to OpenClaw's OpenAI-compatible API. It is off by default. Turn it on, then restart the gateway (`openclaw gateway restart`, or stop and rerun it if you started it in a terminal):

```bash
openclaw config set gateway.http.endpoints.chatCompletions.enabled true
```

Get your gateway token with `openclaw gateway auth-token --show`.

**The gateway token gives full control over your agent.** Keep it out of your code repository, and only let your own account talk to the bot, as the examples below do.

### Setup Twilio

1. Sign up at https://www.twilio.com (the free trial needs no credit card)
2. In the Console, open the WhatsApp Sandbox (Messaging → Try it out → Send a WhatsApp message) and activate it
3. From your WhatsApp, send the `join <your-code>` message shown there to the sandbox number (`+1 415 523 8886`)

The sandbox forgets you after three days; send the join message again when that happens.

Copy your Account SID and Auth Token from the Console.

### Python Version

```bash
pip install twilio requests flask
```

Create `whatsapp_bot.py`:

```python
import threading

from flask import Flask, abort, request
from twilio.request_validator import RequestValidator
from twilio.rest import Client
import requests

OPENCLAW_URL = "http://localhost:18789"
OPENCLAW_TOKEN = "your-token-from-openclaw-config"

TWILIO_ACCOUNT_SID = "your-account-sid"
TWILIO_AUTH_TOKEN = "your-auth-token"
TWILIO_WHATSAPP_NUMBER = "whatsapp:+14155238886"  # the sandbox number

PUBLIC_URL = "https://your-ngrok-address/whatsapp"  # exactly as set in Twilio
ALLOWED_SENDERS = {"whatsapp:+1234567890"}  # your own number

client = Client(TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN)
validator = RequestValidator(TWILIO_AUTH_TOKEN)
app = Flask(__name__)

def send(to, text):
    # Twilio rejects messages over 1600 characters
    for i in range(0, len(text), 1600):
        client.messages.create(body=text[i:i+1600], from_=TWILIO_WHATSAPP_NUMBER, to=to)

def answer(sender, incoming_msg):
    try:
        response = requests.post(
            f"{OPENCLAW_URL}/v1/chat/completions",
            json={
                "messages": [{"role": "user", "content": incoming_msg}],
                "model": "openclaw/default",
                "user": sender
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
            send(sender, ai_response or "(empty reply)")
        else:
            send(sender, f"Error: {response.status_code}")
    except Exception as e:
        print(f"Error: {e}")
        send(sender, "Something broke")

@app.route("/whatsapp", methods=['POST'])
def whatsapp():
    # Only Twilio can sign a request; without this anyone who finds the URL gets in.
    if not validator.validate(PUBLIC_URL, request.form, request.headers.get('X-Twilio-Signature', '')):
        abort(403)
    incoming_msg = request.form.get('Body', '').strip()
    sender = request.form.get('From')

    if sender in ALLOWED_SENDERS and incoming_msg:
        print(f"Message from {sender}: {incoming_msg}")
        # Twilio waits only 15 seconds, so reply later from a background thread
        threading.Thread(target=answer, args=(sender, incoming_msg), daemon=True).start()

    # Empty TwiML: receive the message without an immediate reply
    return "<Response></Response>", 200, {"Content-Type": "text/xml"}

if __name__ == '__main__':
    print("Bot running on port 5000")
    app.run(debug=False, port=5000)
```

### Make It Accessible

Your bot runs on port 5000 but WhatsApp needs to reach it from the internet. Use ngrok:

```bash
ngrok config add-authtoken YOUR_NGROK_AUTHTOKEN   # once; from your ngrok dashboard
ngrok http 5000
```

You get a public `https://` address. Put it in `PUBLIC_URL`, with `/whatsapp` at the end. Then start the bot in another terminal:

```bash
python whatsapp_bot.py
```

### Connect Twilio

In the Twilio Console, open the WhatsApp Sandbox settings:
- Set **When a message comes in** to the same address as `PUBLIC_URL` (method POST) and save

Now messages go to your bot.

### Test

Send a WhatsApp message to the sandbox number. Your bot should respond.
