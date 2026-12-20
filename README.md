# Triage Hub: Smart Support & Lead Triage

Paste in a customer message and the app sorts it for you: an AI picks the **category** and **urgency**, writes a one-line **summary** and a **draft reply**, and everything is saved to Postgres. A dashboard lets you filter the inbox and move each inquiry through **New → Reviewed → Resolved**.

**Live demo:** _LIVE_URL_ (no login needed)

The app is built to keep working when the AI doesn't. If the AI times out, hits a rate limit or returns broken JSON, the inquiry is still saved with a safe fallback, the failure is logged, and the request never returns a 500. You can trigger each of those failures yourself from the form (see [How to test the fallback](#how-to-test-the-fallback)).

---

## What's in it

**Required by the brief**
- Submission form: name, email and/or phone, message, with the same validation in the browser and on the server.
- Dashboard: category, urgency, summary, suggested reply and status for every inquiry, a status toggle on each row, and filters.
- REST API: create (calls the LLM and saves), list, get one, update status.
- Strict JSON from a free LLM (Groq), checked against a schema before anything is saved.
- Fallback on timeout, rate limit or malformed JSON: saved as `Needs Manual Review` / `Medium`, logged, never a 500.
- Real Postgres database (Neon), public deployment on Vercel, `.env.example`, no keys in the repo.

**Extra work beyond the brief**
| Feature | Why it matters |
|---|---|
| **Second AI provider as backup** (Gemini) | Groq is tried first. A timeout or 429 there moves on to Gemini before the fallback is used. |
| **One repair retry** for bad JSON | When the model replies with broken JSON, it gets one more try with the exact error message before we move on. |
| **"Test the AI fallback" switch** in the form | Reviewers can force a timeout, HTTP 429 or broken JSON and watch the fallback work live. The failure is injected at the network layer, so the real error-handling code runs. |
| **AI call log** page (`/logs`) and a per-inquiry timeline | Every attempt is stored in a `triage_events` table: provider, error type, time taken. "Log the error cleanly" is visible, not hidden in server logs. |
| **Run AI again** button | An inquiry saved during an outage can be re-triaged later with one click. |
| **Replies in the customer's language** | Hindi, Hinglish, Marathi and others get a draft reply in the same language. Language, sentiment and a confidence score are stored too. |
| **Prompt-injection guard** | The message is fenced as untrusted data; delimiter tags are stripped; attempts to change the rules are classified as Spam. Try the "Spam + prompt injection" example. |
| **Repeat-customer badge** | Same email, or the same phone number in any format (+91, 0, spaces), is recognised as the same contact. |
| **Editable reply** with Copy, Open in email and Open in WhatsApp | The draft is actually usable. |
| **Stats, search, sort by urgency** | Open high-urgency count, AI success rate, average AI time. |
| **Rate limiting** | 10 submissions per IP per minute (IP stored only as a salted hash). |
| **Health endpoint** | `GET /api/health` reports the database and which AI keys are set, without exposing them. |
| **27 automated tests + GitHub Actions CI** | Parser, pipeline, fallback, budget, validation and HTTP error mapping. Lint, type check, tests and build run on every push. |

---

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend | Next.js Route Handlers (Node.js runtime) on Vercel serverless functions |
| Database | PostgreSQL on Neon (free tier), `pg` driver |
| LLM | Groq `openai/gpt-oss-120b` (primary), Google Gemini `gemini-3.5-flash-lite` (backup) |
| Validation | Zod, for request bodies and for the LLM's JSON |
| Tests / CI | Vitest, GitHub Actions |
| Hosting | Vercel (frontend and API in one deployment, so there is no CORS to configure) |

---

## Architecture

```mermaid
flowchart LR
  UI["Browser<br/>form + dashboard"] -->|POST /api/inquiries| API["Route handler<br/>validate (zod) + rate limit"]
  API --> P["Triage pipeline<br/>never throws"]
  P -->|1st| G["Groq<br/>JSON mode"]
  P -->|backup| M["Gemini<br/>JSON mode"]
  P -->|all failed| F["Safe fallback<br/>Needs Manual Review / Medium"]
  P --> DB[("Postgres<br/>inquiries + triage_events")]
  UI -->|GET / PATCH| API2["List / update routes"] --> DB
```

