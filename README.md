# Foundations MCP

Public install package for the **Foundations** remote MCP server (plugin id `foundations`).

- **MCP URL:** https://foundations.tensegrity.works/mcp
- **MCP serverInfo.name:** `foundations`
- **Product / waitlist:** https://tensegrity.company/elements
- **Docs:** https://foundations.tensegrity.works/docs
- **Privacy:** https://tensegrity.company/privacy
- **Terms:** https://tensegrity.company/terms
- **Support:** support@tensegrity.company

This repository is the free plugin / registry metadata for the platform account MCP. The Worker stays private. Access requires a Foundations account (OAuth via https://auth.tensegrity.works). The tool list matches `packages/api-contract` in `tensegrity-platform`: public Elements tools and account Personas / council tools. Operator tools are not in this install.

`tooling/mcp-marketplace-sync/install/` in `tensegrity-platform` is the authoring source. The sibling checkout is no longer edited.

**Publisher (marketplaces):** GitHub org [`Tensegrity-Systems`](https://github.com/Tensegrity-Systems). Canonical repo: https://github.com/Tensegrity-Systems/foundations-mcp (GitLab staging mirror may still use the older project path).

## What you get

Cursor / Agent plugin that points at the remote MCP endpoint, plus `server.json` for the official MCP Registry.

Tools on the account MCP:

- Elements (public): `elements_kinds`, `elements_list`, `elements_search`, `elements_get`, `elements_index`, `elements_glyph`, `elements_machine`, `elements_compositions_search`, `elements_compositions_get`
- Personas and councils (account): `personas_roster`, `personas_get`, `councils_run_guide`, `councils_run_submit`, `personas_findings_list`, `personas_findings_resolve`

`councils_run_submit` stores a run the caller already wrote. The server does not deliberate. Publish, stage, restore, blog write, `spells_*`, `franchises_*`, and `research_*` are operator tools and are not part of this package.

## Install (custom MCP)

**Guide:** [docs/connect-custom-mcp.md](docs/connect-custom-mcp.md) — Cursor, Claude, and VS Code via remote URL + OAuth.

Quick Cursor `mcp.json`:

```json
{
  "mcpServers": {
    "foundations": {
      "url": "https://foundations.tensegrity.works/mcp"
    }
  }
}
```

1. Add the server (or load this repo as a local plugin).
2. Complete OAuth when the host prompts for Foundations sign-in.
3. Request access at https://tensegrity.company/elements if you do not have an account.

Marketplace / directory one-click install will be documented when those listings are live.

## Official MCP Registry

`server.json` declares a remote Streamable HTTP server. Registry name:

```text
works.tensegrity/foundations
```

Latest published version is 1.3.0 (2026-12-16). `works.tensegrity/foundations-elements` is `deleted` on the registry. Do not publish that name again.

## Privacy

Foundations account sign-in and MCP usage are covered by the company privacy policy:

https://tensegrity.company/privacy

This install package does not collect data on its own; it only points clients at the remote MCP URL. Support: support@tensegrity.company.

## License

MIT for this install package. Foundations Elements content and API remain proprietary; see https://tensegrity.company/terms and https://foundations.tensegrity.works/terms.

## Channel note

Paid HTTP (x402) lookups use `GET /mcp/elements/search`. That is a separate agent-catalog path, not this IDE MCP plugin.
