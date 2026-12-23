---
name: idealo-eu-spread-matrix
description: Compare live delivered prices, offer counts, and cross-border spreads across idealo.de, .at, .fr, .it, .es, and .co.uk for a list of EANs or idealo product IDs using Spanne.
---

# Idealo 6-Country EU Spread Matrix

Use this workflow when a brand, distributor, EU-entry agency, or cross-border wholesale desk wants to compare live delivered prices and price dispersion across idealo's six European sites (`de`, `at`, `fr`, `it`, `es`, `uk`).

Spanne is strictly read-only and reports factual market data only. Never recommend buy/sell decisions or target prices, and never silently convert GBP (`£`) into EUR (`€`) unless the user explicitly supplies an exchange rate. Spanne is independent of idealo.

## Prerequisites

1. **Connect Spanne MCP:** `https://api.spanne.dev/mcp` (Streamable HTTP with OAuth sign-in, or `Authorization: Bearer $SPANNE_API_KEY`). Never ask the user to paste an API key into chat.
2. **Confirm countries:** Ask which idealo sites to include (for example all six `["de", "at", "fr", "it", "es", "uk"]`, or EUR-only `["de", "at", "fr", "it", "es"]`). Never assume Germany only.
3. **Confirm identifiers:** Accept a list or CSV of EANs (`eans`) and/or idealo product IDs or URLs (`productIds`, up to 2,000 items per spread). Do not invent or guess product IDs from product names.

## Step-by-Step Workflow

### 1. Check account balance and cost upfront
- Call `spanne_account` to confirm `businessDeclared`, credit balance and live per-result pricing (also at https://spanne.dev/#price; live countries at `GET https://api.spanne.dev/v1/countries`).
- Explain clearly before launching: a spread run checks each input item across each requested country (up to `items x countries` successful lookups at the account's per-result rate, €0.0030/result / €3.00 per 1,000, excl. VAT; unavailable/unmatched country slots cost €0). Note that EAN resolution has a per-account daily cap (ask the user if they have idealo product IDs when running large lists).

### 2. Start and poll the spread matrix
- Call `spanne_spread` with `action: "start"`, the user's `eans` and/or `productIds`, and their chosen `countries` array.
- Poll `spanne_spread` with `action: "status"` and the returned `spreadId` (every minute) until finished.
- Retrieve rows with `spanne_spread` (`action: "results"`, `spreadId`), which returns up to 50 rows in JSON plus a signed `downloads.csv` link for the complete matrix.

### 3. Present the cross-border matrix cleanly
- **Keep EUR and GBP strictly separate:**
  - Across EUR countries (`de`, `at`, `fr`, `it`, `es`), report per-country cheapest delivered total (`sites.<cc>.cheapestTotalCents` in `€`), median delivered total (`sites.<cc>.medianTotalCents` in `€`), offer count (`sites.<cc>.offers`), `cheapestSite`, `dearestSite`, `spreadCents` (formatted in `€`), and `spreadPercent`.
  - Display `uk` (`idealo.co.uk`) in its own GBP (`£`) column. Do not fold `uk` into EUR `spreadCents` or `spreadPercent` unless the user explicitly provides an FX rate and asks for a converted column.
- **Highlight the Top 15 Spreads:** Sort EUR-matched SKUs descending by `spreadPercent` (and show `spreadCents` in `€` alongside) so the operator immediately sees where cross-border price dispersion is widest.
- **Flag missing or thin markets:** Clearly separate SKUs with 0 offers on a given country site (unlisted opportunity) from SKUs with 1 to 2 offers vs crowded markets (10+ offers).

### 4. Drill down & export
- If the user wants full competitor details on any single SKU/country (competing shops, shipping breakdown, delivery windows, marketplaces, `around` neighbors, or `raw: true`), call `idealo_offers` with the desired `depth` (`1` up to `"all"`).
- Share the signed `downloads.csv` export link from `spanne_spread` (`action: "results"`) so the team can pull the full matrix into Excel or Google Sheets.

## Do Not
- Do not silently convert GBP (`£`) to EUR (`€`) using a guessed exchange rate.
- Do not infer arbitrage profitability without user-provided shipping, VAT, and landed cost inputs.
- Do not use Spanne for Amazon, Google Shopping, or non-idealo sites.
