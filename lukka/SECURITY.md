# Security

## Reporting Vulnerabilities

If you discover a security vulnerability in this plugin, report it
privately:

- **Email**: plugin-support@lukka.global
- **Subject line**: `[PLUGIN-SECURITY] Brief description`


Do NOT open public issues for security vulnerabilities.

## Scope

**Plugin (report with [PLUGIN-SECURITY]):**

- Plugin content: commands, skills, agents
- `.mcp.json` configuration and OAuth flow

**Hosted MCP servers (report with [MCP-SECURITY]):**

- aml.mcp.lukka.tech, uda.mcp.lukka.tech, pricing.mcp.lukka.tech
- refdata.mcp.lukka.tech, analytics.mcp.lukka.tech, news.mcp.lukka.tech
- predmar.mcp.lukka.tech

**Claude Code / Anthropic platform:**

- https://www.anthropic.com/responsible-disclosure-policy

## Authentication

The seven Lukka OAuth servers authenticate via OAuth 2.0 with PKCE. No client ID
or secret is embedded in the plugin: each server entry in `.mcp.json` is only a
URL, and Claude Code discovers the authorization server automatically (RFC 9728
protected-resource metadata at `{server}/.well-known/oauth-protected-resource`).
The discovered identity provider issues a dynamic client via Client ID Metadata
Document (CIMD) - no static credential is stored anywhere in the plugin. Claude
Code stores and refreshes the OAuth tokens itself; the plugin never reads them.
`Lukka-Predmar` is OAuth-gated like the other six servers.

## Data Handling

The plugin contains only Markdown, JSON, and its icon image. It ships no hooks, scripts, or
executables, keeps no logs of its own, and runs nothing on your computer by
itself.

Request parameters you pass to a command (asset codes, wallet addresses, time
ranges) are sent only to the Lukka MCP server that serves the tool, at the URLs
listed above, over HTTPS.

Large responses (for example AML Standard/Enhanced reports) may be saved by your
Claude client to a local file so they can be summarized without loading them
into the conversation. Those files are managed by the client, can contain
sensitive data (wallet addresses, risk scores, holdings), and follow the
client's own retention. On shared systems, make sure the client's data directory
has appropriate access controls.

Privacy policy: https://lukka.tech/privacy-policy/
