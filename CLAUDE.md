# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MCP Chat is a Python CLI application for interactive AI chat via the Anthropic API, with document retrieval and extensible tool integrations through the MCP (Model Context Protocol) architecture.

## Setup & Running

**Preferred method (uv):**
```bash
uv venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
uv pip install -e .
uv run main.py
```

**With MCP server args:**
```bash
uv run main.py --server path/to/server.py --server-args arg1 arg2
```

**Environment variables** (`.env` file required):
- `ANTHROPIC_API_KEY` — required
- `CLAUDE_MODEL` — required (e.g., `claude-sonnet-4-5`)
- `USE_UV` — optional; set to `1` to run MCP server via uv

There are currently no lint or type-check commands configured.

## Architecture

### Component Hierarchy

```
main.py
 └─ CliApp (core/cli.py)          — prompt_toolkit UI, tab-completion, key bindings
     └─ CliChat (core/cli_chat.py) — extends Chat; handles /commands and @doc injection
         ├─ Chat (core/chat.py)    — base chat loop; drives tool-use turns until done
         │   ├─ Claude (core/claude.py)    — Anthropic API wrapper, message history
         │   └─ ToolManager (core/tools.py) — aggregates & routes tools across MCP clients
         └─ MCPClient (mcp_client.py)      — async stdio MCP client per server connection
```

`mcp_server.py` is an independent FastMCP server process — it is spawned as a subprocess and communicates with `MCPClient` over stdio.

### Key Data Flows

**User query → response:**
1. `CliApp` reads input via prompt_toolkit
2. `CliChat._process_query()` detects `@doc_id` mentions (fetches content via `MCPClient.read_resource`) and `/command` syntax (fetches prompt via `MCPClient.get_prompt`), then builds the message list
3. `Chat.run()` calls `Claude.chat()` in a loop; if `stop_reason == "tool_use"`, `ToolManager` routes each tool call to the correct `MCPClient.call_tool()` and feeds results back until the model returns a text response

**MCP client ↔ server:**
- `MCPClient` connects to a server script via stdio transport (`mcp.client.stdio`)
- Methods to implement: `list_tools`, `call_tool`, `list_prompts`, `get_prompt`, `read_resource`

### Outstanding TODOs

- **`mcp_client.py`**: All 5 core methods are stubbed and return empty/`None` — this is where most active development should happen
- **`mcp_server.py`**: Resources (list doc IDs, doc contents) and prompts (rewrite to markdown, summarize) are not yet implemented; the two tools (`read_doc_contents`, `edit_documents`) work against an in-memory `docs` dict
