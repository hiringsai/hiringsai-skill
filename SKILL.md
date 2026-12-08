---
name: hiringsai-tools
description: >-
  Run any of HiringsAI's 139 free tools over HTTP or MCP - no account, no key.
  Use when a task needs utilities like JSON/YAML/format conversion, regex
  testing, cron parsing, hashing, JWT decoding, diffing, SEO checks, sitemap
  audits, email and prompt drafting, AI text generation, or image and design
  work (resize, crop, filters, compress, EXIF, palette, QR codes, headshots,
  brand kits, logos, memes, thumbnails, social posts, UI screenshots-to-clones).
  Covers development, content, design and business automation jobs.
---

# HiringsAI tools

139 free utility tools from HiringsAI (hiringsai.com), all runnable over one
HTTP call or one MCP call. No account, no API key.

Every tool and limit below was checked live against the service when this file
was written. The authoritative list is `GET https://hiringsai.com/api/v1/tools`
- if this file and the catalogue disagree, trust the catalogue.

## How to run a tool

### HTTP

```
curl -X POST https://hiringsai.com/api/v1/tools/<slug>/run \
  -H "content-type: application/json" \
  -d '{"input":{...}}'
```

- A good call returns 200 with `{"slug", "result", "ms"}`.
- `GET /api/v1/tools` returns the full catalogue; each entry has a `runnable`
  flag and an `input_schema` describing the exact input fields.
- Errors: `400 bad_input` (missing/wrong field - the message says why),
  `404 not_found` (no such slug), `413 too_large` (body over the ~100 KB cap),
  `422 not_runnable` (slug exists but runs only in the browser),
  `429 rate_limited`. Limits: 120 runs/minute per client; AI-model tools are
  limited to 20 requests/minute per client and share a daily allowance
  (~8,000 units). Cross-site browser calls are refused (`403
  origin_not_allowed`); call from a server or CLI.
- Send a normal browser or curl user-agent - default library agents (for
  example Python urllib's) get a blanket 403 from the CDN.

### MCP

`POST https://hiringsai.com/mcp` (JSON-RPC, MCP streamable HTTP). Methods:
`tools/list` and `tools/call`. Exposed names: `list_tools`, `get_tool`,
`ai_complete`, `run_tool` (arguments `slug` and `input`), plus one entry per
runnable slug named `tool_<slug_with_underscores>`, each with a real input
schema and marked read-only.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call",
 "params":{"name":"tool_slug_seo_checker","arguments":{"slug":"my-post-title"}}}
