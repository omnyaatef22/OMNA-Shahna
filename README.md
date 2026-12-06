# Shahna · شحنة — last-mile delivery for Cairo

**Live site:** https://omnyaatef22.github.io/OMNA-Shahna/
Part of [OMNA Automation Studio](https://omnyaatef22.github.io/OMNA-Automation-Projects/).

Shahna is a delivery desk built in n8n for small couriers and online stores. It handles each parcel from start to finish:

1. Orders come in from a store API or a staff form.
2. Gemini reads messy Egyptian addresses in Arabic, English or both. OpenStreetMap then places each address on the map.
3. Each order is assigned to a zone with a confidence score. Addresses it is unsure about go to the dispatcher before a driver is sent.
4. Every morning at 08:00, Shahna plans the routes by zone, driver capacity and nearest stop.
5. Each driver gets a phone page served by n8n. A stop is marked **delivered** with a doorstep photo, which Gemini checks, and the cash collected. Otherwise it is marked **failed** with a reason.
6. Failed stops are rescheduled. The customer can pick a new day from a link. After 3 failed attempts the parcel is returned.
7. Every evening at 21:00, Shahna reconciles cash per driver, closes the runs and moves stops nobody attempted to tomorrow.
8. Customers follow their parcel with a private tracking code.

All data lives in one Google Sheet with these tabs: Orders, Drivers, Zones, Runs, Events, Settings and Errors. Messages go out by email (Gmail) and Telegram. Shahna does not use SMS.

## Workflows (7 · 159 nodes)

| File | What it does |
|---|---|
| `shahna-0-setup.json` | Run it once. It creates the sheet with 6 Cairo zones, sample drivers, 14 sample orders and the settings. |
| `shahna-1-address-ai.json` | Sub-workflow. It runs Gemini address parsing, Nominatim geocoding, then zone and confidence. |
| `shahna-2-order-intake.json` | Store API `POST /webhook/shahna-order` (header `x-store-key`) and form `/form/shahna-new-order`. |
| `shahna-3-dispatch-routes.json` | Runs at 08:00 and from form `/form/shahna-dispatch`. It plans routes and emails each driver their app link. |
| `shahna-4-driver-app-proof.json` | Driver page `GET /webhook/shahna-driver`, stop updates `POST /webhook/shahna-stop`, rescheduling `/webhook/shahna-reschedule`. |
| `shahna-5-cash-reports-errors.json` | Runs at 21:00. It reconciles cash and sends the day report, and holds the error workflow for all of Shahna. |
| `shahna-6-website-live-api.json` | The webhooks behind the site: `shahna-clean`, `shahna-demo-order`, `shahna-board`, `shahna-track`. |

## Setup

1. Import every file into n8n. Connect these credentials: Google Sheets OAuth2, Gmail OAuth2, Google Gemini (PaLM) API and Telegram (optional).
2. Run **Shahna 0** and copy the spreadsheet ID it returns. Replace `YOUR_SPREADSHEET_ID` in workflows 1–6 with that ID.
3. Replace `YOUR_ADDRESS_WORKFLOW_ID` with the ID of Shahna 1.
4. Set **Shahna 5** as the error workflow of the others.
5. In the **Settings** tab, fill in:
   - `dispatcher_email`
   - `telegram_chat_id` (optional)
   - `n8n_base`
   - `site_url`
   - `store_key`
6. Publish workflows 1–6.

The website works without the server too. When n8n is offline it shows recorded results from `recorded.json`.

Built with n8n by Omneya.
