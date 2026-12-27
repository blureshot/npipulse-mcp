# NPIPulse MCP server

[NPIPulse](https://npipulse.com/?utm_source=github&utm_medium=readme&utm_campaign=npipulse-mcp) returns the CMS NPPES record of a provider or organization (name, entity type, taxonomy, location, enumeration date) together with a check against the federal OIG LEIE exclusion list. It also lists organizations that received a new NPI in the last 90 days.

- **Remote endpoint (Streamable HTTP):** `https://npipulse.com/mcp`
- **Official MCP Registry:** `com.npipulse/npi-oig-lookup`
- **API docs:** https://npipulse.com/npi-registry-api/?utm_source=github&utm_medium=readme&utm_campaign=npipulse-mcp
- **Pricing:** https://npipulse.com/pricing/?utm_source=github&utm_medium=readme&utm_campaign=npipulse-mcp
- **Auth:** optional `Authorization: Bearer <NPIPulse API key>`. Without a key the free tools work with a daily limit.

## Tools

| Tool | What it does | Key needed |
| --- | --- | --- |
| `lookup_npi` | One NPI: NPPES record and OIG LEIE result. Contacts masked without Pro | No |
| `search_providers` | Providers and organizations by name, optional 2-letter state (10 results) | No |
| `check_oig_exclusion` | OIG LEIE check by NPI, by first and last name or by organization: EXCLUDED, REVIEW or CLEAR | No |
| `new_clinics` | Organizations with a new NPI by state and category. Free: 10 row preview of page 1. Pro: 100 rows per page, every page | Preview free |

## Free and paid

Without a key the server returns single lookups and short previews with masked contacts, 100 calls per day per IP. Paid products are never returned for free: when a call reaches one, the result includes `paid_options` with the price and the page where a person can buy it.

| Product | Price | What you get |
| --- | --- | --- |
| Verification certificate | $5 one time | Signed PDF with NPPES and OIG results and a public /verify/ link |
| State CSV of new clinics | $15 one time | Every new organization in one state with phone, address and authorized official |
| Pro | $29 per month | API key with a higher daily limit, full contacts, every page of new_clinics, CSV exports, certificates |

Buy or manage a plan at https://npipulse.com/pricing/?utm_source=github&utm_medium=readme&utm_campaign=npipulse-mcp.

## Connect

### Remote (recommended)

Claude Code:

```bash
claude mcp add --transport http npipulse https://npipulse.com/mcp
# with a key:
claude mcp add --transport http npipulse https://npipulse.com/mcp --header "Authorization: Bearer $NPIPULSE_API_KEY"
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "npipulse": {
      "url": "https://npipulse.com/mcp",
      "headers": {
        "Authorization": "Bearer your_pro_key"
      }
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "npipulse": {
      "type": "http",
      "url": "https://npipulse.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:npipulse-key}"
      }
    }
  },
  "inputs": [
    {
      "id": "npipulse-key",
      "type": "promptString",
      "description": "NPIPulse API key",
      "password": true
    }
  ]
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.npipulse]
url = "https://npipulse.com/mcp"
bearer_token_env_var = "NPIPULSE_API_KEY"
```

OpenCode (`opencode.json`):

```json
{
  "mcp": {
    "npipulse": {
      "type": "remote",
      "url": "https://npipulse.com/mcp",
      "headers": {
        "Authorization": "Bearer {env:NPIPULSE_API_KEY}"
      }
    }
  }
}
```

Claude (claude.ai, Desktop): Settings, Connectors, Add custom connector, URL `https://npipulse.com/mcp`.

### Gemini CLI

```bash
gemini extensions install https://github.com/blureshot/npipulse-mcp
```

The extension manifest `gemini-extension.json` connects Gemini CLI to the remote endpoint.

### Cline

Cline can install this server from [llms-install.md](llms-install.md). It adds the remote endpoint to `cline_mcp_settings.json` with `"type": "streamableHttp"`.

### Local stdio (for clients without remote MCP support)

This repository contains a small stdio bridge to the hosted server, built on [mcp-remote](https://github.com/geelen/mcp-remote):

```json
{
  "mcpServers": {
    "npipulse": {
      "command": "npx",
      "args": [
        "-y",
        "github:blureshot/npipulse-mcp"
      ],
      "env": {
        "NPIPULSE_API_KEY": "your_pro_key"
      }
    }
  }
}
```

`NPIPULSE_API_KEY` is optional. `NPIPULSE_MCP_URL` overrides the endpoint.

## Example prompts

- Check NPI 1245319599 against the OIG exclusion list.
- Is there an OIG exclusion for an organization named Sunrise Home Health in Florida?
- Show a preview of new dental clinics in Texas from the last 30 days.

## Quick test

```bash
curl -s -X POST https://npipulse.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Data and limits

The server is stateless and read only, except the monitor tools of Uppinger. Records come from public US government sources where the product is a federal data lookup, and a match by name is a lead that a person must confirm.

Support: support@npipulse.com

## License

MIT for the code in this repository. The hosted service has its own terms: https://npipulse.com/terms/
