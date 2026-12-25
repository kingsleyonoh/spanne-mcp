---
name: idealo-shipping-trap-audit
description: "Audit a shop's top 50 to 250 idealo SKUs for shipping-trap rank losses (item-price #1 losing delivered-total #1), slow-delivery or marketplace #1 offers, and #1 headroom below the #2 shop across idealo.de, .at, .fr, .it, .es, and .co.uk using Spanne."
---

# Idealo Shipping-Trap & Headroom Audit

Use this workflow when a seller or e-commerce agency wants a structured competitive audit of their idealo catalogue across any of idealo's six European sites (`de`, `at`, `fr`, `it`, `es`, `uk`).

Spanne is strictly read-only and reports facts only. Never tell the seller what retail price to set, never recommend raising or lowering prices, and never drop competitors on your own without the user's explicit `ignoreShops` rule. Report every figure as an observed gap or headroom in the site's native currency (`€` for `de`/`at`/`fr`/`it`/`es`, `£` for `uk`). Spanne is independent of idealo.

## Prerequisites

1. **Connect Spanne MCP:** `https://api.spanne.dev/mcp` (Streamable HTTP with OAuth sign-in, or `Authorization: Bearer $SPANNE_API_KEY`). Never ask the user to paste an API key or idealo Client Secret directly into chat; use OAuth sign-in or `spanne_store_connect_link`.
2. **Confirm target country site(s):** Always ask which idealo site(s) the shop sells on (`de`, `at`, `fr`, `it`, `es`, `uk`). Never assume Germany.
3. **Confirm scope & competitor depth:** Default `depth` is `2` competitors, and callers can choose any integer depth from `1` up to `"all"`. For this audit, suggest `depth: 5` (so fast direct rivals behind a slow or marketplace `#1` remain visible), `positionInIdealoList: true`, and `around: { above: 2, below: 2 }` (default `{ above: 2, below: 3 }`, up to `10` each). Ask the user before running if they want to pass `ignoreShops` (for example `["marketplace:Amazon", "marketplace:eBay"]`) or inspect shop star ratings via `raw: true` on a smaller subset.

## Step-by-Step Workflow

### 1. Verify account and shop connection
- Call `spanne_account` to confirm `businessDeclared` and available credit balance. Start with 200 free results on a personal email (no shop login needed), or 1,000 free results immediately with a company email (once per domain) or an eligible verified idealo shop (once per shop). Eligible partner referrals can unlock 5,000 extra results once per shop and person.
- Call `spanne_stores` to check whether the target country's idealo shop is already connected.
- If no store is connected yet:
  - For a quick ad-hoc audit without connecting a store, accept idealo product IDs or URLs (`productIds`) and/or EANs (`eans`) — typically 20 to 250 top SKUs (check live batch limits in `spanne_account` / https://api.spanne.dev/openapi.json) — plus `country` and the seller's `ownShopId` if known, and run `idealo_catalogue_run_start` without `storeId`.
  - For a full store audit, call `spanne_store_connect_link` with `country` and `label` so the user enters their idealo Business API credentials directly on Spanne's secure connect page.

### 2. Run the audit batch
- Start a run with `idealo_catalogue_run_start`:
  - Pass `storeId` (or `country` + `productIds`/`eans` + optional `ownShopId`), `depth: 5` (or the user's chosen depth from `1` up to `"all"`), `positionInIdealoList: true`, and `around: { above: 2, below: 2 }`.
  - Inform the user of the exact SKU count and credit cost (`€0.0030` per successful product result, `€3.00` per 1,000, excl. VAT; failed/missing rows cost `€0`) before launching runs above their free allowance.
- Poll `idealo_catalogue_run_status` every 30 to 60 seconds for short runs only (~300 products take about a minute; if `estimatedFinishAt` is more than 10 minutes away or `phase` is `"pulling_catalogue"`, inform the user, offer `spanne_webhook_set`, and stop polling).
- Retrieve detailed rows with `idealo_catalogue_run_results` passing `responseFormat: "detailed"` (paginate with `cursor` / `nextCursor`; `"detailed"` is required because concise rows omit `competitors[].delivery`, `competitors[].marketplace`, and `around`), or use `downloads.json` / `downloads.csv` / `downloads.csvDe` / `downloads.xlsx` for larger batches.

### 3. Group results into 4 factual tables
Never mix EUR (`€`) and GBP (`£`) in the same summary totals. Convert minor units (`*Cents`) to major units using each result's `currency`.

1. **Shipping-Trap SKUs (`own.rankShown === 1` AND `own.rank > 1`)**
   - Products where the shop appears `#1` in idealo's default item-price list, yet loses `#1` once shipping is added.
   - Columns: `SKU`, `EAN / Product ID`, `Own Item Price`, `Own Delivered Total`, `List Rank`, `Delivered Rank`, `#1 Delivered Shop`, `#1 Delivered Total`, `Delivered Gap`.

2. **`#1` Headroom SKUs (`own.rank === 1` AND `own.headroomCents >= 100`)**
   - Products where the shop is already cheapest on delivered total with at least 1.00 EUR/GBP gap below the `#2` delivered offer, sorted descending by `own.headroomCents`.
   - Columns: `SKU`, `Product`, `Own Delivered Total`, `#2 Shop`, `#2 Delivered Total`, `Headroom Below #2`.

3. **Slow-Delivery or Marketplace `#1` Undercuts (`own.rank > 1`)**
   - Products where the `#1` delivered offer either shows an explicit delivery window over 7 days in `competitors[0].delivery` OR carries a non-null `competitors[0].marketplace` (`Amazon`, `eBay`, `Kaufland`, `ManoMano`, `OTTO`, etc.).
   - Show both `competitors[0]` and the next fastest direct-shop offer visible in `competitors` (plus `around` neighbors) so the seller sees the fast-shipping direct rival.
   - Note on star ratings: never filter blindly by star rating on idealo (major retailers and Amazon 1P frequently carry low idealo shop ratings). Report observed delivery text and marketplace tags factually.

4. **Direct Fast Undercuts (`own.rank > 1`)**
   - Remaining SKUs beaten by a fast direct shop, sorted by largest percentage or currency gap.
   - Columns: `SKU`, `Product`, `Own Delivered Total`, `Own Rank`, `#1 Direct Shop`, `#1 Delivered Total`, `Gap`.

### 4. Close with factual totals & optional exports
- Summarize: total SKUs checked, count in each of the 4 buckets, sum of observed `#1` headroom across bucket 2, and median delivered undercut gap across buckets 3 and 4.
- Offer the signed download links (`downloads.csvDe` for semicolon/decimal-comma German Excel and JTL-Ameise, `downloads.csv` for Google Sheets, or `downloads.xlsx`) and mention `spanne_monitor_create` (pay-per-result credits or monthly monitoring plans — check live plans and cadences via `spanne_plans` or https://spanne.dev/#price) if the user wants recurring checks.

## Do Not
- Do not suggest target prices or write "you should raise/lower your price to X".
- Do not guess idealo product IDs from product titles; require EANs, idealo product IDs, idealo URLs, or a connected idealo store.
- Do not apply `ignoreShops` unless the user explicitly asks to exclude specific shops or marketplaces.
