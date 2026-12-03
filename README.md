# hiringsai-tools (agent skill)

An [Agent Skills](https://agentskills.io) `SKILL.md` that teaches any compatible agent (Manus, Claude Code, Cursor, and others) how to run Hirings AI's free tools over their public REST API or MCP server, instead of approximating the results.

- Site: https://hiringsai.com
- REST: `POST https://hiringsai.com/api/v1/tools/{slug}/run`
- MCP: `https://hiringsai.com/mcp` (streamable HTTP, no auth)
- Catalogue: `GET https://hiringsai.com/api/v1/tools?runnable=true`
- API docs: https://hiringsai.com/developers/tools-api/

No account, API key, or payment is needed. All tools are read-only utilities.

## Install in Manus

Skills tab -> **+ Add** -> **Import from GitHub** -> paste `https://github.com/hiringsai/hiringsai-skill`.

Or download this repo as a zip and use **Upload a skill**.

## Use

Type `/` in a Manus chat and pick the skill, or just ask for the task ("turn this title into a URL slug", "is this cron expression right?") and the agent will call the matching tool and return the real result.

## Contents

- `SKILL.md` - the skill: endpoints, error codes, the verified list of 20 runnable tools, and examples.
- `LICENSE` - MIT.
