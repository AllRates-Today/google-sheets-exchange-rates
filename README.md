# google-sheets-exchange-rates

Official central bank exchange rates as Google Sheets formulas. No add-on to install, one file to paste.

```
=CBRATE("ecb", "USD")            → 1.1712     ECB reference rate, 1 EUR in USD
=CBRATE("rbi", "INR", "USD")     → 88.2450    RBI reference rate, 1 USD in INR
=CBRATE("hmrc", "EUR")           → 1.1583     HMRC monthly rate for VAT returns
=CBCONVERT(100, "USD", "EUR")    → 86.37      via the ECB table
=CBDATE("fed")                   → 2026-08-31
=CBTABLE("boe")                  → the whole table as rows
```

## Install

1. Open your sheet, then **Extensions → Apps Script**.
2. Replace the contents of `Code.gs` with [this file](Code.gs) and save.
3. Type a formula. The first call asks for permission to fetch external data.

Or use **Use this template** on GitHub to keep your own copy, and push it to a sheet with [clasp](https://github.com/google/clasp).

## API key

Tax and customs sources (`hmrc`, `ustreasury`, …) and some central banks (`rbi`, …) need a [free API key](https://allratestoday.com/register). In Apps Script open **Project Settings → Script Properties** and add `ALLRATES_API_KEY`. Do not put the key in a cell. `ecb`, `fed`, `boe` and many others work without it.

## Where the numbers come from

`CBRATE`, `CBCONVERT`, `CBDATE` and `CBTABLE` read [AllRatesToday](https://allratestoday.com/central-bank-rates-api/), which republishes each institution's own table once a day: ECB, Federal Reserve, Bank of England, RBI, PBoC, HMRC, US Treasury and 117 more. History is in the API on the [Medium plan and up](https://allratestoday.com/pricing/).

Rates are cached for 30 minutes inside Apps Script, so a sheet full of formulas makes one request per bank.

Source codes: `ecb`, `fed`, `boe`, `boc`, `rba`, `rbi`, `pboc`, `boj`, `snb`, `hmrc`, `ustreasury`, `bazg` and the rest of the [coverage table](https://allratestoday.com/central-bank-rates-api/).

## Real-time rates

These are official daily fixings. For live mid-market rates you need a [free API key](https://allratestoday.com/register) and the [REST API](https://allratestoday.com/docs/) (call it from Apps Script with `UrlFetchApp` and an `Authorization: Bearer` header). A Google Sheets add-on for live rates is coming; until then, use this script.

## License

MIT (this code). Rates read without a key are free to use with visible attribution to [AllRatesToday](https://allratestoday.com).

## 🔗 Links

- **AI agents:** Claude Code plugin `/plugin marketplace add AllRates-Today/claude-code-plugin` · hosted MCP endpoint `https://allratestoday.com/api/mcp` (keyless)
- **New in Oct 2026:** agents can self-issue a trial key — `POST https://allratestoday.com/api/agent/keys` (JSON) → 100 calls / 7 days — and read the keyless [Daily Reference Rate](https://allratestoday.com/reference-rate/) (16:00 London fix) at `https://allratestoday.com/api/open/reference-rate`
- **API Documentation:** [allratestoday.com/developers](https://allratestoday.com/developers)
- **Register (Free):** [allratestoday.com/register](https://allratestoday.com/register)
- **Dashboard:** [allratestoday.com/profile](https://allratestoday.com/profile)
- **Status:** [allratestoday.com/status](https://allratestoday.com/status)
- **Postman:** [allratestoday.com/postman](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- **GitHub:** [github.com/AllRates-Today/google-sheets-exchange-rates](https://github.com/AllRates-Today/google-sheets-exchange-rates)

<sub>AllRatesToday is a trading name of ALLRATESTODAY LIMITED, registered in England and Wales, company number 17660007.</sub>
