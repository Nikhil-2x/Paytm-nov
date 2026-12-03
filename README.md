# Udhaar Copilot

An AI business partner for small Paytm merchants (kirana stores). It is built for the hackathon prompt _"Build the AI business partner for every Paytm merchant."_

| Feature                          | What the merchant gets                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Udhaar ledger + Credit Score** | A record of every buy-now-pay-later purchase. Each customer gets a 300–900 score (modelled on CIBIL, but our own) with the reason behind it. A red warning and a Telegram alert fire when you give udhaar to someone below _your_ threshold. The score warns but never blocks.                                                                                                                                                                                                             |
| **Interest (optional)**          | 0% by default. The merchant can set a monthly rate per customer; the app suggests one from the score (750+ → 0%, good → 1%, watch → 1.5%, risky → 2%). Simple interest, only after the due date, never charged backwards ([ADR 0003](docs/adr/0003-interest-is-simple-and-locked-in.md)).                                                                                                                                                                                                  |
| **Customers and transactions**   | Full customer profiles (mobile with call/WhatsApp, address, lifetime spend, udhaar taken and repaid), numbered invoices and receipts, and a Transactions view across all customers.                                                                                                                                                                                                                                                                                                        |
| **Voice + text billing**         | Hold the mic and say "do kilo chawal, ek Parle-G, Ramesh ke udhaar mein". ElevenLabs transcribes it, a Groq tool-calling agent builds a **draft** bill, and ElevenLabs speaks the reply back. Nothing is saved until you tap Confirm.                                                                                                                                                                                                                                                      |
| **Pooled stock orders**          | Join or start a pool with shops within 5 km. The combined quantity unlocks the supplier's bulk tier for everyone, and delivery is split by quantity. Each merchant sees only their own Share; the supplier sees the whole order. Every participant's phone number is one tap away.                                                                                                                                                                                                         |
| **Nearby shops map**             | A Leaflet/OpenStreetMap map and list of shops within 5 km showing the _categories_ they stock (never their prices or quantities), their contact number, and their open pools.                                                                                                                                                                                                                                                                                                              |
| **Stock editing**                | Merchants edit or remove any item. Suppliers keep stock on hand per product; accepting a pooled order needs enough stock and reserves it.                                                                                                                                                                                                                                                                                                                                                  |
| **Ask your shop (AI Q&A)**       | A chat that answers questions and analyses the shop's own data: sales, udhaar, customers, stock, pools. English, हिंदी or मराठी; the merchant chooses to type or speak, and to get replies as text, voice or both. Off-topic questions get a polite refusal ([ADR 0004](docs/adr/0004-assistant-reads-only-and-refuses-outside-the-shop.md)).                                                                                                                                              |
| **Analytics + export**           | Charts for any period (sales by payment mode, udhaar flow, best sellers, categories, weekdays, hours, udhaar ageing, credit bands) with table views, and downloads as Excel, PDF or CSV.                                                                                                                                                                                                                                                                                                   |
| **Telegram notifications**       | Customers (`@udhaar_customer_bot`) get an invoice after every bill, a receipt after every payment, `/balance`, and dues reminders where they **choose how much to repay**: they send an amount, get a UPI QR for it, and press "I've paid". Merchants (`@udhaar_merchant_bot`) get every udhaar and payment update, "Received / Not received" buttons for those claims, low-stock alerts with a "join this pool, save ₹X" nudge, pool updates, and weekly/monthly reports written by Groq. |

### Demo logins

Every account uses OTP **1234** (no SMS is sent). The login screen has one-tap buttons, or use a direct link:

- Merchant (demo shop): <http://localhost:5173/api/auth/demo/9000000001?next=/m>
- Supplier: <http://localhost:5173/api/auth/demo/9100000001?next=/s>
- Other shops: `9000000002` to `9000000008`. `9000000009` is Patel Stores in Whitefield, deliberately outside the 5 km radius. Second supplier: `9100000002`.

### Connecting Telegram

1. **Merchant:** go to Settings, scan the QR (or tap Open Telegram), then press Start in `@udhaar_merchant_bot`.
2. **Customer:** open the customer's page in Udhaar and have them scan the QR, which opens `@udhaar_customer_bot`.
3. Press **Send now** in Settings to fire any scheduled message straight away.

The bots use long polling, so no public URL is needed. Only one server process may poll a bot token at a time.

## Architecture

```
packages/shared   pure domain logic: creditScore, computeShares (pool math), haversine, FIFO payment allocation, zod schemas
apps/server       Express 5 + node:sqlite
  agent/          Groq tool-calling loop over an in-memory draft (never writes the DB — ADR 0002)
  assistant/      read-only Q&A agent over the shop's data, 3 languages, fixed refusal (ADR 0004)
  services/analytics.ts, exports.ts   period KPIs and breakdowns; Excel (exceljs), PDF (pdfkit), CSV
  integrations/   groq (model failover on rate limits), elevenlabs STT/TTS (+ Groq Whisper fallback), telegram (long polling)
  notify/         notify() → notifications table + Telegram; jobs (dues, low stock, AI summaries); bot command handlers; event wiring
  jobs/           node-cron schedule (Asia/Kolkata): 10:00 dues, Mon 09:00 weekly, 1st 09:00 monthly, every 5 min close due pools
apps/web          Vite + React 19, TanStack Query, React Router, Leaflet
```

- Money is stored as integer paise everywhere.
- **Credit score:** starts at 650. On-time repayment ratio ±150. Days overdue up to −200. Credit use −80 to +20. Tenure up to +60. Recent missed due dates up to −100. The result is clamped to 300–900.