**How one submission flows**
1. The form validates in the browser, then `POST /api/inquiries` validates again with Zod (400 with per-field errors if bad) and checks the rate limit.
2. `runTriage()` calls Groq with a 9-second timeout. The reply is parsed: code fences stripped, the `{...}` cut out, `JSON.parse`, then a Zod schema check on category, urgency, summary and reply.
3. Broken or invalid JSON gets **one repair retry** on the same provider. A timeout, 429, bad key or 5xx moves straight to **Gemini**.
4. If nothing produced valid JSON (or the 22-second total budget runs out), the **fallback** values are used.
5. The inquiry and every attempt (`triage_events`) are saved. The API returns `201` with the inquiry and a summary of what the pipeline did.

The pipeline returns a result object instead of throwing, so an AI failure can never turn into a 500. Database failures return a clean `503` JSON error.

### Project structure

```
src/
  app/
    page.tsx                      Inbox: form + dashboard
    logs/page.tsx                 AI call log
    api/
      inquiries/route.ts          GET list (+stats), POST create
      inquiries/[id]/route.ts     GET one (+events), PATCH status/reply
      inquiries/[id]/retriage/    POST run the AI again
      events/route.ts             GET AI call log
      health/route.ts             GET health check
  components/                     React UI (form, inbox, drawer, log)
  lib/
    triage/
      index.ts                    the pipeline: providers, retry, budget, fallback
      providers.ts                Groq + Gemini clients, timeout, HTTP error mapping
      parse.ts                    raw text -> validated JSON
      prompt.ts                   system prompt + injection-safe user prompt
      simulate.ts                 fake fetch for the fallback test switch
      errors.ts                   error kinds
    schemas.ts                    Zod schemas (input, patch, LLM output)
    repo.ts                       SQL queries
    db.ts                         Postgres pool, auto-creates tables
db/schema.sql                     database schema
tests/                            Vitest tests
docs/BUG-LOG.md                  real bugs found while building
```

---

## API

All responses are JSON. Errors look like `{ "error": "message", "details": { "field": "problem" } }`.

| Method | Path | Body / query | Success |
|---|---|---|---|
| `POST` | `/api/inquiries` | `{ name, email?, phone?, message, simulate? }` (email or phone required; `simulate` = `timeout` \| `rate_limit` \| `malformed_json`) | `201 { inquiry, triage }` |
| `GET` | `/api/inquiries` | `?status=&category=&urgency=&q=&limit=` | `200 { items, stats }` |
| `GET` | `/api/inquiries/:id` | | `200 { inquiry, events }` |
| `PATCH` | `/api/inquiries/:id` | `{ status? , suggested_reply? }` | `200 { inquiry }` |
| `POST` | `/api/inquiries/:id/retriage` | | `200 { inquiry, triage }` |
| `GET` | `/api/events` | `?level=info\|warn\|error` | `200 { events }` |
| `GET` | `/api/health` | | `200` or `503` |

Status codes used: `400` invalid input, `403` simulation disabled, `404` unknown id, `429` rate limit, `503` database unavailable. AI failures are never an error status: they produce a saved fallback.

**LLM output contract**

```json
{
  "category": "Appointment",
  "urgency": "High",
  "summary": "Patient asks for an urgent dentist slot tomorrow morning.",
  "suggested_reply": "Hi Sana! Kal subah ka slot check karke hum confirm karte hain.",
  "sentiment": "Negative",
  "language": "Hinglish",
  "confidence": 0.9
}
```

`category`, `urgency`, `summary` and `suggested_reply` are required and strictly checked (category must be one of Sales, Support, Appointment, Billing, Spam, Needs Manual Review; urgency one of Low, Medium, High; casing is normalised). The last three are optional extras; bad values there are dropped instead of failing the whole reply.

---

## How to test the fallback

**1. From the live site (easiest).** Open "Test the AI fallback" under the form, pick **Timeout**, **Rate limit 429** or **Broken JSON**, and submit. The inquiry appears as `Needs Manual Review` / `Medium` with an orange "AI fallback" tag; click it to see each failed attempt. The same events are on the **AI call log** page.

