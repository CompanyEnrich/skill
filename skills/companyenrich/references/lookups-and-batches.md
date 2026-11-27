# Reference lookups and asynchronous batches

## Resolve search filters

These lookups are free. Collection responses put values in `items`.

| Search value | Lookup | Use the result |
|---|---|---|
| Country | `POST /v2/geo/countries` with `{"query":"germ"}`, or `GET /v2/geo/countries/{countryCode}` | Pass the two-letter `code` to `filter.country`. The GET returns one country directly. |
| Region | `GET /v2/geo/regions` | Use the string `id` in company `filter.region`. Each region also gives its `countryCodes`. |
| State | `POST /v2/geo/states` with `{"query":"calif","countryCodes":["US"]}` | Use the integer `id` in `filter.state`. |
| City | `POST /v2/geo/cities` with `{"query":"berlin","countryCodes":["DE"]}` | Use the integer `id` in `filter.city`. Check `countryCode` and `stateId` to distinguish places with the same name. The lookup also accepts `stateIds`. |
| Industry | `GET /v2/industries` | Find the industry by `name` and pass its `naicsCodes` as **strings** to company `filter.naicsCodes`. Codes are two- to six-digit prefixes. |
| Company | `GET /v2/companies/autocomplete?query=stripe` | Matches a domain prefix or URL and returns up to ten companies with `id`, `domain`, and `logoUrl`. Use the ID or domain to identify the employer. |
| Keyword, technology, job title | `GET /v2/keywords/autocomplete`, `GET /v2/technologies/autocomplete`, `GET /v2/positions/autocomplete` | Pass a URL-encoded `query` and use the returned strings in company `filter.keywords`, company `filter.technologies`, or person `filter.position`. |

Geo searches match a case-insensitive substring. For another page, pass `nextCursor` as `cursor` with the same filters. Geo cursors expire 30 minutes after the first page. The three geo POST routes accept `pageSize` from 1 to 100.

## Submit bulk enrichment or a search export

Use one of the three task-specific POST endpoints. Each accepts JSON and returns HTTP `202` with a batch `id`. Keep the ID to check progress and download the results later.

| Task | Endpoint | Example request body |
|---|---|---|
| Enrich known domains | `POST /v2/companies/enrich/bulk` | `{"domains":["stripe.com","shopify.com"],"waitForEnrichment":true}` |
| Export matching companies | `POST /v2/companies/search/export` | `{"filter":{"country":"DE","technologies":"Shopify"},"limit":50}` |
| Export matching people | `POST /v2/people/search/export` | `{"filter":{"department":"sales"},"company":{"filter":{"domain":"stripe.com"}},"limit":25}` |

**Bulk enrichment** accepts 1–10,000 domains, up to 1,024 characters each, in a UTF-8 JSON body up to 10 MiB. Each input, including duplicates, becomes a separate request in input order. A success costs 1 credit plus 1 per requested company expansion. At submission, the available balance must cover all inputs at that price. Credits are charged as results settle. For an immediate response on up to 50 domains, use synchronous batch enrichment. [Company enrichment](enrichment.md)

**Search exports** accept the same `filter` and search modes as their respective interactive searches, plus optional `expand`. Supply a positive `limit` up to 1,000,000 and within the account's search limit. Omit `pageSize` and `cursor`. Estimate spend using the matching count endpoint and intended expansions. The export bills ordinary search pages as it runs, including the base price for an empty page. People exports with the `company` expansion use pages of 25 people and can charge for the same employer on separate pages. [Company search](company-search.md) · [People search](people.md)

A failed page (for example, a `402` when credits run out) stops the export. Download the records from settled pages and report the shortfall. Resubmitting starts a new export from the beginning and can charge again for earlier records. Include those charges in the estimate if the user requests a rerun.

## Track progress and download results

- `GET /v2/batches/{id}` returns `status`, `progress`, and `creditsCharged`. Poll with backoff until `completed` or `cancelled`. Intermediate states are `pending`, `running`, and `cancelling`.
- `progress` counts **requests**. For an export, each request is a page. Use `recordCount` and `recordLimit` for the number of records. Inspect `progress.failed`, `progress.unknown`, and `progress.cancelled` before reporting completion. Unavailable records can also leave an export below its limit.
- `GET /v2/batches` lists batches newest first. Optional parameters are `kind`, `pageSize` (default 20, maximum 100), and `cursor`. Continue with the returned `nextCursor`, keeping the same `kind`.
- `POST /v2/batches/{id}/cancel` stops remaining work. Already charged results stay downloadable.

Use the result endpoint for the submitted task. Choose `?format=json` (default, records in `results`), `?format=ndjson` (one record per line), or `?format=csv`.

| Result endpoint | JSON or NDJSON record contents |
|---|---|
| `GET /v2/companies/enrich/bulk/{id}/results` | Input `index` and `domain`, request `state`, `statusCode`, `success`, and `company` or `error`. Includes failed inputs. |
| `GET /v2/companies/search/export/{id}/results` | Result `index`, `company`, and a `score` for lookalike searches. |
| `GET /v2/people/search/export/{id}/results` | Result `index` and `person`. |

The people CSV contains summary columns such as title, seniority, and current company domain. For a CSV with education, matched experiences, or expanded employer data, download the same batch as NDJSON and select the requested fields locally.

Given the `BATCH_ID` from a company export, check progress and save its records as CSV.

```bash
curl -fsS "https://api.companyenrich.com/v2/batches/$BATCH_ID" \
  -H "Authorization: Bearer $KEY" | jq '{status, progress, recordCount, recordLimit, creditsCharged}'

curl -fsS "https://api.companyenrich.com/v2/companies/search/export/$BATCH_ID/results?format=csv" \
  -H "Authorization: Bearer $KEY" -o companies.csv
```

Downloads capture a fixed snapshot of settled outcomes. A later download can include additional records. For page errors and per-request charges, use `GET /v2/batches/{id}/results`. It streams raw HTTP outcomes as NDJSON in input order, including `index`, `state`, `statusCode`, `body`, `error`, and `credits`. The status response also provides signed `resultsUrl` and `rawResultsUrl` links that grant access for one hour. Treat them as credentials. To download later, use the owner's bearer token or obtain fresh links from the status endpoint.
