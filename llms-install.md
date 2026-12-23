# Install Spanne for Cline

Spanne is a hosted remote MCP server for idealo sellers across Europe (`idealo.de`, `.at`, `.fr`, `.it`, `.es` and `.co.uk` all live). There is nothing to build or run locally.

1. Add the server to your MCP settings:

```json
{
  "mcpServers": {
    "spanne": {
      "type": "streamableHttp",
      "url": "https://api.spanne.dev/mcp"
    }
  }
}
```

If the user already has an API key, add `"headers": {"Authorization": "Bearer sk_spanne_..."}`.

2. Without a key, call the tool the user needs. If Cline shows a sign-in prompt, the user signs in there, and that creates the account the first time; don't use `spanne_signup` then, and never put an API key in the chat. Only if Cline can't sign in through the server, sign the user up inside it. Spanne is for businesses only:
   - First ask the user which idealo country site(s) they sell on (`de` Germany `idealo.de`, `at` Austria `idealo.at`, `fr` France `idealo.fr`, `it` Italy `idealo.it`, `es` Spain `idealo.es`, `uk` United Kingdom `idealo.co.uk`, all six live). Never assume Germany. If they already shared an idealo URL, suggest that country and ask them to confirm.
   - Ask the user to confirm the account is for a business and that they accept the terms at https://spanne.dev/terms.
   - Call `spanne_signup` with their email, `business: true` and `countries` (e.g. `["de"]`). Ask them for the 6-digit code from their email, then call `spanne_signup_verify` with the email and the code. Tell the user to save the API key it returns as `SPANNE_API_KEY`, because it is shown once, and do not repeat it in the chat.
   - A personal email address is fine for business use. Get up to 20 free results without connecting a shop. Verifying an eligible idealo shop raises the trial to 200 results in total per account. Eligible partner referrals can unlock 5,000 extra results once per shop and person. Check the balance before running a batch.

3. Test with `idealo_offers`, `product` set to `5505557` and `country` set to `de` (or another enabled country; `GET https://api.spanne.dev/v1/countries` lists enabled countries without a key). Default `depth` is 2 (the two cheapest shops), and `depth` accepts any whole number from 1 or `"all"` for every shop. Results carry `country`, `currency` (`EUR` or `GBP`) and delivered totals in minor currency units (euro cents for `EUR`, pence for `GBP`). Calling a country that is not enabled yet returns `503` (`country_not_enabled`) with no charge.

For a user's own rank and nearby rivals (`around`), pass `ownShopId` with their idealo shop ID for that country. For reusable CSV/TSV spreadsheets without shop credentials (keeping SKUs and leading zeros), use `spanne_list` (`import`, `preview`, `resolve`, `update`, `estimate`, `run`, `results`, `export_csv`). For a whole catalogue, call `spanne_store_connect_link` with `country` and `label` to give the user a single-use 60-minute HTTPS link (`https://api.spanne.dev/connect/<token>`) so they enter their idealo Business API Client ID and Client Secret directly into Spanne without pasting secrets into chat, then start the run with `idealo_catalogue_run_start`. One account can connect shops in several countries. (For a read-only assistant without MCP, users can also sign up and connect on one secure page at `https://api.spanne.dev/connect?country=<cc>`, or check an Excel/CSV/TSV spreadsheet in the browser at `https://api.spanne.dev/auth/sheet`.)

If `spanne_account` shows `businessDeclared: false` (accounts made through the OAuth sign-in page), ask the user to confirm the account is for a business, confirm their idealo country site(s) and accept the terms, then call `spanne_declare_business` with `business: true` and `countries`. Never call it without their confirmation.

After the free results: €0.0030 per result (€3.00 per 1,000), prepaid, excl. VAT. `idealo.co.uk` results are returned in GBP (pence); Spanne credits, plans and invoices are billed in EUR (€0.0030 per result, excl. VAT). `spanne_top_up` without a method creates nothing and returns both ways to pay, card (a Creem checkout) or invoice (bank transfer), for the user to pick. Optional monthly monitoring plans are also available via `spanne_plans` and `spanne_plan`: Plan S (€39/mo, up to 250 products, up to 8 checks a day), Plan M (€89/mo, up to 750 products, up to 6 checks a day) and Plan Hourly (€79/mo, up to 250 products, every hour / up to 24 checks a day), prepaid monthly by card or by invoice in EUR excl. VAT (waitlist available for Plan 30-min €129/mo and Plan 5-min €249/mo via `spanne_plan` with `action: "waitlist"`).

Use Spanne for a seller's own rank, named competitors and whole-catalogue runs keyed to their EAN and SKU. For a shopper's question about one product's best price, idealo's own shopper tools fit better.

Spanne reports data and never changes the shop or suggests prices. If the user wants a repricer or an integration built for their setup, ask whether they want to send a custom build request, then call `request_feature` with `kind: "custom_build"`, their email, `shopSystem` and `catalogueSize`.

Missing something? Call `request_feature` with a short description. Support: hello@spanne.dev.
