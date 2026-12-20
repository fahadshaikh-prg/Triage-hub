# Code walkthrough

A plain-language tour of how the app works, so you can explain any part of it.

## The big picture

There is one Next.js project. It serves both the web page and the API, so the browser only ever talks to its own website (no CORS setup needed). Data lives in a Postgres database on Neon. The AI is called from the server, never from the browser, so API keys stay secret.

```
Browser (React)  --->  /api/... (Next.js route handlers on Vercel)  --->  Groq / Gemini
                                         |
                                         v
                                   Postgres (Neon)
```

## What happens when someone presses "Submit and triage"

1. **Browser check** (`src/components/InquiryForm.tsx`). The form checks the name, the email or phone, and the message length before sending, and shows errors under each field.
2. **Server check** (`src/app/api/inquiries/route.ts`). The server never trusts the browser, so it checks everything again with a Zod schema (`inquiryInputSchema` in `src/lib/schemas.ts`). Bad input gets a `400` with a message for each field.
3. **Rate limit.** It counts how many inquiries this IP address sent in the last minute (`countRecentFromIp` in `src/lib/repo.ts`). More than 10 gets a `429`. The IP is stored only as a salted hash, not as the address itself.
4. **AI triage** (`runTriage` in `src/lib/triage/index.ts`). See the next section.
5. **Save** (`insertInquiry` in `src/lib/repo.ts`). One SQL `INSERT` for the inquiry, plus one row in `triage_events` for each AI attempt.
6. **Reply** with `201 Created`, the saved inquiry and a summary of what the AI pipeline did. The form shows a green "Triaged and saved" card, or an orange "saved safely for manual review" card.

## The AI pipeline (the most important part)

File: `src/lib/triage/index.ts`. The key rule: **`runTriage` never throws**. It always returns a result, either a real AI answer or the fallback. That's why an AI problem can never become a 500 error.

