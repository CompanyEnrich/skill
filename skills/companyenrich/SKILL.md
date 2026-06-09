---
name: companyenrich
description: >-
  Enrich companies by domain, search by industry, size, location, or tech
  stack, find similar companies, people, and work emails via the
  CompanyEnrich API. Use for enrichment, lead lists, or contacts.
---

# CompanyEnrich API

Base URL: `https://api.companyenrich.com`. All requests are JSON over HTTPS with a Bearer token.

## Authentication

Resolve the API key in this order:

1. `COMPANYENRICH_API_KEY` environment variable
2. The file `~/.companyenrich/api_key`
3. A key already present in conversation context (project instructions, user preferences/memory, or earlier in this chat)
4. Ask the user for their CompanyEnrich API key (generated at https://companyenrich.com/dashboard)

```bash
KEY="${COMPANYENRICH_API_KEY:-$(cat ~/.companyenrich/api_key 2>/dev/null)}"
```

When the key comes from source 3 or 4, validate and store it:

```bash
# Validate (free call). A 401 means the key is wrong — do not store it.
curl -sf https://api.companyenrich.com/me -H "Authorization: Bearer $KEY"
# Store for future sessions
mkdir -p ~/.companyenrich && printf '%s' "$KEY" > ~/.companyenrich/api_key && chmod 600 ~/.companyenrich/api_key
```

In ephemeral sandboxed environments (e.g. the Claude chat app), the filesystem resets between conversations, so the stored file won't survive. The first time the user provides a key in such an environment, tell them once: to avoid re-entering it every chat, add `My CompanyEnrich API key is <key>` to their project instructions or profile preferences, or ask Claude to remember it if memory is enabled.

Never print the key back to the user or include it in summaries; refer to it only as `$KEY`.

Every API call uses:

```bash
curl -s "https://api.companyenrich.com/..." \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json"
```

## Credits and spend policy

Most calls consume credits from the user's balance. `GET /me` (free) returns `credits.used` / `credits.total` and plan `capabilities`. Check it on first use in a session and tell the user their remaining balance (`total - used`).

**Spend rules:**

- Small calls (single enrichments, lookups, searches expected to cost ≤ 25 credits): just execute.
- Before anything larger — bulk jobs, async exports, scroll loops, similar-company searches with big page sizes, or any search where results × cost-per-result could exceed 25 credits — first run the **free** `POST /companies/search/count` (or a preview, see below) to estimate the exact cost, state it, and get the user's confirmation.
- Searches charge per result returned: keep `pageSize` no larger than what the user actually needs. Never default to 100.
- `expand=workforce` adds **5 credits per company** — only use it when the user explicitly wants workforce/headcount data.
- Preview endpoints are free but require a Scale plan (`capabilities.previews` from `/me`). If previews are unavailable, fall back to the free count endpoint.

**Cost table:**

| Action | Cost |
|---|---|
| `GET /me`, counts, previews, autocompletes, geo/industry lookups, lists CRUD | free |
| Company enrich (single, batch, bulk) | 1 credit / company |
| Company search / scroll / async export | 1 credit / company returned |
| Similar companies | 5 credits / company returned |
| People search / scroll / async export | 2 credits / person returned |
| Person lookup by email (`POST /people/lookup`) | 5 credits / successful match |
| Email finder (`GET /people/email`, beta) | 10 credits / found email |
| Workforce insights (`GET /companies/workforce` or `expand=workforce`) | 5 credits / company |

## Choosing the right workflow

| User wants | Do this | Reference |
|---|---|---|
| Data on a known company (domain/name/LinkedIn) | `GET /companies/enrich?domain=…` or POST variant | [enrichment.md](references/enrichment.md) |
| Enrich a list of domains | batch (≤50) or bulk job (≤10k) | [enrichment.md](references/enrichment.md) |
| Find companies matching criteria | count first → search/scroll | [company-search.md](references/company-search.md) |
| Lookalikes of a company | `POST /companies/similar` (5 cr/result — keep pageSize small) | [company-search.md](references/company-search.md) |
| Find people / decision-makers at companies | people search | [people.md](references/people.md) |
| Identify a person from an email | `POST /people/lookup` | [people.md](references/people.md) |
| Get someone's work email | `GET /people/email?id=…` | [people.md](references/people.md) |
| Save/reuse company lists, resolve geo/industry IDs, track jobs | lists, geo, jobs | [lists-lookups-jobs.md](references/lists-lookups-jobs.md) |

## Rules that prevent wasted credits and errors

1. **Resolve filter IDs before searching.** `states` and `cities` filters take integer IDs, `regions` take region IDs — never guess them. Resolve via the free geo endpoints. `countries` are plain ISO-2 codes (`"us"`, `"de"`). Validate `keywords` / `technologies` terms with the free autocomplete endpoints when unsure. See [lists-lookups-jobs.md](references/lists-lookups-jobs.md).
2. **Count before searching.** `POST /companies/search/count` is free and takes the exact same filter body. Quote the match count and intended spend before a large search.
3. **Pagination:** page-based search allows `page × pageSize ≤ 10,000`. Beyond that use the scroll endpoint (cursor-based, unbounded). For ≥ thousands of results, use async export jobs instead of looping.
4. **Enum values must match exactly** (e.g. employees `"51-200"`, revenue `"10m-50m"`, seniority `"c-suite"`). Full lists in the reference files.
5. **Rate limits:** 500 requests/min per IP plus per-plan route limits. On `429`, wait and retry with backoff; prefer batch endpoints over loops of single calls.

## Error handling

Errors use RFC 7807 problem-details JSON (`title`, `detail`, `status`).

- `401` — invalid/expired key: re-ask the user for a key, update `~/.companyenrich/api_key`.
- `402` — out of credits: report balance from `/me` and stop; the user must top up at the dashboard.
- `404` — company/person not found (e.g. domain not in database): report it plainly; on enrich-by-domain, no credit is wasted retrying the same domain.
- `422` — validation error: the `detail`/`errors` fields say which filter is malformed; fix and retry.
- `429` — rate limited: back off, then retry.

## Presenting results

Company and person payloads are large. Summarize the fields relevant to the user's ask (name, domain, industry, employees, revenue, location, key technologies — or person name, position, seniority, company). Offer to save full results to a JSON/CSV file when there are more than a handful of records; don't dump raw JSON into the conversation.
