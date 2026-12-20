# SSOM Link MCP Server

[![M8ven Score](https://m8ven.ai/badge/mcp/seogwang0701-creator-ssom-link-mcp-w3x7zd?v=25df26dba65932a72c889a39e0247144)](https://m8ven.ai/mcp/seogwang0701-creator-ssom-link-mcp-w3x7zd?s=readme)

**Link tracking, bio pages, and click analytics inside your AI assistant.**
Connect Claude, ChatGPT, Cursor, Codex, or Gemini to [SSOM Link](https://link.ssom.co.kr/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=dec_global_100) over the Model Context Protocol and create tracking links, read click analytics, and build bio pages by asking in plain language.

- **Remote MCP endpoint:** `https://link.ssom.co.kr/mcp` (Streamable HTTP, OAuth 2.1)
- **No install, no npm package, no API SDK.** Add one URL.
- **Free plan:** 100 stored tracking links, 5,000 tracked clicks per month, ad-free redirects (no interstitial, no monetized short-link page), 7-day analytics window. Over MCP the free plan can read: `list_links`, `get_link_analytics`, `get_analytics_summary`, `channel_breakdown` and `get_data_range`, for the last 7 days. Creating or editing links, 30-day trends, comparisons, reports, bio tools and CSV need Starter or higher.
- **Try before signing up:** <https://link.ssom.co.kr/demo>

---

## Connect in one command

### Claude Code

```bash
claude mcp add --transport http ssom-link https://link.ssom.co.kr/mcp
```

Then run `/mcp` in Claude Code and finish the browser sign-in for SSOM Link.

### Gemini CLI

```bash
gemini mcp add --transport http ssom-link https://link.ssom.co.kr/mcp
```

### Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.ssom-link]
url = "https://link.ssom.co.kr/mcp"
```

### Cursor — `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project)

```json
{
  "mcpServers": {
    "ssom-link": {
      "url": "https://link.ssom.co.kr/mcp"
    }
  }
}
```

### Claude Desktop

Remote servers are added as a connector: **Settings → Connectors → Add custom connector**, name `SSOM Link`, URL `https://link.ssom.co.kr/mcp`.

If your desktop client only speaks stdio, bridge it with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) — see [`examples/claude-desktop-config.json`](examples/claude-desktop-config.json):

```json
{
  "mcpServers": {
    "ssom-link": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://link.ssom.co.kr/mcp"]
    }
  }
}
```

### ChatGPT

**Settings → Connectors → Advanced → Developer mode → Add custom connector**, URL `https://link.ssom.co.kr/mcp`. The OAuth sign-in page opens on first use.

---

## Authentication

The endpoint uses **OAuth 2.1** with dynamic client registration and PKCE, so AI apps that support remote MCP connectors sign in on their own:

| Metadata | URL |
| --- | --- |
| Protected resource | `https://link.ssom.co.kr/.well-known/oauth-protected-resource` |
| Authorization server | `https://link.ssom.co.kr/.well-known/oauth-authorization-server` |

Scopes: `links:read`, `analytics:read`, `links:write`.

For clients that cannot run the OAuth flow, create a static token in the SSOM Link dashboard under **Settings → AI integration (MCP)** and send it as a header:

```http
Authorization: Bearer <MCP_TOKEN>
```

---

## What the agent can do

23 tools, each returning server-computed numbers (no estimates). "Plan" is the lowest plan that can call the tool over MCP.

| Tool | What it does | Plan |
| --- | --- | --- |
| `create_tracking_link` | Create a tracking short link; UTM parameters are filled from channel and placement | Starter |
| `bulk_create` | Create one tracking link per channel for a campaign (1 to 6 channels) | Starter |
| `list_links` | List your links with clicks, unique visitors and today's clicks | Free |
| `toggle_link` | Turn a link on or off; with no `active` value it flips the current state (inactive links answer 410) | Starter |
| `get_qr_svg` | Return a QR code for a short link as SVG text | Starter |
| `get_analytics_summary` | Totals, today, unique visitors, device and channel mix, daily trend, top links (7 or 30 days; Free: 7 days) | Free |
| `get_link_analytics` | One link in detail: destination URL, daily, hour of day, device, OS, browser, referrer domain, recent clicks (7 or 30 days; Free: 7 days) | Free |
| `compare_periods` | This period against the previous one (7 or 30 days), for one link or all links, per channel | Starter |
| `channel_breakdown` | Clicks and unique visitors by channel with change from the previous period (1 to 90 days; Free: up to 7) | Free |
| `top_performers` | Ranked links for a period with previous-period change (1 to 90 days) | Starter |
| `write_report` | Markdown report: summary, channel table, top links, next actions (1 to 90 days) | Starter |
| `export_csv` | Raw aggregates as CSV, by day, link or channel (1 to 90 days) | Plus |
| `get_data_range` | Earliest and latest day with data, plus your plan's retention limit | Free |
| `list_groups` | Your link groups (per platform or project) with link count, clicks and unique visitors | Starter |
| `get_group_stats` | Clicks and unique visitors for one link group (1 to 365 days) | Starter |
| `list_bio_pages` | Bio pages with slug, public URL, publish state and block count | Starter |
| `get_bio_page` | One bio page: settings and every block with its public state and clicks | Starter |
| `update_bio_page` | Update title, bio (max 280 characters), theme, design preset and visibility | Starter |
| `add_bio_block` | Add a link, SNS, text, image, divider, spacer or collection block; supports a fixed number and a sold-out badge | Starter |
| `update_bio_block` | Edit fields of one existing block | Starter |
| `delete_bio_block` | Delete a block permanently (there is no archive or undo) | Starter |
| `reorder_bio_blocks` | Save a new block order | Starter |
| `get_bio_stats` | Page views, per-block clicks, CTR and referrer summary for a bio page (1 to 365 days) | Starter |

Tool schemas are also available live:

```bash
curl -s https://link.ssom.co.kr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' \
  -H "Authorization: Bearer <MCP_TOKEN>"
```

> Tool titles and descriptions are in English. The JSON schemas, field names and responses are language-neutral (`snake_case` fields, ISO dates, numeric values).

---

## Prompts that work well

- "Which channel drove the most clicks this week?"
- "Compare this week with last week and tell me which link lost traffic."
- "Create tracking links for today's post on X, LinkedIn, and Reddit — campaign `dec_launch`."
- "Write a short client report for the last 7 days and include the top three links."
- "My bio page has too many blocks at the top — move the video block down and reorder."
- "How many unique visitors did the link `launch-2026` get from mobile in the last 7 days?"

---

## Free plan and limits

| | Free | Starter | Plus | Pro |
| --- | --- | --- | --- | --- |
| Tracking links | 100 stored | 300 new / month | 1,500 new / month | 5,000 new / month |
| Tracked clicks | 5,000 / month | 25,000 / month | 100,000 / month | 500,000 / month |
| Analytics retention | 7 days | 30 days | 90 days | 365 days |
| MCP tools | 5 read tools, last 7 days | All except `export_csv` | All 23 | All 23 |
| Link groups | — | ✓ | ✓ | ✓ |
| CSV export | — | — | ✓ | ✓ |
| Ads on the redirect page | None (plain 301/302, no interstitial) | None | None | None |

Current prices: <https://link.ssom.co.kr/pricing?lang=en>

Sign up: <https://link.ssom.co.kr/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=dec_global_100>
Demo without an account: <https://link.ssom.co.kr/demo>

---

## Registry metadata

`server.json` in this repository is the metadata used for the official MCP Registry ([`io.github.seogwang0701-creator/ssom-link`](https://registry.modelcontextprotocol.io)).

## License

MIT — see [LICENSE](LICENSE).
