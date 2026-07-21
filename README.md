# TikTok Shop Search API examples for SocQ

[![TikTok Shop Search API](https://img.shields.io/badge/API-TikTok%20Shop%20Search%20API-F64C31)](https://socq.ai/apis/tiktok-shop/search?utm_source=github&utm_medium=repository&utm_campaign=tiktok-shop-search-api)
[![API documentation](https://img.shields.io/badge/Docs-docs.socq.ai-111827)](https://docs.socq.ai/api-manual/tiktok-shop/search)
[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB)](LICENSE)
[![Check examples](https://github.com/SocQAPI/tiktok-shop-search-api/actions/workflows/check.yml/badge.svg)](https://github.com/SocQAPI/tiktok-shop-search-api/actions/workflows/check.yml)

Search public TikTok Shop products by keyword and market region, returning normalized product, seller, price, media, rating, review, and sold-count fields.

[Try TikTok Shop Search API](https://socq.ai/apis/tiktok-shop/search?utm_source=github&utm_medium=repository&utm_campaign=tiktok-shop-search-api)
· [Get an API key](https://socq.ai/dashboard/api-key?utm_source=github&utm_medium=repository&utm_campaign=tiktok-shop-search-api)
· [Documentation](https://docs.socq.ai/api-manual/tiktok-shop/search)
· [All SocQ examples](https://github.com/SocQAPI/socq-examples)

## Use cases

- **Regional product discovery:** Map public products matching a category, need, brand, or product phrase in a selected market.
- **Price and discount comparison:** Compare available sale price, original price, currency, and discount fields across returned products.
- **Reputation and demand comparison:** Compare exposed ratings, review counts, and sold counts without converting missing metrics into zero.
- **Product and shop shortlisting:** Use product links, seller identity, images, categories, and SKU context to select candidates for deeper review.

## API behavior

- `query` accepts one non-empty product keyword or phrase and `region` selects the supported market catalog.
- `results_limit` defaults to 100 and accepts integers from 20 through 2,000.
- Search rankings and catalog availability can vary by region and collection time; retain `extra.search_query` and `collected_at`.
- Price, discount, rating, review count, sold count, seller, category, media, and SKU fields are optional public values.

All requests use the shared asynchronous flow:

```text
submit -> task_id -> poll task -> read every cursor page -> save results
```

## Quick start

```bash
cp .env.example .env
export SOCQ_API_KEY="your-api-key"
```

Run the complete Node.js workflow:

```bash
cd node
npm start
```

Run the complete Python workflow:

```bash
python3 -m pip install -r python/requirements.txt
python3 python/main.py
```

Both examples load `payload.example.json`, retry transient API responses, wait
for task completion, read every cursor page, and save a paginated public product-search dataset with seller, price, media, rating, review, and sold-count context to
`output/results.json`.

Never expose `SOCQ_API_KEY` in browser code, mobile apps, public repositories,
screenshots, fixtures, or logs.

## Request

```http
POST https://api.socq.ai/v1/tiktok-shop/search
Authorization: Bearer <SOCQ_API_KEY>
Content-Type: application/json
```

```json
{
  "query": "running shoes",
  "results_limit": 100,
  "region": "US"
}
```

The submit response contains `data.task_id`. Poll the task endpoint until
`data.status` becomes `succeeded` or `failed`, then continue with
`data.results.next_cursor` while `data.results.has_more` is `true`.

## Complete workflow example

The Node.js and Python programs implement the production-shaped happy path:

1. Load and validate configuration.
2. Submit the endpoint-specific payload.
3. Retry rate-pressure and transient server responses with bounded backoff.
4. Poll the asynchronous task with a ten-minute application timeout.
5. Stop cleanly on a failed task and surface the public error message.
6. Read all cursor pages instead of silently returning only the first page.
7. Write a stable JSON artifact containing task metadata and normalized records.

Use the synthetic files in `fixtures/` for tests and documentation. They do
not contain customer, account, or production data.

## Production notes

See [`docs/production-notes.md`](docs/production-notes.md) for validation,
retry, timeout, pagination, deduplication, logging, and endpoint-specific
guidance.

## Responsible use and platform scope

- Use only publicly accessible TikTok Shop products, stores, reviews, showcases, and fields supported by the selected endpoint.
- Do not use the examples to access restricted content, login-only surfaces, authentication controls, private orders, or non-public customer information.
- SocQ is not an official API of the represented social platform and is not affiliated with or endorsed by that platform.
- Before production use, assess the laws, platform terms, privacy obligations, and retention requirements that apply to your organization and use case.
- Collect only the fields needed for a defined purpose, restrict access, set retention periods, and support correction or deletion workflows where required.
- Platform names and trademarks belong to their respective owners.

This section describes the public-data boundary; it is not legal advice or a
guarantee that every use case is permitted in every jurisdiction.

## Repository contents

| Path | Purpose |
| --- | --- |
| [`curl/request.md`](curl/request.md) | Copy-paste submit, poll, and pagination requests |
| [`node/index.mjs`](node/index.mjs) | Complete Node.js workflow |
| [`python/main.py`](python/main.py) | Complete Python workflow |
| [`payload.example.json`](payload.example.json) | Safe endpoint-specific request body |
| [`fixtures/`](fixtures) | Synthetic submit and task response shapes |
| [`docs/production-notes.md`](docs/production-notes.md) | Production integration guidance |
