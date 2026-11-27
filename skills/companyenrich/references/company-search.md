# Company search

Use `POST /v2/companies/search` for filtered, semantic, and lookalike searches. Put hard criteria under `filter`. Add at most one of `semantic` or `lookalike` at the top level. An empty query object matches all companies.

## Count, preview, and retrieve

For US or UK SaaS companies with 51–500 employees using either Stripe or Adyen, send the following body to `POST /v2/companies/search/count`.

```json
{
  "filter": {
    "country": ["US", "GB"],
    "employees": ["51-200", "201-500"],
    "categories": "saas",
    "technologies": { "in": ["stripe", "adyen"] }
  }
}
```

- **Count** is free. `count` is how many matches the plan can access and `total` is the population before plan limits. For semantic and lookalike queries, these figures describe the vector search candidate pool.
- **Preview** at `POST /v2/companies/search/preview` takes the same body and is free when `capabilities.previews` is enabled. It returns up to 25 summaries in `items`, with fields such as `id`, `name`, and `industry`. Here `total` is the accessible count.
- **Retrieve** by sending the query to `POST /v2/companies/search` with a top-level `pageSize` of 1–100. For the example above, `"pageSize": 5` costs up to 5 credits. If the user also wants the matching companies’ tech stacks, add `"expand": ["technologies"]` for up to 10 credits in total. Applying a technology filter alone carries no expansion fee.
- **Continue** by copying the response’s `nextCursor` into `cursor` on the same search body. Read the company records from `items`. Stop at the requested number of records or when `nextCursor` is absent. Cursors expire 24 hours after the first page.

For a large downloadable result set, send the same query to `POST /v2/companies/search/export` with a top-level `limit` and any requested `expand` values. Omit `pageSize` and `cursor`. See [batch status and downloads](lookups-and-batches.md).

## Choose a search mode

| Mode | Base credits per returned company | How to construct the query |
|---|---:|---|
| Standard | 1 | Use structured `filter` values. Use `filter.query` for company names, keywords, or domain prefixes. |
| Semantic | 2 | Supply a natural-language `semantic.query` of up to 500 characters. Optional `weight` ranges from 0 to 1. Higher values emphasize semantic similarity. |
| Lookalike | 5 | Supply 1–10 seed domains in `lookalike.domains`. Optional `weight` ranges from −1 to 1. Higher values emphasize similarity. `minScore` ranges from 0 to 1 and applies before ranking penalties. |

Each distinct company expansion adds 1 credit per returned record. An empty search page costs one result’s base price.

To find up to five companies working on payment infrastructure in the US, send this body to the search endpoint.

```json
{
  "filter": { "country": "US" },
  "semantic": { "query": "payment infrastructure for online marketplaces" },
  "pageSize": 5
}
```

With the default `semantic.autoFilter`, inferred location, employee size, founding year, and funding can narrow the match set. Inferred company names, categories, and revenue affect rank. Inspect `interpretation.filter` and `interpretation.boost` when explaining results. Explicit inclusions override inference for that field and exclusions still apply. Set `"autoFilter": false` inside `semantic` to disable inference. Use an explicit `filter.categories` when the user requires a category.

To find up to four UK companies similar to Stripe, use this body. The page costs up to 20 credits.

```json
{
  "filter": { "country": "GB" },
  "lookalike": { "domains": ["stripe.com"] },
  "pageSize": 4
}
```

Lookalike results include `scores` keyed by company ID. The API reranks the first 150 matches and retains the original order thereafter. Preserve `items` order and report scores as ranking values. For either example, remove `pageSize` before sending it to count or preview. Those endpoints accept only `filter`, `semantic`, and `lookalike`.

## Construct filters

| Filter fields | Accepted values and matching rules |
|---|---|
| `query`, `id`, `domain` | Text query (up to 250 characters each), CompanyEnrich UUID, or company domain. Each takes one value, an array matching any value, or an object with `in` and/or `notIn` arrays. |
| `country`, `region`, `state`, `city` | ISO-2 country code, region ID, or integer state/city ID. Resolve region, state, and city IDs with the [geo lookups](lookups-and-batches.md). Same matching rules as `domain`. |
| `type`, `employees`, `reportedEmployees`, `revenue`, `fundingRounds` | Exact enum strings. Arrays match any value. Objects support `in` and `notIn`. Use `reportedEmployees` for externally reported employee ranges. |
| `keywords`, `technologies`, `categories` | An array requires every listed value. Use `{"in": [...]}` for any, `{"all": [...]}` for all, or `{"notIn": [...]}` to exclude. Look up the keyword or technology spelling when uncertain. |
| `naicsCodes` | Use 2–6 digit strings without leading zeros. Resolve an industry name to its code prefixes using `GET /v2/industries`. An array matches any code. Objects support `in`, `notIn`, and `all`. |
| `require` | Use a feature name, an array of required features, or `{"all": [...]}`. |
| `foundedYear`, `fundingYear`, `fundingAmount` | Inclusive numeric ranges, e.g. `"foundedYear": {"min": 2015, "max": 2022}`. Either bound can be omitted. |
| `workforceGrowth`, `workforceSize` | Growth uses a ratio, e.g. `"workforceGrowth": {"period": "y1", "department": "overall", "min": 0.15}` for at least 15% growth over one year. Size uses an array of headcount ranges, e.g. `"workforceSize": [{"department": "sales", "min": 10}]`. Both support inclusive `min` and `max`. |

Use these exact enum strings when building filters.

| Field | Values |
|---|---|
| `employees`, `reportedEmployees` | `1-10`, `11-50`, `51-200`, `201-500`, `501-1K`, `1K-5K`, `5K-10K`, `over-10K` |
| `revenue` | `under-1m`, `1m-10m`, `10m-50m`, `50m-100m`, `100m-200m`, `200m-1b`, `over-1b` |
| `type` | `private`, `public`, `self-employed`, `self-owned`, `partnership`, `nonprofit`, `educational`, `government` |
| `categories` | `b2b`, `b2c`, `b2g`, `e-commerce`, `media`, `service-provider`, `mobile`, `saas`, `local-business` |
| `fundingRounds` | `seed`, `debt_financing`, `angel`, `venture`, `series_a`, `series_b`, `series_c`, `series_d`, `series_e`, `series_f`, `series_g`, `series_h`, `other` |
| `require` | `linkedin`, `twitter`, `facebook`, `instagram`, `angellist`, `crunchbase`, `youtube`, `country`, `city`, `state`, `revenue`, `foundedYear`, `anyFunding` |
| `workforceGrowth.period` | `m6`, `y1`, `y2` |
| Workforce `department` | `overall`, `c_suite`, `product_management`, `engineering_technical`, `design`, `education`, `finance`, `human_resources`, `information_technology`, `legal`, `marketing`, `medical_health`, `operations`, `sales`, `consulting` |
