<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=kijiji-scraper"><img src="images/banner.png" alt="Kijiji Scraper API by Piloterr – scrape Kijiji data as JSON" width="100%"></a>
</p>

# Kijiji Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=kijiji-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Kijiji Scraper API** lets you extract public data from Kijiji as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Kijiji Ad API** — Read one Kijiji ad from its URL or id: title, price, description, address, photos, condition, attributes and views.
- **Kijiji Search API** — Search Kijiji Canada by keyword or results URL and get ads with price, location, photo and date, 40 per page.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Kijiji Ad API](#kijiji-ad-api) | `/v2/kijiji/ad` | 100 | Read one Kijiji ad from its URL or id |
| [Kijiji Search API](#kijiji-search-api) | `/v2/kijiji/search` | 100 | Search Kijiji Canada by keyword or results URL and get ads with price, location, photo and date, 40 per page. |

## Table of contents

- [How it works](#how-it-works)
- [Kijiji Ad API](#kijiji-ad-api)
- [Kijiji Search API](#kijiji-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=kijiji-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Kijiji Ad API

Read one Kijiji ad from its URL or id: title, price, description, address, photos, condition, attributes and views.

`GET | POST https://api.piloterr.com/v2/kijiji/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full Kijiji listing URL or the numeric listing id. |
| `language` | string | — | Page language: `en` (default) or `fr`. It sets the Kijiji locale to en-CA or fr-CA. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/kijiji/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.kijiji.ca/v-cell-phone-accessories/city-of-toronto/nateroso-iphone-16-case-cute-bear-honey-design/1745477275",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type KijijiAd = {
  id?: string;
  url?: string;
  price?: number;
  title?: string;
  views?: number;
  images?: string[];
  address?: string;
  currency?: string;
  latitude?: number;
  location?: string;
  condition?: string;
  longitude?: number;
  posted_at?: string;
  seller_id?: string;
  attributes?: {
    name?: string;
    value?: string;
  }[];
  description?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.kijiji.ca/v-cell-phone-accessories/city-of-toronto/nateroso-iphone-16-case-cute-bear-honey-design/1745477275",
});

const response = await fetch(`https://api.piloterr.com/v2/kijiji/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as KijijiAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/kijiji/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.kijiji.ca/v-cell-phone-accessories/city-of-toronto/nateroso-iphone-16-case-cute-bear-honey-design/1745477275"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "1745477275",
  "url": "https://www.kijiji.ca/v-cell-phone-accessories/city-of-toronto/nateroso-iphone-16-case-cute-bear-&-honey-design/1745477275",
  "price": 20,
  "title": "NATEROSO iPhone 16 Case – Cute Bear & Honey Design",
  "views": 12,
  "images": [
    "https://media.kijiji.ca/api/v1/ca-prod-fsbo-ads/images/3f/3f481470-f0df-4464-838b-da8b2a1f026e?rule=kijijica-640-webp",
    "https://media.kijiji.ca/api/v1/ca-prod-fsbo-ads/images/15/15193d1f-e4d7-43da-8c1a-a2b94a37e06b?rule=kijijica-640-webp"
  ],
  "address": "Canadian Rd, Scarborough, ON M1R 4Z5",
  "currency": "CAD",
  "latitude": 43.76,
  "location": "City of Toronto",
  "condition": "New",
  "longitude": -79.29,
  "posted_at": "2026-10-29T17:09:09.000Z",
  "seller_id": "1019125131",
  "attributes": [
    {
      "name": "Cashless payment",
      "value": "Yes"
    },
    {
      "name": "For Sale By",
      "value": "Owner"
    }
  ],
  "description": "✨ Condition: Brand New\nFits standard iPhone 16 (6.1″)\nCute bear and honey design with textured details\nSoft, flexible TPU case with a com…",
  "price_display": "$20"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Kijiji listing id. |
| `url` | string | Listing URL. |
| `price` | integer | Amount, or null when the ad shows no amount. |
| `title` | string | Listing title. |
| `views` | integer | View count of the ad. |
| `images` | string[] | Photo URLs. |
| `address` | string | Address line shown on the ad. |
| `currency` | string | Currency code when there is an amount, such as CAD. |
| `latitude` | number | Map latitude. |
| `location` | string | Place name. |
| `condition` | string | Condition label, when the ad has one. |
| `longitude` | number | Map longitude. |
| `posted_at` | string | Activation date and time, ISO 8601. |
| `seller_id` | string | Kijiji poster id. |
| `attributes[]` | object[] | Ad attributes as name and value pairs. |
| `attributes[].name` | string |  |
| `attributes[].value` | string |  |
| `description` | string | Ad text, with its line breaks. |
| `price_display` | string | Price label printed on the page, or null when none is found. |

## Kijiji Search API

Search Kijiji Canada by keyword or results URL and get ads with price, location, photo and date, 40 per page.

`GET | POST https://api.piloterr.com/v2/kijiji/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword searched across Canada, or URL of a kijiji.ca results page. |
| `page` | number | — | Results page, starting at 1. With 1, a page number already in the URL is kept. |
| `language` | string | — | Language of the Kijiji page: `en` (default) or `fr`. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/kijiji/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "bicycle",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type KijijiSearch = {
  results?: {
    id?: string;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    address?: string;
    currency?: string;
    location?: string;
    posted_at?: string;
    description?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "bicycle",
});

const response = await fetch(`https://api.piloterr.com/v2/kijiji/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as KijijiSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/kijiji/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "bicycle"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "1747989503",
      "url": "https://www.kijiji.ca/v-bmx-bike/city-of-toronto/brand-new-united-bmx-bikes-sams-bmx-shop/1747989503",
      "image": "https://media.kijiji.ca/api/v1/ca-prod-fsbo-ads/images/d3/d3d931a9-92d4-4f77-86bc-5063b73b4dd8?rule=kijijica-200-jpg",
      "price": 540,
      "title": "Brand New United Bmx Bikes @ Sam's Bmx Shop",
      "address": "3354 Lake Shore Boulevard West, Etobicoke, ON",
      "currency": "CAD",
      "location": "Toronto",
      "posted_at": "2026-12-28T19:40:11.000Z",
      "description": "SAM'S BMX SHOP.. WWW.SAMSBMX.COM BRAND NEW UNITED BMX BIKES @ Sam's Bmx Shop IN STOCK NOW United Motocross Bmx - Gloss Sand - $639.99 Uni…",
      "price_display": "$540.00"
    },
    {
      "id": "1747989354",
      "url": "https://www.kijiji.ca/v-bike-frames-parts/city-of-toronto/new-shimano-grx-12-speed-1x-parts-groupset/1747989354",
      "image": "https://media.kijiji.ca/api/v1/ca-prod-fsbo-ads/images/b4/b44314a8-c567-4466-be1c-81f208fd9cb0?rule=kijijica-200-jpg",
      "price": null,
      "title": "NEW SHIMANO GRX 12-SPEED 1X PARTS GROUPSET",
      "address": "Etobicoke, ON M8X 1B7",
      "currency": null,
      "location": "Etobicoke",
      "posted_at": "2026-12-28T19:36:48.000Z",
      "description": "New In Box, Shimano GRX 12-speed 1X Parts Groupset for sale. * FC- RX820 crank, 40T, 175mm * BB-R860, Ultegra bottom bracket * RD-RX822 r…",
      "price_display": "Please Contact"
    }
  ],
  "pagination": {
    "next": "https://www.kijiji.ca/b-bikes/city-of-toronto/page-2/c644l1700273",
    "page": 1,
    "per_page": 40,
    "total_pages": 114,
    "total_results": 4556
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Ads: id, url, title, description, price, price_display, currency, location, address, image, posted_at. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].address` | string |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].posted_at` | string |  |
| `results[].description` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the following page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Kijiji plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=kijiji-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Kijiji?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/kijiji/ad` **100**, `/v2/kijiji/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=kijiji-scraper) for plans.

### What data does the Kijiji API return?

Each endpoint returns structured JSON: **Kijiji Ad** — `id`, `url`, `price`, `title`, `views`, `images`; **Kijiji Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate Kijiji results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `language` — see the parameter tables above for accepted values.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=kijiji-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=kijiji-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=kijiji-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=kijiji-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Kijiji is a trademark of its respective owner. This repository is not affiliated with or endorsed by Kijiji. Examples are released under the MIT license.</sub>
