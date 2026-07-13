# AI Web Extract — Python (apify-client) examples

Call the hosted Actor **[logiover/ai-web-extract](https://apify.com/logiover/ai-web-extract)** from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). Documentation only — the Actor runs on Apify.

## Install

```bash
pip install apify-client
```

## Extract a batch of URLs

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/ai-web-extract").call(run_input={
    "urls": [
        "https://www.apple.com/shop/buy-iphone/iphone-16-pro",
        "https://en.wikipedia.org/wiki/Anthropic",
    ],
    "fields": ["price", "brand", "author"],
    "extractJsonLd": True,
})

for rec in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(rec["url"], "→", rec.get("extracted"))
```

## Pull just the prices for price monitoring

```python
run = client.actor("logiover/ai-web-extract").call(run_input={
    "urls": ["https://example.com/product/1", "https://example.com/product/2"],
    "fields": ["price", "currency", "availability"],
})

rows = []
for r in client.dataset(run["defaultDatasetId"]).iterate_items():
    extracted = r.get("extracted") or {}
    prices = r.get("prices") or [{}]
    rows.append({
        "url": r["url"],
        "price": extracted.get("price") or prices[0].get("value"),
        "currency": extracted.get("currency") or prices[0].get("currency"),
    })

for row in rows:
    print(row)
```

## Export to CSV

```python
with open("extracted.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
```

Docs: [apify-client Python](https://docs.apify.com/api/client/python/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md)
