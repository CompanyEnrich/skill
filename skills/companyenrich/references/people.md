# People search, enrichment and work email

## Find people

Use the same query fields for count, preview, search and export. Put person criteria in `filter`, a natural-language request in `semantic.query`, and criteria for current employers in `company`.

| Request | What it returns | Credits |
|---|---|---|
| `POST /v2/people/search/count` | `count` accessible on the plan, `total` before plan limits | Free |
| `POST /v2/people/search/preview` | Up to 10 summaries in `items`, with masked names and sub-departments. `total` is the plan-accessible count. | Free on plans with previews |
| `POST /v2/people/search` | A page of profiles in `items` and an optional `nextCursor` | 2 per person, plus expansions. An empty page costs 2. |
| `POST /v2/people/search/export` | A batch that downloads matching people up to the requested `limit` | Same pricing per page as search |

For example, find US-based marketing leaders employed by Stripe. Count first. To preview, send the same body to the preview endpoint.

```bash
curl -sS --fail-with-body https://api.companyenrich.com/v2/people/search/count \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"filter":{"domain":"stripe.com","seniority":["vp","head"],"department":"marketing","country":"US"}}'
```

For full profiles, send that query to `/v2/people/search` with a `pageSize` between 1 and 100. To continue, pass the returned `nextCursor` as `cursor` alongside the original query. Stop when the response has no next cursor or you have enough people. Cursors expire 24 hours after the first page. Count and preview take only the query fields. An export takes the query, a required `limit` and optional `expand`. See [batch status and result downloads](lookups-and-batches.md).

## Build the query

- **Current role and employer.** `filter.seniority` accepts `owner`, `founder`, `c-suite`, `partner`, `vp`, `head`, `director`, `manager`, `senior`, `entry` and `intern`. Use `department` for a department or sub-department (e.g. `engineering-technical/data-science`), and `position` for title phrases. A parent department includes its sub-departments. Use the free position autocomplete for title suggestions. Use `domain` (up to 2,500 per rule), `companyId` (UUID) or `companyLinkedinHandle` for known employers. Use `currentCompanyStartDate` or `currentPositionStartDate` for tenure, e.g. `{"after":"2026-01-01T00:00:00Z"}`. Date bounds `after` and `before` are inclusive.
- **Person's name and location.** `filter.query` searches names. `filter.country` takes country codes, and `filter.state` and `filter.city` take numeric IDs for the person's reported location. Resolve those IDs with the [geo lookups](lookups-and-batches.md).
- **Matching rules.** A scalar matches one value. An array matches any listed value. Use an object for inclusions and exclusions, e.g. `{"in":["marketing"],"notIn":["marketing/advertising"]}` for `filter.department`. Exclusions on current employers, titles, seniority or departments remove a person if any current experience matches.
- **Past roles and education.** Group past employer, `seniority`, `department`, `position`, `startDate` and `endDate` criteria in `filter.pastExperience`. All inclusions must match one past role. An included past employer also excludes its current employees. Past employer exclusions apply to any past role. Past seniority, department and position accept inclusions only. Filter schools with `filter.education.institutionName` or `institutionLinkedinHandle`. Request the paid education expansion only if the output needs education history.
- **Find current employers by criteria.** Use `company.filter`, `company.semantic` or `company.lookalike` with the [company search query syntax](company-search.md). For example, `{"filter":{"seniority":"founder"},"company":{"lookalike":{"domains":["stripe.com"]}}}` targets founders at similar companies. Company text, keyword, technology, funding, workforce, reported employee and required-feature filters, as well as semantic and lookalike company queries, restrict the employer set to the top 1,000 matches.
- **Natural language.** For a request such as “VPs of sales at Series A SaaS startups in Germany,” send `{"semantic":{"query":"VPs of sales at Series A SaaS startups in Germany"}}` to count or preview. Check `interpretation` to see which criteria the API inferred for people and employers. Explicit person filter inclusions override inferred values of the same kind. Use a city ID for city-level precision because semantic person locations resolve at country level.

For example, this search finds current sales directors who previously worked at Stripe in a sales role.

```json
{
  "filter": {
    "seniority": "director",
    "department": "sales",
    "pastExperience": {"domain": "stripe.com", "department": "sales"}
  },
  "pageSize": 5
}
```

## Read and enrich a profile

Profiles use camelCase fields such as `id` (int64), `firstName`, `lastName`, `imageUrl` and `updatedAt`. In `experiences[]`, use `isCurrent` to identify a current role and `isMatched` to identify the role that satisfied the query. Read the employer from `company`, falling back to `companyName` when there is no matched company record.

- **Retrieve a known person.** `GET /v2/people/{personId}` costs 2 credits when a profile is returned. For expansions, pass query parameters such as `?expand=education&expand=company`.
- **Identify someone from a known email.** `POST /v2/people/enrich` with `{"email":"jane.doe@stripe.com"}` costs 5 credits on a successful match. It returns the best matching profile and marks the experience associated with the email's company. Both lookup routes return a free `404` on a miss.
- **Expand a profile.** In a POST body, use `"expand":["education","company"]` and request only the data needed. `education` adds 1 credit per returned person. `company` includes the standard company profile on current and past experiences and costs 1 credit per unique company successfully expanded in that response. The same company on a later page incurs another charge. Above 500 unique available companies in a response the API returns `400` without charging. Reduce the search page size or omit that expansion.

## Find a work email from a person ID

Call `GET /v2/people/{personId}/email` with the numeric ID from search or enrichment. In the example below, set `PERSON_ID` to that ID. When the user wants an email at a specific employer, pass that employer's domain from the matching experience. If you omit `domain`, the service tries current employers in seniority order.

```bash
curl -sS --fail-with-body "https://api.companyenrich.com/v2/people/${PERSON_ID}/email?domain=stripe.com" \
  -H "Authorization: Bearer $KEY"
```

Read `status` before using the result. On `found`, report `email`, `domain` and the returned `certainty` (`unknown`, `medium`, `high` or `very-high`). On `pending`, wait and repeat the same lookup. Treat `not-found` and `unavailable` as terminal for that lookup. Only first access to a found address costs 10 credits. For multiple contacts, call the email route once per selected ID and budget up to 10 credits per new address.
