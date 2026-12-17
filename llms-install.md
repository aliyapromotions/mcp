# Installing the Aliya MCP servers (for agents that set up MCP servers)

There is nothing to clone, build or run: both servers are hosted. Add one of them to the client's MCP configuration as a remote server.

1. Ask which server the person wants. If they don't know, use the first one.
   - Promotions (campaigns, codes, reports, carts): `https://manage.aliyapromotions.com/mcp`
   - Developer tools (integration check, test cases and diagnosis on sandbox applications): `https://manage.aliyapromotions.com/mcp/develop`
2. Add it as a remote server over streamable HTTP, named `aliya` (or `aliya-develop`), with the address above and no headers. Examples of the common file formats are in `examples/`.
3. The first call opens a browser to sign in (OAuth 2.1 with PKCE; the client registers itself, there is no client secret). The person signs in to Aliya, chooses the account and ticks what the agent may do. Do not ask them for a password or a key in the chat.
4. If the client can't sign in to remote servers itself, start the bridge instead: `npx -y mcp-remote <address>` (needs Node.js), as in `examples/mcp-remote.json`.
5. For an agent that runs without a person, the person can make an agent key in the Aliya admin (Users and roles → Apps and agents → Agent keys) and put it in the configuration as the header `Authorization: Bearer isp_agent_…`. Keep it out of files that are committed.
6. Check it: list the tools. `list_applications` on the promotions server, or `check_integration` on the developer server, should be there.

An Aliya account is needed: https://www.aliyapromotions.com/
