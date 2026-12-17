# Aliya Promotions & Loyalty: MCP servers

Registry entries and connection examples for the two hosted MCP servers of [Aliya Promotions & Loyalty](https://www.aliyapromotions.com/), a promotions and loyalty engine behind any checkout, booking system or app.

The servers are hosted by Aliya: there is nothing to install or run, and their source is not public. This repository holds what an agent client needs to find and connect them: the `server.json` files published in the official MCP Registry and configuration examples.

## The two servers

| Registry name | Address | What it is for |
|---|---|---|
| `com.aliyapromotions/promotions` | `https://manage.aliyapromotions.com/mcp` | Working on promotions: read applications, campaigns, reports and codes, price sample carts, and, where the person allows it, save campaign drafts, codes and segments and publish, pause or resume campaigns, each change confirmed and logged |
| `com.aliyapromotions/develop` | `https://manage.aliyapromotions.com/mcp/develop` | Integrating the API: a coding agent runs the integration check, test cases and diagnosis on the account's sandbox applications only |

Both are remote servers over streamable HTTP.

## Signing in

- **OAuth 2.1 with PKCE.** The first time, the agent opens a browser: sign in to Aliya, choose the account and tick what the agent may do. Publishing is never ticked for you. The client registers itself (dynamic registration or a client ID metadata document); no client secret.
- **Agent key.** An agent that runs without a person sends `Authorization: Bearer isp_agent_…`. An owner or admin makes the key in the admin, under Users and roles → Apps and agents → Agent keys, with a role, the applications it may use and an expiry.

An Aliya account is needed: [sign up](https://www.aliyapromotions.com/).

## Connecting

**Clients that take a remote server's address** (custom connectors, remote MCP servers): enter the address. Nothing else is needed.

**Clients with a JSON configuration file:** use the example that matches the file's format:

- [`examples/servers.json`](examples/servers.json): a `servers` object with `"type": "http"`
- [`examples/mcpServers.json`](examples/mcpServers.json): an `mcpServers` object with a `url`

**Clients that only start local processes:** bridge to the remote server with `mcp-remote` (needs Node.js): [`examples/mcp-remote.json`](examples/mcp-remote.json).

For the developer server, use `https://manage.aliyapromotions.com/mcp/develop` in the same places.

## Documentation

- [MCP server](https://api.aliyapromotions.com/docs/guides/mcp-server): endpoint, sign-in, scopes, tools, limits and errors
- [Index for coding agents](https://api.aliyapromotions.com/docs/llms.txt): the integration in short, with the developer server's tools
- [AI agents](https://www.aliyapromotions.com/features/ai-agents/) and [Developers](https://www.aliyapromotions.com/developers/) on the website
- Quickstarts with this configuration already in place: [github.com/aliyapromotions](https://github.com/aliyapromotions)

## Support

info@aliyapromotions.com · [Privacy policy](https://www.aliyapromotions.com/privacy/)

The example files may be copied and changed freely.
