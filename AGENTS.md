# Set up poc.mcp-it-tools

Instructions for any AI assistant (Claude, Codex, Cursor, Gemini or another) setting this up on a new computer.

**What it is:** an MCP server that gives AI agents four read-only IT tools over made-up data.

## Prerequisites

git, [uv](https://docs.astral.sh/uv/) and Python 3.10 or newer (uv can fetch Python). No accounts or secrets.

## Clone and check

```bash
git clone https://github.com/chamu262/poc.mcp-it-tools && cd poc.mcp-it-tools
```

```bash
uv sync
```

```bash
uv run pytest -q
```

```bash
uv run python scripts/demo_client.py
```

The last command calls every tool and prints the results.

If `uv` says a public package "was not found in the package registry", a global uv config is pointing at a private index. Put `UV_NO_CONFIG=1` in front of the command.

## Connect it to an AI tool

Claude Code, run from this folder:

```bash
claude mcp add it-tools -- uv run --directory "$(pwd)" mcp-it-tools
```

Any other MCP client: copy the entry in `.mcp.json.example` and fix the path. To look at the data in a browser, run `uv run mcp-it-viewer` and open http://127.0.0.1:8765.

## Working on it

- To add a real system, follow "Adding a real system" in the README.
- Keep every tool read-only. A test checks it.
- This repo is public: made-up data only.
