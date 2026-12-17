# Connect Foundations as a custom MCP

This guide adds the **remote** Foundations account MCP by URL (plugin id `foundations`). The public surface is the Elements catalog. Personas and council tools need the same Foundations account. You do not run a local process. Marketplace install will be documented separately when the listing is live.

**MCP URL:**

```text
https://foundations.tensegrity.works/mcp
```

Auth is OAuth against Foundations (`https://auth.tensegrity.works`). Catalog tools use account credits, not x402 wallet pay. Wallet / directory HTTP pay is a different path (`GET /mcp/elements/search`) and is not this guide.

## Prerequisites

1. A Foundations account — request access at [tensegrity.company/elements](https://tensegrity.company/elements) if you do not have one.
2. An MCP host that supports **remote HTTPS** MCP (Cursor, Claude custom connectors, VS Code / Copilot HTTP MCP, and similar).
3. Ability to complete a browser OAuth sign-in when the host prompts.

## Cursor

### Option A — project or user `mcp.json` (recommended for smoke / custom)

1. Open Cursor **Settings → MCP** (or edit `.cursor/mcp.json` in the project, or your user MCP config).
2. Add a remote server entry:

```json
{
  "mcpServers": {
    "foundations": {
      "url": "https://foundations.tensegrity.works/mcp"
    }
  }
}
```

If you already have other servers, merge only the `foundations` object into your existing `mcpServers` map. After connect, confirm `elements_*` tools and, on an account session, `personas_*` / `councils_run_*` tools. Operator tools do not appear.

3. Save, enable the server in the MCP panel, and wait for Cursor to start OAuth.
4. On the Foundations sign-in page, continue with Google (or reviewer username + access code if you were given one). Google should show an account picker. If you are already signed in as the wrong Foundations user, choose **Use a different account** on the Connect / Signed in screen, then sign in again.
5. Approve the client. Confirm the server shows connected and tools are listed.

This repo’s root [`mcp.json`](../mcp.json) uses the same URL if you load the package as a local plugin.

### Option B — local plugin from this repo

1. Clone or open [Tensegrity-Systems/foundations-mcp](https://github.com/Tensegrity-Systems/foundations-mcp).
2. Install / load it as a Cursor plugin from disk (Agent Plugins layout: root + `.cursor-plugin/plugin.json`).
3. Complete the same OAuth flow when prompted.

Marketplace one-click install is not covered here yet.

## Claude

1. Open Claude **Settings → Connectors** (wording varies by plan / surface).
2. Add a **custom connector** / remote MCP server.
3. Set:
   - **Name:** Foundations  
   - **URL:** `https://foundations.tensegrity.works/mcp`  
   - **Auth:** OAuth (not an API key)
4. Connect and finish Foundations sign-in in the browser.
5. In a new chat, enable the connector and confirm tools appear with titles (for example “Search elements”, “Get element specs”, “List persona roster”).

Directory / Connectors catalog submission is separate from this custom setup.

## VS Code / Copilot

1. Use a build that supports **HTTP / remote MCP**.
2. Add a server with URL `https://foundations.tensegrity.works/mcp`.
3. Complete OAuth when prompted.
4. Confirm tools list, then try the smoke calls below.

Official Registry / `@mcp` discovery may land later; custom URL works without it.

## Verify the connection

After the host shows the server as connected:

1. **List element kinds** (`elements_kinds`) — free (0 credits); returns kind names.
2. **Search elements** (`elements_search`) — e.g. query `button` or `heatmap`; returns briefs only.
3. **Get element specs** (`elements_get`) — pass one slug from search, or `terms` for a batch of up to 12.
4. **List persona roster** (`personas_roster`) — account session; returns roster briefs.
5. **Council guide** (`councils_run_guide`) — read this before the first `councils_run_submit`. Submit stores a run you already wrote. The server does not score it.

You should see human-readable tool **titles**. Operator tools (publish, stage, blog write, spells, research) should not appear.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Auth / redirect error | Confirm the URL is exactly `/mcp` (not `/mcp/elements/search` or `/mcp/start`). |
| Server connected, no tools | Disable and re-enable the server; sign out of Foundations in the browser and reconnect. |
| Sign-in page error | Use the full account email as username if using an access code; allow popups/cookies for `auth.tensegrity.works`. |
| Stuck on the wrong Google / Foundations account | On Connect Foundations, click **Use a different account**. That signs you out of Foundations and returns you to the sign-in form (Google account picker or access code). |
| Search works, get forbidden | Account tier may block that slug; Starter/Pro vs Max. Request a higher plan or try another element. |
| Wrong product surface | Paying with a wallet against HTTP search is x402, not this MCP. Custom MCP always uses OAuth + credits. |

## Related links

- Product / waitlist: https://tensegrity.company/elements  
- API reference (x402 + account overview): https://foundations.tensegrity.works/docs  
- Personas API (signed-in): https://foundations.tensegrity.works/docs/personas  
- Privacy: https://tensegrity.company/privacy  
- Support: support@tensegrity.company  

## Coming later

- Cursor Marketplace install  
- Claude Connectors directory listing  
- Official MCP Registry / GitHub MCP discovery  

Until then, use this custom URL flow.
