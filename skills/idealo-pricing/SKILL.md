---
name: idealo-pricing
description: Rank an idealo seller's catalogue against every competing shop with Spanne across idealo's six European sites (idealo.de, .at, .fr, .it, .es and .co.uk all live). Use when a seller asks where they rank on idealo, who undercuts them and by how much, how they compare with a named shop, wants a gap report for their whole catalogue keyed to their EAN and SKU, or wants those figures fed into their own system (n8n, Make, Shopware, WooCommerce, PrestaShop, Magento, JTL-Wawi, Google Sheets, a script).
---

# Idealo pricing with Spanne

Use the Spanne MCP tools when the user sells on idealo. For a shopper's question about one product's best price, idealo's own shopper tools fit better; Spanne charges per result.

Spanne reports data and only reads. Don't suggest prices and don't choose competitors to leave out; the user sets `depth`, `sellers` and `ignoreShops`. Report a gap as a fact ("you are €4.10 above the cheapest with shipping" or "£4.10" for UK), never as advice such as "set your price to" or "you could raise your price by". The pricing decision is the user's.

## Countries and currency

Spanne covers all six idealo European sites (all live now):
- `de`: Germany (`idealo.de`, `EUR`, €)
- `at`: Austria (`idealo.at`, `EUR`, €)
- `fr`: France (`idealo.fr`, `EUR`, €)
- `it`: Italy (`idealo.it`, `EUR`, €)
- `es`: Spain (`idealo.es`, `EUR`, €)
- `uk`: United Kingdom (`idealo.co.uk`, `GBP`, £)

Always ask which idealo country site(s) the user sells on; never assume Germany. If the user already shared an idealo URL, product link or shop domain, suggest that country and ask them to confirm (and whether they also sell on other idealo sites).

A country behind the launch gate returns `503` (`country_not_enabled`) with no charge. `GET https://api.spanne.dev/v1/countries` lists every country's live status without a key.

Money fields (`*Cents`) are in minor units of each result's `currency`: euro cents for `EUR` (`de`, `at`, `fr`, `it`, `es`), pence for `GBP` (`uk`). Format output in the result's currency (`€` or `£`) and never mix currencies. `idealo.co.uk` results are returned in GBP; Spanne credits, plans and invoices are always billed in EUR (€0.0030 per result, €3.00 per 1,000, excl. VAT).

A positive gap means the seller is more expensive. The rank is by delivered total with shipping, which is what the buyer pays (ties break by lower item price, never shared). `rankShown` is the position in idealo's default list, which idealo sorts by item price; report it second. Lookups and catalogue runs read every offer by default (up to 800) so `rankShown` is always filled unless capped over 800 offers or opted out with `positionInIdealoList: false`; on monitors, opt in with `positionInIdealoList: true`.

## One product

1. Get the idealo product ID (with `country`: `de`, `at`, `fr`, `it`, `es`, `uk`), an `ean` (with `country`), or the full idealo product URL (from any of the six country sites).
2. Call `idealo_offers` with `product` and `country`, or `ean` and `country` (if a URL is passed, `country` is inferred; never send a conflicting `country`). Pass `ownShopId` when the user gave their idealo shop ID for that country, so the result has their rank, nearby rivals (`around`) and gaps. If EAN lookup returns `ean_lookup_unavailable` (free), ask for the idealo product URL or product ID instead.
3. `depth` defaults to 2 (cheapest two shops) and accepts any whole number from `1` or `"all"` for every shop. `around` returns nearby rivals (default 2 above and 3 below your offer), `sellers` reports named rivals, and `ignoreShops` drops a shop. When the user is already cheapest, `own.headroomCents` shows how far below the next shop they are.
4. Report the cheapest total, the user's rank, nearby shops (`around`) and the gap in the result's currency (`€` or `£`).
5. Offers are at most 5 minutes old (`ageSeconds` says how old). Right after the user changed a price, pass `fresh: true` to read idealo now; once a minute per product, and not with `maxAgeSeconds`.

## A whole catalogue

1. `spanne_stores`. Each idealo country shop is its own store (`country` + `ownShopId`). If there is no store for that country, call `spanne_store_connect_link` with `country` and `label` to give the user a single-use 60-minute HTTPS link (`https://api.spanne.dev/connect/<token>`) so they enter their idealo Business API Client ID and Client Secret directly into Spanne without pasting secrets into chat. (Only use `spanne_store_connect` directly in headless scripts reading from local environment variables.)
2. If the user does not have idealo Business API credentials yet, check 2 to 3 product URLs immediately with their 20 free trial results and point them to https://spanne.dev/docs/idealo-business-api.
3. `idealo_catalogue_run_start` with the store ID. 300 products take about a minute, so a catalogue of 10,000 takes about half an hour; tell the user before starting a big one. Each product priced uses one result.
4. Poll `idealo_catalogue_run_status` every 30 to 60 seconds for short runs only. `run.estimatedFinishAt` gives a rough finish time; if it is more than about 10 minutes away (or while `phase` is `pulling_catalogue`), tell the user when it should finish, offer a webhook (`spanne_webhook_set`) and stop polling.
5. `idealo_catalogue_run_results` returns pages of results, largest gap first. The status gives signed CSV and XLSX links keyed by SKU and EAN, with `country` and `currency` columns.

Where the user is already cheapest, `headroomCents` in each row is how far below the next shop they are.

Each run is compared with the store's previous run with the same options and country: `changedOnly: true` on `idealo_catalogue_run_results` returns only the products whose rank, price, gap or competitors moved. `idealo_catalogue_run_cancel` stops a run; what it priced stays charged and in its results.

