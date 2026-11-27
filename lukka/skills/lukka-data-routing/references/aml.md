# Lukka-AML - 4 Production Tools

AML report generation across 107+ blockchains. All tools are exposed as `mcp__Lukka-AML__AML___<tool>`.

Only the 4 report tools below are available on the hosted surface.

## Report Tools (4)

| Tool | Use when | Size | Notes |
|------|----------|------|-------|
| `mcp__Lukka-AML__AML___generateAmlScoringReport` | Light AML check (default) | small | Available on all supported chains. Returns risk score, letter grade, top factors. A clean/no-history address scores **~33 (MEDIUM)**, not 0/LOW - that is the baseline, not a risk signal. |
| `mcp__Lukka-AML__AML___generateAmlStandardReport` | Full AML report | 300-500 KB | Never read whole - summarize per the `large-data-processing` skill. See supported chains below |
| `mcp__Lukka-AML__AML___generateAmlEnhancedReport` | Deepest AML analysis | 500 KB+ | Never read whole - summarize per `large-data-processing`. See supported chains below |
| `mcp__Lukka-AML__AML___generateAmlSimplifiedReport` | Light report for additional chains | small | See supported chains below |

### Report parameters

- `address` (string, required) - the raw wallet address ONLY. Pass the bare hex/base58 string (e.g. `0x13203aB9...3477`), never a phrase. The hosted API does NOT parse natural language: appending anything like `on Eth` / `on Ethereum` to the address returns HTTP 422. If the user typed a sentence, extract just the address before calling.
- `address_type` (string, required, UPPERCASE) - `BTC`, `ETH`, `SOL`, `TRX`, etc. **Not `blockchain`** - the hosted MCP wrapper enforces this exact field name. The chain goes here, never inside `address`.

### Report tier availability by chain

Each report tier is available on specific chains:

- **SCORING** - available on all supported chains (light default).
- **STANDARD / ENHANCED** - available on: `ADA, AVAX, BCH, BSV, BTC, CC, DASH, DOGE, DOT, DOT_AH, ETC, ETH, FIL, ICP, IOTA_MAINNET, IOTAEVM, LTC, MATIC, NEAR, NEO, RSK, SOL, TRX, VET, XDAI, XLM, XRP, XTZ, ZEC, ZKS`
- **SIMPLIFIED** - available on: `ALGO, APT, ARBITRUM, ATOM, AZERO, BASE, BNB, BSC, CANTO, CELO, CHZ, CKB, COTI, CRO, CRONOS, DCR, DGB, DOGECHAIN, ECS, EGLD, EOS, ETHW, EVMOS, FET, FLOW, FTM, FUSE, GLMR, GRAM, HASH, HBAR, HT, IMX, IOTA, IOTX, KAVA, KCS, KDA, KLAY, KSM, LINEA, LSK, LUNA, LUNC, MINA, MNT, MOVR, NEO3, ONE, ONT, OP, PALM, PLS, QTUM, REEF, RON, ROOT, RUNE, SDN, SEI, SMR, STX, SUI, TAO, THETA, TLOS, TON, VIC, WAN, WAVES, WAX, XDC, XEC, XEM, XNO, XVG, XYM, ZEN, ZIL, ZKEVM`

### Choosing the right report depth

```
Any chain, default light check        -> generateAmlScoringReport (fits context)
STANDARD/ENHANCED chain + "full"      -> generateAmlStandardReport + summary
STANDARD/ENHANCED chain + "deep dive" -> generateAmlEnhancedReport + summary
SIMPLIFIED chain + light report       -> generateAmlSimplifiedReport
SIMPLIFIED chain + "full/deep"        -> use generateAmlScoringReport (deep tiers cover the STANDARD/ENHANCED chain list above)
```

## Counterparties and Address Assets

Counterparties come from the transaction history: call `mcp__Lukka-UDA__UDA___get_address_transactions` with `verbose: "2"`, `get_newest: "1"`, `blockchain` in lowercase (e.g. `"eth"`) and a small `limit` (about 10; page further with time or block ranges). Sender and recipient are in `transfers[].sender` / `transfers[].recipient` (the `verbose: "1"` preview covers value, time and hash). `verbose: "2"` responses are large (several KB per transaction; 100 transactions can exceed 600 KB), so summarize them per `large-data-processing`, then run `generateAmlScoringReport` on the addresses of interest. For address assets, use `mcp__Lukka-UDA__UDA___get_address_assets`.

## Quick Examples

```
# Light AML check
mcp__Lukka-AML__AML___generateAmlScoringReport({
  address: "0x13203aB9C9f054fe8B4671bC0EEC3ab26D2f3477",
  address_type: "ETH"
})

# Full report (300-500 KB - summarize, never read whole)
mcp__Lukka-AML__AML___generateAmlStandardReport({
  address: "0x13203aB9C9f054fe8B4671bC0EEC3ab26D2f3477",
  address_type: "ETH"
})
# Summarize the saved result per the large-data-processing skill
```

Counterparties come from the transaction history: call `mcp__Lukka-UDA__UDA___get_address_transactions` with `verbose: "2"`, `get_newest: "1"`, `blockchain` in lowercase (e.g. `"eth"`) and a small `limit` (about 10; page further with time or block ranges). Sender and recipient are in `transfers[].sender` / `transfers[].recipient` (the `verbose: "1"` preview covers value, time and hash). `verbose: "2"` responses are large (several KB per transaction; 100 transactions can exceed 600 KB), so summarize them per `large-data-processing`, then run `generateAmlScoringReport` on the addresses of interest. For address assets, use `mcp__Lukka-UDA__UDA___get_address_assets`.
