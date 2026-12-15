# SSOM Link MCP Server

**Link tracking, bio pages, and click analytics inside your AI assistant.**
Connect Claude, ChatGPT, Cursor, Codex, or Gemini to [SSOM Link](https://link.ssom.co.kr/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=dec_global_100) over the Model Context Protocol and create tracking links, read click analytics, and build bio pages by asking in plain language.

- **Remote MCP endpoint:** `https://link.ssom.co.kr/mcp` (Streamable HTTP, OAuth 2.1)
- **No install, no npm package, no API SDK.** Add one URL.
- **Free plan:** 100 active tracking links, 5,000 tracked clicks per month, ad-free redirects (no interstitial, no monetized short-link page), 7-day analytics window.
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

23 tools, each returning server-computed numbers (no estimates).

| Tool | What it does |
| --- | --- |
| `create_tracking_link` | Create a tracking short link; UTM parameters are merged from channel/medium |
| `bulk_create` | Create one tracking link per channel for a campaign (up to 6 channels) |
| `list_links` | List your links with clicks, unique visitors, and today's clicks |
| `toggle_link` | Activate or deactivate a link (inactive links answer 410 and record no hits) |
| `get_qr_svg` | Return a QR code for a short link as SVG text |
| `get_analytics_summary` | Totals, today, unique, device/channel mix, daily trend, top 5 links |
| `get_link_analytics` | Per-link detail: daily, hour of day, device, OS, browser, referrer domain |
| `channel_breakdown` | Clicks and unique visitors by channel with period-over-period change |
| `compare_periods` | This period vs the previous one, per channel and per link |
| `top_performers` | Ranked links for a period with previous-period deltas |
| `write_report` | Markdown client-ready report: summary → channel table → top links → next actions |
| `export_csv` | Raw aggregates as CSV (`by day`, `by link`, `by channel`) — paid plans |
| `get_data_range` | Earliest/latest day with data, plus the retention limit for your plan |
| `list_groups` / `get_group_stats` | Custom link groups (per platform or project) and their stats — Starter plan and up |
| `list_bio_pages` | Bio pages with slug, public URL, publish state, block count |
| `get_bio_page` | One bio page: settings and every block with its public state and clicks |
| `update_bio_page` | Update title, bio (max 280 chars), theme, design preset, visibility |
| `add_bio_block` / `update_bio_block` | Add or edit link, SNS, text, image, divider, spacer, collection blocks |
| `delete_bio_block` / `reorder_bio_blocks` | Archive or delete a block, or save a new block order |
| `get_bio_stats` | Page views, per-block clicks, CTR, and referrer summary for a bio page |

Tool schemas are also available live:

```bash
curl -s https://link.ssom.co.kr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' \
  -H "Authorization: Bearer <MCP_TOKEN>"
```

> Tool titles and descriptions are currently written in Korean; the JSON schemas, field names, and responses are language-neutral (`snake_case` fields, ISO dates, numeric values).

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

| | Free | Starter and up |
| --- | --- | --- |
| Active tracking links | 100 | 300+ |
| Tracked clicks | 5,000 / month | Higher limits |
| Analytics window | Last 7 days | Longer retention |
| CSV export, link groups | — | ✓ |
| Ads on the redirect page | None — redirects are plain 301/302, no interstitial | None |

Sign up: <https://link.ssom.co.kr/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=dec_global_100>
Demo without an account: <https://link.ssom.co.kr/demo>

---

## Registry metadata

`server.json` in this repository is the metadata used for the official MCP Registry ([`io.github.seogwang0701-creator/ssom-link`](https://registry.modelcontextprotocol.io)).

## License

MIT — see [LICENSE](LICENSE).
