# Spanne MCP: your idealo.de catalogue against every competing shop

For idealo.de sellers and the agents that work for them. Connect the shop's idealo Business account once, and Spanne checks every product it lists, matched to the shop's own EAN and SKU: its rank by price with shipping, each competing shop by name, the gap to the cheapest, and the lead over the next shop where it's already cheapest.

Your agent signs you up, tops up and runs the whole catalogue from the chat. Spanne only reads. It never changes a price or anything else in your shop.

**200 free results when you connect your idealo shop, 20 of them to try without one. Never more than 200 free per account.**

[When to use it](#when-to-use-it) | [Install](#install) | [What to ask](#what-to-ask) | [Your own system](#use-the-results-in-your-own-system) | [Tools](#tools) | [Pricing](#pricing) | [Custom builds](#repricers-and-integrations-built-for-you) | [Support](#support-and-feature-requests)

## When to use it

- A seller asks where they rank on idealo, who undercuts them and by how much, or how they compare with a shop they name.
- They want that for the whole catalogue, as a CSV or XLSX keyed to their EAN and SKU, or loaded into their own system.
- For a shopper's question about one product's best price, idealo's own shopper tools fit better. Spanne charges per result and sells to businesses only.
- Next to other idealo seller tools, Spanne starts from the seller's whole catalogue matched by EAN and SKU, names every competing shop with its price, and gives the rank with shipping and the headroom to the next shop. An account works as soon as it is made, with no waitlist.

The rank is by delivered total, item price plus shipping, which is what the buyer pays. The position in idealo's own list, which idealo sorts by item price, comes second as `rankShown`. Spanne reports data only: it never suggests a price and never picks which competitors to leave out. `depth`, `sellers` and `ignoreShops` are the user's to set. Spanne is independent of idealo.

## Hosted server

```text
https://api.spanne.dev/mcp
```

Streamable HTTP, stateless, no local install. Sign in with OAuth, or send `Authorization: Bearer sk_spanne_...`. The server answers `initialize` and `tools/list` without a key, so a client can read the tools before you sign up.

## Use in Claude

In Claude (claude.ai, Claude Desktop and the mobile apps), add Spanne as a connector: Settings, Connectors, Add custom connector, with the URL `https://api.spanne.dev/mcp`. Then ask for what you need, for example "Where do I rank on idealo for product 123456789, and who is cheaper?"

The first request that needs an account shows a Connect button. Sign in there with your email; that creates the account the first time. Claude needs no API key, and you never paste one into the chat.

Spanne sells only to businesses. After the first sign-in, Claude asks you to confirm that the account is for a business and that you accept the [terms](https://spanne.dev/terms), then records it with `spanne_declare_business`. Until then only the 20 trial results work.

If something is refused:

- "No credits left" (402): no results are left to spend. The free results or paid credits are used up, or a catalogue run in progress holds them until it finishes. Wait for the run, or ask Claude to top up; `spanne_top_up` returns a pay link, and nothing is charged until you pay.
- "For businesses only" (403): confirm the business declaration as above.
- "The invoice needs the business's details first" (409): the first top-up needs your company name, street address, postcode, city, country and VAT ID if you have one. Give them to Claude, which saves them with `spanne_business_details_set`. Nothing is charged before that.
- A shop connect is refused: if idealo rejected the client ID and secret, check them in idealo Business ([guide](https://spanne.dev/docs/idealo-business-api)). If idealo couldn't be reached, try again in a few minutes.

## Install

Pick your client. Each command adds the server. The first call that needs an account starts sign-up.

```text
Claude Code     claude mcp add --transport http spanne https://api.spanne.dev/mcp
Claude Code     claude plugin marketplace add kingsleyonoh/spanne-mcp
(plugin)        claude plugin install spanne@spanne
Codex           codex mcp add spanne --url https://api.spanne.dev/mcp
Any client      {"mcpServers":{"spanne":{"type":"http","url":"https://api.spanne.dev/mcp"}}}
```

With an API key instead of OAuth:

```text
Claude Code     claude mcp add --transport http spanne https://api.spanne.dev/mcp --header "Authorization: Bearer $SPANNE_API_KEY"
Codex           export SPANNE_API_KEY=sk_spanne_...
                codex mcp add spanne --url https://api.spanne.dev/mcp --bearer-token-env-var SPANNE_API_KEY
```

Codex `~/.codex/config.toml`:

```toml
[mcp_servers.spanne]
url = "https://api.spanne.dev/mcp"
bearer_token_env_var = "SPANNE_API_KEY"
```

Cline reads [llms-install.md](llms-install.md).

### Sign up from inside the client

Spanne sells only to businesses. Your agent first asks you to confirm the account is for a business and that you accept the [terms](https://spanne.dev/terms). Then ask it: "Sign me up for Spanne with me@example.com." It calls `spanne_signup` with `business: true`, you read the 6-digit code from your email, and it calls `spanne_signup_verify` with the code. The key comes back once. Save it as `SPANNE_API_KEY`.

Signed in through your client's OAuth page instead? That account starts without the business declaration and can use only the 20 trial results. Your agent asks you to confirm, then calls `spanne_declare_business`.

The same sign-up over plain HTTP:

```bash
curl -X POST https://api.spanne.dev/v1/signup \
  -H 'content-type: application/json' -d '{"email":"me@example.com","business":true}'
curl -X POST https://api.spanne.dev/v1/signup/verify \
  -H 'content-type: application/json' -d '{"email":"me@example.com","code":"123456"}'
```

## What to ask

| Goal | Tool | Example prompt |
|---|---|---|
| Who is cheapest on one product | `idealo_offers` | "Who are the two cheapest shops for idealo product 5505557?" |
| See every offer | `idealo_offers` with `raw` | "List every offer for idealo product 5505557, cheapest first." |
| My rank on one product | `idealo_offers` with `ownShopId` | "My idealo shop ID is 12345. Where do I rank on product 5505557?" |
| Compare to one rival | `idealo_offers` with `sellers` | "Where does example-shop.de stand on product 5505557, and how far is it from me?" |
| Price a whole catalogue | `idealo_catalogue_run_start` | "Run my store against idealo and tell me where I am more than 5 percent over the cheapest." |
| Where I'm already cheapest | `idealo_catalogue_run_results` | "Where am I the cheapest, and how far ahead of the next shop am I?" |
| Collect the finished run | `idealo_catalogue_run_results` | "Give me the CSV for that run." |
| What moved since the last run | `idealo_catalogue_run_results` with `changedOnly` | "What changed since this morning's run? Where did I lose first place?" |
| Check credits | `spanne_account` | "How many Spanne results do I have left?" |
| Invoice details | `spanne_business_details_set` | "Invoices go to Beispiel Handels GmbH, Musterstraße 1, 10115 Berlin, Germany, VAT ID DE123456789." |
| Buy credits | `spanne_top_up` | "Top up 5000 results." |
| A repricer built for my shop | `request_feature` with `kind: "custom_build"` | "I'd like my Shopware prices updated from this automatically. Can someone build that?" |

`idealo_offers` takes an idealo product ID or the product's idealo URL. The ID is the number in an offers page address such as `https://www.idealo.de/preisvergleich/OffersOfProduct/5505557_-....html`. Money is in euro cents. A positive gap means you are more expensive.

## Use the results in your own system

Every result carries the seller's own identifiers, so it joins onto a Shopware, JTL-Wawi, WooCommerce or Shopify catalogue, an ERP or a Google Sheet.

| Join on | JSON field | CSV and XLSX column |
|---|---|---|
| The shop's SKU (first choice) | `sku` | `sku` |
| EAN (when SKUs differ) | `ean` | `ean` |
| idealo's product ID | `productId` | `idealo_product_id` |

The fields most systems want: `own.rank` (`own_rank`), `own.rankShown` (`own_rank_in_idealo_list`), `own.totalCents` (`own_total`), `own.headroomCents` (`headroom`), and per competitor `competitors[].seller`, `competitors[].totalCents` and `competitors[].gapCents` (`competitor_1_seller`, `competitor_1_total`, `competitor_1_gap`, and so on). JSON is in euro cents; the CSV and XLSX are in euros.

A nightly import over the HTTP API:

1. Once: `POST /v1/stores` with the idealo Business API client ID and secret. Keep the `storeId`.
2. Each night: `POST /v1/runs` with `{"storeId": "...", "options": {"depth": 3}}` and an `Idempotency-Key` header of the store ID plus the date (add the hour if you run more than once a day). A key repeats one request only: the same key with another store or other options is refused with 409.
   Runs use the catalogue stored at connect time. Products added or removed on idealo since `catalogueFetchedAt` (`GET /v1/stores`) appear only after a run with `"refreshCatalogue": true`. idealo limits report pulls, so send it only when the catalogue changed.
3. Poll `GET /v1/runs/{id}` every minute until `status` is `succeeded`. A run checks up to 30 products a minute.
4. Read `GET /v1/runs/{id}/results?limit=1000&offset=0` page by page, or the whole file with `format=csv` (`&locale=de` for German Excel) or `format=xlsx`.
5. Update the rows in your system where `sku` matches, then by `ean`. Rows with status `ok` or `own_offer_missing` carry competitor prices; the others don't.

Spanne has no schedule of its own, so the nightly timing lives in your cron or job runner.

For Google Sheets without code, make a feed link with `spanne_store_feed` (`action: "rotate"`) and paste it into a cell. With a made-up URL:

```
=IMPORTDATA("https://api.spanne.dev/v1/feeds/sf_EXAMPLE-made-up-token-do-not-use-0123456789.csv")
```

The link serves the latest succeeded run, needs no key and never charges. The `.de.csv` twin is for German Excel. Treat the URL like a password.

The full API is in [openapi.json](https://api.spanne.dev/openapi.json).

## Tools

| Tool | What it does | Writes data |
|---|---|---|
| `idealo_offers` | Competitor offers for one idealo product ID or URL. Options: `depth` (a number or `all`), `raw`, `ownShopId`, `ownRank`, `sellers`, `ignoreShops`. | No |
| `idealo_catalogue_run_start` | Starts a run over a connected store's catalogue, or over given `productIds`. Returns a run ID at once. | Creates a run |
| `idealo_catalogue_run_status` | Status and progress of a run, then a summary, what changed since the store's previous run with the same options, and signed CSV and XLSX links. | No |
| `idealo_catalogue_run_results` | A page of per-product results, largest gap first, each saying what changed since the previous run. Filters: `onlyNotCheapest`, `minGapCents`, `status`, `changedOnly`; the download links it returns hold the same filtered rows. | No |
| `idealo_catalogue_run_cancel` | Cancels a run. A queued run stops at once; a running run stops at the next product and is charged only for the products it already priced, which stay in its results. | Stops a run |
| `idealo_catalogue_runs` | Lists your runs, newest first, optionally for one store, paged. Results are kept 90 days. | No |
| `spanne_store_connect` | Connects your idealo shop with your Business API client ID and secret. Spanne checks them with idealo and stores them encrypted. | Stores credentials |
| `spanne_store_disconnect` | Disconnects a shop: deletes its stored credentials and catalogue, keeps its runs. Deleting the API client in idealo Business withdraws the access at idealo too. | Deletes credentials |
| `spanne_store_feed` | A shop's feed link: a secret URL serving the CSV of its latest succeeded run, for Google Sheets `=IMPORTDATA(...)` and Excel. `show` (default), `rotate` (makes it, or replaces the URL so the old one stops working) or `revoke`. Never charges. | Replaces or deletes a link |
| `spanne_stores` | Lists your shops, connected or disconnected. | No |
| `spanne_store_catalogue` | Lists a connected shop's catalogue, paged and searchable, to choose products for a run. | No |
| `spanne_account` | Remaining results, price per result, whether the account is declared as a business, and the business details invoices are made out to. | No |
| `spanne_top_up` | Creates an invoice for more results and returns its payment link. Nothing is charged by the call. | Creates an invoice |
| `spanne_declare_business` | Records that the account is for a business, after you confirm it and accept the terms. | Records a declaration |
| `spanne_business_details_set` | Sets the company name, address and VAT ID your invoices are made out to. An EU VAT ID is checked with the EU's VIES service. Setting them again replaces the earlier ones. | Replaces the details |
| `spanne_webhook_set` | Sets an HTTPS URL for signed events: a run finished, failed or was cancelled, credits running low, invoices issued and paid, and receipts. | Stores a URL |
| `spanne_signup` | Starts sign-up with an email address and `business: true`. A code arrives by email. | Sends an email |
| `spanne_signup_verify` | Finishes sign-up with the code and returns an API key. | Creates an account |
| `request_feature` | Sends a feature request, a bug report or, with `kind: "custom_build"`, a request for a repricer or integration built for the user. Free. | Sends text |

Catalogue runs, shop connections, top-ups and lookups past the 20 trial results need the business declaration, which `spanne_signup` makes for you. A top-up also needs the business details for the invoice (`spanne_business_details_set`). A run checks up to 30 products a minute, so a large catalogue takes an hour or more, and the run shows a rough finish time. Start a run, poll `idealo_catalogue_run_status` until it says `succeeded`, then read the results. Each run is compared with the store's previous run with the same options, from stored results, so `changedOnly` shows only the products whose rank, price, gap or competitors moved, at no extra cost.

## Pricing

€0.0039 per product result (€3.90 per 1,000), from prepaid credits. Prices excl. VAT. For businesses only. One result is one product priced.

200 free results when you connect your idealo shop, 20 of them to try without one. Never more than 200 free per account. A new account usually starts with 20, and the first connection of its idealo shop brings it to 200 in total. Each idealo shop and each person gets them once.

There is no subscription. Top up when you need more, and pay the invoice. On Apify and RapidAPI the price is $0.0039 per result, billed by the marketplace.

## Repricers and integrations built for you

Spanne itself only reports data. If you want automatic repricing, or an integration built for your shop system or ERP, we build it as a separate service, quoted on request. Ask your agent to send a custom build request (`request_feature` with `kind: "custom_build"`, your email, shop system and catalogue size; it asks you first), or write to hello@spanne.dev.

**Spanne Enterprise** runs Spanne on your own servers under a self-hosted licence, for larger sellers and agencies. Price on request, the same way.

## Privacy

Spanne stores your account email, a hash of your API key and the runs you start (for 90 days), and, for invoices, your company name, address and VAT ID. Idealo Business API credentials are stored encrypted and used only to download your own offer report. A feed link is stored as a hash. IP addresses are logged with API requests and website visits for at most 85 days. Spanne reads prices only and never writes to your shop. Spanne does not sell data. Full policy: https://spanne.dev/privacy. Terms: https://spanne.dev/terms.

## Support and feature requests

Missing a field, a filter or a shop system? Tell us. Call the `request_feature` tool from your agent, open an issue in this repository, send `POST https://api.spanne.dev/v1/feedback` with `{"text": "...", "email": "optional"}`, or write to hello@spanne.dev. It costs nothing, and requests decide what gets built next.

Other ways in: [CLI](https://spanne.dev/setup.md), [HTTP API](https://api.spanne.dev/openapi.json), [Apify Actor](https://apify.com/spanne/idealo-competitor-prices), [RapidAPI](https://rapidapi.com/spanne/api/spanne-idealo-competitor-prices), [llms.txt](https://spanne.dev/llms.txt).

## This repository

The server is hosted. This repository holds the listing files and install metadata: `server.json` for the MCP Registry, `glama.json`, `llms-install.md`, and a Claude Code plugin with a skill. Licence: MIT.
