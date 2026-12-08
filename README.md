# Spanne MCP: idealo.de competitor prices

Ask your AI agent who undercuts you on idealo.de, where you rank and how far you are from the cheapest offer, for each of your own products.

**200 free results when you connect your idealo shop, 20 of them to try without one. Never more than 200 free per account.**

[Hosted server](#hosted-server) | [Install](#install) | [What to ask](#what-to-ask) | [Tools](#tools) | [Pricing](#pricing) | [Privacy](#privacy) | [Support](#support-and-feature-requests)

Spanne reads the public idealo.de offer list for a product and returns the cheapest competing shops, your rank among all offers by delivered total (price plus shipping) and the gap to each competitor. Your position in idealo's own list, which idealo sorts by item price, comes second. For a whole catalogue, connect your idealo Business API access once and Spanne prices every product, keyed to your own EAN and SKU, as JSON, CSV or XLSX.

Spanne never changes anything in your shop. It is for businesses only, and it is independent of idealo.

## Hosted server

```text
https://api.spanne.dev/mcp
```

Streamable HTTP, stateless, no local install. Sign in with OAuth, or send `Authorization: Bearer sk_spanne_...`. The server answers `initialize` and `tools/list` without a key, so a client can read the tools before you sign up.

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
| Collect the finished run | `idealo_catalogue_run_results` | "Give me the CSV for that run." |
| Check credits | `spanne_account` | "How many Spanne results do I have left?" |
| Buy credits | `spanne_top_up` | "Top up 5000 results." |

`idealo_offers` takes an idealo product ID or the product's idealo URL. The ID is the number in an offers page address such as `https://www.idealo.de/preisvergleich/OffersOfProduct/5505557_-....html`. Money is in euro cents. A positive gap means you are more expensive.

## Tools

| Tool | What it does | Writes data |
|---|---|---|
| `idealo_offers` | Competitor offers for one idealo product ID or URL. Options: `depth` (a number or `all`), `raw`, `ownShopId`, `ownRank`, `sellers`, `ignoreShops`. | No |
| `idealo_catalogue_run_start` | Starts a run over a connected store's catalogue, or over given `productIds`. Returns a run ID at once. | Creates a run |
| `idealo_catalogue_run_status` | Status and progress of a run, then a summary and signed CSV and XLSX links. | No |
| `idealo_catalogue_run_results` | A page of per-product results, largest gap first. Filters: `onlyNotCheapest`, `minGapCents`. | No |
| `spanne_store_connect` | Connects your idealo shop with your Business API client ID and secret. Spanne checks them with idealo and stores them encrypted. | Stores credentials |
| `spanne_stores` | Lists connected shops. | No |
| `spanne_account` | Remaining results, price per result and whether the account is declared as a business. | No |
| `spanne_top_up` | Creates an invoice for more results and returns its payment link. Nothing is charged by the call. | Creates an invoice |
| `spanne_declare_business` | Records that the account is for a business, after you confirm it and accept the terms. | Records a declaration |
| `spanne_webhook_set` | Sets an HTTPS URL for signed billing events. | Stores a URL |
| `spanne_signup` | Starts sign-up with an email address and `business: true`. A code arrives by email. | Sends an email |
| `spanne_signup_verify` | Finishes sign-up with the code and returns an API key. | Creates an account |
| `request_feature` | Sends a feature request or bug report to the people who build Spanne. Free. | Sends text |

Catalogue runs, shop connections, top-ups and lookups past the 20 trial results need the business declaration, which `spanne_signup` makes for you. Runs take from seconds to minutes. Start a run, poll `idealo_catalogue_run_status` until it says `succeeded`, then read the results.

## Pricing

€0.0039 per product result (€3.90 per 1,000), from prepaid credits. Prices excl. VAT. For businesses only. One result is one product priced.

200 free results when you connect your idealo shop, 20 of them to try without one. Never more than 200 free per account. A new account starts with 20, and the first connection of its idealo shop brings it to 200 in total. Each idealo shop and each person gets them once.

There is no subscription. Top up when you need more, and pay the invoice. On Apify and RapidAPI the price is $0.0039 per result, billed by the marketplace.

Spanne Enterprise: run Spanne on your own servers under a self-hosted licence. Price on request: hello@spanne.dev.

## Privacy

Spanne stores your account email, a hash of your API key and the runs you start. Idealo Business API credentials are stored encrypted and used only to download your own offer report. Spanne reads prices only and never writes to your shop. Spanne does not sell data. Full policy: https://spanne.dev/privacy. Terms: https://spanne.dev/terms.

## Support and feature requests

Missing a field, a filter or a shop system? Tell us. Call the `request_feature` tool from your agent, open an issue in this repository, send `POST https://api.spanne.dev/v1/feedback` with `{"text": "...", "email": "optional"}`, or write to hello@spanne.dev. It costs nothing, and requests decide what gets built next.

Other ways in: [CLI](https://spanne.dev/setup.md), [HTTP API](https://api.spanne.dev/openapi.json), [Apify Actor](https://apify.com/spanne/idealo-competitor-prices), [RapidAPI](https://rapidapi.com/spanne/api/spanne-idealo-competitor-prices), [llms.txt](https://spanne.dev/llms.txt).

## This repository

The server is hosted. This repository holds the listing files and install metadata: `server.json` for the MCP Registry, `glama.json`, `llms-install.md`, and a Claude Code plugin with a skill. Licence: MIT.
