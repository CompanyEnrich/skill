# Company search & similar companies

## Standard workflow

1. Build the filter body (resolve geo/industry IDs first — see [lists-lookups-jobs.md](lists-lookups-jobs.md)).
2. `POST /companies/search/count` (**free**) with the same body → quote match count and credit cost.
3. If the user is on a Scale plan (`capabilities.previews` from `/me`), `POST /companies/search/preview` (**free**, top 25) to sanity-check relevance before spending.
4. Run the paid search with a deliberate `pageSize` (results are 1 credit each).

## Endpoints

| Endpoint | Cost | Notes |
|---|---|---|
| `POST /companies/search` | 1 cr/result (min 1) | page-based; `page × pageSize ≤ 10,000`; `pageSize` 1–100 |
| `POST /companies/search/scroll` | 1 cr/result (min 1) | cursor-based, unbounded; pass returned `nextCursor` as `cursor` |
| `POST /companies/search/count` | free | same filter body, returns total count |
| `POST /companies/search/preview` | free | Scale plan only, top 25 |
| `POST /companies/search/async` | 1 cr/result, reserved at creation | export job, up to 50,000 companies |
| `POST /companies/similar` (+ `/preview`, `/count`, `/scroll`) | **5 cr/result** (min 5) | preview returns top 25 free (Scale) |

## Filter body (shared by search, similar, count, preview, scroll, async, people companyFilter, list creation)

All fields optional. Example:

```json
{
  "page": 1,
  "pageSize": 25,
  "query": "fintech",
  "semanticQuery": "payment infrastructure for online marketplaces",
  "semanticWeight": 0.7,
  "countries": ["us", "gb"],
  "states": [1416],
  "cities": [123],
  "regions": ["europe"],
  "employees": ["51-200", "201-500"],
  "revenue": ["10m-50m", "50m-100m"],
  "type": ["private"],
  "category": ["b2b", "saas"],
  "categoryOperator": "And",
  "keywords": ["payments"],
  "keywordsOperator": "Or",
  "technologies": ["stripe", "react"],
  "technologiesOperator": "And",
  "naicsCode": [5415],
  "foundedYear": {"min": 2015, "max": 2022},
  "fundingAmount": {"min": 1000000, "max": 50000000},
  "fundingYear": {"min": 2021},
  "fundingRounds": ["series_a", "series_b"],
  "workforceGrowth": {"period": "y1", "department": "engineering_technical", "minPercent": 15},
  "workforceSize": [{"department": "sales", "min": 10}],
  "require": ["linkedin", "revenue"],
  "lists": ["<list-uuid>"],
  "exclude": {"domains": ["competitor.com"], "countries": ["ru"]}
}
```

Field notes:

- `query` — keyword match on company name/domain (max 250 chars). `semanticQuery` — natural-language matching (max 500 chars); `semanticWeight` 0–1 (default 0.7, higher = more semantic). Use `semanticQuery` for fuzzy intent ("companies building dev tools for data teams"), plain filters for hard criteria.
- `countries`: ISO-2 codes. `states`/`cities`: **integer IDs** from the geo endpoints. `regions`: region IDs from `GET /geo/regions`. Never guess IDs.
- `naicsCode`: 2–6 digit codes; shorter codes include all 6-digit codes beneath them.
- `*Operator` fields: `"And"` (default) or `"Or"` — apply to `category`, `keywords`, `technologies`.
- `require`: features that must exist — one of `linkedin`, `twitter`, `facebook`, `instagram`, `angellist`, `crunchbase`, `youtube`, `country`, `city`, `state`, `revenue`, `foundedYear`, `anyFunding`.
- `exclude`: mirrors the include filters (domains, geo, type, category, employees, revenue, naicsCode, keywords, …); a company matching any exclude filter is dropped.

### Enums (exact strings)

- `employees`: `1-10`, `11-50`, `51-200`, `201-500`, `501-1K`, `1K-5K`, `5K-10K`, `over-10K`
- `revenue`: `under-1m`, `1m-10m`, `10m-50m`, `50m-100m`, `100m-200m`, `200m-1b`, `over-1b`
- `type`: `private`, `public`, `self-employed`, `self-owned`, `partnership`, `nonprofit`, `educational`, `government`
- `category`: `b2b`, `b2c`, `b2g`, `e-commerce`, `media`, `service-provider`, `mobile`, `saas`
- `fundingRounds`: `seed`, `debt_financing`, `angel`, `venture`, `series_a`, `series_b`, `series_c`, `series_d`, `series_e`, `series_f`, `series_g`, `series_h`, `other`
- `workforceGrowth.period`: `m6`, `y1`, `y2`; `workforceGrowth.department` / `workforceSize.department`: `overall`, `c_suite`, `product_management`, `engineering_technical`, `design`, `education`, `finance`, `human_resources`, `information_technology`, `legal`, `marketing`, `medical_health`, `operations`, `sales`, `consulting`

## Pagination responses

Page-based: `{ "items": [...], "page", "totalPages", "totalItems" }`.

Scroll: `{ "items": [...], "nextCursor", "previousCursor", "totalItems", "metadata": { "totalMatching" } }` — omit `cursor` on the first call, then pass `nextCursor`. Each scroll page bills per result; when looping, track cumulative spend against what the user approved.

## Similar companies — `POST /companies/similar` (5 credits/result)

```bash
curl -s "https://api.companyenrich.com/companies/similar" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"domains": ["stripe.com"], "pageSize": 10, "countries": ["us"]}'
```

- `domains`: 1–10 seed domains (required).
- `similarityWeight` −1…1 (default 0): higher favors more-similar, lower favors more-established companies. `minScore` 0–1 filters weak matches.
- Accepts all the standard search filters above to constrain results.
- Response includes `metadata.scores` mapping company id → similarity score (0–1); surface scores when presenting.
- At 5 credits per result, default to `pageSize` ≤ 10 unless told otherwise. `POST /companies/similar/count` is free; `/preview` (Scale) returns top 25 free.

## Async export — `POST /companies/search/async` (1 credit/result, reserved up-front)

For result sets in the thousands (up to 50,000). Body: `{ "count": <required>, "webhook_url": <optional>, "search": { ...filter body... } }` or `"similar": { ... }` instead of `search`. Always confirm with the user: credits are reserved when the job is created.

Poll `GET /companies/search/async/{jobId}` → `status`, `requested_count`, `total_matching`, `exported_count`, `credits_charged`, `results_url` (download when completed). List jobs: `GET /companies/search/async/jobs`.
