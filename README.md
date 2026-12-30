# Spanne MCP: automated idealo competitor prices across 6 European sites

A stateless Streamable HTTP MCP server (**34 tools**, zero local install) for idealo sellers and AI agents across **Germany (`idealo.de`), Austria (`idealo.at`), France (`idealo.fr`), Italy (`idealo.it`), Spain (`idealo.es`) and the United Kingdom (`idealo.co.uk`)**.

- **Automate recurring updates into your system:** schedule price monitors with signed webhooks, change-only diffs and live `=IMPORTDATA` CSV feed links keyed by SKU/EAN (check live plan availability and cadences at [spanne.dev/#price](https://spanne.dev/#price) or via `spanne_plans`).
- **Rank your whole catalogue by EAN and SKU:** connect each country's idealo Business account through a single-use HTTPS link (no secrets pasted in chat) and export CSV/XLSX files ready for Shopware, JTL-Wawi, WooCommerce, PrestaShop, Magento, Shopify, an ERP or Google Sheets.
- **Run a product list without connecting a shop:** send idealo product IDs, URLs or EANs as a storeless batch (`idealo_catalogue_run_start`) or save reusable CSV/TSV lists (`spanne_list`) with your idealo shop ID for rank and gaps.
- **Look up any product immediately:** pass an **EAN/GTIN barcode**, **idealo product ID**, or **idealo product URL** to get every shop offer, delivered total (item price plus shipping), delivery time and currency (`EUR` or `GBP`).

[Check one product without an account](https://spanne.dev/#try), or [check an Excel, CSV or TSV spreadsheet in your browser](https://api.spanne.dev/auth/sheet) with no shop credentials. You can use a personal email address to sign up for your business.

Tell Claude, ChatGPT, Gemini (Google Antigravity App), Claude Code, Codex, Cursor or any MCP client:

```text
Set up recurring idealo competitor price updates for my system with Spanne from https://spanne.dev/setup.md.
```

Try it first without a key (free demo products `5505557` `de`, `205555050` `uk` and `207717261` `fr`; see `GET https://api.spanne.dev/v1/demo`):

```bash
curl "https://api.spanne.dev/v1/products/5505557/offers?country=de"
```

Spanne reports data only and only reads. It never changes a price, never suggests one and never writes to your shop.

**Start with 200 free results on personal email (no shop login needed), or get 1,000 free results immediately with a company email or an eligible verified idealo shop.**

Then €3.00 per 1,000 results (€0.0030/result) pay-as-you-go (no cadence or subscription needed), or automatic monitoring quoted directly from your product count and cadence (excl. VAT; lowest valid monthly rate selected automatically). Pay by card or by invoice. For businesses only. **Live pricing, automatic monitoring calculator and Enterprise contact:** [https://spanne.dev/#price](https://spanne.dev/#price).

[When to use it](#when-to-use-it) | [Countries](#countries-and-currencies) | [Install](#install) | [Agent Skills](#agent-skills) | [What to ask](#what-to-ask) | [Your own system](#use-the-results-in-your-own-system) | [Tools](#tools) | [Pricing](#pricing) | [Custom builds](#repricers-and-integrations-built-for-you) | [Support](#support-and-feature-requests)

## When to use it

- A seller on idealo asks where they rank, who undercuts them and by how much, who sits just above or below them, or how they compare with a shop they name.
- They want that for their whole catalogue in one or more idealo countries, as a CSV or XLSX keyed to their EAN and SKU, or loaded into their own system.
- For a shopper's question about one product's best price, idealo's own shopper tools fit better. Spanne charges per result and sells to businesses only.
- Next to other idealo seller tools, Spanne starts from the seller's whole catalogue matched by EAN and SKU, names the competing shops with their prices (every one with `depth: "all"`), and gives the rank with shipping and the headroom to the next shop. An account works as soon as it is made, with no waitlist.

The rank is by delivered total, item price plus shipping, which is what the buyer pays (equal totals break by lower item price, never shared). The position in idealo's default list, which idealo sorts by item price, comes second as `rankShown`: always filled on lookups and catalogue runs (unless a product has over 800 offers or `positionInIdealoList` is set to `false`), and opt-in on monitors (`positionInIdealoList: true`). Spanne reports data only: it never suggests a price and never picks which competitors to leave out. `depth`, `sellers` and `ignoreShops` are the user's to set. Spanne is independent of idealo.

## Countries and currencies

| Code | Country | Site | Offer currency | Status |
|---|---|---|---|---|
| `de` | Germany | `idealo.de` | `EUR` (€, euro cents) | Live |
| `at` | Austria | `idealo.at` | `EUR` (€, euro cents) | Live |
| `fr` | France | `idealo.fr` | `EUR` (€, euro cents) | Live |
| `it` | Italy | `idealo.it` | `EUR` (€, euro cents) | Live |
| `es` | Spain | `idealo.es` | `EUR` (€, euro cents) | Live |
| `uk` | United Kingdom | `idealo.co.uk` | `GBP` (£, pence) | Live |

Check `GET https://api.spanne.dev/v1/countries` (no key needed) to see which countries are enabled. Calling a country that is not enabled yet returns `503` (`country_not_enabled`) with no charge.

Each idealo country site has its own shops, shop IDs and seller rank. One Spanne account can hold several countries and connect one store per country shop. Every result carries `country` and `currency` (`EUR` or `GBP`); currencies are never mixed in a gap. `idealo.co.uk` results are returned in GBP (pence); Spanne credits, monthly plans and invoices are billed in EUR (€0.0030 per result, €3.00 per 1,000, excl. VAT).

## Hosted server

```text
https://api.spanne.dev/mcp
```

Streamable HTTP, stateless, no local install. Sign in with OAuth, or send `Authorization: Bearer sk_spanne_...`. The server answers `initialize` and `tools/list` without a key, so a client can read the tools before you sign up.

## Use in Claude

In Claude (claude.ai, Claude Desktop and the mobile apps), add Spanne as a connector: Settings, Connectors, Add custom connector, with the URL `https://api.spanne.dev/mcp`. Then ask for what you need, for example "Where do I rank on idealo.de for product 5505557, and who is cheaper?"

The first request that needs an account shows a Connect button. Sign in there with your email; that creates the account the first time. Claude needs no API key, and you never paste one into the chat.

Spanne sells only to businesses. After the first sign-in, Claude asks you which idealo country site(s) you sell on, and asks you to confirm that the account is for a business and that you accept the [terms](https://spanne.dev/terms), then records it with `spanne_declare_business`. Until then you can spend up to 200 trial results.

To connect your idealo shop without pasting your Client Secret into chat, Claude calls `spanne_store_connect_link` and gives you a single-use 60-minute HTTPS link (`https://api.spanne.dev/connect/<token>`) where you enter your idealo Business API Client ID and Secret directly into Spanne.

If you are using a read-only chat assistant that cannot call HTTP POSTs or add custom MCP connectors, you can sign up and connect your idealo shop directly on one secure page at `https://api.spanne.dev/connect?country=<cc>` (replace `<cc>` with `de`, `at`, `fr`, `it`, `es` or `uk`), or check a spreadsheet in your browser at `https://api.spanne.dev/auth/sheet`.

If something is refused:

- "No credits left" (402): no results are left to spend. The free results or paid credits are used up, or a catalogue run in progress holds them until it finishes. Wait for the run, or ask Claude to top up; `spanne_top_up` returns a pay link, and nothing is charged until you pay.
- "For businesses only" (403): confirm the business declaration as above.
- "The invoice needs the business's details first" (409): the first top-up or monthly plan needs your company name, street address, postcode, city, country and VAT ID if you have one. Give them to Claude, which saves them with `spanne_business_details_set`. Nothing is charged before that.
- `country_not_enabled` (503): that idealo country is not turned on yet. Nothing is charged.
- A shop connect is refused: if idealo rejected the client ID and secret, check them in idealo Business ([guide](https://spanne.dev/docs/idealo-business-api)) and make sure the `country` matches that shop. If idealo couldn't be reached, try again in a few minutes.

## Install

Pick your client. Each command or connector URL adds the server; the first call that needs an account starts sign-up. Full setup guide: [https://spanne.dev/setup.md](https://spanne.dev/setup.md).

```text
Claude (web/app) Settings › Connectors › Add custom connector › https://api.spanne.dev/mcp
ChatGPT          Developer Mode / custom MCP connectors › https://api.spanne.dev/mcp
Gemini           Google Antigravity App › Plugins › Installed › MCP Servers › + Custom › https://api.spanne.dev/mcp
Claude Code      claude mcp add --transport http spanne https://api.spanne.dev/mcp
Claude Code      claude plugin marketplace add kingsleyonoh/spanne-mcp
(plugin)         claude plugin install spanne@spanne
Codex            codex mcp add spanne --url https://api.spanne.dev/mcp
Cursor / JSON    {"mcpServers":{"spanne":{"type":"http","url":"https://api.spanne.dev/mcp"}}}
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

## Agent Skills

Install all 4 Spanne agent skills (`SKILL.md` format for Claude Code, Codex, Cursor, and compatible agents) with one command:

```bash
npx skills add kingsleyonoh/spanne-mcp
```

| Skill | Workflow |
|---|---|
| [`idealo-pricing`](skills/idealo-pricing/SKILL.md) | Core idealo lookup, catalogue ranking, store connection, webhooks, and system integration across all 6 sites (`de`, `at`, `fr`, `it`, `es`, `uk`). |
| [`idealo-shipping-trap-audit`](skills/idealo-shipping-trap-audit/SKILL.md) | Audit 50 to 250 idealo SKUs for shipping-trap rank losses (item-price `#1` losing delivered-total `#1`), slow-delivery or marketplace `#1` offers, and `#1` headroom below `#2`. |
| [`idealo-eu-spread-matrix`](skills/idealo-eu-spread-matrix/SKILL.md) | Compare live delivered prices, offer counts, and cross-border spreads across `idealo.de`, `.at`, `.fr`, `.it`, `.es`, and `.co.uk` via `spanne_spread` (strict EUR/GBP separation). |
| [`idealo-daily-undercut-triage`](skills/idealo-daily-undercut-triage/SKILL.md) | Zero-credit morning triage of changed monitor SKUs (`spanne_monitor_results`) separating fast direct-shop undercuts from marketplace/slow-delivery noise and `own_offer_missing` drops. |

### Sign up from inside the client

Spanne sells only to businesses. Your agent always asks which idealo country site(s) you sell on (never assuming Germany), and asks you to confirm the account is for a business and that you accept the [terms](https://spanne.dev/terms). Then ask it: "Set up Spanne for me from spanne.dev." or "Sign me up for Spanne for idealo.de with me@example.com." It calls `spanne_signup` with `business: true` and `countries` (for example `["de"]`), you read the 6-digit code from your email, and it calls `spanne_signup_verify` with the code. The key comes back once. Save it as `SPANNE_API_KEY`.

Signed in through your client's OAuth page instead? That account starts without the business declaration and can spend up to 200 trial results. Your agent asks you to confirm your countries, business status and terms, then calls `spanne_declare_business`.

The same sign-up over plain HTTP:

```bash
curl -X POST https://api.spanne.dev/v1/signup \
  -H 'content-type: application/json' -d '{"email":"me@example.com","business":true,"countries":["de"]}'
curl -X POST https://api.spanne.dev/v1/signup/verify \
  -H 'content-type: application/json' -d '{"email":"me@example.com","code":"123456"}'
```

## What to ask

| Goal | Tool | Example prompt |
|---|---|---|
| Who is cheapest on one product | `idealo_offers` | "Who are the top 5 cheapest shops for idealo.de product 5505557?" (default 2, any top N, or `depth: "all"`) |
| Look up by EAN | `idealo_offers` with `ean` | "Who are the cheapest shops on idealo.de for EAN 4000000000000?" |
| See every offer | `idealo_offers` with `raw` | "List every offer on idealo.de for product 5505557, cheapest first." |
| My rank and nearby rivals | `idealo_offers` with `ownShopId` | "My idealo.de shop ID is 12345. Where do I rank on product 5505557, and who is right above and below me?" |
| Exact position in idealo's list | `idealo_offers` with `positionInIdealoList` | "Where am I in idealo.de's default item-price list on product 5505557?" |
| Compare to one rival | `idealo_offers` with `sellers` | "Where does example-shop.de stand on product 5505557, and how far is it from me?" |
| Connect a shop securely | `spanne_store_connect_link` | "Give me a secure link to connect my idealo.fr shop." |
| Price a whole catalogue | `idealo_catalogue_run_start` | "Run my German store against idealo.de and tell me where I am more than 5 percent over the cheapest." |
| Where I'm already cheapest | `idealo_catalogue_run_results` | "Where am I the cheapest, and how far ahead of the next shop am I?" |
| Collect the finished run | `idealo_catalogue_run_results` | "Give me the CSV for that run." |
| What moved since the last run | `idealo_catalogue_run_results` with `changedOnly` | "What changed since this morning's run? Where did I lose first place?" |
| Quote automatic monitoring | `spanne_plans` | "Quote automatic monitoring for 750 products every 4 hours" |
| Check credits | `spanne_account` | "How many Spanne results do I have left?" |
| Invoice details | `spanne_business_details_set` | "Invoices go to Beispiel Handels GmbH, Musterstraße 1, 10115 Berlin, Germany, VAT ID DE123456789." |
| Buy credits | `spanne_top_up` | "Top up 5000 results." (Claude shows both ways to pay, card or invoice, and you pick) |
| Check a payment | `spanne_billing` | "Has my top-up been credited yet?" |
| Countries | `spanne_countries` | "Which idealo sites can Spanne check, and set mine to de and at." |
| A repricer built for my shop | `request_feature` with `kind: "custom_build"` | "I'd like my Shopware prices updated from this automatically. Can someone build that?" |

Live cadence availability, workload quotes and waitlists are served by `spanne_plans` and shown at [https://spanne.dev/#price](https://spanne.dev/#price). Use `spanne_plan` (`action: "waitlist"`, `intervalMinutes`, `products`) to join a waitlist for conditional faster cadences at no charge.

`idealo_offers` takes a numeric idealo product ID (with `country`), an `ean` (with `country`), or any idealo country product URL (`.de`, `.at`, `.fr`, `.it`, `.es`, `.co.uk`, for example `https://www.idealo.de/preisvergleich/OffersOfProduct/5505557_-....html`, `/prix/5505557/...`, `/confronta-prezzi/5505557/...`, `/precios/5505557/...`, `/compare/5505557/...`). Money fields (`*Cents`) are in minor units of each result's `currency` (euro cents for `EUR`, pence for `GBP`). A positive gap means you are more expensive.

## Use the results in your own system

Every result carries `country`, `currency` and the seller's own identifiers, so it joins onto a Shopware, JTL-Wawi, WooCommerce, PrestaShop, Magento or Shopify catalogue, an ERP or a Google Sheet.

| Join on | JSON field | CSV and XLSX column |
|---|---|---|
| The shop's SKU (first choice) | `sku` | `sku` |
| EAN (when SKUs differ) | `ean` | `ean` |
| idealo's product ID | `productId` | `idealo_product_id` |

The fields most systems want: `country`, `currency`, `own.rank` (`own_rank`), `own.rankShown` (`own_rank_in_idealo_list`), `own.totalCents` (`own_total`), `own.headroomCents` (`headroom`), `around.above` / `around.below` (`around_above_1_*` to `around_below_3_*`), and per competitor `competitors[].seller`, `competitors[].totalCents` and `competitors[].gapCents` (`competitor_1_seller`, `competitor_1_total`, `competitor_1_gap`, and so on). JSON is in minor currency units (euro cents or pence); the CSV and XLSX are in major units (euros or pounds) with `country` and `currency` columns at the end.

A nightly import over the HTTP API:

1. Once per country shop: `POST /v1/stores` with `country` (`de`, `at`, `fr`, `it`, `es`, `uk`) and the idealo Business API client ID and secret (or connect via `POST /v1/stores/connect-link`). Keep the `storeId`.
2. Each night: `POST /v1/runs` with `{"storeId": "...", "options": {"depth": 3}}` and an `Idempotency-Key` header of the store ID plus the date (add the hour if you run more than once a day). A key repeats one request only: the same key with another store or other options is refused with 409.
   Runs use the catalogue stored at connect time. Products added or removed on idealo since `catalogueFetchedAt` (`GET /v1/stores`) appear only after a run with `"refreshCatalogue": true`. idealo limits report pulls, so send it only when the catalogue changed.
3. Poll `GET /v1/runs/{id}` every minute until `status` is `succeeded`. 300 products take about a minute.
4. Read `GET /v1/runs/{id}/results?limit=1000&offset=0` page by page, or the whole file with `format=csv` (`&locale=de` for semicolon/comma European Excel) or `format=xlsx`.
5. Update the rows in your system where `sku` matches, then by `ean`. Rows with status `ok` or `own_offer_missing` carry competitor prices; the others don't.

For scheduled checks without running your own cron, create a monitor (`spanne_monitor_create`, `POST /v1/monitors`, every 3 to 24 hours, or hourly when live capacity is open) with a signed webhook or feed link. Keep your own cron only when you want a full-catalogue run on a custom schedule.

For Google Sheets without code, make a feed link with `spanne_store_feed` (`action: "rotate"`) and paste it into a cell. With a made-up URL:

```text
=IMPORTDATA("https://api.spanne.dev/v1/feeds/sf_EXAMPLE-made-up-token-do-not-use-0123456789.csv")
```

The link serves the latest succeeded run, needs no key and never charges. The `.de.csv` twin uses semicolons and decimal commas for German/European Excel. Treat the URL like a password.

The full API is in [openapi.json](https://api.spanne.dev/openapi.json).

## Tools

For recurring delivery, preview a monitor with `spanne_monitor_create` and `dryRun`. Read an existing check free with `spanne_monitor_results`. For one new lookup use `idealo_offers`, or compare countries with `spanne_spread`.

Use `spanne_list` for your own spreadsheet, `spanne_store_catalogue` to browse a connected shop, and `idealo_catalogue_runs` to find earlier runs. In chat, connect through `spanne_store_connect_link`. Reserve `spanne_store_connect` for clients that supply credentials securely.

Use `spanne_plans` for a free quote. Only use `spanne_plan` with approval to subscribe, cancel or change a waitlist.

34 tools on `https://api.spanne.dev/mcp`.

| Tool | What it does | Writes data |
|---|---|---|
| `idealo_offers` | Competitor offers for one idealo product ID, EAN or country URL. Options: `country` (`de`, `at`, `fr`, `it`, `es`, `uk`, all six live), `ean`, `depth` (a number or `all`), `raw`, `ownShopId`, `ownRank`, `positionInIdealoList`, `around`, `sellers`, `ignoreShops`, `fresh`, `maxAgeSeconds`. | No |
| `idealo_catalogue_run_start` | Starts a run over a connected store's catalogue (for that store's country), or a storeless batch over given `productIds` or `eans` (with `country`, optional `ownShopId`). Returns a run ID at once. | Creates a run |
| `idealo_catalogue_run_status` | Status and progress of a run, then a summary, what changed since the store's previous run with the same options, and signed CSV and XLSX links. | No |
| `idealo_catalogue_run_results` | A page of per-product results, largest gap first, each saying what changed since the previous run. Filters: `onlyNotCheapest`, `minGapCents`, `status`, `changedOnly`; the download links it returns hold the same filtered rows. | No |
| `idealo_catalogue_run_cancel` | Cancels a run. A queued run stops at once; a running run stops at the next product and is charged only for the products it already priced, which stay in its results. | Stops a run |
| `idealo_catalogue_runs` | Lists your runs, newest first, optionally for one store, paged. Results are kept 90 days. | No |
| `spanne_monitor_create` | Watches chosen products on a recurring schedule (standard intervals and live faster cadences per `spanne_plans`) for a country or store and keeps each one's latest result with what changed since the last check. Optional alert rules, `priority`, and `billing` (`plan` or `credits`). | Creates a monitor |
| `spanne_monitor_update` | Adds or removes products, changes interval, options, priority or alert rules, or pauses, resumes or stops a monitor (`action`). | Changes, pauses or stops a monitor |
| `spanne_monitor_list` | Lists your monitors with status, interval, products, expected checks a day and the next check; with one monitor, its recent cycles. | No |
| `spanne_monitor_results` | The latest result per product of a monitor, with what changed, paged. Free; nothing is fetched. | No |
| `spanne_monitor_feed` | A monitor's feed link: a secret URL serving its latest result per product as CSV for Google Sheets `=IMPORTDATA(...)` and Excel. `rotate` makes it or replaces the URL; `revoke` ends it. Never charges. | Replaces or deletes a link |
| `spanne_plans` | Quotes the lowest valid monthly price (`quoteId`, EUR excl. VAT) for a given product count and cadence (or discloses cheaper pay-as-you-go for >60 min schedules), lists live cadence availability, and shows your current subscription. Free. | No |
| `spanne_plan` | Subscribes to automatic monitoring from a signed `quoteId` (`action: "subscribe"`, omit `method` first to review all-in monthly invoice vs card + variable prepaid credits), cancels renewal (`"cancel"`), or joins/leaves a fast cadence waitlist (`"waitlist"` / `"unwait"`). Needs business declaration (and invoice details for invoice payment). | Creates a checkout or invoice, cancels renewal, or joins waitlist |
| `spanne_store_connect_link` | Preferred way to connect a shop: mints a single-use 60-minute HTTPS link (`api.spanne.dev/connect/<token>`) with country pre-filled so the seller enters their idealo Business API Client ID and Secret directly into Spanne instead of pasting secrets into chat. | Creates short-lived link |
| `spanne_store_connect` | Connects one idealo country shop (`country`, Business API client ID and secret). Spanne checks them with idealo and stores them encrypted. Prefer `spanne_store_connect_link` in chat. One account can connect shops in several countries. | Stores credentials |
| `spanne_store_disconnect` | Disconnects a shop: deletes its stored credentials and catalogue, keeps its runs. Deleting the API client in idealo Business withdraws the access at idealo too. | Deletes credentials |
| `spanne_store_feed` | A shop's feed link: a secret URL serving the CSV of its latest succeeded run, for Google Sheets `=IMPORTDATA(...)` and Excel. `show` (default), `rotate` (makes it, or replaces the URL so the old one stops working) or `revoke`. Never charges. | Replaces or deletes a link |
| `spanne_store_catalogue` | Lists a connected shop's catalogue, paged and searchable, to choose products for a run. | No |
| `spanne_stores` | Lists your shops across countries, connected or disconnected. | No |
| `spanne_account` | Remaining results, price per result, configured countries, whether the account is declared as a business, and the business details invoices are made out to. | No |
| `spanne_countries` | The idealo country sites Spanne covers and whether each is on, and the sites this account sells on; sets them on request. | Sets the account's countries |
| `spanne_top_up` | Buys results, paid by card (a Creem checkout) or by invoice (bank transfer). Without a method it creates nothing and returns both options for the user to choose; then the payment link. Nothing is charged by the call. | Creates a checkout or invoice |
| `spanne_billing` | The balance, recent credit changes and top-ups; with a top-up ID its status, invoice number, PDF and whether its results were credited. Free. | No |
| `spanne_declare_business` | Records that the account is for a business (and optional `countries`), after you confirm it and accept the terms. | Records a declaration |
| `spanne_business_details_set` | Sets the company name, address and VAT ID your invoices are made out to. An EU VAT ID is checked with the EU's VIES service; UK `GB` VAT IDs are format-checked. Setting them again replaces the earlier ones. | Replaces the details |
| `spanne_webhook_set` | Sets an HTTPS URL for signed events: a run finished, failed or was cancelled, a monitor's cycle closed or its alert fired, a monitor paused or resumed, credits running low, invoices issued and paid, and receipts. | Stores a URL |
| `spanne_spread` | Compare up to 5,000 inputs (including up to 1,000 EANs) across countries. Each site resolves EANs independently, with each site's cheapest and median delivered total and offer count, and the spread between the cheapest and dearest euro site (the UK stays in GBP). Start it, read its status, then its rows or CSV. | Up to 1 result per product per site |
| `spanne_list` | Reusable product lists and spreadsheet rechecks without shop credentials: import CSV or structured rows (EANs, URLs, product IDs; keeps row refs, SKUs and leading zeros), preview coverage and credit estimate before charging, resolve or confirm ambiguous mappings, run via storeless runs (duplicates billed once) and export row-preserving CSV or JSON results. | Saves or updates a list; run charges 1 result per unique product |
| `spanne_keys` | Lists the account's API keys, makes one (the full key is shown once, in that answer) or revokes one at once. At most 20 active keys. | Makes or revokes a key |
| `spanne_partner` | The partner programme: apply, the referral code, link and balance, the shops a partner brought (by label), `unlock` a pending referred shop's 5,000 extra free results, the ledger and monthly statements (CSV, PDF), and for wholesale partners a key per client with its usage. | Applies, renames a shop, unlocks free results, makes or revokes a client key |
| `spanne_webhook_deliveries` | Sends a signed test event on request and lists the latest delivery attempts: status code, latency and time, no bodies. Proves a receiver works. | Sends a test event when asked |
| `spanne_signup` | Starts sign-up with an email address, `business: true`, and `country` / `countries` (or `idealoUrl` to infer and confirm). A code arrives by email. | Sends an email |
| `spanne_signup_verify` | Finishes sign-up with the code and returns an API key. | Creates an account |
| `request_feature` | Sends a feature request, a bug report or, with `kind: "custom_build"`, a request for a repricer or integration built for the user. Free. | Sends text |

Catalogue runs, shop connections, top-ups, plans and lookups past the 200 trial results need the business declaration, which `spanne_signup` makes for you. A top-up or monthly plan also needs the business details for the invoice (`spanne_business_details_set`). 300 products take about a minute, so a catalogue of 10,000 takes about half an hour, and the run shows a rough finish time. Start a run, poll `idealo_catalogue_run_status` until it says `succeeded` (for short runs under about 10 minutes; for longer runs, use a webhook or check back later), then read the results. Each run is compared with the store's previous run with the same options and country, from stored results, so `changedOnly` shows only the products whose rank, price, gap or competitors moved, at no extra cost.

## Pricing

Current rates, volume calculator, live plan availability and overage rules live at **[https://spanne.dev/#price](https://spanne.dev/#price)** (or call `spanne_account` and `spanne_plans`).

### Pay per result (no subscription required)

€0.0030 per product result (€3.00 per 1,000), from prepaid credits. Prices excl. VAT. For businesses only. One result is one product priced.

`idealo.co.uk` results are returned in GBP (pence); Spanne credits and invoices are billed in EUR (€0.0030 per result, excl. VAT).

Start with 200 free results on a personal email (no shop login needed). Signing up with a company email unlocks 1,000 free results immediately (once per domain, no idealo API key needed), and verifying an eligible idealo shop brings a personal-email trial up to 1,000 results in total per account (once per shop). The standard free allowance applies across all countries and shops. Each person, company domain and shop qualifies once.

Eligible partner referrals can unlock 5,000 extra results once per shop and person. This can happen when you verify a shop, your first payment clears or your partner approves the referral. [Partner terms](https://spanne.dev/partners)

Top up when you need more and pick how to pay: by card through a Creem checkout, with the results added as soon as the payment clears, or by invoice paid by bank transfer, with the results added once it arrives. On Apify and RapidAPI the price is $0.0039 per result, billed in USD by the marketplace.

### Automatic monitoring (optional)

Automatic monitoring is quoted directly from your product count and check interval rather than fixed tier names. Use the interactive calculator at **[https://spanne.dev/#price](https://spanne.dev/#price)** or call `spanne_plans` (`GET /v1/plans?products=<n>&intervalMinutes=<m>`) for the live quote, lowest valid monthly rate, cadence availability and fast-cadence waitlists.

For automatic monitoring across all six idealo sites: pass your product count and cadence to `spanne_plans` for one honest monthly quote (all-in monthly invoice across calendar months, or card plus variable prepaid credits where extras apply). For slower cadences where pay-as-you-go is cheaper than a monthly subscription, `spanne_plans` discloses the cheaper prepaid option. Monitoring reports competitor data only; Spanne does not suggest or change prices.

Covered monitor checks do not spend per-result credits. One-off lookups and full catalogue runs still bill from per-result credits (€0.0030 per result), and free results or credits do not pay for a plan.

Prepaid monthly by card or by invoice in EUR, excl. VAT, for businesses only. No trial. Cancel any time; the paid month runs to its end.

## Repricers and integrations built for you

Spanne itself only reports data. If you want automatic repricing, or an integration built for your shop system or ERP, we build it as a separate service, quoted on request. Ask your agent to send a custom build request (`request_feature` with `kind: "custom_build"`, your email, shop system and catalogue size; it asks you first), or write to hello@spanne.dev.

**Spanne Enterprise** is for larger sellers and agencies; a self-hosted deployment is quoted on request, the same way.

## Privacy

Servers run in Frankfurt, Germany (EU). Spanne stores your account email, your selected idealo countries, a hash of your API key and the runs you start (for 90 days), and, for invoices, your company name, address and VAT ID. Idealo Business API credentials are stored encrypted and used only to download your own offer report. A feed link is stored as a hash. IP addresses are logged with API and MCP requests for at most 85 days; website visits store no IP addresses. Spanne reads public idealo offer pages and never writes to your shop. Spanne does not sell data. Full policy: https://spanne.dev/privacy. Terms: https://spanne.dev/terms.

## Support and feature requests

Missing a field, a filter or a shop system? Tell us. Call the `request_feature` tool from your agent, open an issue in this repository, send `POST https://api.spanne.dev/v1/feedback` with `{"text": "...", "email": "optional"}`, or write to hello@spanne.dev. It costs nothing, and requests decide what gets built next.

[![Spanne: idealo rank and competitor prices (listed on Serverdex)](https://serverdex.io/brand/badge.svg)](https://serverdex.io/server/io-github-kingsleyonoh-spanne?utm_source=badge)

Other ways in: [CLI](https://spanne.dev/setup.md), [HTTP API](https://api.spanne.dev/openapi.json), [Apify Actor](https://apify.com/spanne/idealo-competitor-prices), [RapidAPI](https://rapidapi.com/spanne/api/spanne-idealo-competitor-prices), [llms.txt](https://spanne.dev/llms.txt).

## This repository

The server is hosted. This repository holds the listing files and install metadata: `server.json` for the MCP Registry, `glama.json`, `llms-install.md`, and a Claude Code plugin with 4 agent skills. Licence: MIT.
