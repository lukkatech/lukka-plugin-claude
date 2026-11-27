---
name: large-data-processing
description: >-
  Keep oversized Lukka MCP responses (>100KB) out of the conversation context.
  Covers market depth (6.8MB+), order book snapshots, bulk address
  transactions (150KB+), block batch analysis (675KB+), and AML
  standard/enhanced reports (300-500KB+). Shrink the request first; when a
  large payload is unavoidable, summarize it from the saved tool-result file
  instead of reading it whole.
argument-hint: "<tool name or saved tool-result file>"
---

# Large Data Processing

Some Lukka MCP responses are too large for the context window (6.8MB market depth, 500KB AML reports, 1000 decoded transactions). This skill tells you how to avoid large payloads and, when one is unavoidable, how to reduce it to a short summary.

## When to Use

| Endpoint | Trigger | Size |
|---|---|---|
| `get_market_depth` without pair filter | Full exchange dump | 6.8MB, 1500+ pairs |
| `get_order_book_snapshot` (single pair) | L2 book snapshot | ~3MB even with a pair filter |
| `get_derivative_source_details` | Derivative pair catalog | ~1.5MB (3800+ pairs) |
| `get_historical_derivative_trades` | Derivative trade prints | 300KB+ per 1h; `limit` pages by time, it does not cap records |
| `getImpliedRatesOtcFx` | OTC FX term structure | 400KB+; `limit` caps time-pages, not rows |
| `get_asset_by_id` | Full asset detail | ~54KB (no summary mode) - fits context, trim when batching |
| `get_address_transactions` verbose, limit>100 | Bulk wallet analysis | 150KB+ |
| `get_block` + batch decode | Block-level forensics | 675KB+ (135 txs) |
| `generateAmlStandardReport` | Full AML report | 300-500KB |
| `generateAmlEnhancedReport` | Deepest AML report | 500KB+ |
| Any MCP response | Response looks truncated or huge | >50KB |

## Step 1: Shrink the request (always try first)

- `get_market_depth`: always pass `baseAssetCodes` + `counterAssetCodes` and a single `sourceIds` value.
- `get_order_book_snapshot`: prefer `get_market_depth` (bids_1/asks_1 = depth within 1% of mid) unless full levels are required.
- `get_derivative_source_details`: filter by the target instrument; never request the full catalog to browse.
- `get_historical_derivative_trades` / `getImpliedRatesOtcFx`: shrink the `from`/`to` window; `limit` does not cap size.
- `get_address_transactions`: preview with `limit: "100"`, `get_newest: "1"`. Page with time or block ranges instead of one `limit: "1000"` call.
- Blocks: sample a handful of transaction hashes and decode those, not all of them.
- AML: start with `generateAmlScoringReport` (fits context). Run Standard/Enhanced only on explicit user request.

## Step 2: Summarize an unavoidable large payload

When a tool result is too large, the client usually saves it to a file and shows the path instead of the content (Claude Code does this automatically). Then:

1. Do not read the whole file into context.
2. If you can run code in this environment, write a short throwaway script (Python standard library or `jq`) that reads the file and prints only the fields listed in Step 3 for the matching endpoint. Cap every list at 10-20 items.
3. If you cannot run code, read the file in small slices (search for the field names in Step 3) and tell the user the summary is partial.
4. Present the summary, then follow up with targeted MCP calls (Step 4).

### Response format

Hosted Lukka servers may return compact notation instead of strict JSON: unquoted keys, bare-string values (addresses, ISO timestamps, enum values), and `_` for null. A strict JSON parser rejects it. Either parse leniently (quote bare keys and strings, map `_` to null) or extract fields with pattern matching. Tables often arrive as `{cols: [...], rows: [[...], ...]}`: zip each row with `cols` to get records.

## Step 3: What to extract

### AML Standard / Enhanced report (target: ~2-3KB summary)

Top-level sections: `report_info_section`, `cscore_section`, `profile_section`, `assets_section`, `financial_analysis_section`, `other_information_section`. Enhanced adds `nft_data_section` and `cross_blockchain_section`. `assets_section` (and `nft_data_section` on Enhanced) is most of the payload, often 90%+: never read it row by row.

- Report info (`report_info_section`): `address`, `address_type`, `report_type`, `report_id`, `report_time`, `report_block_height`.
- Score (`cscore_section`): `cscore` and `risk_level`.
- Risk factors (`cscore_section.cscore_info`): records with `name`, `group_name`, `impact`, `type` (1 = direct), `id`. It arrives either as a list of records or as a `cols`/`rows` table - handle both. Sort by `impact`, keep the top 10, count total and direct factors.
- Monitoring flags: count factors whose `name` or `group_name` mentions sanctions, darknet, ransomware, mixer, scam, stolen funds, gambling.
- Owner / profiles (`profile_section`): `owner` and `identified_profiles`, if present.
- Holdings (`assets_section`): `assets_count`, `usd_value`, and the top 10 rows of `assets` by `balance_usd` (`name`, `symbol`, `balance_usd`).
- Activity (`financial_analysis_section`): receive/send counts, first and last activity (`first_input`, `last_output`), average and maximum USD inflow/outflow, `cc_balance`.
- Report only the sections listed above; counterparties come from the transaction history (see Address transactions below).

### Market depth

Per record: pair (`pairCode` or `baseAssetCode`-`counterAssetCode`), source (`entityName` / `sourceId`), `meanDepth.bids_1` and `meanDepth.asks_1` (depth within 1% of mid, in BASE-asset units, multiply by mid for USD), `lastBestBidPrice`, `lastBestAskPrice`, `lastMidPrice`. Spread bps = (ask - bid) / mid x 10000. Rank by total depth or spread, keep the top 20.

### Address transactions

Field names depend on `verbose`:
- `verbose: "1"` (preview): `transaction_hash`, `block_height`, `time`, `value`, `amount`, `amountType`, `fee`, `error` (when present). Sender and recipient: use `verbose: "2"`.
- `verbose: "2"` (full): `tx_hash`, `block_height`, `block_date`, `fee`, and `transfers[]` with `sender`, `recipient`, `amount`, `amount_type`, `xrate_usd`. Several KB per transaction: keep `limit` small.

Summarize: count, date range, error rate, dust count (value below a threshold such as 0.0001), 10 largest txs (hashes for follow-up decode). Deduplicate by hash: a page can repeat a hash. Only from `verbose: "2"`: inflow vs outflow for the target address and top 10 senders and recipients (from `transfers[]`).

### Blocks

Block height, timestamp, tx count, gas used / gas limit, base fee, and 5 sample tx hashes. For a range: count, average txs per block, average gas used.

## Step 4: Follow up via MCP

Use the summary to pick specific items for deeper queries:
- Decode flagged transactions: `Get_transaction_for_txhash({ blockchain, transaction_hash })` (Lukka-UDA)
- Specific pair depth: `get_market_depth({ sourceIds, baseAssetCodes, counterAssetCodes })` (Lukka-Pricing)
- Addresses of interest (for example from the transaction preview): `generateAmlScoringReport` on each (Lukka-AML)

## Anti-patterns

- Do NOT load a 6.8MB market depth dump into context - filter the request
- Do NOT decode all transactions in a block one by one - sample first
- Do NOT read a saved Standard/Enhanced AML report whole - summarize it per Step 3
- Do NOT present a partial summary as complete - say which fields were read
