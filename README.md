# BizVaani – Voice-First AI Business Coach for Kirana Stores

**Live demo:** https://biz-vaani.vercel.app/

BizVaani is a voice-first AI business assistant for Indian kirana (small retail) store owners. Owners speak in Hindi, Telugu or English to log sales, update stock, generate GST invoices and ask business questions. Every answer comes back in three parts — **WHY** it happened, **WHAT** to do, and the **₹ IMPACT** over the next 7 days — and is read aloud in the owner's language.

## Highlights

- Voice pipeline over WebSockets: browser audio → Sarvam AI speech-to-text → AI coach → Sarvam AI text-to-speech, spoken sentence by sentence
- AI coach grounded in the shop's own sales, district mandi prices and live web search (Groq Llama 3.3 70B + Tavily)
- Safe voice actions: sales entries, stock updates and invoices are created as drafts and only saved after the owner says "confirm"
- 7-day demand forecast per product with XGBoost, one model per shop × product
- Risk and opportunity alerts (low stock, forecast drops, sales anomalies, supply/festival news) checked every 30 minutes and pushed live to the dashboard
- GST invoices with CGST/SGST split, automatic stock deduction and PDF download
- Profit simulator for price changes using price elasticity of demand

## Features

### Voice sales entry and stock updates
- Say "10 kg rice sold today" or "restock 20 kg sugar"
- BizVaani matches the product, shows a draft and waits for "confirm" or "cancel"
- Every stock change is recorded in a stock-transaction ledger

### AI business coach
- Ask questions like "why did my rice sales drop?" in Hindi, Telugu or English
- Context: last 7 and 30 days of sales, district mandi prices, top web results
- Short, plain-text answers (built to be spoken) with a rupee impact estimate
- Remembers the last few turns, so follow-up questions work

### Demand forecasting
- 7-day forecast per product with a lower/upper range
- Features: day of week, month, week of year, lags (1, 7, 30 days), 7- and 30-day rolling means
- Cold start: new shops get benchmark products, sales and forecasts until 7 days of real data exist

### Risk and opportunity alerts
- HIGH risk when the forecast is below 75% of the 30-day average, MEDIUM below 90%
- Anomaly when actual sales fall more than 20% below the forecast
- News signals (shortages, strikes, price rises, festival demand) from Tavily, cached for 6 hours
- Pushed in real time over the dashboard WebSocket

### GST invoices
- Preview totals and stock availability before saving
- Invoice numbers like `BV-2026-S001-004`, CGST + SGST split, stock deducted, sale recorded
- PDF download (ReportLab); invoices can also be created by voice

### Profit simulator
- Shows how a price change affects 7-day profit, using price elasticity of 1.3 and the product's cost price

### Market prices and data import
- Latest mandi price per commodity for the shop's district
- Upload past sales as CSV from Settings

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, Recharts, Zustand, Framer Motion |
| Backend | FastAPI, Uvicorn, Pydantic, APScheduler, ReportLab |
| Database | SQLAlchemy 2.0 (async) on SQLite via aiosqlite; PostgreSQL supported through `DATABASE_URL` |
| Auth | JWT (python-jose, HS256), bcrypt password hashing |
| AI / LLM | Groq Llama 3.3 70B, Tavily web search, LangGraph-style agent pipeline |
| Voice | Sarvam AI — saaras:v3 (speech-to-text), bulbul:v3 (text-to-speech) |
| ML | XGBoost, pandas, NumPy, scikit-learn |
| Deployment | Vercel (frontend); backend planned on Railway |

## Architecture

```
Browser (Next.js)
  │  REST (JWT)            WebSocket /ws/voice/{shop_id}      WebSocket /ws/dashboard/{shop_id}
  ▼                        ▼                                   ▲
FastAPI ──► Sarvam STT ──► Operational commands? ──yes──► draft action ──"confirm"──► DB write
                              │ no
                              ▼
                   Agent pipeline (shared ShopState)
                   classify intent → sales data → mandi prices → Tavily search → Groq LLM
                              │
                              ▼
                   WHY / WHAT / ₹ IMPACT ──► text chunks + Sarvam TTS audio

APScheduler (every 30 min) ──► XGBoost forecasts + risk rules + news signals ──► dashboard alerts
SQLite: users · shops · products · sales_entries · stock_transactions · market_prices
        ml_forecasts · news_signal_cache · invoices
```

