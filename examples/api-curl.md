# AI Web Extract — API / cURL examples

Call the hosted Actor **[logiover/ai-web-extract](https://apify.com/logiover/ai-web-extract)** over the Apify REST API. Documentation only — the Actor runs on Apify. Replace `YOUR_APIFY_TOKEN` with your token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items in one call

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~ai-web-extract/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://www.apple.com/shop/buy-iphone/iphone-16-pro"],
    "fields": ["price", "brand", "rating"],
    "extractJsonLd": true
  }'
```

## Batch metadata harvest (JSON-LD + OpenGraph only)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~ai-web-extract/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": [
      "https://en.wikipedia.org/wiki/Anthropic",
      "https://en.wikipedia.org/wiki/Retrieval-augmented_generation"
    ],
    "extractContacts": false,
    "extractImages": false,
    "concurrency": 5
  }'
```

## Get CSV directly

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~ai-web-extract/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com/product/1", "fields": ["price", "currency"] }' \
  -o extracted.csv
```

## Start an async run (large URL lists)

```bash
# 1) start
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~ai-web-extract/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "urls": ["https://example.com/a", "https://example.com/b"], "concurrency": 10 }'

# 2) poll the run
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) fetch the dataset when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

Docs: [Apify API reference](https://docs.apify.com/api/v2) · [run-sync-get-dataset-items](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post)

More: [README](../README.md) · [CLI](./cli.md) · [JavaScript](./javascript.md) · [Python](./python.md)
