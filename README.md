# SlothTechLabs Open Data & Remote MCP Toolkit

[![MCP Compatible](https://img.shields.io/badge/MCP-Streamable%20HTTP-6366f1)](https://modelcontextprotocol.io)
[![Apify Store](https://img.shields.io/badge/Apify-32%20Public%20Actors-00C875)](https://apify.com/slothtechlabs)
[![Zero Login](https://img.shields.io/badge/Auth-No%20Login%20%2F%20No%20Cookies-10b981)](#included-remote-mcp-servers--apis)

Production-ready **Remote MCP Servers (`/mcp`)** and **Real-Time REST/Batch Data APIs** for **Claude Desktop, Cursor, Windsurf, n8n, Make, and Python/TypeScript AI agents** — with **zero login, zero cookies, zero local server maintenance**, and transparent pay-per-event pricing covered by Apify's free `$5/month` starter credit.

---

## Included Remote MCP Servers & APIs

| Tool | Use Case | Apify Store | Remote MCP Endpoint (`/mcp`) | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **Instagram Profile & Bio Email Audit** | Creator followers, real bio/link emails, 12-post ER% & Reels views | [Store Page](https://apify.com/slothtechlabs/instagram-profile-scraper-audit) | `https://slothtechlabs--instagram-profile-scraper-audit.apify.actor/mcp` | **`$0.95/1K`** (`$0` start fee) |
| **Yahoo Finance Options & Financials** | Live options chains (calls/puts/IV/Max Pain), financials & screeners | [Store Page](https://apify.com/slothtechlabs/yahoo-finance-options-financials-scraper) | `https://slothtechlabs--yahoo-finance-options-financials-scraper.apify.actor/mcp` | **`$0.60/1K`** (`$0` start fee) |
| **Airbnb Pricing & Comps** | Nightly ADR comps, Superhost metrics & yield benchmarks | [Store Page](https://apify.com/slothtechlabs/airbnb-pricing-occupancy-mcp) | `https://slothtechlabs--airbnb-pricing-occupancy-mcp.apify.actor/mcp` | **`$0.50/1K`** (`$0` start fee) |
| **Shopify Store & Reviews** | Product catalogs, sale drops & Judge.me/Yotpo/Okendo/Loox reviews | [Store Page](https://apify.com/slothtechlabs/shopify-products-pricing-reviews-mcp) | `https://slothtechlabs--shopify-products-pricing-reviews-mcp.apify.actor/mcp` | **`$0.40/1K`** (`$0` start fee) |
| **App Store & Google Play Rankings** | Unified iOS & Android Top Free / Paid / Grossing charts | [Store Page](https://apify.com/slothtechlabs/ios-android-app-rankings-scraper) | `https://mcp.apify.com?tools=slothtechlabs/ios-android-app-rankings-scraper` | `$1.00/1K` (`$0` start fee) |
| **ASO Keyword Rank Tracker** | iOS & Google Play keyword rankings, autocomplete & difficulty | [Store Page](https://apify.com/slothtechlabs/aso-keyword-rank-tracker) | `https://mcp.apify.com?tools=slothtechlabs/aso-keyword-rank-tracker` | `$1.00/1K` |
| **ESPN Sports Rankings & Odds** | Live standings, Top 25 rankings, scores & sportsbook odds (15 leagues) | [Store Page](https://apify.com/slothtechlabs/espn-sports-rankings-odds) | `https://slothtechlabs--espn-sports-rankings-odds.apify.actor/mcp` | `$1.60/1K` |
| **SEEK Jobs (AU & NZ)** | Australia & New Zealand job listings with normalized AUD/NZD salaries | [Store Page](https://apify.com/slothtechlabs/seek-jobs-scraper-au-nz) | `https://slothtechlabs--seek-jobs-scraper-au-nz.apify.actor/mcp` | `$0.90/1K` |
| **Craigslist Multi-City** | Multi-city classifieds, price arbitrage & housing alerts | [Store Page](https://apify.com/slothtechlabs/craigslist-multi-city-scraper) | `https://slothtechlabs--craigslist-multi-city-scraper.apify.actor/mcp` | `$1.00/1K` |
| **Music & Podcast Charts** | Spotify & Apple Music / Podcasts global & country charts | [Store Page](https://apify.com/slothtechlabs/music-podcast-charts-scraper) | `https://slothtechlabs--music-podcast-charts-scraper.apify.actor/mcp` | `$1.30/1K` |

Browse all **32 public Actors** at [apify.com/slothtechlabs](https://apify.com/slothtechlabs).

---

## Quick Start: Connect to Claude Desktop, Cursor, or Windsurf

### Option A: Single Unified Endpoint (All 10 Flagship Tools at Once)

Paste into your `mcp.json` / `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "slothtechlabs-data-toolkit": {
      "type": "streamable-http",
      "url": "https://mcp.apify.com?tools=slothtechlabs/ios-android-app-rankings-scraper,slothtechlabs/aso-keyword-rank-tracker,slothtechlabs/instagram-profile-scraper-audit,slothtechlabs/yahoo-finance-options-financials-scraper,slothtechlabs/threads-keyword-brand-monitor,slothtechlabs/instagram-posts-caption-monitor,slothtechlabs/instagram-reels-analytics-monitor,slothtechlabs/google-flights-fare-matrix-tracker,slothtechlabs/espn-sports-rankings-odds,slothtechlabs/seek-jobs-scraper-au-nz",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Option B: Direct Per-Tool Streamable HTTP MCP Endpoints

```json
{
  "mcpServers": {
    "instagram-profile-audit": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--instagram-profile-scraper-audit.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "yahoo-finance-options": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--yahoo-finance-options-financials-scraper.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "airbnb-pricing": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--airbnb-pricing-occupancy-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "shopify-store-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--shopify-products-pricing-reviews-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

> Get a free Apify API token (includes `$5/month` free credit) at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

---

## Python REST / Batch API Quick Start

```python
import os
import requests

TOKEN = os.environ["APIFY_TOKEN"]

def run_actor(slug: str, payload: dict):
    url = f"https://api.apify.com/v2/acts/slothtechlabs~{slug}/run-sync-get-dataset-items"
    r = requests.post(url, params={"token": TOKEN}, json=payload, timeout=120)
    r.raise_for_status()
    return r.json()

# 1. Instagram creator bio emails & 12-post engagement audit ($0 start fee)
creators = run_actor("instagram-profile-scraper-audit", {
    "usernames": ["shopify", "duolingo", "zachking"],
    "enrichReelsMetrics": True,
    "extractBioLinkEmails": True,
})

# 2. Yahoo Finance live options chain, unusual sweeps & financials ($0 start fee)
options = run_actor("yahoo-finance-options-financials-scraper", {
    "tickers": ["AAPL", "NVDA", "SPY"],
    "dataMode": "all",
    "maxExpirationsPerTicker": 2,
    "maxRecords": 100,
})

# 3. Airbnb nightly rate comps ($0 start fee)
comps = run_actor("airbnb-pricing-occupancy-mcp", {
    "locations": ["Austin, TX"],
    "maxResults": 25,
})

# 4. Shopify store catalog & verified reviews ($0 start fee)
products = run_actor("shopify-products-pricing-reviews-mcp", {
    "storeUrls": ["https://www.allbirds.com"],
    "maxProductsPerStore": 25,
})
```

---

## Architecture & Guarantees

- **Zero Login / Zero Cookies**: Never risk personal social or marketplace accounts.
- **Zero-Persistence Privacy in MCP Mode**: Customer queries executed over `/mcp` return directly in the HTTP response without writing to shared cloud storage.
- **Flat CSV / JSON Ready**: Clean, deduplicated schemas built for Google Sheets, BigQuery, n8n, Clay, and LLM tool calls.
- **`$0` on Empty / Filtered Runs**: You are billed only for delivered, qualified records.

## License

MIT © [slothtechlabs](https://apify.com/slothtechlabs)