## Project structure

```
BizVaani/
├── backend/
│   ├── main.py              # FastAPI app, CORS, routers, startup/shutdown
│   ├── api/                 # REST routes: auth, dashboard, sales, inventory, forecast,
│   │                        # market, invoice, simulate, voice, alerts, settings
│   ├── ws/                  # WebSocket handlers: voice pipeline, live dashboard
│   ├── agent/               # AI coach: state, nodes, prompts, pipeline
│   ├── ml/                  # XGBoost forecaster, risk detector, profit simulator
│   ├── services/            # inventory ledger, voice operations, alerts, streaming TTS
│   ├── scheduler/           # APScheduler background jobs
│   ├── db/                  # models, database setup, seed and demo data
│   ├── core/                # JWT and password helpers
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── app/             # pages: login, onboard, dashboard, inventory, forecast,
│       │                    # invoice, transactions, alerts, settings
│       ├── components/      # dashboard cards, charts, voice modal, mic button
│       ├── hooks/           # useVoiceCapture, useDashboardSocket
│       ├── store/           # Zustand stores (shop, voice)
│       └── lib/             # API client, WebSocket helpers
├── docs/
└── README.md
```

## Getting started

### Prerequisites
- Python 3.10+
- Node.js 18+
- API keys: Groq, Sarvam AI, Tavily (optional — web context is skipped without it)

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # add your API keys
python -m db.demo_preload         # optional: demo shop with 30 days of sales
uvicorn main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

### Frontend

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

Open http://localhost:3000

### Environment variables (backend `.env`)

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Defaults to `sqlite+aiosqlite:///./bizvaani.db` |
| `JWT_SECRET`, `JWT_ALGORITHM`, `JWT_EXPIRY_DAYS` | Token signing and lifetime |
| `GROQ_API_KEY` | AI coach and invoice extraction (required) |
| `SARVAM_API_KEY` | Speech-to-text and text-to-speech |
| `TAVILY_API_KEY` | Web search for market news and alerts |
| `CORS_ORIGINS` | Comma-separated allowed frontend URLs |

## API overview

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Create user and shop, seed starter products |
| POST | `/api/auth/login` | Get a JWT |
| GET | `/api/dashboard` | Today's totals, top products, alerts |
| POST | `/api/sales/entry` | Record a sale |
| GET / POST | `/api/inventory`, `/api/inventory/products`, `/api/inventory/adjust` | Stock and products |
| GET | `/api/inventory/transactions` | Stock ledger |
| GET | `/api/forecast/{product}` | 7-day forecast |
| GET | `/api/market/prices` | District mandi prices |
| POST | `/api/simulate` | Profit impact of a price change |
| POST | `/api/invoice/preview`, `/api/invoice/generate` | GST invoice |
| GET | `/api/invoice/{id}/pdf` | Invoice PDF |
| GET / POST | `/api/alerts`, `/api/alerts/run` | Risk and opportunity alerts |
| POST | `/api/voice/query`, `/api/voice/stt`, `/api/voice/tts` | Text query and voice proxies |
| POST | `/api/settings/csv`, `/api/settings/csv/confirm` | Import past sales |
| WS | `/ws/voice/{shop_id}?token=` | Voice and chat session |
| WS | `/ws/dashboard/{shop_id}` | Live alerts |

## Roadmap

- Add a time-based validation split and MAE/MAPE reporting for the forecaster
- Real prediction intervals (quantile regression) instead of a fixed ±20% range
- Per-product price elasticity learned from sales history
- Store live Agmarknet mandi prices in the database
- Move voice sessions and dashboard connections to Redis for multi-instance deployment
- Compile the agent as a LangGraph `StateGraph` with parallel data fetches
