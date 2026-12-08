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

2. Without a key, sign the user up inside the server. Spanne is for businesses only. First ask the user to confirm the account is for a business and that they accept the terms at https://spanne.dev/terms. Then call `spanne_signup` with their email address and `business: true`. Ask them for the 6-digit code from their email, then call `spanne_signup_verify` with the email and the code. Tell the user to save the API key it returns as `SPANNE_API_KEY`, because it is shown once, and do not repeat it in the chat. New accounts get 20 free results to try; connecting the idealo shop with `spanne_store_connect` brings them to 200 in total, never more.

3. Test with `idealo_offers` and `product` set to `5505557`. It returns the two cheapest shops for that product, with delivered totals in euro cents.

For a user's own rank, pass `ownShopId` with their idealo shop ID. For a whole catalogue, call `spanne_store_connect` with their idealo Business API client ID and secret, then `idealo_catalogue_run_start`. Never ask the user to paste the client secret into the chat if the client offers a safer way to pass it.

If `spanne_account` shows `businessDeclared: false` (accounts made through the OAuth sign-in page), ask the user to confirm the account is for a business and that they accept the terms, then call `spanne_declare_business` with `business: true`. Never call it without their confirmation.

After the free results: €0.0039 per result, prepaid, excl. VAT. `spanne_top_up` returns an invoice link.

Missing something? Call `request_feature` with a short description. Support: hello@spanne.dev.
