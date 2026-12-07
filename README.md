# Kirana Copilot

A digital *khata* (credit ledger) for small Indian shops. Owners record *udhaar* by speaking or typing in Hindi, English or Hinglish, scan paper bills with the phone camera, send WhatsApp reminders and collect payments online.

Built with Next.js 16, React 19, MongoDB (Mongoose), Zod and Google Gemini. Installable as a PWA.

## Features

- **Voice and text entries.** Say or type *"Ramesh ne 500 ka atta liya"* and it becomes a structured entry: customer, amount, credit or payment, items and phone. Gemini handles text and voice notes. Without an API key, a rule-based Hinglish parser still handles typed entries.
- **Bill scanning.** Photograph a printed or handwritten *parchi*. Each line is read into an editable list, saved as one udhaar entry and sent to the customer on WhatsApp as an itemised bill.
- **Khata.** Each customer's outstanding balance and full history.
- **Reminders.** WhatsApp messages in Hinglish or Hindi, with a tone that firms up as the balance ages: friendly, then firm from 7 days, then a final reminder from 15 days.
- **Online payment.** A PayPal link for any unpaid entry. A webhook marks the entry paid even if the customer closes the tab before being redirected.
- **Ask your shop.** Plain-language questions like *"Sabse zyada udhaar kiska hai?"* (who owes the most?) are answered from the ledger data.
- **One shop per mobile number.** Log in with a mobile number. Each number has its own shop, kept separate from every other shop's data. Choose from three shop types (kirana, medical, clothes) to tune item suggestions and the AI's context.
- **Bilingual interface.** English and Hindi.

## Getting started

Requires Node 20+ and Docker.

```bash
npm install
npm run db:up      # MongoDB on localhost:27018, plus a database browser at http://localhost:8081
cp .env.example .env   # optional: add GEMINI_API_KEY for AI, PayPal keys for payments
npm run db:seed    # optional: demo data for mobile 9999999999 (or pass a number: npm run db:seed 98xxxxxxxx)
npm run dev
```

Open http://localhost:3000 and log in with any 10-digit Indian mobile number.

### Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | In production | Defaults to `mongodb://localhost:27018/kirana`, which matches the Docker setup above, so local runs need nothing. Set it to a hosted database when deploying. |
| `GEMINI_API_KEY` | For AI | Voice entries, bill scanning, AI reminders and questions. Without it, typed entries use the rule-based parser and reminders use templates. |
| `GEMINI_MODEL` | No | Main model. Default `gemini-2.5-flash`. |
| `GEMINI_FALLBACK_MODEL` | No | Tried once if the main model is over quota or unavailable. Default `gemini-3.5-flash-lite`. |
| `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` | For payments | Payment links. |
| `PAYPAL_WEBHOOK_ID` | For payments | Verifies webhook signatures. Subscribe to `CHECKOUT.ORDER.APPROVED` and `PAYMENT.CAPTURE.COMPLETED`, pointed at `/api/webhooks/paypal`. |
| `PAYPAL_API_BASE` | No | Default is the sandbox, `https://api-m.sandbox.paypal.com`. |
| `PAYPAL_CURRENCY`, `INR_PER_USD` | No | Payment currency (default `USD`) and the conversion rate (default `84`). |
| `APP_URL` | For payments | Public URL PayPal redirects back to. Default `http://localhost:3000`. |
| `SHOP_NAME`, `SHOP_OWNER` | No | Names used by the seed script. |

## Project layout

```
src/lib/
  ai.ts        Gemini calls, entry and bill parsing, reminders, Q&A, rule-based fallback
  db.ts        Mongo connection, shops, customers, ledger queries
  ledger.ts    Balances, amount to collect, mark-paid
  auth.ts      Mobile-number login and sessions
  paypal.ts    Orders, capture, webhook verification
  catalog.ts   Shop types and item suggestions
src/app/
  add/         Composer (voice/text) and BillScanner
  khata/       Customer list and per-customer ledger
  api/         Route handlers: parse, scan, ask, transactions, pay-link, reminder, webhooks
public/sw.js   Service worker and offline page
```

## Engineering challenges

**Reliable output from messy, mixed-language input.** Owners write the same person as "रमेश", "RAMESH" and "ramesh", and they use words like *diye*, *jama* and *de gaya* to mean a payment. The AI is told to write names in Roman letters, and `tidyName` normalises capitalisation, so each person keeps one khata. Every model response is checked against a Zod schema. When a name or amount is missing, the owner gets a specific prompt to try again rather than a generic error. The rule-based fallback needs a separate pattern for Hindi payment words, because the regex word boundary `\b` only recognises ASCII letters.

**Never trusting the model with money.** The model reads the bill line by line, but the app adds up the total itself and compares it with the total printed on the bill. The owner reviews and edits every line before saving, and the saved total is always the sum of the lines shown.

**Payment correctness.** A payment can be confirmed twice: once by the redirect and once by the webhook. Marking an entry paid is a single conditional update (`status: "pending"` → `"paid"`), so it only takes effect once. A payment link never asks for more than the customer owes in total, which accounts for cash already paid.

**Staying usable on free-tier AI.** Gemini's free tier returns 429 (over quota) and 503 (overloaded) often enough to matter. On those errors the app tries a fallback model that has its own quota. If both fail, the owner sees a message that says what happened and what to do, such as typing the entry instead. Requests time out after 45 seconds so the owner is never left waiting on a hung connection.

**From one shop to many.** Moving from a single demo shop to a shop per mobile number meant adding a shop check to every query, route and page (20 files). Each transaction is looked up through its customer's shop, so one owner can never read or change another owner's entries.

## Known limitations

- **Demo login.** Login takes a mobile number with no one-time code, so it identifies the owner but does not prove it: anyone who knows a shop's mobile number can open that shop. Add SMS OTP before real use.
- Sessions are random tokens stored only as SHA-256 hashes and expire after 30 days.

## Deploying

Deploys to Vercel as a standard Next.js app. Set the environment variables above, using a hosted MongoDB (e.g. Atlas) for `MONGODB_URI` and your deployed URL for `APP_URL`.
