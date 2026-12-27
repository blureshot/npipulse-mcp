# Installing the NPIPulse MCP server in Cline

NPIPulse is a hosted remote MCP server. Nothing needs to be built or installed locally.

- Endpoint (Streamable HTTP): `https://npipulse.com/mcp`
- Auth: none for the free tier (100 calls per day per IP, single lookups and short previews, contacts masked). An API key is optional and goes in the `Authorization` header.

## Steps

1. Open the Cline MCP settings file (`cline_mcp_settings.json`): MCP Servers, Installed, Configure MCP Servers.
2. Add this entry to `mcpServers`:

```json
{
  "mcpServers": {
    "npipulse": {
      "type": "streamableHttp",
      "url": "https://npipulse.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. With an API key, add a header to the same entry:

```json
"headers": { "Authorization": "Bearer YOUR_NPIPULSE_API_KEY" }
```

4. Save the file. Cline connects and lists the tools.

## Check

Ask Cline: "Check NPI 1245319599 against the OIG exclusion list."

If the client has no remote MCP support, use the local stdio bridge from the README: `npx -y github:blureshot/npipulse-mcp` (Node 18+).
