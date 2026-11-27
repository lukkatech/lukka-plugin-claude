---
description: Wallet analysis with AML risk, balance, assets, and transaction preview
argument-hint: "<address> <blockchain, e.g. eth>"
---

# /wallet-scan

> See [CONNECTORS.md](../CONNECTORS.md) for tool details.

## Usage

/wallet-scan $ARGUMENTS

Parse $ARGUMENTS for address and blockchain symbol. Remember: Lukka-UDA uses lowercase (`eth`, `btc`), Lukka-AML uses uppercase (`ETH`, `BTC`).

> **UDA vs AML chain coverage differ.** UDA address/tx endpoints (steps 1-3) serve: btc, bch, ltc, doge, dash, eth, avax, xrp, xlm, near, dot (+ vet balance-only). `sol`, `trx`, `matic`, `ada` return "Unsupported crypto symbol" on UDA even though AML (step 4) DOES score them. On a chain where AML scores but UDA address/tx endpoints do not serve (e.g. sol, trx), skip steps 1-3, note "on-chain data for {chain} is provided via the AML report", and run the AML scoring/standard/enhanced report only. See `skills/lukka-data-routing/references/uda.md` for the full per-endpoint matrix.

## Flow (context-safe sequence)

1. **Balance**: `mcp__Lukka-UDA__UDA___get_address_balance({ blockchain: "{lc}", address: "{address}" })` [~~onchain]
2. **Assets**: `mcp__Lukka-UDA__UDA___get_address_assets({ blockchain: "{lc}", address: "{address}" })` [~~onchain]
3. **Transaction preview** (always cap at 100 to stay within context):
   `mcp__Lukka-UDA__UDA___get_address_transactions({ blockchain: "{lc}", address: "{address}", verbose: "1", limit: "100", get_newest: "1" })` [~~onchain]
4. **Light AML (default)**: `mcp__Lukka-AML__AML___generateAmlScoringReport({ address: "{address}", address_type: "{UC}" })` [~~aml]
   - **Parameter is `address_type`** (e.g. `"ETH"`, `"BTC"`), NOT `blockchain`. Same for `generateAmlStandardReport` / `Enhanced`.
   - Returns C-Score (0-100) + risk_level (LOW/MEDIUM/HIGH) + top factors. Fits in context.
   - To reuse an existing report: `--reuse-report {report_id}` skips re-scoring

## On request: deeper analysis

### Full transaction scan (>100 txs)

Large limits (150 KB+) overflow context. Follow the `large-data-processing` skill:
- Prefer paging with time or block ranges over a single `limit: "1000"` call.
- If a large response is saved to a file, summarize it from the file (counts, date range, inflow/outflow, error rate, dust, top senders/recipients, largest txs) instead of reading it whole.
- Then selectively decode flagged hashes via `Get_transaction_for_txhash`.

### Full AML report (325 KB+ - summarize, never read whole)

Call `mcp__Lukka-AML__AML___generateAmlStandardReport` and summarize the saved result per the `large-data-processing` skill (report info, risk score, top 10 risk factors, monitoring flags, owner/profiles, holdings, activity).

For maximum depth: `mcp__Lukka-AML__AML___generateAmlEnhancedReport` (500 KB+) - same summary workflow.

### Counterparties (on demand)

> **Note**: Counterparties come from the transaction history: call `mcp__Lukka-UDA__UDA___get_address_transactions` with `verbose: "2"`, `get_newest: "1"`, `blockchain` in lowercase (e.g. `"eth"`) and a small `limit` (about 10; page further with time or block ranges). Sender and recipient are in `transfers[].sender` / `transfers[].recipient` (the `verbose: "1"` preview covers value, time and hash). `verbose: "2"` responses are large (several KB per transaction; 100 transactions can exceed 600 KB), so summarize them per `large-data-processing`, then run `generateAmlScoringReport` on the addresses of interest. For address assets, use `mcp__Lukka-UDA__UDA___get_address_assets`.

> **Report tier availability**: Use SCORING for a light check on any chain. For a full or deep report use STANDARD/ENHANCED on these 30 chains: `ADA, AVAX, BCH, BSV, BTC, CC, DASH, DOGE, DOT, DOT_AH, ETC, ETH, FIL, ICP, IOTA_MAINNET, IOTAEVM, LTC, MATIC, NEAR, NEO, RSK, SOL, TRX, VET, XDAI, XLM, XRP, XTZ, ZEC, ZKS`. SIMPLIFIED covers the additional 80 chains: `ALGO, APT, ARBITRUM, ATOM, AZERO, BASE, BNB, BSC, CANTO, CELO, CHZ, CKB, COTI, CRO, CRONOS, DCR, DGB, DOGECHAIN, ECS, EGLD, EOS, ETHW, EVMOS, FET, FLOW, FTM, FUSE, GLMR, GRAM, HASH, HBAR, HT, IMX, IOTA, IOTX, KAVA, KCS, KDA, KLAY, KSM, LINEA, LSK, LUNA, LUNC, MINA, MNT, MOVR, NEO3, ONE, ONT, OP, PALM, PLS, QTUM, REEF, RON, ROOT, RUNE, SDN, SEI, SMR, STX, SUI, TAO, THETA, TLOS, TON, VIC, WAN, WAVES, WAX, XDC, XEC, XEM, XNO, XVG, XYM, ZEN, ZIL, ZKEVM`.
> **Do NOT read a `generateAmlStandardReport` or `generateAmlEnhancedReport` response whole** - responses exceed context window. Summarize per `large-data-processing`.

### Smart contract interaction detection

When UDA `get_address_transactions` returns `value=0` for a transaction with `input != '0x'`, this indicates a smart contract interaction (token transfer/swap). For decoded token amounts, follow up with `Get_transaction_for_txhash` using the tx_hash.

## Output

### Wallet Scan: {address}

**Compliance (AML Scoring)**
- Risk Level: {risk_level} (LOW/MEDIUM/HIGH from `cscore_section.risk_level`)
- C-Score: {cscore}/100 (from `cscore_section.cscore`)
- Top Risk Factors: {list from `factors`}

**Holdings**
- Native Balance: {amount} {symbol}
- Tokens: {count} contracts (by order of last interaction)

| # | Token Contract | Last Seen |
|---|---------------|-----------|

> USD values are not resolved by default (requires N*3 calls per token). Use `--full-enrichment` to resolve balances and prices for each token.

**Activity Preview** (last 100 txs)
- Total shown: {count}
- Date range: {first} to {last}
- Peak day: {date} ({count} txs)

**Heuristic Flags** (Claude analysis of AML factors + tx preview - not authoritative)
- {pattern description, e.g. "5 dust transactions from addresses matching mixer pattern"}
- Based on: AML risk factors + transaction preview pattern matching
- Disclaimer: heuristic only - for authoritative flagging use Standard/Enhanced AML report

**Next steps** (offer to user):
- `--full-enrichment`: resolve USD values per token (high call volume)
- Full transaction scan (summarized, not read whole)
- Standard or Enhanced AML report (summarized, not read whole)
- Tx flow graph