**2. With curl.**
```bash
curl -X POST "$URL/api/inquiries" -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","message":"Please send me pricing","simulate":"rate_limit"}'
```
Returns `201` with `"triage": { "source": "fallback", "fallbackReason": "groq: rate_limit, gemini: rate_limit", ... }`.

**3. For real, locally.** Set `GROQ_API_KEY` to a wrong value (gives `auth`), point `GROQ_BASE_URL` at a port with nothing on it (gives `network`), set `TRIAGE_TIMEOUT_MS=1` (gives a real `timeout`), or remove both keys (gives `not_configured`).

**4. Automated.** `npm test` runs the fallback paths (`tests/pipeline.test.ts`).

How the simulation works: it swaps the HTTP client for a fake one *at the network boundary*. A "timeout" is a request that never answers, so the real `AbortController` timeout fires. A "429" is a real 429 response, mapped by the real status handling. "Broken JSON" is a 200 response with broken content, which goes through the real parser and the repair retry. Set `ALLOW_FAILURE_SIMULATION=false` to turn it off.

---

## Run it locally

Needs Node.js 20+ and a Postgres database (a free Neon database, or a local one).

```bash
git clone https://github.com/ibrahimshaikhdev/smart-triage-hub.git
cd smart-triage-hub
npm install
cp .env.example .env.local     # then fill in DATABASE_URL and at least GROQ_API_KEY
npm run dev                    # http://localhost:3000
```

The tables are created automatically on the first request (`db/schema.sql`). To create them by hand: `psql "$DATABASE_URL" -f db/schema.sql`.

Free keys: Groq at console.groq.com (API Keys), Gemini at aistudio.google.com (Get API key).

```bash
npm test          # 27 unit tests
npm run lint
npm run typecheck
npm run build
```

## Deploy (Vercel + Neon, free)

1. Import the GitHub repo at vercel.com/new (framework is detected as Next.js; no settings to change).
2. Add `GROQ_API_KEY` and `GEMINI_API_KEY` under Environment Variables, then deploy.
3. In the project, open **Storage → Create Database → Neon (free)** and connect it. This adds `DATABASE_URL`.
4. Redeploy. Check `https://<your-app>.vercel.app/api/health` shows `"database": "ok"`.

---

## Design decisions and trade-offs

- **One Next.js app for frontend and API.** One deploy, one URL, and no CORS errors because the browser only talks to its own origin.
- **Postgres over SQLite.** Vercel's serverless file system is read-only and temporary, so SQLite would lose data. Neon is real Postgres with a free tier.
- **Tables created on first use.** A fresh database works with zero manual steps, which keeps deployment reliable. `CREATE TABLE IF NOT EXISTS` makes it safe to run repeatedly.
- **The pipeline returns, it doesn't throw.** The route can't accidentally leak an AI error as a 500.
- **Time budget.** Each AI call has a 9 s timeout and the whole pipeline has 22 s, so the user never waits more than about 22 s even when every provider is slow.
- **Only one retry, and only for bad JSON.** Retrying a 429 straight away just hits the limit again, so rate limits and timeouts go to the backup provider instead.
- **Fallback values exactly as specified** (`Needs Manual Review`, `Medium`), plus a polite generic reply and a summary that quotes the start of the message, so the row is still useful.
- **Model names are configurable.** Groq retired `llama-3.3-70b-versatile` in August 2026, which many AI-written tutorials still use. Defaults are current models and can be changed with an env var, without code changes.

## Known limitations

- No login: the brief asks for a public demo, so anyone with the link can see and change inquiries. A real deployment would add authentication.
- The rate limiter counts rows in the database, which is fine at this scale. A busy app would use Redis.
- Free AI tiers have daily limits; when they run out, inquiries are still saved through the fallback.

See [`CODE-WALKTHROUGH.md`](CODE-WALKTHROUGH.md) for a plain-language tour of the code, and [`docs/BUG-LOG.md`](docs/BUG-LOG.md) for real bugs found while building.
