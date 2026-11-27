---
description: Derivatives vs spot comparison (basis, VWAP, derivative trade prints)
argument-hint: "<pair, e.g. XBT-USD>"
---

# /deriv-spot-compare

> See [CONNECTORS.md](../CONNECTORS.md) for tool details.

## Usage

/deriv-spot-compare $ARGUMENTS

## Scope

Implied rates, volatility surface, and OTC FX rates are available via `Lukka-Analytics` server (`mcp__Lukka-Analytics__analytics___*`).

Lukka Reference Rate (sourceId 5001) and Median Reference Rate (5002) may return 404 - use the fallback below. Fallback: `get_latest_prices({ sourceId: 1000 })` (EOD) or `({ sourceId: 2000 })` (Intraday).

## Flow

1. **Spot price**: `mcp__Lukka-Pricing__pricing___get_latest_prices({ sourceId: 2000, pairCodes: "$ARGUMENTS" })` [~~pricing] (sourceId 2000 = Lukka Prime Intraday)
2. **VWAP (24h)**: `mcp__Lukka-Pricing__pricing___get_vwap({ pairCode: "$ARGUMENTS", sourceIds: "<comma_top_exchanges>", from: 24h_ago, to: now })` [~~pricing]
3. **List derivative sources**: `mcp__Lukka-Pricing__pricing___list_sources_by_product({ productType: "trades" })` [~~pricing], then pick Deribit (typically 4022). NOTE param is `productType` with enum `prices|trades|candles|mvwaps|market-caps|variances` - there is NO `derivatives` value and NO `product` param.
4. **DISCOVER the derivative pricing code (never construct it)**:
   `mcp__Lukka-Pricing__pricing___get_derivative_source_details({ sourceId: "{deribit_id}", productType: "trades" })` [~~pricing]
   - **This response is ~1.5 MB (3800+ pairs). Do NOT load it into context - search the saved result (see `large-data-processing`).** Search `pairs[]` for the target: match `underlyingAssetCode` == the Lukka canonical of the pair base (e.g. XBT) AND `derivativePricingCode` contains `PERPETUAL`.
   - **CRITICAL - the code you need is `derivativePricingCode`, and it uses the EXCHANGE-NATIVE ticker + `.DERI` suffix, NOT the Lukka canonical.** Do NOT build it from the Lukka code. Native != canonical for many assets: XBT->`BTC`, SOLN->`SOL`, XLT->`LTC`, PDT->`DOT`, HYPE22->`HYPE`, UNISW->`UNI`, TRUMPOFF->`TRUMP`. Example results: `BTC-PERPETUAL.DERI` (USD-settled) and `BTC_USDC-PERPETUAL.DERI` (USDC-settled) both have `underlyingAssetCode=XBT`. Perpetual pattern is `{NATIVE}-PERPETUAL.DERI` or `{NATIVE}_USDC-PERPETUAL.DERI`. Options carry strike/expiry: `{NATIVE}_USDC-9JUL26-89-C.DERI`.
5. **Derivative trades**: `mcp__Lukka-Pricing__pricing___get_latest_derivative_trades({ sourceId: "{deribit_id}", lukkaDerivativeCode: "{derivativePricingCode from step 4}" })` [~~pricing] - pass the discovered code verbatim (e.g. `BTC-PERPETUAL.DERI`), never a code you assembled from the Lukka canonical.
6. **Historical context**: `mcp__Lukka-Pricing__pricing___get_historical_derivative_trades({ sourceId: "{deribit_id}", lukkaDerivativeCode: "{discovered code}", from: 1h_ago, to: now, limit: 100 })` [~~pricing]
   - **WARNING: `limit` is enforced per time-page, not per-record - a 1h window still returns 300 KB+ (hundreds of trades). Use the SMALLEST window you need and summarize the saved result (see `large-data-processing`). A 24h window will overflow context - never request it raw.**
   - `limit` is not a reliable bound: the response can stop well before `to` (seconds of a 1h window) or ignore the limit. Take the covered window from the first and last trade timestamps in the response
   - Trade count = rows returned; volume = sum of `size` - both for the **covered window only**. Never label them 24h
7. **Implied forward curve**: `mcp__Lukka-Analytics__analytics___getImpliedRates({ pairCode: "$ARGUMENTS", lukkaEntityCode: "LUKKA", timeFrom: "24h_ago", timeTo: "now", curveType: "INST_FWD", modelType: "NSS", source: "FUTURES", rateType: "BASIS" })` [~~analytics]
   - Data available from T-1. Returns tenor (days) + annualized rate.
   - **IMPORTANT**: `ZERO+COMPOSITE` does NOT work. Use `INST_FWD/NSS/FUTURES/BASIS`.
8. **Volatility surface**: `mcp__Lukka-Analytics__analytics___getImpliedVolatilitySurface({ underlyingAssetLukkaCode: "{lukka_canonical_base, e.g. XBT}", lukkaEntityCode: "DERI", moneyness: "delta", timeRange: "1D", timeTo: "now" })` [~~analytics]
   - `underlyingAssetLukkaCode` here IS the Lukka canonical (XBT/ETH), unlike the derivative pricing code in steps 4-6.
   - `lukkaEntityCode`: use `DERI` (Deribit). `LUKKA` may return no data. Response is large (1500+ points for 1D) - process externally.
   - **`timeRange` MUST be paired with `timeTo` (or `timeFrom`) as anchor** - standalone `timeRange` returns HTTP 400.

## Output

### Derivatives vs Spot: {pair}

**Spot**
- Price: ${spot_price}
- 24h VWAP: ${vwap}

**Derivative (Perpetual)**
- Price: ${perp_price}
- Basis: ${basis} ({basis_pct}%)
- Spot vs VWAP: {bps} bps (positive = spot > VWAP)
- Trade count: {count} (covered window: {first_trade_ts} to {last_trade_ts})
- Volume over the covered window: {vol} (sum of `size`)

**Basis interpretation**
- Positive basis -> perp trading premium to spot (bullish funding pressure)
- Negative basis -> perp discount (short interest or spot squeeze)

**Implied Forward Curve** (from Lukka-Analytics)
| Tenor | Rate (annualized) | Timestamp |
|-------|-------------------|-----------|

**Volatility Surface** (from Lukka-Analytics)
| Moneyness | Implied Vol | Tenor |
|-----------|------------|-------|

**Funding Rate** (if available from derivative source)
- Not directly available via `get_historical_derivative_trades`; funding rate is exchange-specific metadata not in the Lukka-Pricing surface. Display "N/A" unless source provides it in trade metadata fields.
