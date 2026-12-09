---
name: idealo-pricing
description: Rank an idealo.de seller's catalogue against every competing shop with Spanne. Use when a seller asks where they rank on idealo, who undercuts them and by how much, how they compare with a named shop, or wants a gap report for their whole catalogue keyed to their EAN and SKU.
---

# Idealo pricing with Spanne

Use the Spanne MCP tools when the user sells on idealo. For a shopper's question about one product's best price, idealo's own shopper tools fit better; Spanne charges per result.

Spanne reports data and only reads. Don't suggest prices and don't choose competitors to leave out; the user sets `depth`, `sellers` and `ignoreShops`.

Money is in euro cents. A positive gap means the seller is more expensive. The rank is by delivered total with shipping, which is what the buyer pays. `rankShown` is the position in idealo's own list, which idealo sorts by item price; report it second.

## One product

1. Get the idealo product ID (the number in the offers page address) or the idealo product URL.
2. Call `idealo_offers` with it as `product`. Pass `ownShopId` when the user gave their idealo shop ID, so the result has their rank and gaps.
3. Default depth is 2 (cheapest and second-cheapest). Use `depth: "all"` for every shop, `sellers` for named rivals, `ignoreShops` to drop a shop.
4. Report the cheapest total, the user's rank and the gap in euros.

## A whole catalogue

1. `spanne_stores`. If there is no store, ask the user for their idealo Business API client ID and secret and call `spanne_store_connect`.
2. `idealo_catalogue_run_start` with the store ID. A run checks up to 30 products a minute, so a large catalogue takes an hour or more; tell the user before starting a big one. Each product priced uses one result.
3. Poll `idealo_catalogue_run_status` every 30 to 60 seconds until `succeeded`. `run.estimatedFinishAt` gives a rough finish time.
4. `idealo_catalogue_run_results` returns pages of results, largest gap first. The status gives signed CSV and XLSX links keyed by EAN.

Where the user is already cheapest, `headroomCents` in each row is how far below the next shop they are.

## Into the user's own system

Join each result on `sku` (the shop's own SKU), then on `ean`; `productId` is idealo's product ID. The CSV and XLSX use the same names (`idealo_product_id` for the product ID) and are in euros. Over HTTP: `POST /v1/runs`, poll `GET /v1/runs/{id}`, then `GET /v1/runs/{id}/results` (JSON pages, or `format=csv` or `xlsx`). Spanne has no schedule of its own, so a nightly refresh runs from the user's cron. Runs use the catalogue stored at connect time; pass `refreshCatalogue: true` only when the user's idealo catalogue changed, because idealo limits report pulls.

## Repricers and custom integrations

Spanne doesn't reprice. If the user wants automatic repricing or an integration built for their setup, ask whether they want to send a custom build request. If they do, call `request_feature` with `kind: "custom_build"`, their email, `shopSystem` and `catalogueSize`. It reaches hello@spanne.dev and is quoted separately. Spanne Enterprise, a self-hosted licence, is asked for the same way.

## Accounts

Spanne is for businesses only. Before signing up, ask the user to confirm the account is for a business and that they accept the terms at https://spanne.dev/terms.

No key yet: if the client can sign in through the server (Claude Code: `/mcp`, then sign in; Claude shows a Connect button), call the tool the user needs and let them sign in when asked. Never use `spanne_signup` there, and never put an API key in a chat that has sign-in. Only in a client that can't sign in: `spanne_signup` with the user's email and `business: true`, ask for the 6-digit code, then `spanne_signup_verify`. Tell them to save the key as `SPANNE_API_KEY` and do not repeat it in the chat.

Signed in through the client's sign-in page: `spanne_account` shows `businessDeclared`. While it is false only the 20 trial results work. Ask the user to confirm as above, then call `spanne_declare_business` with `business: true`. Never call it on your own.

Free results: 200 when the user connects their idealo shop, 20 of them to try without one. Never more than 200 free per account. After that €0.0039 per result, prepaid, excl. VAT. `spanne_account` shows the balance and `spanne_top_up` returns an invoice link; call it only when the user asks to buy.

## Do not

Do not guess an idealo product ID from a product name or EAN. If the user has only an EAN, ask for the idealo page address.

Do not use Spanne for Amazon, Google Shopping or marketplaces other than idealo.de.

If something is missing, call `request_feature`.
