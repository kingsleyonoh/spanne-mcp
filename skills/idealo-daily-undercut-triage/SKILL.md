---
name: idealo-daily-undercut-triage
description: Pull changed idealo SKUs from a Spanne monitor since yesterday (0 extra credits) and separate genuine fast direct-shop undercuts from slow-delivery or marketplace noise.
---

# Idealo Daily Undercut Triage (Zero Extra Credits)

Use this workflow when a seller or operations manager running a Spanne monitor (on a monthly monitoring plan or pay-per-result credits — see `spanne_plans` or https://spanne.dev/#price for live rates and cadences) wants a fast morning briefing of what changed since yesterday without spending extra credits.

Spanne is strictly read-only and reports factual market changes only. Never prescribe a new retail price or recommend automatic repricing actions. Report gaps and headroom in each monitor's native currency (`€` for `de`/`at`/`fr`/`it`/`es`, `£` for `uk`). Spanne is independent of idealo.

## Prerequisites

1. **Connect Spanne MCP:** `https://api.spanne.dev/mcp` (Streamable HTTP with OAuth sign-in, or `Authorization: Bearer $SPANNE_API_KEY`).
2. **Active Spanne monitor:** Reading results from an existing monitor costs **0 extra Spanne credits**. If no monitor exists yet, ask the user which country and products they want to watch before calling `spanne_monitor_create` (note `positionInIdealoList: true` if they also want Shipping-Trap detection on monitor runs, since monitors default to `false`, plus any desired `depth` from `1` up to `"all"` and `around`).

## Step-by-Step Workflow

### 1. Locate active monitor(s)
- Call `spanne_monitor_list` to list configured monitors with their `country`, `intervalHours`, `products` count, `status`, and `lastCheckedAt` timestamp.
- If multiple country monitors exist, confirm whether to triage all of them (grouped strictly by currency, never mixing `€` and `£`) or one specific monitor.

### 2. Pull only changed rows since yesterday (0 credits)
- Compute the ISO-8601 timestamp for 24 hours ago (or the user's requested window, e.g. 4 hours for a Plan Hourly monitor).
- Call `spanne_monitor_results` with:
  - `monitorId`
  - `changedOnly: true`
  - `since: "<ISO-8601-timestamp>"`
  - `responseFormat: "detailed"` (paginate with `cursor` / `nextCursor` if more rows exist; `"detailed"` returns each item's full `result` object with `result.own`, `result.competitors[]`, `marketplace`, and `delivery`)
- If `0` rows changed, report that cleanly with the monitor's `lastCheckedAt` timestamp and stop.

### 3. Triage changed rows into 4 factual buckets

1. **New Rank Loss to a Fast Direct Shop (Highest Priority)**
   - Rows where `result.own.rank > 1` (or rank dropped) and `result.competitors[0]` is a direct shop (`marketplace == null`) without an explicit slow-delivery lag (`>7` days).
   - Show: `SKU`, `Product`, `Own Delivered Total`, `New Rank`, `#1 Direct Shop`, `#1 Delivered Total`, `Delivered Gap`, `Delivery Text`.

2. **New Rank Loss to a Marketplace or Slow-Delivery Offer (>7 Days)**
   - Rows where `result.competitors[0].marketplace != null` (`Amazon`, `eBay`, `Kaufland`, `ManoMano`, `OTTO`, etc.) OR `result.competitors[0].delivery` shows a delivery window beyond 7 days.
   - Show both `result.competitors[0]` and the next competitor returned (`result.competitors[1]`, or deeper if the monitor's `depth` is higher) so the operator can see the gap against fast direct shops separately.

3. **Newly Reached `#1` with Headroom (>= 1.00 EUR/GBP)**
   - Rows where `result.own.rank === 1` and `result.own.headroomCents >= 100`, sorted descending by `result.own.headroomCents`.
   - Show: `SKU`, `Product`, `Own Delivered Total`, `#2 Shop`, `#2 Delivered Total`, `Headroom Below #2`.

4. **Own Offer Missing (`result.status === "own_offer_missing"`)**
   - Products where the seller's own offer disappeared from idealo since the previous check (often a feed export error, out-of-stock flag, or rejected EAN).
   - List `SKU`, `EAN / Product ID`, `Product`, and `Cheapest Active Delivered Total` so ops can check their shop feed.

### 4. Optional live sheet or instant re-check
- If the user wants these live monitor figures synced into Google Sheets or Excel (zero extra credits), call `spanne_monitor_feed` with `action: "rotate"` (confirm first if a feed link already exists, as `rotate` replaces the prior URL; the URL is shown once as `url` for Google Sheets `=IMPORTDATA(...)` and `urlDe` for German Excel, and `action: "revoke"` ends it).
- If the user updates a price in their shop and wants immediate confirmation on a single SKU, call `idealo_offers` with `fresh: true` (counts as 1 lookup credit; rate-limited to once per minute per product).

## Do Not
- Do not spend extra credits running fresh lookups unless the user explicitly asks to re-check a specific SKU now.
- Do not recommend a target price or say "match competitor X".
- Do not filter out competitors by star rating automatically.
