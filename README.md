# CompanyEnrich skill

Research companies and people from Claude Code, Codex, and other agents using your CompanyEnrich API key. The skill supports enrichment, filtered and semantic search, lookalikes, workforce history, work-email discovery, and downloadable results. [V2 API specification](https://api.companyenrich.com/openapi/v2.json)

## Quick install

Run this from your project directory with Node.js installed.

```sh
npx skills add CompanyEnrich/skill
```

If you use GitHub CLI, run this from your Git repository for Claude Code. For Codex, replace `claude-code` with `codex`.

```sh
gh skill install CompanyEnrich/skill companyenrich --agent claude-code
```

Set `COMPANYENRICH_API_KEY` in your agent's environment. You can generate a key in the [CompanyEnrich dashboard](https://companyenrich.com/dashboard).

## Example requests

- *"Enrich stripe.com and summarize the company"*
- *"Find B2B SaaS companies in Germany with 51–200 employees using HubSpot"*
- *"Find 10 companies similar to notion.so"*
- *"Find heads of marketing at these 20 domains and get their work emails"*
- *"Preview companies building payment infrastructure for marketplaces, then estimate the cost of exporting 100 matches to CSV"*

The skill checks your credit balance, uses free counts and eligible previews to scope searches, and estimates the cost before larger requests.

## Other install options

### Option A — Claude Code plugin

```
/plugin marketplace add companyenrich/skill
/plugin install companyenrich@companyenrich
```

### Option B — copy the skill folder

Copy `skills/companyenrich/` into your skills directory:

- Per-user: `~/.claude/skills/companyenrich/`
- Per-project: `<project>/.claude/skills/companyenrich/`

### Option C — Claude desktop / web app (chat)

Download [`companyenrich-skill.zip`](https://github.com/CompanyEnrich/skill/releases/latest/download/companyenrich-skill.zip) from the latest release, then in the Claude app go to **Customize → Skills → + → Upload a skill** and upload it.

### Releases

Prebuilt archives for every version are on the [Releases page](https://github.com/CompanyEnrich/skill/releases):

- [`companyenrich-skill.zip`](https://github.com/CompanyEnrich/skill/releases/latest/download/companyenrich-skill.zip) — the bare skill, for Claude app uploads or manual installs in any Agent Skills-compatible tool
- [`companyenrich.plugin`](https://github.com/CompanyEnrich/skill/releases/latest/download/companyenrich.plugin) — the full plugin bundle (manifest + skill), for Claude plugin installs

## Use with Codex and other agents

The skill follows the open [Agent Skills](https://agentskills.io) standard (`SKILL.md`), so it also works in OpenAI Codex, Gemini CLI, and other compatible agents — no changes needed.

**Codex** (CLI, IDE extension, or app): copy or symlink `skills/companyenrich/` to:

- Per-user: `~/.agents/skills/companyenrich/`
- Per-project: `<repo>/.agents/skills/companyenrich/`

Invoke it with `$companyenrich`, or just describe what you want and Codex picks it up automatically. The included `agents/openai.yaml` provides Codex app metadata (icon, brand color, default prompt).

> **Note:** Codex CLI sandboxes shell commands with network access disabled by default. Approve the API calls when prompted, or enable network access for the workspace — otherwise requests to `api.companyenrich.com` will fail.

## First use

Set `COMPANYENRICH_API_KEY` in the environment where your agent runs, or supply a key on first use. The skill validates it with the free `GET /v2/me` endpoint. For reuse on your machine, it can read a validated key from `~/.companyenrich/api_key` (mode `0600`). The environment variable takes precedence.

To rotate or remove a stored key: `rm ~/.companyenrich/api_key`.

In a sandbox that resets between conversations, configure the key through the host's secret settings when available.

## Credits

Company search costs 1 credit per standard result, 2 per semantic result, or 5 per lookalike result. People search costs 2 per result, and a newly accessed work email costs 10. Optional expansions add charges, and an empty paid search page costs one result's base price. For example, five lookalikes cost 25 credits, or 30 if you also request technologies for each company.

The skill asks for approval before work that could exceed 25 credits and before creating a bulk job or search export, unless you already approved its scope and budget. Counts are free, and previews are free on eligible plans.

## What's inside

```
skills/companyenrich/
├── SKILL.md                      # core workflow: auth, credit policy, endpoint routing
├── references/
│   ├── enrichment.md             # domain, property and ID lookups, domain batches, workforce
│   ├── company-search.md         # filters, semantic and lookalike queries, cursor pagination
│   ├── people.md                 # current and past employment, email enrichment and discovery
│   └── lookups-and-batches.md    # filter lookups, bulk enrichment, search exports and downloads
├── agents/openai.yaml            # Codex app metadata (icon, brand color, default prompt)
└── assets/                       # logo files used by the Codex app
```

## Support

For API and account questions, contact [CompanyEnrich support](mailto:support@companyenrich.com).

## License

[MIT](LICENSE)