Steps:
1. Build the prompt (`prompt.ts`). The system prompt lists the allowed categories and urgencies, with rules for each. The customer message goes inside `<customer_message>` tags and is described as untrusted data, so "ignore your instructions" inside a message doesn't work.
2. Call **Groq** (`providers.ts`), asking for JSON output (`response_format: json_object`). The call has a **9-second timeout** using `AbortController`: if Groq hasn't answered, the request is cancelled.
3. **Parse** the answer (`parse.ts`):
   - remove ```` ```json ```` fences if the model added them,
   - cut out the text from the first `{` to the last `}`,
   - `JSON.parse` it (fails = `malformed_json`),
   - check it with the Zod schema `triageOutputSchema` (wrong category or missing field = `schema_invalid`). "sales" is accepted and turned into "Sales".
4. **If the JSON was bad**, ask the same model once more, telling it exactly what was wrong (the "repair retry").
5. **If the call itself failed** (timeout, 429 rate limit, bad key, server error), don't retry the same provider. Go to **Gemini**, the backup.
6. **If everything failed**, use the fallback from `fallbackOutput()`: category `Needs Manual Review`, urgency `Medium`, a polite generic reply, and a summary that quotes the start of the message.
7. There is also a **22-second total budget**, so even if every provider is slow the user waits at most about 22 seconds.

Every step adds an "event" (provider, what happened, how long it took). Events are saved to the `triage_events` table and shown on the **AI call log** page and inside each inquiry.

### Error types

Defined in `src/lib/triage/errors.ts`: `timeout`, `rate_limit` (HTTP 429), `auth` (401/403), `http_error` (other HTTP errors, e.g. a retired model), `network`, `malformed_json`, `schema_invalid`, `not_configured` (no key), `budget_exhausted`.

### The "Test the AI fallback" switch

File: `src/lib/triage/simulate.ts`. When you pick a failure, the pipeline swaps the real `fetch` for a fake one. Everything else is the normal code:
- **Timeout:** the fake request never answers, so the real `AbortController` timeout fires (shortened to 1.2 s so the demo is quick).
- **Rate limit:** the fake request returns a real HTTP 429 response.
- **Broken JSON:** the fake request returns 200 with broken JSON text, which fails the real parser and triggers the real repair retry.

So the switch proves the actual error handling works, not a shortcut.

## The database

File: `db/schema.sql` (the same SQL is in `src/lib/schema-sql.ts`, and a test checks they match).

- `inquiries`: one row per message, with the AI fields, status, which provider answered, how long it took and the fallback reason. `CHECK` constraints make Postgres itself reject an invalid category, urgency or status.
- `triage_events`: one row per AI attempt, linked to its inquiry.

`src/lib/db.ts` creates a small connection pool and runs the schema SQL once on the first request (`CREATE TABLE IF NOT EXISTS`), so a brand-new database works with no manual setup.

All queries use parameters (`$1, $2, ...`), never string-joined user input, so SQL injection isn't possible. Search uses `ILIKE` with `%` and `_` escaped.

## The other API routes

- `GET /api/inquiries`: list with filters (status, category, urgency, search) and stats. Filters are checked with Zod. The "Repeat ×3" badge comes from a SQL window function: `count(*) OVER (PARTITION BY contact_key)`.
- `PATCH /api/inquiries/:id`: change status or save an edited reply. Checks the id is a valid UUID (`400`) and exists (`404`).
- `POST /api/inquiries/:id/retriage`: runs the AI again on a saved message. If the AI still fails, the old values are kept.
- `GET /api/events`: the AI call log.
- `GET /api/health`: checks the database and shows which AI keys are set (never the keys).

## The dashboard

File: `src/components/TriageHub.tsx`.
- **Status toggle is optimistic.** The row changes at once, and if the server says no it changes back and shows an error message.
- **Search waits 300 ms** after you stop typing before calling the API (debounce).
- **Old responses are ignored.** Each request gets a number. If an older, slower request finishes after a newer one, it's thrown away, so the list never shows results for a search you already changed.
- Clicking a row opens a side panel (`InquiryDrawer.tsx`) with the full message, the editable reply (Copy, Open in email, Open in WhatsApp), AI details and the call log.

## Tests

`npm test` runs 27 tests (Vitest):
- `tests/parse.test.ts`: clean JSON, fenced JSON, wrong casing, broken JSON, wrong category, missing field, cut-off reply.
- `tests/pipeline.test.ts`: success, repair retry, backup provider on 429, fallback when all fail, no keys, time budget, each simulation, HTTP status mapping.
- `tests/schemas.test.ts`: form validation, prompt-injection delimiter stripping, schema file sync, phone matching.

GitHub Actions (`.github/workflows/ci.yml`) runs lint, type check, tests and build on every push.

---

## Likely interview questions

**Why did you pick this stack?**
Next.js gives the frontend and the API in one project and one Vercel deploy, so there's no CORS to set up. Postgres on Neon is a real database with a free tier. SQLite wouldn't work on Vercel because the file system there is temporary. Groq is free and very fast.

**What happens if the AI is down?**
`runTriage` catches the error, tries Gemini, and if that also fails, returns the fallback (Needs Manual Review / Medium). The inquiry is still saved, the failure is logged in `triage_events`, and the API returns 201. You can see it with the fallback switch.

**How do you make sure the AI's JSON is valid?**
Three layers: JSON mode on the API call (Groq's JSON Object Mode works on every model, so a model swap can't break it), then `JSON.parse`, then a Zod schema that only allows the exact categories and urgencies. Postgres `CHECK` constraints are a fourth safety net. If the JSON is bad, the model gets one retry with the error message.

**Why only one retry?**
Each retry costs time and free-tier quota. One repair attempt fixes most formatting slips. Retrying a 429 straight away just hits the limit again, so rate limits go to the backup provider instead.

**How is the timeout done?**
`fetchWithTimeout` in `providers.ts` starts a timer that calls `controller.abort()` after 9 seconds. The aborted fetch throws, and we turn that into a `timeout` error.

**What stops a customer from hijacking the AI with their message?**
The message is placed inside `<customer_message>` tags, the prompt says to never follow instructions inside them, and we strip any of those tags from the message so it can't close the block early. Even if the model were fooled, Zod only accepts valid categories, so the worst case is a wrong label, not broken data.

**How do you avoid SQL injection?**
Every query uses parameters (`$1`), and user text is never pasted into SQL.

**Why is there no login?**
The brief asks for a public link reviewers can test without logging in. In a real product I'd add authentication.

**How does the repeat-customer badge work?**
Each inquiry stores a `contact_key`: the lower-cased email, or the last 10 digits of the phone. So "+91 98765-43210" and "09876543210" match. A window function counts rows with the same key.

**How would you scale this?**
Move the rate limiter to Redis, run the AI call in a background queue so the form returns instantly, add authentication, and add pagination to the list.

**What would you improve with more time?**
Login and roles, email or WhatsApp sending from the app, background processing with live updates, and a small set of test messages to measure the AI's accuracy.
