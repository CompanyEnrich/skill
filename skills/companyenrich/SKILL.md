---
name: companyenrich
description: >-
  Use the CompanyEnrich V2 API to enrich company and person profiles, search
  for prospects by filters or natural language, find lookalike companies and
  work emails, inspect workforce history, and export lead lists.
---

# CompanyEnrich API V2

Send requests to `https://api.companyenrich.com/v2` with the user's Bearer API key. The examples use `$KEY`. For a field, enum, or request limit beyond the examples, consult the endpoint in the [published V2 OpenAPI specification](https://api.companyenrich.com/openapi/v2.json).

## Authentication and balance

Use `COMPANYENRICH_API_KEY` first, then `~/.companyenrich/api_key`. If both are empty, use a key the user has already provided for CompanyEnrich or ask them to configure one from their [dashboard](https://companyenrich.com/dashboard). Keep the key out of command output, files shared with others, and summaries.

```bash
KEY="${COMPANYENRICH_API_KEY:-$(cat ~/.companyenrich/api_key 2>/dev/null)}"
```

On first use in a session, validate the key with the free account endpoint and report the remaining credits. Retain the plan capabilities for subsequent requests.

```bash
curl -fsS 'https://api.companyenrich.com/v2/me' -H "Authorization: Bearer $KEY" |
  jq -e '{remaining: (.credits.total - .credits.used), capabilities}'
```

If the user supplies a key for reuse on their machine, validate it first, then save it to `~/.companyenrich/api_key` with owner-only permissions (mode `0600`). In an ephemeral sandbox, use the host's secret configuration if available.

## Choose a workflow

| User has or needs | Operation | Guide |
|---|---|---|
| A company domain, name, social profile, or CompanyEnrich ID | Enrich one company, retrieve its profile, or page through workforce history | [Company enrichment](references/enrichment.md) |
| A set of domains | Synchronous enrichment for up to 50 domains, or an asynchronous download for up to 10,000 | [Enrichment](references/enrichment.md) · [Bulk downloads](references/lookups-and-batches.md) |
| Company criteria, a description, or seed domains | Filtered, semantic, or lookalike company search with the same count, preview, and cursor workflow | [Company search](references/company-search.md) |
| A role, employer, employment history, or person ID | Search people, optionally constrain their current employers, or retrieve one person | [People](references/people.md) |
| An email address, or a person whose work email is needed | Enrich from a known email, or find a work email by person ID | [People](references/people.md) |
| Filter values or geographic IDs | Resolve them with the free industry, geo, and autocomplete endpoints | [Lookups](references/lookups-and-batches.md) |
| A downloadable list, or a batch already running | Export a company or people search, track progress, cancel remaining work, or download results | [Exports and batches](references/lookups-and-batches.md) |

For a reusable list of prospects, save the returned records locally or request a search export. Saved lists and list-ID filters belong to V1. To find people at a known group of companies, pass the companies' domains in `filter.domain` or their UUIDs in `filter.companyId`.

## Estimate and control spend

Use free counts and lookups to scope a search. Send the search criteria to `POST /v2/companies/search/count` or `POST /v2/people/search/count`, omitting `pageSize`, `cursor`, and `expand`. Use `count` for the number accessible on this plan. When the count is zero, report the empty result and skip the paid search. If previews are enabled, check relevance for free before retrieving full profiles.

| Operation | Base credits |
|---|---|
| Account, reference lookups, counts, eligible previews | Free |
| Company by domain or ID | 1 per returned company |
| Company by identifying properties | 1 on a match or when the properties cannot resolve a domain |
| Synchronous domain batch / asynchronous bulk enrichment | 1 per unique company returned in the synchronous batch / 1 per successful input request in bulk |
| Company search or search export | 1 per standard result, 2 per semantic result, 5 per lookalike result |
| Workforce history by domain or ID | 1 per successful 12-month page |
| People search, people export, or person by ID | 2 per returned person |
| Person enrichment by email | 5 per match |
| Work email finder | 10 per found email the account has not accessed before |

Each distinct company expansion (`financial`, `keywords`, `naicsCodes`, `technologies`, `workforce`) adds 1 credit per returned company. For people, `education` adds 1 per person and `company` adds 1 per unique company successfully expanded across the page's current and past experiences. Request expansions only for fields the user needs. Filtering on a field does not require expanding it.

- For synchronous work that fits within 25 credits, proceed. If the **whole task** could exceed 25 credits, or it creates an asynchronous bulk enrichment or search export, state the estimated spend and obtain confirmation unless the user has already approved that scope and budget. Include follow-on work such as finding emails.
- Cap paid pages to the requested quantity (1–100 per page). An empty paid search page still costs one result's base price. Stop when the requested quantity is reached or `nextCursor` is absent. For an export, set an explicit `limit`.
- Use a range or upper bound when outcomes affect the bill. For example, five standard people results plus five email lookups cost 10 credits for the search and up to 50 more for newly found emails. When expanding employers, the number of distinct companies can exceed the number of people.

## Errors and results

Read the problem response (`status`, `title`, `detail`, and validation `errors` when present). Correct malformed filters or expired cursors before retrying. A new search after cursor expiry can bill again for records already retrieved. On `401`, check the credential. On `402`, stop paid work and check the free balance. If a preview returns `403`, use the free count. Interpret `404` according to the endpoint.

On `429`, honor `Retry-After` when present and back off. The global limit is 500 requests/minute per IP, with additional per-user route limits. If a batch submission times out, check the user's recent batches before resubmitting paid work.

Return the requested fields and quantity. For people searches, use the matching experience to explain why a person qualified. For exports, report the actual record count and any failed pages or inputs. Keep signed download URLs private and deliver large result sets in the requested file format.
