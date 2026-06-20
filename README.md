[Firehousesubs Scraper](https://apify.com/fortuitous_pirate/firehousesubs-scraper?fpr=data)

# Firehouse Subs Store & Menu Scraper

## Overview

Scrapes Firehouse Subs store locations across the US with full menu and per-location pricing. Extracts store info including address, phone, hours, and menu items with prices and calories. Supports filters (State Filter).

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Captures pricing information
- Extracts contact information
- Includes location and address data

## Use Cases

- **Monitor** - Monitor competitor menu prices and offerings
- **Aggregate** - Aggregate restaurant data for food delivery platforms
- **Track** - Track menu changes and seasonal offerings across chains
- **Build** - Build restaurant databases for market research and analytics

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `maxStores` | integer | Maximum number of stores to scrape | `100` |
| `state` | string | Filter by US state (e.g., 'CA', 'NY', 'TX'). Leave empty for all states. |  |
| `includeMenu` | boolean | Whether to fetch the full menu with prices for each store | true |
| `proxyConfiguration` | object | Proxy configuration for the requests | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "storeId": "ABC-12345",
  "storeNumber": "LIC-2025-001",
  "name": "Firehouse Subs Store & Menu Sample Item",
  "address": "123 Main St",
  "city": "San Francisco",
  "state": "CA",
  "zip": "94105",
  "phone": "(555) 123-4567",
  "latitude": "Sample latitude",
  "longitude": "Sample longitude",
  "hasMobileOrdering": "Sample hasMobileOrdering",
  "hasDelivery": "Sample hasDelivery"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Firehouse Subs Store & Menu Scraper](https://apify.com/fortuitous_pirate/firehousesubs-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~firehousesubs-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/firehousesubs-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Firehouse Subs Store & Menu Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration