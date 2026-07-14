# WhatsApp AI Receptionist

AI bot that answers WhatsApp messages, checks calendar availability, and books appointments.

Built for service businesses (dentists, salons, clinics, etc.) that get WhatsApp messages after hours and lose bookings.

**Stack:** FastAPI · Claude (Anthropic) · WhatsApp Cloud API · Google Calendar

![Python](https://img.shields.io/badge/Python-3.12+-blue)
![Tests](https://github.com/martin-minghetti/whatsapp-ai-receptionist/actions/workflows/tests.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Features

| Feature | Detail |
|---|---|
| Book / cancel / modify | Natural language over WhatsApp |
| Live availability | Google Calendar + slot locking |
| Voice messages | Transcribed with OpenAI Whisper |
| Smart dates | Resolves "tomorrow", "next Wednesday", etc. |
| Reminders | WhatsApp message 24h before appointment |
| Payments (optional) | Mercado Pago checkout links |
| Multi-business | Edit YAML + knowledge file — no code changes |
| State | Redis in production; in-memory locally |

---

## Prerequisites

| Need | Why |
|---|---|
| Python 3.12+ | Runtime |
| Anthropic API key | Claude conversation + intent |
| Meta WhatsApp Cloud API | Send/receive messages |
| Google service account (optional) | Calendar booking |
| ngrok (local only) | Expose webhook to Meta |
| Redis (optional) | Production conversation history |

---

## Setup (step by step)

### 1. Install dependencies

**macOS / Linux**

```bash
cd whatsapp-ai-receptionist
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell)**

```powershell
cd whatsapp-ai-receptionist
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Create `.env`

```bash
cp .env.example .env
```

Windows:

```powershell
Copy-Item .env.example .env
```

Fill in keys:

| Variable | Required | Where to get it |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | [console.anthropic.com](https://console.anthropic.com/) |
| `WHATSAPP_ACCESS_TOKEN` | Yes | [Meta Developer Portal](https://developers.facebook.com/) → WhatsApp |
| `WHATSAPP_PHONE_NUMBER_ID` | Yes | Same Meta app |
| `WHATSAPP_APP_SECRET` | Yes | Meta app settings (HMAC verify) |
| `WHATSAPP_VERIFY_TOKEN` | Yes | Any string you choose — must match Meta webhook |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | If booking on | Base64-encoded service account JSON |
| `GOOGLE_CALENDAR_ID` | If booking on | Calendar settings |
| `GOOGLE_CALENDAR_OWNER_EMAIL` | If booking on | Calendar owner email |
| `REDIS_URL` | No | Default `redis://localhost:6379` |
| `INTERNAL_SECRET` | Deploy | Protects reminder endpoint |

### 3. Business config

Edit two files — no code changes needed:

1. **`config.yaml`** — business name, timezone, hours, services, locations, modules on/off
2. **`knowledge/client.txt`** — free-text FAQ / policy text for the AI receptionist

Example `config.yaml` shape:

```yaml
client:
  name: "Dr. Smith - Dentist"
  timezone: "America/New_York"

modules:
  booking: true
  payments: false
  reminders: true

booking:
  business_hours:
    start: "09:00"
    end: "18:00"
  services:
    - name: "Cleaning"
      duration_minutes: 30
      price: 150
  locations:
    - name: "Main Office"
      address: "123 Main St"
      days: ["monday", "tuesday", "wednesday", "thursday", "friday"]
```

### 4. Run the server

```bash
uvicorn core.main:app --reload
```

App listens on `http://localhost:8000`.

### 5. Connect WhatsApp (local)

1. Start tunnel:

```bash
ngrok http 8000
```

2. In Meta Developer Portal → WhatsApp → Configuration:
   - **Callback URL:** `https://YOUR-NGROK-URL.ngrok.io/webhook`
   - **Verify token:** same value as `WHATSAPP_VERIFY_TOKEN` in `.env`

3. Subscribe to message webhooks. Send a WhatsApp message to your test number.

---

## How it works

```
WhatsApp message
      │
      ▼
FastAPI webhook ── HMAC signature check
      │
      ▼
Claude AI ◄── knowledge/client.txt + config.yaml
      │
      ├── book ────────┐
      ├── cancel       │
      └── modify ──────┤
                       ▼
              Google Calendar
                       │
                       ▼
              WhatsApp reply
```

Design notes (see [DECISIONS.md](DECISIONS.md)):

- Plain FastAPI + Anthropic SDK (no LangChain)
- Config/knowledge files onboard a new business
- In-memory fallback when Redis is down
- Next booking dates injected into the prompt (avoids LLM date mistakes)

---

## Screenshots

**Booking** — client asks for a cleaning; bot offers slots and books Calendar.

![Booking flow](public/screenshots/booking-flow.png)

**Cancel** — finds appointment, enforces 24h policy, cancels.

![Cancellation flow](public/screenshots/cancel-flow.png)

---

## Tests

```bash
pytest tests/ -v
```

Covers webhook, AI intent, calendar, payments, reminders, and config.

---

## Deploy

### Railway

Repo includes `railway.toml`:

```bash
railway up
```

Set the same env vars in the Railway dashboard.

Reminders cron (hit every hour or so):

```bash
curl -X POST https://YOUR-APP.railway.app/internal/send-reminders \
  -H "X-Internal-Secret: $INTERNAL_SECRET"
```

### Any host

```bash
uvicorn core.main:app --host 0.0.0.0 --port $PORT
```

---

## Project layout

```
whatsapp-ai-receptionist/
├── core/
│   ├── main.py          # FastAPI app, webhooks, routing
│   ├── ai.py            # Claude + intent extraction
│   ├── whatsapp.py      # WhatsApp Cloud API client
│   ├── transcribe.py    # Whisper audio
│   ├── history.py       # Conversation history (Redis / memory)
│   └── phone.py         # Phone normalization
├── config/
│   └── loader.py        # YAML + ${ENV_VAR} substitution
├── modules/
│   ├── booking/
│   │   └── calendar.py  # Google Calendar + slot lock
│   └── payments/
│       └── mercadopago.py
├── reminders/
│   └── scheduler.py     # 24h WhatsApp reminders
├── knowledge/
│   └── client.txt       # Business knowledge base
├── config.yaml          # Per-business settings
├── .env.example         # Env template
└── tests/
```

---

## License

MIT
