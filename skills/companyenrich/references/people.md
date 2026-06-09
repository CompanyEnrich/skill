# People search, lookup & email finding

## People search — `POST /people/search` (2 credits/person, min 2)

Page-based (`page × pageSize ≤ 10,000`, `pageSize` 1–100). Variants mirror company search: `/people/search/scroll` (cursor, 2 cr/person), `/people/search/preview` (**free**, top 10, Scale plan), `/people/search/async` (export up to 1,000,000, body requires `count`, optional `webhook_url`). There is no free count endpoint for people — use preview (if available) or a `pageSize: 1` probe to gauge a query before large pulls, and confirm spend with the user.

```bash
curl -s "https://api.companyenrich.com/people/search" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{
    "pageSize": 10,
    "domains": ["stripe.com"],
    "seniority": ["c-suite", "vp", "head"],
    "department": ["marketing"],
    "positionQuery": ["growth"],
    "countries": ["us"]
  }'
```

### Filters

- `domains`: up to 100 company domains — the cheapest way to target known companies.
- `companyFilter`: nest a full company search instead of domains: `{"companyFilter": {"search": { ...company filter body... }}}` or `{"companyFilter": {"similar": {"domains": ["seed.com"]}}}`. Filter syntax in [company-search.md](company-search.md). Note: the people themselves are what you pay for; the nested company filter costs nothing extra.
- `positionQuery`: list of title queries (e.g. `["head of growth", "vp marketing"]`); `query`: free-text on name/company.
- `seniority`: `owner`, `founder`, `c-suite`, `partner`, `vp`, `head`, `director`, `manager`, `senior`, `entry`, `intern`.
- `department`: hierarchical slugs — root values like `c-suite`, `engineering-technical`, `product-management`, `design`, `finance`, `marketing`, `sales`, `human-resources`, `operations`, `legal`, `education`, plus sub-departments like `engineering-technical/data-science` or `c-suite/marketing-executive`. A root value includes all its sub-departments. Use `GET /positions/autocomplete?query=…` (free) to map a user's title phrasing.
- `countries`: ISO-2 codes (person location).
- Tenure windows (ISO date-times): `atCurrentCompanyAfter` / `atCurrentCompanyBefore` (company join date), `atCurrentPositionAfter` / `atCurrentPositionBefore` (position start). Good for "recently hired VPs" plays.
- `exclude`: `{positionQuery, countries, domains, seniority, department}` — matching any excludes the person.

### PersonInfo response

`id` (int64 — needed for email finding), `name`, `first_name`, `last_name`, `location`, `socials`, `experiences` (work history incl. company links), `position`, `seniority`, `department`, `image_url`. **No email addresses** — emails come only from the email finder below.

`GET /people?id={id}` re-fetches a person by ID (free-tier lookup of an already-returned person).

## Person lookup by email — `POST /people/lookup` (5 credits per successful call)

Identifies who an email address belongs to (reverse lookup). Resolves the company from the domain, then matches the local part.

```bash
curl -s "https://api.companyenrich.com/people/lookup" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"email": "jane.doe@stripe.com"}'
```

Only successful matches are charged. Returns the best deterministic match.

## Email finder (BETA) — `GET /people/email` (10 credits per newly found email)

Resolves a work email for a person **by CompanyEnrich person ID** (from people search results).

```bash
curl -s "https://api.companyenrich.com/people/email?id=12345&domain=stripe.com" \
  -H "Authorization: Bearer $KEY"
```

- `domain` optional; if omitted, the person's current experience domains are tried in seniority order. If provided, it must match one of the person's experiences.
- Response: `person` summary, `domain`, `status` (`pending` | `found` | `not-found` | `unavailable`), `email`, `certainty` (`unknown` | `medium` | `high` | `very-high`). On `pending`, retry the same call after a short wait — re-accessing an already-found email is not re-charged ("newly accessed" emails are what cost credits).
- Always report the `certainty` alongside the email.

### Bulk email finding — `POST /people/email/bulk` (10 credits per found email)

Up to **1,000** items: `{"items": [{"person_id": 123, "domain": "stripe.com"}, …], "webhook_url": null}`. Worst-case cost is 10 × items — state this and confirm before submitting. Returns a job; poll `GET /people/email/bulk/{jobId}` for status and results.

## Typical lead-gen flow

1. Define target companies (search filters or explicit domains) — confirm company set is right (free count/preview).
2. People search with `domains` or `companyFilter` + seniority/department/position filters, small `pageSize` first to verify relevance.
3. Only after the user approves the contact list, run the email finder on selected person IDs (10 cr per found email — the expensive step).
