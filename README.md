# Idealista Scraper: Idealista Scraper API for Python & Node.js (2026)

Get Idealista listings for Spain and Italy: price, size, rooms, photos, coordinates, description, and agency. No login needed. Export to JSON, CSV, or Excel.

**[▶ Try the Idealista Scraper free on Scrapely](https://scrape.ly/store/roamandroof/idealista-scraper)** · [Compare Scrapely vs other scraping tools](https://scrape.ly/compare)

This repository shows how to scrape Idealista data with the [Idealista Scraper](https://scrape.ly/store/roamandroof/idealista-scraper) using the official
**Scrapely SDKs for JavaScript and Python**. You pass the input, Scrapely runs the idealista scraper in the cloud
(proxies, retries, browser and scaling included) and returns clean, structured data as JSON, CSV or Excel.
No scraper code to maintain and no blocked requests to debug.

## Why use this Idealista scraper

- **No-code or API:** run it from the [Scrapely Store](https://scrape.ly/store/roamandroof/idealista-scraper) or from your code with the SDK.
- **Structured idealista data:** ready-to-use fields instead of raw HTML.
- **Pay per result:** $0.81 per 1,000 listing results, no monthly subscription required.
- **Maintained and monitored:** scrapers are tested around the clock and fixed fast when Idealista changes.
- **Integrations:** n8n, Make, Zapier, LangChain, LlamaIndex, MCP (Claude, Cursor) and webhooks.

## What Idealista data can you extract?

Get Idealista listings for Spain and Italy: price, size, rooms, photos, coordinates, description, and agency. No login needed. Export to JSON, CSV, or Excel.

| Output field |
|---|
| `thumbnail` |
| `price` |
| `propertyType` |
| `operation` |
| `size` |
| `rooms` |
| `bathrooms` |
| `floor` |
| `address` |
| `district` |
| `municipality` |
| `province` |
| `priceByArea` |
| `status` |
| `latitude` |
| `longitude` |
| `propertyCode` |
| `url` |

## Quick start

1. [Sign up for Scrapely](https://scrape.ly) (free plan available) and copy your API token from
   **Settings → API & Integrations**.
2. Clone this repo and set your token:

```bash
export SCRAPELY_TOKEN=your_token
```

### Node.js (JavaScript SDK)

```bash
npm install
node example.js
```

```js
const { ScrapelyClient } = require('scrapely-client');
const client = new ScrapelyClient({ token: process.env.SCRAPELY_TOKEN });

const run = await client.actor('roamandroof/idealista-scraper').call({"location": "Segovia", "maxItems": 10, "operation": "sale", "propertyType": "homes", "country": "es", "sortBy": "mostRecent", "minPrice": 0, "maxPrice": 0, "proxyConfiguration": {"useScrapelyProxy": true, "scrapelyProxyGroups": ["RESIDENTIAL"]}});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

### Python (Python SDK)

```bash
pip install -r requirements.txt
python example.py
```

```python
from scrapely_client import ScrapelyClient
client = ScrapelyClient(os.environ['SCRAPELY_TOKEN'])

run = client.actor('roamandroof/idealista-scraper').call(run_input={ "location": "Segovia", "maxItems": 10, "operation": "sale", "propertyType": "homes", "country": "es", "sortBy": "mostRecent", "minPrice": 0, "maxPrice": 0, "proxyConfiguration": { "useScrapelyProxy": True, "scrapelyProxyGroups": [ "RESIDENTIAL" ] } })
items = list(client.dataset(run.default_dataset_id).iterate_items())
```

### REST API / cURL

```bash
curl -X POST "https://api.scrape.ly/v2/acts/roamandroof~idealista-scraper/run-sync-get-dataset-items?token=$SCRAPELY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @input.json
```

## Example input

```json
{
  "location": "Segovia",
  "maxItems": 10,
  "operation": "sale",
  "propertyType": "homes",
  "country": "es",
  "sortBy": "mostRecent",
  "minPrice": 0,
  "maxPrice": 0,
  "proxyConfiguration": {
    "useScrapelyProxy": true,
    "scrapelyProxyGroups": [
      "RESIDENTIAL"
    ]
  }
}
```

See every input option on the [Idealista Scraper page](https://scrape.ly/store/roamandroof/idealista-scraper).

## Pricing

**$0.81 per 1,000 listing results.** Free plan available, no credit card needed to start. Check current pricing on the
[Store page](https://scrape.ly/store/roamandroof/idealista-scraper) and see how Scrapely compares with other tools on [scrape.ly/compare](https://scrape.ly/compare).

## FAQ

**How do I scrape Idealista with Python?** Install `scrapely-client-python`, set `SCRAPELY_TOKEN` and run
`example.py`. The scraper runs on Scrapely and you read the results from the dataset.

**How do I scrape Idealista with Node.js?** Install `scrapely-client`, set `SCRAPELY_TOKEN` and run `example.js`.

**Is there a idealista scraper API?** Yes. Call `POST https://api.scrape.ly/v2/acts/roamandroof~idealista-scraper/runs`
or use `run-sync-get-dataset-items` to get results in one request.

**Do I need proxies?** No. Proxies, retries and browsers are handled by Scrapely.

**Is scraping Idealista legal?** This scraper collects publicly available data. Check Idealista's terms and the
laws that apply to you, especially for personal data (GDPR, CCPA).

**Can I schedule it or get results by webhook?** Yes. Use Scrapely schedules and webhooks, or n8n, Make and Zapier.

## Looking for an alternative?

Scrapely is an alternative to Apify, Bright Data, ScraperAPI, Firecrawl, Octoparse, PhantomBuster, SerpApi,
Zyte and others. See the side-by-side pricing on [scrape.ly/compare](https://scrape.ly/compare).

---

**Keywords:** idealista scraper, idealista scraper, idealista scraper api, idealista scraper python, idealista scraper node.js,
scrape idealista, idealista data extraction, idealista crawler, idealista api, export idealista data to csv, idealista-scraper

License: MIT. Example code only; the scraper runs on [Scrapely](https://scrape.ly/store/roamandroof/idealista-scraper).
