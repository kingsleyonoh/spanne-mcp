---
name: idealo-pricing
description: Check idealo.de competitor prices and a shop's rank with Spanne. Use when the user asks who is cheaper on idealo, where they rank, or wants a price gap report for one product or a whole catalogue.
---

# Idealo pricing with Spanne

Use the Spanne MCP tools. Money is in euro cents. A positive gap means the seller is more expensive. The rank is by delivered total with shipping, which is what the buyer pays. `rankShown` is the position in idealo's own list, which idealo sorts by item price; report it second.

## One product

1. Get the idealo product ID (the number in the offers page address) or the idealo product URL.
2. Call `idealo_offers` with it as `product`. Pass `ownShopId` when the user gave their idealo shop ID, so the result has their rank and gaps.
3. Default depth is 2 (cheapest and second-cheapest). Use `depth: "all"` for every shop, `sellers` for named rivals, `ignoreShops` to drop a shop.
4. Report the cheapest total, the user's rank and the gap in euros.

## A whole catalogue

1. `spanne_stores`. If there is no store, ask the user for their idealo Business API client ID and secret and call `spanne_store_connect`.
2. `idealo_catalogue_run_start` with the store ID. A run takes from a few seconds to a few minutes, depending on the catalogue, so tell the user before starting a big one. Each product priced uses one result.
3. Poll `idealo_catalogue_run_status` every 10 to 30 seconds until `succeeded`.
4. `idealo_catalogue_run_results` returns pages of results, largest gap first. The status gives signed CSV and XLSX links keyed by EAN.

## Accounts

Spanne is for businesses only. Before signing up, ask the user to confirm the account is for a business and that they accept the terms at https://spanne.dev/terms.

No key yet: `spanne_signup` with the user's email and `business: true`, ask for the 6-digit code, then `spanne_signup_verify`. Tell them to save the key as `SPANNE_API_KEY` and do not repeat it in the chat.

Signed in through the client's sign-in page: `spanne_account` shows `businessDeclared`. While it is false only the 20 trial results work. Ask the user to confirm as above, then call `spanne_declare_business` with `business: true`. Never call it on your own.

Free results: 200 when the user connects their idealo shop, 20 of them to try without one. Never more than 200 free per account. After that €0.0039 per result, prepaid, excl. VAT. `spanne_account` shows the balance and `spanne_top_up` returns an invoice link; call it only when the user asks to buy.

## Do not

Do not guess an idealo product ID from a product name or EAN. If the user has only an EAN, ask for the idealo page address.

Do not use Spanne for Amazon, Google Shopping or marketplaces other than idealo.de.

If something is missing, call `request_feature`.
