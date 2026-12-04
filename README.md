# HiringsAI tools skill

An AI-agent skill for the 139 free HiringsAI tools. Every tool runs over one
HTTP call or one MCP call - no account, no key.

- Docs and live catalogue: https://hiringsai.com/developers/tools-api/
- REST: `GET https://hiringsai.com/api/v1/tools` (list),
  `POST https://hiringsai.com/api/v1/tools/<slug>/run` (run)
- MCP: `POST https://hiringsai.com/mcp` - `list_tools`, `get_tool`,
  `run_tool`, `ai_complete` (Llama 3.1 8B text generation), and one
  `tool_<slug>` entry per runnable tool

SKILL.md documents every tool with its one-line purpose, the input and rate
limits, the error codes, and tested working calls. All 139 tools were verified
runnable against the live API when this file was last updated.
