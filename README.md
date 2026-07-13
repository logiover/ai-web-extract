# AI Web Extract — Structured Data from Any URL (Firecrawl Extract Alternative, No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/ai-web-extract)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/ai-web-extract)
[![No LLM](https://img.shields.io/badge/No%20LLM-deterministic-2ea44f)](https://apify.com/logiover/ai-web-extract)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/ai-web-extract)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/ai-web-extract)

> ### ▶️ [**Run AI Web Extract on Apify →**](https://apify.com/logiover/ai-web-extract)
> Give it a URL, get back clean structured JSON — **no LLM, no API key, no browser.**

**AI Web Extract** is a fast, **keyless Firecrawl Extract alternative** built for AI agents, RAG pipelines and MCP workflows. Point it at any web page and it pulls every structured signal already baked into the page — **schema.org JSON-LD**, **OpenGraph / Twitter / meta**, **microdata**, tables, headings, images, contacts, prices and dates — and returns them as one tidy JSON record per URL. Most **web scraping** tasks don't need a browser or a language model: product pages, articles, recipes, events, business listings and news already ship rich, machine-readable **structured data** in their markup, and this Actor harvests it directly — deterministically, cheaply, and without burning LLM tokens guessing at fields.

Because extraction is **deterministic** — it reads the page's own structured markup rather than prompting a model — the output is exact and repeatable, with **zero hallucinated values**. Batch a single URL or up to **500** in one run and get a predictable, flat JSON schema your agent, pipeline or database can consume immediately. It is the unofficial **Firecrawl Extract API alternative** for the "URL → structured JSON" job, without an API key or per-key billing.

> 📄 This repository is **documentation only**. The Actor itself runs on the Apify platform — [**open it here**](https://apify.com/logiover/ai-web-extract).

---

## 📚 Table of contents

- [Why this web extractor](#-why-this-web-extractor)
- [What you get](#-what-you-get--output-fields)
- [Use cases](#-use-cases)
- [Quick start (4 ways)](#-quick-start-4-ways)
- [Input reference](#-input-reference)
- [Output reference & sample JSON](#-output-reference)
- [Integrations & automation](#-integrations--automation)
- [Export formats](#-export-formats)
- [FAQ](#-frequently-asked-questions)
- [Related actors](#-related-actors-by-logiover)

## 🏆 Why this web extractor?

- **17 structured fields per URL** — JSON-LD, OpenGraph, meta, tables, prices, contacts and a flattened convenience object.
- **Batch up to 500 URLs** in one run with configurable concurrency (1–20).
- **No API key, no LLM, no browser** — plain, fast, cheap extraction; only an Apify account.
- **Deterministic, zero hallucinations** — schema.org / OpenGraph parsing is exact and repeatable.
- **schema.org JSON-LD extractor** — every `application/ld+json` block, `@graph`-flattened and malformed-JSON tolerant (Product, Article, Recipe, Event, Organization, BreadcrumbList…).
- **Smart price detection** — reads JSON-LD offers first for accuracy, then multi-currency heuristics across 25+ currencies.
- **Tables → row objects** and **contact harvesting** (emails, phones) built in.
- **Agent-native (MCP + pay-per-result)** — an agent can call it, pay per page, and move on.

## 📦 What you get / output fields

Each URL produces **exactly one dataset record** — even a failed fetch produces a row (with an `error`) so nothing is silently dropped.

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | The requested URL. |
| `finalUrl` | string | Final URL after redirects. |
| `statusCode` | integer | HTTP status code of the fetch. |
| `title` | string | Page `<title>`. |
| `extracted` | object | Flattened convenience object: `title`, `description`, `price`, `currency`, `brand`, `author`, `publishedDate`, `ratingValue`, `image` — merged from JSON-LD / OpenGraph. |
| `jsonLd` | array | All `application/ld+json` blocks, parsed and `@graph`-flattened (Product, Article, Recipe, Event, Organization, BreadcrumbList…). |
| `openGraph` | object | All `og:*` and `twitter:*` meta as one object. |
| `meta` | object | title, description, author, published/modified date, canonical, lang, favicon, image, keywords. |
| `headings` | array | `h1` / `h2` / `h3` text. |
| `tables` | array | Each HTML `<table>` as an array of row objects (header row → keys). |
| `images` | array | In-content images as `{ alt, url }` with absolute URLs. |
| `links` | array | In-content links as `{ text, url }` (deduped, capped at 100). Present only when `extractLinks` is on. |
| `contacts` | object | Emails and phone numbers found on the page. |
| `prices` | array | `{ value, currency, raw }` from JSON-LD offers first, then multi-currency heuristics. |
| `requestedFields` | object | Your requested `fields` mapped best-effort (or `null` when not found). |
| `error` | string | Error message if the fetch failed (otherwise `null`). |
| `fetchedAt` | string | ISO timestamp of when the page was fetched. |

## 💡 Use cases

- **AI agent "extract from URL" tool** — give an agent a structured-data tool it can call mid-conversation and pay per page.
- **E-commerce & price monitoring** — pull product name, price, currency, availability and rating from any product page via its JSON-LD offers.
- **RAG & knowledge bases** — ingest clean structured facts (not noisy HTML) before chunking and embedding.
- **Content & metadata harvesting** — grab titles, authors, publish dates and OpenGraph cards for articles and news at scale.
- **Lead & contact enrichment** — extract emails, phones and organization data from business pages.
- **Comparison & aggregation** — normalize tables and specs across many sources into consistent JSON.
- **SEO & metadata auditing** — check the JSON-LD, OpenGraph and canonical tags a page actually ships.

## 🚀 Quick start (4 ways)

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/ai-web-extract](https://apify.com/logiover/ai-web-extract)**.
2. Click **Try for free**.
3. Paste one or more URLs into **URLs** (or a single URL into **Single URL**) and click **Start**. Optionally list the exact `fields` you want and toggle the extraction blocks.
4. Each URL streams to the **Output** tab as one JSON record.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/ai-web-extract --input '{
  "urls": ["https://www.apple.com/shop/buy-iphone/iphone-16-pro"],
  "fields": ["price", "brand", "rating"]
}'
```

### 3. API / cURL (run-sync, get dataset items)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~ai-web-extract/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": [
      "https://en.wikipedia.org/wiki/Anthropic",
      "https://en.wikipedia.org/wiki/Retrieval-augmented_generation"
    ],
    "extractJsonLd": true,
    "extractContacts": false
  }'
```

### 4. apify-client (JavaScript & Python)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/ai-web-extract').call({
  url: 'https://www.apple.com/shop/buy-iphone/iphone-16-pro',
  fields: ['price', 'brand', 'rating'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.dir(items, { depth: null });
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/ai-web-extract").call(run_input={
    "url": "https://www.apple.com/shop/buy-iphone/iphone-16-pro",
    "fields": ["price", "brand", "rating"],
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["title"], item.get("extracted"))
```

> More detailed, copy-pasteable snippets live in [`examples/`](./examples): [CLI](./examples/cli.md) · [API / cURL](./examples/api-curl.md) · [JavaScript](./examples/javascript.md) · [Python](./examples/python.md).

## 📥 Input reference

The only required input is at least one URL — either a batch list in **URLs** or a single value in **Single URL**. Everything else is optional and shapes the output.

| Field | Type | Description |
|-------|------|-------------|
| `urls` | array | One or more page URLs to extract structured data from. Batch up to 500. |
| `url` | string | A single page URL. Use this or the `urls` list above. |
| `fields` | array | Optional: specific fields you want (e.g. `price`, `author`, `rating`). Best-effort, case-insensitive mapping against JSON-LD, meta and the flattened `extracted` object, returned under `requestedFields`. Never fails if a field is missing. |
| `extractJsonLd` | boolean | Parse all schema.org `<script type="application/ld+json">` blocks. The richest structured source. Default `true`. |
| `extractTables` | boolean | Convert each HTML `<table>` into an array of row objects (header row → keys). Default `true`. |
| `extractContacts` | boolean | Detect emails and phone numbers (mailto:, tel: and text heuristics). Default `true`. |
| `extractImages` | boolean | Collect in-content images as `{ alt, url }` with absolute URLs. Default `true`. |
| `extractLinks` | boolean | Collect in-content links as `{ text, url }` (deduped, capped at 100). Default `false` to keep output lean. |
| `concurrency` | integer | How many URLs to fetch in parallel (1–20). Lower for fragile sites. Default `5`. |
| `useApifyProxy` | boolean | Route requests through Apify datacenter proxy (AUTO). Recommended. Default `true`. |
| `proxyGroups` | array | Override proxy group, e.g. `["RESIDENTIAL"]` for bot-walled sites. Leave empty for datacenter (AUTO). |

## 📤 Output reference

Each URL produces one record. Trimmed sample record:

```json
{
  "url": "https://www.apple.com/shop/buy-iphone/iphone-16-pro",
  "finalUrl": "https://www.apple.com/shop/buy-iphone/iphone-16-pro",
  "statusCode": 200,
  "title": "Buy iPhone 16 Pro and iPhone 16 Pro Max",
  "extracted": {
    "title": "iPhone 16 Pro",
    "description": "iPhone 16 Pro. Built for Apple Intelligence.",
    "price": "999",
    "currency": "USD",
    "brand": "Apple",
    "image": "https://www.apple.com/v/iphone-16-pro/a/images/overview/hero.jpg"
  },
  "jsonLd": [
    {
      "@type": "Product",
      "name": "iPhone 16 Pro",
      "offers": { "@type": "Offer", "price": "999", "priceCurrency": "USD" }
    }
  ],
  "openGraph": { "og:title": "iPhone 16 Pro", "og:type": "product" },
  "meta": { "description": "iPhone 16 Pro. Built for Apple Intelligence.", "lang": "en-US" },
  "headings": ["iPhone 16 Pro", "Tech specs"],
  "prices": [{ "value": 999, "currency": "USD", "raw": "999" }],
  "contacts": { "emails": [], "phones": [] },
  "requestedFields": { "price": "999", "brand": "Apple", "rating": null },
  "fetchedAt": "2026-07-06T09:14:22.183Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — [schedule](https://docs.apify.com/platform/schedules) a URL list to be re-extracted on any cadence.
- **Webhooks** — trigger downstream systems on run completion via [Apify webhooks](https://docs.apify.com/platform/integrations/webhooks).
- **Google Sheets / Airtable / Notion / Slack / S3** — push records to your stack through Apify's [integrations](https://docs.apify.com/platform/integrations).
- **Zapier / Make / n8n / Pipedream** — wire it into no-code pipelines.
- **MCP** — being **pay-per-result**, AI agents can discover and call it through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp) — one charge per extracted URL. Connect it in Claude, Cursor or any MCP client.
- **REST API** — read results live from the [dataset API](https://docs.apify.com/api/v2).

## 📦 Export formats

Every run writes to an Apify dataset that exports in one click to:

- **JSON**
- **JSONL** (newline-delimited)
- **CSV**
- **Excel (XLSX)**
- **XML**
- **HTML table** / **RSS**

One URL = one row. Export from the Console or pull any format via the API.

## ❓ Frequently Asked Questions

### Is this a Firecrawl Extract API alternative?
Yes. It covers the core "URL → structured JSON" job Firecrawl Extract is used for — pulling specific fields and schema.org data from a page — without requiring an API key or an LLM. You run it on Apify and pay per extracted page.

### Can I use it without an API key or login?
Yes. It's fully keyless and works out of the box — no third-party API key, no account juggling, no login beyond Apify. Switch to `RESIDENTIAL` proxy only for bot-walled sites.

### Does it use an LLM?
No. Extraction is deterministic: it parses **JSON-LD**, OpenGraph, microdata, tables and prices straight from the HTML. That makes it faster, cheaper and free of hallucinated values. Use the optional `fields` input to name what you want back under `requestedFields`.

### How do I export the data to CSV or JSON?
Every run writes to an Apify dataset that exports to JSON, CSV, Excel (XLSX), JSONL, XML, HTML table or RSS in one click — or pull it live via the Apify API.

### How do I extract structured data from a URL for AI agents?
Call the Actor as an **MCP tool** or from the API on demand; agents pay one charge per extracted URL and receive a flat JSON record. See [Integrations](#-integrations--automation).

### How much data can I get?
Batch up to 500 URLs per run, tune `concurrency` (1–20) for throughput, and schedule repeated runs for continuous extraction. Each URL always yields one record, so volume scales linearly with your URL list.

### What kinds of pages work best?
Anything with structured markup — product pages, articles, recipes, events, job posts, business listings, news. The more **schema.org** JSON-LD or OpenGraph a page ships, the richer the output. Pages with no structured data still return meta, headings and tables.

### Does it render JavaScript?
It reads server-rendered HTML, which keeps it fast and cheap and covers the vast majority of pages (JSON-LD and OpenGraph are almost always in the initial HTML). For heavy client-rendered apps, use a browser-based scraper.

### How are prices detected?
JSON-LD `offers` (`price` + `priceCurrency`) are read first for accuracy, then visible-text heuristics catch formats like `$1,299.00`, `€49`, `£9.99`, `1 299,00 €` and `USD 49` across 25+ currencies.

### Can I use it as an MCP tool?
Yes. Because it's pay-per-result, AI agents can discover and call it autonomously through the Apify **MCP** server — one charge per extracted URL. It pairs naturally with a "read this page" Markdown tool: use Markdown for prose, use AI Web Extract when you need **fields** (price, rating, author, dates).

## 🔗 Related actors by logiover

| Actor | What it does |
|---|---|
| [AI Web Search](https://apify.com/logiover/ai-web-search) | Keyless live web search results for agents & RAG |
| [AI Deep Research](https://apify.com/logiover/ai-deep-research) | Multi-source, cited research bundles on any topic |

👉 Browse all **[logiover actors on Apify Store](https://apify.com/logiover)** — 180+ scrapers across AI, real estate, jobs, crypto, social media & B2B data.

---

## 📄 Documentation only

This repository contains **documentation only** — no Actor source code. The Actor runs on the Apify platform.

▶️ **Run it:** **[apify.com/logiover/ai-web-extract](https://apify.com/logiover/ai-web-extract)**

Licensed under the [MIT License](./LICENSE) · © 2026 logiover. Not affiliated with Firecrawl or any website it reads.
