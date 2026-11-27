# Company enrichment and workforce

## Look up one company

| Input | Request | Cost and behavior |
|---|---|---|
| Known domain | `GET /v2/companies/enrich?domain=stripe.com` | 1 credit on success. By default the API waits for on-demand enrichment. With `waitForEnrichment=false`, it returns stored data immediately or a free `404` and schedules enrichment when eligible. |
| CompanyEnrich UUID | `GET /v2/companies/{companyId}` | 1 credit for the stored company. A missing ID returns a free `404`. Use an ID from a previous search, autocomplete, or enrichment. |
| Name or social profile | `POST /v2/companies/enrich` | 1 credit when a company is returned **or** the supplied properties cannot resolve a domain. All supplied properties must match. If multiple companies qualify, the API returns the highest-ranked one. Report its name and domain so the user can verify the match. |
| Partial domain or URL | `GET /v2/companies/autocomplete?query=strip` | Free. `items` contains up to 10 candidates with IDs and domains. An exact match comes first, followed by domain prefixes and other matches. |

For property enrichment, supply one or more of `name`, `linkedinUrl`, `linkedinId`, `twitterUrl`, `facebookUrl`, `instagramUrl`, and `youtubeUrl`. For example, send this JSON to `POST /v2/companies/enrich`.

```json
{
  "name": "Stripe",
  "linkedinUrl": "https://www.linkedin.com/company/stripe"
}
```

## Choose data to return

Single enrichment and ID lookups return a company object directly. Baseline fields include `id`, `name`, `legalName`, `domain`, `website`, `industry`, `industries`, `categories`, `employees`, `revenue`, `foundedYear`, `description`, `location`, `socials`, `logoUrl`, and `updatedAt`. Available employee and revenue values are range buckets.

Request additional fields with `expand`. Each distinct expansion costs 1 extra credit per returned company.

| Expansion | What it adds |
|---|---|
| `financial` | Stock exchange/symbol and disclosed funding totals, dates, stage, and rounds |
| `keywords` | Keywords associated with the company |
| `naicsCodes` | Industry classification codes as strings |
| `technologies` | Technologies used by the company |
| `workforce` | Observed headcount by department and the latest 12 months of history |

On GET, repeat the `expand` query parameter for each field. This example costs 3 credits on success for the base company, technologies, and funding details.

```bash
curl -sS --fail-with-body --get 'https://api.companyenrich.com/v2/companies/enrich' \
  -H "Authorization: Bearer $KEY" \
  --data-urlencode 'domain=stripe.com' \
  --data-urlencode 'expand=technologies' \
  --data-urlencode 'expand=financial'
```

On POST, include `expand` as a JSON array in the request body.

## Enrich several domains

Send 1–50 domains to `POST /v2/companies/enrich/batch` for a synchronous response. This example requests stored records immediately.

```json
{
  "domains": ["stripe.com", "shopify.com", "stripe.com"],
  "waitForEnrichment": false
}
```

Match the response’s `items` to the inputs in order. Each item has the input `domain` and a `status` of `found`, `not-found`, `invalid-domain`, or `pending`. Only `found` includes a `company`. A `pending` result means the company was unavailable immediately and may be enriched in the background. Keep these statuses when returning rows to the user.

Within this synchronous request, duplicate inputs share a result and domains resolving to the same company are charged once. The sample costs at most 2 credits. For an asynchronous download of up to 10,000 domains, use `POST /v2/companies/enrich/bulk`. Bulk processes duplicate inputs as separate requests. See [bulk enrichment and downloads](lookups-and-batches.md).

## Retrieve workforce history

Use `GET /v2/companies/workforce` for workforce data alone. Supply exactly one of `id` (CompanyEnrich UUID) or `domain`. A successful page costs 1 credit. The first page includes `observedEmployeeCount` from the people dataset, `employeeCountRange` when available, `departmentHeadcount`, `unclassifiedHeadcount`, and the latest 12 months of history. The `history` array contains change points, newest first. Use `historyFrom` (inclusive) and `historyTo` (exclusive) for the covered window.

For the preceding 12 months, use that response’s `nextCursor` or a company expansion’s `workforce.nextCursor` as the `cursor` query parameter for the same company. Pass it URL-encoded as an opaque string, e.g. `--data-urlencode "cursor=$CURSOR"` with `curl --get`. Each earlier successful page costs another credit. Stop when the requested period is covered or `nextCursor` is absent. Workforce cursors expire 30 minutes after the first page. Invalid cursors and missing companies or history pages consume zero credits.
