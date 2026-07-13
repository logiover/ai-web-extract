# AI Web Extract — Apify CLI examples

Client-side usage of the hosted Actor **[logiover/ai-web-extract](https://apify.com/logiover/ai-web-extract)** via the Apify CLI. Documentation only — the Actor runs on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Extract product data (price / brand / rating)

```bash
apify call logiover/ai-web-extract --input '{
  "urls": ["https://www.apple.com/shop/buy-iphone/iphone-16-pro"],
  "fields": ["price", "brand", "rating"],
  "extractJsonLd": true,
  "extractTables": true
}'
```

## Batch article & metadata harvesting for RAG

```bash
apify call logiover/ai-web-extract --input '{
  "urls": [
    "https://en.wikipedia.org/wiki/Anthropic",
    "https://en.wikipedia.org/wiki/Retrieval-augmented_generation"
  ],
  "extractJsonLd": true,
  "extractContacts": false,
  "extractImages": false,
  "concurrency": 5
}'
```

## Lead / contact enrichment from a business page

```bash
apify call logiover/ai-web-extract --input '{
  "url": "https://example-agency.com/contact",
  "extractContacts": true,
  "extractLinks": true,
  "proxyGroups": ["RESIDENTIAL"]
}'
```

## Use an input file with many URLs

```bash
cat > input.json <<'JSON'
{
  "urls": [
    "https://example.com/product/1",
    "https://example.com/product/2",
    "https://example.com/product/3"
  ],
  "fields": ["price", "currency", "availability"]
}
JSON

apify call logiover/ai-web-extract --input-file input.json
```

## Download the results

```bash
apify datasets ls
apify datasets get-items <DATASET_ID> --format csv > extracted.csv
apify datasets get-items <DATASET_ID> --format json > extracted.json
```

More: [README](../README.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md) · [Python](./python.md)
