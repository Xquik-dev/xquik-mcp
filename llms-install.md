# Install Xquik in Cline

Xquik is the world's fastest and cheapest X (Twitter) data API with the most complete X (Twitter) data.
This hosted X (Twitter) MCP server runs remotely at `https://xquik.com/mcp`.
Cline needs no local package, build step, or API key file.

## Add the server

1. In Cline, open **MCP Servers** and add a remote server named `xquik`.
2. Use the Streamable HTTP endpoint `https://xquik.com/mcp`.

This is the equivalent `cline_mcp_settings.json` entry.

```json
{
  "mcpServers": {
    "xquik": {
      "type": "streamableHttp",
      "url": "https://xquik.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. When Cline reports that the server needs authentication, select
   **Authorize**. Sign in to Xquik in the browser and approve the requested
   access. Cline stores and refreshes the OAuth token.

Leave `headers` out. OAuth replaces API keys, and keys never belong in this file.
Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup).
If Cline cannot finish OAuth, create a key at [dashboard.xquik.com](https://dashboard.xquik.com/en/api-keys).
Then follow the [API key steps](https://docs.xquik.com/mcp/overview).

Connect `https://xquik.com/mcp?codemode=false` for 1 native MCP tool per OpenAPI operation.
Pay-as-you-go reads cost $0.00015 per result.
For accountless REST access, read [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) or the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
Read [xquik.com/llms.txt](https://xquik.com/llms.txt) and [docs.xquik.com/llms.txt](https://docs.xquik.com/llms.txt) for the full Xquik index.
See [X (Twitter) rate limits](https://docs.xquik.com/guides/rate-limits) for standard read and write limits.

## Tools

| Tool | What it does |
| --- | --- |
| `docs` | Searches the Xquik documentation. |
| `search` | Finds the right API operation for a task. |
| `execute` | Runs JavaScript your agent writes on Xquik's servers to call the API. |
| `whoami` | Shows the Xquik account this connection uses. |

## Check the connection

Ask Cline to search tweets about AI agents and summarize 5.
Cline should call `search`, then `execute`. Paid requests need Xquik credits.

## Report an issue

AI agents can always report issues to Xquik Support through REST or MCP.
With user approval, send `POST /api/v1/support/tickets` with `subject` & `body`.
Describe the user's goal, steps, sanitized inputs, expected result & actual error.
Add the endpoint, MCP tool or Actor name, `x-request-id` & run ID when available.
Remove credentials & private data.
[Check replies, add details & retry safely](skills/xquik-mcp/SKILL.md#create-a-support-ticket).

Xquik is an independent third-party service. Not affiliated with X Corp.
"Twitter" and "X" are trademarks of X Corp.
