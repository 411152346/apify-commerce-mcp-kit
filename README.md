# Apify Commerce & Social MCP Kit — Pinterest & Yahoo! Auctions Japan

Connect **Claude Code, Claude Desktop, Cursor, VS Code, Windsurf, n8n, and autonomous AI agents** to two high-speed, zero-login, Pay-Per-Event (PPE) web data Actors hosted on Apify:

1. **[Pinterest Search, Pins & Boards Scraper](https://apify.com/safeagent-labs/pinterest-search-pins-boards-scraper)** — Pure-HTTP Pin Search, Board Search, Board Feeds, Pin Details, User Profiles & Keyword Autocomplete (**$0.35 / 1,000** pins, **$0.20 / 1,000** keyword ideas, **$0** on empty/404).
2. **[Yahoo! Auctions Japan Scraper (ヤフオク・Yahoo!オークション)](https://apify.com/safeagent-labs/yahoo-auctions-japan-scraper)** — Bilingual EN/JP active listings, closed sold-price comps (落札相場), full item details, and automatic JPY `MARKET_SUMMARY` (**$0.45 / 1,000** listings, **$1.20 / 1,000** details, **$0** on empty/404).

---

## 1-Click MCP Install (Cursor & VS Code)

[![Install MCP Server in Cursor](https://img.shields.io/badge/Cursor-Install%20MCP%20Server-000000?style=for-the-badge&logo=cursor&logoColor=white)](cursor://anysphere.cursor-deeplink/mcp/install?name=apify-commerce-mcp&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP3Rvb2xzPXNhZmVhZ2VudC1sYWJzL3BpbnRlcmVzdC1zZWFyY2gtcGlucy1ib2FyZHMtc2NyYXBlcixzYWZlYWdlbnQtbGFicy95YWhvby1hdWN0aW9ucy1qYXBhbi1zY3JhcGVyIn0%3D)
[![Install MCP Server in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP%20Server-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](vscode:mcp/install?%7B%22name%22%3A%22apify-commerce-mcp%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dsafeagent-labs%2Fpinterest-search-pins-boards-scraper%2Csafeagent-labs%2Fyahoo-auctions-japan-scraper%22%7D)

### Hosted Apify MCP Endpoint

```text
https://mcp.apify.com/?tools=safeagent-labs/pinterest-search-pins-boards-scraper,safeagent-labs/yahoo-auctions-japan-scraper
```

### Claude Code CLI (1 command)

```bash
claude mcp add --transport http apify-commerce-mcp \
  "https://mcp.apify.com/?tools=safeagent-labs/pinterest-search-pins-boards-scraper,safeagent-labs/yahoo-auctions-japan-scraper" \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Claude Desktop / Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "apify-commerce-mcp": {
      "url": "https://mcp.apify.com/?tools=safeagent-labs/pinterest-search-pins-boards-scraper,safeagent-labs/yahoo-auctions-japan-scraper",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## Autonomous AI Agents & x402 USDC Payments (Apify AGI)

Both Actors are **100% Pay-Per-Event (PPE)** with typed JSON Schema `dataset_schema.json` field descriptions so AI agents inspect exact output fields before invoking a run.

Autonomous agents can discover and pay per run directly via **Apify MCP** or **Apify Agent General Interface (AGI) / x402 USDC** (`https://agi.apify.com`) without pre-funded monthly rentals.

---

## Direct REST API Quickstart (Zero-Config `{}`)

Both Actors support zero-config runs out of the box—pass `{}` or customize keywords and filters:

```bash
# 1. Pinterest Search + Keyword Autocomplete
curl -X POST "https://api.apify.com/v2/acts/safeagent-labs~pinterest-search-pins-boards-scraper/run-sync-get-dataset-items?memory=256" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchKeywords": ["minimalist desk setup"], "maxItemsPerQuery": 25, "includeKeywordSuggestions": true}'

# 2. Yahoo! Auctions Japan Active + Sold Comps (ヤフオク出品中＋落札相場)
curl -X POST "https://api.apify.com/v2/acts/safeagent-labs~yahoo-auctions-japan-scraper/run-sync-get-dataset-items?memory=256" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchKeywords": ["seiko vintage", "ポケモンカード リザードン"], "mode": "both", "maxItemsPerQuery": 20}'
```

---

## Benchmark vs. Legacy Store Scrapers

| Capability | Apify Commerce MCP Kit (PPE) | Typical Legacy Scrapers |
|---|---|---|
| **Pinterest Pin & Board Search** | **$0.35 / 1K** (Pure HTTP, 256 MB RAM, ~3s) | $2.00 – $3.99 / 1K (+ start fees) |
| **Pinterest Keyword Autocomplete** | **Built-in ($0.20 / 1K)** | Separate $1.00 / 1K Actor |
| **Yahoo! Auctions JP Active + Sold Comps** | **$0.45 / 1K** (Bilingual EN/JP + JPY `MARKET_SUMMARY`) | $4.00 – $4.50 / 1K (EN-only) |
| **Yahoo! Auctions JP Item Detail Page** | **$1.20 / 1K** (HD gallery, watch count, seller rating) | $8.00 / 1K |
| **Empty / 404 Handling** | **$0 charged, `FAILED = 0`** | Fails run or bills start fee |
| **Zero-Config Start** | **`{}` returns live results immediately** | Requires cookies or custom URLs |

---

## Ready-to-Import n8n Automation Workflows

Drop either JSON template directly into n8n (**Workflows -> Import from File**), add your `Authorization: Bearer <APIFY_TOKEN>` HTTP Header Auth credential, and activate:

- [`n8n/n8n-pinterest-trend-monitor.json`](./n8n/n8n-pinterest-trend-monitor.json) — Daily Pinterest visual trend & autocomplete SEO keyword digest to Slack.
- [`n8n/n8n-yahoo-auctions-jp-sold-comps-alert.json`](./n8n/n8n-yahoo-auctions-jp-sold-comps-alert.json) — Automated 2-hour Yahoo! Auctions Japan sold-comps arbitrage deal sniper (alerts when active listings are >= 30% below median recent sold JPY price).

---

## Example Prompts for Claude & Cursor

- *"Search Pinterest for `japandi living room`, summarize the top 15 pins with image URLs and creator follower counts, and list 10 autocomplete keyword suggestions."*
- *"Fetch active listings and recent sold comps on Yahoo! Auctions Japan for `セイコー 6619` and `ポケモンカード リザードン`, calculate the median JPY hammer price, and flag active auctions priced at least 30% below median."*

---

## License

MIT License — see [`LICENSE`](./LICENSE).
