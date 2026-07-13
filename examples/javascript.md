# AI Web Extract — JavaScript (apify-client) examples

Call the hosted Actor **[logiover/ai-web-extract](https://apify.com/logiover/ai-web-extract)** from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). Documentation only — the Actor runs on Apify.

## Install

```bash
npm install apify-client
```

## Extract a batch of URLs

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/ai-web-extract').call({
  urls: [
    'https://www.apple.com/shop/buy-iphone/iphone-16-pro',
    'https://en.wikipedia.org/wiki/Anthropic',
  ],
  fields: ['price', 'brand', 'author'],
  extractJsonLd: true,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

for (const rec of items) {
  console.log(rec.url, '→', rec.extracted);
}
```

## Pull just the prices for price monitoring

```javascript
const run = await client.actor('logiover/ai-web-extract').call({
  urls: ['https://example.com/product/1', 'https://example.com/product/2'],
  fields: ['price', 'currency', 'availability'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const prices = items.map((r) => ({
  url: r.url,
  price: r.extracted?.price ?? r.prices?.[0]?.value ?? null,
  currency: r.extracted?.currency ?? r.prices?.[0]?.currency ?? null,
}));

console.table(prices);
```

## Export to CSV

```javascript
const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
await (await import('node:fs/promises')).writeFile('extracted.csv', csv);
```

Docs: [apify-client JS](https://docs.apify.com/api/client/js/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [Python](./python.md)
