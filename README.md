# SafeBuy AI

**Before you buy, understand what you're buying.**

SafeBuy AI reviews the product-listing details you give it, points out what is missing or worth verifying, checks the price against your budget, and lets you pay through **PayPal Sandbox** only after you explicitly approve. Built for the PayPal AI Hackathon 2026.

> It assesses *the information you supply*. It cannot verify a seller, guarantee a product is safe, or catch every scam.

**Hosted demo:** [add your Render URL]  ·  **Demo video:** [add your YouTube URL]

## What it does

- **Evidence-based listing analysis**: each finding shows what was observed, a quote from the listing, why it matters, confidence, and what to verify.
- **Honest by design**: a low price is not called fraud, missing info is not called bad intent, and the app never says a seller is "safe". Findings that quote text not in the listing are dropped automatically.
- **Affordability engine**: exact decimal math in the backend. The AI never calculates money.
- **PayPal Sandbox checkout**: Orders API v2 and JavaScript SDK v6. The server creates the order (the price comes from the server catalog, never the browser), captures it, and verifies order ID, amount, currency and capture status before marking it Completed.
- **Signature-verified webhooks**: pending payments settle and refunds are recorded even if the tab closes. Events are verified through PayPal's API, and the order is re-fetched rather than trusting the event body.
- **Budget planner, product comparison, saved analyses, and purchase history** (AG Grid table).
- **Human approval required**: the AI recommends. It never starts or approves a payment.
- **Demo mode**: works with no keys, with clear labels. It never fakes a payment.

## Tech stack

React, TypeScript, Vite, Tailwind, Recharts, AG Grid · FastAPI, Pydantic, SQLite · PayPal REST + JS SDK v6 · any OpenAI-compatible LLM (free Groq or Gemini) or Anthropic · Docker, Render

## Run it locally

Requirements: Node 18+ and Python 3.10+.

```bash
# Terminal 1: backend
cd backend
python -m venv .venv
source .venv/Scripts/activate        # Windows Git Bash. Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Terminal 2: frontend
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. With no keys, everything works in demo mode (rule-based analysis, and checkout shows a setup screen).

Quick check: http://localhost:8000/api/health should return `{"status":"ok", ...}`. Then go to **Analyze a product**, pick **BassMax Pro Headphones**, enter a budget of `200`, and click **Analyze listing**.

## Turn on live AI and PayPal

Copy `.env.example` to `.env` in the project root (never commit it), then fill it in:

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` | `openai` for any OpenAI-compatible API, or `anthropic` |
| `LLM_BASE_URL` | e.g. `https://api.groq.com/openai/v1` (required for `openai`) |
| `LLM_API_KEY` / `LLM_MODEL` | Your key and model, e.g. `openai/gpt-oss-120b` |
| `PAYPAL_CLIENT_ID` / `PAYPAL_CLIENT_SECRET` | From a PayPal **Sandbox** app |
| `PAYPAL_ENV` | Must be `sandbox`. Any other value disables payments. |
| `PAYPAL_WEBHOOK_ID` | Optional. From the PayPal dashboard, needs a public URL. |

**Free AI key:** create one at console.groq.com (no card needed) and use `LLM_PROVIDER=openai`, `LLM_BASE_URL=https://api.groq.com/openai/v1`, `LLM_MODEL=openai/gpt-oss-120b`. Google Gemini's free tier also works. Free tiers are rate-limited and may use prompts to improve the provider's products, so analyze only demo or non-personal listings. If the AI is unavailable, the app falls back to rule-based analysis and says so on the report.

**PayPal Sandbox setup**
1. In the [PayPal Developer Dashboard](https://developer.paypal.com/) (Sandbox mode), create **United States** sandbox accounts: one *Business* and one *Personal*. (Accounts set to other countries can fail at checkout in USD.)
2. Under **Apps & Credentials**, create an app linked to the US Business account, and copy its Client ID and Secret into `.env`.
3. Restart the backend. `/api/health` should show `"paypalConfigured": true`.
4. Analyze **Aurora ANC Headphones**, click **Continue to checkout**, tick the approval box, and pay as the US *Personal* buyer. Get its email and password from **Sandbox Accounts → View/edit account**.
5. A green "Payment verified" screen appears, and **Purchase history** shows **Completed**.

## Deploy

One Docker service hosts the API and the website (see `render.yaml` and `Dockerfile`). On Render choose **New → Blueprint**, select the repo, and add the secret env vars. Then create a PayPal webhook for `https://<your-service>/api/paypal/webhook` and set `PAYPAL_WEBHOOK_ID`.

## How it works

```
React app ──/api──► FastAPI
                     ├─ analysis: rules + LLM (schema-validated, evidence-grounded)
                     ├─ affordability: Decimal math, never the LLM
                     ├─ checkout: create → approve (SDK v6) → capture → verify
                     ├─ webhooks: verify signature → re-fetch order → settle / refund
                     └─ SQLite: transactions, budget, planned purchases, saved analyses
```

- Listing text is passed to the AI as untrusted, delimited data, and the system prompt forbids following instructions inside it.
- The AI's reply must match a strict schema. Harmless variations (casing, long text) are normalized, and invalid or invented evidence is rejected.
- Transaction states: `CREATED → COMPLETED | PENDING | FAILED | CANCELLED`, then `COMPLETED → REFUNDED`. Invalid transitions are refused.
- Rate limit of 10 analyses per minute per visitor.

## Tests

```bash
cd backend && python -m pytest     # 112 tests
cd frontend && npm test            # 42 tests
cd frontend && npm run build       # type-check and production build
```

Covered: money math and invalid input, AI output validation and prompt-injection handling, payment verification and state machine, webhook signature handling, planner persistence, and frontend forms, errors and checkout. PayPal API calls in automated tests use mocked responses, and the checkout success path was also run end to end in the PayPal Sandbox.

## Limitations and responsible AI

- Assessments cover only the text you provide. No external sources, seller databases or reviews are consulted.
- A low price or a missing detail is a reason to check, not proof of wrongdoing. Confidence labels describe how directly the text supports a finding. They are not statistical probabilities.
- Pasted URLs are not fetched or scanned.
- The product catalog, sellers and prices are invented demo data.
- **Single-user demo mode**: there is no sign-in. Do not expose an instance with personal data.
- Payments are Sandbox only. No real money moves.
- The catalog exists in `data/catalog.json` (backend) and `frontend/src/services/catalog.ts`. Keep them in sync.
- The in-memory rate limiter suits a single server process.

## License

MIT. See [LICENSE](LICENSE).