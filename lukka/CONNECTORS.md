# Connectors

Plugin files use `~~category` as a placeholder for connected tools.

| Category | Placeholder | Server | Auth | Domain |
|----------|-------------|--------|------|--------|
| Pricing | `~~pricing` | Lukka-Pricing | OAuth 2.0 (Auth0) | Prices, candles, VWAP, market cap, order book, derivative trades, reference rates |
| Reference Data | `~~refdata` | Lukka-RefData | OAuth 2.0 (Auth0) | Assets, entities, mappings, classifications, sectors, pairs, VASPs |
| AML / Compliance | `~~aml` | Lukka-AML | OAuth 2.0 (Auth0) | AML risk reports (scoring / standard / enhanced), 107+ blockchains |
| On-Chain | `~~onchain` | Lukka-UDA | OAuth 2.0 (Auth0) | Balances, transactions, assets, blocks |
| Analytics | `~~analytics` | Lukka-Analytics | OAuth 2.0 (Auth0) | Implied rates, volatility surface, OTC FX |
| News Intelligence | `~~news` | Lukka-News | OAuth 2.0 (Auth0) | Digital asset news search, daily summaries, sentiment, categories |
| Prediction Markets | `~~predmar` | Lukka-Predmar | OAuth 2.0 (Auth0) | Market search, details, similarity, PMCS classification (Polymarket, Kalshi, Gemini) |

## Connection Requirements

All servers are HTTP-based MCP endpoints. Configure in `.mcp.json` - each entry is just `{ "type": "http", "url": "..." }`. All seven Lukka servers are OAuth-gated and need no oauth block: Claude Code discovers the authorization server automatically via RFC 9728 protected-resource metadata and registers a dynamic client (CIMD) with PKCE. No static client ID or secret is stored in the plugin. Authenticate once per server via `/mcp` (includes `Lukka-Predmar`).

## Resolution and matching approach

- **Asset/pair/market resolution**: use `Lukka-RefData.list_assets`, `get_asset_mappings`, `get_pair_mappings` with direct filters.
- **Derivative instrument matching**: use `Lukka-Pricing.get_derivative_source_details` + client-side string match.

## Servers: 7 (all OAuth via Auth0)

## Response format: Lukka compact notation

Hosted Lukka MCP servers return responses in a compact object notation - unquoted keys, bare-string values (addresses, ISO timestamps, enum values), `_` for null. This is **not** RFC 8259 JSON.

Example:
`{report_info_section:{address:00000000000000000000000000000000000dead,report_time:2026-05-06T02:14:37.511Z,risk_level:LOW}}`

Any downstream parser must either:
- Parse leniently: quote bare keys and string values, map `_` to null.
- Or extract the needed fields with pattern matching.
- NOT use `json.loads()` directly - it rejects unquoted keys.

Tables inside responses use a column-oriented shape: `{cols: [name, type, id], rows: [[...], [...]]}`. Zip each row with `cols` to get a list of records.