```

### ai_complete

`ai_complete` generates text with HiringsAI's Llama 3.1 8B model (HTTP MCP
only - it is not one of the 139 REST tools). One input field: `prompt`
(string, up to about 4,000 characters). Rate limited to 20 requests/minute per
client; shares the AI daily allowance.

## Notes that save you a call

- Tools that read a URL (sitemap audits, webhook tester, metadata readers)
  fetch it from HiringsAI's servers - the URL must be publicly reachable.
- The design tools are a workflow, not one-shots: `create-design` (with a
  `name`; or `apply-template` / `generate-design` for a preset start) returns
  a `design_id`; `add-text` / `add-image` return a `layer_id`; `list-layers`,
  `reorder-layer`, `resize-design` and `export-design` take those ids. Export
  renders SVG (no PNG in v1). Designs, brand kits and assets are stored on
  HiringsAI's servers under their ids.
- `list-templates` returns the slugs `apply-template` accepts (for example
  `logo-maker`, `meme-generator`, `youtube-thumbnail-maker`,
  `social-post-story-maker`); template `text` values are strings, not arrays.
- `ai-headshot-generator`: `style` must be `studio`, `office`, `outdoor` or
  `plain`, and the source image should be at least ~512 px wide.
- Batch image tools take `images[]` with `data_base64` per image.
- 35 tools send input to an AI model on HiringsAI's servers; the rest run
  deterministic code.

## Tools by suite

### Build (35)

- `api-endpoint-designer` - Name a resource and get a REST endpoint plan - routes, methods, status codes, example payloads - plus an OpenAPI 3 YAML export. Free, no account.
- `browser-compat-checker` - List the web platform features you use and get a support matrix across Chrome, Firefox, Safari and Edge - with fallback notes. Free, no account.
- `changelog-page-maker` - Turn release notes into a clean, grouped changelog page you can preview and copy as a single HTML page. Free, no account.
- `code-converter` - Convert data between JSON, YAML, CSV and query-string formats with exact, reversible output. Free, no account.
- `code-explainer` - Paste code and get a plain-English explanation of what it does, plus a structural breakdown. Free, no account.
- `color-system-builder` - Build an accessible color system from one brand color: shades, contrast-checked pairs, and CSS variables to paste. Free, no account.
- `component-generator` - Pick a component - button, card, alert, badge or navbar - set the label and tone, and copy production-ready HTML+CSS. Free, no account.
- `crud-app-scaffolder` - Name your entity and its fields; get the schema, REST routes and a working list/form UI as copyable files. Free, no account.
- `csv-to-chart` - Free CSV to chart maker: bar, stacked, line, area, scatter, pie and donut charts with several series, number and date detection, skipped-cell report, PNG and SVG export and a text description. Runs in your browser.
- `dashboard-builder` - Paste a CSV of your metrics and get a KPI dashboard - totals, trends, top rows - as a live view plus a standalone HTML file. Free, no account.
- `database-schema-designer` - Free database schema designer: describe tables in plain text, get PostgreSQL, MySQL or SQLite CREATE TABLE SQL, foreign keys, indexes, an ER diagram and a data dictionary. Runs in your browser.
- `dockerfile-builder` - Generate a production-grade Dockerfile for your stack: multi-stage, non-root, cached layers. Free, no account.
- `email-template-builder` - Build professional email templates - outreach, follow-up, announcement, newsletter - with subject lines and preview text. Free, no account.
- `env-config-checker` - Free .env file checker in your browser: parse and quoting problems, duplicate keys, live secret patterns, production risks, undefined ${VAR} references and a comparison with .env.example. Findings never show values.
- `figma-to-code` - Turn a Figma frame into clean HTML and CSS - export the frame as SVG and paste it here. Free, no account.
- `font-pairing-lab` - Pick a mood and get heading + body font pairings with a live specimen, rationale, and the exact CSS to use them. Free, no account.
- `form-builder` - Describe fields and get a working HTML form - labels, types, required marks, validation attributes - exported as one file. Free, no account.
- `git-commit-doctor` - Diagnose commit messages against Conventional Commits and good-message practice, with rewrites. Free, no account.
- `icon-logo-studio` - Type a name, pick a shape and palette, and get a clean SVG monogram - crisp at every size, copyable as markup or a data URI. Free, no account.
- `json-data-studio` - Free JSON formatter, validator and repair tool: line and column errors, visible auto-repair, JSONPath-style query, tree and table views, sort and filter, schema and TypeScript inference, flatten and unflatten, CSV export. Runs in your browser.
- `landing-page-maker` - Fill in your headline, subhead, CTA and three features; get a clean standalone landing page HTML file to host anywhere. Free, no account.
- `mock-api-runner` - Define routes - method, path, status, JSON body - and dry-run requests against them in the page, with latency and per-route fetch snippets. Free, no account.
- `og-preview-card-maker` - Free Open Graph card maker in your browser: a 1200x630 PNG export, matching og: meta tags with correct escaping, and a checker for existing page heads.
- `pricing-page-builder` - Describe your tiers and get a clean pricing page - monthly/yearly toggle math included - exported as one standalone HTML file. Free, no account.
- `prompt-to-app` - Describe a small app in one sentence; get a working single-file HTML app you can preview instantly and download. Free, no account.
- `readme-generator` - Generate a complete, professional README.md from a few answers about your project. Free, no account.
- `regex-workshop` - Test regular expressions with live highlighting, capture groups and replace previews.
- `rss-monitor` - dashboard-builder
- `slug-seo-checker` - Free URL slug maker and checker in your browser: slugs from titles in any language, findings from Google's URL structure guidance (hyphens, case, fragments, parameters, percent encoding) and a percent-encoded link.
- `sql-query-builder` - Build SELECT queries visually - tables, columns, joins, filters, ordering, limits - and copy clean SQL. Free, no account.
- `status-page-starter` - Compose a service status page - components, live states, an optional incident - and export it as one standalone HTML file. Free, no account.
- `support-ticket-triage` - uptime-ping-checker
- `ui-clone-from-screenshot` - Drop a UI screenshot; get an editable HTML and CSS approximation to start from. Free, no account.
- `uptime-ping-checker` - rss-monitor
- `webhook-tester` - Build webhook payloads, sign them with HMAC, and get the exact curl command to fire them. Free, no account.

### Design (49)

- `ad-creative-maker` - Create a new design from the ad-creative-maker preset (canvas size and starter layers).
- `add-image` - Add an image layer from a URL or data URL (small assets only; max ~2 MB data URL).
- `add-shape` - Add a rect, circle, ellipse or line layer.
- `add-text` - Add a text layer.
- `adjust-image` - Set an image layer filter: grayscale, sepia, warm, cool, contrast, fade, or none.
- `ai-headshot-generator` - Generate a headshot from a photo.
- `align-elements` - Align layers on the canvas: left|center|right|top|middle|bottom.
- `apply-brand-kit` - Apply kit colors and fonts to a design (background, text font/color, shape fill).
- `apply-color-palette` - Apply a named palette (modern, warm, nature, bold, pastel, mono): background gets the lightest color, text the darkest, shapes the accent.
- `apply-photo-filter` - Alias of adjust-image.
- `apply-template` - Reset canvas size and starter layers from a preset (replaces layers).
- `apply-text-style` - Set font, size, color, weight or align on a text layer.
- `brand-kit-builder` - Create a brand kit from a style: palette plus heading/body fonts.
- `business-card-stationery-maker` - Create a new design from the business-card-stationery-maker preset (canvas size and starter layers).
- `collage-grid-maker` - Create a new design from the collage-grid-maker preset (canvas size and starter layers).
- `create-brand-kit` - Save a brand kit: colors, fonts, logo URL.
- `create-design` - Create a blank design document.
- `duplicate-design` - Copy a design under a new id.
- `export-design` - Render a design to SVG. PNG export is not in v1.
- `flyer-poster-maker` - Create a new design from the flyer-poster-maker preset (canvas size and starter layers).
- `generate-design` - Create a starter design from a short brief: picks a preset and palette by keywords (deterministic, no AI).
- `get-brand-kit` - Fetch a brand kit.
- `get-design` - Fetch a design document as JSON.
- `group-elements` - Assign layers to a named group (or null to ungroup).
- `image-resizer-batch-converter` - Resize PNG/JPEG images in bulk (same engine as the image-batch-resizer catalogue tool).
- `infographic-carousel-maker` - Create a new design from the infographic-carousel-maker preset (canvas size and starter layers).
- `invitation-greeting-card-maker` - Create a new design from the invitation-greeting-card-maker preset (canvas size and starter layers).
- `label-sticker-maker` - Create a new design from the label-sticker-maker preset (canvas size and starter layers).
- `list-assets` - List stored assets.
- `list-designs` - List stored designs (id, name, size, created).
- `list-fonts` - Fonts available to text layers (Google Fonts).
- `list-layers` - Layers of a design, bottom to top.
- `list-templates` - List the design presets.
- `logo-maker` - Create a new design from the logo-maker preset (canvas size and starter layers).
- `meme-generator` - Create a new design from the meme-generator preset (canvas size and starter layers).
- `presentation-pitch-deck-maker` - Create a new design from the presentation-pitch-deck-maker preset (canvas size and starter layers).
- `profile-picture-maker` - Create a new design from the profile-picture-maker preset (canvas size and starter layers).
- `qr-code-design-maker` - Create a new design from the qr-code-design-maker preset (canvas size and starter layers).
- `remove-background` - Remove an image background.
- `reorder-layer` - Move a layer up, down, to top or to bottom in the stack.
- `resize-design` - Change canvas size (layers are not scaled).
- `search-stock-media` - Search stock photos.
- `social-banner-cover-maker` - Create a new design from the social-banner-cover-maker preset (canvas size and starter layers).
- `social-post-story-maker` - Create a new design from the social-post-story-maker preset (canvas size and starter layers).
- `suggest-color-palette` - Return a named palette (modern, warm, nature, bold, pastel, mono).
- `suggest-font-pairing` - Heading/body font pairings from the design font list.
- `upload-asset` - Store an asset for reuse across designs.
- `watermark-photo-branding` - Create a new design from the watermark-photo-branding preset (canvas size and starter layers).
- `youtube-thumbnail-maker` - Create a new design from the youtube-thumbnail-maker preset (canvas size and starter layers).

### Automate (27)

- `changelog-digest-maker` - Turn a raw commit list or messy changelog into a clean grouped release digest: features, fixes, breaking changes, in copy-ready Markdown. Free, no account.
- `cron-schedule-builder` - Free cron expression builder and checker: plain-English explanation, field-by-field breakdown, next runs in any timezone with daylight saving, warnings for the day-of-month and day-of-week union rule, Quartz conversion, crontab line. Runs in your browser.
- `currency-unit-converter` - Convert units instantly and currencies at rates you control. Free, no account. It runs in your browser; nothing is uploaded.
- `data-dedupe-cleaner` - Free CSV and list deduplicator: choose match columns, ignore case, spaces, punctuation, accents or phone formatting, keep first, last or most complete row, merge empty cells, review near duplicates, see every removed line. Runs in your browser.
- `email-parser` - Free email source parser in your browser: decodes encoded headers, base64 and quoted-printable bodies, nested MIME parts and attachment names, shows the routing path and reports malformed MIME. Nothing is uploaded, links are not opened.
- `file-renamer-batch` - Free batch file rename script maker in your browser: find and replace with regex, prefix, suffix, numbering, case, collision checks, a bash script with an undo script and a PowerShell script.
- `form-to-sheet-bridge` - Generate a form plus the Google Apps Script that appends every submission as a row in your spreadsheet. Free, no account, no middleman service.
- `glossary-style-checker` - Check writing against your own glossary and banned-term list: inconsistent capitalization, forbidden words, and preferred-term violations. Free, no account.
- `handoff-doc-builder` - Build a complete project handoff document: context, state, decisions, access, risks, and first actions. Free, no account.
- `http-request-builder` - Free HTTP request builder in your browser: methods, query parameters, headers, Bearer and Basic auth, JSON, form and raw bodies, with request checks and code for curl, fetch, Python requests and Node.
- `image-batch-resizer` - Resize a whole folder of images at once - set a max width or height, pick a format and quality, download every result. Free, no account. It runs in your browser; nothing is uploaded.
- `inventory-reorder-calc` - Paste stock levels and reorder points; get the exact reorder list with suggested quantities and days-of-stock-left. Free, no account.
- `invoice-generator` - Free invoice generator in your browser: line items, discount, tax, exact whole-cent totals, print or save as PDF, copy as text and a CSV download.
- `json-diff-checker` - Free JSON diff checker: semantic compare with exact paths, type changes, array matching by id or ignoring order, ignore paths, number tolerance, JSON5-style comments, RFC 6902 JSON Patch export and a Markdown report. Runs in your browser.
- `lead-enrichment-draft` - Paste rough notes on a lead; get structured talking points and a personalized outreach draft. Free, no account.
- `meeting-notes-formatter` - Turn raw meeting notes into a clean minutes document: attendees, decisions, and action items with owners and dates extracted. Free, no account.
- `onboarding-checklist-maker` - Generate a complete onboarding checklist for a new hire, client or vendor - role-aware, sectioned, checkable, exportable. Free, no account.
- `pdf-form-extractor` - Upload a fillable PDF and get its form fields back - names, types, a blank CSV template and a JSON skeleton. Free, no account. It runs in your browser; nothing is uploaded.
- `prompt-to-workflow` - Describe an automation in plain words; get a structured workflow - trigger, steps, conditions - as a readable plan and downloadable JSON. Free, no account.
- `qr-batch-generator` - Paste one URL or text per line and get a real, scannable QR code for each - generated locally, downloadable per item. Free, no account.
- `sitemap-audit-lite` - Free sitemap checker in your browser: well-formed XML, urlset and sitemapindex, loc, lastmod, changefreq and priority rules, single host, 50,000 URL limit and duplicates, with line numbers.
- `social-caption-batch` - Draft a batch of social captions per platform with tone and language control, plus optional AI generation. Free, no account.
- `subscription-cost-auditor` - List your subscriptions and see the real monthly and annual burn, per-category totals, and the costliest items. Free, no account.
- `survey-results-analyzer` - Paste survey responses (CSV) and get instant distributions: answer counts, percentages, numeric stats and free-text summaries. Free, no account.
- `timezone-scheduler` - Free timezone meeting planner: add cities, set working hours per person, see start times that fit everyone, daylight-saving warnings for the exact date, copy the schedule or download an .ics file. Runs in your browser.
- `utm-link-builder` - Free UTM link builder in your browser: nine campaign parameters, bulk links, existing query parameters kept, exact encoding, required-field checks and a CSV download.
- `workflow-mapper` - Define steps and branch targets explicitly and get a real flow graph as SVG - with validation for dead targets, unreachable nodes, terminals and cycles. Free, no account.

### Computer (28)

- `bookmark-organizer` - Paste a bookmark export or a list of URLs and get them deduplicated, grouped by website, with dead-parameter tracking junk stripped. Free, no account.
- `competitive-scan` - Turn competitor notes into a positioning matrix and gap analysis, with optional AI synthesis. Free, no account.
- `contract-clause-explainer` - Paste a contract clause and get a plain-English breakdown: what it says, what it means for you, and the questions to ask. Free, no account. Not legal advice.
- `cover-letter-draft` - Draft a cover letter from the role, your results and your reason for applying, with a live word count. Free, no account.
- `data-story-writer` - Turn metrics into a narrative: headline finding, context, comparison, and the so-what - structured for execs who skim. Free, no account.
- `doc-to-slides` - Convert a document into a slide structure: headings become slides, paragraphs become bullets, with density control. Free, no account.
- `email-thread-summarizer` - Paste a long email thread and get the decisions, open questions, action items, and who said what - locally, no upload. Free, no account.
- `file-conversion-desk` - Convert images between PNG, JPEG and WebP, turn images into Base64 or data URIs, and rasterize SVG to PNG at any scale. Free, no account. Images convert in your browser; documents and spreadsheets are built on our server and not stored.
- `grant-proposal-outline` - Structure a grant proposal: needs statement, goals, methods, evaluation, budget narrative - in the order funders score. Free, no account.
- `image-shelf-catalog` - Turn a folder of product or inventory photos into one labeled contact sheet with filenames and numbers. Free, no account. It runs in your browser; nothing is uploaded.
- `interview-question-bank` - Build a structured interview kit for any role: calibrated questions by competency, follow-ups, and a scoring rubric. Free, no account.
- `job-description-writer` - Generate a complete, structured job description from the role essentials: responsibilities, requirements, salary band and benefits. Free, no account.
- `lesson-plan-builder` - Build a structured lesson plan: objectives, hook, instruction, practice, assessment, and timing. Free, no account.
- `meeting-transcript-cleaner` - Clean a raw meeting transcript: strip timestamps and filler, merge broken lines, and get readable dialogue with a summary skeleton. Free, no account.
- `pdf-summarizer` - Drop a PDF; get the text pulled out and a tight summary with the key points. Free, no account. The PDF is read in your browser. The local summary stays on your device; the AI summary sends the first 3000 characters of the text to our server only when you ask for it.
- `pitch-deck-content` - Generate the slide-by-slide content for a pitch deck: problem, solution, market, traction, team, ask - with the numbers each slide needs. Free, no account.
- `policy-doc-drafter` - Draft a workplace policy document: purpose, scope, policy statements, procedures, and enforcement - with the sections auditors expect. Free, no account.
- `press-release-draft` - Draft a properly structured press release: headline, dateline, lead, quotes, boilerplate. Free, no account.
- `research-brief` - Turn pasted sources and notes into a structured research brief: question, findings, gaps, next steps - with optional AI synthesis. Free, no account.
- `resume-tailor` - Tailor your resume to a job description: keyword gap analysis, bullet rewriting guidance, and a match checklist. Free, no account, no invented achievements.
- `screenshot-annotator` - Mark up a screenshot with arrows, boxes, freehand pen and text, then download the flattened PNG. Free, no account. It runs in your browser; nothing is uploaded.
- `slide-outline-maker` - Turn a topic and audience into a slide-by-slide deck outline with titles, key points, and speaker notes. Free, no account.
- `study-guide-maker` - Turn topic notes into an active-recall study guide: key terms, self-test questions, and a spaced review plan. Free, no account.
- `travel-brief` - Build a one-page travel brief: itinerary skeleton, bookings checklist, documents, and day-by-day structure. Free, no account.
- `voice-memo-to-text` - Turn a voice memo into clean text. Upload or record right on the page; transcription runs on HiringsAI's own endpoint. Free, no account.
- `webpage-to-clean-text` - Paste raw page HTML and get clean, readable text - scripts, styles and markup stripped, entities decoded, with word count and reading time. Free, no account.
- `weekly-report-compiler` - Turn scattered bullet points into a clean weekly status report: wins, in-progress, blockers, next week. Copy-ready in seconds. Free, no account.
- `youtube-notes` - Paste a video transcript (timestamps optional) and get structured notes: chapters, key lines and a copy-ready summary. Free, no account.

## Tested quick reference

Working calls as of this file's last update:

```
# clean JSON (HTTP)
curl -X POST https://hiringsai.com/api/v1/tools/json-cleaner/run \
  -H "content-type: application/json" \
  -d '{"input":{"json":"{\"a\":1,}"}}'
# -> {"slug":"json-cleaner","result":{"ok":true,...},"ms":...}

# generate text (MCP)
curl -X POST https://hiringsai.com/mcp -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"ai_complete","arguments":{"prompt":"Write a haiku about JSON"}}}'

# design workflow (HTTP): create, layer, export
curl -X POST https://hiringsai.com/api/v1/tools/create-design/run \
  -H "content-type: application/json" -d '{"input":{"name":"my-design","width":800,"height":600}}'   # -> design_id
curl -X POST https://hiringsai.com/api/v1/tools/add-text/run \
  -H "content-type: application/json" -d '{"input":{"design_id":"<id>","text":"Hello"}}'  # -> layer_id
```

---
Source: HiringsAI (hiringsai.com). Docs: hiringsai.com/developers/tools-api/
