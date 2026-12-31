# SEC Form D Operating Company Leads – starter kit

More Good Works Studio tools & free sample: https://goodworksstudio.github.io

![Demo: SEC Form D operating-company leads, before and after](https://raw.githubusercontent.com/GoodWorksStudio/sec-form-d-starter/main/demo.gif)

By **Good Works Studio**.

This starter kit calls the Apify Actor **SEC Form D Operating Company Leads – New Money Raised** and drops CRM-ready operating-company funding leads into Google Sheets.

Store listing: https://apify.com/goodworksstudio/sec-form-d-funding-leads-enriched

> **Ready-to-run $19 toolkit (one-time):** Want the zero-dependency Python 3 + local SQLite deduplication pipeline (`--dry-run` included), 5-node n8n workflow, and Claude/Cursor MCP config in one download? [Get the SEC Form D Fresh-Money Lead Pipeline ($19)](https://goodworksstudio.gumroad.com/l/gxpbst) — or email `aiteamsetup@mail.grokbot.com` for a fixed-price n8n install ($250–$500).

## Free sample: 25 fresh operating-company raises

[Download `sample-25-fresh-raises.csv`](https://github.com/GoodWorksStudio/sec-form-d-starter/blob/main/sample-25-fresh-raises.csv) (raw: [sample-25-fresh-raises.csv](https://raw.githubusercontent.com/GoodWorksStudio/sec-form-d-starter/main/sample-25-fresh-raises.csv)).

25 real SEC Form D/A rows returned by the live Actor `goodworksstudio/sec-form-d-funding-leads-enriched` on December 28, 2026 (filing dates December 22-28, 2026). Pooled funds, DSTs, REITs, and fund-style vehicles are left out, and every row shows new money raised since the prior filing above $0. Each row was checked against the SEC filing XML and the prior filing. Columns: Filing Date, Company, New Money Raised (USD), Cumulative Sold (USD), Executive Name, Role, Phone, State, Priority Score, Direct SEC Filing URL.

## What you get

- Operating-company Form D leads. Pooled funds and SPVs are excluded by default.
- New money raised since the prior filing, so a cumulative amendment is not mistaken for a fresh raise.
- Executive name and phone when the filing lists them, plus a 0–100 priority score.
- Flat columns for HubSpot, Salesforce, Clay, Airtable, or Google Sheets.

Price: $0.005 per run plus $0.015 per lead returned. Filtered-out pooled funds are not charged.

> **Transparent cost math:** **100 operating-company leads = $1.51** ($0.005 run start + $0.015 × 100), vs. $500+/month enterprise funding databases. No subscription. Pay only per lead returned.

## Raw feed vs. our output

Real public SEC filings. The raw side is what a plain Form D pull returns. The right side is what this Actor returned.

| | Raw SEC EDGAR Form D feed | Our output |
| --- | --- | --- |
| Who is in the list | Operating companies mixed with pooled funds and SPVs. In one verified New York pull of 10 filings (filed December 23, 2026), 8 were pooled investment funds, including Alliance Consumer Growth Fund VI, L.P. ($121,850,000 sold) and TowerBrook Investors VII (Onshore), I.L.P. | Operating-company leads by default. Pooled funds and SPVs are left out, and filtered-out funds are not charged. |
| Money shown | The cumulative amount sold so far on that filing | **New money raised since the company's prior filing**, next to the cumulative total |
| Shape | Nested filing data: related persons are a nested list, and amounts sit in separate offering fields | Flat CRM-ready columns |
| Who to call | Buried in the nested related-person list | Executive name, role, and phone in their own columns |
| Priority | None | 0–100 priority score |
| Source | Accession number and CIK | Direct SEC filing link on every lead |

Real examples from a verified 512 MB run on December 27, 2026. Amounts were checked against the SEC filing XML and the prior filing.

| Company | Raw filing shows (cumulative sold) | Our output: new money since prior filing | Executive | Phone | Priority score | SEC filing |
| --- | ---: | ---: | --- | --- | ---: | --- |
| Lirio, Inc. | $18,878,500 | **$17,278,500** (prior filing showed $1,600,000) | Michael R West, Executive Officer | 865-243-8000 | 93 | [SEC filing](https://www.sec.gov/Archives/edgar/data/1696371/000169637126000005/0001696371-26-000005-index.htm) |
| AlphaLitigation Inc. | $2,842,173 | **$1,042,173** (prior filing showed $1,800,000) | Anand Upadhye, Executive Officer | 4155135303 | 86 | [SEC filing](https://www.sec.gov/Archives/edgar/data/2112552/000211255226000003/0002112552-26-000003-index.htm) |
| Loving Is Inc. | $890,000 | **$890,000** (prior filing showed $0) | Jennifer Loving, Executive Officer | 815-690-9095 | 78 | [SEC filing](https://www.sec.gov/Archives/edgar/data/2155970/000215597026000002/0002155970-26-000002-index.htm) |
| Siftsy, LLC | $395,000 | **$0** (prior filing already showed $395,000) | Leon Lyakovetsky, Executive Officer | 6463896186 | 50 | [SEC filing](https://www.sec.gov/Archives/edgar/data/2171147/000217114726000002/0002171147-26-000002-index.htm) |

Siftsy, LLC is the case a cumulative total hides: the amendment still shows $395,000 sold, but no new money came in since the prior filing.

## Copy-paste input

```json
{
  "dateFrom": "2026-12-15",
  "dateTo": "2026-12-26",
  "operatingCompaniesOnly": true,
  "computeNewMoneyDelta": true,
  "maxItems": 4
}
```

No API key other than your Apify token is required.

## Sample output

From the verified 512 MB run on December 27, 2026 (build 1.0.7, run `FhIwLl0SKkAKQc4TT`). Full rows are in `sample-output.json`.

```json
{
  "companyName": "Siftsy, LLC",
  "industryGroup": "Other Technology",
  "isOperatingCompany": true,
  "amountSoldUsd": 395000,
  "previousAmountSoldUsd": 395000,
  "newMoneyRaisedUsd": 0,
  "deltaStatus": "computed",
  "leadScore": 50,
  "primaryContactName": "Leon Lyakovetsky",
  "primaryContactRole": "Executive Officer",
  "phone": "6463896186",
  "city": "NEW YORK",
  "state": "NY",
  "filingDate": "2026-12-23",
  "isAmendment": true,
  "sourceUrl": "https://www.sec.gov/Archives/edgar/data/2171147/000217114726000002/0002171147-26-000002-index.htm"
}
```

## Files

- `sample-input.json` — input used for the verified run
- `sample-output.json` — dataset rows from that run
- `sample-output.csv` — the same verified rows as flat columns
- `sample-25-fresh-raises.csv` — free 25-row sample of fresh operating-company raises (December 22-28, 2026)
- `llms.txt` — short factual summary for AI search and assistants
- `n8n-workflow.json` — import into n8n: dry-run, manual or weekday trigger → settings → Apify Actor or built-in sample → dedupe against Google Sheets → filter by new money, state and industry → Google Sheets, optional HubSpot, Slack and email digest, with error alerts
- `make-blueprint-guide.md` — 3-step Make.com setup
- `mcp-config.json` — Apify MCP config pinned to this Actor

## n8n

1. In n8n, import `n8n-workflow.json`. The sticky notes on the canvas hold the full setup.
2. Click **Dry run with sample data (no accounts)**. It runs built-in sample filings through the same dedupe and filters and writes nothing.
3. For live runs, add an Apify Header Auth credential on **Fetch SEC Form D leads from Apify** (header `Authorization`, value `Bearer` plus your own Apify API token), and connect Google Sheets, Slack and Gmail.
4. In **Lead settings**, replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_SLACK_CHANNEL_ID` and `YOUR_EMAIL`. Create the Leads tab with this header row: accessionNumberLogged, filingDate, companyName, raiseType, tier, newMoneyRaisedUsd, cumulativeSoldUsd, industryGroup, contactName, contactRole, phone, city, state, outreachOpener, secFilingUrl, loggedAt.
5. Set `dryRun` to false, test with **Run now (manual)**, then publish the workflow and set it as its own error workflow.

## MCP

Paste `mcp-config.json` into your MCP client. The pinned URL is:

```
https://mcp.apify.com?tools=goodworksstudio/sec-form-d-funding-leads-enriched
```

Running the Actor through MCP uses your Apify account.
