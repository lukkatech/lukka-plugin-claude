---
description: Activity-focused asset report with trends, volume, and recent events
argument-hint: "<asset name or code, e.g. UNISW or Uniswap>"
---

# /asset-activity

> See [CONNECTORS.md](../CONNECTORS.md) for tool details.

## Usage

/asset-activity $ARGUMENTS

## Flow

1. **Resolve ticker -> assetLid** via the **asset-resolver** skill (same path as `/asset-report`). The input is a **street ticker or name**, not a `lukkaAssetCode`: the bare code can belong to an unrelated asset (e.g. `lukkaAssetCode:"UNI"` is "Universe" on BSC; Uniswap is `UNISW`). Never take the first row of a mapping lookup.
   - Name or known major -> translate via the alias map (e.g. Uniswap -> `UNISW`, Solana -> `SOLN`), then query `lukkaAssetCode` directly.
   - Otherwise raw ticker: `mcp__Lukka-RefData__refdata___get_asset_mappings({ entityAssetCode: "$ARGUMENTS", mappingStatus: "Active", limit: 200 })` [~~refdata] -> distinct `lukkaAssetId` values -> `get_asset_by_id` each, drop `Inactive`/`Contract Migrated`, collapse chain-variants to the group `isPrimaryAsset: true` LID.
   - **One** active asset -> use its LID and `lukkaAssetCode` as `{code}`. **More than one** -> list candidates and ask the user to pick; do not auto-resolve.
2. **Metadata**: `mcp__Lukka-RefData__refdata___get_asset_by_id({ assetLid })` [~~refdata]
3. **Price trend**: `mcp__Lukka-Pricing__pricing___get_candles({ sourceId: 4002, pairCode: "{code}-USD", interval: 86400000, from: 30d_ago, to: now })` [~~pricing] (sourceId 4002 = Coinbase Pro, schema default)
   - 30d change % = `(last_close - first_open) / first_open * 100`
4. **VWAP (7d)**: `mcp__Lukka-Pricing__pricing___get_vwap({ pairCode: "{code}-USD", sourceIds: "{sourceIds of the step 6 exchanges, comma-separated}", interval: 86400000, from: 6d23h_ago, to: now })` [~~pricing]
   - the range must be shorter than 7 days: exactly 7 days is rejected ("Date range should not exceed one week")
   - pass `interval: 86400000` (one point per day). The default is 1 minute, which fills one page with 1440 points and covers only one day
   - resolve the step 6 exchange set (`get_pair_mappings` + `list_pricing_sources`) before this call
5. **Market cap + rank**:
   - `mcp__Lukka-Pricing__pricing___get_market_capitalization({ pairCode: "{code}-USD", limit: 1 })` [~~pricing] -> USD cap. Takes single `pairCode` (BASE-USD), NOT `assetCodes`.
   - `mcp__Lukka-Pricing__pricing___get_latest_market_caps({ limit: 100, order: "DESC" })` [~~pricing] -> find position of `{code}` in list; if not present, rank is "100+"
6. **Liquidity** (deterministic exchange selection: top 5 from `get_pair_mappings` where exchange is in {KRAK, CPRO, BINA, BFNX, GMNI}):
   Per exchange: `mcp__Lukka-Pricing__pricing___get_market_depth({ sourceIds: "{single}", baseAssetCodes: "{code}", counterAssetCodes: "USD" })` [~~pricing]
7. **Exchange coverage**: `mcp__Lukka-RefData__refdata___get_asset_mappings({ lukkaAssetCode: "{code}", mappingStatus: "Active" })` [~~refdata]
8. **Recent events**: `mcp__Lukka-RefData__refdata___get_asset_crypto_actions({ assetLid: "{LID}", domain: "assets" })` [~~refdata] - takes `assetLid` (LA-code), NOT `assetCode`; `domain` required.

## Output

### Activity Report: {asset_name} ({code})

**Price Trend (30d)**
- Current: ${price}
- 30d high: ${high}
- 30d low: ${low}
- 30d change: {pct}%

**Volume (7d)**
- 7d avg daily: ${vol}
- 7d VWAP: ${vwap}
- VWAP deviation: {bps} bps

**Market Cap**: ${cap} (rank #{rank})

**Liquidity Snapshot**
| Exchange | Bid Depth | Ask Depth | Spread |
|----------|-----------|-----------|--------|

**Exchange Coverage**: {count} active listings

**Recent Events**
| Date | Event | Description |
|------|-------|-------------|
