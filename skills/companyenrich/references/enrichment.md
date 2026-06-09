# Company enrichment

All endpoints accept the optional query parameter `expand=workforce` (repeatable). It adds workforce insights to each company and costs **+5 credits per company** — use only on explicit request.

## Single enrich by domain — `GET /companies/enrich` (1 credit)

The preferred lookup: each domain maps to a unique company, so it is fast and reliable.

```bash
curl -s "https://api.companyenrich.com/companies/enrich?domain=stripe.com" \
  -H "Authorization: Bearer $KEY"
```

Returns a `CompanyInfo` object; `404` if the domain is unknown.

## Single enrich by properties — `POST /companies/enrich` (1 credit)

Use when the user has a name or social URL but no domain. Provide at least one of: `name`, `linkedinUrl`, `linkedinId`, `twitterUrl`, `facebookUrl`, `instagramUrl`, `youTubeUrl`. Best match wins on ambiguity — tell the user which company was matched so they can catch mismatches.

```bash
curl -s "https://api.companyenrich.com/companies/enrich" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"name": "Stripe"}'
```

## Get by CompanyEnrich ID — `GET /companies?id={uuid}`

For re-fetching a company already seen in search results. Supports `expand`.

## Batch enrich — `POST /companies/enrich/batch` (1 credit/domain)

Up to **50 domains** per request, synchronous. Preferred over looping single calls (friendlier to rate limits).

```bash
curl -s "https://api.companyenrich.com/companies/enrich/batch" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"domains": ["stripe.com", "shopify.com", "adyen.com"]}'
```

## Bulk enrich job — `POST /companies/enrich/bulk` (1 credit/successfully enriched domain)

Up to **10,000 domains**, asynchronous. Charged on completion, only for successes. This is a large spend — confirm the count with the user first.

```bash
curl -s "https://api.companyenrich.com/companies/enrich/bulk" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"domains": ["a.com", "b.com"], "webhook_url": null}'
```

Returns a `job_id` immediately. Poll status:

```bash
curl -s "https://api.companyenrich.com/companies/enrich/bulk/{jobId}" \
  -H "Authorization: Bearer $KEY"
```

Status response: `status` (`pending` | `processing` | `completing` | `completed` | `failed`), `total_domains`, `success_count`, `failed_count`, `credits_charged`, and `results_url` (download link, available when completed). List past jobs at `GET /companies/enrich/bulk/jobs`.

When polling, start with ~10 s intervals and back off; for big jobs offer to check back later instead of blocking.

## Workforce insights — `GET /companies/workforce` (5 credits)

Exactly one of `id` or `domain`:

```bash
curl -s "https://api.companyenrich.com/companies/workforce?domain=stripe.com" \
  -H "Authorization: Bearer $KEY"
```

Returns `observed_employee_count`, `employee_count_range`, `department_headcount` (by root department), `unclassified_headcount`, and `history` (monthly snapshots, only months where headcount changed).

## Domain autocomplete — `GET /companies/autocomplete?query=strip` (free)

Up to 10 matches for a partial domain — useful to disambiguate before spending an enrich credit.

## CompanyInfo response fields

`id`, `name`, `domain`, `website`, `type`, `industry`, `industries`, `categories`, `employees` (range bucket), `revenue` (range bucket), `description`, `keywords`, `technologies`, `subsidiaries`, `founded_year`, `naics_codes`, `location` (`country`/`state`/`city`/`address`/`postal_code`/`phone`), `financial` (funding info), `socials`, `page_rank`, `workforce` (only with expand), `logo_url`, `seo_description`, `updated_at`.
