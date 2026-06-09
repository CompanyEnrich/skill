# Lists, lookup endpoints & job tracking

All endpoints on this page are **free** (lists CRUD, geo, industries, autocompletes, job status).

## Resolving filter IDs (do this before searching)

Company/people search geo filters need IDs, not names:

- **Countries** — plain ISO-2 codes (`"us"`, `"de"`, `"gb"`). To verify: `GET /geo/countries/{countryCode}` or search `POST /geo/countries` with `{"query": "germ"}`.
- **Regions** — `GET /geo/regions` returns the full list of region IDs (e.g. for "Europe"-style filters).
- **States** — `POST /geo/states` with `{"query": "calif", "countryCodes": ["us"]}` → integer state IDs.
- **Cities** — `POST /geo/cities` with `{"query": "berlin", "countryCodes": ["de"]}` → integer city IDs. Disambiguate by country; if several plausible cities match, ask the user or include all.
- **Industries** — `GET /industries` lists all valid industry values.
- **Keywords / technologies / positions** — `GET /keywords/autocomplete?query=…`, `GET /technologies/autocomplete?query=…`, `GET /positions/autocomplete?query=…` validate the exact terms the database uses. Use these when a filtered search unexpectedly returns 0 matches — the user's term may not be canonical.

These results are stable; cache them within a session instead of re-querying.

## Company lists

Lists store a snapshot of companies from a search, reusable as a `lists` filter in later searches (e.g. to search *within* a saved universe, or exclude already-processed companies).

Requires `capabilities.lists` (check `/me`).

- `GET /lists/companies` — all lists (`id`, `name`, `createdAt`, `originalCount`, `type`).
- `POST /lists/companies` — create from a search: `{"name": "EU fintechs", "count": 500, "search": { ...filter body... }}` (or `"similar": {...}`; `count` ≤ 10,000). Creating a list materializes search results — treat `count` like a search spend and confirm large values with the user.
- `GET /lists/companies/{id}` — list details.
- `PUT /lists/companies/{id}` — rename: `{"name": "New name"}`.
- `DELETE /lists/companies/{id}` — delete (confirm with the user first).

## Job tracking

Async work (bulk enrichment, search exports, bulk email finding) runs as jobs.

- `GET /jobs?page=&pageSize=&status=&type=` — all jobs across types.
- `GET /jobs/{jobId}` — single job details.
- Type-specific lists also exist: `GET /companies/enrich/bulk/jobs`, `GET /companies/search/async/jobs`, `GET /people/search/async/jobs`.

Job lifecycle: `pending` → `processing` → `completing` → `completed` (or `failed`, see `error_message`). Completed jobs expose a `results_url` download link. Poll with backoff (start ~10 s); for long jobs, offer to check back later rather than blocking the session.

## Account — `GET /me`

Returns `userId`, `credits` (`used`, `total` — remaining = total − used), and `capabilities`:

- `lists` (bool) — lists feature available.
- `previews` (bool) — free preview endpoints available (Scale plans).
- `companySearchLimit`, `companySearchAsyncLimit`, `peopleSearchLimit`, `searchTermLimit` — plan limits to respect when building requests.