## Google Sheets and Excel

For a sheet that refreshes itself, call `spanne_store_feed` with the store ID and `action: "rotate"`. It returns a URL that serves the store's latest results as CSV (and `urlDe` for semicolon/comma European Excel), with no key and no charge. The user pastes `=IMPORTDATA("<url>")` into a cell. The URL is shown once; tell the user to keep it like a password. Rotating again replaces it, and `action: "revoke"` ends it.

## Into the user's own system

After sign-up, the business's own system is the real user: a repricing script, n8n or Make, Shopware, WooCommerce, PrestaShop, Magento, JTL-Wawi, Google Sheets or a database. When the user wants Spanne there, read [connect.md](connect.md) (the same text is the MCP resource `spanne://guides/connect`) and follow it: ask what they run, set up a monitor with a signed webhook or a feed link, write the receiver for their stack, prove one event arrives with `spanne_webhook_deliveries` (`sendTest: true`), then hand over.

Rows join on `sku` (the shop's own SKU), then on `ean`; `productId` is idealo's product ID. The CSV and XLSX use the same names (`idealo_product_id` for the product ID), end with `country` and `currency`, and are in major currency units (euros or pounds). Runs and monitors use the catalogue stored at connect time; pass `refreshCatalogue: true` only when the user's idealo catalogue changed, because idealo limits report pulls.

## Repricers and custom integrations

Spanne doesn't reprice. If the user wants automatic repricing or an integration built for their setup, ask whether they want to send a custom build request. If they do, call `request_feature` with `kind: "custom_build"`, their email, `shopSystem` and `catalogueSize`. It reaches hello@spanne.dev and is quoted separately. Spanne Enterprise (larger sellers and agencies; a self-hosted deployment is quoted on request) is asked for the same way.

## Accounts and billing

Spanne is for businesses only. Before signing up, ask the user:
1. Which idealo country site(s) they sell on (`de`, `at`, `fr`, `it`, `es`, `uk`): never assume Germany.
2. To confirm the account is for a business and that they accept the terms at https://spanne.dev/terms.

If Spanne's tools already answer, the client is connected: call `spanne_account` and carry on. Don't sign up again.

No key yet: if the client can sign in through the server (Claude Code: `/mcp`, then sign in; Claude shows a Connect button), call the tool the user needs and let them sign in when asked. Never use `spanne_signup` there, and never put an API key in a chat that has sign-in. Only in a client that can't sign in: `spanne_signup` with the user's email, `business: true` and `countries` (or `country`), ask for the 6-digit code, then `spanne_signup_verify`. Tell them to save the key as `SPANNE_API_KEY` and do not repeat it in the chat. If the user pastes a key into the chat, don't repeat it either: tell them to store it as `SPANNE_API_KEY`, and because it was shown in a chat, to revoke it (`DELETE /v1/keys/{id}`) and use a new one.

If an assistant cannot call HTTP POSTs or add custom MCP connectors, send the user to `https://api.spanne.dev/connect?country=<cc>` (one secure page for sign-up, B2B/terms confirmation, idealo shop connect and the first free catalogue check).

Signed in through the client's sign-in page: `spanne_account` shows `businessDeclared`. While it is false only the 20 trial results work. Ask the user to confirm their country site(s), business status and terms as above, then call `spanne_declare_business` with `business: true` and `countries`. Never call it on your own.

Free results: 200 when the user connects their idealo shop, 20 of them to try without one. Never more than 200 free per account across all shops and countries. A shop that signs up through a Spanne partner unlocks 5,000 extra free results when it connects its idealo shop, once per shop and person. After that €0.0030 per result (€3.00 per 1,000), prepaid, excl. VAT (EUR billing across all countries, including `idealo.co.uk`). `spanne_account` shows the balance and `spanne_top_up` lets the user pick card (a Creem checkout) or invoice (bank transfer) and returns the payment link; call it only when the user asks to buy.

Optional monthly monitoring plans: Plan S (€39/mo, up to 250 products, up to 8 checks a day every 3 hours), Plan M (€89/mo, up to 750 products, up to 6 checks a day every 4 hours) and Plan Hourly (€79/mo, up to 250 products, every hour / up to 24 checks a day), prepaid monthly by card (Creem) or by invoice in EUR excl. VAT, no trial, cancel any time. Faster tiers — Plan 30-min (€129/mo, up to 250 products every 30 minutes) and Plan 5-min (€249/mo, up to 100 products every 5 minutes) — are waitlist-only (`spanne_plan` with `action: "waitlist"`, free). Call `spanne_plans` to inspect current plans and slot usage; call `spanne_plan` only when the user asks to subscribe, cancel or join the waitlist.

The first top-up or monthly plan needs the invoice details: check `businessDetails` in `spanne_account` first, and if they're missing, ask the user for the company name, street, postcode, city, country and VAT ID (if the business has one), then call `spanne_business_details_set`.

## Do not

Do not guess an idealo product ID from a product name. Use `ean` with `idealo_offers`, or ask for the idealo product URL.

Do not ask the user to paste an API key or an idealo Client Secret into chat. Use `spanne_store_connect_link` (`https://api.spanne.dev/connect/<token>`).

Do not assume Germany when a user hasn't named a country.

Do not use Spanne for Amazon, Google Shopping or marketplaces other than idealo (`idealo.de`, `.at`, `.fr`, `.it`, `.es`, `.co.uk`).

If something is missing, call `request_feature`.
