---
name: hiringsai-tools
description: Run Hirings AI's free developer and business tools over a real API or MCP instead of reimplementing them. Use when the user asks you to lint a commit message, build a UTM link, make a slug, generate a Dockerfile, check an .env file, explain a cron expression, diff JSON, dedupe a list, convert units, build a color system, make an invoice, chart a CSV, test a regex, design a database schema, build a SQL query, draft an email template, plan a meeting across timezones, or run any of the 24 runnable tools at hiringsai.com. No account or API key is needed.
---

# Hirings AI tools

Hirings AI (https://hiringsai.com) publishes its website tools over a public JSON API and an MCP server, so an agent can run a tool and get the real result instead of approximating it. Everything here is free and needs no account, key, or sign-in.

## Two ways in

### REST (simplest)

```
POST https://hiringsai.com/api/v1/tools/{slug}/run
Content-Type: application/json

{"input": { ...fields for that tool... }}
```

Success: HTTP 200, body `{"slug": "...", "result": {...}, "ms": 0}`.

Discover tools and their input schemas:

- `GET https://hiringsai.com/api/v1/tools` - full catalogue. Each tool carries `runnable` (boolean) and `input_schema` (JSON Schema) for the runnable ones.
- `GET https://hiringsai.com/api/v1/tools?runnable=true` - only the runnable tools.

Errors you can hit, with the machine-readable `error` code in the body:

- `400 bad_input` - empty input, non-JSON body, unknown field, wrong type, bad enum value. The message names the offending field; fix and retry.
- `404 not_found` - unknown slug. List the catalogue and pick a real slug.
- `413 too_large` - input over 100 KB. Trim the input.
- `422 not_runnable` - the tool exists but only runs in the browser today. Send the user to https://hiringsai.com/tools/{slug}/ instead.
- `429 rate_limited` - 120 runs per minute per client. Back off and retry.

### MCP

Server URL: `https://hiringsai.com/mcp` (streamable HTTP, no auth).

Client config example:

```json
{
  "mcpServers": {
    "hiringsai": { "url": "https://hiringsai.com/mcp" }
  }
}
```

The server exposes `list_tools`, `get_tool`, `run_tool` (takes `{slug, input}`), and one tool per runnable slug named `tool_{slug_with_underscores}` (for example `tool_git_commit_doctor`). All are read-only: they compute and return a result, and change nothing on the site or anywhere else.

## Runnable tools (verified live)

Slugs are the current live set; re-check `?runnable=true` because the set grows.

| Slug | What it returns |
| --- | --- |
| git-commit-doctor | Diagnoses commit messages against Conventional Commits, with rewrites. Input: `messages` (list). |
| utm-link-builder | Tagged URLs from `urls` + campaign `values`, with cleanup warnings. |
| slug-seo-checker | URL slug from a title, plus findings from Google's URL guidance. Input: `title`, optional `mode`, `url`. |
| dockerfile-builder | A production Dockerfile for a stack (multi-stage, non-root). |
| env-config-checker | .env parse problems, duplicate keys, secret patterns, production risks. Input: `env`. |
| cron-schedule-builder | Plain-English explanation of a cron expression and next runs in a timezone. `count` must be one of 10, 20, 50. |
| regex-workshop | Regex matches with groups and index ranges, explanation, optional replace. Refuses catastrophic-backtracking patterns with `400`. |
| json-data-studio | Validate, repair, query and convert JSON. Input capped at 100 KB; deep nesting returns `400`. |
| json-diff-checker | Semantic JSON diff with exact paths. Input capped at 12 KB in unordered-array mode. |
| csv-to-chart | An SVG chart (bar, stacked, line, area, scatter, pie, donut) from CSV text. |
| color-system-builder | Accessible color system from one brand hex: shades, contrast pairs, CSS variables. Input: `brand_hex`. |
| changelog-page-maker | A grouped changelog HTML page from release-note entries. |
| file-renamer-batch | A rename plan/script for a list of file names. Plans only; renames nothing. |
| data-dedupe-cleaner | Deduplicates CSV/list text by chosen columns with normalization options. |
| currency-unit-converter | Unit conversion, and currency conversion using a rate the caller supplies (no live rates). |
| invoice-generator | Invoice text/CSV from line items with whole-cent totals. |
| http-request-builder | curl, fetch, Node and Python code for a request. Builds code only; never sends the request. |
| survey-results-analyzer | Distributions, percentages and stats from survey CSV. |
| inventory-reorder-calc | Reorder list with suggested quantities from stock CSV. |
| subscription-cost-auditor | Monthly/annual burn, per-category totals, costliest items from a subscription list. |
| database-schema-designer | PostgreSQL/MySQL/SQLite CREATE TABLE SQL, foreign keys, indexes, ER diagram and data dictionary from plain-text tables. Input: `schema`. |
| sql-query-builder | A clean SELECT query from tables, columns, joins, filters, ordering and limits. Input: `schema`, optional `columns`, `joins`, `wheres`. |
| email-template-builder | Subject lines, preview text and a body for outreach, follow-up, announcement, newsletter and more, in a chosen tone and length. Input: `point`. |
| timezone-scheduler | Meeting start times that fit everyone's working hours across up to 12 zones, with daylight-saving warnings for the exact date. Input: `date`, `zones`. |

Fetch `input_schema` for the exact fields before your first call to a tool; required fields are marked there.

## Example

```
curl -s -X POST https://hiringsai.com/api/v1/tools/git-commit-doctor/run \
  -H 'Content-Type: application/json' \
  -d '{"input": {"messages": ["fixed stuff.", "feat(api): add run endpoint"]}}'
```

The first message is flagged (vague, no type), the second passes.

## Notes

- All tools are deterministic utilities. They do not browse the web, call paid services, or store your input.
- The full 90-tool catalogue lives at https://hiringsai.com/tools/ for browser use; only the slugs above run over the API/MCP today.
- API docs: https://hiringsai.com/developers/tools-api/
