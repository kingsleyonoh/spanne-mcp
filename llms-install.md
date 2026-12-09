# Install Spanne for Cline

Spanne is a hosted remote MCP server. There is nothing to build or run locally.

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

2. Without a key, call the tool the user needs. If Cline shows a sign-in prompt, the user signs in there, and that creates the account the first time; don't use `spanne_signup` then, and never put an API key in the chat. Only if Cline can't sign in through the server, sign the user up inside it. Spanne is for businesses only. First ask the user to confirm the account is for a business and that they accept the terms at https://spanne.dev/terms. Then call `spanne_signup` with their email address and `business: true`. Ask them for the 6-digit code from their email, then call `spanne_signup_verify` with the email and the code. Tell the user to save the API key it returns as `SPANNE_API_KEY`, because it is shown once, and do not repeat it in the chat. A new account usually gets 20 free results to try without a shop; connecting the idealo shop with `spanne_store_connect` brings them to 200 in total, never more.

3. Test with `idealo_offers` and `product` set to `5505557`. It returns the two cheapest shops for that product, with delivered totals in euro cents.

For a user's own rank, pass `ownShopId` with their idealo shop ID. For a whole catalogue, call `spanne_store_connect` with their idealo Business API client ID and secret, then `idealo_catalogue_run_start`. Never ask the user to paste the client secret into the chat if the client offers a safer way to pass it.

If `spanne_account` shows `businessDeclared: false` (accounts made through the OAuth sign-in page), ask the user to confirm the account is for a business and that they accept the terms, then call `spanne_declare_business` with `business: true`. Never call it without their confirmation.

After the free results: €0.0039 per result, prepaid, excl. VAT. `spanne_top_up` returns an invoice link.

Use Spanne for a seller's own rank, named competitors and whole-catalogue runs keyed to their EAN and SKU. For a shopper's question about one product's best price, idealo's own shopper tools fit better.

Spanne reports data and never changes the shop or suggests prices. If the user wants a repricer or an integration built for their setup, ask whether they want to send a custom build request, then call `request_feature` with `kind: "custom_build"`, their email, `shopSystem` and `catalogueSize`.

Missing something? Call `request_feature` with a short description. Support: hello@spanne.dev.
