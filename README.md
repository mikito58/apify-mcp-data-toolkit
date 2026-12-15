# SlothTechLabs Open Data & Remote MCP Toolkit

[![MCP Compatible](https://img.shields.io/badge/MCP-Streamable%20HTTP-6366f1)](https://modelcontextprotocol.io)
[![Apify Store](https://img.shields.io/badge/Apify-32%20Public%20Actors-00C875)](https://apify.com/slothtechlabs)
[![Direct MCP](https://img.shields.io/badge/Direct%20%2Fmcp%20Servers-28%20Live-2563eb)](#full-catalog-all-32-public-actors)
[![Zero Start Fee](https://img.shields.io/badge/%240%20Start%20Fee-10%20Actors-10b981)](#flagship-remote-mcp-servers--apis)

Production-ready **Remote MCP Servers (`/mcp`)** and **Real-Time REST/Batch Data APIs** covering **32 live public Apify Actors** for **Claude Desktop, Cursor, Windsurf, n8n, Make, and Python/TypeScript AI agents** — with **zero login, zero cookies, zero local server maintenance**, and transparent pay-per-event pricing covered by Apify's free `$5/month` starter credit.

> Auto-synced directly from live Apify Store metadata so endpoints, titles, and Gold+ rates always match production.

---

## Flagship Remote MCP Servers & APIs

| Tool | Use Case | Apify Store | Remote MCP Endpoint (`/mcp`) | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **App Store Rankings Scraper** | iOS & Google Play Top Charts | [Store Page](https://apify.com/slothtechlabs/ios-android-app-rankings-scraper) | `https://mcp.apify.com?tools=slothtechlabs/ios-android-app-rankings-scraper` | **`$1.00/1K`** (`$0` start fee) |
| **ASO Keyword Rank Tracker** | App Store & Google Play Research | [Store Page](https://apify.com/slothtechlabs/aso-keyword-rank-tracker) | `https://mcp.apify.com?tools=slothtechlabs/aso-keyword-rank-tracker` | **`$1.00/1K`** (`$0` start fee) |
| **Instagram Profile Scraper** | Bio Email, Followers & Reels | [Store Page](https://apify.com/slothtechlabs/instagram-profile-scraper-audit) | `https://slothtechlabs--instagram-profile-scraper-audit.apify.actor/mcp` | **`$0.95/1K`** (`$0` start fee) |
| **Yahoo Finance Scraper** | Options Chain, Financials & Stocks | [Store Page](https://apify.com/slothtechlabs/yahoo-finance-options-financials-scraper) | `https://slothtechlabs--yahoo-finance-options-financials-scraper.apify.actor/mcp` | **`$0.60/1K`** (`$0` start fee) |
| **Airbnb Pricing Scraper** | Nightly Rates, Comps | [Store Page](https://apify.com/slothtechlabs/airbnb-pricing-occupancy-mcp) | `https://slothtechlabs--airbnb-pricing-occupancy-mcp.apify.actor/mcp` | **`$0.50/1K`** (`$0` start fee) |
| **Shopify Store Scraper** | Products, Price & Reviews | [Store Page](https://apify.com/slothtechlabs/shopify-products-pricing-reviews-mcp) | `https://slothtechlabs--shopify-products-pricing-reviews-mcp.apify.actor/mcp` | **`$0.35/1K`** (`$0` start fee) |
| **Threads Posts & Search Scraper** | Brand Monitor (No Login) | [Store Page](https://apify.com/slothtechlabs/threads-keyword-brand-monitor) | `https://slothtechlabs--threads-keyword-brand-monitor.apify.actor/mcp` | `$1.25/1K` |
| **Instagram Posts Scraper** | Profile Captions & Likes (No Login) | [Store Page](https://apify.com/slothtechlabs/instagram-posts-caption-monitor) | `https://slothtechlabs--instagram-posts-caption-monitor.apify.actor/mcp` | `$1.10/1K` |
| **Instagram Reels Scraper** | Views, Likes & Viral Analytics | [Store Page](https://apify.com/slothtechlabs/instagram-reels-analytics-monitor) | `https://slothtechlabs--instagram-reels-analytics-monitor.apify.actor/mcp` | `$0.98/1K` |
| **Google Flights Scraper** | Price Tracker, Fare Matrix & Alerts | [Store Page](https://apify.com/slothtechlabs/google-flights-fare-matrix-tracker) | `https://slothtechlabs--google-flights-fare-matrix-tracker.apify.actor/mcp` | `$0.70/1K` |

Jump to the [full 32-Actor categorized catalog](#full-catalog-all-32-public-actors) or browse all live listings at [apify.com/slothtechlabs](https://apify.com/slothtechlabs).

---

## Quick Start: Connect to Claude Desktop, Cursor, or Windsurf

### Option A: Single Unified Endpoint (10 Flagship Tools at Once)

Paste into your `mcp.json` / `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "slothtechlabs-data-toolkit": {
      "type": "streamable-http",
      "url": "https://mcp.apify.com?tools=slothtechlabs/ios-android-app-rankings-scraper,slothtechlabs/aso-keyword-rank-tracker,slothtechlabs/instagram-profile-scraper-audit,slothtechlabs/yahoo-finance-options-financials-scraper,slothtechlabs/airbnb-pricing-occupancy-mcp,slothtechlabs/shopify-products-pricing-reviews-mcp,slothtechlabs/threads-keyword-brand-monitor,slothtechlabs/instagram-posts-caption-monitor,slothtechlabs/google-flights-fare-matrix-tracker,slothtechlabs/espn-sports-rankings-odds",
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
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "yahoo-finance-options": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--yahoo-finance-options-financials-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "airbnb-pricing": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--airbnb-pricing-occupancy-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "shopify-store-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--shopify-products-pricing-reviews-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

<details><summary><strong>All 28 direct Multi-Tenant <code>/mcp</code> server URLs (click to expand)</strong></summary>

```json
{
  "mcpServers": {
    "academic-research-literature-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--academic-research-literature-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "airbnb-pricing": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--airbnb-pricing-occupancy-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "aliexpress-products-sales-scraper-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--aliexpress-products-sales-scraper-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "app-store-google-play-app-details-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--app-store-google-play-app-details-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "app-store-google-play-review-monitor": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--app-store-google-play-review-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "craigslist-multi-city": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--craigslist-multi-city-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "espn-sports-odds": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--espn-sports-rankings-odds.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "google-flights-tracker": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--google-flights-fare-matrix-tracker.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "google-news-realtime-monitor-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--google-news-realtime-monitor-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "google-patents-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--google-patents-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "instagram-posts-monitor": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--instagram-posts-caption-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "instagram-profile-audit": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--instagram-profile-scraper-audit.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "instagram-reels-analytics": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--instagram-reels-analytics-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "linkedin-jobs-scraper-alerts-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--linkedin-jobs-scraper-alerts-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "music-podcast-charts": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--music-podcast-charts-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "pinterest-scraper-pins-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--pinterest-scraper-pins-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "seek-jobs-au-nz": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--seek-jobs-scraper-au-nz.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "shopify-store-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--shopify-products-pricing-reviews-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "tech-stack-shadow-saas-dmarc-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--tech-stack-shadow-saas-dmarc-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "telegram-channel-scraper-delta-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--telegram-channel-scraper-delta-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "threads-brand-monitor": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--threads-keyword-brand-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "threads-replies-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--threads-replies-comments-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "tiktok-profile-email-leads-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--tiktok-profile-email-leads-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "yahoo-finance-options": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--yahoo-finance-options-financials-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "yc-startups-sec-funding-mcp": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--yc-startups-sec-funding-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "youtube-channel-analytics-scraper": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--youtube-channel-analytics-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "youtube-comments-scraper-monitor": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--youtube-comments-scraper-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "youtube-search-harvester": {
      "type": "streamable-http",
      "url": "https://slothtechlabs--youtube-search-harvester.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

</details>

> Get a free Apify API token (includes `$5/month` free credit) at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

---

## Full Catalog: All 32 Public Actors

### 📱 App Store, Google Play & ASO Intelligence (4)

| Tool | Highlights | Store | Remote MCP / API | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **App Store Rankings Scraper** | iOS & Google Play Top Charts | [Open](https://apify.com/slothtechlabs/ios-android-app-rankings-scraper) | `https://mcp.apify.com?tools=slothtechlabs/ios-android-app-rankings-scraper` | **`$1.00/1K`** (`$0` start fee) |
| **ASO Keyword Rank Tracker** | App Store & Google Play Research | [Open](https://apify.com/slothtechlabs/aso-keyword-rank-tracker) | `https://mcp.apify.com?tools=slothtechlabs/aso-keyword-rank-tracker` | **`$1.00/1K`** (`$0` start fee) |
| **App Store Details Scraper** | iOS & Google Play App Metadata | [Open](https://apify.com/slothtechlabs/app-store-google-play-app-details-scraper) | `https://slothtechlabs--app-store-google-play-app-details-scraper.apify.actor/mcp` | `$1.40/1K` |
| **App Store Reviews Scraper** | Google Play & iOS Sentiment API | [Open](https://apify.com/slothtechlabs/app-store-google-play-review-monitor) | `https://slothtechlabs--app-store-google-play-review-monitor.apify.actor/mcp` | `$0.32/1K` |

### 📸 Social Media, Creators & Video Analytics (12)

| Tool | Highlights | Store | Remote MCP / API | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **YouTube Comments Scraper** | Replies, Sentiment & Delta Monitor | [Open](https://apify.com/slothtechlabs/youtube-comments-scraper-monitor) | `https://slothtechlabs--youtube-comments-scraper-monitor.apify.actor/mcp` | **`$0.20/1K`** (`$0` start fee) |
| **Instagram Profile Scraper** | Bio Email, Followers & Reels | [Open](https://apify.com/slothtechlabs/instagram-profile-scraper-audit) | `https://slothtechlabs--instagram-profile-scraper-audit.apify.actor/mcp` | **`$0.95/1K`** (`$0` start fee) |
| **YouTube Search Scraper** | Videos, Channels & Keyword Trends | [Open](https://apify.com/slothtechlabs/youtube-search-harvester) | `https://slothtechlabs--youtube-search-harvester.apify.actor/mcp` | **`$0.35/1K`** (`$0` start fee) |
| **Instagram Posts Scraper** | Profile Captions & Likes (No Login) | [Open](https://apify.com/slothtechlabs/instagram-posts-caption-monitor) | `https://slothtechlabs--instagram-posts-caption-monitor.apify.actor/mcp` | `$1.10/1K` |
| **Instagram Reels Scraper** | Views, Likes & Viral Analytics | [Open](https://apify.com/slothtechlabs/instagram-reels-analytics-monitor) | `https://slothtechlabs--instagram-reels-analytics-monitor.apify.actor/mcp` | `$0.98/1K` |
| **Music & Podcast Charts Scraper** | Spotify, Apple & Shazam | [Open](https://apify.com/slothtechlabs/music-podcast-charts-scraper) | `https://slothtechlabs--music-podcast-charts-scraper.apify.actor/mcp` | `$1.30/1K` |
| **Pinterest Scraper** | Pins, Boards & Visual Search (No Login) | [Open](https://apify.com/slothtechlabs/pinterest-scraper-pins-mcp) | `https://slothtechlabs--pinterest-scraper-pins-mcp.apify.actor/mcp` | `$1.40/1K` |
| **Telegram Channel Scraper** | Public Posts & Messages (No Login) | [Open](https://apify.com/slothtechlabs/telegram-channel-scraper-delta-mcp) | `https://slothtechlabs--telegram-channel-scraper-delta-mcp.apify.actor/mcp` | `$0.80/1K` |
| **Threads Posts & Search Scraper** | Brand Monitor (No Login) | [Open](https://apify.com/slothtechlabs/threads-keyword-brand-monitor) | `https://slothtechlabs--threads-keyword-brand-monitor.apify.actor/mcp` | `$1.25/1K` |
| **Threads Replies & Comments** | Nested Post Scraper (No Login) | [Open](https://apify.com/slothtechlabs/threads-replies-comments-scraper) | `https://slothtechlabs--threads-replies-comments-scraper.apify.actor/mcp` | `$1.54/1K` |
| **TikTok Profile Scraper** | Bio Email & Creator Leads Finder | [Open](https://apify.com/slothtechlabs/tiktok-profile-email-leads-mcp) | `https://slothtechlabs--tiktok-profile-email-leads-mcp.apify.actor/mcp` | `$1.40/1K` |
| **YouTube Channel Scraper** | Video Analytics & Viral Outliers | [Open](https://apify.com/slothtechlabs/youtube-channel-analytics-scraper) | `https://slothtechlabs--youtube-channel-analytics-scraper.apify.actor/mcp` | `$0.60/1K` |

### 💹 Finance, Travel & Real Estate Data (3)

| Tool | Highlights | Store | Remote MCP / API | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **Airbnb Pricing Scraper** | Nightly Rates, Comps | [Open](https://apify.com/slothtechlabs/airbnb-pricing-occupancy-mcp) | `https://slothtechlabs--airbnb-pricing-occupancy-mcp.apify.actor/mcp` | **`$0.50/1K`** (`$0` start fee) |
| **Yahoo Finance Scraper** | Options Chain, Financials & Stocks | [Open](https://apify.com/slothtechlabs/yahoo-finance-options-financials-scraper) | `https://slothtechlabs--yahoo-finance-options-financials-scraper.apify.actor/mcp` | **`$0.60/1K`** (`$0` start fee) |
| **Google Flights Scraper** | Price Tracker, Fare Matrix & Alerts | [Open](https://apify.com/slothtechlabs/google-flights-fare-matrix-tracker) | `https://slothtechlabs--google-flights-fare-matrix-tracker.apify.actor/mcp` | `$0.70/1K` |

### 🛒 E-Commerce & Classifieds Intelligence (3)

| Tool | Highlights | Store | Remote MCP / API | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **Shopify Store Scraper** | Products, Price & Reviews | [Open](https://apify.com/slothtechlabs/shopify-products-pricing-reviews-mcp) | `https://slothtechlabs--shopify-products-pricing-reviews-mcp.apify.actor/mcp` | **`$0.35/1K`** (`$0` start fee) |
| **AliExpress Products Scraper** | Sales, Prices & Seller Data | [Open](https://apify.com/slothtechlabs/aliexpress-products-sales-scraper-mcp) | `https://slothtechlabs--aliexpress-products-sales-scraper-mcp.apify.actor/mcp` | `$1.40/1K` |
| **Craigslist Multi-City Scraper** | Listings, Cars & Housing | [Open](https://apify.com/slothtechlabs/craigslist-multi-city-scraper) | `https://slothtechlabs--craigslist-multi-city-scraper.apify.actor/mcp` | `$1.00/1K` |

### 💼 B2B Leads, Jobs & Startup Intelligence (6)

| Tool | Highlights | Store | Remote MCP / API | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **LinkedIn Profile Scraper** | Email Finder & Leads (No Login) | [Open](https://apify.com/slothtechlabs/linkedin-email-finder-profile-scraper-no-login) | REST / Batch API *(BYOK Single-Tenant)* | **`$3.50/1K`** (`$0` start fee) |
| **Google Maps Email Scraper** | Business Leads & Phone Extractor | [Open](https://apify.com/slothtechlabs/google-maps-lead-extractor) | `https://mcp.apify.com?tools=slothtechlabs/google-maps-lead-extractor` | **`$2.90/1K`** (`$0` start fee) |
| **LinkedIn Jobs Scraper** | Remote Alerts, Salary & No Login | [Open](https://apify.com/slothtechlabs/linkedin-jobs-scraper-alerts-mcp) | `https://slothtechlabs--linkedin-jobs-scraper-alerts-mcp.apify.actor/mcp` | `$0.68/1K` |
| **SEEK Jobs Scraper** | Australia & New Zealand Salary Alerts | [Open](https://apify.com/slothtechlabs/seek-jobs-scraper-au-nz) | `https://slothtechlabs--seek-jobs-scraper-au-nz.apify.actor/mcp` | `$0.90/1K` |
| **Tech Stack Detector** | Website Technologies, DNS & DMARC API | [Open](https://apify.com/slothtechlabs/tech-stack-shadow-saas-dmarc-mcp) | `https://slothtechlabs--tech-stack-shadow-saas-dmarc-mcp.apify.actor/mcp` | `$1.35/1K` |
| **Y Combinator Scraper** | YC Startups, Founders & SEC Funding | [Open](https://apify.com/slothtechlabs/yc-startups-sec-funding-mcp) | `https://slothtechlabs--yc-startups-sec-funding-mcp.apify.actor/mcp` | `$1.00/1K` |

### 📰 News, Sports, Patents & Academic Research (4)

| Tool | Highlights | Store | Remote MCP / API | Starting Rate (Gold+) |
| :--- | :--- | :--- | :--- | :---: |
| **Academic Papers Scraper** | arXiv, OpenAlex, PubMed & DOIs | [Open](https://apify.com/slothtechlabs/academic-research-literature-mcp) | `https://slothtechlabs--academic-research-literature-mcp.apify.actor/mcp` | `$2.00/1K` |
| **ESPN Sports Scraper** | Rankings, Standings, Tennis & Odds | [Open](https://apify.com/slothtechlabs/espn-sports-rankings-odds) | `https://slothtechlabs--espn-sports-rankings-odds.apify.actor/mcp` | `$1.60/1K` |
| **Google News Scraper** | Real-Time Articles with Decoded URLs | [Open](https://apify.com/slothtechlabs/google-news-realtime-monitor-mcp) | `https://slothtechlabs--google-news-realtime-monitor-mcp.apify.actor/mcp` | `$1.60/1K` |
| **Google Patents Scraper** | USPTO Prior Art, Claims & Citations | [Open](https://apify.com/slothtechlabs/google-patents-scraper) | `https://slothtechlabs--google-patents-scraper.apify.actor/mcp` | `$1.20/1K` |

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
