# Make.com setup: SEC Form D operating-company leads to Google Sheets

By Good Works Studio.

Actor: https://apify.com/goodworksstudio/sec-form-d-funding-leads-enriched

## Step 1 — Schedule

Add a **Schedule** trigger. Daily is enough for a funding-lead list. Set the time you want the sheet refreshed.

## Step 2 — Call the Actor

Add **HTTP → Make a request**.

- URL: `https://api.apify.com/v2/acts/goodworksstudio~sec-form-d-funding-leads-enriched/run-sync-get-dataset-items?memory=512`
- Method: `POST`
- Header `Authorization`: `Bearer YOUR_APIFY_TOKEN`
- Header `Content-Type`: `application/json`
- Body type: Raw, JSON
- Request content:

```json
{
  "dateFrom": "2026-12-15",
  "dateTo": "2026-12-26",
  "operatingCompaniesOnly": true,
  "computeNewMoneyDelta": true,
  "maxItems": 4
}
```

Turn on **Parse response**. The response is an array of leads. For a rolling window, replace the dates with Make date functions, or omit `dateFrom` and `dateTo` to use the last 14 days.

## Step 3 — Append each lead to Google Sheets

Add an **Iterator** on the HTTP array, then **Google Sheets → Add a Row**.

Map these flat fields:

- filingDate
- companyName
- industryGroup
- leadScore
- newMoneyRaisedUsd
- amountSoldUsd
- primaryContactName
- phone
- city
- state
- deltaStatus
- sourceUrl

Run once to confirm rows appear. Cost is $0.005 per run plus $0.015 per lead returned.
