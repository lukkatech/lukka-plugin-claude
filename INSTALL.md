# Lukka Plugin - Installation

## What you need

- Claude Code v1.0.33+ (check: `claude --version`)
- Lukka account with MCP credentials (distributed individually by email)
- Browser access for OAuth sign-in (the identity provider is discovered automatically at first use)

## Step 1: Get the plugin

Claude Code installs the plugin straight from the public GitHub repository [LukkaTech/lukka-plugin-claude](https://github.com/LukkaTech/lukka-plugin-claude) through its plugin marketplace, so there is nothing to download. The commands in Step 2 add the marketplace and install the plugin. To install from a release package or a local checkout, see "Install from a release package" and "Option D" below.

## Step 2: Install the plugin

Pick ONE option depending on how you use Claude.


### Option A: Claude Code (CLI / VS Code / JetBrains)

Open a terminal and run:

```bash
claude plugin marketplace add LukkaTech/lukka-plugin-claude --scope user
claude plugin install lukka@lukka-intelligence --scope user
```

Restart Claude Code (new session). Done.


### Option B: Claude Desktop (Code tab)

1. Open Claude Desktop
2. Go to the Code tab
3. Run these commands (prefix with `!`):

```
! claude plugin marketplace add LukkaTech/lukka-plugin-claude --scope user
! claude plugin install lukka@lukka-intelligence --scope user
```

4. Restart the session. Done.


### Option C: Claude Desktop (Cowork tab)

Cowork does not have its own plugin installer.
Install through the Code tab first - Cowork picks it up automatically.

1. Open Claude Desktop
2. Go to the Code tab (not Cowork)
3. Run:

```
! claude plugin marketplace add LukkaTech/lukka-plugin-claude --scope user
! claude plugin install lukka@lukka-intelligence --scope user
```

4. Switch to the Cowork tab
5. Message Dispatch naturally, e.g.:
   - "Give me a daily digital asset market briefing"
   - "Check AML risk for address 0x13203aB9C9f054fe8B4671bC0EEC3ab26D2f3477 on Ethereum"

You install once - it works in both Code and Cowork.


### Install from a release package

If you received the plugin as a release package (`lukka-plugin-<version>.zip`):

- **Claude Desktop / claude.ai:** Customize > Plugins > Add > Upload plugin, then select the package.
- **Claude Code, single session:** `claude --plugin-dir /path/to/lukka-plugin-<version>.zip`


### Option D: Dev mode (contributors)

Clone the repository and load the plugin directly from disk without installing it to the cache:

```bash
git clone https://github.com/LukkaTech/lukka-plugin-claude.git
claude --plugin-dir lukka-plugin-claude/lukka
```

Changes take effect on `/reload-plugins` or next session.


## Step 3: Authenticate MCP servers

The plugin ships 7 hosted MCP servers, all OAuth-protected. On first use of any Lukka tool, Claude Code opens a browser for OAuth sign-in. Sign in with your Lukka credentials. The token is cached - you authenticate once per server.

If the browser doesn't open automatically, run `/mcp` in Claude Code, select the server, and click Authenticate.

### Servers

| Server | URL | Auth |
|--------|-----|------|
| Lukka-Pricing | `https://pricing.mcp.lukka.tech` | OAuth 2.0 |
| Lukka-RefData | `https://refdata.mcp.lukka.tech` | OAuth 2.0 |
| Lukka-AML | `https://aml.mcp.lukka.tech` | OAuth 2.0 |
| Lukka-UDA | `https://uda.mcp.lukka.tech` | OAuth 2.0 |
| Lukka-Analytics | `https://analytics.mcp.lukka.tech` | OAuth 2.0 |
| Lukka-News | `https://news.mcp.lukka.tech` | OAuth 2.0 |
| Lukka-Predmar | `https://predmar.mcp.lukka.tech` | OAuth 2.0 |

All seven servers are OAuth-gated: Claude Code discovers the authorization server automatically via RFC 9728 protected-resource metadata and registers a dynamic client with PKCE - no client ID, secret, or callback port to configure.

### Manual server registration (fallback)

If the plugin's `.mcp.json` doesn't auto-register, add each server by URL only. Claude Code discovers the Auth0 authorization server automatically (RFC 9728) and registers a dynamic client (CIMD) with PKCE:

```bash
claude mcp add --transport http Lukka-AML "https://aml.mcp.lukka.tech"
claude mcp add --transport http Lukka-UDA "https://uda.mcp.lukka.tech"
claude mcp add --transport http Lukka-Pricing "https://pricing.mcp.lukka.tech"
claude mcp add --transport http Lukka-RefData "https://refdata.mcp.lukka.tech"
claude mcp add --transport http Lukka-Analytics "https://analytics.mcp.lukka.tech"
claude mcp add --transport http Lukka-News "https://news.mcp.lukka.tech"
claude mcp add --transport http Lukka-Predmar "https://predmar.mcp.lukka.tech"
```

No oauth block is needed - the plugin's `.mcp.json` entries are `{ "type": "http", "url": "..." }` and auth is resolved at connect time.


## Verify

```bash
claude plugin list
# should list lukka@lukka-intelligence with Status: enabled
```

## Quick test

In a Code session or via Cowork Dispatch:

```
/lukka:health                            - verify all 7 servers reachable
/lukka:briefing                          - daily digital asset market overview
/lukka:asset-report Bitcoin              - deep dive on any asset
/lukka:wallet-scan 0x13203aB9C9f054fe8B4671bC0EEC3ab26D2f3477 eth
/lukka:resolve-assets BTC,ETH,SOL        - resolve tickers to Lukka codes
```

## All 13 commands

| Command | Description |
|---------|-------------|
| `/lukka:briefing` | Daily macro market overview (top 20, sentiment) |
| `/lukka:asset-report` | Comprehensive asset deep dive (scores, governance, events) |
| `/lukka:asset-activity` | Activity-focused report (trends, volume, liquidity) |
| `/lukka:new-listings` | Monitor new exchange listings |
| `/lukka:resolve-assets` | Bulk resolve white paper codes to Lukka codes |
| `/lukka:wallet-scan` | Wallet AML risk, balance, transaction preview |
| `/lukka:investigate-price` | Price investigation at specific timestamp |
| `/lukka:liquidity-scan` | Cross-exchange depth, spread, VWAP |
| `/lukka:exchange-diligence` | Exchange compliance profile |
| `/lukka:deriv-spot-compare` | Derivatives vs spot basis comparison |
| `/lukka:pair-mapping` | Resolve exchange pair codes to Lukka canonical |
| `/lukka:news` | Digital asset news search, sentiment, daily summaries |
| `/lukka:health` | Smoke-test all 7 MCP servers + drift checks |

## Updating

```bash
claude plugin update lukka@lukka-intelligence
```

Or in-session without restart: `/reload-plugins`

## Uninstalling

```bash
claude plugin uninstall lukka@lukka-intelligence
claude plugin marketplace remove lukka-intelligence   # optional: remove marketplace too
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "plugin command not found" | Update Claude Code to v1.0.33+ |
| OAuth browser doesn't open | Run `/mcp`, select server, click Authenticate |
| Token expired (401) | Re-authenticate via `/mcp` |
| Plugin not loading | Run: `claude --debug` |
| Commands not appearing | Run: `/reload-plugins` or start new session |
| OAuth callback port conflict | Claude Code picks a free callback port automatically; retry `/mcp` |
